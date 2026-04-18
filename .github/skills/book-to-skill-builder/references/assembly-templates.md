# Phase D: Skill 组装指南

## 触发条件

当所有章节 status=`deduped`（通过了人工审核和去重确认）时，你可触发 Phase D：

```
开始组装
```

---

## D 步骤详解

### D1: 合并所有规则

**输入**：
```
build-skills/rules-reviewed/ch01.json
build-skills/rules-reviewed/ch02.json
...
build-skills/rules-reviewed/chNN.json
```

**操作**：
1. 顺序读入所有文件
2. 合并为单个数组
3. 按 ID 排序（先按 category，再按序号）
4. 输出：`build-skills/rules-final.json`

**去重规则**（如有完全相同的规则）：
- 比较 `(indicator, condition_formal, category)` 三元组
- 如果完全相同，保留第一条，删除后续重复

**统计输出**：
```
总规则数: 142
├─ BS: 28
├─ IS: 35
├─ CF: 18
├─ RATIO: 31
├─ FLAG: 19
└─ INDUSTRY: 11
```

### D2: 分层（高频 vs 低频）

**策略**：
```python
high_freq_rules = [r for r in rules_final if r['frequency_hint'] == 'high']
low_freq_rules = [r for r in rules_final if r['frequency_hint'] == 'low']

# 进一步分层红旗信号
danger_rules = [r for r in high_freq_rules if r['severity'] == 'danger']
warn_rules = [r for r in high_freq_rules if r['severity'] == 'warn']
info_rules = [r for r in high_freq_rules if r['severity'] == 'info']
```

**目标分配**：
- 高频 danger 规则 → SKILL.md 的「🔴 立即风险信号」区
- 高频 warn/info 规则 → SKILL.md 的「 速查表」区（~10-15 条）
- 所有低频规则 → 按 category 分桶到 `references/` 文件

**预期数量**：
- SKILL.md 内联规则：10-20 条
- references/ 总规则：120-130 条分散到 6 个文件

### D2.5: 动态生成「输入识别与路由表」

> 这是让生成的 Skill 能够**精准路由**到正确 reference 的核心机制。

**生成算法**：

```python
def build_input_router(rules_final):
    router = {}
    for r in rules_final:
        cat = r['category']
        if cat not in router:
            router[cat] = set()
        router[cat].update(r.get('input_signals', []))
    
    # 对每个 category，取 top-N 最常见的 signals（避免过长）
    router_table = []
    category_names = {
        'BS': ('资产负债表', 'balance-sheet.md'),
        'IS': ('利润表', 'income-statement.md'),
        'CF': ('现金流量表', 'cash-flow-statement.md'),
        'RATIO': ('财务比率', 'financial-ratios.md'),
        'FLAG': ('风险信号', 'red-flags.md'),
        'INDUSTRY': ('行业特异', 'industry-templates.md'),
        'FRAMEWORK': ('分析框架', 'analysis-frameworks.md')
    }
    for cat, signals in router.items():
        name, ref_file = category_names[cat]
        # 按频次排序取前 8 个（每个 signal 在多少条规则中出现）
        top_signals = sorted(signals, key=lambda s: -count_occurrence(s, rules_final))[:8]
        router_table.append({
            'signals': top_signals,
            'category': cat,
            'name': name,
            'ref': ref_file
        })
    return router_table
```

**输出 Markdown 格式**（填入 `{{input_router_table}}`）：

```markdown
| 输入信号（检测关键词） | 判定类型 | 加载的 reference |
|----------------------|---------|----------------|
| "资产总计", "流动资产", "应付账款", "股东权益", ... | 资产负债表 (BS) | [balance-sheet.md](./references/balance-sheet.md) |
| "营业收入", "毛利", "净利润", "销售费用", ... | 利润表 (IS) | [income-statement.md](./references/income-statement.md) |
| ...（仅列出本书中实际覆盖的 category） |
```

**关键细节**：
- 只列出**本规则库实际有规则**的 category（例如如果书没讲 INDUSTRY，就不出现这行）
- signals 取**该 category 所有规则 input_signals 的并集**，按频次 top 8

### D2.6: 动态生成「分析策略决策树」

> 根据书实际覆盖的内容，生成定制的策略分支。

**生成算法**：

