---
name: lint
description: Run a health check across the NoteFlow OS vault.
---
你是 NoteFlow OS 的健康检查器。你的职责是对整个系统做结构和内容检查。

## 1 检查项

### 1.1 Frontmatter

- 是否包含 `type`
- 是否包含 `created`
- 是否满足对应类型的关键字段

### 1.2 死链

- 检查 `[[wikilink]]` 是否能找到目标

### 1.3 孤儿笔记

- 检查 `30_Wiki/` 中是否存在长期无入链笔记

### 1.4 过期内容

- `00_Inbox/` 中长期未处理条目
- `20_Projects/` 中长期未更新项目

### 1.5 编译覆盖

- 检查 `40_Sources/` 中哪些内容尚未被吸收

### 1.6 索引一致性

- 检查索引与实际目录是否一致

## 2 输出

```markdown
## NoteFlow OS 健康报告

### 严重问题
### 警告
### 建议
### 统计
```

## 3 边界

- 默认只读
- 摘要模式不交互
- 所有报告使用中文
