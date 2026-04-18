---
name: book-to-skill-builder
description: '将书籍 Markdown 章节转化为 VS Code Copilot Skill。工作流：Ingest→Extract→Review→Dedup→Assemble。支持财报、法律、医学等领域知识的模块化转换。使用: 提供章节 Markdown 并接收规则审核反馈。'
argument-hint: '第 N 章文件路径，或粘贴章节 Markdown 内容'
user-invocable: true
disable-model-invocation: false
---

# Book-to-Skill Builder

## 概述

这是一个**工作流型 Skill**，用于将书籍内容系统化地转化为 VS Code Copilot Skill。

**核心机制**：
1. **Ingest** — 接收章节 Markdown
2. **Extract** — 按规则 schema 抽取结构化规则
3. **Review** — 用户审核每条规则，提供反馈
4. **Dedup** — 跨章节去重，用户确认删除/合并（第 2 章起）
5. **Assemble** — 所有章节完成后组装成目标 Skill

## 工作流状态机

**当前阶段从 `build-skills/state.json` 读取**（每次启动先检查此文件，支持对话中断后恢复）。

### state.json 格式

```json
{
  "version": 1,
  "book_title": "手把手教你读财报",
  "chapters": {
    "Ch01": {"status": "deduped", "rules_count": 15, "path": "build-skills/chapters/ch01.md"},
    "Ch02": {"status": "raw", "rules_count": 18, "path": "build-skills/chapters/ch02.md"},
    "Ch03": {"status": "ingested", "rules_count": null, "path": "build-skills/chapters/ch03.md"}
  },
  "target_skill": "financial-report-analysis",
  "last_updated": "ISO-8601 timestamp"
}
```

**status 取值**：`ingested` / `raw` / `reviewed` / `deduped`

### 阶段推断表

| 状态 | 条件 | 下一步 |
|------|------|--------|
| **等待首章** | `state.json` 不存在或 chapters 为空 | 创建 state.json，请用户提供第 1 章 |
| **抽取中** | 某章 status=ingested | 执行 Phase B |
| **待审核** | 某章 status=raw | 呈现审核表格（Phase C） |
| **已审核** | 某章 status=reviewed，且是第 1 章 | 直接标记 `deduped`，请用户提供下一章 |
| **待去重** | 某章 status=reviewed，且非第 1 章 | 执行 Phase C½ 去重审核 |
| **已去重** | 某章 status=deduped | 请用户提供下一章或触发组装 |
| **可组装** | 所有 chapters 均 deduped | 等待用户说"开始组装" |

### 状态回退

用户可以要求回退某章到上一阶段重新处理：

```
回退 Ch03 到 ingested     # 重新抽取（丢弃 rules-raw/ch03.json）
回退 Ch03 到 raw          # 重新审核（丢弃 rules-reviewed/ch03.json）
回退 Ch03 到 reviewed     # 重新去重
```

**回退操作**：
1. 将 `state.json` 中该章 status 改为目标状态
2. 删除目标状态之后产生的中间文件（如回退到 `ingested` 则删除 `rules-raw/ch03.json` 和 `rules-reviewed/ch03.json`）
3. 更新 `last_updated` 时间戳
4. 重新进入对应阶段

## Phase A: Ingest（接收章节）

**用户的操作**：
```
提供: 第 N 章，文件路径 /path/to/chNN.md
```

> **章节必须按顺序处理**（Ch01 → Ch02 → Ch03 → ...）。因为 Phase C½ 去重依赖已有的历史规则库，处理顺序会影响哪条规则被保留、哪条被标记为重复。按书的原始章节顺序处理可确保结果可复现。

**我的操作**：
1. 读取用户提供的文件
2. 检查章节序号：如果前一章尚未 `deduped`，提示用户先完成前序章节
3. 保存到 `build-skills/chapters/chNN.md`
4. 确认后进入 Phase B

## Phase B: Extract（规则抽取）

