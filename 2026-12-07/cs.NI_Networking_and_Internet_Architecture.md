# cs.NI | Networking and Internet Architecture | 2026-12-07

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/强化学习/A_Reinforcement_Learning_Scheduling_Switching_Algorithm_for_Joint_Communication_and_Control_of_Teleoperated_Industrial_Robots|A Reinforcement Learning Scheduling Switching Algorithm for Joint Communication and Control of Teleoperated Industrial Robots]]

![[assets/2612.07211_first_page.png|800]]

- **arXiv**: [2612.07211](https://arxiv.org/abs/2612.07211)
- **PDF**: https://arxiv.org/pdf/2612.07211
- **详细分析**: [[20_Research/Papers/强化学习/A_Reinforcement_Learning_Scheduling_Switching_Algorithm_for_Joint_Communication_and_Control_of_Teleoperated_Industrial_Robots|A Reinforcement Learning Scheduling Switching Algorithm for Joint Communication and Control of Teleoperated Industrial Robots]]
- **作者**: Giacomo Avanzi, Marco Giordani, Malte Schellmann, Josef Eichinger, Michele Zorzi
- **cs 子类**: cs.NI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 0.9（加权：大模型 0.1，强化学习 0.8）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《A Reinforcement Learning Scheduling Switching Algorithm for Joint Communication and Control of Teleoperated Industrial Robots》归入 强化学习、大模型 方向。该论文围绕 Networking and Internet Architecture 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Industrial Internet of Things (IIoT) applications in smart factories require Ultra-Reliable Low Latency Communication (URLLC) to support time-critical control processes such as the remote control of Automated Guided Vehicles (AGVs). In this scenario, the performance of the control system strictly depends on the design of the underlying communication network, a paradigm referred to as Joint Communication and Control (JCC). Currently, Fifth Generation (5G) New Radio (NR) networks schedule resources based on fixed Grant-Based Scheduling (GBS) or Grant-Free Scheduling (GFS) configurations, which may be suboptimal given the dynamic and reconfigurable nature of IIoT networks. In this paper, we propose a novel scheduling algorithm based on two concurrent Reinforcement Learning (RL) agents, able to switch between GBS and GFS depending on network and control performance, and the type of traffic. We consider a scenario where multiple AGVs follow a predefined trajectory based on driving commands they receive from a remote 5G NR controller, and different traffic regimes. Simulation results demonstrate that the proposed algorithm outperforms static 5G NR GBS and GFS implementations in terms of both network and control metrics.

</details>

---
