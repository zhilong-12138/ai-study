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