**我的操作**：
1. 检查章节长度，≥ 8K tokens 按 H2 分块抽取（见 [extraction-prompt.md](./references/extraction-prompt.md) 的「长章节处理」）
2. **Pass 1（抽取）**：严格遵循 [extraction-prompt.md](./references/extraction-prompt.md)，从章节中提取所有原子规则
3. **Pass 2（批判与补漏）**：启动 **subagent** 执行独立 critique——将 Pass 1 结果 + 原章节文本交给 subagent，subagent 在全新 context 中检查遗漏和错误，返回补漏/修正结果
4. 合并两次结果，输出符合 [rule-schema.md](./references/rule-schema.md) 的 JSON
5. 保存到 `build-skills/rules-raw/chNN.json`
6. 更新 `state.json` 中该章 status 为 `raw`

> **为什么 Pass 2 用 subagent？** subagent 拥有全新的 context window，不被 Pass 1 的输出锚定注意力，critique 的独立性更强。当前 subagent 不支持指定模型，继承主会话模型。

**输出内容**：
- 每条规则包含：指标、条件、结论、来源、原文引用、示例、**input_signals**、**confidence**
- 所有 `source.excerpt` 必须是原章节的子字符串
- 所有规则通过 schema 校验

> **注意**：跨章节去重已移至 Phase C½，不再在 Phase B 中由 LLM 自行标记。

## Phase C: Review（人工审核）

**我的操作**：
1. 将 `build-skills/rules-raw/chNN.json` 呈现为 Markdown 表格
2. 每条规则显示：ID、指标、条件、结论、原文、例子

**用户的操作**：
1. 审核表格中的每条规则
2. 反馈格式：`R-001 ✅, R-002 ✏️ 修改条件为 X, R-003 ❌ 删除`
3. 或提交更正 JSON 文件

**我的操作**：
1. 应用用户的修改
2. 保存审核后的规则到 `build-skills/rules-reviewed/chNN.json`
3. 更新 `state.json` 中该章 status 为 `reviewed`
4. 如果是第 1 章（无历史可比）→ 直接标记 `deduped`，提示提供下一章
5. 如果是第 2 章及之后 → 进入 Phase C½

## Phase C½: Dedup（跨章节去重审核）

**触发条件**：某章 status=`reviewed` 且已有其他章节的 `rules-reviewed/*.json` 存在

**我的操作**：
1. 加载当前章节 `build-skills/rules-reviewed/chNN.json` 中的全部规则
2. 加载所有已完成去重的历史章节规则（`rules-reviewed/` 中 status=`deduped` 的章节）
3. 逐条比对，按以下 3 级匹配呈现去重表格：

### 去重比对表

```markdown
## 第 N 章 去重审核

### 🔴 完全重复（indicator + condition_formal 均相同）

| 本章规则 | 历史规则 | indicator | condition | 建议 |
|---|---|---|---|---|
| R-IS-020 (Ch05) | R-IS-003 (Ch02) | 毛利率 | GP_rate < 0.20 | 建议删除本章规则 |

### 🟡 疑似重复（indicator 相同，condition 不同）

| 本章规则 | 历史规则 | indicator | 本章 condition | 历史 condition | 建议 |
|---|---|---|---|---|---|
| R-IS-021 (Ch05) | R-IS-007 (Ch03) | 毛利率 | 连续下降3年 | 单年低于20% | 请判断：保留两条 / 合并 / 删除一条 |

### 🟢 无重复

本章其余 {count} 条规则未检测到跨章节重复。
```

**用户的操作**：
- 对每个疑似重复对做决策：`❌ 删除` / `🔄 合并到 R-XX-NNN` / `✅ 保留两条`
- 如无重复，回复 `去重 ✅` 即可

**我的操作**：
1. 根据用户决策更新 `build-skills/rules-reviewed/chNN.json`（删除或合并规则）
2. 更新 `state.json` 中该章 status 为 `deduped`
3. 输出统计：
   ```
   第 N 章去重完成
   ├─ 完全重复: 2 条（已删除）
   ├─ 疑似重复: 1 条（用户决定保留）
   ├─ 无重复: 15 条
   └─ 最终规则数: 16
   ```
4. 提示："准备好第 M 章吗？或所有章节都完成了？"

> **详细协议见** [review-protocol.md](./references/review-protocol.md) 的「Phase C½ 去重审核协议」部分。

## Phase D: Assemble（组装目标 Skill）

**触发条件**：所有章节 status=`deduped`

**用户的操作**：
```
开始组装
```

