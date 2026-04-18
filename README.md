# NoteFlow OS

An AI-powered knowledge system for Obsidian that helps you organize source material, move projects forward, and turn outcomes into reusable knowledge.

It is not just a template repository and not just a bundle of tools. It is a working environment designed to stay readable, maintainable, and useful over time.

[中文说明](./README_CN.md)

## 1 What Problem This Solves

Most people do not fail because they lack a knowledge system. They fail because the system becomes harder to use as it grows.

The real problems usually look like this:

- source material, project work, quick notes, and reusable knowledge end up in different places
- AI can help with the work, but the results often stay trapped in chats and are hard to reuse later
- once the system gets bigger, it starts depending on personal memory instead of clear structure

NoteFlow OS is built to fix that, not by adding more complexity, but by putting the full cycle back into one system:

- capture incoming material
- turn useful inputs into active project work
- distill stable conclusions into reusable knowledge

The goal is that when you open the repository, you should immediately understand:

- what you are actively moving forward
- where new inputs should go
- what is already worth keeping long term

## 2 What Is In This Repo

```text
.
├── 00_Inbox
├── 10_Journal
│   ├── 00_YEAR
│   └── 01_WEEK
├── 20_Projects
├── 30_Wiki
│   ├── Articles
│   └── Concepts
├── 40_Sources
│   └── Feeds
├── 99_System
│   ├── skills
│   └── 模板
└── skills
```

Each folder has a clear role:

- `00_Inbox`: capture first, decide later, including web clips and loose inputs
- `10_Journal`: move the system forward through weekly planning, updates, archives, and yearly indexes
- `20_Projects`: active work tied to concrete goals
- `30_Wiki`: reusable knowledge that has already been distilled
- `40_Sources`: external source material and organized external information inputs
- `99_System`: rules, templates, docs, and the skill catalog
- `skills`: the public skill set used by this system

The system rules are defined in `99_System/NoteFlow-OS-Schema.md`.

## 3 How Knowledge Flows

### 3.1 Flow Structure

```text
Intake Path
00_Inbox
  -> 40_Sources
  -> 20_Projects
  -> 30_Wiki

Direct Source Path
40_Sources
  -> 20_Projects
  -> 30_Wiki

Time Layer
10_Journal
  -> weekly file, weekly archive, yearly index
```

- `00_Inbox`: the intake layer for web clips, quick notes, and anything that has not been sorted yet. The official Obsidian Web Clipper fits naturally here
- `40_Sources`: the source layer for external material, news summaries, and other research inputs
- `20_Projects`: the work layer for analysis, decisions, and deliverables tied to active goals
- `30_Wiki`: the knowledge layer for stable conclusions that can be reused later
- `10_Journal`: the time layer that keeps the other layers moving week by week

### 3.2 The Design Logic Of `10_Journal`

`10_Journal` is not just a planning folder. It is the weekly operating layer of the system.

`hello-day` is a daily entry point. You can use it every day to move work forward.

It writes into the current weekly file not because it is only a weekly tool, but because the weekly file is the best place to keep a continuous line of work together.

When you use `hello-day` during the day, it typically helps you:

- carry over unfinished work from the previous week
- scan active projects
- update priorities and progress for the current week
- clean up related content across `00_Inbox`, `40_Sources`, and `30_Wiki`
- archive finished weeks and keep the yearly index updated

The system uses weeks rather than days because most real work continues across multiple days. A weekly file is a better place to carry work forward, track progress, and keep the whole system aligned, while daily notes can still exist inside that weekly rhythm.

In this model:

- the current week stays in the root of `10_Journal/`
- completed weeks move into `10_Journal/01_WEEK/`
- yearly indexes live in `10_Journal/00_YEAR/`

## 4 Installation / Setup

### 4.1 Use It As A New Obsidian Vault

```bash
git clone git@github.com:OneMore07/noteflow-os.git noteflow-os
```

Then open the directory directly in Obsidian.

### 4.2 Copy The Skeleton Into An Existing Vault

Copy these directories into your current workspace:

- `00_Inbox`
- `10_Journal`
- `20_Projects`
- `30_Wiki`
- `40_Sources`
- `99_System`
- `skills`

This is usually the fastest way to adopt the system if you already have a working vault.

## 5 First Use

If this is your first time using the system, read the rules first and then start using it.

Recommended order:

1. open `99_System/NoteFlow-OS-Schema.md`
2. understand the folder roles, knowledge flow, and weekly journal rules
3. open `10_Journal/`
4. use `hello-day` to create or update the current weekly file
5. add one real input into `00_Inbox/`
6. use `compile` or `distill` to process the first item

If you use web clipping, the best first input is a real webpage clipped with the official Obsidian Web Clipper into `00_Inbox/`.

`hello-day` is the daily entry point into the system. You can use it every day to move work forward. Those daily updates are written into the current weekly file, so one week of continuous work stays in one place and remains easy to maintain.

The simplest way to understand `hello-day` is: "start today's work."

- when to use it: once each day when you open the system
- what it does: show what to move forward, write in the latest changes, and clean up the system as needed
- why it writes to the weekly file: because one week of continuous work is easier to maintain and review in one place

## 6 Core Skills

This system currently keeps 9 core skills, each tied to a clear problem:

- `hello-day`: use it each day to move work forward, scan projects, refresh summaries, and write those changes into the current weekly file and yearly index
- `compile`: turn source material and processed inputs into project notes and reusable knowledge
- `distill`: turn valuable outcomes from a conversation or analysis into durable notes
- `reindex`: rebuild index pages after structural changes
- `lint`: inspect the system for broken links, missing metadata, and stale content
- `ai-curation`: organize external AI information sources into a usable feed
- `obsidian-markdown`: handle Obsidian Markdown files
- `obsidian-bases`: handle `.base` files
- `json-canvas`: handle `.canvas` files

The full skills list is in `99_System/skills/Skills清单.md`.

## 7 Office Files To Markdown

This system does not keep a separate import skill.
For Office and PDF files, convert them to Markdown first and then place the results into the system.

```bash
markitdown "file.pptx" -o "file.md"
markitdown "file.xlsx" -o "file.md"
markitdown "file.docx" -o "file.md"
markitdown "file.pdf" -o "file.md"
```

After conversion:

- put the material into `40_Sources`
- use `compile` to move the valuable parts into `20_Projects` or `30_Wiki`

## 8 Design Principles

- keep the folder model small and clear
- keep similar content in the same layer
- prefer updating and extending notes instead of duplicating them
- let AI help with the work, but keep the final system readable and maintainable
- grow the system in public, one layer at a time
