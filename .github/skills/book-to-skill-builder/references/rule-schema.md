# 原子规则 Schema 定义

## JSON Schema（完整版）

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Financial Rule",
  "type": "object",
  "required": [
    "id",
    "category",
    "indicator",
    "condition_natural",
    "conclusion",
    "severity",
    "source"
  ],
  "properties": {
    "id": {
      "type": "string",
      "pattern": "^R-[A-Z]{2,3}-[0-9]{3}$",
      "description": "唯一规则 ID: R-{CAT}-{NNN}，如 R-IS-001"
    },
    "category": {
      "type": "string",
      "enum": ["BS", "IS", "CF", "RATIO", "FLAG", "INDUSTRY", "FRAMEWORK"],
      "description": "规则分类：BS=资产负债表, IS=利润表, CF=现金流, RATIO=财务比率, FLAG=风险信号, INDUSTRY=行业差异, FRAMEWORK=分析框架/方法论"
    },
    "indicator": {
      "type": "string",
      "minLength": 2,
      "maxLength": 30,
      "description": "涉及的财务指标名称，如'毛利率'、'ROE'"
    },
    "condition_natural": {
      "type": "string",
      "minLength": 5,
      "maxLength": 200,
      "description": "用自然语言描述的触发条件，人类可读"
    },
    "condition_formal": {
      "type": ["string", "null"],
      "description": "形式化条件表达式，可选。使用通用符号如: <, >, <=, >=, AND, OR, 比率等"
    },
    "conclusion": {
      "type": "string",
      "minLength": 5,
      "maxLength": 200,
      "description": "结论或建议，含 emoji 信号: 🟢 正常, 🟡 关注, 🔴 危险"
    },
    "severity": {
      "type": "string",
      "enum": ["info", "warn", "danger"],
      "description": "严重程度：info=参考信息, warn=关注信号, danger=立即预警"
    },
    "frequency_hint": {
      "type": "string",
      "enum": ["high", "low"],
      "description": "高频规则（high）进 SKILL.md，低频规则（low）进 reference 文件"
    },
    "source": {
      "type": "object",
      "required": ["chapter", "excerpt"],
      "properties": {
        "chapter": {
          "type": "string",
          "pattern": "^Ch[0-9]{1,2}$",
          "description": "源章节标识，如 'Ch04'"
        },
        "section": {
          "type": "string",
          "description": "章节内的小节标题（可选）"
        },
        "excerpt": {
          "type": "string",
          "minLength": 10,
          "maxLength": 150,
          "description": "来自原章节的关键原文（必须是真实摘录，用于人工审核校验）"
        }
      }
    },
    "example_in_book": {
      "type": ["string", "null"],
      "maxLength": 300,
      "description": "书中举的具体例子或案例（可选，≤300字）"
    },
    "rationale": {
      "type": ["string", "null"],
      "maxLength": 200,
      "description": "为什么这条规则重要？作者的逻辑依据（可选）"
    },
    "input_signals": {
      "type": "array",
      "items": {"type": "string"},
      "description": "触发该规则的输入信号：财报科目名称、关键词、指标名。用于 Phase D 动态生成输入路由表。例：[\"应收账款\", \"应收款项\", \"AR\"]"
    },
    "confidence": {
      "type": "number",
      "minimum": 0,
      "maximum": 1,
      "description": "LLM 抽取该规则时的自评置信度 0-1。高置信度(>0.85)可快速审核，低置信度(<0.6)需重点审核"
    },
    "depends_on": {
      "type": "array",
      "items": {"type": "string", "pattern": "^R-[A-Z]{2,3}-[0-9]{3}$"},
      "description": "依赖的其他规则 ID（可选），用于跨规则联动分析"
    },
    "framework_type": {
      "type": ["string", "null"],
      "enum": ["decomposition", "process", "matrix", "principle", null],
      "description": "仅 FRAMEWORK 类使用。decomposition=公式拆解（如杜邦）, process=分析步骤（如四步走）, matrix=分类框架（如8种现金流肖像）, principle=原则性建议"
    },
    "formula": {
      "type": ["string", "null"],
      "maxLength": 300,
      "description": "仅 FRAMEWORK/decomposition 类使用。核心公式或等式，如 'ROE = 净利率 × 总资产周转率 × 杠杆系数'"
    },
    "steps": {
      "type": ["array", "null"],
      "items": {"type": "string"},
      "description": "仅 FRAMEWORK/process 类使用。有序的分析步骤列表"
    },
    "matrix_rows": {
      "type": ["array", "null"],
      "items": {
        "type": "object",
        "properties": {
          "key": {"type": "string"},
          "label": {"type": "string"},
          "action": {"type": "string"}
        }
      },
      "description": "仅 FRAMEWORK/matrix 类使用。分类矩阵的每一行，如8种现金流肖像"
    },
    "when_to_use": {
      "type": ["string", "null"],
      "maxLength": 200,
      "description": "仅 FRAMEWORK 类使用。触发该框架的场景描述，如'分析ROE变化原因时'"
    },
    "caveat": {
      "type": ["string", "null"],
      "maxLength": 200,
      "description": "仅 FRAMEWORK 类使用。适用限制或例外，如'房地产行业不适用'"
    }
  }
}
```

## 字段详解

### `id: "R-{CAT}-{NNN}"`

- **CAT 类别代码**：
  - `BS` = Balance Sheet（资产负债表）
  - `IS` = Income Statement（利润表）
  - `CF` = Cash Flow（现金流量表）
  - `RATIO` = Financial Ratios（财务比率通用）
  - `FLAG` = Red Flags（财务造假/风险信号）
  - `INDUSTRY` = Industry-specific（行业特殊规则）
  - `FRAMEWORK` = Analysis Framework（分析框架/方法论）

- **NNN 序号**：3 位数字，同类内唯一，如 `001, 002, ..., 999`

**示例**：
- `R-IS-003` = 利润表第 3 条规则
- `R-FLAG-001` = 风险信号第 1 条规则

### `category: "BS" | "IS" | "CF" | "RATIO" | "FLAG" | "INDUSTRY"`

分类决定了规则在最终 Skill 中的位置：

| Category | 目标位置 | 备注 |
|----------|---------|------|
| BS | `references/balance-sheet.md` | 资产质量、偿债能力等 |
| IS | `references/income-statement.md` | 盈利能力、收入质量等 |
| CF | `references/cash-flow-statement.md` | 现金流真实性、质量等 |
| RATIO | `references/financial-ratios.md` | 通用比率、系统性指标 |
| FLAG | `references/red-flags.md` | 财务造假识别、风险预警 |
| INDUSTRY | `references/industry-templates.md` | 行业专项、差异化分析 |
| FRAMEWORK | `references/analysis-frameworks.md` | 分析方法论、步骤框架、分类矩阵 |

### `severity: "info" | "warn" | "danger"`

影响规则在 Skill 中的展示优先级：

| 级别 | 含义 | 示例 |
|------|------|------|
| `info` | 参考信息，一般判断维度 | "应收账款同比增长 50%" → 需关注但不必恐慌 |
| `warn` | 需要关注的信号 | "毛利率连续下滑 5 年" → 需要警惕 |
| `danger` | 立即预警，可能财务造假或系统性风险 | "经营现金流 < 净利润 50%" → 立即调查 |

**分层策略**：
- `danger` 规则优先进 SKILL.md 的红旗区
- `warn` 规则可能进 SKILL.md 或 reference
- `info` 规则进 reference

### `frequency_hint: "high" | "low"`

决定规则进入哪个文件（与 severity 联合决定）：

| 组合 | 策略 |
|------|------|
| `high + danger` | **强制进 SKILL.md**，作为立即预警信号 |
| `high + warn/info` | 进 SKILL.md 速查表 |
| `low + *` | 进对应 reference 文件 |

**高频判断标准**：
- 书中被反复强调（≥ 3 章提及）
- **或** 属于顶层指标（ROE、毛利率、经营现金流比）
- **或** 是"红旗"类风险信号

### `condition_natural` vs `condition_formal`

**condition_natural**（必需）：
```
"毛利率连续 3 年以上低于 20%"
```

**condition_formal**（可选）：
```
"GP_rate < 0.20 &&持续_years >= 3"
```

- 自然条件给人读，形式条件给 LLM 驱动分析
- 如果书中未明确数值，留空或用文字描述
- 支持通用符号：`<, >, <=, >=, ==, !=, AND, OR, XOR`

### `source: { chapter, section, excerpt }`

**chapter**：
- 格式：`Ch01, Ch02, ..., Ch12`（大小写固定）

**excerpt**：
- **最关键字段**，直接取自原章节 Markdown
- 必须是实际的文本子字符串（不能是改写或总结）
- 用于人工审核时校验规则是否正确理解
- 长度 10-150 字符

**示例**：
```json
"source": {
  "chapter": "Ch04",
  "section": "毛利率分析",
  "excerpt": "长期低毛利说明产品无定价权，需警惕。一般来说，毛利率低于20%的公司在行业中竞争力较弱。"
}
```

### `example_in_book`

如果书中有具体的案例或公司名称，记录下来：

```json
"example_in_book": "以某电商企业为例，其毛利率从 35% 下跌至 15%，说明其竞争力明显下滑，最终被并购。"
```

## 校验规则

### 必须通过的校验

1. **ID 唯一性**：每个章节内，同 category 不重复
2. **ID 格式**：`R-[A-Z]{2,3}-[0-9]{3}` 严格匹配
3. **excerpt 真实性**：`source.excerpt` 必须是原章节的子串
4. **长度限制**：
   - `condition_natural` ≤ 200 字
   - `conclusion` ≤ 200 字
   - `excerpt` ≤ 150 字
5. **Enum 值合法**：category, severity, frequency_hint 只能是规定的值

### 提取时的质量要求

| 指标 | 要求 | 方法 |
|------|------|------|
| **召回率** | ≥ 90% 的真实规则被提取 | 与人工审核对标 |
| **精确率** | ≥ 85% 的抽取规则有效 | 剔除多余/幻觉规则 |
| **可形式化率** | ≥ 70% 的条件有 condition_formal | 尽量数值化 |
| **引文准确率** | 100% 的 excerpt 可在原文找到 | 子串校验 |

## 典型规则示例

### 例 1：毛利率低于阈值

```json
{
  "id": "R-IS-001",
  "category": "IS",
  "indicator": "毛利率",
  "condition_natural": "毛利率持续 3 年以上低于 20%",
  "condition_formal": "GP_rate < 0.20 AND duration >= 3",
  "conclusion": "🔴 公司缺乏竞争优势，需警惕行业地位下降",
  "severity": "warn",
  "frequency_hint": "high",
  "source": {
    "chapter": "Ch04",
    "section": "毛利率分析",
    "excerpt": "长期低毛利说明产品无定价权，需警惕。一般来说，毛利率低于 20% 的公司在行业中竞争力较弱。"
  },
  "example_in_book": "以钢铁行业为例，毛利率长期维持在 15% 以下，说明行业整体竞争激烈，定价权有限。",
  "rationale": "高毛利是可持续竞争优势的表现，毛利低意味着容易被替代",
  "input_signals": ["毛利率", "营业收入", "营业成本", "gross margin"],
  "confidence": 0.92,
  "depends_on": []
}
```

### 例 2：风险信号（财务造假征兆）

```json
{
  "id": "R-FLAG-003",
  "category": "FLAG",
  "indicator": "应收账款异常增长 vs 营收增长",
  "condition_natural": "应收账款增速 > 营收增速 1.5 倍以上，持续 2 年",
  "condition_formal": "growth_AR > growth_Revenue * 1.5 AND durations >= 2",
  "conclusion": "🔴 立即危险信号，可能存在虚假收入或坏账隐藏",
  "severity": "danger",
  "frequency_hint": "high",
  "source": {
    "chapter": "Ch09",
    "section": "财务造假识别",
    "excerpt": "应收账款不匹配收入增长是最常见的造假手法。如果应收账款增长速度明显快于收入增长，说明可能有虚假销售。"
  },
  "rationale": "真实销售产生的应收账款应与收入增速匹配"
}
```

### 例 3：行业特异规则

```json
{
  "id": "R-INDUSTRY-001",
  "category": "INDUSTRY",
  "indicator": "商业银行拨备覆盖率",
  "condition_natural": "拨备覆盖率低于 150%（仅适用于商业银行）",
  "condition_formal": "reserve_coverage_ratio < 1.5 FOR banks_only",
  "conclusion": "🟡 银行风险防御能力较弱，关注坏账压力",
  "severity": "warn",
  "frequency_hint": "high",
  "source": {
    "chapter": "Ch11",
    "section": "银行财报分析特殊规则",
    "excerpt": "银行的拨备覆盖率是衡量风险防御能力的关键指标。低于 150% 往往说明银行对坏账的准备不足。"
  },
  "rationale": "拨备是银行应对坏账的缓冲，过低意味着风险承受能力下降"
}
```

## 抽取时的常见错误（需避免）

| 错误 | 示例 | 正确做法 |
|------|------|---------|
| excerpt 是改写，非原文 | excerpt: "利润率过低的危险" | 用具体的原文摘句 |
| condition 模糊无法判断 | condition: "比率不太好" | 有明确数值或比较 |
| conclusion 过于笼统 | conclusion: "需要注意" | 给出具体建议，用 emoji 标记严重程度 |
| 频率判断错误 | 只在一处提及却标 high | 检查全书 cross-reference 次数 |
| 分类混乱 | 把行业规则分到 RATIO | 确保 category 符合定义 |

---

**在抽取规则时严格遵守本 schema，所有规则必须通过上述校验。**
