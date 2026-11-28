# 师林

2026 届金融科技本科，已毕业，现居深圳，可全职。求职方向：大模型应用开发。

主要实践 Agent 工具调用、自然语言查数和 RAG 评测。下面是个人主导的项目，包含源码、测试和提交记录。

## 代表项目

### [agent-plugins](https://github.com/Shilin-Pro/agent-plugins)｜查数与受控写操作应用

从 Dify 原型演进而来，用 Python 拆分能力插件与编排层，支持 Excel/CSV 导入、自然语言查数、固定模板写操作和知识库检索。

- **我负责**：架构与插件契约、写操作确认流程、验收标准、代码审查和回归验证。
- **主要实现**：插件统一输入输出；写入前预演与人工确认；有预算的工具循环；明确指标走确定性 SQL，减少模型调用。
- **验证方式**：离线、数据库与模型测试分组运行，保留专项评测及 120 题统一评测集。

[代码与运行说明](https://github.com/Shilin-Pro/agent-plugins#readme) · [代表提交：语义层治理](https://github.com/Shilin-Pro/agent-plugins/commit/1a315f8efb4c4d94560e979e983f51fb9883cab4) · [全部提交](https://github.com/Shilin-Pro/agent-plugins/commits/master/)

### [ChatBI-Dify](https://github.com/Shilin-Pro/ChatBI-Dify)｜自然语言查数原型

基于模拟电商 MySQL 数据，将中文问题转成 SQL 并展示结果。保留本地模型、云端模型结合 RAG、加入纠错回路三个阶段的工作流与评测材料。

- **我负责**：工作流搭建、Prompt 与表结构知识组织、用例评测和故障定位。
- **主要实践**：增加独立留出集检查泛化效果，区分业务口径、上下文、工具链和模型能力问题。
- **演进关系**：这是 agent-plugins 的前期原型，可结合两个仓库查看设计变化。

[工作流与评测](https://github.com/Shilin-Pro/ChatBI-Dify#readme) · [代表提交：留出测试](https://github.com/Shilin-Pro/ChatBI-Dify/commit/02d561d20f746e5421cb699912f5893107bc7e6d) · [全部提交](https://github.com/Shilin-Pro/ChatBI-Dify/commits/main/)

### [dify-rag-optimization](https://github.com/Shilin-Pro/dify-rag-optimization)｜RAG 检索实验

在两份脱敏简历、32 道题上，定位 PDF 切分导致的检索问题，重建文本并使用父子分段。同为 top_k=6，命中率由 72.4% 提升到 89.7%；top_k=10 时为 93.1%。仓库保留切分、重排与阈值的对照结果，数字仅对应这套小规模实验。

配套工具：[excel2mysql](https://github.com/Shilin-Pro/excel2mysql)，用于 Excel/CSV 导入 MySQL 及表结构描述生成。

## 开发方式

使用 dsh + WorkBuddy 辅助编写代码。我先明确设计与验收标准，再审查 diff、运行回归并定位问题；保留失败案例和评测记录。以上均为持续迭代的个人项目。

## 联系

深圳 · 17737359742 · 2144186907@qq.com
