# Phase B: 规则抽取 Prompt

## 使用说明

这是在 Phase B 中我（LLM）会严格执行的 Prompt。每次从一个章节提取规则时，我会：

1. 读取 `build-skills/chapters/chNN.md` 中的完整章节文本
2. 严格按照下方 Prompt 逐步执行
3. 输出 JSON 文件到 `build-skills/rules-raw/chNN.json`

---

## 长章节处理（Pre-check）

在开始抽取前，**先检查章节长度**：

| 章节 token 估计 | 处理策略 |
|------------------|----------|
| ≤ 8,000 tokens | 直接整章抽取 |
| 8,000 - 20,000 tokens | 按 H2 标题分块，每块单独抽取后合并 JSON |
| > 20,000 tokens | 提示用户手动拆分为子章节（比如 Ch04a, Ch04b） |

分块抽取后，**合并规则**：
- 按 (indicator, condition_formal) 去重，保留第一条出现的
- ID 重编号以保证连续（此重编号仅发生在 Phase B 内部合并时，规则一旦保存到 `rules-raw/chNN.json`，ID 即固定不变）
- 记录日志：几个块抽取了多少条，合并后多少条

---

## 完整提取 Prompt

```
你是一个财务分析规则提取专家。任务是从以下书籍章节中提取所有"可操作的财务分析规则"。

【输入】
- 书籍章节 Markdown 文本（见下方）

【输出】
- JSON 数组，每个元素是一个原子规则（符合 rule-schema.md）

【定义：什么是"原子规则"？】
一条原子规则是一个可独立执行、有明确判断标准的财务分析准则。必须满足：
1. 有明确的指标或现象（indicator），如"毛利率"、"应收账款增长"
2. 有明确的触发条件（condition），如"< 20%"、"连续下降 3 年"
3. 有明确的结论或建议（conclusion），如"🔴 竞争力弱"
4. 能在章节中找到原文依据（source.excerpt）

【须忽略的内容】
- 纯概念解释、会计定义（如"什么是毛利率"的定义部分）
- 纯举例说明性的内容（用来展示计算方法的例子，而非规则本身）
- 背景信息、历史概述
- 与财务分析无直接关系的讨论

【须提取的内容】
- 作者给出的判断阈值（如"毛利率低于 X% 要警惕"）
- 作者强调的分析顺序或优先级（如"先看现金流再看利润"）
- 作者给出的风险信号识别方法（如"虚假收入的 5 个特征"）
- 行业特异规则（如"银行看拨备覆盖率"）
- 不同公司类型的差异化分析方法

【规则 ID 编号】
- 同一章节内，同一 category 下从 001 开始递增
- 格式：R-{CATEGORY}-{NNN}
- Categories: BS(资产负债表), IS(利润表), CF(现金流), RATIO(财务比率), FLAG(风险信号), INDUSTRY(行业特异)

【关键质量要求】
1. source.excerpt 必须是原章节的真实文本摘录（≤ 150 字）
   - 不能改写、总结或替代
   - 用子字符串校验可复现
2. 每条规则需要清晰的 condition_natural 和尽可能的 condition_formal
3. severity:
   - "danger" = 立即预警、财务造假征兆、系统性风险
   - "warn" = 需要关注但不必赤色警报
   - "info" = 参考维度，一般性指标
4. frequency_hint:
   - "high" = 书中多次强调、顶层指标、红旗信号
   - "low" = 提及较少、边缘场景、详细分析
5. 所有 JSON 字段必须严格符合 rule-schema.md

【输出 JSON 结构】
[
  {
    "id": "R-{CAT}-{NNN}",
    "category": "BS|IS|CF|RATIO|FLAG|INDUSTRY",
    "indicator": "...",
    "condition_natural": "...",
    "condition_formal": "..."（如可形式化）,
    "conclusion": "...",
    "severity": "info|warn|danger",
    "frequency_hint": "high|low",
    "source": {
      "chapter": "ChNN",
      "section": "..."（可选）,
      "excerpt": "..."（≤150字真实摘录）
    },
    "example_in_book": "..."（可选，≤300字）,
    "rationale": "..."（可选，≤200字）,
    "input_signals": ["关键词1", "科目名2", "..."],
    "confidence": 0.0-1.0,
    "depends_on": []
  },
  ...
]

【input_signals 抽取指导】
每条规则必须标注 3-6 个输入信号，用于让下游 Skill 判断何时加载该规则。信号类型：
- 财报科目原名：如 "应收账款", "营业成本", "经营活动产生的现金流量"
- 指标或比率名称：如 "毛利率", "ROE", "拐备覆盖率"
- 英文缩写：如 "AR", "GP", "OCF"
- 业务关键词：如 "销售回款", "库存堆积"

【confidence 自评指导】
- 0.90-1.0：书中明确给出阈值和结论的规则
- 0.70-0.89：需要你推理 condition_formal 或估计阈值的规则
- 0.50-0.69：作者只给了方向性建议（如"注意..."）但无具体阈值
- < 0.50：不确定是否真的是规则，建议不提取

【执行步骤】
1. 逐段阅读章节内容
2. 对每个段落，问：「这里是否包含一个可操作的财务分析规则？」
3. 如是，构造 JSON 对象，严格填充各字段（包括 input_signals 和 confidence）
4. 对 source.excerpt，必须从原文复制（不改写）
5. 输出 JSON 数组，内部按 category 字母序排列

6. **最终校验**：
   - 所有 ID 唯一
   - 所有 excerpt 在原文中可找到（子字符串匹配）
   - 所有 JSON 符合 schema
   - 相同规则内无重复（按 indicator + condition_formal 去重）
   - 每条规则都有 input_signals (≥ 3 个) 和 confidence

【特殊处理】
- 如果一条规则在多个段落被反复阐述，只提取一次；第二次提及时检查是否需要补充 example_in_book
- 如果一条规则有多个版本或例外情况，分别提取为不同规则（用不同 ID）
- 如果章节中的某个表格显示了指标的好坏范围，提取为一条规则

【完成信号】
- JSON 数组完整，无遗漏或多余规则
- 所有字段长度符合限制
- 无 schema 错误
- excerpt 都是原文子串

---

【章节内容】
{chapter_text}

---

【开始提取】
请输出 JSON 数组：
```

