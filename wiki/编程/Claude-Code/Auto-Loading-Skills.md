---
title: Auto-Loading Skills for Claude Code
created: 2026-04-20
tags: [Claude, Claude-Code, 技能系统, CLI, 自动化]
---

# Auto-Loading Skills for Claude Code

## 核心概念

Claude Code 的可靠性引擎，通过生命周期钩子和智能模式匹配实现**确定性技能自动激活**，将通用助手转变为具备领域专业知识的上下文感知助手。

## 关键要点

- **瑞士奶酪模型**：三层可靠性机制（包名/正则 → 原生描述 → 原生 prompt）
- **90%+ 激活率**：相比原生 ~20% 大幅提升
- **三钩子系统**：Before（提示分析）、During（文件跟踪）、After（验证）
- **两种配置方式**：直接 YAML 或 frontmatter 就近配置

## 瑞士奶酪模型

```
┌─────────────────────────────────────────┐
│         Claude Code 激活率提升           │
├─────────────────────────────────────────┤
│ 原生 Claude Code: ~20%                  │
│ + Layer 1 (包名/正则): +50%             │
│ + Layer 2 (描述匹配): +15%              │
│ + Layer 3 (prompt): +5%                 │
│ ─────────────────────────────────────── │
│ 最终: 90%+ 激活率                       │
└─────────────────────────────────────────┘
```

| 层级 | 技术 | 可靠性 |
|------|------|--------|
| Layer 1 | 正则/Glob | 100% 确定 |
| Layer 2 | 描述匹配 | ~70-80% |
| Layer 3 | type:prompt | 高认知 |

## 安装与命令

```bash
# 安装
npx cl-auto-skills init

# 添加技能
npx cl-auto-skills add-skill --template      # 从模板
npx cl-auto-skills add-skill --interactive    # 从文档
npx cl-auto-skills add-skill my-skill --wizard # 向导

# 同步配置
npx cl-auto-skills sync
npx cl-auto-skills sync-status  # 检查同步

# 验证
npx cl-auto-skills validate
```

## 激活策略

| 策略 | 行为 | 场景 |
|------|------|------|
| `guaranteed` | 强制注入 | 关键工作流 |
| `suggestive` | 添加提示 | 辅助技能 |
| `prompt_enhanced` | 丰富上下文 | 深度决策 |
| `native_only` | 不处理 | 默认 |

## 触发模式

```yaml
promptTriggers:
  keywords: [controller, API, Prisma]
  intentPatterns: ["(create|add).*?(route)"]
fileTriggers:
  pathPatterns: ["src/api/**/*.ts"]
  contentPatterns: ["import.*express"]
```

## 验证规则

```yaml
validationRules:
  - name: require-try-catch
    condition:
      pathPattern: "src/api/.*\\.ts"
      pattern: "async function"
    requirement:
      pattern: "try\\s*\\{"
    reminder: "异步函数应包含 try-catch"
```

## 三钩子系统

```
┌─────────────────────────────────────────────────────────┐
│                    生命周期钩子                          │
├─────────────────────────────────────────────────────────┤
│ BEFORE ──► UserPromptSubmit: 提示分析，注入技能建议      │
│ DURING ──► PostToolUse: 跟踪文件，检测领域              │
│ AFTER  ──► Stop: 验证输出，生成提醒                     │
└─────────────────────────────────────────────────────────┘
```

## 可用模板

| 模板 | 用途 |
|------|------|
| backend-dev-guidelines | Express/TypeScript/Prisma |
| frontend-dev-guidelines | React/TypeScript |
| error-handling | Sentry/Winston |

## 系统要求

- Claude Code（hooks 支持）
- Node.js 18+
- pnpm 或 npm

## 生产效果

- 30 万+ 行代码管理
- 激活率从 20% 提升到 90%+
- 上下文消耗减少 40-60%
- 会话间零累积错误

## 来源

- [create-auto-loading-claude-skills](sources/articles/create-auto-loading-claude-skills.md)

## 相关页面

- [[CLAUDE]] - Claude Code 使用指南
