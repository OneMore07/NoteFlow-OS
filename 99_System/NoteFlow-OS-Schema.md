---
type: system
created: 2026-04-18
updated: 2026-05-28
tags: [schema, 规则, NoteFlow-OS]
---
# NoteFlow-OS Schema — 治理规则

> 本文件是 NoteFlowOS 的唯一权威规则来源。所有 AI 执行前必须先读本文件对应章节。

---

## §1 目录结构与职责

### 1.1 目录一览

```
00_Inbox/           — 捕获区：剪藏、速记、Idea（子目录 Idea/）
10_Journal/
  ├── 00_YEAR/      — 年度回顾
  └── 01_WEEK/      — 周计划 + 周报（成对出现）
20_Projects/        — 交付物：分析报告、PRD、汇报稿
30_Wiki/
  ├── Articles/     — 深度专题（AI 编译自 Sources）
  └── Concepts/     — 原子概念卡片
40_Sources/
  └── Feeds/        — 原始资讯/Newsletter（只增不改）
99_System/
  ├── 模板/          — 笔记模板
  └── skills/        — Skill 清单与系统说明
skills/              — Skill 定义文件
```

### 1.2 知识流向

```
00_Inbox  ──compile──▶  40_Sources  ──compile──▶  30_Wiki
                │
                └──compile──▶  20_Projects
```

- `00_Inbox` 是原始捕获，不做知识加工
- `40_Sources` 存放原始素材，只增不改
- `20_Projects` 存放加工中的交付物
- `30_Wiki` 是最终提炼结果，AI 持续编译维护

### 1.3 Inbox 路由表

| 内容类型 | 目标目录 |
|---|---|
| 资讯剪藏 / Newsletter | `40_Sources/Feeds/YYYY-MM/` |
| 研究原材料 | `40_Sources/<主题>/` |
| 核心洞察 / 发现 | `20_Projects/<项目>/` 或新建 insight 笔记 |
| 概念定义 | `30_Wiki/Concepts/` |
| 深度分析 | `30_Wiki/Articles/` |
| 会议记录 | `20_Projects/<项目>/` |

---

## §2 笔记类型注册表

### 2.1 核心类型（13 种）

| type | 存放位置 | 说明 |
|---|---|---|
| `inbox` | 00_Inbox/ | 未处理捕获 |
| `project` | 20_Projects/ | 进行中交付物 |
| `article` | 30_Wiki/Articles/ | 深度专题 |
| `concept` | 30_Wiki/Concepts/ | 原子概念 |
| `insight` | 20_Projects/ 或 30_Wiki/ | 关键洞察 |
| `weekly-todo` | 10_Journal/01_WEEK/ | 周计划 |
| `weekly-report` | 10_Journal/01_WEEK/ | 周总结 |
| `yearly-report` | 10_Journal/00_YEAR/ | 年度回顾 |
| `weekly-ai-summary` | 10_Journal/01_WEEK/ | AI 汇总摘要 |
| `source` | 40_Sources/ | 原始素材 |
| `curation` | 40_Sources/Feeds/ | 策展摘要 |
| `index` | 各文件夹根目录 | 索引文件 |
| `system` | 99_System/ | 系统配置/规则 |

### 2.2 扩展类型（按需使用）

| type | 说明 |
|---|---|
| `research` | 深度研究报告（/research 产出） |
| `meeting-notes` | 会议记录 |
| `analysis-notes` | 分析过程记录 |
| `knowledge` | 结构化知识整理 |

### 2.3 各类型必填字段

**inbox**
```yaml
type: inbox
created: YYYY-MM-DD
status: unprocessed
tags: []
```

**project**
```yaml
type: project
title: 项目名称
created: YYYY-MM-DD
status: active
area: work
tags: []
```

**insight**
```yaml
type: insight
created: YYYY-MM-DD
area: work
project: "[[关联项目名]]"
tags: []
```

**article / concept**
```yaml
type: article      # 或 concept
created: YYYY-MM-DD
tags: []
```

**weekly-todo**
```yaml
type: weekly-todo
created: YYYY-MM-DD
week: YYYY-WNN
```

**weekly-report**
```yaml
type: weekly-report
created: YYYY-MM-DD
week: YYYY-WNN
```

**yearly-report**
```yaml
type: yearly-report
created: YYYY-MM-DD
year: YYYY
```

