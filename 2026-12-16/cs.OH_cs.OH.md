# cs.OH | cs.OH | 2026-12-16

#arxiv #ComputerScience

**论文数**: 2

### [[20_Research/Papers/强化学习/World_Model_Planning_for_Autonomous_Mobile_Energy_Storage_in_Distribution_Network_Restoration|World Model Planning for Autonomous Mobile Energy Storage in Distribution Network Restoration]]

![[assets/2612.25117_figure.png|800]]

- **arXiv**: [2612.25117](https://arxiv.org/abs/2612.25117)
- **PDF**: https://arxiv.org/pdf/2612.25117
- **详细分析**: [[20_Research/Papers/强化学习/World_Model_Planning_for_Autonomous_Mobile_Energy_Storage_in_Distribution_Network_Restoration|World Model Planning for Autonomous Mobile Energy Storage in Distribution Network Restoration]]
- **作者**: Taoyuan Yu, Kui Wang, Jian Zhong, Zongdian Li, Tao Yu, Chen Chen
- **cs 子类**: 
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习, 大模型
- **相关性评分**: 1.3（加权：大模型 0.1，强化学习 0.4，世界模型 0.8）
- **关联关键词**: Agent, RL, WorldModel

#### 研究背景与动机

《World Model Planning for Autonomous Mobile Energy Storage in Distribution Network Restoration》归入 世界模型、强化学习、大模型 方向。该论文围绕 cs.OH 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MARL, PlaNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autonomous electric vehicles (AVs) offer zero dispatch delay for rapid critical load restoration during distribution outages. However, the dispatcher must operate under telemetry packet loss and delay while contending with reduced vehicle mobility from traffic signals darkened by outages and operational design domain (ODD) limits. We formulate AV dispatch on a coupled power, road, and fleet system as a partially observable Markov decision process (POMDP) and propose a world model planner grounded in network physics. A recurrent state-space model (RSSM) trained on logged episodes samples belief particles of the hidden system states from lossy telemetry. Candidate plans are scored across particles using a single step of network physics plus the continuation value from complete-information mixed-integer linear programming (MILP), while a trust region retains an expected-state MILP anchor unless most particles favor switching. On a coupled IEEE 33-bus and Sioux Falls testbed, the planner reduces weighted energy not served (wENS) by 52.9 kWh, or 14.7\%, compared with rolling MILP on stale telemetry, outperforms learned filtering and recurrent multi-agent reinforcement learning (MARL), closes 56\% of the gap to a complete-information oracle, and transfers to an IEEE 69-bus system without retuning. Further diagnostics confirm that physical plan scoring restores true decision rankings where purely neural value estimates rank nearly at random.

</details>

---

### [[20_Research/Papers/强化学习/Reliability-Map-Guided_Cooperative_UAV_Control_in_Secondary-Disaster-Affected_Environments|Reliability-Map-Guided Cooperative UAV Control in Secondary-Disaster-Affected Environments]]

![[assets/2612.24143_figure.png|800]]

- **arXiv**: [2612.24143](https://arxiv.org/abs/2612.24143)
- **PDF**: https://arxiv.org/pdf/2612.24143
- **详细分析**: [[20_Research/Papers/强化学习/Reliability-Map-Guided_Cooperative_UAV_Control_in_Secondary-Disaster-Affected_Environments|Reliability-Map-Guided Cooperative UAV Control in Secondary-Disaster-Affected Environments]]
- **作者**: Ying Han, Zhuohui Yao, Wenchi Cheng, Liping Liang, Tao Zhang
- **cs 子类**: 
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 大模型
- **相关性评分**: 1.1（加权：大模型 0.1，强化学习 0.2，机器人 0.8）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Reliability-Map-Guided Cooperative UAV Control in Secondary-Disaster-Affected Environments》归入 机器人、强化学习、大模型 方向。该论文围绕 cs.OH 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Cooperative unmanned aerial vehicles (UAVs) are widely recognized as an effective solution for rapidly restoring connectivity. However, secondary disasters may induce rapidly varying and spatially heterogeneous channel conditions. In such environments, links with similar geometric conditions may exhibit substantially different reliability due to composite fading and irregular shadowing, which fundamentally limits geometry- and rate-based control strategies. To address this challenge, we first characterize the link reliability using outage probability derived from Fisher-Snedecor $F$ composite fading, and define a low-outage reliability event that captures service feasibility. We then establish a probabilistic mapping between reliability states and observable channel features, enabling Bayesian inference of link reliability without full channel reconstruction. This formulation reveals that UAV motion control not only affects instantaneous communication performance, but also shapes the quality of reliability inference through spatially dependent observations. Building on this insight, we formulate a cooperative multi-UAV control problem that jointly optimizes reliability-aware service provisioning and uncertainty-aware exploration, and cast it as a decentralized partially observable Markov decision process. An uncertainty-adaptive multi-agent proximal policy optimization (UA-MAPPO) solution is employed to balance reliability learning and service exploitation. Simulation results demonstrate that the proposed method outperforms link-state estimation accuracy and reliable effective throughput over representative baselines.

</details>

---
