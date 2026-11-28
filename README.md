# 师林

2026 届金融科技本科，已毕业，现居深圳，可全职。方向是大模型应用开发：Agent 工具调用、自然语言查数、RAG 检索与效果评测。

个人主导下面项目的设计与实现，使用 dsh + WorkBuddy 辅助编写代码；我负责架构与插件契约、验收标准、代码审查、回归验证和问题定位。项目代码、测试与演进记录均可查看。

## 代表项目

### [agent-plugins](https://github.com/Shilin-Pro/agent-plugins) · 自研查数与受控写操作应用

从 Dify 查数原型继续演进，用 Python 拆出独立能力插件与编排层，支持 Excel/CSV 导入、自然语言查数、固定模板写操作及知识库检索。

- **插件契约**：manifest + 统一输入输出信封 + CLI，能力插件不反向依赖编排器。
- **受控写操作**：读查询与固定写模板分离；写入前预演、人工确认，确认任务落库并通过原子抢占防止重复确认执行；写模板使用参数绑定和状态条件。
- **编排与结果检查**：可选的有预算工具循环；SQL 生成后进行规则检查与结果验证，按条件触发有限次数的纠错。
- **指标语义层**：将明确的指标口径转成确定性查询，匹配时不调用 LLM；增加指标状态、版本、golden SQL 校验及 approved 产物的灰度回退。
- **评测与回归**：按离线、数据库、模型调用分组；保留指标专项评测，并新增 120 题统一评测集。不同题集与路径分别记录，不混用通过率。

代码入口：[插件契约](https://github.com/Shilin-Pro/agent-plugins/blob/master/contract/plugin_protocol.md) · [工具循环](https://github.com/Shilin-Pro/agent-plugins/blob/master/orchestrator/agent_loop.py) · [确认闸门](https://github.com/Shilin-Pro/agent-plugins/blob/master/platform_app/gate.py) · [回归入口](https://github.com/Shilin-Pro/agent-plugins/blob/master/run_all_tests.py)

代表提交：[语义层治理](https://github.com/Shilin-Pro/agent-plugins/commit/1a315f8efb4c4d94560e979e983f51fb9883cab4) · [快路径灰度与对照](https://github.com/Shilin-Pro/agent-plugins/commit/24f2e12df43fe2df286f47f4e4b805aa23e6fe50) · [统一评测集](https://github.com/Shilin-Pro/agent-plugins/commit/b575417dd121e26b9d35518d9b024143a2020d17) · [全部提交](https://github.com/Shilin-Pro/agent-plugins/commits/master/)

这是持续迭代的个人项目，尚未经过生产环境验证。SQL 权限校验的边界、确认执行的故障恢复和大模块拆分仍需完善。

### [ChatBI-Dify](https://github.com/Shilin-Pro/ChatBI-Dify) · 早期自然语言查数原型

在模拟电商 MySQL 数据上，将中文问题转成 SQL 并展示结果。保留本地模型、云端模型结合 RAG、加入纠错回路三个阶段的工作流、Prompt 与评测材料。

- 早期 14 道题全部通过，复查发现其中 6 道与 Prompt 示例重合；新增 10 道留出题后为 7/10，暴露出聚合、业务口径和实体匹配问题。
- 对故障按上下文、数据、工具链和模型能力拆分定位；也修正过版本误标、不完整的工作流导出和演示页面输出字段问题。
- 这个仓库展示原型演进，与 agent-plugins 是同一方向的前后阶段。

代表提交：[留出测试与过拟合修正](https://github.com/Shilin-Pro/ChatBI-Dify/commit/02d561d20f746e5421cb699912f5893107bc7e6d) · [版本核实与重新导出](https://github.com/Shilin-Pro/ChatBI-Dify/commit/8a6a6add76de8a58aadbcb7e2fc9751bba2da908) · [全部提交](https://github.com/Shilin-Pro/ChatBI-Dify/commits/main/)

### [dify-rag-optimization](https://github.com/Shilin-Pro/dify-rag-optimization) · 简历问答检索实验

在两份脱敏简历、32 道题的小规模数据上，定位 PDF 文本切分导致的检索问题，并对切分、top_k、rerank 与阈值进行对照。

- 原始 81 个碎片平均仅 37 字；重建文本并使用父子分段后，top_k=6 的命中率由 72.4% 提升到 89.7%，top_k=10 为 93.1%。
- 记录无效方案与负面结果，区分候选召回不足和重排顺序问题；性能数据标注环境与样本范围。
- 实验规模有限，结果仅说明该数据集上的表现，不外推为企业知识库的通用效果。

### [excel2mysql](https://github.com/Shilin-Pro/excel2mysql) · 查数应用的数据准备工具

将 Excel/CSV 导入 MySQL，生成带业务口径的表结构描述，并检查可能影响 NL2SQL 的数据与结构问题。

## 做事方式

- 先确定验收标准，再让 Agent 按模块产出；审查 diff 后执行对应回归。
- 区分开发题集与留出题集，同时检查标准答案和评测器，避免把错误归因全部推给模型。
- 保留失败案例、结果存档与修改记录；效果数字限定到具体题集、版本和运行条件。

## 联系

深圳 · 17737359742 · 2144186907@qq.com
