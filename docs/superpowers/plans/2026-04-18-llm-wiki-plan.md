# LLM Wiki Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 为 Obsidian vault 创建 LLM Wiki 基础结构，包括目录、模板和使用指南

**Architecture:** 在 Obsidian vault 中创建三层架构（sources/ → wiki/ + 索引文件），通过 Claude Code 对话驱动知识积累

**Tech Stack:** Obsidian, Claude Code, Markdown

---

## Task 1: 创建目录结构

**Files:**
- Create: `sources/articles/.gitkeep`
- Create: `sources/papers/.gitkeep`
- Create: `sources/notes/.gitkeep`
- Create: `wiki/AI/LLM/.gitkeep`
- Create: `wiki/AI/RAG/.gitkeep`
- Create: `wiki/AI/index.md`
- Create: `wiki/编程/微服务/.gitkeep`
- Create: `wiki/编程/index.md`
- Create: `wiki/index.md`

---

## Task 2: 创建 Wiki 页面模板

**Files:**
- Create: `wiki/.templates/page-template.md`

- [ ] 创建标准 wiki 页面模板

```markdown
---
title: {{TITLE}}
created: {{DATE}}
tags: [{{TAGS}}]
---

# {{TITLE}}

## 核心概念

> 简要描述这个主题是什么，为什么重要

## 关键要点

- **要点1**: 描述...
- **要点2**: 描述...
- **要点3**: 描述...

## 详细笔记

> 从来源提取的详细内容

## 实践应用

> 如何将这个知识应用到实际工作中

## 来源

- [原始来源标题](sources/xxx/xxx.md)

## 相关页面

- [[相关主题]]
```

---

## Task 3: 创建 index.md 全局索引

**Files:**
- Create: `wiki/index.md`

- [ ] 创建全局索引模板

```markdown
# Wiki 全局索引

> 最后更新: {{DATE}}

## 主题概览

### AI / 人工智能
- [[AI/LLM]] - 大语言模型
  - [[AI/LLM/Transformer]] - Transformer 架构
  - [[AI/LLM/RAG]] - 检索增强生成
- [[AI/机器学习]]

### 编程 / 开发
- [[编程/微服务]] - 微服务架构
- [[编程/Java]] - Java 相关

## 最近更新

| 日期 | 页面 | 操作 |
|------|------|------|
| {{DATE}} | - | 初始化 wiki |

## 孤立页面

> 没有页面链接到此处的页面
```

---

## Task 4: 创建 log.md 操作日志

**Files:**
- Create: `log.md`

- [ ] 创建操作日志模板

```markdown
# LLM Wiki 操作日志

> Append-only 记录，用于追踪知识积累过程

---

## 2026-04-18

### 初始化
- 创建 wiki 基础结构
- 设置 sources/ 和 wiki/ 目录
- 配置 Claude Code 使用指南

### 来源
- 无

### 变更
- 无
```

---

## Task 5: 创建 CLAUDE.md 使用指南

**Files:**
- Create: `CLAUDE.md`

- [ ] 创建 Claude Code 使用指南

```markdown
# LLM Wiki - Claude Code 使用指南

## 项目概述

这是一个基于 Karpathy LLM Wiki 模式构建的个人知识库。使用 Claude Code 作为对话引擎，增量构建和维护持久、结构化的 wiki。

## 架构

```
├── sources/        # 原始来源（只读）
│   ├── articles/   # 网页剪藏
│   ├── papers/     # PDF/论文
│   └── notes/      # 自己的笔记
├── wiki/           # Claude 生成的 wiki（完全拥有）
│   └── .templates/ # 页面模板
├── wiki/index.md   # 内容索引
└── log.md          # 操作日志
```

## 工作流程

### 摄取新来源

```
用户: "帮我处理 sources/articles/xxx.md"
Claude:
  1. 阅读来源内容
  2. 确定主题归属
  3. 创建/更新 wiki 页面
  4. 更新 index.md
  5. 记录到 log.md
```

### 查询知识

```
用户: "关于 RAG，我 wiki 里有什么？"
Claude:
  1. 搜索 wiki/ 相关页面
  2. 综合回答并注明来源
```

### 维护检查

```
用户: "检查 wiki 状态"
Claude:
  1. 查找矛盾页面
  2. 标记陈旧内容
  3. 清理孤立页面
```

## Wiki 页面规范

每个 wiki 页面应包含：
- 核心概念（一句话描述）
- 关键要点（3-5 条）
- 详细笔记
- 来源引用
- 相关页面链接

## 规则

1. sources/ 不可修改，只读
2. wiki/ 完全由 Claude 维护
3. 保持页面间双向链接
4. 定期更新 index.md
5. 所有操作记录到 log.md
```

---

## Task 6: 更新欢迎页面

**Files:**
- Modify: `欢迎.md`

- [ ] 更新 Obsidian 欢迎页面为项目入口

```markdown
# 欢迎来到你的 LLM Wiki

> 基于 Karpathy LLM Wiki 模式构建的个人知识库

## 快速开始

1. 将文章/PDF 放入 `sources/` 目录
2. 使用 Claude Code 对话处理
3. 查看 `wiki/` 中的知识沉淀

## 目录

- [[wiki/index]] - 知识索引
- [[log]] - 操作日志

## 相关资源

- [LLM Wiki 原始文章](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [[CLAUDE]] - Claude Code 使用指南
```

---

## 执行方式

**Plan complete and saved to `docs/superpowers/plans/2026-04-18-llm-wiki-plan.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - 我派发子任务执行，快速迭代

**2. Inline Execution** - 在当前会话中顺序执行

选择哪个方式？