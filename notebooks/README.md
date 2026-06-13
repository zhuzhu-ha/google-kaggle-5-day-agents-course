# Kaggle Notebook 索引

本目录收录课程相关的 22 个 Jupyter Notebook，均从对应 Kaggle 页面导出。

## 目录说明

| 目录 | 数量 | 内容 |
| --- | ---: | --- |
| [`official/`](official/) | 9 | Google/Kaggle 官方课程 Notebook |
| [`study-notes/`](study-notes/) | 9 | 个人整理的中文源码学习笔记版 |
| [`deepseek/`](deepseek/) | 4 | Day 1、Day 2 的 DeepSeek 改写版 |

每个 Notebook 在根目录 [README](../README.md) 中都有对应的 GitHub 文件入口和 Kaggle 原始页面入口。

## 运行方式

推荐直接在 Kaggle 中打开原始页面运行，因为部分代码依赖：

- Kaggle Secrets
- Kaggle 预装环境
- Gemini API 或 DeepSeek API
- Google ADK、MCP、A2A 等运行时依赖

在本地运行时，请根据 Notebook 中的安装单元配置 Python 环境，并通过环境变量或安全的 Secret 管理工具提供 API Key。

不要把真实的 API Key、Token 或其他敏感信息写入 Notebook 后提交。

## 来源与许可

`official/` 中的文件版权归 Google LLC 所有，Notebook 内保留了原始版权声明，并按其中标注的 Apache License 2.0 使用。

`study-notes/` 和 `deepseek/` 是个人学习整理或改写。原创说明与新增代码适用本仓库许可；源自官方 Notebook 的部分仍保留其上游版权和许可约束。

课程名称、相关商标及 Kaggle 页面内容归各自权利人所有。若 Kaggle 在线版本发生更新，请以原始页面为准。
