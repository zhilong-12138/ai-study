# AI/LLM 技术学习路线图

> 从入门到进阶，系统掌握 LLM 应用开发核心技能

---

## 学习路线总览

```
Week 1-2   ═══════════════════════  Prompt Engineering
Week 3-4   ═══════════════════════  Function Calling
Week 5-7   ═══════════════════════  ReAct / Plan-and-Solve / Memory
Week 8-11  ═══════════════════════  LangChain / Semantic Kernel
Week 12-16 ═══════════════════════  RAG 架构与优化
Week 17-20 ═══════════════════════  Prompt调优 / 模型微调
Week 21+   ═══════════════════════  Multi-Agent / Agent架构设计
```

---

## 第一阶段：入门基础（1-2周）

### 1. Prompt Engineering（提示工程）

**推荐资源：**
- OpenAI Prompt Engineering Guide
- Anthropic Prompt Engineering Tutorials
- 《AI写作指南》

**核心技能：**
- [ ] Few-shot / Zero-shot
- [ ] Chain of Thought (CoT)
- [ ] 结构化输出
- [ ] 角色扮演提示
[[提示词工程]]

---

### 2. Function Calling（函数调用）

**核心技能：**
- [ ] 工具定义规范
- [ ] JSON Schema编写
- [ ] 调用流程控制
- [ ] 错误处理与重试

**实战：** 用OpenAI/Claude API调用外部工具

---

## 第二阶段：推理框架（2-3周）

### 3. ReAct（推理+行动）

**原理：** Thought → Action → Observation 循环

**学习路径：**
1. 理解ReAct论文
2. 手写ReAct推理循环
3. 实现简单的工具调用Agent

**论文：** "ReAct: Synergizing Reasoning and Acting in Language Models"

---

### 4. Plan-and-Solve（计划与执行）

**原理：** 先规划再执行，两阶段控制

**核心概念：**
- [ ] **Plan:** 分解任务为子目标
- [ ] **Solve:** 按计划逐步执行
- [ ] **Self-Correction:** 执行中自我纠错

---

### 5. 长短期记忆（Memory）

**短期记忆：**
- [ ] ConversationBufferMemory
- [ ] 滑动窗口记忆

**长期记忆：**
- [ ] Vector Store 存储
- [ ] 摘要压缩
- [ ] 记忆检索与召回

**推荐：** 理解向量数据库基础（FAISS/Pinecone）

---

## 第三阶段：开发框架（3-4周）

### 6. LangChain

**学习曲线：** 中等

**核心模块：**

| 模块 | 说明 |
|------|------|
| Model I/O | 模型调用封装 |
| Prompt Template | 提示模板管理 |
| Memory | 对话记忆 |
| Chains | 链式调用 |
| Agents | 自主Agent |
| Tools & Toolkits | 工具集 |
| RAG | 检索增强（后续重点） |

**实战项目：**
- [ ] 构建对话机器人
- [ ] 文档问答系统

---

### 7. Semantic Kernel

**适用场景：** .NET生态

**核心概念：**

| 组件 | 说明 |
|------|------|
| SK Function | 可组合函数 |
| SK Planner | 自动规划 |
| Plugins | 插件系统 |
| Memory | 记忆接口 |
| Connectors | 模型连接器 |

**适合：** 已在使用微软技术栈的团队

---

### 框架选择建议

| 场景 | 推荐框架 |
|------|----------|
| Python生态、快速原型 | LangChain |
| .NET/微软全家桶 | Semantic Kernel |
| 极简定制化 | 自行实现 |

---

## 第四阶段：RAG技术（4-5周）

### 8. RAG（检索增强生成）

**架构分层：**

```
RAG架构
├── 文档处理层
│   ├── 文档解析 (PDF/Markdown/HTML)
│   ├── 分块策略 (Chunking)
│   └── 元数据提取
│
├── 向量存储层
│   ├── Embedding模型选择
│   ├── 向量数据库 (Milvus/Pinecone/Chroma)
│   └── 索引优化
│
├── 检索层
│   ├── 混合检索 (稀疏+稠密)
│   ├── 重排序 (Rerank)
│   └── 查询扩展/改写
│
└── 生成层
    ├── Prompt构建
    └── 答案生成与后处理
```

