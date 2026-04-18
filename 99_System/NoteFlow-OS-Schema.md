---
type: system
created: 2026-04-18
updated: 2026-04-18
tags: [schema, 规则, noteflow-os]
---
# NoteFlow OS Schema

> 这份文件定义 NoteFlow OS 的目录契约、笔记类型和工作流边界。

## 1 目录结构

```text
00_Inbox
10_Journal
20_Projects
30_Wiki
40_Sources
99_System
```

### 1.1 目录职责

| 目录 | 放什么 | 不放什么 |
|------|------|------|
| `00_Inbox` | 待处理内容、线索、速记、网页剪藏 | 已整理完成的内容 |
| `10_Journal` | 周计划、周更新、周归档、年度索引 | 项目交付物、知识百科 |
| `20_Projects` | 我的项目产出与推进记录 | 外部源文档 |
| `30_Wiki` | 可复用知识、方法论、概念 | 一次性项目草稿 |
| `40_Sources` | 外部原始材料、外部信息整理结果 | 我的分析结论 |
| `99_System` | 规则、模板、配置 | 业务内容 |

### 1.2 知识流向

```text
入口路径
00_Inbox
  -> 40_Sources
  -> 20_Projects
  -> 30_Wiki

直接资料路径
40_Sources
  -> 20_Projects
  -> 30_Wiki

时间推进层
10_Journal
  -> 维护周文件、周归档、年度索引
```

- `00_Inbox`：入口层，先接住网页剪藏、速记和还没决定归属的内容
- `40_Sources`：资料层，放外部原始材料、新闻整理结果和其他资料输入
- `20_Projects`：工作层，放围绕具体目标推进的内容
- `30_Wiki`：知识层，放已经稳定下来、可以跨项目复用的文章、概念和方法
- `10_Journal`：时间层，用周文件、周归档和年度索引推动整个系统持续更新

### 1.3 `00_Inbox`：入口层

这里不是长期归档目录，而是统一入口。

适合放：

- Obsidian 官方 Web Clipper 剪进来的网页内容
- 临时想法
- 速记
- 还没决定归属的对话线索

原则：

- 先进入，再判断
- 不要求一开始就分好类
- 后续再流向 `40_Sources`、`20_Projects` 或 `30_Wiki`

### 1.4 `40_Sources`：原料层

这里放外部输入和未加工材料，也放已经整理过但仍属于“外部信息输入”的内容，例如：

- 转换后的 PDF / DOCX / PPTX / XLSX Markdown
- Newsletter 摘要
- AI 产品发布汇总
- AI 资讯整理结果
- 研究原文、参考文档、网页摘录

这一层的重点是保存可继续利用的原料和外部信号，而不是表达最终结论。

### 1.5 `20_Projects`：工作层

这里放围绕具体目标展开的工作内容，例如：

- 项目分析
- 交付物草稿
- 推进记录
- 决策和下一步行动

这一层把 `40_Sources` 中与当前任务直接相关的内容转成“我正在推进什么”。

### 1.6 `30_Wiki`：知识层

这里放已经沉淀为可复用知识的内容，例如：

- 跨项目可复用的文章
- 原子概念
- 方法论
- 稳定结论

这一层的目标是把项目中的经验和资料提炼成长期可复用的知识资产。

### 1.7 `10_Journal`：时间推进层

`10_Journal` 不负责替代项目目录和知识目录，它负责给整个系统提供“时间上的推进结构”。

`hello-day` 是每天进入系统时可以使用的主入口。它并不是一个只服务周维度的工具，而是把每天的推进动作沉淀到当前周文件中。

这样设计的原因是：很多任务会连续推进一周，与其把主流程拆成很多日文件，不如把一周内持续发生的推进、更新和整理放在同一个周文件里。

每天使用 `hello-day` 时，周文件通常会承接几件事：

- 承接上周未完成项
- 扫描活跃项目
- 更新本周重点和进展
- 顺手整理 `00_Inbox`、`40_Sources`、`30_Wiki` 中本周相关的内容
- 在周结束后完成归档，并维护年度索引

这套系统按周运行，而不是按日拆分主文件。原因是：

- 很多任务会连续推进一周，而不是在一天内闭环
- 周文件更适合承接未完成项、汇总项目变化和记录阶段进展
- 日常更新仍然可以写进周文件，不需要额外把主流程拆成大量日文件

约定如下：

- 当前周文件放在 `10_Journal/` 根目录
- 已结束周文件归档到 `10_Journal/01_WEEK/`
- 年度索引放在 `10_Journal/00_YEAR/`

### 1.8 判断原则

- 如果它是外部材料，优先放 `40_Sources`
- 如果它是正在推进的具体事项，优先放 `20_Projects`
- 如果它已经能跨项目复用，优先放 `30_Wiki`
- 如果它还没决定归属，先放 `00_Inbox`

## 2 笔记类型

所有笔记至少包含：

```yaml
---
type: <类型>
created: YYYY-MM-DD
---
```

### 2.1 核心类型

| type | 说明 | 典型目录 |
|------|------|------|
| `inbox` | 待处理条目 | `00_Inbox/` |
| `weekly-todo` | 周计划 / 周更新 | `10_Journal/` |
| `weekly-report` | 已归档周记录 | `10_Journal/01_WEEK/` |
| `weekly-ai-summary` | 周 AI 摘要 | `10_Journal/01_WEEK/` |
| `project` | 项目笔记 | `20_Projects/` |
| `article` | 长篇知识文章 | `30_Wiki/Articles/` |
| `concept` | 原子概念 | `30_Wiki/Concepts/` |
| `insight` | 洞察 | `30_Wiki/Articles/` |
| `source` | 原始资料 | `40_Sources/` |
| `curation` | AI 信息汇总摘要 | `40_Sources/Feeds/` |
| `index` | 索引页 | 各目录 |
| `system` | 系统说明 | `99_System/` |

### 2.2 常见额外字段

```yaml
updated: YYYY-MM-DD
status: unprocessed | processed | active | completed | archived | paused
area: work | personal
source: manual | compile | distill | curation | hello-day
tags: [tag1, tag2]
```

## 3 基本规则

- 所有文件统一使用中文内容
- frontmatter 的 `---` 后不留空行
- 新建笔记前先搜索，优先追加而不是重复创建
- 涉及现有知识时优先建立 `[[wikilink]]`
- `40_Sources` 放原料，`30_Wiki` 放总结

## 4 Workflow 约定

### 4.1 `hello-day`

负责 `10_Journal` 的主流程：

- 每天进入系统时作为主入口
- 创建 / 更新周文件
- 承接上周未完成项
- 归档上一周
- 生成 AI 摘要
- 维护年度索引

### 4.2 `compile`

负责知识编译与归位：

- 从 `00_Inbox` 和 `40_Sources` 提取知识
- 生成或更新 `30_Wiki`
- 把已处理材料移动到正确目录

### 4.3 `distill`

负责把对话成果沉淀到系统：

- 洞察
- 概念
- 项目决策
- 后续线索

### 4.4 `ai-curation`

负责把 AI 资讯、新闻和产品发布整理到 `40_Sources/Feeds/`。