**我的操作**：
1. 合并所有 `rules-reviewed/chNN.json` → `build-skills/rules-final.json`
2. 按 `frequency_hint` 和 `severity` 分层
3. 按 category 分桶，为每个 category **启动 subagent** 生成 reference 文件（subagent 是同步的，依次执行）
4. 主 agent 生成 SKILL.md（路由表 + 决策树 + 速查表 + 红旗信号）
5. 生成分析报告模板
6. 汇总所有 subagent 输出，组装完整的目录结构

> **为什么 reference 生成用 subagent？** 每个 reference 只处理自己 category 的规则子集，用 subagent 隔离 context 可以避免 6 个文件的内容互相干扰。每个 subagent 只需接收该 category 的规则 JSON + [assembly-templates.md](./references/assembly-templates.md) 中的模板。当前 subagent 不支持并行，依次执行；不支持指定模型，继承主会话模型。

**输出物**：
```
.github/skills/financial-report-analysis/
├── SKILL.md
├── references/
│   ├── balance-sheet.md
│   ├── income-statement.md
│   ├── cash-flow-statement.md
│   ├── financial-ratios.md
│   ├── red-flags.md
│   ├── industry-templates.md
│   └── analysis-frameworks.md
├── assets/
│   └── analysis-report-template.md
└── 文件清单
```

## 防失控机制

1. **Schema 校验**：每次 Extract 后自检 JSON 合法性，不合法重新生成
2. **引文校验**：`source.excerpt` 必须在原章节中找到（子字符串匹配）
3. **ID 唯一性**：跨章节 ID 冲突自动重编号
4. **审核通过前不进 Phase D**：防止未审核规则污染最终 Skill
5. **中间产物保留**：`build-skills/` 不删除，支持回溯和迭代修正
6. **跨章去重**：Phase C½ 由用户逐条确认重复/合并/保留，不依赖 LLM 自动判断
7. **state.json 恢复**：对话中断后从 state.json 恢复进度，不从对话历史推断
8. **置信度分级审核**：高 confidence (>0.85) 默认 ✅，低 confidence (<0.6) 强制用户确认

## 快速查阅

- **规则 Schema 定义**：[rule-schema.md](./references/rule-schema.md)
- **抽取 Prompt 模板**：[extraction-prompt.md](./references/extraction-prompt.md)
- **审核协议**：[review-protocol.md](./references/review-protocol.md)
- **去重协议**：[review-protocol.md](./references/review-protocol.md)（Phase C½ 部分）
- **组装说明**：[assembly-templates.md](./references/assembly-templates.md)

## 关键文件路径

| 文件 | 用途 |
|------|------|
| `build-skills/state.json` | 工作流状态文件（每次启动先读） |
| `build-skills/chapters/chNN.md` | 原始章节 Markdown |
| `build-skills/rules-raw/chNN.json` | LLM 抽取的规则（待审核） |
| `build-skills/rules-reviewed/chNN.json` | 人工审核后的规则（已批准） |
| `build-skills/rules-final.json` | 全章节合并的最终规则库 |

## 工作流示例

**Round 1**
- 你：第 1 章，文件路径 `/path/to/chapter1.md`
- 我：[Ingest + Extract] 第 1 章 18 条规则已提取，进入审核阶段...
- 我：[Review 表格] 显示 18 条规则，等待反馈

**Round 2**
- 你：`R-001 ✅, R-002 ✏️ 阈值改为 15%, R-003 ❌ 删除`
- 我：[Apply] 修改应用完成，第 1 章 17 条规则已审核通过（首章无去重，直接标记 deduped）
- 我：准备好第 2 章吧

**Round 3**
- 你：第 2 章，文件路径 `/path/to/chapter2.md`
- 我：[Ingest + Extract + Review] ... 审核完成
- 我：[Dedup] 检测到 2 条与第 1 章疑似重复，请确认...

**Round 4**
- 你：`R-IS-020 ❌, R-IS-021 ✅ 保留两条`
- 我：[Dedup 完成] 删除 1 条，保留 1 条，第 2 章 deduped

**Round N**
- 你：所有章节反馈完成
- 你：`开始组装`
- 我：[Assemble] 生成 `financial-report-analysis/` 完整目录，共 142 条规则

---

**准备好了吗？提供第一章开始吧！**
