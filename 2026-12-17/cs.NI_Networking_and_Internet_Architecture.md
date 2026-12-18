# cs.NI | Networking and Internet Architecture | 2026-12-17

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/强化学习/Peak_AoI-Aware_Resource_Allocation_for_Non-Uniform_Multi-UAV_Cooperative_Computing_Networks|Peak AoI-Aware Resource Allocation for Non-Uniform Multi-UAV Cooperative Computing Networks]]

![[assets/2612.26360_figure.png|800]]

- **arXiv**: [2612.26360](https://arxiv.org/abs/2612.26360)
- **PDF**: https://arxiv.org/pdf/2612.26360
- **详细分析**: [[20_Research/Papers/强化学习/Peak_AoI-Aware_Resource_Allocation_for_Non-Uniform_Multi-UAV_Cooperative_Computing_Networks|Peak AoI-Aware Resource Allocation for Non-Uniform Multi-UAV Cooperative Computing Networks]]
- **作者**: Binghan Lei, Kui Xu, Tao Zhou, Xiaochen Xia, Yongming Huang, Shengheng Liu
- **cs 子类**: cs.NI
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 大模型
- **相关性评分**: 1.1（加权：大模型 0.1，强化学习 0.2，机器人 0.8）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《Peak AoI-Aware Resource Allocation for Non-Uniform Multi-UAV Cooperative Computing Networks》归入 机器人、强化学习、大模型 方向。该论文围绕 Networking and Internet Architecture 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Low-altitude air-ground integrated networks are emerging as a promising paradigm for time-sensitive communication and computation services. In low-altitude scenarios with multiple unmanned aerial vehicles (UAVs), ground devices may experience uneven service conditions due to limited resources, channel dynamics, mobility, and stochastic task arrivals. These uneven conditions couple across wireless transmission, computing queues, service associations, and information freshness, giving rise to non-uniform low-altitude air-ground integrated networks (NU-LAGINs). In such networks, peak age of information (PAoI) naturally captures the worst-case information freshness under service non-uniformity, while minimizing system PAoI requires coupled decisions on communication, computation, service association, and UAV mobility. We therefore propose a joint resource allocation framework that decomposes the problem into communication and computation blocks and solves them alternately. For communication, we develop BCD-ADPG, a block coordinate descent method with an AoI-driven power control game that jointly optimizes topology, spectrum allocation, and transmit power while prioritizing high-AoI bottleneck devices. For computation, we propose MATSAC, a multi-agent twin soft actor-critic method with local observation inference that reconstructs missing global states from historical observations under partial observability and supports task offloading and trajectory design. Extensive simulations show that the proposed framework outperforms baselines in reducing system PAoI across diverse non-uniform settings.

</details>

---