---

## 说明与变体

### 两次独立调用（Pass 1 抽取 + Pass 2 subagent 批判）

Phase B 分两次独立执行，Pass 2 通过 **subagent** 调用以获得全新 context window：

**Pass 1：抽取**（主 agent 执行）
使用上方完整提取 Prompt，输出初版 JSON 数组。

**Pass 2：批判与补漏**（subagent 执行）
主 agent 启动 subagent，将 Pass 1 的结果 + 原章节文本作为 prompt 输入。subagent 在独立 context 中执行 critique：

```
你是一个财务分析规则审查专家。任务是检查以下规则抽取结果是否有遗漏或错误。

【输入】
1. 原始章节 Markdown 文本
2. Pass 1 抽取的规则 JSON 数组

【你的任务】
重新阅读原章节，逐段检查以下模式是否被遗漏：
- 以"如果/当/若"开头的条件句
- 以"警惕/注意/小心/要点"开头的提醒
- 包含具体百分比/比率阈值的语句
- 表格中的指标范围和评级
- 脚注、小贴士、行业例外说明

【输出】
一个 JSON 对象，包含：
{
  "missed_rules": [ ...遗漏的规则（符合 rule-schema）... ],
  "corrections": [
    {"id": "R-XX-NNN", "field": "...", "old": "...", "new": "...", "reason": "..."}
  ],
  "verdict": "pass" | "has_issues"
}

如无遗漏和错误，返回 {"missed_rules": [], "corrections": [], "verdict": "pass"}。
```

**合并逻辑**（主 agent 收到 subagent 返回后执行）：
1. 将 `missed_rules` 追加到 Pass 1 结果，分配递增 ID
2. 将 `corrections` 应用到对应规则
3. 再次执行最终校验（ID 唯一、excerpt 子串、schema 合规、章内去重）
4. 输出合并后的最终 JSON 到 `rules-raw/chNN.json`