**检索优化：**
- [ ] Hybrid Search (BM25 + Vector)
- [ ] Query Decomposition
- [ ] Self-Rerank

**生成优化：**
- [ ] Context Compression
- [ ] Citation/溯源

**评估指标：**
- [ ] RAGAS
- [ ] Trulens

---

## 第五阶段：模型调优（5-7周）

### 9. Prompt调优

**技术路线：**

| 方法 | 说明 |
|------|------|
| Soft Prompt | Prefix/P-tuning |
| Adapter Tuning | LoRA/QLoRA |
| 提示词自动优化 | Axotral、OpenPrompt |

**适用：** 无法微调基础模型时的优化

---

### 10. 模型微调（Fine-tuning）

**学习路径：**

```
1. 理解基础：预训练 → 微调 → 推理
2. 数据准备：数据清洗、格式转换（SFT格式）
3. 训练框架：LLaMA-Factory、Axolotl、TRL
4. 分布式训练：DeepSpeed、FSDP
5. 评估与迭代：MT-Bench、Chatbot Arena
```

**硬件需求：**

| 模型规模 | 硬件需求 |
|----------|----------|
| 7B | 单卡24GB（QLoRA） |
| 13B | 多卡或量化 |
| 70B+ | 多卡+优化 |

**推荐路线：** LLaMA + QLoRA + Unsloth（加速）

---

## 第六阶段：高级架构（持续）

### 11. Multi-Agent（多智能体）

**架构模式：**

| 模式 | 说明 |
|------|------|
| 层级式 (Hierarchical) | Boss Agent → Worker Agents |
| 协作式 (Collaborative) | 多Agent讨论协商 |
| 竞争式 (Competitive) | 辩论/投票决策 |
| 工具导向 (Tool-based) | 专业化Agent分工 |

**核心挑战：**

- [ ] Agent间通信协议设计
- [ ] 状态同步与一致性
- [ ] 协作策略与冲突解决
- [ ] 整体流程可观测性

---

### 12. Agent开发核心组件设计

**核心组件：**

| 组件 | 职责 |
|------|------|
| **规划器 (Planner)** | 任务分解、优先级排序、依赖管理 |
| **记忆系统 (Memory)** | 短/长期记忆架构、记忆压缩与检索 |
| **工具层 (Tools)** | 工具注册与发现、调用安全与隔离 |
| **反思机制 (Reflection)** | 自我评估、错误恢复 |
| **状态机 (State Machine)** | Agent生命周期管理 |

---

### 调优方向

**性能调优：**
- [ ] 推理延迟优化
- [ ] Token消耗控制
- [ ] 并发处理能力

**可靠性调优：**
- [ ] 错误处理与降级
- [ ] 超时与重试策略
- [ ] 监控与告警

**成本调优：**
- [ ] 模型路由（大小模型组合）
- [ ] 缓存策略
- [ ] 限流与配额

---

## 推荐学习资源

| 技术 | 文档 | 实战 |
|------|------|------|
| Prompt Engineering | OpenAI/Anthropic官方 | LangChain Examples |
| LangChain | python.langchain.com | GitHub Examples |
| RAG | RAG Survey Paper | LlamaIndex/LangChain |
| Fine-tuning | Hugging Face文档 | LLaMA-Factory |
| Multi-Agent | AutoGen/CrewAI文档 | 自行设计实现 |

---

## 技术栈速查

```
┌─────────────────────────────────────────────────────────┐
│                      AI 应用层                          │
├─────────────────────────────────────────────────────────┤
│  Multi-Agent  │  Agent  │  RAG  │  工具调用  │  Memory  │
├─────────────────────────────────────────────────────────┤
│                  开发框架层                              │
├─────────────────────────────────────────────────────────┤
│         LangChain  │  Semantic Kernel  │  自行实现     │
├─────────────────────────────────────────────────────────┤
│                  推理框架层                              │
├─────────────────────────────────────────────────────────┤
│       ReAct  │  Plan-and-Solve  │  CoT  │  Reflection │
├─────────────────────────────────────────────────────────┤
│                  基础模型层                              │
├─────────────────────────────────────────────────────────┤
│     Prompt Engineering  │  Fine-tuning  │  Prompt调优   │
└─────────────────────────────────────────────────────────┘
```

---

*整理日期：2026-04-24*