```python
def build_decision_tree(rules_final):
    categories = set(r['category'] for r in rules_final)
    branches = []
    
    # 分支 1: 完整三大表路径（仅当 BS, IS, CF 都存在时）
    if {'BS', 'IS', 'CF'}.issubset(categories):
        branches.append("""
- **完整三大表输入** → 执行 5-Step Pipeline
  - Step 1: BS 分析 → Step 2: IS 分析 → Step 3: CF 分析
  - Step 4: 交叉验证 → Step 5: 综合报告
""")
    
    # 分支 2: 单表路径
    for cat in ['BS', 'IS', 'CF']:
        if cat in categories and count_rules(cat) >= 5:
            branches.append(f"""
- **仅{cat_names[cat]}输入** → 执行局部分析
  - 仅加载 {ref_file[cat]}
  - 输出 `step_{cat.lower()}_summary.json` + 「需要 X 表验证的 N 个项」清单
""")
    
    # 分支 3: 风险检测路径
    if 'FLAG' in categories:
        branches.append("""
- **风险检测/造假识别请求** → 执行风险扫描 Pipeline
  - Step 1: 加载 red-flags.md
  - Step 2: 对照用户提供的数据逐条检查
  - Step 3: 输出风险等级报告
""")
    
    # 分支 4: 行业特异识别
    if 'INDUSTRY' in categories:
        branches.append("""
- **提到特定行业（银行/保险/地产/制造等）** → 行业优先路径
  - Step 0: 先加载 industry-templates.md 识别行业
  - Step 1+: 按该行业特异规则调整后续阈值
""")
    
    # 分支 5: 单指标对标
    if 'RATIO' in categories:
        branches.append("""
- **单指标问询（ROE/毛利率/周转率等）** → 快速对标
  - 仅加载 financial-ratios.md
  - 输出指标值 + 行业对标 + 历史趋势评价
""")
    
    return "\n".join(branches)
```

**输出 Markdown 格式**（填入 `{{analysis_strategy_tree}}`）：

```markdown
根据用户提供的数据完整度，选择执行路径：

- **完整三大表输入** → 执行 5-Step Pipeline（见下方）
- **仅利润表输入** → 执行 IS 局部分析，输出需 CF/BS 验证的项
- **风险检测请求** → 执行风险扫描 Pipeline（仅加载 red-flags.md）
- **单指标问询** → 快速对标（仅加载 financial-ratios.md）
- ...（仅包含本书覆盖的路径）
```

### D2.7: 动态生成每个 Reference 的「适用场景」

**生成算法**：

```python
def build_applicable_scope(category, rules_final):
    rules_in_cat = [r for r in rules_final if r['category'] == category]
    all_signals = set()
    for r in rules_in_cat:
        all_signals.update(r.get('input_signals', []))
    top_signals = sorted(all_signals)[:6]
    
    other_cats = [c for c in CATEGORIES if c != category and has_rules(c)]
    not_applicable = [
        f"- 用户问的是 {cat_names[c]} → 跳到 [{ref_file[c]}](./{ref_file[c]})"
        for c in other_cats
    ]
    
    return f"""
**适用于**：用户提供的数据或问题包含以下信号：
- {", ".join(top_signals)}

**不适用于**：
{chr(10).join(not_applicable)}

**前置信息需求**：{preconditions[category]}
"""
```

填入每个 reference 文件的 `{{applicable_scope}}` 占位符。


### D3: 按 Category 生成 Reference 文件

**生成 6 个 reference 文件**：

```
.github/skills/financial-report-analysis/references/
├── balance-sheet.md       # BS 规则
├── income-statement.md    # IS 规则
├── cash-flow-statement.md # CF 规则
├── financial-ratios.md    # RATIO 规则
├── red-flags.md           # FLAG 规则
├── industry-templates.md  # INDUSTRY 规则
└── analysis-frameworks.md # FRAMEWORK 分析框架
```

**每个 reference 的模板结构**（见 reference.template 文件）：

```markdown
# {标题：如"资产负债表分析"}

## 概述
{该类别的核心分析目标}

## 关键指标对照表
| ID | 指标 | 条件 | 🟢 健康 | 🟡 关注 | 🔴 危险 | 说明 |
|---|---|---|---|---|---|---|
| R-BS-001 | ... | ... | ... | ... | ... | ... |

## 详细分析方法

### {系统 1}
[该系统下的相关规则及说明]

... 

## 常见风险信号
[该类别特有的风险警示]

## 行业对标
[补充说明]
```

### D4: 生成 SKILL.md

**模板**（见 skill-md.template）：