**source / curation**
```yaml
type: source       # 或 curation
created: YYYY-MM-DD
url:               # 可选
tags: []
```

---

## §3 Frontmatter 规范

### 3.1 格式规则

- `---` 后紧接第一个字段，不留空行
- `created` 必须为 `YYYY-MM-DD` 格式，用系统命令 `date +%Y-%m-%d` 获取
- `tags` 为数组，空时写 `[]`，不写 `null`
- 字符串值如含特殊字符用双引号包裹

### 3.2 枚举值表

| 字段 | 合法值 |
|---|---|
| `status`（inbox） | `unprocessed` \| `processed` \| `migrated` |
| `status`（project） | `active` \| `paused` \| `done` |
| `area` | `work` \| `personal` |
| `priority` | `high` \| `medium` \| `low` |

### 3.3 严禁事项

- `area` 字段禁止使用 Wikilink（`area: "[[领域名称]]"` 是错误写法）
- `type` 字段值必须来自 §2 枚举，不能自创
- 不允许用 `{{date:YYYY-MM-DD}}` 模板变量作为最终值提交

---

## §4 交叉链接规则

### 4.1 何时链接

- 新建笔记必须至少链接 1 个已有笔记
- 提及已存在的概念/项目/人物时，用 `[[NoteName]]` 链接
- 洞察笔记必须链接其来源项目

### 4.2 何时追加而非新建

- 搜索到同主题笔记 → 追加到该笔记，不新建
- 同一周的 weekly-todo/weekly-report → 追加到现有文件

### 4.3 去重流程

1. 创建笔记前，用笔记标题/关键词搜索
2. 找到相关笔记 → 追加内容 + 更新 `modified` 字段
3. 未找到 → 新建笔记，按 §2 补全 frontmatter

### 4.4 链接格式

- 同名文件用全路径：`[[30_Wiki/Concepts/概念名]]`
- 通常情况用短名：`[[概念名]]`
- 带别名：`[[概念名|显示文字]]`

---

## §5 索引维护规则

### 5.1 索引文件列表

| 文件 | type | 维护职责 |
|---|---|---|
| `20_Projects/00_索引.md` | index | 全部项目状态 |
| `30_Wiki/00_Wiki索引.md` | index | 全部文章+概念 |
| `40_Sources/00_索引.md` | index | 源文件夹+资讯存档 |

### 5.2 索引格式

```markdown
---
type: index
created: YYYY-MM-DD
---
# [文件夹名] 索引

## 分类1
- [[笔记名]] — 一句话描述

## 分类2
- [[笔记名]] — 一句话描述
```

### 5.3 触发时机

- 新建或归档笔记后，更新对应索引文件
- 运行 `/reindex` 全量重建三个索引
- 每周运行 `/hello-day` 时检查索引完整性

---

## §6 编译规则

### 6.1 Inbox 状态流转

```
unprocessed  ──用户标记──▶  processed  ──/compile──▶  migrated
     │                                                      │
  AI 不处理                                          源文件保留，
                                                    status 更新为 migrated
```

**规则：**
- AI 只处理 `status: processed` 的 inbox 笔记
- 处理完成后将 `status` 改为 `migrated`，不删除原文件
- `status: unprocessed` 的文件 AI 一律跳过

### 6.2 编译执行步骤

`/compile` 的标准执行顺序：

1. **扫描** `00_Inbox/` 找出所有 `status: processed` 的文件
2. **判断路由**：按 §1.3 路由表判断每条笔记的目标目录
3. **去重检查**：按 §4.3 流程搜索目标目录是否有同主题笔记
4. **写入**：
   - 有同主题笔记 → 追加内容
   - 无同主题笔记 → 新建笔记（按对应类型模板）
5. **更新 status**：将 inbox 笔记的 `status` 改为 `migrated`
6. **更新索引**：如有新建笔记，更新对应索引文件

### 6.3 编译判断原则

| 判断标准 | 行动 |
|---|---|
| 内容为单一事实/数据点 | → `30_Wiki/Concepts/` 新概念或追加已有概念 |
| 内容为分析过程/推导 | → `20_Projects/` 对应项目 |
| 内容为资讯/外部文章 | → `40_Sources/Feeds/` |
| 内容可提炼为通用知识 | → `30_Wiki/Articles/` |
| 内容为会议记录 | → `20_Projects/<项目>/` |

### 6.4 编译原则

