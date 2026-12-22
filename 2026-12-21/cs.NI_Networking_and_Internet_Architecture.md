# cs.NI | Networking and Internet Architecture | 2026-12-21

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/大模型/NOMA-Assisted_Adaptive_Semantic_Communication_for_Multimodal_UAV_Edge_Computing_in_Low-Altitude_3D_Urban_Networks|NOMA-Assisted Adaptive Semantic Communication for Multimodal UAV Edge Computing in Low-Altitude 3D Urban Networks]]

![[assets/2612.30881_figure.png|800]]

- **arXiv**: [2612.30881](https://arxiv.org/abs/2612.30881)
- **PDF**: https://arxiv.org/pdf/2612.30881
- **详细分析**: [[20_Research/Papers/大模型/NOMA-Assisted_Adaptive_Semantic_Communication_for_Multimodal_UAV_Edge_Computing_in_Low-Altitude_3D_Urban_Networks|NOMA-Assisted Adaptive Semantic Communication for Multimodal UAV Edge Computing in Low-Altitude 3D Urban Networks]]
- **作者**: Anamika Mangore, Bodhisattwa Baidya, Ayan Mondal
- **cs 子类**: cs.NI
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 强化学习
- **相关性评分**: 1.4（加权：大模型 0.4，强化学习 0.2，机器人 0.8）
- **关联关键词**: Multimodal, Agent, RL

#### 研究背景与动机

《NOMA-Assisted Adaptive Semantic Communication for Multimodal UAV Edge Computing in Low-Altitude 3D Urban Networks》归入 机器人、大模型、强化学习 方向。该论文围绕 Networking and Internet Architecture 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DRL, DeepSC-VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

UAV-enabled semantic communication~(SemCom) systems allow one device to offload per time slot and keep the semantic symbol count fixed, which wastes spectral resources and leaves compression gains on the table. This paper addresses both limitations by proposing a Non-Orthogonal Multiple Access (NOMA) assisted adaptive SemCom framework for multi-modal UAV mobile edge computing~(MEC) in low-altitude 3D urban environments. We jointly optimize NOMA power allocation, adaptive semantic symbol counts, UAV 3D trajectory, task offloading indicators, and computing resources through the proposed Adaptive NOMA-based Alternating and soft-Penalty Proximal Policy Optimization (ANA-P3O) algorithm, which combines an exact penalty-based discrete optimizer with soft penalty-based proximal policy optimization (PPO). Simulation results show that ANA-P3O achieves a reward gain of $25.86$ and a $2.1\%$ task delay reduction over the PA-P3O baseline. The agent also discovers on its own that symbol counts should rise as the UAV nears devices and drop when distant, tying compression directly to trajectory, something a fixed-codec system fundamentally cannot do.

</details>

---
