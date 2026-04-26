# LLM Wiki - 个人知识库设计方案

## 概述

基于 Karpathy 的 LLM Wiki 模式，构建一个 Claude 驱动的个人知识库系统。核心思想：Claude 增量构建和维护持久、结构化的 wiki，而非每次查询时重新检索。

## 三层架构

| 层级 | 目录 | 说明 |
|------|------|------|
| 原始来源 | `sources/` | 不可变，Claude 阅读但不修改 |
| Wiki | `wiki/` | Claude 生成的 markdown 文件，完全拥有和维护 |
| 元数据 | `index.md`, `log.md` | 导航索引和操作日志 |

## 目录结构

```
Obsidian Vault
├── sources/                    # 原始来源
│   ├── articles/               # 网页剪藏
│   ├── papers/                 # PDF/论文
│   └── notes/                  # 自己的笔记
├── wiki/                       # Claude 生成的 wiki
│   ├── AI/
│   │   ├── LLM/
│   │   ├── RAG/
│   │   └── index.md
│   ├── 编程/
│   │   ├── 微服务/
│   │   └── index.md
│   └── index.md               # 全局内容索引
└── log.md                      # 操作日志
```

## 工作流程

### 1. 摄取 (Ingest)

用户将新来源放入 `sources/`，触发处理：

```
用户: "帮我处理 sources/articles/ 今天这篇关于 Transformer 的文章"
Claude:
  1. 阅读文章，理解核心内容
  2. 与用户讨论关键要点（可选）
  3. 在 wiki/AI/LLM/ 下创建/更新对应页面
  4. 更新 wiki/AI/index.md 索引
  5. 记录到 log.md
```

### 2. 查询 (Query)

```
用户: "关于 RAG 的技术细节，我之前 wiki 里有什么？"
Claude:
  1. 搜索 wiki/ 目录
  2. 读取相关页面
  3. 综合回答，附带引用
```

### 3. 维护 (Lint)

定期触发 wiki 健康检查：

```
用户: "检查一下 wiki 的状态"
Claude:
  1. 检查矛盾页面
  2. 标记陈旧声明
  3. 清理孤立页面
```

## Wiki 页面规范

每个 wiki 页面包含：

```markdown
# 页面标题

## 核心概念
描述...

## 关键要点
- 要点1
- 要点2

## 来源
- [原始来源标题](sources/articles/xxx.md)

## 相关页面
- [[AI/LLM/Transformer]]
```

## Claude 使用指南

### 启动对话

```bash
cd /Users/monkeyjon/Obsidian-jon/jon2
claude
```

### 常用指令

| 场景 | 指令 |
|------|------|
| 处理新来源 | "帮我处理 sources/articles/xxx" |
| 查询知识 | "我在 wiki 里有关于 XXX 的内容吗？" |
| 搜索 wiki | "搜一下关于微服务的 wiki" |
| 健康检查 | "检查 wiki 状态" |
| 更新页面 | "帮我更新 RAG 页面的最新进展" |

### 系统提示词 (System Prompt)

在对话开始时使用：

```
你是一个知识管理助手。用户有一个 Obsidian vault 作为个人 wiki。

架构：
- sources/ - 原始来源（只读）
- wiki/ - 你生成的 wiki 页面

规则：
1. 阅读 sources/ 中的内容时，不要修改 sources/ 本身
2. 将提取的知识写入 wiki/ 下的对应主题
3. wiki 页面需要包含：核心概念、关键要点、来源引用、相关页面链接
4. 更新后记录到 log.md
5. 保持 wiki 页面之间互相链接
```

## 技术选型

| 组件 | 选择 | 理由 |
|------|------|------|
| 编辑器 | Obsidian | 成熟的双链支持、图形视图 |
| 剪藏工具 | Obsidian Web Clipper | 浏览器扩展，直接转 markdown |
| 对话工具 | Claude Code | 大上下文、中文理解好 |
| 存储 | 本地文件系统 | 简单、无需额外服务 |

## 快速开始

1. **整理现有资料**：把散落的笔记、PDF 放入 `sources/`
2. **首次对话**：告诉 Claude "帮我初始化 wiki 结构"
3. **增量积累**：有内容就往 sources 丢，然后让 Claude 处理
4. **定期回顾**：每周检查 wiki 状态，合并重复页面

## 成功标准

- wiki 页面之间有丰富的双向链接
- 新内容能快速融入已有知识网络
- 查询时能给出有引用支撑的答案
- log.md 清晰记录知识演进历程