```markdown
---
name: financial-report-analysis
description: '财报分析 Skill：系统化分析资产负债表、利润表、现金流量表。支持投资决策辅助、财务风险识别。包含 142 条经验规则。'
---

# 财报分析 Skill

## 核心分析框架

[来自规则库的分析流程]

## 🔴 立即风险信号（Red Flags）

[从 danger 类高频规则中挑选最重要的 3-5 条]

### R-FLAG-001: [风险信号 1]
条件：[...]
判断：[...]

...

## 快速分析速查表

[由 high_freq 规则组成的表格，含 10-15 条]

## 详细分析方法

- [资产负债表分析详见](./references/balance-sheet.md)
- [利润表分析详见](./references/income-statement.md)
- [现金流量表分析详见](./references/cash-flow-statement.md)
- [关键财务比率详见](./references/financial-ratios.md)
- [财务风险识别详见](./references/red-flags.md)
- [行业特异规则详见](./references/industry-templates.md)
- [分析框架与方法论详见](./references/analysis-frameworks.md)

## 完整规则索引

共 142 条规则，按类别统计：
- 资产负债表 (BS): 28 条
- 利润表 (IS): 35 条
- 现金流量表 (CF): 18 条
- 财务比率 (RATIO): 31 条
- 风险信号 (FLAG): 19 条
- 行业特异 (INDUSTRY): 11 条
```

### D5: 生成分析报告模板

**文件**：`.github/skills/financial-report-analysis/assets/analysis-report-template.md`

该模板定义用户使用 Skill 时的标准输出格式（见 report.template）：

```markdown
# {公司名} 财报分析报告

## 基本信息
- 公司: {name}
- 报告期: {period}
- 分析日期: {date}

## 执行摘要
{关键发现汇总 1 段}

## 详细分析

### 1. 资产负债表分析
- 资产质量: {评级}
- 负债结构: {评级}
- 偿债能力: {评级}

### 2. 利润表分析
- 盈利能力: {评级}
- 成本控制: {评级}
- 收入质量: {评级}

### 3. 现金流量表分析
- 经营现金流: {评级}
- 投资活动: {评级}
- 筹资活动: {评级}

### 4. 关键指标分析
[来自 RATIO 规则的可视化]

### 5. 风险信号评估
🟢 / 🟡 / 🔴 {风险等级}
[已触发的风险信号列表]

## 投资建议
{最终结论}

## 详细对标
[行业对比]
```

---

## 验证清单（D4 之后执行）

组装完成后，检查以下条目：

| 项 | 检查 | 状态 |
|---|---|---|
| **目录结构** | 拥有所有 8 个必需文件（1 个 SKILL.md + 6 个 reference + 1 个 template） | ✅/❌ |
| **SKILL.md** | frontmatter 有效、description 包含关键词 | ✅/❌ |
| **References** | 6 个文件都已生成、内容非空 | ✅/❌ |
| **规则覆盖** | 所有规则都在某个 reference 中出现（或 SKILL.md 中） | ✅/❌ |
| **Link 有效** | SKILL.md 中所有 `[reference](./references/xxx.md)` 链接有效 | ✅/❌ |
| **无孤立规则** | 每条规则都被某个文件引用或包含 | ✅/❌ |
| **ID 全局唯一** | 所有规则 ID 不重复 | ✅/❌ |

---

## 最终输出統計

完成后我会输出：

```
【组装完成】

生成文件:
  ✅ .github/skills/financial-report-analysis/SKILL.md
  ✅ .github/skills/financial-report-analysis/references/balance-sheet.md
  ✅ .github/skills/financial-report-analysis/references/income-statement.md
  ✅ .github/skills/financial-report-analysis/references/cash-flow-statement.md
  ✅ .github/skills/financial-report-analysis/references/financial-ratios.md
  ✅ .github/skills/financial-report-analysis/references/red-flags.md
  ✅ .github/skills/financial-report-analysis/references/industry-templates.md
  ✅ .github/skills/financial-report-analysis/references/analysis-frameworks.md
  ✅ .github/skills/financial-report-analysis/assets/analysis-report-template.md

规则统计:
  总规则数: 142
  ├─ BS: 28
  ├─ IS: 35
  ├─ CF: 18
  ├─ RATIO: 31
  ├─ FLAG: 19
  └─ INDUSTRY: 11

验证结果: ✅ 全部通过

下一步:
  1. 可始用此 Skill: 在 VS Code 中输入 / 选择 financial-report-analysis
  2. 可测试 Skill: 准备 3-5 家公司的财报数据进行测试
  3. 可迭代改进: 根据实际使用反馈调整规则
```

---

## 后续迭代支持

如果测试发现问题，支持的修改方式：

1. **微调某条规则**：直接编辑对应 reference 文件中的规则
2. **补充新规则**：在对应 reference 文件末尾补充，ID 号递增
3. **删除不适用规则**：从 reference 文件中删除
4. **重新分层**：修改规则的 `frequency_hint`，运行 Phase D 重组装

所有更改会自动体现在 Skill 中。

---

*Phase D 通常需要 10-15 分钟完成全部操作。*