- 不修改 `40_Sources/` 中的文件
- 一次 compile 处理全部 processed 笔记，不分批
- 新建笔记必须符合 §2 frontmatter 规范

---

## §7 Wiki 维护规范

### 7.1 Articles 写作标准

- **触发条件**：同一主题在 Sources/Projects 中出现 ≥3 次，或有明确综合需求
- **结构**：背景 → 核心内容 → 数据/案例 → 结论/启示 → 相关链接
- **长度**：500-2000 字，不强求完整，可持续迭代
- **来源标注**：末尾 `## 来源` 列出所有 `[[Source笔记]]`

### 7.2 Concepts 写作标准

- **原则**：一个概念一个文件，保持原子化
- **结构**：定义 → 要点 → 示例 → 相关概念
- **长度**：100-500 字，简洁为主
- **链接**：`## 相关概念` 必须链接至少 1 个已有概念

### 7.3 Wiki 生命周期

```
草稿（draft）→ 活跃（active）→ 成熟（stable）→ 归档（archived）
```

- 初次编译产出为草稿，无需完整
- 每次 `/compile` 可能追加内容，状态自然演进
- 超过 6 个月未更新的笔记标记为 stable

---

## §8 健康检查规则

`/lint` 执行时检查以下项目：

| 检查项 | 严重程度 | 自动修复 |
|---|---|---|
| 笔记缺少 `type` 字段 | 🔴 严重 | 否，需人工补 |
| 笔记缺少 `created` 字段 | 🔴 严重 | 可用文件创建时间填充 |
| `area` 字段含 Wikilink | 🔴 严重 | 自动改为 `work` |
| `type` 值不在枚举列表 | 🔴 严重 | 否，需人工确认 |
| Inbox 笔记 status=unprocessed 超过 7 天 | 🟡 警告 | 否，提醒用户 |
| 死链（链接目标不存在） | 🟡 警告 | 否，列出清单 |
| 孤立笔记（无任何入链） | 🟡 警告 | 否，建议补链 |
| 索引文件缺少条目 | 🟡 警告 | 运行 `/reindex` 修复 |
| 文件名含非法字符 | 🟠 提示 | 否，列出清单 |

### 8.1 Lint 报告格式

```markdown
## Lint 报告 — YYYY-MM-DD

### 🔴 严重（N 项）
- [文件名](路径): 问题描述

### 🟡 警告（N 项）
- [文件名](路径): 问题描述

### 🟠 提示（N 项）
- [文件名](路径): 问题描述

---
**总计**：N 个文件，M 个问题
```

---

## §9 与 Skill 的协同

| Skill | 读取章节 | 写入位置 |
|---|---|---|
| `/hello-day` | §1, §5, §6 | 10_Journal/01_WEEK/ |
| `/compile` | §1.3, §4, §6 | 40_Sources/, 20_Projects/, 30_Wiki/ |
| `/distill` | §2, §3, §4 | 30_Wiki/, 20_Projects/ |
| `/reindex` | §5 | 各文件夹根目录索引文件 |
| `/lint` | §2, §3, §8 | 仅读，输出报告 |
| `/ai-curation` | §2（curation 类型）, §3 | 40_Sources/Feeds/ |
| `/research` | §2（research 类型）, §3, §7 | 40_Sources/ 或 30_Wiki/ |
| `/import` | §1.3, §2（source 类型）, §3 | 40_Sources/ |

---

## §10 命名约定

### 10.1 文件名规则

| 场景 | 格式 | 示例 |
|---|---|---|
| 普通笔记 | 描述性标题，用连字符或空格 | `首页策略分析.md` |
| Inbox 剪藏 | `MMDD-标题` | `0528-ChatGPT新功能.md` |
| 周文件 | `YYYY-WNN` | `2025-W22.md` |
| 年度文件 | `YYYY-Annual` | `2025-Annual.md` |
| 索引文件 | `00_索引.md` | `00_索引.md` |

### 10.2 标签规范

- 标签用小写，多词用连字符：`ai-tools`，不用驼峰
- 不要创建过于宽泛的标签（如 `work`、`important`）
- 优先用 `area` + `type` 字段替代标签分类

### 10.3 文件夹命名

- 项目子目录：直接用项目名（中文可以），不加前缀
- Sources 子目录：按主题命名，如 `AI产品/`、`竞品分析/`
- 不用数字前缀（已有的顶级目录除外）
