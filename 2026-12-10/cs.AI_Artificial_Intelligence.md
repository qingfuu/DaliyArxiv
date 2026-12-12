# cs.AI | Artificial Intelligence | 2026-12-10

#arxiv #ComputerScience

**论文数**: 31

### [[20_Research/Papers/大模型/Learning_to_Share,_Not_to_Reason_What_Recursive_Collective_Intelligence_Teaches_LLM_Agent_Groups|Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups]]

![[assets/2612.15369_first_page.png|800]]

- **arXiv**: [2612.15369](https://arxiv.org/abs/2612.15369)
- **PDF**: https://arxiv.org/pdf/2612.15369
- **详细分析**: [[20_Research/Papers/大模型/Learning_to_Share,_Not_to_Reason_What_Recursive_Collective_Intelligence_Teaches_LLM_Agent_Groups|Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups]]
- **作者**: Di Zhu, Zihan Chen, Lei Nico Zheng
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.25（加权：大模型 1.25）
- **关联关键词**: LLM, Agent, Systems

#### 研究背景与动机

《Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：HiddenBench, SplitBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is trained on its own verified discussions, generation after generation, and its accuracy on tasks with distributed information rises without answer labels. We ask what such a multi-agent system learns. We rebuild the RCI chain of He et al. (2026) with a 4B model and low-rank adapters on one consumer GPU, run four generations in two independent lineages, and write group accuracy as a sum over the number of private facts available to an agent. The distribution of available facts measures sharing, accuracy at a given number of facts measures reasoning, and 7,326 runs let us measure both. (1) Sharing improves in every generation: the share of runs with every private fact stated rises from 0 to about 0.86, while accuracy reaches 0.80 after one generation and gains only 0.03 in the next three. (2) Reasoning does not move: on HiddenBench an agent with every fact available is right 0.84 to 0.89 of the time in every generation, and one curve per lineage reproduces the accuracy of all eight trained models within 0.03. With that curve fixed, accuracy under RCI is bounded by 0.86 to 0.87, below the 0.92 of one agent given every fact. (3) One generation of RCI is worth two extra copies of every fact, and a model of transmission and integration predicts accuracy at each level of redundancy: training makes facts arrive, and an arrived fact is used about four times in five. (4) Recursion needs the group's latest output: continuing on the untrained model's output loses sharing and costs 0.10 to 0.14 in accuracy at the third generation. On hidden-profile tasks, RCI removes a communication failure and leaves the reasoning of the members where it was: the recursion compounds the behaviour that its check rewards, and the base model's reasoning caps accuracy.

</details>

---

### [[20_Research/Papers/具身智能/Robot_Daily_Exam_Benchmarking_Self-Improving_Robot-Use_Agents_in_Daily_Work|Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work]]

![[assets/2612.15352_figure.png|800]]

- **arXiv**: [2612.15352](https://arxiv.org/abs/2612.15352)
- **PDF**: https://arxiv.org/pdf/2612.15352
- **详细分析**: [[20_Research/Papers/具身智能/Robot_Daily_Exam_Benchmarking_Self-Improving_Robot-Use_Agents_in_Daily_Work|Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work]]
- **作者**: Jiaji Deng, Hao Chen, Yue Wu, Zhaoyang Liu, Bolin Ding
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.3（加权：具身智能 0.6，大模型 0.6，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work》归入 机器人、大模型、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Cowork-Gym, EmbodiedBench, EmbodiedCLBench, RobotWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language models (LLMs) are increasingly deployed as robot-use agents that directly control physical robots. However, most existing embodied benchmarks evaluate only isolated tasks, neglecting continual human interaction, persistent physical state, and cross-day self-improvement. To address this gap, we introduce Robot Daily Exam (RDE), a benchmark in which an agent works 10 consecutive workdays in each of six realistic workplaces: Home, Office, Hospital, Library, Restaurant, and Supermarket. Each workplace includes a stateful user simulator that models daily routines and human-robot collaboration. Agents must operate continuously across workdays and distill interactive feedback into reusable workspace notes and control code, which tests their ability to self-improve in physical environments. We evaluate frontier multimodal large language models (MLLMs) using the same Codex harness. Our main findings are threefold: (1) In the low-level motor-only (motors) mode, GPT-6.2 Astra (31.7%) and GPT-6.2 Sol (31.5%) substantially outperform all other models (0.3%-6.6%), and the top five models all achieve positive cross-day gains (+1.9%-6.1%). (2) Cross-day memory yields consistent improvements across model tiers (+13.2%); keeping workplace constraints as hidden context lowers Day 1 scores relative to upfront disclosure, but interactive feedback drives richer workspace accumulation, and hidden context overtakes disclosed context on Days 6-10. (3) Using the user simulator as a verifier closely tracks physical verification in overall model rankings, yet systematically overestimates subtask completion, underscoring the need to decouple dialogue feedback from physical verification.

</details>

---

### [[20_Research/Papers/具身智能/WorldScape_3.0_Reality-Grounded_Agentic_World_Models_for_Open-Ended_Interaction|WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction]]

![[assets/2612.15307_figure.png|800]]

- **arXiv**: [2612.15307](https://arxiv.org/abs/2612.15307)
- **PDF**: https://arxiv.org/pdf/2612.15307
- **详细分析**: [[20_Research/Papers/具身智能/WorldScape_3.0_Reality-Grounded_Agentic_World_Models_for_Open-Ended_Interaction|WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction]]
- **作者**: Jianjie Fang, Xin Zhang, Peizhi Tang, Zhiheng Zheng, Zhaolu Wang, Ziyou Wang, Liangwei Qin, Lizhi Sun, Rongze Tang, Yuhao Shi, Jiacheng Xu, Xuyuan Liu...
- **cs 子类**: cs.AI
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 具身智能, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.6，大模型 0.2，世界模型 0.8）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction》归入 世界模型、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Cross-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Turning a real-world observation or user instruction into a persistent interactive world requires unifying spatial structure, physical causality, continuous editing, and real-time photorealistic synthesis around one evolving state. We introduce WorldScape 3.0, a reality-grounded agentic world modeling framework built upon an executable, versioned, and extensible white-box scene representation, offering four core capabilities: (1) Open-ended agentic world construction: from a single photo, monocular video, natural language, or multimodal input, our Agentic World Model equips foundation multimodal language models with geometric perception and deterministic verification tools to construct, refine, and expand physically grounded 3D worlds as users explore. (2) Live in-process interactive editing: it supports live editing during real-time physics and causal neural streaming, unifying versioned state updates, guarded language control, on-the-fly articulation, embodied manipulation, and visual re-anchoring without interrupting simulation. (3) Data-aligned real-time neural rendering: backed by a multi-source data engine uniting 3D engine capture, video-to-3D white-box reconstruction, multimodal filtering, and evidence-grounded recaptioning, our geometry-conditioned Render World Model is distilled into a few-step causal streaming renderer with adaptive KV-cache management exceeding 30 FPS. (4) Scalable multi-agent interaction and memory: centralized authoritative simulation with parallel per-view rendering and hierarchical structured memory preserves cross-view coherence. Validated in an end-to-end streaming runtime across unbounded-horizon rollouts and single-photo reconstructions, WorldScape 3.0 lays a practical foundation for interactive entertainment, content creation, and embodied AI.

</details>

---

### [[20_Research/Papers/具身智能/A_Benchmark_for_Zero-Shot_Temporal_Action_Detection_with_Multimodal_Large_Language_Models|A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models]]

![[assets/2612.15254_figure.png|800]]

- **arXiv**: [2612.15254](https://arxiv.org/abs/2612.15254)
- **PDF**: https://arxiv.org/pdf/2612.15254
- **详细分析**: [[20_Research/Papers/具身智能/A_Benchmark_for_Zero-Shot_Temporal_Action_Detection_with_Multimodal_Large_Language_Models|A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models]]
- **作者**: Bingxi Liu, Hao Chen, Xuanyi Li, Junning Qiu, An Li, Ziyin Yue, Bowen Gong, Chenxu Wang, Qianer Li, Huaqi Tao, Shuixin Luo, Yang Wang...
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.1（加权：具身智能 0.9，大模型 0.5，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ActivityNet, LongVideoBench, MVBench, WGO-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Annotating untrimmed video for embodied learning demands both accurate temporal localization and faithful semantic description of fine-grained interactions. Although general-purpose multimodal large language models (MLLMs) can readily summarize video content, their ability to produce precise, event-level annotations directly remains underexplored. We benchmark six general-purpose MLLMs across six datasets spanning conventional action detection, egocentric interactions, and robotic manipulation under explicit zero-shot constraints, without target-task training or labeled demonstrations. A unified prompting interface elicits temporal boundaries and semantic attributes, while evaluation preserves each dataset's native schema and metrics. To extend this evaluation to embodied manipulation, we introduce Ego-Engine, a dataset of 402 videos and 5,188 annotated events covering everyday human activity and factory robot execution. Both subsets provide event boundaries and descriptions, while the human subset additionally supports hand-action-object evaluation, with 200 human videos reserved for a competition with non-public ground truth. Controlled studies with Qwen isolate the effects of visual sampling, spatial resolution, temporal context, reasoning effort, and timestamp placement. Complementary diagnostics show that strong temporal overlap can conceal imprecise boundaries, semantic errors persist among temporally matched events, and model rankings shift across tasks and localization tolerances. Together, our benchmark, dataset, and diagnostic analyses pinpoint where current MLLMs fall short of reliable temporal annotation and clarify how inference choices govern annotation quality.

</details>

---

### [[20_Research/Papers/世界模型/HarnessWorld_Learning_to_Look_Ahead_for_Efficient_Recursive_Self-Improvement_of_Agent_Harnesses|HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses]]

![[assets/2612.15249_first_page.png|800]]

- **arXiv**: [2612.15249](https://arxiv.org/abs/2612.15249)
- **PDF**: https://arxiv.org/pdf/2612.15249
- **详细分析**: [[20_Research/Papers/世界模型/HarnessWorld_Learning_to_Look_Ahead_for_Efficient_Recursive_Self-Improvement_of_Agent_Harnesses|HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses]]
- **作者**: Jiakang Yu, Yun Chen, Jian Yang, Pinyan Lu, Guanhua Chen
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 世界模型, 强化学习
- **相关性评分**: 1.17（加权：大模型 0.65，强化学习 0.16，世界模型 0.36）
- **关联关键词**: Agent, WorldModel

#### 研究背景与动机

《HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses》归入 大模型、世界模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：AppWorld, HarnessWorld, Qwen-AgentWorld, ScienceWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recursive self-improvement allows agents to automate part of harness design by revising the software that governs how they act. Testing candidate edits across tasks requires repeated model calls and environment interactions. A world model could reduce this cost by predicting edit effects before execution. Yet one-step scores can undervalue edits that enable later gains, and a fixed model may lose accuracy as state and edit distributions shift. We introduce HarnessWorld, which models harness edits as state transitions and jointly predicts agent behavior and task performance. During multi-step lookahead, HarnessWorld proposes follow-up edits from predicted successor states and ranks paths by a weighted average of predicted task scores. It evaluates only the first edit of the highest-scoring path on real tasks and updates its World Model online using observed transitions from accepted and rejected edits. Compared with exhaustive evaluation, HarnessWorld achieves higher overall Task Goal Completion on AppWorld and a higher overall Mean Final Score on ScienceWorld. It reduces scored task executions by over 60% on each benchmark and end-to-end GPU hours by 44.2% on AppWorld and 42.9% on ScienceWorld.

</details>

---

### [[20_Research/Papers/具身智能/GeoAuto_Output-Level_Geometry_Supervision_for_Driving_VLAs|GeoAuto: Output-Level Geometry Supervision for Driving VLAs]]

![[assets/2612.15210_figure.png|800]]

- **arXiv**: [2612.15210](https://arxiv.org/abs/2612.15210)
- **PDF**: https://arxiv.org/pdf/2612.15210
- **详细分析**: [[20_Research/Papers/具身智能/GeoAuto_Output-Level_Geometry_Supervision_for_Driving_VLAs|GeoAuto: Output-Level Geometry Supervision for Driving VLAs]]
- **作者**: Feng Qiao, Wei Liu, Mingdian Liu, Chongruo Wu, Chenxi Lin, Qirui Wu, Jinyun Zhou, Yikai Wang, Yifeng Xiong, Nathan Jacobs, Jian Huang, Xianming Liu...
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.4（加权：具身智能 0.9，大模型 0.2，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《GeoAuto: Output-Level Geometry Supervision for Driving VLAs》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OccVLA, OccWorld, UniDriveVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models bring the world knowledge of vision-language models (VLMs) to end-to-end autonomous driving, but they are pre-trained on 2D image-text alignment and encode little metric 3D structure. Existing methods provide geometry to the VLM either at the input level, as LiDAR or estimated depth, or at the feature level, as the features of a frozen 3D foundation model. However, they share two drawbacks: the VLM receives geometry instead of learning it, and the external geometry source remains in the inference loop. GeoAuto instead supervises geometry at the output level: the VLM predicts a metric point map from its own visual tokens, and an occupancy expert predicts class-agnostic occupancy and its scene flow. The targets are built offline from LiDAR and 3D boxes, and all geometry heads are removed after training, so GeoAuto remains a camera-only VLA with the inputs and latency of its base model. In our ablation studies, output-level supervision improves planning at no inference cost, whereas input- and feature-level injection fail to improve planning despite adding 37-62% latency and nearly doubling memory usage. Moreover, output-level supervision is effective only when the target is class-agnostic and its gradients reach a fully trained vision encoder. GeoAuto achieves the best planning results among compared methods on nuScenes without ego status, the highest driving score on Bench2Drive, and the highest PDMS on NAVSIM.

</details>

---

### [[20_Research/Papers/具身智能/Genius-Holo_Unified_Robot_Learning_with_Semantic_World_Prediction|Genius-Holo: Unified Robot Learning with Semantic World Prediction]]

![[assets/2612.15208_figure.png|800]]

- **arXiv**: [2612.15208](https://arxiv.org/abs/2612.15208)
- **PDF**: https://arxiv.org/pdf/2612.15208
- **详细分析**: [[20_Research/Papers/具身智能/Genius-Holo_Unified_Robot_Learning_with_Semantic_World_Prediction|Genius-Holo: Unified Robot Learning with Semantic World Prediction]]
- **作者**: Jianyu Wang, Qian Ye, Xinlin Wang, Siran Xianyu, Zhen Wang, Lu Chen
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《Genius-Holo: Unified Robot Learning with Semantic World Prediction》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World-action models (WAMs) enhance dynamics modeling in robotic policies by predicting physical world changes. However, their visual prediction representations struggle to balance physical fidelity with action relevance. Moreover, existing WAMs encode task semantics and given actions through separate conditioning pathways. Their understanding module remains isolated from prediction and control objectives, which decouples task semantics from action-induced state changes. We propose Genius-Holo, a Mixture-of-Transformers (MoT) model that jointly learns vision-language understanding, world prediction, and action generation. First, we introduce the Temporally Consistent Representation Autoencoder (T-RAE), which combines pretrained visual semantic features with temporally consistent reconstruction to construct a semantically rich, decodable video latent space. This space maintains video generation fidelity while providing more effective visual prediction supervision for action learning. Second, Genius-Holo encodes all task conditions in a single understanding tower, jointly optimized for vision-language understanding, world prediction, and action generation. This representation integrates task semantics with action-induced state changes and conditions a separately parameterized generation tower. Following joint pretraining on multiple data sources and post-training on target tasks, the model supports independent or joint generation of actions and future videos. Genius-Holo achieves state-of-the-art performance on the LIBERO and RoboTwin 2.0 simulation benchmarks and four real-world robotic manipulation tasks.

</details>

---

### [[20_Research/Papers/强化学习/Pot_of_Gold_Efficient_and_Performant_Evolutionary_Policy_Mixtures_for_Deep_Reinforcement_Learning|Pot of Gold: Efficient and Performant Evolutionary Policy Mixtures for Deep Reinforcement Learning]]

![[assets/2612.15047_figure.png|800]]

- **arXiv**: [2612.15047](https://arxiv.org/abs/2612.15047)
- **PDF**: https://arxiv.org/pdf/2612.15047
- **详细分析**: [[20_Research/Papers/强化学习/Pot_of_Gold_Efficient_and_Performant_Evolutionary_Policy_Mixtures_for_Deep_Reinforcement_Learning|Pot of Gold: Efficient and Performant Evolutionary Policy Mixtures for Deep Reinforcement Learning]]
- **作者**: Tyler Clark, Behrad Koohy, Mark Towers, Christine Evers, Jonathon Hare
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 2.12（加权：强化学习 1.76，世界模型 0.36）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《Pot of Gold: Efficient and Performant Evolutionary Policy Mixtures for Deep Reinforcement Learning》归入 强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OMNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-policy deep reinforcement learning has achieved the highest scores on the long-standing Atari-57 benchmark, yet these methods remain rarely adopted due to their distributed training infrastructure requirement and closed source code. We introduce Pot of Gold (PoG), a multi-policy algorithm that achieves a human-normalized interquartile mean (IQM) of 11.7 on the Atari-200M benchmark, compared to 9.5 for MEME and 8.9 for Dreamer-v3, while training in 11 hours on a single GPU with open-source code available. PoG combines two technical contributions: (i) an evolutionary meta-controller that selects which policy (or combination of policies) to use during data collection, and (ii) a novel reward rescaling method based on the second-order standard deviation of returns, which balances learning across policies with different scales. We further provide analysis of multi-policy RL, finding that both selecting the policy most suitable to the task and producing data with diverse policies are critical to improving performance. Our code is available at https://github.com/VIPTankz/PoG-Arxiv.

</details>

---

### [[20_Research/Papers/强化学习/SG-GRPO_Spatially_Guided_Group-Relative_Policy_Optimization_for_GUI_Agents|SG-GRPO: Spatially Guided Group-Relative Policy Optimization for GUI Agents]]

![[assets/2612.14921_figure.png|800]]

- **arXiv**: [2612.14921](https://arxiv.org/abs/2612.14921)
- **PDF**: https://arxiv.org/pdf/2612.14921
- **详细分析**: [[20_Research/Papers/强化学习/SG-GRPO_Spatially_Guided_Group-Relative_Policy_Optimization_for_GUI_Agents|SG-GRPO: Spatially Guided Group-Relative Policy Optimization for GUI Agents]]
- **作者**: Chenxu Zhao, Zijun Wang, Yu Liu, Jianbo Yu, Tianyu Wang, Xiaobo Li
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.2（加权：大模型 0.4，强化学习 0.8）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《SG-GRPO: Spatially Guided Group-Relative Policy Optimization for GUI Agents》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DigiRL, DistRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Group-based reinforcement learning is attractive for graphical user interface (GUI) agents because it optimizes verifiable action rewards without a separately learned critic. However, on difficult GUI states, conventional full-response sampling often produces groups with insufficient reward variation, yielding vanishing relative advantages despite substantial generation cost. We introduce SG-GRPO, or \textbf{S}patially \textbf{G}uided \textbf{G}roup-\textbf{R}elative \textbf{P}olicy \textbf{O}ptimization, which exploits target bounding boxes as short, verifiable spatial prefixes. Its core Spatial Prefix Selection mechanism oversamples candidate prefixes, stratifies them by spatial utility, and allocates the full-completion budget to a quality-diverse subset. A complementary Redundancy-Aware Advantage Shaping mechanism penalizes unsuccessful samples that repeatedly occupy the same spatial modes. A spatial prefix interface and data pipeline enable reliable prefix construction and target-region validation. We evaluate SG-GRPO on AndroidControl and GUI-Odyssey, where it achieves the highest exact-match scores among compared methods on AndroidControl-High (79.2\%) and GUI-Odyssey (76.2\%). Ablation studies confirm the complementary contributions of SPS and RAA. Code will be released after publication.

</details>

---

### [[20_Research/Papers/具身智能/MT-RWM_A_Multi-Terrain_Robotic_World_Model_for_Sample-Efficient_Training_of_Quadrupedal_Locomotion_Policies|MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies]]

![[assets/2612.14899_figure.png|800]]

- **arXiv**: [2612.14899](https://arxiv.org/abs/2612.14899)
- **PDF**: https://arxiv.org/pdf/2612.14899
- **详细分析**: [[20_Research/Papers/具身智能/MT-RWM_A_Multi-Terrain_Robotic_World_Model_for_Sample-Efficient_Training_of_Quadrupedal_Locomotion_Policies|MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies]]
- **作者**: Yifan Liu, Fangyi Dai, Shiyuan Wang, Jiacai Wang, Changxin Huang, Yang Cong
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 强化学习
- **相关性评分**: 4.0（加权：具身智能 1.5，强化学习 0.2，世界模型 1，机器人 1.3）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies》归入 具身智能、机器人、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic world models can reduce the physics-simulator interactions and time required to train quadrupedal locomotion policies. However, learning accurate world models across diverse terrains remains challenging because of diverse contact dynamics. Terrain geometry also changes foot contact timing, making abrupt joint-velocity changes at touchdown difficult to predict. To address these challenges, this paper presents the Multi-Terrain Robotic World Model (MT-RWM) and an associated policy training framework. MT-RWM comprises a variational autoencoder-based terrain geometry encoder, the Action-Query-Based Primary World Model (AQPWM), and the World Model Local Corrector (WMLC). AQPWM combines encoded terrain representation with recent state-action history through a causal Transformer encoder and an action-query decoder to predict the next robot state, foot contacts, and terrain latent. WMLC then corrects the initial predicted state to improve consistency with foot contact constraints. We further develop the training framework for proprioceptive locomotion policies by integrating MT-RWM, Proximal Policy Optimization (PPO), and the teacher-student framework. Results show that MT-RWM achieves the lowest prediction error among the evaluated baselines and substantially reduces the physics-simulator interactions required for policy training. In real-world experiments, the resulting policy, trained with only 4 million physics-simulator interactions, achieves better control performance than a PPO baseline trained with 200 million interactions.

</details>

---

### [[20_Research/Papers/大模型/One_More_Step_Makes_a_Difference_Trajectory_Shaping_via_In-Context_Self-Guidance_for_LLM_Reinforcement_Learning|One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning]]

![[assets/2612.14890_figure.png|800]]

- **arXiv**: [2612.14890](https://arxiv.org/abs/2612.14890)
- **PDF**: https://arxiv.org/pdf/2612.14890
- **详细分析**: [[20_Research/Papers/大模型/One_More_Step_Makes_a_Difference_Trajectory_Shaping_via_In-Context_Self-Guidance_for_LLM_Reinforcement_Learning|One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning]]
- **作者**: Dongmin Li, Hao Ma, Weihao Zhang, Jinyuan Feng, Jingjing Huang, Zhiqiang Pu, Tenghai Qiu, Feimo Li, Xiwen Ma
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.2（加权：大模型 0.4，强化学习 0.8）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We propose a simple and effective method. When all rollouts for a prompt fail and receive the same reward, Group Relative Policy Optimization (GRPO) assigns each trajectory zero relative advantage. On selected training trajectories, the policy uses its own drafts to refine its actions, so TRACE needs no teacher or reference solution. GRPO uses the reward from the completed trajectory to train the policy only on the actions it took. In one FrozenLake run, about 25% of prompts yielded only failed trajectories near step 150 under TRACE, compared with 40% under GRPO. Even accounting for the time spent drafting, TRACE scored 9.2 percentage points higher on FrozenLake validation after one hour of training, averaged over five seeds. At evaluation, the agent acts directly in a single pass. Under this protocol, TRACE improved final success rates over GRPO by 12.8 percentage points on FrozenLake, 7.5-12.5 across the four BFCL v4 splits, and 12.5-15.0 across the three $τ^2$-Bench domains.

</details>

---

### [[20_Research/Papers/具身智能/RoboEscape_A_Physical_Escape-Room_Benchmark_for_Diagnosing_Dual-System_VLAs|RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs]]

![[assets/2612.14646_figure.png|800]]

- **arXiv**: [2612.14646](https://arxiv.org/abs/2612.14646)
- **PDF**: https://arxiv.org/pdf/2612.14646
- **详细分析**: [[20_Research/Papers/具身智能/RoboEscape_A_Physical_Escape-Room_Benchmark_for_Diagnosing_Dual-System_VLAs|RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs]]
- **作者**: Sungwoong Kim, Donghoon Kang, Jaemin Lee, Sangjun Park, Minhyeok Oh, Hoseok Lee, Jongmin Park, Taeheon Kim, Youngjae Yu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.4（加权：具身智能 0.6，大模型 0.1，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：EmbodiedBench, EscapeBench, LoTa-Bench, Real2Sim, RoboBench, VLABench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart. We present RoboEscape, a benchmark of chained escape-room puzzles in Isaac Sim in which a mobile manipulator must discover clues and prerequisites and then physically act on them. RoboEscape diagnoses failures in two ways: it replaces the planner (System 2) or the executor (System 1) with a privileged reference at the subgoal handoff, and it reports success along six difficulty axes rated by humans rather than derived from model success. With execution supplied by the reference, the best of eight VLM planners escape one scenario, but none solves more than one of five puzzles in another; learned VLA executors succeed on 43% to 73% of puzzle trials. RoboEscape Dojo (RED), the accompanying platform, drives the simulated and real FFW-SG2 through one LeRobot and ROS 2 interface.

</details>

---

### [[20_Research/Papers/具身智能/SpatialRT_Over_200x_Acceleration_for_Photorealistic_Embodied_Simulation|SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation]]

![[assets/2612.14607_figure.png|800]]

- **arXiv**: [2612.14607](https://arxiv.org/abs/2612.14607)
- **PDF**: https://arxiv.org/pdf/2612.14607
- **详细分析**: [[20_Research/Papers/具身智能/SpatialRT_Over_200x_Acceleration_for_Photorealistic_Embodied_Simulation|SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation]]
- **作者**: Xukun Qin, Pingrui Zhang, Haotian Wang, Xianqiang Gao, Zhongrui You, Junli Liu, Delin Qu, Jiacheng Bao, Haoran Yang, Dong Wang, Zhigang Wang, Bin Zhao
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.9（加权：具身智能 1.8，大模型 0.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation》归入 具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：可见文本中未给出明确实验数字或完整对比表。 可见文本中出现的评测对象/数据集包括：AirSim, GaussGym, RobotAgentBench, SimWorld, SpatialWorld, SpatialWorld-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world. Yet existing simulators lock physics to heavy graphics pipelines, creating a visual concurrency wall: opening photorealistic cameras collapses single-GPU concurrency to ~1,000 worlds and stalls online training on headless compute clusters. We present SpatialRT, a standalone pure-CUDA rendering engine that completely decouples physics from visual rendering, paired with SpatialWorld, a city-scale interactive world connecting streets and airspace to enterable two-story interiors. SpatialRT compiles static geometry and global illumination in seconds into one shared O(1) GPU scene cache, fusing it in CUDA registers by metric depth with dynamic robots, objects, and peer agents stepped by any physics backend. Compatible with Unreal Engine 5, Isaac Lab, RoboLab, and MuJoCo in two lines of Python, SpatialRT unlocks 65,535 concurrent worlds (64x over workstation peaks) at 1.01M FPS (208x-2,466x over complex-scene simulators) across datacenter and desktop GPUs. SpatialWorld unites 17,288 indoor venues, 50,202 automatic doors, and 2.07M+ graspable objects with Matterport3D, InternScenes, OpenFlyV2, and SpatialWorld-Bench. Across multi-GPU clusters, SpatialRT delivers 342x-1,427x photorealistic simulation acceleration (378x on 48 GPUs; 397.7x on 1.1B OpenFlyV2 VLA rollouts), speeds up online RL and interactive imitation by 41.3x-140.9x, and enables co-resident 6B world-action model post-training on headless 80 GiB GPUs (5.6x render, 3.3x coupled speedup) with zero-shot transfer to live Unreal Engine 5.8.2.See the code and project page: https://github.com/xkqin/SpatialRT

</details>

---

### [[20_Research/Papers/具身智能/Hybrid_Episodic-Recurrent_Memory-Augmented_Vision-Language-Action_Models_for_Long-Horizon_Manipulation|Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation]]

![[assets/2612.14495_figure.png|800]]

- **arXiv**: [2612.14495](https://arxiv.org/abs/2612.14495)
- **PDF**: https://arxiv.org/pdf/2612.14495
- **详细分析**: [[20_Research/Papers/具身智能/Hybrid_Episodic-Recurrent_Memory-Augmented_Vision-Language-Action_Models_for_Long-Horizon_Manipulation|Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation]]
- **作者**: Jiacong Zhou, Jiaxu Miao, Yourun Lin, Tian Xu, Xiaoxing You, Jun Yu
- **cs 子类**: cs.AI, cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.8，机器人 0.2）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：HERM-VLA, MemoryVLA, OpenVLA, RMBench, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon embodied manipulation. Existing memory-augmented VLAs typically rely on short temporal windows, recurrent memory, or keyframe-based visual memories. These approaches either emphasize recent context, compress away long-range information, or commit to keyframes before later decisions reveal what is needed, making it difficult to jointly maintain temporal continuity and preserve task-relevant evidence over long horizons. To address these limitations, we propose \textbf{HERM-VLA}, a Hybrid Episodic-Recurrent Memory Vision-Language-Action model that pairs a compact working state with fine-grained episodic memory accessed through query-dependent retrieval. The \textbf{Recurrent Working Memory} summarizes task progress in a small latent state updated at every decision, while the \textbf{Episodic Evidence Memory} stores backbone visual representations of past camera views. The backbone accesses this memory through hybrid memory attention in several layers, where each attention query attends to the current context together with a fixed number of the most relevant stored views. This hybrid design allows HERM-VLA to maintain temporal continuity and retrieve task-relevant evidence on demand, while keeping the token-level attention cost constant as the history grows. Extensive experiments on RMBench show that HERM-VLA surpasses the strongest prior method by 15.8 points in average success rate, demonstrating its effectiveness.

</details>

---

### [[20_Research/Papers/具身智能/Hierarchical_Central_Pattern_Generators_for_Zero-Shot_Multi-Task_Transfer_of_Evolved_Morphologies_and_Controllers|Hierarchical Central Pattern Generators for Zero-Shot Multi-Task Transfer of Evolved Morphologies and Controllers]]

![[assets/2612.14470_figure.png|800]]

- **arXiv**: [2612.14470](https://arxiv.org/abs/2612.14470)
- **PDF**: https://arxiv.org/pdf/2612.14470
- **详细分析**: [[20_Research/Papers/具身智能/Hierarchical_Central_Pattern_Generators_for_Zero-Shot_Multi-Task_Transfer_of_Evolved_Morphologies_and_Controllers|Hierarchical Central Pattern Generators for Zero-Shot Multi-Task Transfer of Evolved Morphologies and Controllers]]
- **作者**: Kevin Godin-Dubois, Anna V. Kononova, Anil Yaman
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《Hierarchical Central Pattern Generators for Zero-Shot Multi-Task Transfer of Evolved Morphologies and Controllers》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：结果验证了方案可行性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The co-design of morphologies and controllers is a computationally costly problem which, in Evolutionary Robotics, usually leads to single-task optimisation, typically forward locomotion, with little possibility of generalisation. In this work, we build a general-purpose architecture, based on Central Pattern Generators (CPG), enabling robots with symmetrical morphology to complete a collection of more complex tasks, ranging from following paths to carrying objects. Our three-layer architecture uses a low-level CPG for direct actuation, modulated by an $αβ$-CPG that receives rotational and velocity commands from a high-level policy (task-specific, robot-agnostic). This zero-shot transfer capacity is tested on different combinations of morphological and behavioural features, for evolved morphologies, as well as a two prominent morphologies from the literature (Gymnasium ant and Unitree Go1). Results demonstrate the robustness of the approach and its applicability to a wide range of robots with stable posture and bilateral symmetry. Furthermore, by relying on an open-loop controller, this approach may help mitigate the reality gap caused by low-accuracy actuators, thereby facilitating the transfer of evolved controllers to the real world. By combining an $αβ$-CPG and a simple camera pipeline, a modular robot was able to engage in an interactive ball-passing game with a human participant, a first in real-world Evolutionary Robotics. Summary video is available at https://youtu.be/Ms0vFOrgaI0.

</details>

---

### [[20_Research/Papers/具身智能/EXSM_A_Compiled_Physical_Self-Model_Framework_for_Embodied_Foundation_Models|EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models]]

![[assets/2612.14455_figure.png|800]]

- **arXiv**: [2612.14455](https://arxiv.org/abs/2612.14455)
- **PDF**: https://arxiv.org/pdf/2612.14455
- **详细分析**: [[20_Research/Papers/具身智能/EXSM_A_Compiled_Physical_Self-Model_Framework_for_Embodied_Foundation_Models|EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models]]
- **作者**: Qibin Gu, Yunfeng Yan
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：X-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalist robot policies (VLAs and world-action models, WAMs) achieve broad semantic generalization yet rely on limited embodiment interfaces, such as per-robot indices, static URDF embeddings, or black-box adapters, that relearn mechanics from scratch, lose observability under stiff control, and conflate body changes with external forces. We present EXSM (Extended Self-Model), the first compiled physical self-model framework for embodied foundation models. EXSM compiles a typed, executable self-model from a robot's URDF, physical law library, and controller configuration, updates it online via joint body-world inference, and replaces both sides of a frozen host interface without target-robot retraining. Every quantity carries SI dimensions, uncertainty, provenance, and explicit power-port ownership (self, coupled, world) in under 0.21 ms/step. Across six frozen VLAs and WAMs (0.9B-7.67B) on held-out arms, EXSM cuts RMSE $4.0\times$--$5.4\times$ over EmbodiX, beats SplitAdapter, MIE, and 50-shot LoRA, and keeps zero wrong-body writes. Its 6.4M generative flow matches oracle servo calibration within 0.003 mm and outperforms physics under mismatch, while Go2, Crazyflie 2, and Allegro closed-loop runs verify floating-base generality.

</details>

---

### [[20_Research/Papers/强化学习/NablaEngine_Efficient_Differentiable_Simulation_with_Exact_Gradients_of_Convex_Soft-Contact_Dynamics_for_Robotics|NablaEngine: Efficient Differentiable Simulation with Exact Gradients of Convex Soft-Contact Dynamics for Robotics]]

![[assets/2612.14423_first_page.png|800]]

- **arXiv**: [2612.14423](https://arxiv.org/abs/2612.14423)
- **PDF**: https://arxiv.org/pdf/2612.14423
- **详细分析**: [[20_Research/Papers/强化学习/NablaEngine_Efficient_Differentiable_Simulation_with_Exact_Gradients_of_Convex_Soft-Contact_Dynamics_for_Robotics|NablaEngine: Efficient Differentiable Simulation with Exact Gradients of Convex Soft-Contact Dynamics for Robotics]]
- **作者**: Weyl Lu, Shaoxiong Yao, Gao Zhu, Weijie Lai, Yubei Chen
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.9（加权：具身智能 0.6，机器人 1.3）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《NablaEngine: Efficient Differentiable Simulation with Exact Gradients of Convex Soft-Contact Dynamics for Robotics》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Differentiable simulation promises to make robot learning, planning and system identification more efficient by optimizing directly through dynamics. In practice, contact gradients can be expensive to compute, computed for a different contact model than the one used for simulation, uninformative before contact, and difficult to use through stiff dynamics or contact transitions. These challenges have motivated smoothed models and sampling-based methods. We introduce NablaEngine, a GPU physics engine for MuJoCo's convex soft-contact dynamics. We combine implicit differentiation of the converged contact solve with bitwise replay of collision geometry, a one-warp-per-world forward pass, and a single kernel that runs the adjoint of a whole control step. The exact backward pass differentiates the forward dynamics with respect to states, controls and physical parameters, and supported MuJoCo models run unchanged. On a humanoid benchmark, forward simulation is about five times as fast as MuJoCo Warp on the same GPU at matched batch sizes up to 4,096 worlds, and the backward pass takes less time than one forward step. Across the tested contact regimes, the dynamics closely match float64 MuJoCo and the gradients agree with float64 finite differences. These gradients enable planning through frictional contact (90% success on cube carrying within 0.6 s of optimization; 17% lower in-hand reorientation error than the best sampling planner by refining its plans with the gradient), fast training of humanoid tracking and in-hand reorientation policies (whole-body tracking in under 6 minutes on one GPU), trajectory correction through contact (a humanoid onto a 0.86 m platform in 16 of 18 trials, versus none for the policy alone), and accurate system identification (40 humanoid parameters to 0.16% error in 8 s).

</details>

---

### [[20_Research/Papers/具身智能/Large_Language_Models_Can_Edit_Robot_Policies_in_Weight_Space|Large Language Models Can Edit Robot Policies in Weight Space]]

![[assets/2612.14417_figure.png|800]]

- **arXiv**: [2612.14417](https://arxiv.org/abs/2612.14417)
- **PDF**: https://arxiv.org/pdf/2612.14417
- **详细分析**: [[20_Research/Papers/具身智能/Large_Language_Models_Can_Edit_Robot_Policies_in_Weight_Space|Large Language Models Can Edit Robot Policies in Weight Space]]
- **作者**: Sungmin Cho, Jangwon Kim, Soohee Han
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.9（加权：具身智能 0.6，大模型 0.2，机器人 1.1）
- **关联关键词**: LLM, Robotics, RL

#### 研究背景与动机

《Large Language Models Can Edit Robot Policies in Weight Space》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent studies show that large language models can directly edit neural network weights without backpropagation. However, this capability remains largely unexplored in robot control, where policies must operate through continuous physical interaction. Here, we introduce EDIT (Editing Deployed Policies at Inference Time), a framework in which a large language model directly modifies the weights of a deployed locomotion policy without retraining. EDIT builds on the dual-system architecture common in robot foundation models, which pairs high-level reasoning (System 2) with low-level control (System 1). Whereas System 1 typically remains fixed after deployment, EDIT enables System 2 to modify its weights in response to changes in physical conditions or task requirements. We evaluate EDIT on simulated locomotion tasks and show that it can produce behaviors never learned during training and restore locomotion degraded by sensor or actuator faults. In fault recovery, System 2 receives no information about the type of fault and instead infers the necessary modifications from the policy weights and interaction data. EDIT restores locomotion in 30 of 32 fault cases without interrupting the robot's operation. The median recovery time including language model inference is 36 seconds. In contrast, gradient-based fine-tuning performed under the same conditions succeeds in at most two cases. We believe these findings offer a promising avenue for robots to autonomously generate policies for new behaviors and adapt to changing physical conditions without human intervention.

</details>

---

### [[20_Research/Papers/具身智能/RoboMemo_Semantic-Guided_Online_Memory_for_Long-Horizon_Vision-Language-Action_Policies|RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies]]

![[assets/2612.14388_figure.png|800]]

- **arXiv**: [2612.14388](https://arxiv.org/abs/2612.14388)
- **PDF**: https://arxiv.org/pdf/2612.14388
- **详细分析**: [[20_Research/Papers/具身智能/RoboMemo_Semantic-Guided_Online_Memory_for_Long-Horizon_Vision-Language-Action_Policies|RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies]]
- **作者**: Shulin Tian, Shoukang Hu, Heecheol Kim, Seongheon Park, Yukang Cao, Namiko Saito, Hongyuan Zhu, Yasuyuki Matsushita, Ziwei Liu
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.8，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：ChainBench, CoT-VLA, DiffusionVLA, EventVLA, InstructVLA, Long-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-horizon manipulation is inherently non-Markovian, as successful execution depends on task-relevant events that are no longer observable in the current input. While memory-augmented policies retain past experience, most actions merely move the robot, and only the few that cause a task-relevant change warrant a memory update. Effectively maintaining and utilizing semantic-guided online memory raises two coupled challenges: identifying when the observation stream provides sufficient evidence to record such a change, and how the retained history can be turned into actionable context for subsequent execution. We introduce RoboMemo, a semantic-guided online memory framework that couples memory maintenance with policy execution. For memory maintenance, a lightweight Status Head uses the current and preceding action chunks to anticipate when evidence of a task-relevant change is likely to emerge, while an execution controller localizes the corresponding evidence window as execution unfolds. A frozen multimodal writer then determines what semantic change is supported by the collected evidence and adds, revises, or removes memory terms accordingly. For memory utilization, the retained memory and localized visual evidence are jointly reasoned over to derive a short-horizon subgoal and a task-relevant visual keyframe that condition the vision-language-action (VLA) policy for subsequent execution. RoboMemo achieves 60.13% average success over the 16 RoboMME tasks and 42.5% over four real-robot tasks, outperforming the strongest baselines at 56.83% and 35.0%. With the same architecture and memory pipeline, it also surpasses the methods proposed with RMBench and RoboMemArena, reaching 76.2% and 43.5% task success.

</details>

---

### [[20_Research/Papers/大模型/GMM-RAG_A_Cross-Modal_Retrieval-Augmented_Generation_Framework_via_Graph_Enhancement_and_Unified_Multimodal_Embedding|GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding]]

![[assets/2612.14382_figure.png|800]]

- **arXiv**: [2612.14382](https://arxiv.org/abs/2612.14382)
- **PDF**: https://arxiv.org/pdf/2612.14382
- **详细分析**: [[20_Research/Papers/大模型/GMM-RAG_A_Cross-Modal_Retrieval-Augmented_Generation_Framework_via_Graph_Enhancement_and_Unified_Multimodal_Embedding|GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding]]
- **作者**: Jie Wang, Honghua Huang, Xi Ge, Jianhui Su, Wen Liu, Shiguo Lian
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.2（加权：大模型 1.2）
- **关联关键词**: Multimodal

#### 研究背景与动机

《GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：E-VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Retrieval-Augmented Generation (RAG) has emerged as a powerful paradigm for enhancing the factual accuracy and interpretability of Large Language Models (LLMs). However, existing RAG frameworks predominantly focus on unimodal (text-only) retrieval, failing to fully exploit the implicit and relational features of multimodal data. To address this limitation, we propose GM-RAG, a novel Cross-Modal Retrieval-Augmented Generation Framework with Knowledge Graph Enhancement and Unified Multimodal Embedding. Within this framework, a novel Unified Multimodal Embedding module is introduced, which leverages state-of-the-art open-source multimodal embedding models to seamlessly map diverse modalities - including text, images, and videos - into a shared, high-dimensional semantic space. This unified representation effectively bridges the cross-modal semantic gap, enabling direct and precise similarity calculations between heterogeneous data types. Furthermore, we incorporate a graph enhancement mechanism to enrich the retrieved contexts with structured relational information, thereby significantly improving the model's reasoning capabilities. Extensive experiments demonstrate that our framework achieves superior performance compared to existing methods. The studies confirm the effectiveness of both the unified embedding strategy and the graph-enhanced retrieval. This work provides a robust and efficient MultiModal-RAG solution for next-generation multimodal AI systems.

</details>

---

### [[20_Research/Papers/具身智能/Dataset_as_Policy_Generalizing_Dexterity_through_Agentic_Composition|Dataset as Policy: Generalizing Dexterity through Agentic Composition]]

![[assets/2612.14378_first_page.png|800]]

- **arXiv**: [2612.14378](https://arxiv.org/abs/2612.14378)
- **PDF**: https://arxiv.org/pdf/2612.14378
- **详细分析**: [[20_Research/Papers/具身智能/Dataset_as_Policy_Generalizing_Dexterity_through_Agentic_Composition|Dataset as Policy: Generalizing Dexterity through Agentic Composition]]
- **作者**: Jingliang Li, Daoyuan Zhu, Jindou Jia, Jiahua Dong, Tuo An, Yuxuan Hu, Yuman Gao, Jianfei Yang
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.9，大模型 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Dataset as Policy: Generalizing Dexterity through Agentic Composition》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training. Coding agents built on large language models follow new instructions without robot data, yet they struggle to produce the contact-rich finger motion that dexterous manipulation requires. We present Dataset as Policy (DaP), in which a coding agent adapts and composes contact motions from human demonstrations into programs for new tasks. We segment a public 300-hour teleoperation dataset of two 22-DoF tactile hands at changes in hand-object contact into contact snippets, short segments in which a hand grasps, manipulates, or releases an object. Snippets with compatible hand states are linked into a graph, so that motions from different demonstrations can be composed. Given a new instruction, the agent plans a path on this graph, fits each snippet to the object with stereo vision and fingertip touch, and writes the motions that no snippet covers. On a real robot, DaP unscrews the caps of three unseen bottles, picks and places under flashing colored light, and completes an eight-stage task absent from the dataset, without policy training or new demonstrations. Over these tasks, it succeeds in 80% of trials, against 18% for a coding agent without contact snippets and 0% for a VLA model fine-tuned on the same dataset. DaP also turns verified runs into demonstrations that teach a VLA model a new task, which the model then performs faster than DaP.

</details>

---

### [[20_Research/Papers/具身智能/RayWrist_Geometry-Guided_Wrist-Token_Completion_for_Frozen_Vision-Language-Action_Models|RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models]]

![[assets/2612.14342_figure.png|800]]

- **arXiv**: [2612.14342](https://arxiv.org/abs/2612.14342)
- **PDF**: https://arxiv.org/pdf/2612.14342
- **详细分析**: [[20_Research/Papers/具身智能/RayWrist_Geometry-Guided_Wrist-Token_Completion_for_Frozen_Vision-Language-Action_Models|RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models]]
- **作者**: Seunghun Baek, Minjae Lee, Won Hwa Kim
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用 Transformer/基础模型结构；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：FoveaVLA, OpenVLA, Real-World, WristWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Pretrained vision-language-action models (VLAs) heavily rely on wrist views that may be unavailable at deployment. We introduce RayWrist, a learned adapter that completes missing wrist features while keeping the pretrained visual encoder and policy frozen. Robot-camera geometry selects a tool-centered crop to expose local interaction cues and organizes its features in a tool-frame grid. A learned readout aggregates spatial evidence along wrist-camera rays to complete the policy's native wrist tokens. Deployment uses retained RGB observations, robot state, and camera calibration, without depth sensing or additional cameras. Since pretrained weights stay unchanged, the same policy can handle both full-view and missing-wrist settings by enabling adapters only as needed. With full-view conditioning alignment during adapter training, RayWrist exceeds native fine-tuning on LIBERO without wrist RGB by 7.7pp and 5.15pp for $π_{0.5}$ and GR00T N1.7, respectively. Experiments on RoboTwin 2.0 and a bimanual real robot further demonstrate effective adaptation to wrist-view loss. Beyond adaptation, jointly training RayWrist with the policy also improves head-camera-only learning on RoboCasa.

</details>

---

### [[20_Research/Papers/强化学习/SpireNet_Search-Free_Reinforcement_Learning_across_Six_Characters_in_Slay_the_Spire_2|SpireNet: Search-Free Reinforcement Learning across Six Characters in Slay the Spire 2]]

![[assets/2612.14299_first_page.png|800]]

- **arXiv**: [2612.14299](https://arxiv.org/abs/2612.14299)
- **PDF**: https://arxiv.org/pdf/2612.14299
- **详细分析**: [[20_Research/Papers/强化学习/SpireNet_Search-Free_Reinforcement_Learning_across_Six_Characters_in_Slay_the_Spire_2|SpireNet: Search-Free Reinforcement Learning across Six Characters in Slay the Spire 2]]
- **作者**: Haobo Huang
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.22（加权：大模型 0.1，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《SpireNet: Search-Free Reinforcement Learning across Six Characters in Slay the Spire 2》归入 强化学习、世界模型、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用 Transformer/基础模型结构；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：SpireNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A deck-building agent selects cards long before it knows which enemies and rewards it will encounter. We describe SpireNet, a family of six character-specific policies trained by asynchronous reinforcement learning and deployed greedily in the original game engine. On build 0.114.0, six public checkpoints won 5,510 of 6,000 ordinary solo Ascension-10 games on standard development panels. Each character played 1,000 runs. Because several characters share seeds, the panels contain 2,400 distinct seed strings. A bootstrap preserving that overlap gives a 95% interval of 91.07-92.58% around the 91.83% equal-character win rate. The endpoints also reveal a gap between practicing and acquiring a strategy. A Silent specialist gained 6.8 percentage points (pp) when given a Shiv deck in combat and 0.9 pp over its parent from natural starts. With the released Silent weights frozen, moderate external steering raised the share of end decks meeting a Shiv criterion from 0.65% to 33.25%. The paired win-rate change was +0.60 pp, with a 95% interval spanning zero. For Defect, small-model continuation won more games at a fixed compute deadline. In a separate equal-update comparison, direct expansion outperformed a distilled initialization. We document the policies' ancestry, trace one recorded decision from an offered card to its later use, and provide programmatic checks of the checkpoints, outcomes, and paired comparisons.

</details>

---

### [[20_Research/Papers/强化学习/TACT_Tactile_Adaptive_Control_by_Tuning_Generative_Noise_for_Dexterous_Hands|TACT: Tactile Adaptive Control by Tuning Generative Noise for Dexterous Hands]]

![[assets/2612.14276_figure.png|800]]

- **arXiv**: [2612.14276](https://arxiv.org/abs/2612.14276)
- **PDF**: https://arxiv.org/pdf/2612.14276
- **详细分析**: [[20_Research/Papers/强化学习/TACT_Tactile_Adaptive_Control_by_Tuning_Generative_Noise_for_Dexterous_Hands|TACT: Tactile Adaptive Control by Tuning Generative Noise for Dexterous Hands]]
- **作者**: Jingliang Li, Jindou Jia, Yuman Gao, Jiahua Dong, Yuxuan Hu, Tuo An, Jinpeng Liu, Daoyuan Zhu, Bofan Lyu, Jiayi Li, Jianfei Yang
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.8（加权：具身智能 1.5，机器人 0.3）
- **关联关键词**: EmbodiedAI, RL

#### 研究背景与动机

《TACT: Tactile Adaptive Control by Tuning Generative Noise for Dexterous Hands》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Dexterous hands could let robots handle everyday objects as humans do. Toward this goal, flow-matching policies are increasingly used to imitate dexterous skills from diverse demonstrations. However, when the load, friction, or fragility of an object changes beyond the demonstrations, even policies with tactile input often fail to adapt their grip force, since imitation alone cannot handle such changes. This paper introduces TACT, which adaptively controls the grip force of a flow-matching policy by tuning its initial noise. During training, each demonstration is paired with an initial noise whose component along a fixed force axis increases with its grip force. For an optimally trained policy, we prove that each value of this component commands a fixed quantile of the demonstrated grip forces, so moving the noise along this axis changes how firmly the hand grasps. During execution, TACT moves the noise along this axis toward the grip force that the load requires, in a closed loop with fingertip tactile feedback. With further real-time chunk interpolation, each correction takes effect within the current action chunk, so sudden load changes need not wait for the next policy inference. In simulation, on four tasks with unknown load, friction, and fragility, TACT keeps a stable grasp in 85.7% of episodes, against 57.3% to 73.0% for the same architecture trained with prevalent flow matching, tactile input, or a force condition. On a real hand, it succeeds in 81.3% of 80 trials across two tasks with unknown loads, against at most 51.3% for the baselines.

</details>

---

### [[20_Research/Papers/强化学习/SoLO_Single-lookahead_Latent_Humanoid_cOntroller_for_Robust_Trajectory_Tracking|SoLO: Single-lookahead Latent Humanoid cOntroller for Robust Trajectory Tracking]]

![[assets/2612.14127_figure.png|800]]

- **arXiv**: [2612.14127](https://arxiv.org/abs/2612.14127)
- **PDF**: https://arxiv.org/pdf/2612.14127
- **详细分析**: [[20_Research/Papers/强化学习/SoLO_Single-lookahead_Latent_Humanoid_cOntroller_for_Robust_Trajectory_Tracking|SoLO: Single-lookahead Latent Humanoid cOntroller for Robust Trajectory Tracking]]
- **作者**: Yuhao Chen, Yifeng Xu
- **cs 子类**: cs.AI, cs.GR, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: RL

#### 研究背景与动机

《SoLO: Single-lookahead Latent Humanoid cOntroller for Robust Trajectory Tracking》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent advances in latent humanoid control have enabled high-level skills such as playing tennis and soccer, yet trajectory tracking, reproducing a target path at a commanded speed, remains underexplored for latent policies. Existing interfaces either command explicit speeds, which leave the path unspecified and yield jerky corrective motion, or prescribe dense windows of timed waypoints, which over-specify future motion and produce sliding gaits that break down in sharp, high-speed turns. We propose SoLO, a mid-level controller over a frozen latent skill prior whose entire command is a single lookahead target: one position state expressed relative to the humanoid. How to accelerate, turn, and recover is learned by the policy rather than specified by the planner, and because farther targets induce faster motion, a calibrated polynomial mapping from commanded speed to lookahead distance turns the same controller into a speed tracker without retraining. Robustness is injected through training rather than through a richer command: sparse goal-reaching rewards and reference-state initialization over a motion library expose the policy to severely mismatched initial states and goals, which it learns to resolve through smooth, natural transitions. On a 50-course benchmark across commanded speeds of 2-5 m/s, SoLO achieves a mean CTE of 0.20 m and a 90.6% completion rate, compared with 0.46 m and 78.9% for the dense-window PACER baseline; on 1,300 real basketball-player trajectories, it reproduces 96% within a 1 m corridor across speeds from 0.5 to 7 m/s, while baselines degrade sharply at speed. Ablations confirm that over-specification hurts: enlarging the observation to a ten-waypoint window substantially degrades performance, and replacing the sparse reward with dense Gaussian shaping degrades high-speed path following, indicating that simplicity itself is what makes the interface robust.

</details>

---

### [[20_Research/Papers/大模型/The_Agent_Runs_in_Ring_3_An_Operating_System_Kernel_for_LLM_Agents_(AaOS)|The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS)]]

![[assets/2612.14107_first_page.png|800]]

- **arXiv**: [2612.14107](https://arxiv.org/abs/2612.14107)
- **PDF**: https://arxiv.org/pdf/2612.14107
- **详细分析**: [[20_Research/Papers/大模型/The_Agent_Runs_in_Ring_3_An_Operating_System_Kernel_for_LLM_Agents_(AaOS)|The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS)]]
- **作者**: Aichun Huang, Xiang Li, Kaiwen Shen, Haixin Duan, Zheli Liu
- **cs 子类**: cs.AI, cs.CR
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.2（加权：大模型 1.2）
- **关联关键词**: LLM, Agent, Systems

#### 研究背景与动机

《The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS)》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

LLM agents write files, run shells, and send requests with their user's authority, yet follow instructions that attackers can plant in web pages, tool descriptions, and files. Today's defenses live inside the agent, policing its text or individual tools, so the agent can influence them, a shell bypasses them, and nothing recalls an effect once it leaves the machine. Operating systems solved this problem for untrusted programs with a reference monitor outside the program; agents need one too. We present AaOS, to our knowledge the first operating-system kernel that runs an LLM agent as an untrusted program. Unlike existing agents, which trust their own runtime, AaOS places the agent in ring 3 beneath a root daemon that decides every effect by deterministic rules, never by model-written text. Four designs realize it: (i) process-level mediation, which confines typed tools, shells, and child processes to one kernel-controlled boundary; (ii) transactions that classify effects by whether the world can undo them and hold irreversible ones in an outbox until commit; (iii) capabilities that only shrink under delegation; and (iv) a taint gate and a hash-chained log written before every effect. We implement AaOS on unmodified Linux, prove five invariants of its model, check them with Alloy and TLA+, and fuzz the running kernel against them. We evaluate it on ten attacks across five models from three families, the widely used AgentDojo benchmark, and everyday tasks. Under AaOS, not one of the attacks succeeds on any model, while an unprotected agent with the same model and prompts carries out 25 of 50 and the production agent Claude Code 14 of 30; even Claude Code's strict sandbox lets an irreversible request out mid-task, and a perfect snapshot would still leave 9 of 15 executed attacks standing.

</details>

---

### [[20_Research/Papers/世界模型/GAIT_Verifying_AI_Agents'_Conduct_Against_Their_Declared_Intent_with_Goal-Conditioned_World_Models_and_Anytime-Valid_Tests|GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests]]

![[assets/2612.14080_figure.png|800]]

- **arXiv**: [2612.14080](https://arxiv.org/abs/2612.14080)
- **PDF**: https://arxiv.org/pdf/2612.14080
- **详细分析**: [[20_Research/Papers/世界模型/GAIT_Verifying_AI_Agents'_Conduct_Against_Their_Declared_Intent_with_Goal-Conditioned_World_Models_and_Anytime-Valid_Tests|GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests]]
- **作者**: Daniele Comi
- **cs 子类**: cs.AI, cs.CR, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型, 强化学习
- **相关性评分**: 1.62（加权：大模型 0.5，强化学习 0.16，世界模型 0.96）
- **关联关键词**: Agent, WorldModel

#### 研究背景与动机

《GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests》归入 世界模型、大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

AI agents act under a declaration: a task, a mandate, or an objective announced to another agent. Prompt injection, a compromised tool or a misaligned model can make an agent pursue something else while every individual action remains permitted. We present GAIT, which tests a declaration against conduct. A goal-conditioned world model, trained self-supervised on honest traffic in a joint-embedding predictive architecture, gives a predictive density for the agent's next move under any objective. The same model scores each move under every objective the declaration allows and, by inverse planning, under candidate alternatives; their likelihood ratio accumulates in an anytime-valid e-process, so the false-alarm probability is bounded over the whole session by Ville's inequality. Undeclared private preferences are profiled under the null, so concealment cannot register as deception. When evidence crosses the threshold the next action is blocked and the incident names the objective that best explains the conduct. On simulated tool-using agents GAIT keeps false alarms at 0.3% while catching 71% of misuse carried out through permitted calls, 100% of unrequested changes and 94% of misuse on unseen task types, where task-specific detectors miss it or exceed their budget; such detectors win in-distribution, and mid-session hijacks remain the weakest case (43%). In simulated negotiation GAIT comes within 1.4 points of a supervised classifier trained on labelled lies, without seeing any, and generalises to unseen lie types. Code, models and benchmarks are released.

</details>

---

### [[20_Research/Papers/具身智能/RobotDLSS_Sim-to-Real_Rendering_from_Reference_Images|RobotDLSS: Sim-to-Real Rendering from Reference Images]]

![[assets/2612.14021_figure.png|800]]

- **arXiv**: [2612.14021](https://arxiv.org/abs/2612.14021)
- **PDF**: https://arxiv.org/pdf/2612.14021
- **详细分析**: [[20_Research/Papers/具身智能/RobotDLSS_Sim-to-Real_Rendering_from_Reference_Images|RobotDLSS: Sim-to-Real Rendering from Reference Images]]
- **作者**: Xinyu Zhang, Tobias Jülg, Naman Shah, Max Argus, Jason Lee, Winson Han, Sumeet Batra, Rohun Tripathi, Jiafei Duan, Dieter Fox
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.5（加权：具身智能 1.8，机器人 0.7）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《RobotDLSS: Sim-to-Real Rendering from Reference Images》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：UNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Simulation is fundamental to scaling robot learning, yet images rendered in simulation differ significantly from real images. This visual sim-to-real gap limits the use of simulated data. No standardized sim-to-real rendering technique yet exists for robotics. Existing methods generalize poorly beyond specific scenarios, have weak geometric consistency, and lack flexibility across robotics applications. We present RobotDLSS, a one-step diffusion renderer inspired by DLSS for video games. Given simulated images and a few reference real images of target scenes and objects, RobotDLSS synthesizes photorealistic, pixel-aligned video frames grounded in the references. RobotDLSS outperforms existing image-editing, video-generation, and neural-rendering methods on image quality for static and moving cameras over diverse robots, while running at 14.5 FPS on a single H100. We demonstrate two robotics applications: (i) RobotDLSS generates realistic training data. We train diffusion policy, $π_{0.5}$ and MolmoBot entirely on simulated data. They generalize to real-robot manipulation tasks and improve significantly over ray-tracing with texture-swap augmentation. (ii) RobotDLSS enables accurate evaluation of real robot policies in simulation, outperforming hand-tuned visual matching in SIMPLER. Code and models: https://allenai.github.io/RobotDLSS

</details>

---

### [[20_Research/Papers/具身智能/CaP-Safe_Benchmarking_Adversarial_Robustness_of_Agent-Generated_Robot_Programs|CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs]]

![[assets/2612.13899_figure.png|800]]

- **arXiv**: [2612.13899](https://arxiv.org/abs/2612.13899)
- **PDF**: https://arxiv.org/pdf/2612.13899
- **详细分析**: [[20_Research/Papers/具身智能/CaP-Safe_Benchmarking_Adversarial_Robustness_of_Agent-Generated_Robot_Programs|CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs]]
- **作者**: Zijian Zhang, Zhen Zeng, Zhongshu Gu, Sandeep Pisharody
- **cs 子类**: cs.AI, cs.CR, cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.4（加权：具身智能 0.6，大模型 0.5，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Coding agents can now program robots by iteratively developing code in simulation and delivering a standalone program that runs without the agent in the loop. However, this emerging programming paradigm introduces a new security risk: attacks against a temporary software-development agent can produce persistent, safety-critical defects in autonomous physical systems, even when the generated programs complete their assigned tasks. Such defects can arise from tampered information encountered during development. Alternatively, discrepancies between development and adversarial deployment environments can also invalidate program assumptions, leading to unsafe robotic behavior. Existing works evaluate task completion, robotic model safety, or coding-agent security in software environments. However, they overlook how attacks during program development or physical deployment compromise the safety of autonomously executed robot programs. We present CaP-Safe, an adversarial robustness benchmark with 11 manipulation tasks in Isaac Sim, each pairing a task objective with a physical safety-protected property grounded in ISO-12100. Each task is evaluated: under no attack, under the development attack (on textual context or simulated scene), and under the deployment attack (on its environment). Across eight agentic models from three providers, the mean safety score falls by 28% under development attacks and 32% under deployment attacks. We further find that attacked programs rarely carry their defects to a new embodiment, but pass them to a VLA policy through the training data they generate. Our findings demonstrate that task success does not guarantee physical safety, highlighting the need to evaluate robot safety throughout the development-to-deployment pipeline.

</details>

---

### [[20_Research/Papers/具身智能/Hy-Embodied-Apexio-1.0_Always-On_Perceptual_Embodied_X-agent_for_Interactive_Operations|Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations]]

![[assets/2612.13810_figure.png|800]]

- **arXiv**: [2612.13810](https://arxiv.org/abs/2612.13810)
- **PDF**: https://arxiv.org/pdf/2612.13810
- **详细分析**: [[20_Research/Papers/具身智能/Hy-Embodied-Apexio-1.0_Always-On_Perceptual_Embodied_X-agent_for_Interactive_Operations|Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations]]
- **作者**: Weijie Zhou, Yuyang Zhang, Zibo Zhang, Chengwei Zhu, Yufei Huang, Zeyu Huang, Yuchun Guo, Haitao Lin, Minghui Wang, Yubo Dong, Kaixuan Wang, Xingyu Zhou...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.6（加权：具身智能 1.8，大模型 0.3，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan. This requires an uninterrupted perception-action loop balancing cognitive capability, responsiveness, and compute cost, avoiding per-step deliberation and fixed schedules that waste idle calls or miss critical events. We present Hy-Embodied-Apexio-1.0, a stratified embodied architecture decoupling an on-demand cognition tier from an always-on perception-action (PerAction) core via top-down delegation and bottom-up escalation. Cognition-Sys2 handles deliberative planning for complex tasks and escalated events, while Cognition-Sys1 grounds routine requests and subgoals in the current scene as goal tokens cached outside the control loop. PerAction unifies three experts in a latent Mixture-of-Transformers (MoT) backbone: a goal-blind Perception Expert, a goal-conditioned Action Expert for control and progress estimation, and an action-conditioned, goal-isolated Prediction Expert forecasting physical consequences during execution and standby. Prediction discrepancies or subgoal completion wake cognition on demand to reassess and re-plan. We pre-train this model family on up to 30.6k effective hours of cross-embodiment robot and human data. In continuous real-world operation, it matches periodic polling at 95% success while cutting Cognition-Sys2's input-token rate by 74%, and detects every scene event with only 5% empty-scene standby wake-ups. Out-of-loop goal caching keeps action latency at 7.8-28.1 ms across scales, faster than all compared VLAs and WAMs. On RoboTwin 2.0, with Cognition-Sys2 guidance, our flagship model reaches 79.4% average success (71.3% Clean-to-Random) at low latency, leading all compared baselines; in real-robot manipulation, it surpasses $π_{0.5}$ by 16.6 percentage points (83.3% vs. 66.7%).

</details>

---

### [[20_Research/Papers/世界模型/Can_AI_Agents_Repair_Patient_World_Models|Can AI Agents Repair Patient World Models?]]

![[assets/2612.13763_first_page.png|800]]

- **arXiv**: [2612.13763](https://arxiv.org/abs/2612.13763)
- **PDF**: https://arxiv.org/pdf/2612.13763
- **详细分析**: [[20_Research/Papers/世界模型/Can_AI_Agents_Repair_Patient_World_Models|Can AI Agents Repair Patient World Models?]]
- **作者**: Xinye Yang, Yuli Wang, Harrison Bai
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型, 强化学习
- **相关性评分**: 1.52（加权：大模型 0.4，强化学习 0.16，世界模型 0.96）
- **关联关键词**: Agent, WorldModel

#### 研究背景与动机

《Can AI Agents Repair Patient World Models?》归入 世界模型、大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

AI agents that edit a patient world model's weights, an instance of weight-space programming, can repair its drug effect on the question asked, yet leave it wrong where no one asked. In simulated intensive care units with known drug effects, Claude and Codex edited trained models, without gradients or the truth, to correct their predicted effects of doubling and halving insulin and norepinephrine. We scored every edit on the questions asked, unasked doses, and every model output. On doubled insulin, 2 of 23 submissions came within a tenth of the true effect by 95% interval, both Claude's on the first model. Even these fail where no one asked: every correction, our reference script included, fails when insulin is stopped, and 19 of the 20 insulin edits fall short when it is tripled. On unchecked outputs, 6 of the 17 submissions on other models pass the fit check yet raise total log loss beyond the spread between training seeds. Replaying the agents' estimation code shows three of the four misses on the first model had the right estimate but an edit falling short. Clinical world-model corrections should be scored with known truth, where the corrector was not asked to look.

</details>

---
