# Agent Instructions — NoteFlowOS

NoteFlowOS is an AI-powered knowledge management system built on Obsidian. It follows a structured folder model with a weekly journal workflow at its core. This file is read by Claude Code, OpenAI Codex, GitHub Copilot, Cursor, 通义千问 (Tongyi), Kimi, MiniMax, and other AI coding assistants.

---

## 1 Directory Structure

```
00_Inbox/           — Capture zone: clippings, quick notes, ideas
10_Journal/
  ├── 00_YEAR/      — Yearly review files
  └── 01_WEEK/      — Weekly todo + weekly report pairs
20_Projects/        — Active deliverables: analyses, PRDs, reports
30_Wiki/
  ├── Articles/     — Deep-dive topics (AI-compiled from sources)
  └── Concepts/     — Atomic concept definitions
40_Sources/
  └── Feeds/        — Raw feeds, newsletters, clippings (append-only)
99_System/
  ├── 模板/         — Note templates
  └── skills/       — Skill catalog and system docs
skills/             — Skill definition files
```

**Knowledge flow:** `00_Inbox → 40_Sources → 20_Projects → 30_Wiki`

---

## 2 Frontmatter Rules

Every note **must** include `type` and `created`. Never leave a blank line between `---` and the first frontmatter field.

```yaml
---
type: <see enum below>
created: YYYY-MM-DD
---
```

### Type Enum

| type | location | purpose |
|------|----------|---------|
| `inbox` | 00_Inbox/ | unprocessed capture |
| `project` | 20_Projects/ | active deliverable |
| `article` | 30_Wiki/Articles/ | deep-dive topic |
| `concept` | 30_Wiki/Concepts/ | atomic concept |
| `insight` | 20_Projects/ or 30_Wiki/ | key finding |
| `weekly-todo` | 10_Journal/01_WEEK/ | weekly task list |
| `weekly-report` | 10_Journal/01_WEEK/ | weekly summary |
| `yearly-report` | 10_Journal/00_YEAR/ | annual review |
| `weekly-ai-summary` | 10_Journal/01_WEEK/ | AI-curated digest |
| `source` | 40_Sources/ | raw source material |
| `curation` | 40_Sources/Feeds/ | curated news/product digest |
| `index` | folder root | folder index file |
| `system` | 99_System/ | system config/rules |

### Per-Type Required Fields

**inbox:**
```yaml
type: inbox
created: YYYY-MM-DD
status: unprocessed   # unprocessed | processed | migrated
tags: []
```

**project:**
```yaml
type: project
created: YYYY-MM-DD
status: active        # active | paused | done
area: work            # work | personal
tags: []
```

**insight:**
```yaml
type: insight
created: YYYY-MM-DD
area: work            # work | personal  — plain text, NOT a wikilink
project: "[[Project Name]]"
tags: []
```

**article / concept:**
```yaml
type: article         # or: concept
created: YYYY-MM-DD
tags: []
```

---

## 3 Core Rules

1. **Language:** Respond and generate files in the language the user is writing in. Default to Chinese for Chinese-speaking users.
2. **Wikilinks:** Use `[[NoteName]]` liberally. Every new note must link to at least one existing note.
3. **Dedup first:** Before creating a note, search for an existing one. Append to existing rather than creating a duplicate.
4. **Sources are append-only:** Never edit files in `40_Sources/`. Only add new files.
5. **Inbox flow:** `status: unprocessed → processed → migrated`. Only process notes with `status: processed`.
6. **area field:** Must be plain text (`work` or `personal`). Never use a wikilink in this field.
7. **Date format:** Always use actual system date (`date +%Y-%m-%d`). Do not use template placeholders as final values.

---

## 4 Inbox Routing

When `/compile` runs, route processed inbox notes by content type:

| Content type | Destination |
|---|---|
| News / article clipping | `40_Sources/Feeds/YYYY-MM/` |
| Research material | `40_Sources/<topic>/` |
| Key insight / finding | `20_Projects/<project>/` or new insight note |
| Concept definition | `30_Wiki/Concepts/` |
| Deep analysis | `30_Wiki/Articles/` |
| Meeting notes | `20_Projects/<project>/` |

---

## 5 Skills

Invoke skills by name in your AI assistant. Each skill has a `SKILL.md` definition in `skills/<skill-name>/`.

| Skill | Trigger | What it does |
|---|---|---|
| `/hello-day` | Morning | Create or update today's weekly-todo, carry over incomplete tasks, check stale inbox |
| `/compile` | Anytime | Process `status: processed` inbox items → route to 40_Sources / 20_Projects / 30_Wiki |
| `/distill` | After conversation | Extract durable notes (insight / article / concept) from conversation history |
| `/reindex` | Weekly | Rebuild index files for 20_Projects, 30_Wiki, 40_Sources |
| `/lint` | Weekly | Health check: missing frontmatter, dead links, orphan notes, stale inbox |
| `/ai-curation` | Daily/Weekly | Gather AI news + products → structured digest in 40_Sources/Feeds/ |
| `/research` | On demand | Multi-round deep research on a topic → structured note in 40_Sources/ or 30_Wiki/ |
| `/import` | On demand | Convert a file (PDF/Word/HTML) to Markdown → place in 40_Sources/ with frontmatter |

---

## 6 Index Files

Each major folder has an index file at its root:

- `20_Projects/00_索引.md` — lists all active/paused/done projects
- `30_Wiki/00_Wiki索引.md` — lists all articles and concepts
- `40_Sources/00_索引.md` — lists source folders and feed archives

Index files have `type: index`. Run `/reindex` to rebuild them.

---

## 7 File Naming

- Default: descriptive slug in the user's primary language
- Inbox clippings: `MMDD-title` prefix (e.g., `0528-ChatGPT发布新功能.md`)
- Weekly files: `YYYY-WNN` format (e.g., `2025-W22`)
- Yearly files: `YYYY-Annual`
- System files: no special prefix

---

## 8 Schema Reference

Full governance rules are in `99_System/NoteFlow-OS-Schema.md`. That file defines:
- Complete type registry with required/optional fields
- Cross-linking rules
- Compile judgment criteria
- Wiki writing standards
- Health check severity table
- Skill ↔ schema section mapping
