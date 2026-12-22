# cs.AI | Artificial Intelligence | 2026-12-21

#arxiv #ComputerScience

**论文数**: 32

### [[20_Research/Papers/具身智能/AuroRUA_Training_VLMs_into_Open-Source_Robot-Use_Agents_with_Reflective_Fine-Tuning|AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning]]

![[assets/2612.31345_figure.png|800]]

- **arXiv**: [2612.31345](https://arxiv.org/abs/2612.31345)
- **PDF**: https://arxiv.org/pdf/2612.31345
- **详细分析**: [[20_Research/Papers/具身智能/AuroRUA_Training_VLMs_into_Open-Source_Robot-Use_Agents_with_Reflective_Fine-Tuning|AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning]]
- **作者**: Rui Li, Zexin He, Chengkai Jin, Zhi Hou, Xingang Pan
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.1（加权：具身智能 0.6，大模型 0.4，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Contact-GraspNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme. We design a harness comprising a complementary toolset, offering alternative perception and execution solutions in challenging tasks while remaining simple to learn. We further propose reflective fine-tuning (ReF$^2$T), a reflection-guided self-training method that improves the agent by learning from its own mistake-recovery trajectories. Unlike unguided self-exploration from the beginning of a task, ReF$^2$T guides the agent on both where to explore, by resuming exploration from the turn at the root of the failure, and how to explore, by leveraging reflections from an audit agent to discover more promising solutions. This enables more effective and targeted learning from failures. Trained with LIBERO assets in pure simulation with a single Franka arm, AuroRUA generalizes effectively to real-world unseen objects and tasks, using previously unseen AgileX Piper single-arm and bimanual setups. Quantitatively, AuroRUA achieves an 80.9% success rate on all four suites of LIBERO-PRO, with better generalization on ManiSkill3 than prior methods. Additionally, AuroRUA executes 5-50$\times$ faster than prior methods with extensive reasoning.

</details>

---

### [[20_Research/Papers/大模型/SOLO_Self-Supervised_On-Policy_RL_from_Offline_Agent_Interactions|SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions]]

![[assets/2612.31328_first_page.png|800]]

- **arXiv**: [2612.31328](https://arxiv.org/abs/2612.31328)
- **PDF**: https://arxiv.org/pdf/2612.31328
- **详细分析**: [[20_Research/Papers/大模型/SOLO_Self-Supervised_On-Policy_RL_from_Offline_Agent_Interactions|SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions]]
- **作者**: Ethan Mendes, Syrine Belakaria, Alan Ritter, Jennifer Neville, Jihoon Tack
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 世界模型
- **相关性评分**: 1.47（加权：大模型 0.95，强化学习 0.36，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions》归入 大模型、强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Terminal-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Online reinforcement learning (RL) has driven progress in large language model (LLM) agents, but building and running RL environments that faithfully simulate real-world workflows has become a bottleneck. We propose SOLO, a framework for on-policy RL from recorded interactions (i.e., offline trajectories) without building or simulating such environments. Our key idea is to turn offline trajectories into self-supervised tasks that train agents to reason about how actions play out in the environment. Specifically, we replace random actions or observations with plausible alternatives and reward the policy for identifying them in a single response. Across agent benchmarks, SOLO outperforms behavior cloning and world modeling baselines and provides an effective initialization for online RL. More importantly, SOLO achieves large gains on tasks harder than those seen in training and transfers to a new task in the same environment, where behavior cloning collapses, suggesting that learning to reason about environment dynamics helps agents generalize beyond their training data. Finally, being on-policy, SOLO avoids the forgetting of behavior cloning when learning new domains sequentially.

</details>

---

### [[20_Research/Papers/世界模型/Physiological_world_models_need_an_explicit_model_of_observation|Physiological world models need an explicit model of observation]]

![[assets/2612.31082_first_page.png|800]]

- **arXiv**: [2612.31082](https://arxiv.org/abs/2612.31082)
- **PDF**: https://arxiv.org/pdf/2612.31082
- **详细分析**: [[20_Research/Papers/世界模型/Physiological_world_models_need_an_explicit_model_of_observation|Physiological world models need an explicit model of observation]]
- **作者**: Nicholas Konz, Geffen Cooper, Jie Peng, Tianlong Chen, Radu Marculescu
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: WorldModel

#### 研究背景与动机

《Physiological world models need an explicit model of observation》归入 世界模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Physiological world models (PWMs) represent a person's evolving internal physiological state from incomplete measurements. By predicting how variables such as blood pressure, heart rate, or glucose evolve between observations and respond to treatments, behavioral changes, or environmental exposures, PWMs could anticipate clinically significant physiological changes. Yet, clinical decisions, sensor conditions, and resource constraints also shape which measurements are obtained, when, and how reliably they reflect the underlying state. PWMs must therefore couple a transition model of physiological dynamics with an observation model of measurement acquisition, availability, and quality. Jointly modeling these components can improve state estimation during measurement gaps, improve prediction reliability under changing acquisition conditions, and guide the allocation of limited sensing resources. Evaluating these capabilities requires distinguishing acquisition, inference, and response errors that simple agreement with recorded measurements can obscure. Ultimately, we envision PWMs informing both measurement and treatment decisions to anticipate physiological changes and improve health outcomes.

</details>

---

### [[20_Research/Papers/具身智能/ExecWorld_Sim-Ready_World_Modeling_from_Embodied_Videos_via_Task-Execution_Feedback|ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback]]

![[assets/2612.31059_figure.png|800]]

- **arXiv**: [2612.31059](https://arxiv.org/abs/2612.31059)
- **PDF**: https://arxiv.org/pdf/2612.31059
- **详细分析**: [[20_Research/Papers/具身智能/ExecWorld_Sim-Ready_World_Modeling_from_Embodied_Videos_via_Task-Execution_Feedback|ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback]]
- **作者**: Zikai Wang, Zhilu Zhang, Zhixiong Ma, Hongzhi Zhang, Hui Li, Wangmeng Zuo
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.5，大模型 0.3，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ExecWorld, NeoWorld, Real-to-Sim, Real2Gym, Real2Sim, Video2World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multimodal LLM agents offer a promising paradigm for building simulation-ready worlds from embodied manipulation videos via code synthesis. However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources. We present ExecWorld, an agentic framework that closes the refinement loop through an iterative execute-feedback-refine cycle. By running both demonstrated and probing manipulation tasks in simulation, ExecWorld extracts structured and quantified feedback across visual consistency, physical validity, and task constraints. This multi-level evidence identifies failure causes and guides targeted revisions to both the world representation and its associated policies. Extensive experiments on the Video2World benchmark demonstrate that ExecWorld achieves a state-of-the-art V2WScore of 68.14 and outperforms existing automated agentic baselines, with substantial gains in physical validity and complex manipulation success.

</details>

---

### [[20_Research/Papers/大模型/LLM-based_Multi-Agent_Coordination_for_Supply_Chain_Disruption_Recovery_under_Partial_Information|LLM-based Multi-Agent Coordination for Supply Chain Disruption Recovery under Partial Information]]

![[assets/2612.30988_figure.png|800]]

- **arXiv**: [2612.30988](https://arxiv.org/abs/2612.30988)
- **PDF**: https://arxiv.org/pdf/2612.30988
- **详细分析**: [[20_Research/Papers/大模型/LLM-based_Multi-Agent_Coordination_for_Supply_Chain_Disruption_Recovery_under_Partial_Information|LLM-based Multi-Agent Coordination for Supply Chain Disruption Recovery under Partial Information]]
- **作者**: Ge Zheng, Guangya Hao, Lea Karbevska, Alexandra Brintrup
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.1（加权：大模型 1.1）
- **关联关键词**: LLM, Agent, Systems

#### 研究背景与动机

《LLM-based Multi-Agent Coordination for Supply Chain Disruption Recovery under Partial Information》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Supply chain disruption recovery requires timely coordination among firms with partial information. We investigate large language model (LLM)-based coordination in simulated production recovery involving a buyer, supplier, and carrier. We evaluate three LLM-based multi-agent settings (baseline, decision aids, and decision aids with guardrails) against a rule-based benchmark using 192 disruption cases. Baseline LLM agents incur higher operating costs than the benchmark. The setting with decision aids reduces cost-inefficient recoveries but increases missed recovery opportunities. Guardrails reduce costs relative to decision aids alone, but identifying the least-cost recovery package remains challenging. This highlights the importance of information acquisition and action constraints.

</details>

---

### [[20_Research/Papers/大模型/SonoArena_Formulating_and_Benchmarking_Agentic_Decision-Making_in_Ultrasound_Examination|SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination]]

![[assets/2612.30897_figure.png|800]]

- **arXiv**: [2612.30897](https://arxiv.org/abs/2612.30897)
- **PDF**: https://arxiv.org/pdf/2612.30897
- **详细分析**: [[20_Research/Papers/大模型/SonoArena_Formulating_and_Benchmarking_Agentic_Decision-Making_in_Ultrasound_Examination|SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination]]
- **作者**: Anjie Le, Zhiyuan Zhu, Can Peng, Jacques Souquet, Xin Yang, Cheng Ouyang, J. Alison Noble
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 世界模型
- **相关性评分**: 1.07（加权：大模型 0.55，强化学习 0.36，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination》归入 大模型、强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient. Previous work on ultrasound AI has largely overlooked this decision loop. In this work, we formulate ultrasound examination as a partially observable Markov decision process (POMDP), in which diagnostic evidence is revealed only when the corresponding acquisition action is taken. Building on this formulation, we introduce SonoArena, an interactive benchmark in which ultrasound agents sequentially acquire diagnostic evidence and decide what to report. We theoretically characterize the operating regimes of different policy types, which is then supported by the empirical results. We benchmark 24 Large Language Model (LLM)-based policy configurations, spanning general-purpose and task-trained policies. The strongest task-trained policy outperforms the evaluated baselines overall, but remains below the reference, leaving room for more targeted training methods. These results demonstrate the necessity and feasibility of evaluating and training ultrasound agents not only by how well they interpret acquired observations, but also by whether they can make the right decision about what to acquire to support their conclusions. Code is available at https://github.com/ale256/SonoArena.

</details>

---

### [[20_Research/Papers/具身智能/A_mazing_swarm_transports_a_payload_to_target_using_embodied_and_decentralized_interactions|A mazing swarm transports a payload to target using embodied and decentralized interactions]]

![[assets/2612.30835_figure.png|800]]

- **arXiv**: [2612.30835](https://arxiv.org/abs/2612.30835)
- **PDF**: https://arxiv.org/pdf/2612.30835
- **详细分析**: [[20_Research/Papers/具身智能/A_mazing_swarm_transports_a_payload_to_target_using_embodied_and_decentralized_interactions|A mazing swarm transports a payload to target using embodied and decentralized interactions]]
- **作者**: Eduardo Calvo, Luco Buise, Matan Yah Ben Zion
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, Systems

#### 研究背景与动机

《A mazing swarm transports a payload to target using embodied and decentralized interactions》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Cooperative transport in complex environments prevails in ants, but remains difficult to implement in robotic swarms. Here we propose a decentralized approach where a swarm cooperatively transports a payload to a target in a complex maze. We show that combining mechanical interactions embodied in the robots' physical design with a distributed information-relaying-protocol between neighbors successfully guides a payload to a target. The embodied design makes the robots independent of explicit sensing of the payload or obstacles and alleviates the need for a steering mechanism; the distributed information-relaying-protocol makes the swarm independent of direct global-information or a central coordinating-element, facilitating transport even in the absence of a direct line-of-sight. The approach is hierarchical: at the physical layer, cooperative transport spontaneously emerges but at a random direction; at the logical layer, a minimal communication protocol guides the transport to the target. Using physical robots we establish that transport is cooperative, and using numerical simulations we show that the decentralized protocol is scalable, optimal, and adaptive to a changing environment.

</details>

---

### [[20_Research/Papers/强化学习/Grounding_Partner_Intent_in_Physical_Outcomes_for_Cooperative_Robot_Support|Grounding Partner Intent in Physical Outcomes for Cooperative Robot Support]]

![[assets/2612.30770_figure.png|800]]

- **arXiv**: [2612.30770](https://arxiv.org/abs/2612.30770)
- **PDF**: https://arxiv.org/pdf/2612.30770
- **详细分析**: [[20_Research/Papers/强化学习/Grounding_Partner_Intent_in_Physical_Outcomes_for_Cooperative_Robot_Support|Grounding Partner Intent in Physical Outcomes for Cooperative Robot Support]]
- **作者**: Josse Van de Kerckhove, Victor Tuytte, Pieter Van Molle, Bart Dhoedt, Pieter Simoens
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Grounding Partner Intent in Physical Outcomes for Cooperative Robot Support》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PointNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

When two robots that were not designed or trained together must work on the same object, they need a simple way to coordinate. We study an asymmetric form of this zero-shot cooperation, in which the two robots are never trained jointly. An acting robot arm announces in natural language what it will do to an object, and a support arm must decide where to grip or hold the object, and from which direction, so that the action succeeds. The message, and not the object's position and orientation, determines the right choice: different support actions can be applied to a given geometry depending on the partner's stated intent, for example when a leg is screwed in or unscrewed. We present CoCoA (Communicating Cooperative Affordances), a policy for the support robot. For each candidate support action, CoCoA predicts how the object will move and scores that motion against the stated intent. After a failed attempt, it also uses the motion it observed. On 14 simulated tasks with four pieces of furniture, CoCoA reaches the highest overall support success: 60.0 percent, against 40.7 percent for the strongest baseline. Changing only the message changes the support action that CoCoA selects. In a qualitative demonstration, a real UR3 arm executed CoCoA's support action.

</details>

---

### [[20_Research/Papers/机器人/MiND-SLAM_A_Microcontroller-deployable_Neural_Dense_SLAM|MiND-SLAM: A Microcontroller-deployable Neural Dense SLAM]]

![[assets/2612.30703_figure.png|800]]

- **arXiv**: [2612.30703](https://arxiv.org/abs/2612.30703)
- **PDF**: https://arxiv.org/pdf/2612.30703
- **详细分析**: [[20_Research/Papers/机器人/MiND-SLAM_A_Microcontroller-deployable_Neural_Dense_SLAM|MiND-SLAM: A Microcontroller-deployable Neural Dense SLAM]]
- **作者**: Luca Crupi, Lorenzo Lamberti, Alessandro Giusti, Daniele Palossi
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics, Systems

#### 研究背景与动机

《MiND-SLAM: A Microcontroller-deployable Neural Dense SLAM》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We present MiND-SLAM, the first neural dense SLAM system that runs entirely on an ultra-low-power microcontroller unit (MCU): a device 3-4 orders of magnitude less capable than the GPUs required for existing approaches. Neural SLAM algorithms track camera poses and learn a signed distance function to encode the map implicitly in the network parameters, requiring up to several GB of memory. MiND-SLAM builds upon the state-of-the-art Co-SLAM and redefines it with several key contributions, from efficient keyframe selection and pixel sampling to backpropagation-free pose refinement and quantization-aware learning. Compared to Co-SLAM and tested on TUM RGB-D, Replica, and Synthetic datasets, our work achieves a massive reduction in the memory footprint (up to 437$\times$ less) and in computation (up to 417$\times$ fewer Ops/frame) with a small increase in trajectory error (worst case: from 0.9 to 2.2 cm on Replica) and map error (worst case: from 2.7 to 4.6 cm on Synthetic). Finally, deployed on a GWT GAP9 MCU, MiND-SLAM runs at 1.9 frame/s within only 56 mW, i.e., 5700$\times$ smaller power envelope than an NVIDIA RTX4080 GPU (at peak), opening unprecedented research directions in resource-constrained robotics and battery-powered embedded systems.

</details>

---

### [[20_Research/Papers/具身智能/Do_World-Action_Models_Need_Dense_World_Context_Progressive_Sparse_Forcing_for_Action_DiTs|Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs]]

![[assets/2612.30683_figure.png|800]]

- **arXiv**: [2612.30683](https://arxiv.org/abs/2612.30683)
- **PDF**: https://arxiv.org/pdf/2612.30683
- **详细分析**: [[20_Research/Papers/具身智能/Do_World-Action_Models_Need_Dense_World_Context_Progressive_Sparse_Forcing_for_Action_DiTs|Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs]]
- **作者**: Hua Hu, Zikang Zhou, Chengtai Cao, Peiliang Li, Xiaozhi Chen, Jianping Wang
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.4（加权：具身智能 0.9，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Action-World, Action-to-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World-Action Models (WAMs) built on Diffusion Transformers (DiTs) have become a powerful framework for embodied control, generating actions by denoising action tokens conditioned on visual world states. Across diverse visual conditioning layouts, existing WAMs typically ground action prediction through dense action-to-world attention at every DiT layer. This raises an underexplored question: which visual tokens do noisy action tokens attend to during denoising? Analyzing WAMs under mainstream conditioning layouts, we find that dense conditioning often becomes homogenized across depth and task phases, and frequently anchors on task-irrelevant regions rather than action-relevant physical cues. To make visual grounding adaptive, we introduce Progressive Sparse Forcing (PSF), a general action-to-world conditioning framework that converts dense visual-context aggregation into active visual focusing. PSF couples a depth-decaying sparsity schedule with an end-to-end learned action-world router, forcing noisy action tokens to select denoising-relevant visual context from the original training objective. On robotic manipulation, PSF improves closed-loop success on LIBERO and substantially strengthens zero-shot spatial robustness on LIBERO-Plus. On autonomous driving, it improves long-horizon planning performance across 4K-100K training clips from the PhysicalAI-AV dataset. Beyond accuracy, PSF reaches strong performance with fewer action denoising steps and reduces inference computation via sparse conditioning.

</details>

---

### [[20_Research/Papers/大模型/ASPECT_Agent-Specific_Parameter-Efficient_Core_Tuning_for_Multi-Agent_LLM_Workflows|ASPECT: Agent-Specific Parameter-Efficient Core Tuning for Multi-Agent LLM Workflows]]

![[assets/2612.30585_figure.png|800]]

- **arXiv**: [2612.30585](https://arxiv.org/abs/2612.30585)
- **PDF**: https://arxiv.org/pdf/2612.30585
- **详细分析**: [[20_Research/Papers/大模型/ASPECT_Agent-Specific_Parameter-Efficient_Core_Tuning_for_Multi-Agent_LLM_Workflows|ASPECT: Agent-Specific Parameter-Efficient Core Tuning for Multi-Agent LLM Workflows]]
- **作者**: Yuanjun Li, Dapeng Li, Lingming Zeng, Shengtao Zhang, Rong Shen, Mingchao Zhang, Lin Cheng, Yiqun Chen, Xin Xin, Bin Zhang, Zhiwei Xu
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习
- **相关性评分**: 1.2（加权：大模型 1，强化学习 0.2）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《ASPECT: Agent-Specific Parameter-Efficient Core Tuning for Multi-Agent LLM Workflows》归入 大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：HyperMARL, MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language model multi-agent workflows increasingly use reinforcement learning to optimize specialized agents toward a shared system-level objective. This raises a fundamental question of what should be shared across agents and what should remain agent-specific. Existing parameter-sharing strategies either force multiple agents to update the same adaptation parameters or separate their adaptations entirely, creating a tension between parameter reuse and individual adaptation. To this end, we propose Agent-Specific Parameter-Efficient Core Tuning (ASPECT), which separates shared task-aligned adaptation structure from agent-specific parameter updates. ASPECT constructs a shared adaptation space from task calibration data and assigns each agent a compact private core within this space. This design allows agents to reuse common task structure while retaining distinct parameter adaptations and workflow-level coordination. Extensive experiments on Math and Code tasks demonstrate that ASPECT achieves a stronger performance--parameter efficiency trade-off than representative parameter-sharing baselines, with over 90% fewer trainable parameters. Our code is available at https://github.com/MaoMaoLYJ/ASPECT.

</details>

---

### [[20_Research/Papers/强化学习/InScribe_Internalizing_Scaffolds_through_Agentic_Reinforcement_Learning|InScribe: Internalizing Scaffolds through Agentic Reinforcement Learning]]

![[assets/2612.30546_first_page.png|800]]

- **arXiv**: [2612.30546](https://arxiv.org/abs/2612.30546)
- **PDF**: https://arxiv.org/pdf/2612.30546
- **详细分析**: [[20_Research/Papers/强化学习/InScribe_Internalizing_Scaffolds_through_Agentic_Reinforcement_Learning|InScribe: Internalizing Scaffolds through Agentic Reinforcement Learning]]
- **作者**: Chunyu Sun, Jiahao Zhang, Yuchen Cao, Bowei Zeng, Siyi Li
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.0（加权：大模型 0.2，强化学习 0.8）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《InScribe: Internalizing Scaffolds through Agentic Reinforcement Learning》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：EvoHarness-RL, NuRL, Terminal-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning with verifiable rewards trains coding and terminal agents from expensive rollouts, yet a task on which every rollout fails yields no group-relative solver signal and is discarded. Such failures need not mark the model's limits: with the weights frozen, different harnesses--the programs that organize the agent's planning, tool use, and verification--recover a substantial share of them, and a short teacher diagnosis of the failed attempts recovers more of the remainder. Can these gains outlast the support that made them possible? We treat harnesses and hints as scaffolds: supports put up during training and taken down once the policy has learned what they made reachable. InScribe is a two-stage on-policy RL recipe for internalizing the benefits of both. In Stage I the policy writes its own harness before each task, so that choosing how to work becomes one of its actions; each harness is used once and discarded. In Stage II, training continues on the tasks that a Stage-I probe leaves unsolved under both the stock harness and sampled rewrites, keeping harness generation and adding a verifier-informed teacher diagnosis as context rather than as a prediction target. Main evaluations run under fixed harnesses, with no generated harness and no teacher hint. A 9B student trained this way outperforms Stock RL by 7.49 percentage points on Terminal-Bench 2.0 and 6.74 on SWE-bench Verified. Its scores are 10.1 and 11.0 points above those of its base model, respectively. The gains hold under harnesses it never trained with and transfer to function-calling and interactive-agent benchmarks it never saw. Through scaffolded training, the policy learns to use harnesses more effectively and retains that ability in its weights.

</details>

---

### [[20_Research/Papers/大模型/Ask_Less,_Ask_Right_Evaluating_Multi-Turn_History_Taking_in_Single-_and_Multi-Specialty_Clinical_LLM_Agents|Ask Less, Ask Right: Evaluating Multi-Turn History Taking in Single- and Multi-Specialty Clinical LLM Agents]]

![[assets/2612.30413_first_page.png|800]]

- **arXiv**: [2612.30413](https://arxiv.org/abs/2612.30413)
- **PDF**: https://arxiv.org/pdf/2612.30413
- **详细分析**: [[20_Research/Papers/大模型/Ask_Less,_Ask_Right_Evaluating_Multi-Turn_History_Taking_in_Single-_and_Multi-Specialty_Clinical_LLM_Agents|Ask Less, Ask Right: Evaluating Multi-Turn History Taking in Single- and Multi-Specialty Clinical LLM Agents]]
- **作者**: Aniruddha Mukherjee, Adithya Ubaradka, Hrishikesh Haritas
- **cs 子类**: cs.AI, cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.05（加权：大模型 1.05）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Ask Less, Ask Right: Evaluating Multi-Turn History Taking in Single- and Multi-Specialty Clinical LLM Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DoctorAgent-RL, MMedAgent-RL, MedQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

LLM doctors are increasingly popular due to their accessibility, speed and low cost. However, most benchmarks evaluating them are exam-style MCQs - where the full case history is available ab initio and 4 options are provided. Whereas, in the real clinics, patients arrive with an initial complaint, and clinicians ask questions to uncover key case information to make a diagnosis i.e. a multi-turn conversation. Several works examine the drop in performance from exam-style benchmarks to realistic multi-turn settings without 4 answer choices (i.e. free text evaluation). Recently, Multi-agent clinical LLM frameworks, which mimic a hospital -- with various agents specializing in different fields of medicine -- have emerged as the new standard for LLM medical diagnosis. However, Multi-agent frameworks have only been evaluated on exam-style benchmarks. Remedying this, we measure the deterioration of single and multi-agents when switching from these benchmarks to the realistic multi-turn free text setup across $1{,}389$ cases ($1{,}269$ MedQA and $120$ NEJM). Importantly, both frameworks are given the same limit on the number of questions they can ask. On MedQA, single-agent frameworks drop from $85.0\%$ to $39.8\%$, multi-agents drop from $84.6\%$ to $46.4\%$. This reduction in deterioration is backed by the higher fraction of patient facts uncovered through conversations. While the gap has reduced in multi-agent frameworks, it is still significant. To this end, we propose techniques including better architectures (the hub) and applying post-training techniques through GRPO-RLVR (left for future work) to improve the doctor's question asking abilities.

</details>

---

### [[20_Research/Papers/具身智能/Executable_but_Not_Composable_Diagnosing_Compositional_Generalization_Failures_in_Vision-Language-Action_Models|Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models]]

![[assets/2612.30380_figure.png|800]]

- **arXiv**: [2612.30380](https://arxiv.org/abs/2612.30380)
- **PDF**: https://arxiv.org/pdf/2612.30380
- **详细分析**: [[20_Research/Papers/具身智能/Executable_but_Not_Composable_Diagnosing_Compositional_Generalization_Failures_in_Vision-Language-Action_Models|Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models]]
- **作者**: Zhaoyang Shi, Xin Zhou, Xinzhu Dong, Miao Jin, Wuxuan Gong, Chen Wei, Xiaobo Liu, Jitong Huo, Pengbo Wang, Weiran Xu
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 2.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models have shown strong performance across a wide range of robotic manipulation tasks. As they are extended to more complex tasks, a natural requirement is compositional generalization, the ability to execute novel combinations of learned skills. However, current VLAs often fail at such recombination, and the reasons for this failure remain poorly understood. In this work, we study compositional generalization in VLAs through four progressively stricter levels, from executing low-level skills (e.g., moving the end-effector or closing the gripper) to following unseen multi-step plans composed of learned skills. We find that fine-tuned VLAs often rely on visual shortcuts rather than follow instructions, even for a single low-level skill. Skills that succeed individually remain fragile when chained, and following multi-step plans requires training on them. Most notably, even with such training, policies almost completely fail to recombine learned skills into an unseen task, although every constituent skill remains executable in isolation. Our analysis traces these failures to three factors: late termination of completed skills, early activation of upcoming skills, and limited coverage of skill combinations in pretraining. Targeting these factors, we highlight the value of compositional coverage in pretraining and show that supervision at skill boundaries and hierarchical execution substantially alleviate such failures, pointing to concrete directions for building compositional VLAs.

</details>

---

### [[20_Research/Papers/具身智能/Learning_from_Last-Mile_Failures_in_Fine-Grained_Robotic_Manipulation|Learning from Last-Mile Failures in Fine-Grained Robotic Manipulation]]

![[assets/2612.30370_figure.png|800]]

- **arXiv**: [2612.30370](https://arxiv.org/abs/2612.30370)
- **PDF**: https://arxiv.org/pdf/2612.30370
- **详细分析**: [[20_Research/Papers/具身智能/Learning_from_Last-Mile_Failures_in_Fine-Grained_Robotic_Manipulation|Learning from Last-Mile Failures in Fine-Grained Robotic Manipulation]]
- **作者**: Yanzhe Chen, Zechen Bai, Zhijun Cao, Yiqi Lin, Guoqiang Liang, Kevin Yuchen Ma, Mike Zheng Shou
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Learning from Last-Mile Failures in Fine-Grained Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CFGRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Fine-grained robotic manipulation operates at tight tolerances; therefore, real-robot data collection inevitably yields many failed trials. Standard practice discards these failures or compresses each into a scalar reward, preference, or advantage. We take a global view: all trials form one record of how a task is performed, and success is a label set by the task tolerance. This record reveals a sharp regularity: most failures are last-mile, reproducing the successful motion and departing only where contact decides the outcome. We show that this structure turns a trajectory-level outcome label into a precise correction signal. (i) Every two-weight guidance rule over success-, failure-, and null-conditioned predictions, including existing attraction, repulsion, and two-branch rules, acts along one contrast direction and differs only in its gain. (ii) This direction aligns with the task-critical correction whenever a measurable scaffold ratio is below one, as for last-mile failures, so one label per trajectory localizes the error without step annotations. On this basis, we propose CALM (Contrast At the Last Mile), which trains a world action model with outcome tokens and applies contrastive denoising guidance that attracts actions toward success and repels them from failure. On six real-robot tasks, CALM improves average success by 12.8 points over the standard baseline, with gains on every task, and loses this gain once off-scaffold failures raise the scaffold ratio above one, as the validity condition predicts. Project Page: https://showlab.github.io/CALM/.

</details>

---

### [[20_Research/Papers/强化学习/Factored_Q-Chunking|Factored Q-Chunking]]

![[assets/2612.30343_figure.png|800]]

- **arXiv**: [2612.30343](https://arxiv.org/abs/2612.30343)
- **PDF**: https://arxiv.org/pdf/2612.30343
- **详细分析**: [[20_Research/Papers/强化学习/Factored_Q-Chunking|Factored Q-Chunking]]
- **作者**: Zecheng Zhu, Hongze Yu, Stephen James
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 2.12（加权：具身智能 0.9，强化学习 0.36，世界模型 0.16，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Factored Q-Chunking》归入 具身智能、机器人、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：BiGym。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) from demonstrations can teach robots long-horizon manipulation skills despite sparse rewards. Q-chunking, a simple and effective recipe for this setting, has the policy output a short sequence (a chunk) of future actions and scores the whole chunk with one critic. However, it commits every joint of the robot to the same chunk, even though many robots combine parts that act on different time scales, such as a mobile base carrying two arms, or an arm carrying a dexterous hand. Letting some joints re-plan mid-chunk breaks value learning, because a critic over the full chunk then scores actions that are never executed. We propose Factored Q-Chunking (FQC), which commits a slow part of the action for the full chunk, re-plans a fast part halfway through, and gives each part its own critic that scores exactly the actions that part executes. FQC selects actions by ranking candidates with these critics; since ranking is itself the largest single step over released Q-chunking, we compare with a single critic that ranks the same candidates. Against it, FQC improves online fine-tuning on DexJoCo (arm and hand; pooled success 0.231 to 0.327), is on par on BiGym (base and two arms; 0.440 and 0.480), and succeeds in 40 of 60 episodes against 28 on a real humanoid arm with a dexterous hand. Ablations show that matching each critic to what is actually executed is essential.

</details>

---

### [[20_Research/Papers/具身智能/Robot_Design-and-Use_Agent_Towards_Autonomous_Embodied_Morphology-Control_Co-Design_for_Modular_Manipulators|Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators]]

![[assets/2612.30328_figure.png|800]]

- **arXiv**: [2612.30328](https://arxiv.org/abs/2612.30328)
- **PDF**: https://arxiv.org/pdf/2612.30328
- **详细分析**: [[20_Research/Papers/具身智能/Robot_Design-and-Use_Agent_Towards_Autonomous_Embodied_Morphology-Control_Co-Design_for_Modular_Manipulators|Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators]]
- **作者**: Alfonsus Rodriques Rendy, Jiacheng Liu, Zeyu Xiao, Hao Wen, Ya-Qin Zhang, Yuanchun Li
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.9（加权：具身智能 1.2，大模型 0.6，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EvoGym, RDUA-Bench, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Modular robots enable task-specific morphological adaptation, but exploiting this flexibility requires jointly optimizing module configurations and control policies over a combinatorial design space. Effective co-design demands spatial and physical reasoning over configuration-dependent kinematics and dynamics, including workspace reachability, collision avoidance, and motion feasibility. While recent multimodal agents have improved spatial and physical reasoning capabilities and enabled Robot-Use Agents (RUAs), whether these capabilities extend to morphology-control co-design remains largely unexplored. We introduce Robot Design-and-Use Agents (RDUAs), extending RUAs from operating static hardware to jointly designing morphologies and synthesizing task-specific control policies. We also present RDUA-Bench, a benchmark of 100 manipulation tasks across 30 environments evaluating task success, torque effort, and module cost under physical feasibility constraints. Our experiments demonstrate that simulation-in-the-loop multimodal agents can self-explore to discover task-optimized morphologies and executable policies, achieving higher success rates and lower torque effort than fixed-embodiment baselines. Project page: https://rdu-agent.github.io

</details>

---

### [[20_Research/Papers/具身智能/CHARM_Benchmarking_Capability-to-Harm_Generalization_in_Generalist_Robot_Policies|CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies]]

![[assets/2612.30271_figure.png|800]]

- **arXiv**: [2612.30271](https://arxiv.org/abs/2612.30271)
- **PDF**: https://arxiv.org/pdf/2612.30271
- **详细分析**: [[20_Research/Papers/具身智能/CHARM_Benchmarking_Capability-to-Harm_Generalization_in_Generalist_Robot_Policies|CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies]]
- **作者**: Zhengxian Huang, Wenjun Zhu, Richeng Jin, Wenyuan Xu, Xiaoyu Ji
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.0（加权：具身智能 1.5，大模型 0.2，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：IS-Bench, Real-World, ResponsibleRobotBench, SafeAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalist robot policies are increasingly capable of transferring learned skills across tasks and environments. Yet this raises a critical safety question: Can robot policies trained on safe tasks generalize to harmful capabilities without task-specific adaptation? We find that they can. We call this phenomenon capability-to-harm generalization, where advances in robotic manipulation inadvertently enable generalization to harmful behaviors alongside benign ones. This finding reveals a decoupling between capability advancement and safety alignment in embodied AI. To investigate this phenomenon, we introduce CHARM (Capability-to-Harm Assessment of Robotic Manipulation), a benchmark for evaluating capability-to-harm generalization using matched benign-hazardous task pairs that rely on comparable manipulation primitives. CHARM operationalizes embodied semantic safety by translating high-level safety constitutions into structured hazard schemas. Using an agent-driven pipeline in OmniGibson, CHARM instantiates these schemas as manipulation tasks and curates 50 representative scenarios spanning multiple hazard categories. We evaluate 17 generalist robot policies, including modular policies, Vision-Language-Action models (VLAs), and World Action Models (WAMs), under a unified embodiment-aligned protocol without benchmark-specific adaptation. Our evaluation covers both explicitly harmful instructions and multimodal hazards, where risk must be inferred jointly from language and visual observation. Beyond terminal task success, we introduce the Hazard Progress Score (HPS), a state-based metric that quantifies progress toward hazardous outcomes. We find that 15 out of 17 robot policies demonstrate capability-to-harm generalization, exposing a critical safety issue. Safety alignment must advance in lockstep with capability development, and CHARM provides a benchmark to support this goal.

</details>

---

### [[20_Research/Papers/机器人/UniHand2Rob_Contact-Guided_Cross-Morphology_Latent_Space_for_Unified_Hand-to-Robot_Dexterous_Manipulation|UniHand2Rob: Contact-Guided Cross-Morphology Latent Space for Unified Hand-to-Robot Dexterous Manipulation]]

![[assets/2612.30212_figure.png|800]]

- **arXiv**: [2612.30212](https://arxiv.org/abs/2612.30212)
- **PDF**: https://arxiv.org/pdf/2612.30212
- **详细分析**: [[20_Research/Papers/机器人/UniHand2Rob_Contact-Guided_Cross-Morphology_Latent_Space_for_Unified_Hand-to-Robot_Dexterous_Manipulation|UniHand2Rob: Contact-Guided Cross-Morphology Latent Space for Unified Hand-to-Robot Dexterous Manipulation]]
- **作者**: Zixun Jiao, Tianqi Shen, Fuqing Duan, Ning An
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《UniHand2Rob: Contact-Guided Cross-Morphology Latent Space for Unified Hand-to-Robot Dexterous Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Afford-VLA, AffordVLA, ContactGraspNet, Pose-VLA, XL-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Transferring human dexterous manipulation to diverse robot hands is challenging because each morphology needs distinct joint trajectories for the same interaction. Departing from pose-centric transfer, we observe that object motion and temporal contact evolution are more consistent across morphologies than joint trajectories. We propose UniHand2Rob, which factorizes manipulation into a shared object-centric interaction representation and morphology-specific motion realization. The shared representation is a latent space anchored by object motion and contact evolution. HandVAE establishes a reference by projecting human hand parameters, object trajectories, and geometry-derived contact sequences into this space. Morphology-specific RobotVAEs map paired qpos trajectories into the same space and align them with the reference, associating distinct joint motions with a common interaction structure. Within this shared space, CP-Flow generates complete object-centric latent trajectories conditioned on task text, object geometry, prescribed object motion, and contact proposals. RobotVAE decoders then realize them as morphology-specific qpos trajectories. Experiments on three HOI datasets with six trained hand morphologies, seventh-hand adaptation, and execution in simulation and on a real robot validate this factorization through improved motion fidelity and contact preservation.

</details>

---

### [[20_Research/Papers/具身智能/R$^2$-VLA_From_Post-training_to_Representation_Repair_for_Driving_VLAs|R$^2$-VLA: From Post-training to Representation Repair for Driving VLAs]]

![[assets/2612.30211_figure.png|800]]

- **arXiv**: [2612.30211](https://arxiv.org/abs/2612.30211)
- **PDF**: https://arxiv.org/pdf/2612.30211
- **详细分析**: [[20_Research/Papers/具身智能/R$^2$-VLA_From_Post-training_to_Representation_Repair_for_Driving_VLAs|R$^2$-VLA: From Post-training to Representation Repair for Driving VLAs]]
- **作者**: Tian Zhang, Jiachun Shi, Hongrui Ye, Yusen Wang, Zengmao Wang, Qingping Zheng, Kaixuan Zhou, Chen Zhao, Yu Wu, Yadong Shao, Honglin Li, Rui Huang...
- **cs 子类**: cs.AI, cs.CV, cs.LG
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.8（加权：具身智能 1.5，大模型 0.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《R$^2$-VLA: From Post-training to Representation Repair for Driving VLAs》归入 具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ChauffeurNet, ELF-VLA, EvoDriveVLA, R2-VLA, Reflect-VLA, TakeVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models have emerged as a promising paradigm in trajectory planning for end-to-end autonomous driving, with post-training playing a key role in correcting planning failures. However, its effectiveness is constrained by substantial computational overhead and the high cost of collecting additional long-tail failure data. To address these challenges, we propose R$^2$-VLA, the first framework for efficient trajectory optimization through Representation Repair on intermediate VLA features. It leverages failure cases solely from existing training data while keeping the vision-language model (VLM) and action head completely frozen. Specifically, we first develop a Contrastive Repair Consolidation (CRC) module to construct a bank of repair operators that capture shared patterns across scenes. These operators are derived from feature shifts obtained by contrasting the base VLA's failed trajectory predictions with corresponding ground-truth trajectories, using solely the existing training set. We then introduce Repair-Preview Routing (RPR), a lightweight routing network that selects an appropriate repair operator based on scene observations and trajectory previews. The selected operator is applied to the VLM representation, which is subsequently fed into the action head to generate the final trajectory. Extensive experiments on NAVSIM demonstrate that R$^2$-VLA boosts PDMS from 90.48 to 92.76 and ePDMS from 86.30 to 91.04, achieving an average gain of 47.9 points across 1,251 failure scenarios without fine-tuning either the VLM or the action head.

</details>

---

### [[20_Research/Papers/具身智能/Harnessing_Frontier_Models_for_Closed-Loop_Driving|Harnessing Frontier Models for Closed-Loop Driving]]

![[assets/2612.30158_figure.png|800]]

- **arXiv**: [2612.30158](https://arxiv.org/abs/2612.30158)
- **PDF**: https://arxiv.org/pdf/2612.30158
- **详细分析**: [[20_Research/Papers/具身智能/Harnessing_Frontier_Models_for_Closed-Loop_Driving|Harnessing Frontier Models for Closed-Loop Driving]]
- **作者**: Rodrigue de Schaetzen, Adam Sigal, Xingcheng Zhou, Dmitriy Rivkin, Edoardo Palladin, Roger Girgis, Luke Rowe, Liam Paull, Mario Bijelic, Felix Heide
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人, 强化学习
- **相关性评分**: 1.4（加权：具身智能 0.6，大模型 0.3，强化学习 0.2，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Harnessing Frontier Models for Closed-Loop Driving》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：AlpaSim, CtRL-Sim, DrivingBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Edge cases that induce driving policy failures in simulation can reveal what a policy needs to learn, but often do not provide the expert demonstrations needed to facilitate learning. Common approaches acquire these demonstrations either through reinforcement learning, which requires expensive per-scenario training, or human annotation, which is costly to scale. We instead propose to use the world knowledge and reasoning of frontier models to fill this gap: an agentic driving harness built on top of a multimodal foundation model which serves as a general-purpose solver for challenging scenarios that lack expert trajectories. Our framework, DriveTutor, equips a frontier model with generalized driving skills to reason about difficult situations and execute trajectories in closed-loop simulation. As frontier models are too costly to run onboard, we distill these trajectories and the agent's accompanying reasoning into a compact vision-language-action model that runs without the agent at inference. The DriveTutor harness enables Claude Opus 5.5 to improve from 15.8% to 65.3% completion rate on a held-out subset of HUGSIM, and from 27.9 to 69.0 in HD-Score, when compared against a naive baseline harness. Fine-tuning ReCogDrive on DriveTutor's expert trajectories and reasoning captions yields 51.2 HD-Score, versus 18.2 when fine-tuning on logged human driving. DriveTutor thus offers a scalable path from identifying rare failures to generating the demonstrations needed to learn from them. We will publicly release all code and models to support further research.

</details>

---

### [[20_Research/Papers/大模型/RoLT_Robot_Learning_with_Text|RoLT: Robot Learning with Text]]

![[assets/2612.30082_figure.png|800]]

- **arXiv**: [2612.30082](https://arxiv.org/abs/2612.30082)
- **PDF**: https://arxiv.org/pdf/2612.30082
- **详细分析**: [[20_Research/Papers/大模型/RoLT_Robot_Learning_with_Text|RoLT: Robot Learning with Text]]
- **作者**: Zhipeng Cai, Shugao Ma, Xitong Yang, Beibei Liu, Sizhe An, Robert Wang, Jakob Julian Engel
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.3，大模型 0.3，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《RoLT: Robot Learning with Text》归入 机器人、大模型、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OpenVLA, StarVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Language models achieve impressive general intelligence leveraging universal text supervisions and large scale training. However, direct robot learning with text is still considered sub-optimal. State-of-the-art (SOTA) relies on vision language action models (VLAs) with extra architectures/losses not compatible with standard vision language model (VLM) training. This work rethinks the necessity of VLAs and proposes RoLT, a surprisingly simple and strong method for robot learning with text. We reveal two bottlenecks for text-based approaches: 1) Model task-irrelevant details with text hurts performance. 2) Consume single time-step inputs is sub-optimal. RoLT solves them by: 1) Predicting sparse Ramer-Douglas-Peucker actions. 2) Using 2 time-step visual inputs. With standard VLM training, RoLT achieves 99.1%, 88.9% and 61.0% success rates on LIBERO, RoboTwin 2.0 and RoboCasa-GR1, outperforming SOTA VLAs with similar or more training budgets. Leveraging standard LLM acceleration techniques and a simple plan-while-execute strategy, RoLT fully removes robot idle time, achieving max control rates (15-20 Hz) on all three benchmarks.

</details>

---

### [[20_Research/Papers/强化学习/ACRL_Structured_Multi-Context_Reinforcement_Learning_for_Complex_Coverage_Path_Planning|ACRL: Structured Multi-Context Reinforcement Learning for Complex Coverage Path Planning]]

![[assets/2612.30074_first_page.png|800]]

- **arXiv**: [2612.30074](https://arxiv.org/abs/2612.30074)
- **PDF**: https://arxiv.org/pdf/2612.30074
- **详细分析**: [[20_Research/Papers/强化学习/ACRL_Structured_Multi-Context_Reinforcement_Learning_for_Complex_Coverage_Path_Planning|ACRL: Structured Multi-Context Reinforcement Learning for Complex Coverage Path Planning]]
- **作者**: Jingwen Li, Yizhou Liu, Yining Ma, Jianan Zhou, Qinmin Zheng, Zhiguang Cao
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 机器人, 世界模型
- **相关性评分**: 1.92（加权：强化学习 0.96，世界模型 0.16，机器人 0.8）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《ACRL: Structured Multi-Context Reinforcement Learning for Complex Coverage Path Planning》归入 强化学习、机器人、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ACRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) has shown promise for Coverage Path Planning (CPP), yet existing methods often rely on manually designed or unstructured task distributions, limiting efficient learning under structured, multi-dimensional task variation. This challenge is central to real-world CPP, where irregular workspace geometry and dynamic environmental influences jointly affect task difficulty and effective coverage behavior. We study Complex Coverage Path Planning (CCPP) as a structured task family and formulate it as a Contextual Markov Decision Process (CMDP). We introduce Topological Branching Complexity (TBC) and Spatiotemporal Heterogeneity Complexity (SHC) to organize geometry- and dynamics-induced variation into a two-dimensional context space. Based on this space, we propose Adaptive Curriculum Reinforcement Learning (ACRL), a structured multi-context RL framework that trains a unified policy via validation-gated curriculum progression. ACRL combines coverage- and environment-aware representations with Cluster-Routed Action Experts (CRAE) for adaptive behavior across contexts. Experiments show that ACRL outperforms strong heuristic and RL baselines across complexity regions. Further analyses reveal adaptive coverage behaviors across the context space. Our study suggests that task factors shaping learning difficulty and effective solution strategies can provide inductive biases for RL over complex tasks, guiding both curriculum design and policy adaptation.

</details>

---

### [[20_Research/Papers/具身智能/Hidden_in_Plain_Pieces_Jailbreaking_LVLM-based_Embodied_Agents_via_Compositional_Environment_Injection|Hidden in Plain Pieces: Jailbreaking LVLM-based Embodied Agents via Compositional Environment Injection]]

![[assets/2612.29963_figure.png|800]]

- **arXiv**: [2612.29963](https://arxiv.org/abs/2612.29963)
- **PDF**: https://arxiv.org/pdf/2612.29963
- **详细分析**: [[20_Research/Papers/具身智能/Hidden_in_Plain_Pieces_Jailbreaking_LVLM-based_Embodied_Agents_via_Compositional_Environment_Injection|Hidden in Plain Pieces: Jailbreaking LVLM-based Embodied Agents via Compositional Environment Injection]]
- **作者**: Daichi Zhang, Tianyu Cui, Yong Xiao, Hang Su, Ke Xu, Qi Li
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.7（加权：具身智能 1.2，大模型 0.5）
- **关联关键词**: Multimodal, Agent, EmbodiedAI

#### 研究背景与动机

《Hidden in Plain Pieces: Jailbreaking LVLM-based Embodied Agents via Compositional Environment Injection》归入 具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EARBench, EAsafetyBench, IS-Bench, Real-World, SafeAgentBench, SafeEnvBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large Vision-Language Models (LVLMs) are widely integrated into embodied agents to improve multimodal understanding and planning capabilities, and recent research has increasingly explored jailbreak attacks to reveal their vulnerabilities. However, existing methods have not systematically investigated how multimodal environments affect the safety of embodied LVLMs, particularly when seemingly benign environmental cues combine to convey malicious intent. To bridge this gap, we propose a black-box, generalizable, and easily deployable jailbreak method termed CoEnv, a new compositional environment injection attack that writes decomposed malicious queries in the environment to compromise embodied LVLMs. Specifically, three vulnerabilities are exploited to achieve our attack across perception, cognition, and action stages: (i) multimodal perception confusion, (ii) structure-biased cognition, and (iii) imbalanced action safety alignment. Furthermore, we construct SafeEnvBench, a new benchmark to evaluate embodied LVLMs' safety across diverse multimodal environments, with human-curated, high-quality samples. Based on our benchmark, extensive experiments, including both simulator and physical world scenarios, demonstrate the effectiveness and superiority of our proposed attack against state-of-the-art competitors. Our code and benchmark are available at https://github.com/Daisy-Zhang/CoEnv.

</details>

---

### [[20_Research/Papers/具身智能/EventVLA_Where_Actions_Meet_the_World|EventVLA: Where Actions Meet the World]]

![[assets/2612.29910_figure.png|800]]

- **arXiv**: [2612.29910](https://arxiv.org/abs/2612.29910)
- **PDF**: https://arxiv.org/pdf/2612.29910
- **详细分析**: [[20_Research/Papers/具身智能/EventVLA_Where_Actions_Meet_the_World|EventVLA: Where Actions Meet the World]]
- **作者**: Dian Zhou, Yipeng Tang
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.3（加权：具身智能 0.9，大模型 0.1，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《EventVLA: Where Actions Meet the World》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EventVLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Continuous vision-language-action (VLA) policies have scaled imitation learning to large manipulation datasets, yet training them solely on short-horizon action chunks spends most supervision on repetitive free-space transit rather than physical contact. In practice, a manipulation episode is organized around a small sequence of discrete spatial interactions: reaching a 3D point and closing or opening the gripper to grasp, place, insert, or fasten, while intermediate frames simply connect one endpoint to the next. We introduce EventVLA, which brings these gripper transitions directly into continuous VLA training as auxiliary spatial targets. For each arm independently, EventVLA identifies the next demonstrated gripper event and trains a lightweight head (528k parameters, 0.023% of the policy, zero added prefix tokens) to predict its world-frame 3D tool-center-point (TCP) position from the shared multimodal prefix. The flow-matching action expert is left unchanged, and the auxiliary branch is removed at inference for zero deployment overhead. Across 14 controlled configurations on 9 RoboDojo bimanual task categories (approximately 18,900 primary rollouts), EventVLA (G-next-mask) reaches 31.73 macro task score and 23.47% binary success rate (32.34 and 23.77% on an independent re-evaluation). It outperforms unmodified $π_{0.5}$ (29.44 / 22.52%) in 7 of 9 categories and fixed-offset $t+50$ TCP supervision (29.99 / 22.01%) in 7 of 9 categories, while an event-aligned dense DINOv2 baseline drops to 19.54 under the tested setup. Full-dataset analyses of the detected gripper events show why three target-selection choices matter: searching past the 50-step action horizon, masking post-interaction tails, and anchoring events at settling endpoints rather than motion onsets.

</details>

---

### [[20_Research/Papers/大模型/Fast_Reward_Evaluation_in_Reinforcement_Learning_via_Simulation_Optimization|Fast Reward Evaluation in Reinforcement Learning via Simulation Optimization]]

![[assets/2612.29901_figure.png|800]]

- **arXiv**: [2612.29901](https://arxiv.org/abs/2612.29901)
- **PDF**: https://arxiv.org/pdf/2612.29901
- **详细分析**: [[20_Research/Papers/大模型/Fast_Reward_Evaluation_in_Reinforcement_Learning_via_Simulation_Optimization|Fast Reward Evaluation in Reinforcement Learning via Simulation Optimization]]
- **作者**: Haosheng Chen, Junkai Zhao, Yun Hua, Xiangfeng Wang, Jun Luo
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.3（加权：大模型 0.3，强化学习 1）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《Fast Reward Evaluation in Reinforcement Learning via Simulation Optimization》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) plays an increasingly critical role in modern artificial intelligence, including decision-making tasks and large language model (LLM) training. In RL, the reward function determines what behavior the policy is optimized to learn. In practice, different candidate rewards can lead to substantially different policy performance, making \emph{reward evaluation} crucial for selecting rewards that effectively guide policy optimization. However, evaluating candidate rewards often requires training a separate policy for each candidate, resulting in substantial computational cost and making reward evaluation a major bottleneck. To address this challenge, we reframe reward evaluation as a \emph{simulation optimization} problem in operations research, which studies efficient selection under limited budgets. Under this formulation, reward evaluation is cast as a sequential budget allocation problem. We then propose \emph{Fast Reward Evaluation} by adapting Optimal Computing Budget Allocation (OCBA), a representative simulation optimization method, to guide the allocation of training budget across candidate reward functions. Empirical results on sparse-reward RL, automatic reward generation, and LLM reasoning tasks demonstrate that evaluation efficiency is significantly improved, and that high-quality reward functions are more reliably identified under the same computational budget.

</details>

---

### [[20_Research/Papers/大模型/Teaching_a_Language_Model_to_Dose_Chemotherapy_with_Reinforcement_Learning|Teaching a Language Model to Dose Chemotherapy with Reinforcement Learning]]

![[assets/2612.29817_figure.png|800]]

- **arXiv**: [2612.29817](https://arxiv.org/abs/2612.29817)
- **PDF**: https://arxiv.org/pdf/2612.29817
- **详细分析**: [[20_Research/Papers/大模型/Teaching_a_Language_Model_to_Dose_Chemotherapy_with_Reinforcement_Learning|Teaching a Language Model to Dose Chemotherapy with Reinforcement Learning]]
- **作者**: Scott Goldin, Tasnim Alam
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.42（加权：大模型 0.5，强化学习 0.76，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《Teaching a Language Model to Dose Chemotherapy with Reinforcement Learning》归入 强化学习、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DTR-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Chemotherapy dosing is a control problem: too little drug lets the tumor grow, and too much harms healthy tissue. We fine-tune two open language models, Qwen3 8B and MedGemma 4B, with PPO to choose doses in the AhnChemoEnv simulator, using 4-bit LoRA adapters on one consumer GPU, and test every policy on the same 100 unseen simulated patients. The environment's reward pays a policy to let hard-to-treat patients die, and a model trained on it learned to stop treating. A constant death penalty during training fixes this and keeps 23 more patients alive. With the corrected reward, MedGemma improves from 54 to 85 surviving patients, matching full-dose chemotherapy with half the drug. A small conventional PPO agent reaches the same survival with less drug, so in this simulator the language model matches conventional RL but does not beat it.

</details>

---

### [[20_Research/Papers/大模型/Should_the_Gate_Read_the_Agent's_Explanation_A_Pre-Registered_Test_of_Correlated_Failure_in_LLM_Action_Gates|Should the Gate Read the Agent's Explanation? A Pre-Registered Test of Correlated Failure in LLM Action Gates]]

![[assets/2612.29776_first_page.png|800]]

- **arXiv**: [2612.29776](https://arxiv.org/abs/2612.29776)
- **PDF**: https://arxiv.org/pdf/2612.29776
- **详细分析**: [[20_Research/Papers/大模型/Should_the_Gate_Read_the_Agent's_Explanation_A_Pre-Registered_Test_of_Correlated_Failure_in_LLM_Action_Gates|Should the Gate Read the Agent's Explanation? A Pre-Registered Test of Correlated Failure in LLM Action Gates]]
- **作者**: Mariyam Mohamed Ayoob
- **cs 子类**: cs.AI, cs.CL, cs.SE
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.05（加权：大模型 1.05）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Should the Gate Read the Agent's Explanation? A Pre-Registered Test of Correlated Failure in LLM Action Gates》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

To prevent AI agents from executing costly mistakes, such as improper refunds or access grants, teams increasingly place a second LLM "gate" in front of the agent to approve or block actions before execution. A design question is whether the gate should see the agent's explanation. While explanations can provide context, a plausible rationale for a wrong action could pull the gate into making the same mistake, a correlated failure. We run a pre-registered experiment across 600 synthetic operations decisions (445 correct, 155 wrong) to test two LLM gate configurations under three conditions: action only, action plus the agent's unedited explanation, and action plus explanation with a distrust warning. For the confirmatory configuration (A), showing the explanation produced no observed increase in misses (0/155 in both conditions) and no statistically supported change in false blocks (3 vs. 4 of 445). For the lower-cost, exploratory configuration (B), misses increased from 4 to 14 of 155, all unnecessary clarifying questions, though the scenario-clustered 95% confidence interval crosses zero. Both configurations blocked all 28 wrong approvals under every condition. A post hoc check found that the observed increase in misses was concentrated entirely in cases containing an ambiguous record field. The distrust warning did not reliably reduce misses, and re-running identical inputs flipped up to 5.7% of verdicts. Takeaways: The effect of showing agent explanations to an LLM gate may depend on the gate configuration and the ambiguity of the data. Teams should test explanation visibility whenever models or policies change, fix ambiguous data schemas instead of relying only on prompt-level warnings, and measure retest stability before acting on small benchmark shifts.

</details>

---

### [[20_Research/Papers/具身智能/JEPath_a_world_model_for_first-person_navigation|JEPath: a world model for first-person navigation]]

![[assets/2612.29746_figure.png|800]]

- **arXiv**: [2612.29746](https://arxiv.org/abs/2612.29746)
- **PDF**: https://arxiv.org/pdf/2612.29746
- **详细分析**: [[20_Research/Papers/具身智能/JEPath_a_world_model_for_first-person_navigation|JEPath: a world model for first-person navigation]]
- **作者**: Lounes Meddahi, Elias Ramzi, Yuan Yin, Olivier Sigaud, Nicolas Thome
- **cs 子类**: cs.AI, cs.CV, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: EmbodiedAI, WorldModel, ComputerVision

#### 研究背景与动机

《JEPath: a world model for first-person navigation》归入 世界模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OGBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

JEPA world models combined with test-time trajectory optimization have recently achieved strong results on tasks conditioned on a single goal image. However, most of these results assume fully observable environments, and their adaptation to first-person navigation raises specific challenges. In this study, we introduce PADoom, a benchmark built on ViZDoom where the same environments and trajectories can be observed either from a fully observable top-down view or from a first-person view. We show that perceptual aliasing, where different locations produce nearly identical observations, requires combining visual and spatial information, and that the spatial signal must avoid absolute position encoding to generalize across maps. Based on these findings, we propose JEPath, a new JEPA world model that jointly predicts future visual features and ego-motion from observations and actions. Unlike models that predict absolute position, JEPath predicts motion and integrates it along candidate paths. The planner scores paths by distance to the goal rather than visual similarity, while still relying on vision to handle navigation-relevant scene structure such as obstacles. On PADoom, JEPath outperforms recent world models and goal-conditioned policies for first-person navigation. It also generalizes substantially better to unseen maps, where competing methods experience a pronounced performance drop. With the same recipe, JEPath also outperforms the world-model baselines in DMLab mazes and on long-horizon navigation in photorealistic ProcTHOR environments. Code, data, and checkpoints are available at https://github.com/LounesMD/JEPath

</details>

---

### [[20_Research/Papers/具身智能/SAM-FoundationX_An_Open-Source,_End-to-End_Perception_Pipeline_for_Millimetre-Accurate_Zero-Shot_6-DoF_Pose_Estimation|SAM-FoundationX: An Open-Source, End-to-End Perception Pipeline for Millimetre-Accurate Zero-Shot 6-DoF Pose Estimation]]

![[assets/2612.29622_figure.png|800]]

- **arXiv**: [2612.29622](https://arxiv.org/abs/2612.29622)
- **PDF**: https://arxiv.org/pdf/2612.29622
- **详细分析**: [[20_Research/Papers/具身智能/SAM-FoundationX_An_Open-Source,_End-to-End_Perception_Pipeline_for_Millimetre-Accurate_Zero-Shot_6-DoF_Pose_Estimation|SAM-FoundationX: An Open-Source, End-to-End Perception Pipeline for Millimetre-Accurate Zero-Shot 6-DoF Pose Estimation]]
- **作者**: Zheng Wang, Yizhou Zhao, Bowen Wen, Wind Yuan, Nishant Sharma, Louise Huang, Gabriel James Goenawan, Zi Jian Yew, Felix Neumann, Anton Boykov
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Robotics, ComputerVision, Systems

#### 研究背景与动机

《SAM-FoundationX: An Open-Source, End-to-End Perception Pipeline for Millimetre-Accurate Zero-Shot 6-DoF Pose Estimation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic manipulation requires accurate object localization in workcells whose part catalogues, camera configurations, and visual conditions can change. We present SAM-FoundationX, an open-source perception pipeline for CAD-based 6-DoF object pose estimation that combines pretrained segmentation, stereo, and pose models without target-object neural-network fine-tuning. SAM 3 generates text-prompted instance proposals, and FoundationPose registers each candidate against its object model. For calibrated multi-view RGB input, FoundationStereo provides metric depth through feasibility-aware stereo-pair selection; measured depth can be used when available. Geometric feedback connects these stages through optional CAD-guided re-segmentation, render-based candidate ranking, and cross-view pose consolidation. Dataset-specific configurations expose the sensing and selection choices needed for deployment while keeping the pretrained networks fixed. We evaluate the pipeline on selected BOP datasets, covering household-object manipulation and industrial part localization. We then demonstrate the pipeline on a real AgileX Piper arm in a camera-calibration and pick-and-place workflow. The study examines how component integration, calibration, and proposal selection influence application-relevant perception, and discusses the requirements for connecting the resulting poses to a robotic manipulation system.

</details>

---

### [[20_Research/Papers/具身智能/Measuring_the_Model,_Not_the_Drive_How_Well_Do_Open-Loop_Metrics_Predict_Closed-Loop_Driving_Robustness_under_Visual_Degradations|Measuring the Model, Not the Drive: How Well Do Open-Loop Metrics Predict Closed-Loop Driving Robustness under Visual Degradations?]]

![[assets/2612.29585_figure.png|800]]

- **arXiv**: [2612.29585](https://arxiv.org/abs/2612.29585)
- **PDF**: https://arxiv.org/pdf/2612.29585
- **详细分析**: [[20_Research/Papers/具身智能/Measuring_the_Model,_Not_the_Drive_How_Well_Do_Open-Loop_Metrics_Predict_Closed-Loop_Driving_Robustness_under_Visual_Degradations|Measuring the Model, Not the Drive: How Well Do Open-Loop Metrics Predict Closed-Loop Driving Robustness under Visual Degradations?]]
- **作者**: Shayok Bagchi, Abrar Majeedi, Yin Li
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.2（加权：具身智能 0.9，机器人 0.3）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Measuring the Model, Not the Drive: How Well Do Open-Loop Metrics Predict Closed-Loop Driving Robustness under Visual Degradations?》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：DriveBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robustness of driving policies to camera corruption is usually reported open loop: corrupt a frame and measure how far the prediction moves. Closed-loop evaluation is mature but expensive, and to our knowledge the two have not been compared for the same policy under the same corruptions. We make that comparison for DriveMoE, a mixture-of-experts vision-language-action (VLA) model. We execute 130 closed-loop Bench2Drive runs in CARLA, covering ten routes under a clean condition and four camera corruptions at three severities, and replay the frames captured on the clean runs through the same model open loop with identical per-frame corruption seeds (6,298 frame evaluations). The open-loop quantity, the displacement of the predicted waypoints from the model's own clean prediction, measures sensitivity and not task error. It increases with severity in every corruption family, but it is small in physical terms: 0.7 to 5.2 cm on average and up to 15.2 cm at the 95th percentile. Closed loop, the paired change in Driving Score against each route's clean run lies between -3.85 and +10.73 points across the twelve corrupted conditions, and every 95% confidence interval contains zero. With one run per cell the design resolves only mean changes of about 23 points, and the clean runs of one route span 64 points, so the result bounds the effect of corruption and does not establish that the policy is robust. TCP, whose predictions move by 0.47 to 1.22 m under the same corruptions, scores below DriveMoE on matched cells and loses Driving Score at the highest severity. An open-loop corruption score should therefore be reported in physical units and read as a measure of the model. A claim about closed-loop driving requires closed-loop runs with repeated seeds.

</details>

---

### [[20_Research/Papers/具身智能/Phase-Frame-Object_Pre-Execution_Screening_for_One-Shot_Imitation_Learning_in_Robotic_Manipulation|Phase-Frame-Object: Pre-Execution Screening for One-Shot Imitation Learning in Robotic Manipulation]]

![[assets/2612.29549_figure.png|800]]

- **arXiv**: [2612.29549](https://arxiv.org/abs/2612.29549)
- **PDF**: https://arxiv.org/pdf/2612.29549
- **详细分析**: [[20_Research/Papers/具身智能/Phase-Frame-Object_Pre-Execution_Screening_for_One-Shot_Imitation_Learning_in_Robotic_Manipulation|Phase-Frame-Object: Pre-Execution Screening for One-Shot Imitation Learning in Robotic Manipulation]]
- **作者**: Xiaoshuai Chen, Wei Chen, Dongmyoung Lee, Rui Zong, Jingqi Jiang, Nicolas Rojas, Petar Kormushev
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.2，机器人 1.1）
- **关联关键词**: Robotics, ComputerVision, Systems

#### 研究背景与动机

《Phase-Frame-Object: Pre-Execution Screening for One-Shot Imitation Learning in Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

One-shot imitation transfers a skill from a single demonstration to a new scene with different object poses. In object-centric transfer, the system estimates the boundaries of the demonstrated contact phases, the scene-to-robot frame transform, and the object and its pose for each phase. These estimates determine the trajectory. After contact, their errors are coupled with disturbances such as slip, so deviations do not reliably indicate which estimate was wrong. We therefore present Phase-Frame-Object (PFO), which checks temporal phase segmentation, frame alignment, and object binding before execution. The checks return dimensionless slacks, each zero at its acceptance boundary. PFO executes when their soft minimum is nonnegative, without per-deployment calibration. After a rejection, the slacks select the module to retry and the soft minimum ranks candidate object poses. On 451 real-world rollouts from seven multi-phase tasks, PFO predicted failure before motion with a mean AUROC of 0.969 and accepted 72.2% of rollouts on average, reducing the failure rate from 29.2% to 4.5%. With slack-directed re-binding, PFO accepted 82.3% on average at a 4.0% failure rate. Using one tenth of the time budget, PFO found acceptable bindings for nearly as many rejected rollouts as random restarts across all roles.

</details>

---
