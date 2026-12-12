# cs.CV | Computer Vision and Pattern Recognition | 2026-12-10

#arxiv #ComputerScience

**论文数**: 16

### [[20_Research/Papers/机器人/Geometry-Aware_3D_Scene_Graphs_for_Occlusion_Reasoning_in_Agricultural_Robotics|Geometry-Aware 3D Scene Graphs for Occlusion Reasoning in Agricultural Robotics]]

![[assets/2612.15420_first_page.png|800]]

- **arXiv**: [2612.15420](https://arxiv.org/abs/2612.15420)
- **PDF**: https://arxiv.org/pdf/2612.15420
- **详细分析**: [[20_Research/Papers/机器人/Geometry-Aware_3D_Scene_Graphs_for_Occlusion_Reasoning_in_Agricultural_Robotics|Geometry-Aware 3D Scene Graphs for Occlusion Reasoning in Agricultural Robotics]]
- **作者**: Aurora Rossi, Rohit Menon, Petra Mutzel, Maren Bennewitz
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.2（加权：具身智能 0.3，机器人 0.9）
- **关联关键词**: Robotics, ComputerVision, Systems

#### 研究背景与动机

《Geometry-Aware 3D Scene Graphs for Occlusion Reasoning in Agricultural Robotics》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：PointNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots that harvest or monitor fruits must consider the visibility of the fruits and occlusions caused by leaves. Although this problem has inherent geometric symmetries, existing learned models do not explicitly exploit them. We analyze how respecting these symmetries affects not only prediction consistency but also the architectural complexity. We show that, with an appropriate geometric representation, a simple per-organ linear projection followed by leaf self-attention matches the leaf-ranking performance of state-of-the-art graph neural network (GNN) architectures. Combined with a Vector Neuron (VN) encoder, the model guarantees invariant occlusion predictions and equivariant viewpoint selection under rotations about gravity. It achieves 0.942 NDCG@3 at both 0° and 90°, whereas the scene-graph model SG-DOR drops from 0.906 to 0.817. Trained only on synthetic peppers, it transfers without fine-tuning to real tomato and maize scans (0.939 and 0.833 versus 0.412 and 0.615), outperforming SG-DOR even after it is fine-tuned on these crops. In iterative viewpoint selection, starting from a single partial view, it finds a view with less than 20\% occlusion for 96.9\% of fruits within three choices.

</details>

---

### [[20_Research/Papers/具身智能/Steer-S1_Scaling_World-Action_Models_via_Steerability_Pretraining|Steer-S1: Scaling World-Action Models via Steerability Pretraining]]

![[assets/2612.15277_figure.png|800]]

- **arXiv**: [2612.15277](https://arxiv.org/abs/2612.15277)
- **PDF**: https://arxiv.org/pdf/2612.15277
- **详细分析**: [[20_Research/Papers/具身智能/Steer-S1_Scaling_World-Action_Models_via_Steerability_Pretraining|Steer-S1: Scaling World-Action Models via Steerability Pretraining]]
- **作者**: Hanyang Yu, Haitao Lin, Qijin She, Wun Lam Yeung, Yu Liu, Yutong Wang, Jingbo Zhang, Zeyu Huang, He Zhang, Zeming Li, Ping Tan
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.7（加权：具身智能 0.9，大模型 0.1，机器人 0.7）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Steer-S1: Scaling World-Action Models via Steerability Pretraining》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：InternVLA, OpenVLA, Pose-VLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic manipulation requires both task-level reasoning and precise, efficient action execution. Vision-language models (VLMs) provide strong task understanding and long-horizon reasoning, but using them for direct robot control is costly and imprecise. World-action models (WAMs) and vision-language-action models (VLAs) execute manipulation efficiently through learned action priors, yet struggle to generalize to novel tasks. We introduce Steer-S1, a steerable WAM that combines these strengths by using an external VLM to specify what to do, which object to interact with, and how to move. Steer-S1 translates this guidance into precise actions while retaining the efficiency of learned action priors. We enable this capability through Steerability Pretraining on our 6,500-hour SteerData corpus, which aligns heterogeneous robot demonstrations with subtask instructions, target boxes, and 2D end-effector trajectories. We further propose Guidance Progress Modeling (GPM), which jointly predicts actions and future visual states to capture scene dynamics and progress toward the guided objective. As pretraining data scales, downstream success rises by 55 percentage points with our approach versus 11 points with standard WAM pretraining. In simulation, Steer-S1 achieves 80.1% overall success on RoboTwin 2.0 (+13.8 points in randomized scenes via VLM guidance) and leads on RoboDojo while using over 96% fewer VLM tokens and up to $22\times$ less wall-clock time per episode than direct VLM control. In real-world experiments, it performs fine manipulation independently and achieves over 85% success on complex reasoning and in-context learning tasks with VLM guidance.

</details>

---

### [[20_Research/Papers/强化学习/DejaWorld_Scaling_Action-Conditioned_World_Models_through_In-Context_Dynamics_Grounding|DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding]]

![[assets/2612.15199_figure.png|800]]

- **arXiv**: [2612.15199](https://arxiv.org/abs/2612.15199)
- **PDF**: https://arxiv.org/pdf/2612.15199
- **详细分析**: [[20_Research/Papers/强化学习/DejaWorld_Scaling_Action-Conditioned_World_Models_through_In-Context_Dynamics_Grounding|DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding]]
- **作者**: Zheng Cao, Yuncong Yang, Jiaben Chen, Kushaan Naskar, Haoyu Zhen, Chuang Gan
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，世界模型 0.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding》归入 世界模型、机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：DejaWorld, SyncWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Scaling action-conditioned world models across robots and environments requires interpreting what actions mean in each setup. The same numerical command can produce different visual consequences across embodiments, camera configurations, and control conventions, complicating both learning from heterogeneous robot data and adaptation to unfamiliar setups. We introduce DejaWorld, a framework for training and adapting action-conditioned video world models through in-context dynamics grounding. During training, DejaWorld learns to select relevant video-action examples from each query's setup and use them as context for prediction, enabling a shared model to learn across heterogeneous robot data. At inference time, the same mechanism enables in-context adaptation to unseen setups without parameter updates or dedicated calibration. Experiments show that prediction quality improves as experience accumulates during deployment. Policy experiments further show that DejaWorld improves task success by enabling a GPT-based vision-language policy to preview the visual consequences of candidate actions before deciding which to execute. DejaWorld thus extends world-model scaling beyond training, turning accumulated experience into more accurate predictions and better robot decisions.

</details>

---

### [[20_Research/Papers/大模型/AgentReconArena_Benchmarking_VLM_Agents_on_3D_Reconstruction|AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction]]

![[assets/2612.15179_figure.png|800]]

- **arXiv**: [2612.15179](https://arxiv.org/abs/2612.15179)
- **PDF**: https://arxiv.org/pdf/2612.15179
- **详细分析**: [[20_Research/Papers/大模型/AgentReconArena_Benchmarking_VLM_Agents_on_3D_Reconstruction|AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction]]
- **作者**: Haoxuan Li, Ziya Erkoç, Sebastian Schwarz, Lei Li, Angela Dai, Matthias Nießner
- **cs 子类**: cs.CV, cs.GR
- **归属领域**: 大模型
- **相关领域**: 大模型, 机器人
- **相关性评分**: 1.2（加权：大模型 1，机器人 0.2）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction》归入 大模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：BlenderWorld, FlashWorld, HY-World, LEGO-Bench, ScanNet, SceneActBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language model (VLM) agents have recently been applied to 3D reconstruction. Instead of a point cloud or a radiance field, they produce structured scenes of separate, editable objects, enabling applications in content creation, digital twins, simulation, and robotics. Existing evaluations use synthetic environments or isolated objects and assess only one or two aspects, typically the rendered appearance or the geometry error, whereas a usable reconstruction must also be correct in other aspects, such as objects and their arrangement. We introduce AgentReconArena, a comprehensive benchmark for agentic structured 3D reconstruction on real ScanNet++ captures. It scores five complementary aspects, covering geometry, object matching, layout, visual fidelity and physical stability, and complements the perceptual aspects with human and VLM studies. Using AgentReconArena, we study the two factors that shape reconstruction quality: the base VLM and the harness. We compare base models within the same default harness and decompose existing agentic 3D systems into reusable harness components that we evaluate individually and in combination. AgentReconArena clearly separates the base models and shows the strengths and weaknesses of each one across the five aspects. It also attributes harness gains to individual components, identifies the components that effectively improve the aspects they target, and finds that their combination improves every aspect over the default harness. By making five complementary aspects of structured reconstruction measurable and attributing progress to the base model or to individual harness components, AgentReconArena provides a foundation for understanding and advancing agentic 3D reconstruction.

</details>

---

### [[20_Research/Papers/具身智能/FairACT_Evaluating_Demographic_Fairness_in_Vision-Language-Action_Models|FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models]]

![[assets/2612.14847_figure.png|800]]

- **arXiv**: [2612.14847](https://arxiv.org/abs/2612.14847)
- **PDF**: https://arxiv.org/pdf/2612.14847
- **详细分析**: [[20_Research/Papers/具身智能/FairACT_Evaluating_Demographic_Fairness_in_Vision-Language-Action_Models|FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models]]
- **作者**: Andrey Moskalenko, Nazarii Karpov, Roman Tarasov, Nikita Kachaev, Albina Burlova, Egor Cherepanov, Aleksandr I. Panov, Elena Tutubalina, Andrei Kuznetsov, Alexey K. Kovalev, Vlad Shakhuro
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 2.1，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, SpatialVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models are commonly built on pretrained vision-language models (VLMs). However, the impact of robotics-specific adaptation on demographic fairness remains poorly understood. As robots move toward general-purpose operation in the real world, their alignment must be assessed not only through what they say, but also through what they do. Evaluating a VLM backbone through textual responses alone is insufficient to characterize the behavior of a VLA model, whose robotics-specific adaptation modules and action-generation components determine its interactions with the physical world. Thus, we introduce FairACT, a benchmarking protocol for evaluating demographic fairness directly in VLA-generated actions. Using our framework, we probe gender and ethnic associations through 200 attribute questions spanning 7 thematic categories. We evaluate VLMs on simulator environment frames by predicting an answer from the observation, while VLAs are additionally executed in the environment, with their resulting actions interpreted as the model's answer. Using FairACT, we identify large demographic disparities in both state-of-the-art VLA actions and their corresponding VLM backbones. Overall, this work establishes a practical protocol for studying embodied alignment and supports the development of fairer general-purpose robots for real-world deployment. All code and data are made publicly available at https://github.com/emb-ai/FairACT.

</details>

---

### [[20_Research/Papers/世界模型/Conditioning_on_Control_A_Latent_World_Model_for_Cross-Plant_Anomaly_Detection|Conditioning on Control: A Latent World Model for Cross-Plant Anomaly Detection]]

![[assets/2612.14630_first_page.png|800]]

- **arXiv**: [2612.14630](https://arxiv.org/abs/2612.14630)
- **PDF**: https://arxiv.org/pdf/2612.14630
- **详细分析**: [[20_Research/Papers/世界模型/Conditioning_on_Control_A_Latent_World_Model_for_Cross-Plant_Anomaly_Detection|Conditioning on Control: A Latent World Model for Cross-Plant Anomaly Detection]]
- **作者**: Luyao Wang
- **cs 子类**: cs.CV, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: WorldModel, ComputerVision, Systems

#### 研究背景与动机

《Conditioning on Control: A Latent World Model for Cross-Plant Anomaly Detection》归入 世界模型、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：PlaNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A change in water level or flow can be a routine response to a controller action. Its significance for monitoring depends on what the plant was doing and how it should have responded. This paper proposes a latent world model for transferring such expectations between industrial plants that share a measurable process loop. The model learns multi-step sensor predictions conditioned on recorded actuation. It uses medoids of normal operating histories to identify regimes, matches source and target regimes through their observed sensor responses, and uses the matched source dynamics as a prior for fitting target dynamics. A calibrated forecast-surprise score converts discrepancies into alarms. In a scalar transition model, we derive when a transferred prior reduces estimation error and when it causes negative transfer. We specify a bidirectional evaluation on the Secure Water Treatment and Water Distribution testbeds to distinguish the contributions of action conditioning, multi-step prediction, and regime matching. The protocol uses normal data for fitting and calibration and reserves event annotations for evaluation.

</details>

---

### [[20_Research/Papers/大模型/SCALE_Correcting_Scale_Drift_with_Contamination-Agnostic_Loop_Closure_in_Geometric_Foundation-Model_SLAM|SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM]]

![[assets/2612.14392_figure.png|800]]

- **arXiv**: [2612.14392](https://arxiv.org/abs/2612.14392)
- **PDF**: https://arxiv.org/pdf/2612.14392
- **详细分析**: [[20_Research/Papers/大模型/SCALE_Correcting_Scale_Drift_with_Contamination-Agnostic_Loop_Closure_in_Geometric_Foundation-Model_SLAM|SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM]]
- **作者**: Chungjae Choe, Jungho Lee, Seokjun Lee, NakMyoung Sung, Changick Kim
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: LLM, ComputerVision, Systems

#### 研究背景与动机

《SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We address scale drift, a principal trajectory error in simultaneous localization and mapping (SLAM) systems built on a geometric foundation model (GFM). Such systems reconstruct a video in a fixed number of frames (a chunk) and align consecutive chunks with a similarity (Sim(3)) transform. Loop closure could repair this drift, but existing systems reject any loop they cannot trust, which is most fragile in large repetitive environments where false loops proliferate. Yet we identify a scale-pose asymmetry: a false loop misplaces the pose by up to the environment size but affects scale only slightly, since look-alike places share a similar physical size. We propose SCALE (SLAM with Contamination-Agnostic Loop Edges), a training-free approach that exploits this asymmetry. Rather than filtering false loops, SCALE first corrects scale drift in closed form over every loop candidate, with bounded contamination bias. A pose graph then corrects pose, using only the loop candidates that agree with the corrected scale. Across seven benchmarks spanning indoor rooms to multi-kilometer driving, SCALE achieves state-of-the-art accuracy and is the only system to complete all 77 sequences.

</details>

---

### [[20_Research/Papers/大模型/MobileRUA_An_Agent_Framework_for_Household_Mobile_Manipulation|MobileRUA: An Agent Framework for Household Mobile Manipulation]]

![[assets/2612.14377_figure.png|800]]

- **arXiv**: [2612.14377](https://arxiv.org/abs/2612.14377)
- **PDF**: https://arxiv.org/pdf/2612.14377
- **详细分析**: [[20_Research/Papers/大模型/MobileRUA_An_Agent_Framework_for_Household_Mobile_Manipulation|MobileRUA: An Agent Framework for Household Mobile Manipulation]]
- **作者**: Zetian Song, Yijin Wang, Qize Yu, Yue Chen, Minghua He, Wenxuan Song, Hongming Chen, Yan Qin, Lianrui Fan, Haocheng Tang, Lihui Niu, Shiyu Huang...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型, 机器人, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.3，大模型 0.8，机器人 0.7）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《MobileRUA: An Agent Framework for Household Mobile Manipulation》归入 大模型、机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：RobotAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Household mobile manipulation alternates between cross-room search and bimanual manipulation. Driving this loop with one multimodal large language model (M-LLM) faces three obstacles: constrained workspaces obscure reachability in egocentric views, slow inference precludes high-frequency control, and local views lose room context. We present MobileRUA, a generalist robot-use agent (RUA) framework coupling spatial prompts, offline language priors, and two-tier primitives. MobileRUA projects single-arm reachability masks onto the head view for stance and arm choice, builds a truncated signed distance field (TSDF) map online via simultaneous localization and mapping (SLAM), and pairs goal-level and motion-level primitives to reduce queries while preserving low-level control. Without per-task training or routing, MobileRUA (GPT-6.2-sol) achieves a 0.5485 Q-score and 42.00% success rate on 100 BEHAVIOR-1K tasks, exceeding RoboHarness V2 (0.4572, 26.00%), and reaches a 70.5 five-dimension average on 37 RobotAgentBench tasks, surpassing Codex / Astra 6.2 (62.3).

</details>

---

### [[20_Research/Papers/具身智能/Follow_the_BEEP_Belief_over_Entities_for_Embodied_Spatial_Perception|Follow the BEEP: Belief over Entities for Embodied Spatial Perception]]

![[assets/2612.14252_figure.png|800]]

- **arXiv**: [2612.14252](https://arxiv.org/abs/2612.14252)
- **PDF**: https://arxiv.org/pdf/2612.14252
- **详细分析**: [[20_Research/Papers/具身智能/Follow_the_BEEP_Belief_over_Entities_for_Embodied_Spatial_Perception|Follow the BEEP: Belief over Entities for Embodied Spatial Perception]]
- **作者**: Daniel Wang, Lan Wang, Yu-Jhe Li, Ayush Jain, Phillip Lee, Ruxiao Duan, Patrick Rim, Jui-Hsin Lai, Leonidas Guibas, Alex Wong, Ming-Hsuan Yang
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.6（加权：具身智能 1.2，大模型 0.4）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Follow the BEEP: Belief over Entities for Embodied Spatial Perception》归入 具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：A-EQA, BEEP-Bench, EXPRESS-Bench, GOAT-Bench, Pred-EQA, VSI-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We introduce BEEP (Belief over Entities for Embodied Spatial Perception), a spatial model that predicts the state of a scene as a belief over its entities directly from RGB views. Given a query that specifies sets of objects, rooms or cameras, BEEP estimates metric 3D attribute distributions of every matching entity, such as the position, size and orientation of an object, including entities that the views show only in part or not at all. A frozen vision-language model (VLM) agent uses this belief as its single interface for spatial reasoning and active exploration, and the distribution spreads quantify estimation uncertainty, telling it where to look and when to stop. Trained on 3D annotations alone, BEEP leads twelve of thirteen benchmarks of passive spatial question answering, 3D grounding from unposed RGB, and active embodied question answering and goal navigation, including our new BEEP-Bench, and improves on the best prior method by 8.1 points on ReVSI, 5.5 on Multi3DRefer and 24.9 on BEEP-Bench.

</details>

---

### [[20_Research/Papers/具身智能/Towards_Safe_Robotic_Perception_A_Black-Box_Defense_Against_Typographic_and_Visual_Jailbreak_Attacks_in_LVLMs|Towards Safe Robotic Perception: A Black-Box Defense Against Typographic and Visual Jailbreak Attacks in LVLMs]]

![[assets/2612.14241_figure.png|800]]

- **arXiv**: [2612.14241](https://arxiv.org/abs/2612.14241)
- **PDF**: https://arxiv.org/pdf/2612.14241
- **详细分析**: [[20_Research/Papers/具身智能/Towards_Safe_Robotic_Perception_A_Black-Box_Defense_Against_Typographic_and_Visual_Jailbreak_Attacks_in_LVLMs|Towards Safe Robotic Perception: A Black-Box Defense Against Typographic and Visual Jailbreak Attacks in LVLMs]]
- **作者**: Ahmed Abdelnaby, Mohamed Elmahallawy
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.9，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《Towards Safe Robotic Perception: A Black-Box Defense Against Typographic and Visual Jailbreak Attacks in LVLMs》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：MM-SafetyBench, Real-World, SafetyBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large Vision--Language Models (LVLMs) are increasingly deployed in embodied AI and robotic systems, where compromised visual perception can propagate to unsafe downstream decisions. LVLMs remain vulnerable to adversarial visual manipulations such as typographic attacks, visual jailbreaks, and backdoor triggers. However, existing defenses typically require white-box access, adversarial retraining, or large labeled datasets, which excludes proprietary LVLMs and resource-limited robots. We propose VLMPurifier, a black-box, training-free, inference-time defense that requires no access to model parameters, gradients, logits, or internal representations. VLMPurifier detects compromised inputs through a dual-anchor contrastive score that measures visual--language inconsistency against the original LVLM response and a minimally crafted textual variant. It then localizes suspicious regions via semantic segmentation and applies counterfactual inpainting to suppress adversarial content while preserving task-relevant scene semantics. This detect--localize--purify design intervenes selectively rather than globally and therefore avoids unnecessary distortion of benign content. Across MM SafetyBench, FigStep, JailBreakV-28K, SCAM, and embodied robotic scenarios, VLMPurifier achieves up to 0.95 AUROC with about 2.2 s defense overhead, reducing attack success rates to as low as 0% while keeping clean accuracy above 96%.

</details>

---

### [[20_Research/Papers/具身智能/Steering_Frozen_Vision-Language-Action_Policies_via_Training-Free_Instruction_Write-Back|Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back]]

![[assets/2612.14234_figure.png|800]]

- **arXiv**: [2612.14234](https://arxiv.org/abs/2612.14234)
- **PDF**: https://arxiv.org/pdf/2612.14234
- **详细分析**: [[20_Research/Papers/具身智能/Steering_Frozen_Vision-Language-Action_Policies_via_Training-Free_Instruction_Write-Back|Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back]]
- **作者**: Yu-Fan Lin, Chih-Chung Hsu, Xin Li, Ming-Ching Chang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, RL, ComputerVision

#### 研究背景与动机

《Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：SmolVLA, UD-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies follow instructions reliably on training scenes. However, given a new instruction in a familiar scene, a frozen policy often starts toward the named object and drifts back to the side its training prior prefers in closed loop. On two mugs differing only in color, $π_{0.5}$ aims its first action at the named mug on every start, yet picks it in only half of episodes, failing on the same side as visual feedback overwhelms the language cue. Probing nine VLA families, we find two regimes: instruction-infused (Type A) models carry language features into the image keys and values read by the action expert, while text-confined (Type B) models do not. In Type A models like $π_{0.5}$, this visual cue is too weak to resist the prior. Leveraging this property, instruction write-back amplifies the differential signal in image keys and values attended by the action expert without retraining, masks, or action-space guidance. At every call, it writes the frozen model's own difference between the instruction and a neutral prompt back at a fixed norm, needing no competing prompt. On fresh held-out starts, it lifts named-mug picks from 50.8% to 94.2% (a same-size random direction does nothing), outperforms tuned action guidance and Pathway-Separated Guidance in paired runs, and doubles LIBERO-CF success (11.4% to 22.8%) at a 4.05-point cost on original LIBERO.

</details>

---

### [[20_Research/Papers/具身智能/RallyTT_A_Motion-Capture_Dataset_with_Benchmarks_for_Multi-Skill_Control_and_Interaction_Modeling_in_Humanoid_Table_Tennis|RallyTT:A Motion-Capture Dataset with Benchmarks for Multi-Skill Control and Interaction Modeling in Humanoid Table Tennis]]

![[assets/2612.14158_figure.png|800]]

- **arXiv**: [2612.14158](https://arxiv.org/abs/2612.14158)
- **PDF**: https://arxiv.org/pdf/2612.14158
- **详细分析**: [[20_Research/Papers/具身智能/RallyTT_A_Motion-Capture_Dataset_with_Benchmarks_for_Multi-Skill_Control_and_Interaction_Modeling_in_Humanoid_Table_Tennis|RallyTT:A Motion-Capture Dataset with Benchmarks for Multi-Skill Control and Interaction Modeling in Humanoid Table Tennis]]
- **作者**: Qilin Wang, Ziteng Feng, Yuming Chen, Yinghao Huang
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.5，机器人 0.8）
- **关联关键词**: EmbodiedAI

#### 研究背景与动机

《RallyTT:A Motion-Capture Dataset with Benchmarks for Multi-Skill Control and Interaction Modeling in Humanoid Table Tennis》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ReGenNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Table tennis is a challenging testbed for embodied intelligence, requiring precise racket control, rapid responses to fast ball dynamics, diverse stroke execution, and opponent-aware decision-making. These capabilities require high-quality motion capture data. However, existing datasets mainly target visual perception or partial-body sensing and lack the high-frequency full-body kinematics needed for physics-based humanoid control. To address this limitation, we introduce RallyTT, a full-body table-tennis motion capture dataset, containing 1,513 sequences and over 2 million frames collected at 240~Hz from eight skilled players using Xsens IMU suits. Its single-player subset covers 17 fine-grained stroke skills, while its paired-interaction subset captures realistic rallies, including counter-drive, counter-smash and rallies. We establish two benchmark tasks based on RallyTT. The multi-skill control benchmark trains a skill-conditioned humanoid controller to execute stable ball returns across all 17 skills. For the interaction benchmark, we train a cross-attention CVAE on paired rally motions to predict a player's body motion conditioned on the opponent's motion history. Experiments show that RallyTT can effectively increase return counts in both single-skill and multi-skill control. For example, Forehand Slice improves by 58% on the single-skill benchmark, while adaptive multi-skill performance improves by 91%. Results on the interaction benchmark further show that paired rally data supports effective opponent-conditioned response prediction. Together, these findings establish RallyTT as a valuable resource for physically grounded sports control and interaction-aware embodied intelligence.

</details>

---

### [[20_Research/Papers/具身智能/GPS-VLA_Grounded_Perceptual_and_Symbolic_Memory_for_Vision-Language-Action_Models|GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models]]

![[assets/2612.14078_figure.png|800]]

- **arXiv**: [2612.14078](https://arxiv.org/abs/2612.14078)
- **PDF**: https://arxiv.org/pdf/2612.14078
- **详细分析**: [[20_Research/Papers/具身智能/GPS-VLA_Grounded_Perceptual_and_Symbolic_Memory_for_Vision-Language-Action_Models|GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models]]
- **作者**: Kumar Manas, Sanjay Haresh, Pankhuri Vanjani, Zhuoyue Li, Rudolf Lioutikov, Georgia Chalvatzaki
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.0（加权：具身智能 2.7，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：GPS-VLA, MemoryVLA, PEARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models have recently made significant progress in manipulation tasks; however, they still struggle with multi-stage, long-horizon, and non-Markovian tasks. These tasks require memory beyond current observations, often requiring the retention of both fine-grained visual information from past observations and task-specific knowledge accumulated across events. Existing approaches use keyframes, context-window scaling, textual memory, or explicit records, and some combine multiple representations. However, combining these representations does not guarantee that both effectively contribute to action generation: task-level descriptions may lack the spatial grounding needed for precise actions, while naive integration of textual history can degrade performance. We argue that these complementary requirements are best addressed through memory pathways that serve different functional roles. In this work, we introduce GPS-VLA, a dual-memory design that equips pretrained VLA policies with complementary perceptual and symbolic memory. Perceptual memory provides a compressed visual history of the entire episode and directly modulates action execution. In contrast, symbolic memory provides a structured task-state representation and semantic relationships to capture past events and track progress that perceptual memory may not explicitly represent. A training-only goal-cell loss makes the policy act on the symbolic records rather than merely receive them. Extensive real-world, simulation, and OoD experiments validate GPS-VLA's effectiveness in long-horizon, memory-dependent manipulation tasks. Project page: https://kumarmanas.github.io/GPS-VLA/

</details>

---

### [[20_Research/Papers/大模型/Tartan_Scaling_Multimodal_Perception_with_100h_of_Radar,_Thermal,_and_Event_Data|Tartan*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data]]

![[assets/2612.14077_figure.png|800]]

- **arXiv**: [2612.14077](https://arxiv.org/abs/2612.14077)
- **PDF**: https://arxiv.org/pdf/2612.14077
- **详细分析**: [[20_Research/Papers/大模型/Tartan_Scaling_Multimodal_Perception_with_100h_of_Radar,_Thermal,_and_Event_Data|Tartan*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data]]
- **作者**: Jui-Te Huang, Parv Maheshwari, Tianshu Huang, Jihwan Kim, Eungchang Mason Lee, Ayaan Shaikh, Gunhee Shin, Kritan Bhandari, Mayuri Murugan, Trevor Chartier, Geethika Hemkumar, Bill Chang...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.2（加权：具身智能 0.3，大模型 0.4，机器人 0.5）
- **关联关键词**: Multimodal, ComputerVision, Systems

#### 研究背景与动机

《Tartan*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data》归入 机器人、大模型、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Foundation models trained at scale on large datasets have revolutionized computer vision and perception. While this progress has centered on widely studied sensors such as cameras and lidar, underexplored modalities such as mmWave radar, thermal cameras, and event cameras stand to benefit just as much from data scaling. However, these sensors lack datasets of the size and diversity needed to train or develop such models. To address this gap, we present Tartan*: a 109-hour multimodal dataset which includes conventional lidar and stereo RGB cameras with raw time-domain mmWave radar, stereo thermal cameras, and stereo event cameras. Tartan* is collected using a compact and lightweight handheld system, enabling coverage across a diverse set of environments (indoor, outdoor, and off-road) in both day and night conditions, including spaces difficult for vehicles and robots to access. In addition to being the first dataset to combine these modalities, Tartan* provides stereo pairs in all three camera modalities, diverse coverage across environments and conditions, hardware time synchronization between sensors, accurate cross-modal calibrations, and high-fidelity large-scale SLAM reconstructions.

</details>

---

### [[20_Research/Papers/具身智能/Agentic_Progress_Estimation_for_Robotic_Tasks|Agentic Progress Estimation for Robotic Tasks]]

![[assets/2612.13848_figure.png|800]]

- **arXiv**: [2612.13848](https://arxiv.org/abs/2612.13848)
- **PDF**: https://arxiv.org/pdf/2612.13848
- **详细分析**: [[20_Research/Papers/具身智能/Agentic_Progress_Estimation_for_Robotic_Tasks|Agentic Progress Estimation for Robotic Tasks]]
- **作者**: Minha Lee, Jonghoon Lee, Byungwoo Jeon, Seong Hyeon Park, Jinwoo Shin
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.1（加权：具身智能 0.6，大模型 0.2，机器人 1.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Agentic Progress Estimation for Robotic Tasks》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot foundation models have achieved remarkable progress in robotic manipulation, yet they often do not verify whether their actions produce the intended effects. Agentic harnesses address this by monitoring execution with an external progress estimator and intervening upon failure. However, existing estimators infer progress from the overall appearance of the scene, which makes them unreliable when an action fails, and reduce it to a single scalar that cannot help the harness diagnose when, why, and where to resume. To address these limitations, we propose Agentic Progress Estimation (APE), a novel framework that estimates progress more accurately and extends it to a structured progress state capturing failure timing (When), type (Why), and re-entry point (Where). Our key insight is that accurate progress estimation requires verifying the physical effects of robot motion from multiple specialized perspectives, and deviations from the expected effects provide the diagnosis. Specifically, we introduce three agents, built on off-the-shelf vision-language models (VLMs), that track gripper motion, object states, and physical contact. APE then coordinates these agents and fuses their evidence, grounding both progress and diagnosis rather than merely predicting them from fragmentary observations. In our experiments on RoboCasa365, APE demonstrates significant improvements in failure diagnosis and recovery, such as up to 28.5 points in diagnosis F1 over the strongest baseline and a relative improvement of 70% in the success rate of a recent robot foundation model without any training. Furthermore, we show that APE can even curate a policy's own rollouts for training by weighting each segment with its progress gain, boosting the success rate by 37% in simulation and 60% on a real robot.

</details>

---

### [[20_Research/Papers/强化学习/C-WARP_Confidence-Aware_World-Action-Reward_Prediction_for_Long-Range_Visual_Servoing_on_Nonholonomic_Robots|C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots]]

![[assets/2612.13812_first_page.png|800]]

- **arXiv**: [2612.13812](https://arxiv.org/abs/2612.13812)
- **PDF**: https://arxiv.org/pdf/2612.13812
- **详细分析**: [[20_Research/Papers/强化学习/C-WARP_Confidence-Aware_World-Action-Reward_Prediction_for_Long-Range_Visual_Servoing_on_Nonholonomic_Robots|C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots]]
- **作者**: Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh, Volkan Isler
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型
- **相关性评分**: 1.2（加权：具身智能 0.3，世界模型 0.2，机器人 0.7）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots》归入 机器人、具身智能、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Computer Vision and Pattern Recognition 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Imagine a mobile robot equipped with a camera is given a single image and must drive to the pose implicitly specified by the image. As the robot moves, the scene in the image can go out of sight, and non-holonomic motion constraints make this problem hard for classical visual servoing methods. We present C-WARP (Confidence-Aware World-Action-Reward Prediction), a long-range visual servoing method that decides when to pursue an estimated goal pose, when to seek better visual evidence, and when to stop. C-WARP localizes the goal image in a visual SLAM map, so the estimate survives visibility loss and improves as views accumulate. Early estimates can be wrong, however, and neither match count nor pose covariance tells the robot which ones to trust. We therefore learn a model that predicts the probability that an estimate lies within a given distance of the goal. The robot pursues an estimate when it is confident of the goal pose. When no estimate qualifies, the robot uses monocular depth from the goal image as a world model to predict the information-gain reward of each candidate action, and takes the most informative one. In contrast to existing methods which focus solely on the target-pose covariance, C-WARP actively seeks out poses which simultaneously improve feature quality and reduce goal-pose uncertainty. Across 1,200 start-goal pairs in two Gaussian Splatting scenes, C-WARP succeeds 15.0 percentage points (pp) (84.3% vs. 69.3%) and 16.7 pp (77.7% vs. 61.0%) more often than our baseline method. We also deploy C-WARP on a 1/5-scale car-like robot with all computation onboard and demonstrate its practical applicability.

</details>

---
