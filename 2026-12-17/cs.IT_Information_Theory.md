# cs.IT | Information Theory | 2026-12-17

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/强化学习/Energy-Constrained_3D_UAV_Trajectory_Optimization_over_Multi-Access_Channels_via_Penalty_Barrier_Hybrid_Action_Deep_RL|Energy-Constrained 3D UAV Trajectory Optimization over Multi-Access Channels via Penalty Barrier Hybrid Action Deep RL]]

![[assets/2612.25228_figure.png|800]]

- **arXiv**: [2612.25228](https://arxiv.org/abs/2612.25228)
- **PDF**: https://arxiv.org/pdf/2612.25228
- **详细分析**: [[20_Research/Papers/强化学习/Energy-Constrained_3D_UAV_Trajectory_Optimization_over_Multi-Access_Channels_via_Penalty_Barrier_Hybrid_Action_Deep_RL|Energy-Constrained 3D UAV Trajectory Optimization over Multi-Access Channels via Penalty Barrier Hybrid Action Deep RL]]
- **作者**: Gülfem Akpınar, Elif Tuğçe Ceran, Melda Yuksel
- **cs 子类**: cs.IT, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 机器人, 世界模型
- **相关性评分**: 1.92（加权：强化学习 0.96，世界模型 0.16，机器人 0.8）
- **关联关键词**: RL, ComputerVision

#### 研究背景与动机

《Energy-Constrained 3D UAV Trajectory Optimization over Multi-Access Channels via Penalty Barrier Hybrid Action Deep RL》归入 强化学习、机器人、世界模型 方向。该论文围绕 Information Theory 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This paper aims to optimize the trajectory of a UAV for timely data collection from sensor groups randomly scattered across a designated area. The UAV collects data from each sensor group over a multiple access channel (MAC). It starts from and returns to the data center, navigating in three-dimensional (3D) space. The goal is to minimize the age of information (AoI) while accounting for the UAV's energy consumption. To achieve this, the UAV interacts with its environment to efficiently prioritize sensor groups, selecting the optimal sequence of visits and its subsequent locations. The problem is formulated as a constrained Markov decision process (CMDP) that incorporates states, hybrid actions (both discrete and continuous), transition probabilities, and rewards reflecting both utility and energy costs. Given the complexity of the problem and the uncertainty in transition probabilities, the framework employs a deep reinforcement learning (DRL) approach utilizing a penalty-based policy gradient optimization. Specifically, we propose a novel penalty barrier-based hybrid action policy optimization (PBHPO) policy with hybrid action spaces and a penalty-based optimization strategy. This scheme is also enhanced by $k$-means sensor grouping. This work significantly improves the efficiency of UAV-assisted data collection systems by integrating multi-access communication techniques with cutting-edge DRL algorithms, ensuring timely delivery of critical information in IoT applications.

</details>

---