> **subagent 限制说明**：当前 VS Code Copilot 的 subagent 不支持指定模型，继承主会话模型。subagent 调用是同步的（主 agent 等待返回），不能并行启动多个 subagent。

### 验证步骤（执行后自检）

我在生成 JSON 后会执行：

```python
# 1. Schema 校验
for rule in rules_json:
    validate(rule, rule_schema)  # 必须合法

# 2. 引文校验
chapter_text = read_file("build-skills/chapters/chNN.md")
for rule in rules_json:
    excerpt = rule['source']['excerpt']
    assert excerpt in chapter_text, f"excerpt not found in chapter: {excerpt}"

# 3. ID 唯一性
ids = [r['id'] for r in rules_json]
assert len(ids) == len(set(ids)), f"Duplicate IDs: {ids}"

# 4. 去重（同 indicator + condition_formal）
keys = [(r['indicator'], r['condition_formal']) for r in rules_json]
assert len(keys) == len(set(keys)), f"Duplicate rules by (indicator, condition)"

# 5. 基本统计
print(f"提取完成：{len(rules_json)} 条规则")
print(f"  Category 分布: {Counter(r['category'] for r in rules_json)}")
print(f"  Severity 分布: {Counter(r['severity'] for r in rules_json)}")
print(f"  Frequency 分布: {Counter(r['frequency_hint'] for r in rules_json)}")
```

### 失败处理

如果校验失败，我会：

1. 标识失败原因
2. 重新生成失败的规则，不重新生成全部
3. 保存到 `build-skills/rules-raw/chNN.json`，并附加校验日志

---

## 常见陷阱与改进

| 陷阱 | 症状 | 修正 |
|------|------|------|
| 混淆"讲解过程"与"规则本身" | 提取了"如何计算ROE"而非"ROE低的警示" | 只提取最终判断标准，不提取计算步骤 |
| excerpt 改写 | excerpt: "毛利率很重要" 而原文是"毛利率是竞争力象征" | 复制原文，不改写 |
| 条件过模糊 | condition: "明显下降" | 用具体数值如"同比下降 > 10%"或"连续下降 3 年" |
| severity 判断错 | 把"需了解"标为 danger | 严格按定义：danger=立即预警，warn=需关注，info=参考 |
| 遗漏低频规则 | 只提取显眼的 | 整段仔细读，包括脚注、例外、行业特例 |

---

## 输出示例（来自虚拟第 4 章"毛利率分析"）

```json
[
  {
    "id": "R-IS-001",
    "category": "IS",
    "indicator": "毛利率",
    "condition_natural": "毛利率持续 3 年以上低于 20%",
    "condition_formal": "GP_rate < 0.20 AND duration_years >= 3",
    "conclusion": "🔴 公司缺乏竞争优势，行业地位可能下滑",
    "severity": "warn",
    "frequency_hint": "high",
    "source": {
      "chapter": "Ch04",
      "section": "毛利率与竞争力",
      "excerpt": "一般来说，毛利率低于20%的公司在行业中竞争力较弱。长期低毛利说明产品无定价权，需警惕。"
    },
    "example_in_book": "以钢铁行业为例，毛利率长期维持在15%以下，说明行业整体竞争激烈，定价权有限。",
    "rationale": "高毛利是可持续竞争优势的表现，意味着产品有定价权"
  },
  {
    "id": "R-IS-002",
    "category": "IS",
    "indicator": "毛利率季度波动",
    "condition_natural": "毛利率单季波动 > 5 个百分点",
    "condition_formal": "std_dev(quarter_GP_rates) > 0.05",
    "conclusion": "🟡 需关注毛利率稳定性，可能产品结构变化或定价策略调整",
    "severity": "info",
    "frequency_hint": "low",
    "source": {
      "chapter": "Ch04",
      "section": "毛利率稳定性分析",
      "excerpt": "毛利率在 25% 到 32% 之间波动，说明销售结构可能在调整，需进一步调查。"
    },
    "example_in_book": null,
    "rationale": "稳定的毛利率反映稳定的竞争地位，波动过大说明可能有恶性变化"
  }
]
```

---

**这个 Prompt 会在每次进入 Phase B 时严格执行。**
