---
name: research
description: Run a structured research workflow and save the result as a NoteFlow OS source or wiki note.
---
# Skill: /research

深度研究工作流。输入主题，输出结构化研究笔记存入 vault。

---

## 触发方式

```
/research <主题>
/research <主题> --depth quick|deep
/research <主题> --output sources|wiki
```

**参数：**
- `--depth quick`：单轮检索，输出摘要（默认）
- `--depth deep`：多轮检索，交叉验证，输出完整报告
- `--output sources`：结果存入 `40_Sources/<主题>/`（默认）
- `--output wiki`：结果存入 `30_Wiki/Articles/`

---

## 执行步骤

### Step 1 — 明确研究目标
1. 解析用户输入的主题
2. 拆解为 3-5 个子问题
3. 告知用户研究角度，确认方向

### Step 2 — 信息检索
**quick 模式：**
- 单轮检索，覆盖核心问题
- 提取关键事实、数据、结论

**deep 模式：**
- 第一轮：宽泛检索，建立全貌
- 第二轮：针对关键子问题深入
- 第三轮：交叉验证矛盾点
- 每轮结束评估信息完整度

### Step 3 — 去重检查
- 在 `40_Sources/` 和 `30_Wiki/` 搜索同主题已有笔记
- 有同主题笔记 → 追加新内容
- 无同主题笔记 → 新建研究笔记

### Step 4 — 写入笔记

**输出到 40_Sources（--output sources）：**
```yaml
---
type: research
created: YYYY-MM-DD
topic: <主题>
depth: quick|deep
tags: []
---
```

**输出到 30_Wiki（--output wiki）：**
```yaml
---
type: article
created: YYYY-MM-DD
tags: []
---
```

### Step 5 — 更新索引
- 新建文件后更新 `40_Sources/00_索引.md` 或 `30_Wiki/00_Wiki索引.md`

---

## 输出格式

```markdown
# [主题] 研究报告

## 核心问题
[研究要回答的问题]

## 关键发现
- [发现1 + 来源]
- [发现2 + 来源]

## 详细分析

### [子问题1]
[分析内容]

### [子问题2]
[分析内容]

## 结论
[可执行的结论或判断]

## 延伸阅读
- [[相关笔记]]
- [外部链接]

## 来源
- [来源1]
- [来源2]
```

---

## 读取 Schema 章节

- §1.3（路由判断）
- §2（research/article 类型 frontmatter）
- §3（frontmatter 规范）
- §7（Wiki 写作标准，当 --output wiki 时）
