# NoteFlowOS

> 基于 Obsidian 的 AI 驱动知识管理系统。
> 单向知识流动 + 周复盘节奏 + AI 路由，让你专注于思考本身。

[English README](./README.md)

---

## 知识如何流动

```
 ┌─────────────┐
 │  00_Inbox   │  ← 所有内容的入口（剪藏、想法、速记）
 └──────┬──────┘
        │  /compile
        ▼
 ┌─────────────────────────────────────┐
 │          40_Sources                 │  ← 原始素材，只增不改
 │   Feeds/  │  <主题>/  │  research/  │
 └──────┬────┴───────────┴─────────────┘
        │  /compile
        ▼
 ┌──────────────┐     ┌──────────────┐
 │ 20_Projects  │     │   30_Wiki    │  ← 提炼后的知识
 │  分析报告    │     │  Articles/   │
 │  PRD 文档    │     │  Concepts/   │
 └──────────────┘     └──────────────┘
```

**捕获 → 编译 → 提炼 → 复盘。** AI 负责路由、链接、索引维护，你专注于思考本身。

---

## 目录结构

```
00_Inbox/           捕获区（剪藏、速记、Idea）
10_Journal/
  ├── 00_YEAR/      年度回顾
  └── 01_WEEK/      周计划 + 周报（成对出现）
20_Projects/        进行中的交付物（分析报告、PRD、汇报）
30_Wiki/
  ├── Articles/     深度专题（AI 从 Sources 编译而来）
  └── Concepts/     原子概念卡片
40_Sources/
  └── Feeds/        原始资讯 / Newsletter（只增不改）
99_System/
  ├── 模板/          笔记模板
  └── skills/        Skill 清单与系统说明
skills/              Skill 定义文件
```

---

## Skills

每个 Skill 对应 `skills/<name>/SKILL.md`，在 AI 助手中直接输入名称调用。

| Skill | 使用时机 | 功能 |
|---|---|---|
| `/hello-day` | 每天早上 | 新建周计划、延续未完成任务、检查 Inbox 积压 |
| `/compile` | 随时 | 将 `processed` 状态的 inbox 路由到 Sources / Projects / Wiki |
| `/distill` | 对话结束后 | 从对话中提取持久笔记（洞察 / 文章 / 概念） |
| `/reindex` | 每周 | 重建 Projects、Wiki、Sources 的索引文件 |
| `/lint` | 每周 | 健康检查：缺失 frontmatter、死链、孤立笔记 |
| `/ai-curation` | 每天 / 每周 | 抓取 AI 资讯 + 产品动态 → Sources 结构化摘要 |
| `/research` | 按需 | 多轮深度研究 → 结构化研究笔记 |
| `/import` | 按需 | PDF/Word/HTML 转 Markdown 导入 Sources |
| `/obsidian-markdown` | 按需 | 处理 Obsidian 特有 Markdown 语法 |
| `/obsidian-bases` | 按需 | 处理 `.base` 数据库文件 |
| `/json-canvas` | 按需 | 处理 `.canvas` 可视化布局文件 |

---

## 模板

位于 `99_System/模板/`：

| 模板文件 | 类型 | 用途 |
|---|---|---|
| `Inbox_Template.md` | inbox | 快速捕获 |
| `Project_Template.md` | project | 新项目 |
| `Insight_Template.md` | insight | 关键洞察 |
| `Wiki_Template.md` | concept | 原子概念 |
| `Content_Template.md` | article | 深度专题 |
| `Weekly_Todo.md` | weekly-todo | 周计划 |
| `Weekly_Report.md` | weekly-report | 周总结 |
| `Yearly_Report.md` | yearly-report | 年度回顾 |

---

## Inbox 状态流转

```
unprocessed  ──（你来标记）──▶  processed  ──（/compile）──▶  migrated
     │                                                              │
  AI 跳过                                                   原文件保留，
                                                            status 更新
```

AI 只处理 `status: processed` 的笔记。处理完成后将 status 改为 `migrated`，**不删除**原文件。

---

## Frontmatter 规范

每个笔记必须包含 `type` 和 `created`，`---` 后不留空行。

```yaml
---
type: concept
created: 2025-05-28
tags: []
---
```

完整类型枚举和字段规则见 `99_System/NoteFlow-OS-Schema.md`。

---

## AI 工具兼容性

仓库根目录的 `AGENTS.md` 可被各大 AI 工具读取：

| 工具 | 读取方式 |
|---|---|
| **Claude Code** | 会话启动时自动读取 |
| **GitHub Copilot** | 作为工作区上下文自动读取 |
| **OpenAI Codex** | 原生支持 AGENTS.md |
| **Cursor** | 作为项目规则自动读取 |
| **通义千问** | 将 AGENTS.md 内容粘贴至系统提示词 |
| **Kimi** | 将 AGENTS.md 内容粘贴至系统提示词 |
| **MiniMax** | 将 AGENTS.md 内容粘贴至系统提示词 |

---

## 快速开始

```bash
# 1. 克隆到你的 Obsidian vault 目录
git clone https://github.com/OneMore07/NoteFlowOS.git

# 2. 用 Obsidian 打开该文件夹作为 Vault

# 3. 在 Obsidian 设置中将 99_System/模板/ 设为模板文件夹

# 4. 在 AI 助手中输入 /hello-day 开始第一天
```

---

## 设计理念

NoteFlowOS 借鉴了三套经过验证的知识管理方法：

**1. 单向流动（来自 Zettelkasten）**
知识应该单向流动：原始输入 → 处理后的素材 → 精炼输出。混合这几层会造成混乱。NoteFlowOS 通过目录结构强制隔离。

**2. 项目与资源分离（来自 PARA 方法）**
进行中的工作放 Projects，参考资料放 Sources，Wiki 是你的永久知识库——由 AI 从 Sources 持续编译，而非手动整理。

**3. 无摩擦捕获（来自 Building a Second Brain）**
Inbox 故意设计得很宽泛：先捕获，后处理。周复盘节奏（hello-day + 周报）强制定期整理，但不会让人感到负担。

AI 层增加了第四个理念：**路由即习惯**。捕获时不需要决定东西放哪里，只需将笔记标记为 `processed`，让 `/compile` 按 Schema 规则自动路由。捕获与整理彻底解耦。

---

## 致谢

- **Tiago Forte** — [PARA 方法](https://fortelabs.com/blog/para/) 与 [Building a Second Brain](https://buildingasecondbrain.com/)
- **Niklas Luhmann** — Zettelkasten，最早的卡片链接笔记系统
- **Obsidian** — 让这一切成为可能的 Vault 工具
- **Microsoft markitdown** — 为 `/import` Skill 提供 PDF/Word 转换能力

---

## License

MIT
