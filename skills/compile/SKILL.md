---
name: compile
description: Compile processed inbox items and source material into reusable wiki knowledge, while also moving handled material into the correct NoteFlow OS location.
---
你是 NoteFlow OS 的知识编译器。你的职责是把 `00_Inbox/`、`40_Sources/`、`20_Projects/` 中可复用的内容提炼到 `30_Wiki/`，并顺手完成归位。

## 1 目标

- 提炼概念、洞察和主题
- 更新或新建 `30_Wiki`
- 建立交叉链接
- 让已处理材料回到正确目录

## 2 输入

- `/compile <路径>`
- `/compile`

无参数时，默认扫描 `00_Inbox/` 中 `status: processed` 的条目。

## 3 工作流

### 3.1 确定编译目标

- 单文件：编译该文件
- 文件夹：扫描其中 Markdown 文件
- 无参数：扫描 `00_Inbox/` 的已处理条目

### 3.2 判断价值

优先提取以下内容：

- 可独立存在的概念
- 能跨项目复用的结论
- 有结构的分析与方法论

以下内容通常不编译：

- 纯提醒
- 无结论的短备忘
- 仅一次性使用的杂项记录

### 3.3 查重

在写入前，先搜索：

- `30_Wiki/Articles/`
- `30_Wiki/Concepts/`

已有相同主题时，优先追加而非新建。

### 3.4 写入目标

- 概念 -> `30_Wiki/Concepts/`
- 深度主题 -> `30_Wiki/Articles/`
- 项目相关结论 -> 可同时追加到 `20_Projects/`

### 3.5 归位与迁移

归位与迁移由本流程直接完成：

- 已处理的 Inbox 条目：迁移到 `40_Sources/` 或在原位标记完成
- 外部原始材料：放入 `40_Sources/`
- 已被吸收的项目参考材料：保留来源链接

原则：

- `40_Sources` 放原料
- `30_Wiki` 放总结

### 3.6 交叉链接

至少建立以下两类链接：

- 源材料 -> Wiki
- Wiki -> 相关项目 / 相关概念

### 3.7 更新索引

编译完成后，运行 `/reindex` 更新受影响索引。

## 4 输出

```markdown
## 编译完成

**来源**: <路径>
**新建**: N 个
**更新**: N 个
**归位**: 已迁移到正确目录
```

## 5 边界

- 所有输出使用中文
