---
name: import
description: Import external files or URLs into 40_Sources as Markdown with NoteFlow OS frontmatter, deduplication, and index updates.
---
# Skill: /import

将外部文件（PDF、Word、HTML、纯文本）转为 Markdown 并导入 `40_Sources/`。

---

## 触发方式

```
/import <文件路径或URL>
/import <文件路径> --topic <主题名>
/import <文件路径> --compile
```

**参数：**
- `--topic <主题名>`：指定存放的子目录（默认自动推断）
- `--compile`：导入后立即触发 `/compile` 处理该文件

---

## 支持格式

| 格式 | 处理方式 |
|---|---|
| `.pdf` | 使用 markitdown 转换为 Markdown |
| `.docx` / `.doc` | 使用 markitdown 转换为 Markdown |
| `.html` | 提取正文内容，去除导航/广告 |
| `.txt` | 直接导入，补全 frontmatter |
| URL | 抓取页面正文，转为 Markdown |

> **依赖**：PDF/Word 转换需安装 [markitdown](https://github.com/microsoft/markitdown)
> 安装：`pip install markitdown`

---

## 执行步骤

### Step 1 — 文件检测
1. 检测文件格式
2. 确认文件可读
3. 告知用户将存放的目标路径，等待确认

### Step 2 — 格式转换
- PDF/Word → 调用 markitdown 转换
- HTML/URL → 提取正文
- 纯文本 → 直接使用

### Step 3 — 去重检查
- 在 `40_Sources/` 中搜索同名或同主题文件
- 已有相同文件 → 提示用户，不覆盖

### Step 4 — 确定目标路径

优先级：
1. 用户通过 `--topic` 指定 → `40_Sources/<topic>/`
2. 文件名/内容可推断主题 → `40_Sources/<推断主题>/`
3. 无法判断 → `40_Sources/未分类/`

### Step 5 — 写入文件

```yaml
---
type: source
created: YYYY-MM-DD        # 用系统时间
title: <原文件名或页面标题>
source: <原始路径或URL>
tags: []
---
```

### Step 6 — 更新索引
- 更新 `40_Sources/00_索引.md`，添加新文件条目

### Step 7 — 可选编译
- 如有 `--compile` 参数，将新文件 status 设为 `processed`，立即执行 `/compile`

---

## 读取 Schema 章节

- §1.3（路由判断）
- §2（source 类型 frontmatter）
- §3（frontmatter 规范）
- §5（索引维护）
- §6（编译规则，当 --compile 时）
