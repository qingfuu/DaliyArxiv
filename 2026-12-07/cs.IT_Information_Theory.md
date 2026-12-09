# cs.IT | Information Theory | 2026-12-07

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/具身智能/Task-Preserving_Embodied_Communication_through_Multirotor_Actuation|Task-Preserving Embodied Communication through Multirotor Actuation]]

![[assets/2612.06340_first_page.png|800]]

- **arXiv**: [2612.06340](https://arxiv.org/abs/2612.06340)
- **PDF**: https://arxiv.org/pdf/2612.06340
- **详细分析**: [[20_Research/Papers/具身智能/Task-Preserving_Embodied_Communication_through_Multirotor_Actuation|Task-Preserving Embodied Communication through Multirotor Actuation]]
- **作者**: Yewen Cao, Zheyan Qu, Yulin Shao
- **cs 子类**: cs.IT
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.5（加权：具身智能 1.2，大模型 0.1，机器人 0.2）
- **关联关键词**: Agent, EmbodiedAI, ComputerVision

#### 研究背景与动机

《Task-Preserving Embodied Communication through Multirotor Actuation》归入 具身智能、机器人、大模型 方向。该论文围绕 Information Theory 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

An unmanned aerial vehicle (UAV) can communicate even without transmitting a data-bearing radio signal. By deliberately choosing between two positions, it can convey a bit that a remote camera or radar reads simply by observing its location. This is the principle of embodied communication: information is carried by an agent's physical actions and recovered through sensing, offering an alternative when active wireless transmission is unavailable or undesirable. However, an agent cannot freely devote its actions to communication, as they must also fulfill its primary control task. This paper develops task-preserving embodied communication through multirotor actuation, exploiting the fact that different rotor-speed allocations can produce the same commanded thrust and body torques while altering their micro-Doppler signatures in reflected radio signals. Yet, decoding these messages is challenging because the receiver cannot associate observed rotor frequencies with individual rotors, and these frequencies also vary with unknown, time-varying flight-control commands. Consequently, each message corresponds to a family of possible sensing signatures rather than a unique one. We develop a control-profiled set-matching receiver that decodes messages from unlabeled blade-pass-frequency sets without identifying individual rotors or estimating the control trajectory. We establish finite-observation identifiability and robust detection guarantees, and formulate a codebook optimization that maximizes worst-case sensing distinguishability under actuator and switching constraints. Numerical results reveal that greater actuation redundancy does not necessarily improve communication reliability, highlighting the importance of both physical feasibility and sensing distinguishability.

</details>

---
