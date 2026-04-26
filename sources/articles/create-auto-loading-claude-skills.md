# Auto-Loading Skills for Claude Code

> 来源：https://www.npmjs.com/package/@satoshibits/create-auto-loading-claude-skills
> 包名：@satoshibits/create-auto-loading-claude-skills
> 版本：1.1.1 | ISC | 发布于 2 个月前

## 核心概念

将 Claude Code 从通用助手转变为具备领域专业知识的上下文感知助手，主动应用项目特定的模式。核心问题：原生技能自动加载基于语义描述，成功率仅 70-80%，关键工作流经常被忽略。

## 瑞士奶酪模型 - 分层可靠性

| 层级 | 技术 | 可靠性 | 作用 |
|------|------|--------|------|
| 第一层 | 包名 + 正则/Glob | 100% 确定 | 护栏和关键工作流 |
| 第二层 | 原生描述匹配 | ~70-80% 概率 | 一般辅助 |
| 第三层 | 原生 type "prompt" | 高认知决策 | 深度上下文判断 |

**结果：90%+ 激活率**（原生仅 ~20%）

## 关键特性

### 🚀 模板目录
```bash
npx cl-auto-skills add-skill --template
```
3 个起步模板：后端开发、前端开发、错误处理

### 📚 智能文档发现
```bash
npx cl-auto-skills add-skill --interactive
```
自动扫描项目中的 .md/.mdx 文件，发现 CONTRIBUTING.md、STYLE_GUIDE.md 等文档。

## 三钩子系统

### BEFORE：技能激活（UserPromptSubmit Hook）
提交提示时，Claude 看到之前系统：
- 分析提示与配置的触发模式
- 检查最近修改的文件
- 注入排序后的技能建议

### DURING：上下文构建（PostToolUse Hook）
Claude 修改文件时：
- 跟踪修改的文件（规范化路径）
- 自动检测项目领域
- 持久化会话状态到 .claude/cache/

### AFTER：质量验证（Stop Hook）
Claude 完成后：
- 根据激活的技能规则验证编辑的文件
- 生成温和提醒

## 快速开始

### 安装
```bash
npx cl-auto-skills init
```
创建：`.claude/hooks/`、`.claude/skills/`、`.claude/cache/`

### 添加技能
```bash
# 从模板安装
npx cl-auto-skills add-skill --template

# 从文档创建（交互式）
npx cl-auto-skills add-skill --interactive

# 向导模式
npx cl-auto-skills add-skill my-skill --wizard

# 自定义技能
npx cl-auto-skills add-skill my-skill --description "描述" --keywords "api,auth"
```

## 配置方式

### 方式一：直接 YAML
编辑 `.claude/skills/skill-rules.yaml`：

```yaml
skills:
  backend-dev-guidelines:
    type: domain
    priority: high
    activationStrategy: suggestive
    promptTriggers:
      keywords: [controller, service, route, API]
      intentPatterns: ["(create|add).*?(route|endpoint)"]
    fileTriggers:
      pathPatterns: ["src/api/**/*.ts"]
```

### 方式二：就近配置（x-smart-triggers）
在 SKILL.md 中定义：

```yaml
---
name: backend-dev-guidelines
x-smart-triggers:
  activationStrategy: suggestive
---
```
运行 `npx cl-auto-skills sync` 同步

## 激活策略

| 策略 | 行为 | 使用场景 |
|------|------|---------|
| `guaranteed` | 通过 additionalContext 强制注入 | 必须激活的关键工作流 |
| `suggestive` | 通过 updatedInput 添加提示 | 辅助技能 |
| `prompt_enhanced` | 收集上下文 → 喂给 Haiku hook | 带丰富上下文的语义决策 |
| `native_only` | 不处理（默认） | 通用技能 |

## 触发模式类型

### Keywords（快速、显式）
```yaml
keywords: [controller, API, Prisma]
```
简单的大小写不敏感子串匹配。

### Intent Patterns（灵活、自然语言）
```yaml
intentPatterns: ["(create|add|build).*?(route|endpoint)"]
```
正则模式捕获自然语言变体。

### File Path Patterns（基于位置）
```yaml
pathPatterns: ["src/api/**/*.ts", "frontend/**/*.tsx"]
```
Glob 语法匹配文件位置。

### Content Patterns（代码签名检测）
```yaml
contentPatterns: ["import.*express", "extends BaseController"]
```
正则模式检测代码内容。

## 验证规则

### YAML 方式
```yaml
validationRules:
  - name: require-try-catch
    condition:
      pathPattern: "src/api/.*\\.ts"
      pattern: "async function|async \\("
    requirement:
      pattern: "try\\s*\\{"
    reminder: "异步函数应包含 try-catch"
```

### 代码方式
```typescript
import { createValidator, runValidators } from "@satoshibits/create-auto-loading-claude-skills/helpers";

const testReminder = createValidator({
  name: "test-reminder",
  validate: ({ session, ui }) => {
    if (session.hasModifiedFiles(/\.(ts|tsx)$/)) {
      ui.addReminder({ message: "Run: npm test", priority: "low" });
    }
  },
});
```

## 命令列表

| 命令 | 说明 |
|------|------|
| `init` | 初始化框架 |
| `add-skill` | 从模板/文档/自定义添加技能 |
| `sync` | 从 frontmatter 生成 skill-rules.yaml |
| `sync-status` | 检查同步问题 |
| `validate` | 验证配置 |
| `upgrade` | 升级到最新版本 |

## 可用模板

- **backend-dev-guidelines** - Express/TypeScript/Prisma 模式
- **frontend-dev-guidelines** - React/TypeScript 模式
- **error-handling** - Sentry/Winston 错误追踪

## 系统要求

- Claude Code（hooks 支持）
- Node.js 18+
- pnpm（推荐）或 npm

## 生产环境结果

管理 30 万+ 行代码 6 个月的生产部署：
- 90%+ 相关上下文技能激活率（从 ~20% 提升）
- 40-60% 上下文消耗减少
- 会话间零累积错误
- 30 万+ 行代码统一代码质量
