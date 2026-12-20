# cs.DC | Distributed, Parallel, and Cluster Computing | 2026-12-18

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/具身智能/Beyond_Stage_Isolation_Cross-Stage_Encoder_Reuse_and_I_O--Compute_Orchestration_for_Open-Loop_VLA_RL_Post-Training|Beyond Stage Isolation: Cross-Stage Encoder Reuse and I/O--Compute Orchestration for Open-Loop VLA RL Post-Training]]

![[assets/2612.28239_figure.png|800]]

- **arXiv**: [2612.28239](https://arxiv.org/abs/2612.28239)
- **PDF**: https://arxiv.org/pdf/2612.28239
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_Stage_Isolation_Cross-Stage_Encoder_Reuse_and_I_O--Compute_Orchestration_for_Open-Loop_VLA_RL_Post-Training|Beyond Stage Isolation: Cross-Stage Encoder Reuse and I/O--Compute Orchestration for Open-Loop VLA RL Post-Training]]
- **作者**: Ming Li, Ziqi Shi, Jiaxin Lai, Juntao Huang, Qiang Wang, Shaohuai Shi
- **cs 子类**: cs.DC
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 大模型
- **相关性评分**: 1.8（加权：具身智能 1.5，大模型 0.1，强化学习 0.2）
- **关联关键词**: Multimodal, RL, Systems

#### 研究背景与动机

《Beyond Stage Isolation: Cross-Stage Encoder Reuse and I/O--Compute Orchestration for Open-Loop VLA RL Post-Training》归入 具身智能、强化学习、大模型 方向。该论文围绕 Distributed, Parallel, and Cluster Computing 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：FlexRL, VERL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL)-based post-training has become an important approach for improving multimodal models but incurs substantial overhead due to its iterative, multi-stage workflow. Existing systems primarily organize model execution around algorithmic stages. This stage-bounded execution model limits both computation reuse and I/O-compute overlap. In vision-intensive open-loop vision-language-action (VLA) post-training, different stages repeatedly encode the same visual inputs, resulting in substantial computational redundancy. Meanwhile, I/O operations, including input preparation, inter-stage data transfer, and output post-processing, incur substantial overhead. Stage-local pipelining overlaps these operations with computation within each RL stage, but cannot fully hide their latency. We present a system for efficient VLA RL post-training that organizes model computation and I/O across stage boundaries according to reuse relationships and task dependencies. Our design introduces two complementary mechanisms. First, version-aware encoder reuse shares visual representations across stages while preserving parameter-version consistency and gradient propagation. Second, a graph-based I/O-compute orchestrator integrates an offline planner and an event-driven runtime. Its planner uses profiled costs to choose task granularity and execution order, while its runtime uses the resulting plan to overlap I/O and model computation across stages. Across dense and MoE models, visual input lengths, and cluster sizes, our system achieves end-to-end speedups of up to 2.80x over VERL with TransferQueue and 2.17x over RLinf.

</details>

---
