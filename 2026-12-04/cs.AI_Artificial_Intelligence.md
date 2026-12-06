# cs.AI | Artificial Intelligence | 2026-12-04

#arxiv #ComputerScience

**论文数**: 23

### [[20_Research/Papers/具身智能/Introspective_Features_for_Failure_Prediction_in_Vision-Language-Action_Models|Introspective Features for Failure Prediction in Vision-Language-Action Models]]

![[assets/2612.06308_figure.png|800]]

- **arXiv**: [2612.06308](https://arxiv.org/abs/2612.06308)
- **PDF**: https://arxiv.org/pdf/2612.06308
- **详细分析**: [[20_Research/Papers/具身智能/Introspective_Features_for_Failure_Prediction_in_Vision-Language-Action_Models|Introspective Features for Failure Prediction in Vision-Language-Action Models]]
- **作者**: Ziyao Shangguan, Ann Song, Tesca Fitzgerald
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Introspective Features for Failure Prediction in Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Existing approaches for failure prediction in vision-language-action models (VLAs) rely on information derived from policy inputs, outputs, and latent representations. However, the predictive value of relationships among internal signals, such as attention weights, value vectors, and hidden states, and their evolution during execution remains underexplored. We hypothesize that these patterns can support early and accurate prediction of a VLA's eventual failure. To capture these patterns, we introduce WAIT features, a set of hypothesis-driven introspective features organized around four categories: World Sensitivity, Attention-Attribution Agreement, Internal Coordination, and Temporal Consistency. We then learn temporal patterns over these features using episode-level outcome labels. Across three policy families and two LIBERO-based task settings, our models predict failures earlier and more accurately than existing methods and generalize to unseen tasks.

</details>

---

### [[20_Research/Papers/具身智能/RoboLINE_Learning_Interaction-Aware_Navigation_from_Egocentric_Human_Videos|RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos]]

![[assets/2612.06297_figure.png|800]]

- **arXiv**: [2612.06297](https://arxiv.org/abs/2612.06297)
- **PDF**: https://arxiv.org/pdf/2612.06297
- **详细分析**: [[20_Research/Papers/具身智能/RoboLINE_Learning_Interaction-Aware_Navigation_from_Egocentric_Human_Videos|RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos]]
- **作者**: Mingfei Chen, Amrita Mazumdar, Elie Aljalbout, Alperen Degirmenci, Shengze Wang, Claudia D'Arpino, Christian Jacobsen, Yashraj Narang, Eli Shlizerman, Shalini De Mello, Koki Nagano
- **cs 子类**: cs.AI, cs.CV, cs.HC, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 强化学习, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.6，大模型 0.1，强化学习 0.2，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos》归入 机器人、具身智能、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World, Real-to-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task. While existing works study social navigation or conversational interaction in isolation, we address both together and formulate this fundamental capability as interaction-aware navigation, pursuing a destination while orienting toward live speakers within a natural reaction window even when the speaker is independent of the destination. We present RoboLINE, the first multimodal framework for learning this task. Learning this capability presents three key challenges: (1) multi-person audiovisual dynamics are hard to simulate, motivating learning from egocentric multi-human videos; (2) raw human demonstrations entangle orientation changes due to navigation with spontaneous head turns; and (3) human-robot differences in physical and safety constraints prevent naive retargeting from humans to robots. RoboLINE addresses these challenges by grounding 3D entity-aware visual perception with spatial audio to forecast gaze toward active speakers as timed Look controls, decoupling speaker orientation from navigation, and adapting learned human motion into safe humanoid actions via real-to-sim reinforcement learning and retargeting. Across unseen and zero-shot scenes, RoboLINE achieves state-of-the-art collision-free arrival, path efficiency, and timely orientation toward active speakers, streaming 10 FPS perception with &lt;100 ms gaze forecasting and 0.45 s per 2 s action chunk on a single GPU.

</details>

---

### [[20_Research/Papers/具身智能/S$^2$Mem_From_Sparse_Cues_to_Decision-Relevant_Memory_in_Vision-Language-Action_Models|S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models]]

![[assets/2612.06133_figure.png|800]]

- **arXiv**: [2612.06133](https://arxiv.org/abs/2612.06133)
- **PDF**: https://arxiv.org/pdf/2612.06133
- **详细分析**: [[20_Research/Papers/具身智能/S$^2$Mem_From_Sparse_Cues_to_Decision-Relevant_Memory_in_Vision-Language-Action_Models|S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models]]
- **作者**: Jiahang Bai, Leyang Wang, Zixuan Huang, Wenxuan Guo, Xutao Sun, Kaixi Ying, Xiaowen Qin, Ze Chen, Erjin Zhou, Yixing Gao
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，大模型 0.3，机器人 0.2）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EventVLA, MemoryVLA, OpenVLA, RMBench, ReMem-VLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during execution, and (2) most demonstrated actions are predictable from the current view alone, causing standard action fine-tuning to erode historical readout and action reliance. To tackle this dual-sparsity challenge, we propose S$^2$Mem, a memory framework that enables VLA policies to retain, interpret, and actively act upon past visual evidence. Specifically, S$^2$Mem addresses this challenge through three key designs: (1) Multi-Scale Event Memory, which combines a recent visual window, discrete cosine transform (DCT)-encoded proprioceptive history, and a dynamic keyframe bank to retain critical frames at eviction using visual cues and retrospective motion; (2) Representation-Preserving Adaptation, which constrains Vision-Language Model (VLM) updates via Low-Rank Adaptation (LoRA) while fully adapting the action expert to preserve historical readout without auxiliary visual question answering (VQA) or subtask text supervision; and (3) Masked Past-Event Reconstruction, which trains memory queries to recover frozen DINOv2 features of masked historical events to compensate for sparse action supervision. Among the compared methods, S$^2$Mem achieves state-of-the-art performance, with success rates of 96.3% on RoboTwin-MeM, where it outperforms EventVLA by 21.1 percentage points (pp), as well as 85.3% on RMBench (+17.5 pp) and 80.9% across seven real-world settings on two bimanual platforms (+41.4 pp). Furthermore, counterfactual visual-history interventions yield 92.0% target-switch accuracy, confirming closed-loop reliance on past visual evidence.

</details>

---

### [[20_Research/Papers/具身智能/DriveZip_Geometry-_and_Semantics-Guided_Visual_Token_Compression_for_Driving_Vision-Language-Action_Models|DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models]]

![[assets/2612.06007_figure.png|800]]

- **arXiv**: [2612.06007](https://arxiv.org/abs/2612.06007)
- **PDF**: https://arxiv.org/pdf/2612.06007
- **详细分析**: [[20_Research/Papers/具身智能/DriveZip_Geometry-_and_Semantics-Guided_Visual_Token_Compression_for_Driving_Vision-Language-Action_Models|DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models]]
- **作者**: Lin Sha, Qinghai Miao, Min Huang, Wei Ji, Chaoyang Zhao, Haiyun Guo, Jinqiao Wang
- **cs 子类**: cs.AI, cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.3（加权：具身智能 1.2，大模型 0.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models》归入 具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：FastDriveVLA, ImpromptuVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

High-resolution images and multi-view, multi-frame observations impose substantial inference costs on vision-language-action models for autonomous driving. Reducing these costs through visual token compression requires preserving planning-relevant information about traffic participants and drivable space, which involves two coupled decisions: how to select representative tokens and how to assign and aggregate source patches around them. To address this challenge, we introduce DriveZip, a geometry- and semantics-guided compression framework that operates within the vision transformer to reduce computation in subsequent visual blocks and the language model. For representative selection, DriveZip combines predicted actor and road support with visual diversity to prioritize driving-relevant regions while maintaining visual coverage. To construct informative representations around the selected tokens, it complements image-plane proximity with predicted relative depth for patch grouping and learns aggregation weights under the trajectory planning objective. At 10% post-compression token retention, DriveZip achieves the lowest average collision rates among the evaluated compression methods on both nuScenes planners. On NAVSIM, it achieves a Predictive Driver Model Score of 87.55, exceeding the strongest compression baseline by 3.28 points and retaining 95.2% of the uncompressed planner's score. On the evaluated NeuroNCAP rollouts, DriveZip obtains mean and macro scores of 2.22 and 2.07, compared with 2.14 and 2.02 for the uncompressed planner. Alongside these planning results, DriveZip delivers end-to-end speedups of $1.32$--$1.64\times$ across four inference configurations, including $1.40\times$ under SGLang compared with $1.18\times$ for the fastest compression baseline.

</details>

---

### [[20_Research/Papers/强化学习/Curriculum_Learning-Based_Agent_for_Approximate_Quantum_State_Preparation|Curriculum Learning-Based Agent for Approximate Quantum State Preparation]]

![[assets/2612.05973_first_page.png|800]]

- **arXiv**: [2612.05973](https://arxiv.org/abs/2612.05973)
- **PDF**: https://arxiv.org/pdf/2612.05973
- **详细分析**: [[20_Research/Papers/强化学习/Curriculum_Learning-Based_Agent_for_Approximate_Quantum_State_Preparation|Curriculum Learning-Based Agent for Approximate Quantum State Preparation]]
- **作者**: Marco Mordacci, Michele Amoretti
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.32（加权：大模型 0.4，强化学习 0.76，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Curriculum Learning-Based Agent for Approximate Quantum State Preparation》归入 强化学习、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In this work, a quantum architecture search framework for approximate quantum state preparation (QSP) is proposed. QSP is a challenging task, since the search space grows exponentially with the number of qubits, making the identification of the optimal circuit non-trivial. To address this problem, curriculum learning and reinforcement learning are employed through an agent based on proximal policy optimization and an actor-critic architecture. The objective of the agent is to identify an approximation of $10^{-2}$ of the target state while simultaneously minimizing the number of gates used. At each step, the agent appends a new gate to the circuit and recomputes the fidelity between the approximated state and the target state. Various experiments were conducted on predefined quantum states, specifically W and Dicke$_2$ states, and on randomly generated states.

</details>

---

### [[20_Research/Papers/具身智能/Beyond_Motion_Execution_Benchmarking_Embodied_Agents_on_Wet-Lab_Operations_and_Procedures|Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures]]

![[assets/2612.05836_figure.png|800]]

- **arXiv**: [2612.05836](https://arxiv.org/abs/2612.05836)
- **PDF**: https://arxiv.org/pdf/2612.05836
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_Motion_Execution_Benchmarking_Embodied_Agents_on_Wet-Lab_Operations_and_Procedures|Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures]]
- **作者**: Xing Gao, Jiantong Chen, Zihou Zhu, Yude Zou, Xinyu Li, Yifei Yao, Shuai Wang, Zhaoyang Lyu, Jiafei Cao, Jianming Ma, Guanbo Jiao, Yukai Wang...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.2（加权：具身智能 1.5，大模型 0.4，机器人 0.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Lab2Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Completing a manipulation sequence does not guarantee wet-lab task success: an agent may still spill a reagent, miss a target mass, or overshoot a titration endpoint. We therefore introduce a 20-task dual-arm simulation benchmark, called WET-OP Bench, which couples manipulation with evolving experimental states. Tasks are organized around laboratory operations composed of shared atomic manipulation skills, spanning basic operations and experimental procedures of varying horizons. Task-specific demonstrations are provided for fourteen tasks, while six are held out to assess zero-shot generalization to new operation compositions and experimental conditions. For demonstrated tasks, controlled variations in task configuration, background, and instruction enable systematic evaluation of within-task generalization. The simulator couples manipulation with dynamic liquid transfer, quantitative instrument feedback, and procedure-conditioned appearance changes; the same underlying states drive observable feedback and success checks for containment, quantitative targets, and reaction outcomes. Reusable interaction graphs implement these state-action couplings across tasks, while Lab2Sim, an agentic asset-compilation pipeline, constructs specification-grounded, validated manipulation-ready assets. Finally, we conduct a capability-oriented evaluation of representative vision-language-action and world-action models under controlled within-task and zero-shot settings, combining task success rates with stage scores and visual-feedback ablations for partial-progress tracking and failure diagnosis.

</details>

---

### [[20_Research/Papers/具身智能/Learning_Task_Completion_Unified_Training_for_VLA_and_Egocentric_Video|Learning Task Completion: Unified Training for VLA and Egocentric Video]]

![[assets/2612.05789_figure.png|800]]

- **arXiv**: [2612.05789](https://arxiv.org/abs/2612.05789)
- **PDF**: https://arxiv.org/pdf/2612.05789
- **详细分析**: [[20_Research/Papers/具身智能/Learning_Task_Completion_Unified_Training_for_VLA_and_Egocentric_Video|Learning Task Completion: Unified Training for VLA and Egocentric Video]]
- **作者**: Binjie Zhang, Mike Zheng Shou
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《Learning Task Completion: Unified Training for VLA and Egocentric Video》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：MemoryVLA, OpenVLA, RMR-VLA, STVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies and streaming egocentric video models must track task progress when recurring visual scenes correspond to different stages of completion. Under this visual-progress aliasing, robotic policies often grasp again after finishing every subgoal (over-acting) or halt one step short (premature stopping), while online video models miss sequential order errors. To address both failure modes, we propose CREST (Completion-Guided Representation and Event Supervision for Training), a unified training framework built on two core designs. First, Completion-Aligned Action Supervision (Action Alignment) turns verified training completions into explicit stopping targets and shorter goal-conditioned prefixes. Second, Event-Progress Memory Supervision (Event Supervision) trains causal memory on cumulative completed event counts via a lightweight training-only Event Probe alongside failed-attempt counterexamples and our Event-Segmented Memory (ESM). Removing the Event Probe after training adds zero inference parameters and zero floating-point operations (FLOPs) to the deployed backbone and task head. Across four robotic memory backbones, three rounds of pretrained VLA adaptation, and two egocentric mistake-detection benchmarks spanning CaptainCook4D and HoloAssist, CREST improves manipulation success, long-horizon video ranking, probability calibration, and non-counting spatial tasks.

</details>

---

### [[20_Research/Papers/具身智能/Think_Less,_Act_Better_Adaptive_Reasoning_for_Vision-Language-Action_Models|Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models]]

![[assets/2612.05733_figure.png|800]]

- **arXiv**: [2612.05733](https://arxiv.org/abs/2612.05733)
- **PDF**: https://arxiv.org/pdf/2612.05733
- **详细分析**: [[20_Research/Papers/具身智能/Think_Less,_Act_Better_Adaptive_Reasoning_for_Vision-Language-Action_Models|Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models]]
- **作者**: Simon Sukup, Albert Wilcox, Giuliano Albanese, Carl Brander, Isar Meijer, Reuben Tan, Marc Pollefeys, Oier Mees
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 2.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MiniVLA, OpenVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot chain-of-thought (CoT) reasoning can improve the performance and generalization of Vision-Language-Action (VLA) policies by generating intermediate reasoning before predicting actions. However, embodied CoT policies typically produce long, structured reasoning traces at every control step, substantially increasing inference latency even when many reasoning primitives are not relevant to the current state. To this end, we propose a novel offline approach for adaptive embodied reasoning that teaches a VLA when to reason, what to reason about and how much reasoning to generate at each control step. Starting from a full-reasoning policy, we use its own action predictions to identify compact, action-predictive reasoning traces and learn them through self-distillation while preserving action behavior. Extensive experiments across simulated benchmarks and real-world manipulation show that AWARE reduces generated reasoning primitives by up to 30% in simulation and by 40.85% on a real-world WidowX robot, while maintaining task success comparable to Full-Reasoning. We further find that its reasoning changes systematically across manipulation phases, adapting both how much it reasons and what it reasons about to the current control state. Finally, causal interventions demonstrate that this reasoning directly affects control: using otherwise correct reasoning at the wrong manipulation phase drops task success from 88% to 46%.

</details>

---

### [[20_Research/Papers/大模型/A_Survey_for_LLM_Agent_Trajectory_Analysis_From_Failure_Attribution_to_Enhancement|A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement]]

![[assets/2612.05702_figure.png|800]]

- **arXiv**: [2612.05702](https://arxiv.org/abs/2612.05702)
- **PDF**: https://arxiv.org/pdf/2612.05702
- **详细分析**: [[20_Research/Papers/大模型/A_Survey_for_LLM_Agent_Trajectory_Analysis_From_Failure_Attribution_to_Enhancement|A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement]]
- **作者**: Junjie Wang, Yawen Wang, Mengzhuo Chen, Xiaofei Xie, Chunyang Chen, Fangwen Mu, Zhe Liu, Qing Wang
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.35（加权：大模型 1.35）
- **关联关键词**: LLM, Agent, Systems

#### 研究背景与动机

《A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：AgentErrorBench, AgentEval, CodeTraceBench, MP-Bench, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration. Their nondeterministic decisions and complex interactions can obscure the causes of failures in long execution trajectories, complicating diagnosis and repair. This survey reviews trajectory analysis for failure attribution and system enhancement in LLM agents. We examine 55 papers published between early 2025 and April 2026 across software engineering, artificial intelligence, and human-computer interaction. We organize the literature around five dimensions: failure taxonomy, failure attribution, system enhancement and optimization, trajectory monitoring and analysis tools, and datasets and benchmarks. The field has progressed from simple LLM prompting to causal inference, fine-tuned tracer models, and dynamic intervention, but step-level attribution accuracy remains limited and benchmarks still lack diversity. We identify four complementary taxonomic perspectives, four methodological paradigms for attribution, and three families of enhancement strategies. Our assessment of existing benchmarks highlights a shift toward full observability and annotation of unrecoverable failures. We outline how fault localization, program repair, and empirical methods from software engineering can help diagnose failures and improve LLM agents. We maintain a regularly updated collection of papers on LLM agent trajectory analysis at https://github.com/IcyFeather233/Awesome-LLM-Agent-Trajectory-Analysis.

</details>

---

### [[20_Research/Papers/具身智能/Levels_of_Embodied_Intelligence_A_Vision_and_Roadmap_toward_Self-Evolving_Robots|Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots]]

![[assets/2612.05701_figure.png|800]]

- **arXiv**: [2612.05701](https://arxiv.org/abs/2612.05701)
- **PDF**: https://arxiv.org/pdf/2612.05701
- **详细分析**: [[20_Research/Papers/具身智能/Levels_of_Embodied_Intelligence_A_Vision_and_Roadmap_toward_Self-Evolving_Robots|Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots]]
- **作者**: Shiyu Huang, Junjie He, Lianrui Fan, Qize Yu, Zetian Song, Wenxuan Song, Ieng Hou U, Peiyan Li, Yifan Xie, Jinkun Liu, Wen-Tse Chen, Huixuan Cheng...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, Systems

#### 研究背景与动机

《Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：HIL-SERL, PhysRSI-Eval。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We introduce Levels of Embodied Intelligence (LoEI), a six-level framework that describes how deployed embodied systems acquire and retain capabilities. The levels range from programmed control to improvement of the learning process itself, with task breadth reported alongside learning autonomy. Operating experience can change policies, executable skills, or persistent memory. A retained skill can improve later behavior even when the underlying model weights stay fixed. Our evaluation protocol measures gains on tasks held out from practice across operating periods, using a matched control with the updated weights, skills, or memory held fixed to estimate the effect of the update. A reporting template traces each retained update to its source and records the human effort involved in practice, resets, and approval. We audited public evidence for 24 selected systems. The reports document different parts of the learning cycle, from months of experience collection to skill gains within individual sessions. No system in the sample had public evidence that met the full criteria for sustained autonomous improvement, mainly because physical runs were short or lacked matched controls. The roadmap proposes experiments to compare learning in service with further offline training, test retention of earlier skills through self-initiated learning cycles, and assess revised learning procedures on fresh learners facing unfamiliar tasks. The comparisons account for computation, robot time, and human assistance.

</details>

---

### [[20_Research/Papers/具身智能/What_Transfers_to_Action_Linking_VLM_Capabilities_to_VLA_Performance|What Transfers to Action: Linking VLM Capabilities to VLA Performance]]

![[assets/2612.05699_figure.png|800]]

- **arXiv**: [2612.05699](https://arxiv.org/abs/2612.05699)
- **PDF**: https://arxiv.org/pdf/2612.05699
- **详细分析**: [[20_Research/Papers/具身智能/What_Transfers_to_Action_Linking_VLM_Capabilities_to_VLA_Performance|What Transfers to Action: Linking VLM Capabilities to VLA Performance]]
- **作者**: Pengyu Yan, Yichen Zhu, Kaixuan Wang, Zecong Tang, Shaojia Xing, Yechi Liu, Haoran Li, Lingyi Meng, Songkai Cheng, Tianjian Gao, Bolin Zhang, Ping Luo...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.0（加权：具身智能 2.1，大模型 0.4，机器人 0.5）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《What Transfers to Action: Linking VLM Capabilities to VLA Performance》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AgiBotWorld, CometVLA, EmbodiedBench, MV-RoboBench, ManipBench, PhysBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic manipulation requires generalization across diverse tasks, objects, and scenes. To develop policies that generalize across these settings, researchers have sought to leverage world priors learned by vision-language models (VLMs) during pretraining, giving rise to the vision-language-action (VLA) paradigm. This raises two questions: Does stronger VLM performance correlate with better VLA performance? Do VLM capabilities persist through adaptation to influence action predictions? To answer these questions, we introduce \textbf{VLM-VLA}, a systematic study framework that connects VLM capabilities to downstream VLA performance. It comprises \textbf{VLM-VLA-Bench}, a benchmark for manipulation-relevant VLM capabilities, and \textbf{VLM-VLA-Analysis}, which combines correlation and intervention analyses. We evaluate VLMs' manipulation-relevant capabilities using our benchmark and train VLA policies with these models as backbones. We find that higher VLM scores can correspond to higher closed-loop success rates, suggesting that benchmark performance can help predict downstream VLA performance. To investigate the underlying mechanism, we use activation patching to show that counterfactual backbone features shift VLA action predictions toward their counterfactual counterparts. Moreover, a simple linear map from VLM channel locations associated with the selected capabilities partially predicts the locations of action-sensitive VLA channels. Together, our findings link VLM capabilities to downstream VLA performance and suggest that these capabilities persist through adaptation to shape action predictions.

</details>

---

### [[20_Research/Papers/具身智能/Thor2_Force-Aware_Humanoid_Whole-Body_Control_from_Aligned_Motion-Force_Priors|Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors]]

![[assets/2612.05666_figure.png|800]]

- **arXiv**: [2612.05666](https://arxiv.org/abs/2612.05666)
- **PDF**: https://arxiv.org/pdf/2612.05666
- **详细分析**: [[20_Research/Papers/具身智能/Thor2_Force-Aware_Humanoid_Whole-Body_Control_from_Aligned_Motion-Force_Priors|Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors]]
- **作者**: Gangyang Li, Weitao Zhang, Hongwu Wang, Hongzhe Shi, Chenhao Yu, Zhongyuan Wang, Shaqi Luo
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.4（加权：具身智能 2.1，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, Systems

#### 研究背景与动机

《Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；实时应用对效率提出要求；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external loads. However, conventional imitation learning relies on kinematic-only demonstrations lacking synchronized forces, whereas heuristic synthetic forces in simulation fail to capture realistic motion-force phase coupling and often degrade unloaded tracking fidelity. We present Thor2, a force-aware whole-body control framework learned from synchronized motion-force demonstrations. Our portable acquisition system integrates VR motion capture with bimanual 3-axis force sensing to record spatiotemporally aligned whole-body poses and hand forces, which undergo dynamics-feasible scaling and are mixed with large-scale open-source motions under random hand perturbations. Through a four-stage progressive training paradigm, Thor2 introduces a bounded feature-space residual branch to mitigate representational interference during load adaptation, paired with a state estimator that implicitly infers force-aware latents from observation history without hand force sensors at deployment. On the Unitree G1, Thor2 preserves unloaded tracking fidelity while raising simulated loaded tracking success to 85.3% (7.2 percentage points above the strongest baseline), and transfers zero-shot from simulation to the real robot for diverse forceful tasks. Beneath high-level vision-language-action (VLA) policies, Thor2 further boosts closed-loop autonomous manipulation success in simulated dynamic cart pushing and pulling by up to 50 percentage points.

</details>

---

### [[20_Research/Papers/机器人/Evidence-Grounded_Trajectory_Diagnosis_for_Robot_Harness_Improvement|Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement]]

![[assets/2612.05648_first_page.png|800]]

- **arXiv**: [2612.05648](https://arxiv.org/abs/2612.05648)
- **PDF**: https://arxiv.org/pdf/2612.05648
- **详细分析**: [[20_Research/Papers/机器人/Evidence-Grounded_Trajectory_Diagnosis_for_Robot_Harness_Improvement|Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement]]
- **作者**: Sida He, Lingxi Xie, Yunning Cao, Pengfei Chen, Kaiwen Duan, Jiannan Ge, Xinyue Huo, Jiacheng Shao, Qi Tian
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Improving a robot harness requires understanding not just whether an execution failed, but exactly what happened and why. We introduce a four-stage trajectory diagnosis workflow that (1) describes the full execution chronologically, (2) organizes physical events alongside task progress and planner decisions, (3) evaluates candidate causes against observable facts, and (4) verifies the report against the original evidence to fix errors and omissions. Its central rule is to preserve visible physical events while checking their causes and claims about the planner's knowledge separately. Evaluated on 193 newly collected RoboCasa365 failure trajectories across 44 tasks (with all methods given identical fixed images and execution records), our workflow achieves 94.52% main-process (MAIN) coverage and 88.05% local-change (LOCAL) coverage under AI review with method names hidden. These scores outperform Direct analysis by 4.00 and 8.18 percentage points, and a REFLECT-adapted baseline by 22.17 and 13.77 percentage points, with consistent gains on both familiar and unseen tasks. Adding the final verification stage (L4) cuts trajectories containing unsupported definite claims from eight to three while maintaining MAIN coverage and recovering missed local events. Case studies illustrate how this process recovers overlooked object movements and corrects overstatements about what the planner actually understood. Developed through human-guided, agent-assisted iteration and frozen after validation on held-out tasks, our workflow supplies structured diagnostic feedback for harness-level recursive self-improvement (RSI).

</details>

---

### [[20_Research/Papers/具身智能/When_Action_History_Overrides_Vision_Understanding_and_Mitigating_Late-Layer_Copying_in_Multimodal_Game_Agents|When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents]]

![[assets/2612.05412_first_page.png|800]]

- **arXiv**: [2612.05412](https://arxiv.org/abs/2612.05412)
- **PDF**: https://arxiv.org/pdf/2612.05412
- **详细分析**: [[20_Research/Papers/具身智能/When_Action_History_Overrides_Vision_Understanding_and_Mitigating_Late-Layer_Copying_in_Multimodal_Game_Agents|When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents]]
- **作者**: Zhecheng Hu, Yuanyi Xu, Siyu Li, Zhixu Li, Wei Wang
- **cs 子类**: cs.AI, cs.CL, cs.CV, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 具身智能
- **相关性评分**: 1.55（加权：具身智能 0.6，大模型 0.95）
- **关联关键词**: Multimodal, Agent, ComputerVision

#### 研究背景与动机

《When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents》归入 大模型、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions. When the scene changes abruptly, however, those past actions can override current vision: in Minecraft, an agent can note that a target vanished and still emit repeated attack commands. Studying three open VLA backbones from 2B to 9B parameters, we find that late hidden states still linearly encode visual target direction, yet a small set of late Softmax attention heads drives stale-action repetition. On identical camera-turn clips in fine-tuned OpenHA-7B, swapping those heads' outputs from a conflicting history induced 19 of 20 wrong-way turns, while the reverse swap restored all 20 turns. To suppress stale copying without freezing other action channels, we train LoRA adapters on paired histories with counterfactual loss masked to the changing channel. Under matched budgets, transition accuracy improves across all three backbones, and OpenHA-7B solves 21 of 27 closed-loop Minecraft worlds versus 12 for authentic-history training. In ViZDoom, a Minecraft-trained GameScaling-2B adapter cuts empty-air firing from 51.1% to 4.6% without Doom fine-tuning.

</details>

---

### [[20_Research/Papers/具身智能/Pass-Critic_A_Phase-Semantic_Critic_with_Online-to-Offline_Memory_for_Deployed_Vision-Language-Action_Policies|Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies]]

![[assets/2612.05317_figure.png|800]]

- **arXiv**: [2612.05317](https://arxiv.org/abs/2612.05317)
- **PDF**: https://arxiv.org/pdf/2612.05317
- **详细分析**: [[20_Research/Papers/具身智能/Pass-Critic_A_Phase-Semantic_Critic_with_Online-to-Offline_Memory_for_Deployed_Vision-Language-Action_Policies|Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies]]
- **作者**: Jianheng Hu, Yunpeng Zhang, Dongfang Xu, Dalong Du, Shuai Shen, Yang Li
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) policies usually execute whatever a single decode proposes, so one out-of-phase action chunk can sink a long-horizon episode. Test-time selection over sampled candidate chunks offers a promising way to address this issue. However, most existing selectors compress every judgment into a single scalar score, making it difficult to determine whether a candidate should be delayed, skipped, or resampled. Moreover, judgments are discarded after use, so the same mistake may recur at the same stage in subsequent episodes. To overcome these limitations, we propose a closed-loop control framework that integrates semantic verification with experience reuse for more reliable and adaptive policy execution. Specifically, we propose a Phase-semantic Critic (Pass-Critic), which grounds each candidate chunk in the inferred task progress and classifies it into one of four states: Progressing, Premature, Redundant, or Infeasible. Only candidates verified as Progressing and passing a calibrated acceptance test are allowed to replace the default action chunk, while the other verdicts trigger their respective recovery procedures with bounded retries. We further propose an online-to-offline dual-memory mechanism, in which online memory records recent decisions and feedback during execution, while offline memory consolidates validated experiences across episodes for phase-aware candidate evaluation and generation. Extensive experiments across four manipulation benchmarks demonstrate the effectiveness of our framework. In particular, Pass-Critic improves the success rate of the $π_{0.5}$ policy by up to 15.0 percentage points, while Dual Memory further increases the success rate of a strong controller from 59.0% to 61.1%. The code is available at https://github.com/dreamkeeperhu/Pass-Critic.

</details>

---

### [[20_Research/Papers/具身智能/From_Visual_Questions_to_Execution_Learning_Embodied_Agents_via_Evidence-Grounded_Agentic_Post-Training|From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training]]

![[assets/2612.05163_figure.png|800]]

- **arXiv**: [2612.05163](https://arxiv.org/abs/2612.05163)
- **PDF**: https://arxiv.org/pdf/2612.05163
- **详细分析**: [[20_Research/Papers/具身智能/From_Visual_Questions_to_Execution_Learning_Embodied_Agents_via_Evidence-Grounded_Agentic_Post-Training|From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training]]
- **作者**: Zhe Hu, Rui Jiang, Ying Chen, Zhifeng Gu, Chunyu Sun, Weizhen Li, Lei Yi, Wenwei Zhang, Jing Li, Yixiao Ge
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 强化学习, 机器人, 世界模型
- **相关性评分**: 2.82（加权：具身智能 1.5，大模型 0.5，强化学习 0.36，世界模型 0.16，机器人 0.3）
- **关联关键词**: Multimodal, Agent, EmbodiedAI

#### 研究背景与动机

《From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training》归入 具身智能、大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CaP-RL, EmbodiedBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied agents must acquire and interpret visual evidence to act reliably in changing environments. While perception and spatial tools can supply such evidence, effective use requires learning when to invoke them, how to combine their outputs, and how to respond to execution feedback. We introduce EviPilot, a VLM trained through a unified code-based harness that connects visual reasoning and environment interaction. A persistent Python workspace enables the model to compose tools, compute over their outputs, and reuse intermediate results. Training combines cold-start supervised fine-tuning with agentic reinforcement learning guided by verifiable answer rewards. Visual inputs remain fixed during training, but reasoning is interactive: the model executes code, inspects feedback, and revises its computations. The resulting policy transfers to VIGIL and EmbodiedBench without simulator rollouts during post-training. Across 12 visual benchmarks and closed-loop embodied evaluations, EviPilot improves results over the base VLM using the same harness. Trajectory analyses reveal task-dependent tool use, feedback-guided revision, and evidence acquisition from updated observations. Additional RL on VIGIL training tasks further improves performance. These results establish visual-question training as a practical route to learning evidence-use capabilities for embodied execution.

</details>

---

### [[20_Research/Papers/大模型/MMSearchArt_Training_Unified_Multimodal_Deep_Research_Agents_with_Scalable_Synthetic_Task_Mixtures|MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures]]

![[assets/2612.05121_figure.png|800]]

- **arXiv**: [2612.05121](https://arxiv.org/abs/2612.05121)
- **PDF**: https://arxiv.org/pdf/2612.05121
- **详细分析**: [[20_Research/Papers/大模型/MMSearchArt_Training_Unified_Multimodal_Deep_Research_Agents_with_Scalable_Synthetic_Task_Mixtures|MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures]]
- **作者**: Xiaohan Yu, Liyan Liu, Xiangnan Chen, Tao Xu, Ziao Ma, Zhuo Tao, Jinchao Ma, Huanyao Zhang, Li Huang, Haley Li, Ying Wang, Chao Feng...
- **cs 子类**: cs.AI, cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习
- **相关性评分**: 1.45（加权：大模型 1.05，强化学习 0.4）
- **关联关键词**: Multimodal, Agent, RL

#### 研究背景与动机

《MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures》归入 大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multimodal deep research agents extend internal knowledge with diverse external information sources. Their effectiveness depends on three core capabilities: visual grounding, cross-modal evidence seeking, and evidence organization and presentation. These capabilities underpin a broad spectrum of tasks, from targeted visual question answering to open-ended research. However, existing systems predominantly focus on task-specific optimization and predefined workflows, limiting their adaptability across tasks and environments. We present MMSearchArt, a unified multimodal deep research agent that develops these generalizable research capabilities to address heterogeneous information needs and satisfy task-specific requirements. To this end, we develop a vision-in-the-loop data synthesis framework that generates both visually objective answering and open-ended research tasks spanning diverse cross-modal reasoning patterns. We synthesize long-horizon tasks through dependency-aware compositional visual reasoning and employ environment-first synthesis to generate research tasks and rubrics from topic-specific workspaces. We further develop an effective post-training recipe integrating trajectory synthesis and quality assessment, mixed-task supervised fine-tuning, and mixed-task reinforcement learning across multiple harnesses. The reinforcement learning stages incorporate both rubrics based pointwise and pairwise reward signals to provide complementary feedback for policy optimization. Extensive evaluation on multimodal question-answering and open-ended research benchmarks demonstrates that MMSearchArt achieves state-of-the-art performance among frontier post-trained models and outperforms closed-source baselines.

</details>

---

### [[20_Research/Papers/具身智能/HandoffSelect_External_Skill_Retrieval_and_World-Model-Guided_Selection_for_Robotic_Manipulation|HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation]]

![[assets/2612.05107_first_page.png|800]]

- **arXiv**: [2612.05107](https://arxiv.org/abs/2612.05107)
- **PDF**: https://arxiv.org/pdf/2612.05107
- **详细分析**: [[20_Research/Papers/具身智能/HandoffSelect_External_Skill_Retrieval_and_World-Model-Guided_Selection_for_Robotic_Manipulation|HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation]]
- **作者**: Haoyuan Hu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 大模型
- **相关性评分**: 2.6（加权：具身智能 1.2，大模型 0.1，世界模型 0.2，机器人 1.1）
- **关联关键词**: Agent, Robotics, WorldModel

#### 研究背景与动机

《HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：CoRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement. It can import established skills from the web to fill the gap. As the library grows, however, several skills may serve the same purpose, leaving the agent to decide which one suits the scene. We introduce HandoffSelect to address this choice. An outer agent retrieves, adapts, and tests external skills when it identifies a capability gap. An inner agent reads descriptions of competing skills from memory and uses an action-conditioned world model to generate video previews of their proposed actions. It compares the states these actions would leave for the next skill. In egg placement, for example, the arm can grasp the egg securely and still strike the holder lid as it moves. The agent can inspect the previews for this risk before selecting a skill. With online world-model selection, HandoffSelect averaged 60.5 points across ten simulated RoboDojo egg-holder layouts. In a separate evaluation, specializing a RoboJEPA-based prediction head for lid contact increased the number of windows with warnings before lid motion from 15/20 to 18/20. Average precision rose from 0.141 to 0.188, while the background false-alarm rate rose from 24.5% to 28.8%.

</details>

---

### [[20_Research/Papers/大模型/Predict_the_Product,_Not_the_Observation_Product-Level_World_Models_for_Coding_Agents|Predict the Product, Not the Observation: Product-Level World Models for Coding Agents]]

![[assets/2612.04946_first_page.png|800]]

- **arXiv**: [2612.04946](https://arxiv.org/abs/2612.04946)
- **PDF**: https://arxiv.org/pdf/2612.04946
- **详细分析**: [[20_Research/Papers/大模型/Predict_the_Product,_Not_the_Observation_Product-Level_World_Models_for_Coding_Agents|Predict the Product, Not the Observation: Product-Level World Models for Coding Agents]]
- **作者**: Qingyao Li, Xinyi Dai, Di Yin, Xing Sun, Weiwen Liu, Weinan Zhang, Yong Yu
- **cs 子类**: cs.AI, cs.SE
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型
- **相关性评分**: 1.4（加权：大模型 0.6，世界模型 0.8）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Predict the Product, Not the Observation: Product-Level World Models for Coding Agents》归入 世界模型、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ProWM-Bench, SWE-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models predict how an environment changes in response to actions, helping LLM agents plan and learn. Existing agent world models mostly predict the next observation. For coding agents, however, observations often fail to reflect meaningful changes in program behavior: an edit returns the same confirmation whether or not it fixes a bug, and local tests can disagree with official outcomes. We argue that world models for coding agents should forecast the state of the product these agents build: whether the code passes official tests and how the rendered program behaves. We propose PreVision, a training approach that internalizes product-level world modeling to guide action selection. By writing verified product forecasts into the agent's reasoning at key decision points during training, PreVision teaches the agent to anticipate outcomes and act on its own predictions. On ProWM-Bench, which evaluates agent and world-model ability on the same real repository tasks, PreVision improves trial-level task success over agent-only training by 10.4 percentage points on SWE-MM and 7.7 points on SWE-rebench V2 + ScaleSWE, while also improving product-level prediction. These results show that learning to forecast product outcomes within the agent's reasoning translates world-model capability into better task completion.

</details>

---

### [[20_Research/Papers/具身智能/PingParty_Real-Time_Coordination_of_Embodied_Agent_Teams|PingParty: Real-Time Coordination of Embodied Agent Teams]]

![[assets/2612.04935_figure.png|800]]

- **arXiv**: [2612.04935](https://arxiv.org/abs/2612.04935)
- **PDF**: https://arxiv.org/pdf/2612.04935
- **详细分析**: [[20_Research/Papers/具身智能/PingParty_Real-Time_Coordination_of_Embodied_Agent_Teams|PingParty: Real-Time Coordination of Embodied Agent Teams]]
- **作者**: Yunwei Jiang, Fanrui Zhang, Kang He, Zizhen Li, Jianwen Sun, Yukang Feng, Yufei Zheng, Hongyi Xin, Kaipeng Zhang
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.8（加权：具身智能 1.2，大模型 0.6）
- **关联关键词**: LLM, Agent, EmbodiedAI

#### 研究背景与动机

《PingParty: Real-Time Coordination of Embodied Agent Teams》归入 具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：AgentWorld, TickingCollabBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied foundation-model teams are mostly evaluated in worlds that pause while agents think, isolating paused task capability while hiding the physical cost of deliberation and communication. For real-time tasks, teams must act in small time frames while agents still share private observations about the environment, creating a speed-expressiveness tension seldom covered by existing benchmarks. Our work aims to fill this gap. Here we introduce PingParty, a benchmark that tests the behavior for collaborative tasks when the world keeps running while multiple agents decide, where the action of an agent is based on an expired world state due to its own decision latency. In both a 120 Hz 2-4 player puzzle Platformer game and a 1 Hz role-specialized World of Warcraft with 10- and 25-player Raids, we observe moderate clearance and kill rates under a fixed decision-action delay, where the world pauses while agents think and applies actions a fixed interval later. These rates drop significantly, however, when actions are applied in real time, as slow decisions miss physical windows and act on expired world states. Across seven open-weight models, 12,555 Platformer episodes, and 665 Raid encounters, LLM (generative chat) and Jev-LLM (candidate scoring, no reasoning) modes on shared weights trade capability for speed. LLM modes outperform Jev-LLM modes when the world waits for each decision, while Jev-LLM modes, albeit less capable when paused and limited to preset messages, respond faster and overtake LLM chat in loosely coupled real-time 10-player Raids, yet all modes collapse in tightly coupled real-time Platformer and 25-player Raids. Our benchmarks demonstrate that decision latency in a continuously running world is a major obstacle towards real-time collaborations between agents and also serve as a test bench for multi-agent collaboration.

</details>

---

### [[20_Research/Papers/大模型/MARPA_A_Multi-Agent_Large_Language_Model_Framework_Grounding_Personalised_Physical_Activity_Recommendations_in_Temporal_Wearable_Data|MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data]]

![[assets/2612.04820_figure.png|800]]

- **arXiv**: [2612.04820](https://arxiv.org/abs/2612.04820)
- **PDF**: https://arxiv.org/pdf/2612.04820
- **详细分析**: [[20_Research/Papers/大模型/MARPA_A_Multi-Agent_Large_Language_Model_Framework_Grounding_Personalised_Physical_Activity_Recommendations_in_Temporal_Wearable_Data|MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data]]
- **作者**: Xiaotong Yu, Joshua Y. Kim, HaeJin Lee, Xumou Zhang, Corinne Caillaud, Kalina Yacef
- **cs 子类**: cs.AI, cs.HC
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.4（加权：大模型 1.4）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Wearable devices provide rich temporal data on Physical Activity (PA), yet translating this into actionable recommendations of healthier behaviours remains a challenging problem. Most existing approaches rely on aggregated metrics (e.g. daily step counts) that fail to identify opportunity windows within a user's daily routine. Furthermore, current approaches rarely integrate dietary intake, user context and practical constraints into the analysis. We present MARPA, a multi-agent Large Language Model (LLM) framework that combines temporal PA analysis, dietary intake and user context to generate personalised PA reports containing both descriptive analyses and actionable recommendations. By employing specialised agents, including an eXplainable AI (XAI)-driven temporal agent to interpret time-series patterns, MARPA transforms high-dimensional wearable and lifestyle data into recommendations grounded in the user's specific context. We evaluated MARPA with 20 PA experts across five agent configurations. Our results show that adding temporal PA analysis increased report quality by 11.3% over an aggregated metric baseline (Holm-adjusted p = .047), while the full multi-agent integration of temporal, dietary and context agents increased quality by 34.7% (Holm-adjusted p $&lt;$ .001). These findings demonstrate the potential of multi-agent LLM frameworks to convert temporal data on PA, diet and user context into personalised recommendations for healthier PA behaviours.

</details>

---

### [[20_Research/Papers/具身智能/AEGIS_Almost_Surely_Safe_Offline_Reinforcement_Learning|AEGIS: Almost Surely Safe Offline Reinforcement Learning]]

![[assets/2612.04716_figure.png|800]]

- **arXiv**: [2612.04716](https://arxiv.org/abs/2612.04716)
- **PDF**: https://arxiv.org/pdf/2612.04716
- **详细分析**: [[20_Research/Papers/具身智能/AEGIS_Almost_Surely_Safe_Offline_Reinforcement_Learning|AEGIS: Almost Surely Safe Offline Reinforcement Learning]]
- **作者**: Junseo Lee, Hyeokjin Kwon, Songhwai Oh
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 具身智能, 机器人, 世界模型
- **相关性评分**: 2.32（加权：具身智能 0.6，强化学习 1.36，世界模型 0.16，机器人 0.2）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《AEGIS: Almost Surely Safe Offline Reinforcement Learning》归入 强化学习、具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DSRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Ensuring safety guarantees in offline reinforcement learning remains challenging, especially when safety constraints must hold almost surely. Moreover, as pre-specifying a single safety budget (constraint threshold) is often challenging, it is desirable to learn a foundation policy that can be deployed across a broad range of budgets. We introduce AEGIS (Almost-sure Epigraph-Guided Implicit Safety), a safe offline RL framework that can guide diffusion policy training via critics that account for almost-sure constraints across various feasible budgets. AEGIS characterizes the feasible set of initial state-budget pairs as the epigraph of a feasibility critic updated via the worst-case backup. Building on the proposed characterization, we extend implicit Q-learning (IQL) to train both feasibility and reward critics. We use these critics to bias a diffusion policy toward high-value feasible actions. Consequently, AEGIS turns diffusion from a generative prior into a safety-aware controller, enabling a single general policy to respect various budgets without further tuning. Empirical results on the DSRL benchmark and humanoid locomotion tasks show that AEGIS achieves high feasibility with competitive returns, generalizing across feasible constraint thresholds.

</details>

---

### [[20_Research/Papers/强化学习/Causally_aware_reinforcement_learning_agents_for_autonomous_cyber_defence|Causally aware reinforcement learning agents for autonomous cyber defence]]

![[assets/2612.04458_figure.png|800]]

- **arXiv**: [2612.04458](https://arxiv.org/abs/2612.04458)
- **PDF**: https://arxiv.org/pdf/2612.04458
- **详细分析**: [[20_Research/Papers/强化学习/Causally_aware_reinforcement_learning_agents_for_autonomous_cyber_defence|Causally aware reinforcement learning agents for autonomous cyber defence]]
- **作者**: Tom Purves, Konstantinos G. Kyriakopoulos, Siân Jenkins, Iain Phillips, Tim Dudman
- **cs 子类**: cs.AI, cs.CR, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.62（加权：大模型 0.5，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL, Security

#### 研究背景与动机

《Causally aware reinforcement learning agents for autonomous cyber defence》归入 强化学习、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CyberBattleSim, DRL, MARL, MBRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Artificial Intelligence (AI) is seen as a disruptive solution to the ever increasing security threats on network infrastructures. To automate the process of defending networked environments from such threats, approaches such as Reinforcement Learning (RL) have been used to train agents in cyber adversarial games. One primary challenge is how contextual information could be integrated into RL models to create agents which adapt their behaviour to adversarial posture. Two desirable characteristics identified for such models are that they should be interpretable and causal. To address this challenge, we propose an approach through the integration of a causal rewards model with a modified Proximal Policy Optimisation (PPO) agent in Meta's MBRL-Lib framework. Our RL agents are trained and evaluated against a range of cyber-relevant scenarios in the Dstl YAWNING-TITAN (YT) environment. We have constructed and experimented with two types of reward functions to facilitate the agent's learning process. Evaluation metrics include, among others, games won by the defence agent (blue wins), episode length, healthy nodes and isolated nodes. Results show that, over all scenarios, our causally aware agent achieves better performance than causally-blind state-of-the-art benchmarks in these scenarios for the above evaluation metrics. In particular, with our proposed High Value Target (HVT) rewards function, which aims not to disrupt HVT nodes, the number of isolated nodes is improved by 17% and 18% against the model-free and Neural Network (NN) model-based agents across all scenarios. More importantly, the overall performance improvement for the blue wins metric exceeded that of model-free and NN model-based agents by 40% and 17%, respectively, across all scenarios.

</details>

---
