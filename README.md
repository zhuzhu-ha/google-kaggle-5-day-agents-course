# Google & Kaggle 5 天 AI Agent 课程中文学习笔记

> Google & Kaggle 5-Day AI Agents Course Notes  
> 白皮书理论梳理、Kaggle Notebook 源码导读与个人实践版本。

[Kaggle 官方课程](https://www.kaggle.com/learn-guide/5-day-agents) ·
[飞书学习导览](https://my.feishu.cn/wiki/RenYwLYQpiAynokyrHGcYdREn5c) ·
[白皮书笔记（飞书）](https://my.feishu.cn/wiki/FMlqwRMYGisVqmkiYdbcixrUnwb) ·
[代码实战笔记（飞书）](https://my.feishu.cn/wiki/N1hswSxPuizVNdkDDlqc06f2nWe)

## 项目介绍

Google 与 Kaggle 的 5 天 AI Agent 课程是一套较系统的 Agent 入门资料，内容覆盖：

- Agent 的基本概念与常见架构
- Function Calling、工具使用与 MCP
- Context Engineering、Session 与 Memory
- Observability、Evaluation 与安全治理
- A2A、多 Agent 协作与生产化

本仓库整理了两条学习主线：

1. **白皮书理论篇**：理解 Agent 的整体设计思想和工程框架。
2. **代码实战篇**：通过 Kaggle Notebook 理解各项能力如何在代码中实现。

这些内容是个人学习整理，不是 Google 或 Kaggle 的官方中文翻译。

## 推荐学习顺序

```text
阅读白皮书学习笔记，建立整体框架
  ↓
通过视频补充不熟悉的概念
  ↓
阅读代码课程笔记，理解 Demo 的设计
  ↓
对照 Kaggle 官方 Notebook 阅读源码
  ↓
配置 API Key，按需运行或改写代码
```

学习代码时，不必一开始就跑通所有 Notebook。建议先回答：

1. 这个 Demo 解决什么问题？
2. Agent 在 Demo 中获得了什么能力？
3. 核心流程如何运转？
4. 关键 API 在整个链路中负责什么？

## 学习资料

| 内容 | 学习入口 |
| --- | --- |
| 课程学习导览 | [打开飞书](https://my.feishu.cn/wiki/RenYwLYQpiAynokyrHGcYdREn5c) |
| 白皮书理论篇 | [打开飞书学习笔记](https://my.feishu.cn/wiki/FMlqwRMYGisVqmkiYdbcixrUnwb) |
| 代码实战篇 | [打开飞书学习笔记](https://my.feishu.cn/wiki/N1hswSxPuizVNdkDDlqc06f2nWe) |

## 白皮书理论篇

| Day | 主题与学习重点 | 视频 |
| --- | --- | --- |
| Day 1 | **Introduction to Agents**：Agent 的定义、模型/工具/编排层与执行闭环 | [Bilibili](https://www.bilibili.com/video/BV12jmwBKEzx/) |
| Day 2 | **Agent Tools & Interoperability with MCP**：工具设计、调用与标准化接入 | [Bilibili](https://www.bilibili.com/video/BV127mwBvENJ/) |
| Day 3 | **Context Engineering: Sessions & Memory**：上下文、会话状态与长期记忆 | [Bilibili](https://www.bilibili.com/video/BV1iqmwBQEBn/) |
| Day 4 | **Agent Quality**：轨迹评估、可观测性、LLM-as-a-Judge 与安全治理 | [Bilibili](https://www.bilibili.com/video/BV1iqmwBQEtH/) |
| Day 5 | **Prototype to Production**：部署、扩展、状态管理、多 Agent 与持续迭代 | [Bilibili](https://www.bilibili.com/video/BV1qimwBpEqd/) |

完整内容见[飞书白皮书理论篇学习笔记](https://my.feishu.cn/wiki/FMlqwRMYGisVqmkiYdbcixrUnwb)。

## 代码实战篇

### Day 1：Agent 基础

| Demo | 官方 Notebook | 源码学习笔记版 | DeepSeek 改写版 |
| --- | --- | --- | --- |
| From Prompt to Action | [GitHub](notebooks/official/day-1a-from-prompt-to-action.ipynb) · [Kaggle](https://www.kaggle.com/code/kaggle5daysofai/day-1a-from-prompt-to-action) | [GitHub](notebooks/study-notes/day-1a-from-prompt-to-action.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-1a-from-prompt-to-action) | [GitHub](notebooks/deepseek/day-1a-from-prompt-to-action-deepseek.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-1a-from-prompt-to-action-deepseek) |
| Agent Architectures | [GitHub](notebooks/official/day-1b-agent-architectures.ipynb) · [Kaggle](https://www.kaggle.com/code/kaggle5daysofai/day-1b-agent-architectures) | [GitHub](notebooks/study-notes/day-1b-agent-architectures.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-1b-agent-architectures-zz) | [GitHub](notebooks/deepseek/day-1b-agent-architectures-deepseek.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-1b-agent-architectures-deepseek) |

学习重点：Function Calling、Tool Calling、Single Agent、Sequential Agent、Loop Agent 与 Sub-agent。

### Day 2：Agent Tools

| Demo | 官方 Notebook | 源码学习笔记版 | DeepSeek 改写版 |
| --- | --- | --- | --- |
| Agent Tools | [GitHub](notebooks/official/day-2a-agent-tools.ipynb) · [Kaggle](https://www.kaggle.com/code/kaggle5daysofai/day-2a-agent-tools) | [GitHub](notebooks/study-notes/day-2a-agent-tools.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-2a-agent-tools-z-z) | [GitHub](notebooks/deepseek/day-2a-agent-tools-deepseek.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-2a-agent-tools-deepseek) |
| Agent Tools Best Practices | [GitHub](notebooks/official/day-2b-agent-tools-best-practices.ipynb) · [Kaggle](https://www.kaggle.com/code/kaggle5daysofai/day-2b-agent-tools-best-practices) | [GitHub](notebooks/study-notes/day-2b-agent-tools-best-practices.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-2b-agent-tools-best-practices-zz) | [GitHub](notebooks/deepseek/day-2b-agent-tools-best-practices-deepseek.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-2b-agent-tools-best-practices-deepseek) |

学习重点：工具选择与参数生成、MCP、Human-in-the-Loop 和任务恢复。

### Day 3：Session and Memory

| Demo | 官方 Notebook | 源码学习笔记版 |
| --- | --- | --- |
| Agent Sessions | [GitHub](notebooks/official/day-3a-agent-sessions.ipynb) · [Kaggle](https://www.kaggle.com/code/kaggle5daysofai/day-3a-agent-sessions) | [GitHub](notebooks/study-notes/day-3a-agent-sessions.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-3a-agent-sessions-z-z) |
| Agent Memory | [GitHub](notebooks/official/day-3b-agent-memory.ipynb) · [Kaggle](https://www.kaggle.com/code/kaggle5daysofai/day-3b-agent-memory) | [GitHub](notebooks/study-notes/day-3b-agent-memory.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-3b-agent-memory-zz) |

学习重点：Session、Event、State、SessionService，以及跨会话 Memory 的保存与检索。

### Day 4：Observability and Evaluation

| Demo | 官方 Notebook | 源码学习笔记版 |
| --- | --- | --- |
| Agent Observability | [GitHub](notebooks/official/day-4a-agent-observability.ipynb) · [Kaggle](https://www.kaggle.com/code/kaggle5daysofai/day-4a-agent-observability) | [GitHub](notebooks/study-notes/day-4a-agent-observability.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-4a-agent-observability-z) |
| Agent Evaluation | [GitHub](notebooks/official/day-4b-agent-evaluation.ipynb) · [Kaggle](https://www.kaggle.com/code/kaggle5daysofai/day-4b-agent-evaluation) | [GitHub](notebooks/study-notes/day-4b-agent-evaluation.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-4b-agent-evaluation-z) |

学习重点：Logs、Traces、Metrics、最终回答评估、轨迹评估和回归测试。

### Day 5：Agent2Agent Communication

| Demo | 官方 Notebook | 源码学习笔记版 |
| --- | --- | --- |
| Agent2Agent Communication | [GitHub](notebooks/official/day-5a-agent2agent-communication.ipynb) · [Kaggle](https://www.kaggle.com/code/kaggle5daysofai/day-5a-agent2agent-communication) | [GitHub](notebooks/study-notes/day-5a-agent2agent-communication.ipynb) · [Kaggle](https://www.kaggle.com/code/syzhu1/day-5a-agent2agent-communication) |

学习重点：A2A Protocol、Agent Card、RemoteA2aAgent，以及远程 Agent 之间的发现与协作。

完整讲解见[飞书代码实战篇学习笔记](https://my.feishu.cn/wiki/N1hswSxPuizVNdkDDlqc06f2nWe)。

## Agent 能力主线

```mermaid
flowchart LR
    A["Prompt"] --> B["Tool Calling"]
    B --> C["Agent Architecture"]
    C --> D["Tools / MCP / HITL"]
    D --> E["Session / Memory"]
    E --> F["Observability / Evaluation"]
    F --> G["A2A"]
    G --> H["Production"]
```

可以用一句话概括：

> AI Agent 是一个由模型、工具、上下文、记忆、质量评估和工程化体系共同支撑的目标导向软件系统。

## 运行说明

官方 Notebook 默认使用 Gemini API，需要按照 Kaggle 页面说明配置 Gemini API Key。

Day 1 和 Day 2 提供了 DeepSeek 改写版，可在 Kaggle Secrets 中配置：

```text
DEEPSEEK_API_KEY
```

请勿把 API Key、访问令牌或其他敏感信息提交到仓库。

## 仓库内容

当前仓库：

```text
.
├── docs/
│   ├── whitepaper-notes.md   # 白皮书笔记飞书入口
│   └── code-course-notes.md  # 代码笔记飞书入口
├── notebooks/
│   ├── official/             # Google/Kaggle 官方 Notebook
│   ├── study-notes/          # 个人源码学习笔记版
│   ├── deepseek/             # DeepSeek 改写版
│   └── README.md             # Notebook 来源与使用说明
├── CONTRIBUTING.md           # 贡献指南
├── LICENSE                   # 开源许可
└── README.md                 # 课程总览与资料入口
```

后续适合补充：

```text
assets/
└── images/                   # 架构图、执行流程图和运行截图

notebooks/
└── exercises/                # 个人练习或扩展 Demo
```

官方 Notebook 保留其原始 Apache 2.0 许可声明和来源链接。其他材料的许可边界见 [Notebook 说明](notebooks/README.md)。

## 参与贡献

欢迎通过 Issue 或 Pull Request：

- 修正错别字、失效链接和概念错误
- 补充官方资料或 API 更新
- 改进示例、图示和学习路径
- 分享基于课程内容完成的原创实践

具体要求见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 版权说明

本仓库是个人学习整理，不代表 Google、Kaggle 或课程官方立场，也不构成官方中文翻译。

课程名称、白皮书、Notebook、视频和相关商标归各自权利人所有。本仓库的开源许可仅适用于仓库中的原创笔记、说明和原创代码，不改变第三方材料原有的许可条款。

## License

当前仓库原创内容采用 [MIT License](LICENSE) 开放。正式发布前，建议根据你希望他人如何转载笔记和复用代码，再确认是否继续使用 MIT，或将笔记与代码分别采用不同许可。
