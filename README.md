# NoteFlowOS

> An AI-powered knowledge management system built on Obsidian.
> One-directional knowledge flow. Weekly review rhythm. AI handles the routing — you handle the thinking.

[中文说明](./README_CN.md)

---

## How knowledge flows

```
 ┌─────────────┐
 │  00_Inbox   │  ← capture anything here (clippings, ideas, notes)
 └──────┬──────┘
        │  /compile
        ▼
 ┌─────────────────────────────────────┐
 │          40_Sources                 │  ← raw material, append-only
 │   Feeds/  │  <topic>/  │  research/ │
 └──────┬────┴────────────┴────────────┘
        │  /compile
        ▼
 ┌──────────────┐     ┌──────────────┐
 │ 20_Projects  │     │   30_Wiki    │  ← distilled knowledge
 │  analyses    │     │  Articles/   │
 │  PRDs        │     │  Concepts/   │
 └──────────────┘     └──────────────┘
```

**Capture → Compile → Distill → Review.** The AI routes, links, and maintains indexes. You focus on thinking.

---

## Directory structure

```
00_Inbox/           Capture zone (clippings, quick notes, ideas)
10_Journal/
  ├── 00_YEAR/      Yearly reviews
  └── 01_WEEK/      Weekly todo + weekly report (always paired)
20_Projects/        Active deliverables (analyses, PRDs, reports)
30_Wiki/
  ├── Articles/     Deep-dive topics (AI-compiled from sources)
  └── Concepts/     Atomic concept definitions
40_Sources/
  └── Feeds/        Raw feeds and newsletters (append-only)
99_System/
  ├── 模板/         Note templates
  └── skills/       Skill catalog and system docs
skills/             Skill definitions
```

---

## Skills

Each skill has a `SKILL.md` in `skills/<name>/`. Invoke by name in your AI assistant.

| Skill | When | What it does |
|---|---|---|
| `/hello-day` | Morning | Create weekly-todo, carry over tasks, check stale inbox |
| `/compile` | Anytime | Route `processed` inbox notes → Sources / Projects / Wiki |
| `/distill` | After conversation | Extract durable notes (insight / article / concept) from chat |
| `/reindex` | Weekly | Rebuild index files for Projects, Wiki, Sources |
| `/lint` | Weekly | Health check: missing frontmatter, dead links, orphan notes |
| `/ai-curation` | Daily/Weekly | Gather AI news + product updates → structured digest in Sources |
| `/research` | On demand | Multi-round deep research → structured note in Sources or Wiki |
| `/import` | On demand | Convert PDF/Word/HTML → Markdown in Sources |
| `/obsidian-markdown` | On demand | Handle Obsidian-specific Markdown syntax |
| `/obsidian-bases` | On demand | Handle `.base` database files |
| `/json-canvas` | On demand | Handle `.canvas` visual layout files |

---

## Templates

Located in `99_System/模板/`:

| Template | Type | Use for |
|---|---|---|
| `Inbox_Template.md` | inbox | Quick captures |
| `Project_Template.md` | project | New deliverable |
| `Insight_Template.md` | insight | Key finding |
| `Wiki_Template.md` | concept | Atomic concept |
| `Content_Template.md` | article | Deep-dive topic |
| `Weekly_Todo.md` | weekly-todo | Week planning |
| `Weekly_Report.md` | weekly-report | Week summary |
| `Yearly_Report.md` | yearly-report | Annual review |

---

## Inbox status flow

```
unprocessed  ──(you mark)──▶  processed  ──(/compile)──▶  migrated
     │                                                          │
  AI skips                                             original kept,
                                                       status updated
```

The AI only processes notes with `status: processed`. It never deletes inbox files — it updates the status to `migrated` and writes content to the destination.

---

## Frontmatter rules

Every note requires `type` + `created`. No blank line after `---`.

```yaml
---
type: concept
created: 2025-05-28
tags: []
---
```

Full type enum and field rules: `99_System/NoteFlow-OS-Schema.md`

---

## AI agent compatibility

`AGENTS.md` in the repo root is read by all major AI assistants:

| Tool | How |
|---|---|
| **Claude Code** | Auto-loaded on session start |
| **GitHub Copilot** | Auto-loaded as workspace context |
| **OpenAI Codex** | Native AGENTS.md support |
| **Cursor** | Auto-loaded as project rules |
| **通义千问 / Tongyi** | Paste `AGENTS.md` content into system prompt |
| **Kimi** | Paste `AGENTS.md` content into system prompt |
| **MiniMax** | Paste `AGENTS.md` content into system prompt |

---

## Getting started

```bash
# 1. Clone into your Obsidian vault folder
git clone https://github.com/OneMore07/NoteFlowOS.git

# 2. Open the folder as an Obsidian vault

# 3. Set 99_System/模板/ as your templates folder in Obsidian settings

# 4. Start with /hello-day in your AI assistant
```

---

## Design philosophy

NoteFlowOS is built on three ideas borrowed from proven knowledge systems:

**1. Unidirectional flow (from Zettelkasten)**
Knowledge should move in one direction: raw input → processed source → refined output. Mixing these layers creates chaos. NoteFlowOS enforces the separation structurally.

**2. Project + resource separation (from PARA)**
Active work lives in Projects. Reference material lives in Sources. The Wiki is your permanent knowledge base — built by AI from sources over time, not curated manually.

**3. Capture without friction (from Building a Second Brain)**
The Inbox is deliberately opinionated: capture anything, process later. The weekly review rhythm (hello-day + weekly report) forces regular processing without making it feel like a chore.

The AI layer adds a fourth idea: **routing as a habit**. Instead of deciding where things go at capture time, you mark notes as `processed` and let `/compile` route them according to schema rules. This decouples capturing from organizing.

---

## Acknowledgements

- **Tiago Forte** — [PARA Method](https://fortelabs.com/blog/para/) and [Building a Second Brain](https://buildingasecondbrain.com/)
- **Niklas Luhmann** — Zettelkasten, the original linked note system
- **Obsidian** — The vault interface that makes this possible
- **Microsoft markitdown** — Powers the `/import` skill's PDF/Word conversion

---

## License

MIT
