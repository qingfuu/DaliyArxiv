# cs.CV | Computer Vision and Pattern Recognition | 2026-12-07

#arxiv #ComputerScience

**论文数**: 22

### [[20_Research/Papers/具身智能/StereoViT_Stereo_Vision_Transformer_for_Robust_Robot_Manipulation|StereoViT: Stereo Vision Transformer for Robust Robot Manipulation]]

![[assets/2612.07985_figure.png|800]]

- **arXiv**: [2612.07985](https://arxiv.org/abs/2612.07985)
- **PDF**: https://arxiv.org/pdf/2612.07985
- **详细分析**: [[20_Research/Papers/具身智能/StereoViT_Stereo_Vision_Transformer_for_Robust_Robot_Manipulation|StereoViT: Stereo Vision Transformer for Robust Robot Manipulation]]
- **作者**: Dingxi Zhang, Alexey Gavryushin, Bernt Schiele, Marc Pollefeys, Haofei Xu
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.2（加权：具身智能 1.2，机器人 1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《StereoViT: Stereo Vision Transformer for Robust Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World, StereoVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Stereo cameras give robots metric geometry from passive, cheap sensors, and stereo input has been shown to improve manipulation policies over monocular RGB. Yet unlike monocular vision, stereo lacks a widely adopted feature backbone for robot learning: leading stereo models rely on cost volumes, feature warping, and iterative refinement, so their geometry emerges over many refinement steps, leaving intermediate features less suited for direct reuse. Inspired by recent evidence that these inductive biases are not strictly necessary for accuracy, we present StereoViT, a streamlined stereo vision transformer that provides both accurate disparity and transferable stereo features for robotic manipulation. StereoViT first uses a depth-pretrained ViT to encode each view, and then a transformer decoder to relate the stereo pair with attention, predicting disparity in a single feed-forward pass. With one checkpoint, StereoViT ranks first on KITTI 2012 and 2015 (all metrics), ETH3D (BP-0.5), Middlebury (BP-4), and Spring (all metrics) and is 1.5-4.8% faster than most competing methods. Its depth yields the highest grasp success among stereo methods, while its frozen stereo features match the strongest diffusion policy baselines in clean scenes and achieve much higher success rates under domain randomization on the RoboTwin 2.0 benchmark. Real-world experiments further confirm these gains in unseen scenes. Project Page: https://kristen-z.github.io/projects/stereovit

</details>

---

### [[20_Research/Papers/世界模型/Re-Aim_Correcting_Trajectory_Drift_in_Frozen_Video_World_Models|Re-Aim: Correcting Trajectory Drift in Frozen Video World Models]]

![[assets/2612.07976_figure.png|800]]

- **arXiv**: [2612.07976](https://arxiv.org/abs/2612.07976)
- **PDF**: https://arxiv.org/pdf/2612.07976
- **详细分析**: [[20_Research/Papers/世界模型/Re-Aim_Correcting_Trajectory_Drift_in_Frozen_Video_World_Models|Re-Aim: Correcting Trajectory Drift in Frozen Video World Models]]
- **作者**: Alican Karaomer, Yordanka Velikova, Liming Kuang, Luca Collorone, Sarah Parisot, Mert Kiray, Weihang Li, HyunJun Jung, Benjamin Busam
- **cs 子类**: cs.CV
- **归属领域**: 世界模型
- **相关领域**: 世界模型
- **相关性评分**: 0.8（加权：世界模型 0.8）
- **关联关键词**: ComputerVision

#### 研究背景与动机

《Re-Aim: Correcting Trajectory Drift in Frozen Video World Models》归入 世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕论文提出的建模、算法或系统设计进行实验验证。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Camera-controlled video world models enable long-horizon scene exploration, yet their realized camera trajectories can drift substantially from the commanded ones. Standard trajectory alignment can obscure this drift, masking 75 to 95 percent of the position error across six released models. We introduce Re-Aim, a training-free, plug-and-play closed-loop controller that corrects camera drift in frozen world models. After each generated chunk, Re-Aim estimates the realized camera pose from generated frames and re-aims subsequent commands towards the planned trajectory. An online motion-response gain further compensates for generators that move farther than commanded. Evaluated with an independent pose estimator and recorded reference views, Re-Aim reduces position error across all eight tested models, by factors of 3 to 18 on five of them, while generally improving viewpoint agreement. These results establish closed-loop camera feedback as an effective and broadly applicable approach to improving controllability in video world models.

</details>

---

### [[20_Research/Papers/具身智能/A_Simple_World_Action_Model|A Simple World Action Model]]

![[assets/2612.07966_figure.png|800]]

- **arXiv**: [2612.07966](https://arxiv.org/abs/2612.07966)
- **PDF**: https://arxiv.org/pdf/2612.07966
- **详细分析**: [[20_Research/Papers/具身智能/A_Simple_World_Action_Model|A Simple World Action Model]]
- **作者**: Haodong Li, Shaoteng Liu, Wei Huang, Tianyu Wang, Chongjian Ge, Shuai Yang, Chenzhi Liu, Zanyi Wang, Xi Chen, Xiaojuan Qi, Yukang Chen, Zhe Lin...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《A Simple World Action Model》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Computer Vision and Pattern Recognition 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World action models (WAMs) use visual world modeling to guide action prediction from current observations. In the setting of next-action-chunk prediction on tasks seen during training, existing WAMs often use downstream visual fine-tuning, future imagination, and iterative action denoising to turn pretrained vision models into robot policies. But are these mechanisms necessary? We show that good pretrained visual features suffice. We introduce FAR (feature-to-action regression), a simple and fast WAM recipe that regresses actions directly from frozen visual features using only an $L_1$ loss. It generates action chunks in one forward pass without future imagination and keeps the vision backbones fixed during training. We implement FAR with seven pretrained visual encoders and evaluate it on LIBERO, RoboTwin 2.0, and real-world conveyor grasping tasks. Our best configurations achieve 98.50% success on LIBERO and 93.00% on RoboTwin 2.0, comparable to leading WAMs. On real-world conveyor grasping tasks, FAR achieves 60% success at 6.0 cm/s, compared with 0% for FastWAM and $π_{0.5}$. Thanks to FAR's algorithmic simplicity and hardware acceleration, our fastest configurations achieve median H100 latencies of 5.70 ms on LIBERO and 5.72 ms on RoboTwin 2.0 (I/O excluded). To our knowledge, in this setting, FAR is one of the simplest and fastest (when hardware accelerated) WAM recipes to date, with highly competitive performance. Project page: https://haodong2000.github.io/FAR/

</details>

---

### [[20_Research/Papers/机器人/Spectral-Aware_Multi-Object_Tracking_in_Harsh_Aerial_Perception_Domains|Spectral-Aware Multi-Object Tracking in Harsh Aerial Perception Domains]]

![[assets/2612.07930_figure.png|800]]

- **arXiv**: [2612.07930](https://arxiv.org/abs/2612.07930)
- **PDF**: https://arxiv.org/pdf/2612.07930
- **详细分析**: [[20_Research/Papers/机器人/Spectral-Aware_Multi-Object_Tracking_in_Harsh_Aerial_Perception_Domains|Spectral-Aware Multi-Object Tracking in Harsh Aerial Perception Domains]]
- **作者**: Leandro Di Bella, Joseph Mimassi, Leon Denis, Adrian Munteanu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 0.8（加权：具身智能 0.3，机器人 0.5）
- **关联关键词**: Robotics

#### 研究背景与动机

《Spectral-Aware Multi-Object Tracking in Harsh Aerial Perception Domains》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ResNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Perception in harsh robotics domains, including low-altitude aerial, underwater, and space, relies increasingly on multi-band sensors, yet the spectral signal is routinely discarded at the tracking stage. We argue this is a missed opportunity: material-dependent reflectance differences that are invisible in RGB imagery persist even when targets subtend only 10--20 pixels, making them the most reliable identity cue available in these regimes. We present SAT, a training-free tracker that injects an 8-band spectral descriptor directly into the data-association cost, with zero learned parameters in the spectral pathway. On the Multispectral Multi-Object Tracking (MMOT) benchmark (8 bands, 395-950nm), SAT achieves Higher Order Tracking Accuracy (HOTA) 55.8 online (+2.2 over BoT-SORT) and 56.5 offline (+2.9), outperforming every training-time modification we tested. A formal analysis derives a O(1/\sqrt{N}) bound on the spectral sampling noise that predicts a sharp sensitivity cliff, and a descriptor sweep reveals that even an 8-D per-band mean captures the full spectral gain, suggesting a fundamental information limit when targets are small relative to sensor resolution.

</details>

---

### [[20_Research/Papers/具身智能/Harnessing_MLLMs_through_Stateful_Active_Perception_for_3D_Fine-Grained_Embodied_Reasoning|Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning]]

![[assets/2612.07823_figure.png|800]]

- **arXiv**: [2612.07823](https://arxiv.org/abs/2612.07823)
- **PDF**: https://arxiv.org/pdf/2612.07823
- **详细分析**: [[20_Research/Papers/具身智能/Harnessing_MLLMs_through_Stateful_Active_Perception_for_3D_Fine-Grained_Embodied_Reasoning|Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning]]
- **作者**: Xianbin Yang, Shan Zhang, Yifan Xu, Yaguang Song, Xiaoshan Yang, Changsheng Xu
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.4（加权：具身智能 1.2，大模型 0.2）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning》归入 具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Computer Vision and Pattern Recognition 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ActiveVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied agents need to locate the fine-grained functional elements that an interaction actually acts on. Given a 3D scene and a natural-language instruction, the model must predict the target affordance region together with its manipulation motion. Existing methods formulate this task as a single-pass (perception-reasoning-answer) problem, where all predictions are made from a fixed global observation. When critical fine-grained evidence is distant or visually ambiguous, no amount of additional reasoning can recover information that was never perceived, leading to incorrect affordance localization and manipulation prediction. However, current 3D fine-grained affordance reasoners are stateless, and they cannot actively decide when and where to acquire the informative visual evidence required for fine-grained embodied reasoning. We propose AffordHarness, a training-free harness that equips a frozen MLLM with the infrastructure for iterative active perception. AffordHarness identifies ambiguous affordance regions, actively acquires informative fine-grained observations, maintains the accumulated observations in working memory, and iteratively updates the belief distribution over affordance regions to determine what to observe next until a reliable prediction is reached. On SceneFun3D, AffordHarness reaches 29.33 mAP and 23.72 mIoU, outperforming the previous best published results by 6.13 and 4.02 points. Code will be released soon.

</details>

---

### [[20_Research/Papers/世界模型/Invariance_Is_Not_Enough_Action-Grounding_for_Distractor-Robust_Planning_with_JEPA_World_Models|Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models]]

![[assets/2612.07779_figure.png|800]]

- **arXiv**: [2612.07779](https://arxiv.org/abs/2612.07779)
- **PDF**: https://arxiv.org/pdf/2612.07779
- **详细分析**: [[20_Research/Papers/世界模型/Invariance_Is_Not_Enough_Action-Grounding_for_Distractor-Robust_Planning_with_JEPA_World_Models|Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models]]
- **作者**: Jing Li, Ziying Song
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型
- **相关性评分**: 0.9（加权：大模型 0.1，世界模型 0.8）
- **关联关键词**: Agent

#### 研究背景与动机

《Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models》归入 世界模型、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Action-conditioned joint-embedding predictive architectures (JEPAs) plan by comparing predicted latent outcomes with a goal embedding. Yet visual motion outside the agent's control can change latent costs without changing the physical effects of an action. We examine this mismatch in JEPA world models and find two failures. In a controlled testbed, predictable distractors can displace control-state information from the latent. On benchmark PushT, visually consistent representations can still assign poor costs to candidate plans even when the control state remains decodable. These findings suggest that invariance to appearance alone cannot ensure action-relevant planning geometry. We propose Control-Aware Latent Invariance (CALI), which combines predictive equivalence across distractor views with a training-only inverse-dynamics objective on latent changes. On both seen and held-out visual distractors, CALI achieves more than 90% planning success on PushT and Two-Room without modifying the planner. A simulator-grounded plan-ranking test reveals failures missed by cross-view agreement and linear state probes. Together, these results show that distractor tolerance and preservation of action-conditioned latent costs are complementary requirements for reliable planning.

</details>

---

### [[20_Research/Papers/世界模型/Detection_Is_Free,_Diagnosis_Is_Not_Externally_Validated_Failure_Characterization_for_Latent_World_Models|Detection Is Free, Diagnosis Is Not:Externally Validated Failure Characterization for Latent World Models]]

![[assets/2612.07580_figure.png|800]]

- **arXiv**: [2612.07580](https://arxiv.org/abs/2612.07580)
- **PDF**: https://arxiv.org/pdf/2612.07580
- **详细分析**: [[20_Research/Papers/世界模型/Detection_Is_Free,_Diagnosis_Is_Not_Externally_Validated_Failure_Characterization_for_Latent_World_Models|Detection Is Free, Diagnosis Is Not:Externally Validated Failure Characterization for Latent World Models]]
- **作者**: Pablo Wasinger, Belén Götz, Gastón Castro
- **cs 子类**: cs.CV, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习, 大模型
- **相关性评分**: 1.42（加权：大模型 0.1，强化学习 0.16，世界模型 1.16）
- **关联关键词**: Agent, WorldModel, ComputerVision

#### 研究背景与动机

《Detection Is Free, Diagnosis Is Not:Externally Validated Failure Characterization for Latent World Models》归入 世界模型、强化学习、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A world model that plans in a learned latent space relies on two representations: the latent its encoder produces from a frame (encoded) and the latent its predictor produces for a candidate plan (predicted). When the world changes and planning fails, task success alone does not say which of the two stopped serving the planner. We propose a five-step procedure for JEPA world models that take images as input and learn a dynamics: (1)~apply a controlled shift of appearance, of dynamics or of both; (2)~execute a fixed set of plans in the simulator and ask how well the planner's cost ranks them on encoded and on predicted latents, compared with the same test on the model in its training world; (3)~describe what changed with a frozen state probe; (4)~test whether that change causes the failure by intervening on what the planner sees, without retraining; (5)~adapt one module at a time, as a check that could refute the verdict. We test it on one LeWM-style model that we train, under three controlled shifts of a pushing task. Under a recolor of the agent, the cost on encoded latents ranks plans at Spearman 0.27, against 0.45 in the training world, and adapting the encoder alone recovers no less than full fine-tuning at any number of target episodes, and more at 100. Under a larger, slower agent (appearance and dynamics together), it ranks them at 0.77 on encoded latents and -0.09 on predicted ones; the predictor moves the agent about four times too far, and scaling the actions it sees by one quarter, the designed speed ratio, raises success from 0.00 to 0.28. Adapting the encoder alone still recovers about half of full fine-tuning there, so repair alone does not locate a failure. Under a displaced center of mass, which lowers success mildly (0.44 against 0.57, overlapping intervals), step 2 flags neither representation.

</details>

---

### [[20_Research/Papers/具身智能/Launch_Adapter_Ring_Detection_and_Pose_Estimation_for_Robotic_Grasping_of_In-Orbit_Targets|Launch Adapter Ring Detection and Pose Estimation for Robotic Grasping of In-Orbit Targets]]

![[assets/2612.07356_figure.jpg|800]]

- **arXiv**: [2612.07356](https://arxiv.org/abs/2612.07356)
- **PDF**: https://arxiv.org/pdf/2612.07356
- **详细分析**: [[20_Research/Papers/具身智能/Launch_Adapter_Ring_Detection_and_Pose_Estimation_for_Robotic_Grasping_of_In-Orbit_Targets|Launch Adapter Ring Detection and Pose Estimation for Robotic Grasping of In-Orbit Targets]]
- **作者**: Kirimamuni Supuni Kaveendya, Lina Maria Amaya-Mejia, Mohatashem Reyaz Makhdoomi, Carol Martinez
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.4（加权：具身智能 1.5，机器人 0.9）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《Launch Adapter Ring Detection and Pose Estimation for Robotic Grasping of In-Orbit Targets》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：ResNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The Launch Adapter Ring (LAR) is a structural interface present on most satellites. Its rigidity and standardized geometry make it an attractive capture feature for on-orbit servicing (OOS) and active debris removal (ADR). This work presents a monocular vision pipeline for autonomous LAR detection and 6-DoF pose estimation to enable spacecraft grasping and capture. The proposed approach combines a lightweight YOLO26n detector for coarse localization with a geometry-based refinement stage that extracts ring boundaries through edge analysis and ellipse fitting. Using the known LAR dimensions, the recovered ring geometry is used to estimate the target pose. To resolve monocular circular pose ambiguities, we incorporate spacecraft-structure priors via vanishing-point analysis to disambiguate the ring's orientation. The pipeline is validated on data collected at the ZeroG Laboratory facility at the University of Luxembourg. Results demonstrate accurate LAR detection and robust pose estimation under nominal conditions, while revealing sensitivity to severe specular reflections and image saturation.

</details>

---

### [[20_Research/Papers/机器人/TouchHub_Tactile_Retargeting_from_Human_Gloves_to_Dexterous_Hands_without_Retraining|TouchHub: Tactile Retargeting from Human Gloves to Dexterous Hands without Retraining]]

![[assets/2612.07347_first_page.png|800]]

- **arXiv**: [2612.07347](https://arxiv.org/abs/2612.07347)
- **PDF**: https://arxiv.org/pdf/2612.07347
- **详细分析**: [[20_Research/Papers/机器人/TouchHub_Tactile_Retargeting_from_Human_Gloves_to_Dexterous_Hands_without_Retraining|TouchHub: Tactile Retargeting from Human Gloves to Dexterous Hands without Retraining]]
- **作者**: Junhao Gong, Jiawei Lin, Chenze Yu, Chuqiao Lyu, Xiaojun Liang, Wenbo Ding
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.7（加权：具身智能 1.2，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《TouchHub: Tactile Retargeting from Human Gloves to Dexterous Hands without Retraining》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进。 可见文本中出现的评测对象/数据集包括：CoRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

3D kinematic retargeting transfers human hand motion across robot embodiments, yet tactile signals remain tied to the recording glove. Differences in sensing principles, taxel layouts, and surface coverage make transferring touch from gloves to robot hands difficult. We present TouchHub, a plug-and-play framework that maps human glove touch directly to a robot hand's native taxels without paired contacts or retraining. TouchHub separates hand geometry from sensor response. It registers sensor layouts on a shared MANO surface to localize contacts, uses a self-supervised within-sensor transformer to sharpen contact footprints, and aligns response scales with a monotone calibrator. Using only 3D layouts and unlabeled touch recordings, the frozen model transfers touch across previously unseen, heterogeneous skins, recovering sharp sub-finger contacts while suppressing cross-finger spillover. Across hands with different sensing principles and taxel layouts, retargeted human touch improves closed-loop manipulation even with few robot demonstrations.

</details>

---

### [[20_Research/Papers/具身智能/STIER_Stereo-Anchored,_Identity-Aware_Metric_4D_Hand_Egocentric_Reconstruction_for_Robot_Learning|STIER: Stereo-Anchored, Identity-Aware Metric 4D Hand Egocentric Reconstruction for Robot Learning]]

![[assets/2612.07222_figure.png|800]]

- **arXiv**: [2612.07222](https://arxiv.org/abs/2612.07222)
- **PDF**: https://arxiv.org/pdf/2612.07222
- **详细分析**: [[20_Research/Papers/具身智能/STIER_Stereo-Anchored,_Identity-Aware_Metric_4D_Hand_Egocentric_Reconstruction_for_Robot_Learning|STIER: Stereo-Anchored, Identity-Aware Metric 4D Hand Egocentric Reconstruction for Robot Learning]]
- **作者**: Yuanfan Xu, Zhehao Xu, Shurui Zheng, Chendianer Feng, Jiesen Zhao, Kunyang Lin, Feng Gao, Chao Yu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.9（加权：具身智能 0.6，大模型 0.2，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《STIER: Stereo-Anchored, Identity-Aware Metric 4D Hand Egocentric Reconstruction for Robot Learning》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Scaling robot learning requires diverse demonstrations with reliable action supervision, yet teleoperation remains costly. Egocentric videos offer a scalable source of experience, but their use requires accurate hand-motion annotations. Monocular recovery is ambiguous in absolute hand scale and depth, which are important for spatially grounded robot manipulation. Calibrated stereo views provide geometric constraints. A unified framework must also maintain wearer-hand association across views and time while supporting different devices. We present STIER, an offline pipeline that uses a fine-tuned vision-language model to select the wearer's hands, tracks them over time, and anchors temporal hand reconstructions to stereo estimates of scale and position. Experiments on HOT3D, UmeTrack, and SHOW3D demonstrate a 43.8% average reduction in absolute MPJPE over the best baseline per dataset. Across three real-robot tasks, policies trained with STIER-reconstructed motion achieve 2.7 times the average success rate of the two monocular baselines.

</details>

---

### [[20_Research/Papers/大模型/Learning_to_Compose_Visual_Capabilities_through_Reinforcement_Learning|Learning to Compose Visual Capabilities through Reinforcement Learning]]

![[assets/2612.07193_figure.png|800]]

- **arXiv**: [2612.07193](https://arxiv.org/abs/2612.07193)
- **PDF**: https://arxiv.org/pdf/2612.07193
- **详细分析**: [[20_Research/Papers/大模型/Learning_to_Compose_Visual_Capabilities_through_Reinforcement_Learning|Learning to Compose Visual Capabilities through Reinforcement Learning]]
- **作者**: Xuan-Zheng Lin, An Li, Bo Ye, Jian Zhao, Min-Ling Zhang, Tong Wei
- **cs 子类**: cs.CV
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 0.9（加权：大模型 0.1，强化学习 0.8）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Learning to Compose Visual Capabilities through Reinforcement Learning》归入 强化学习、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ComposeRL, ComposeVQA, VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multimodal large language models (MLLMs) have shown impressive performance on individual visual tasks but struggle to generalize when reasoning requires combining heterogeneous capabilities. In this paper, we investigate whether reinforcement learning with verifiable rewards can improve compositional generalization by training MLLMs on visual task sequences in which later subtasks depend on earlier answers. We introduce ComposeVQA, a data curation method that links heterogeneous visual tasks by mapping each intermediate answer to a numerical parameter required by the next subtask. Ground-truth answers for every subtask make both intermediate and final predictions verifiable. Building upon ComposeVQA, we further propose ComposeRL, which verifies intermediate predictions against these answers and combines the resulting auxiliary rewards with final-answer rewards. The auxiliary rewards provide partial credit for correct intermediate answers even when the final prediction is wrong, without requiring additional reward annotations. Experiments show that ComposeRL achieves stronger compositional generalization on depth-3 and depth-4 tasks and better out-of-distribution performance than conventional multitask training baselines. The dataset and implementation code will be available upon acceptance.

</details>

---

### [[20_Research/Papers/强化学习/Beyond_Generative_Modeling_Harnessing_Visual_Latent_Dynamics_for_Action_Learning|Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning]]

![[assets/2612.07087_figure.png|800]]

- **arXiv**: [2612.07087](https://arxiv.org/abs/2612.07087)
- **PDF**: https://arxiv.org/pdf/2612.07087
- **详细分析**: [[20_Research/Papers/强化学习/Beyond_Generative_Modeling_Harnessing_Visual_Latent_Dynamics_for_Action_Learning|Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning]]
- **作者**: Jiangyong Huang, Yubin Hu, Mengya Liu, Song-Chun Zhu, Baoxiong Jia, Siyuan Huang, Nan Xue
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，世界模型 0.8，机器人 0.5）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning》归入 世界模型、机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World-action models (WAMs) seek to improve robot policies by generating future observations, but visual generative modeling is computationally costly and targets flow velocities along denoising trajectories rather than environmental changes relevant to robot actions. We therefore argue for directly learning visual latent dynamics (VLD), defined as feature differences across video frames in visual latent space. In this work, we propose VLD-WAM, featuring a feedforward visual stream that predicts VLD without denoising and guides robot action learning. A frozen visual teacher supplies the visual stream with current-frame features as inputs and cross-frame feature differences as prediction targets. VLD-WAM achieves strong performance across four manipulation benchmarks, including 82.2% success on RoboCasa-GR1 and 85.7% on LIBERO-Plus. Our analyses show that VLD outperforms current or future features as a prediction target, while feedforward prediction outperforms visual denoising as a modeling strategy. We also find that non-generative visual teachers rival generative VAEs and that, using the same VAE latents, our policy outperforms a large pretrained generative backbone. These results highlight VLD as a promising alternative to visual generative modeling for robot action learning.

</details>

---

### [[20_Research/Papers/具身智能/Sight-RLT_Control-Oriented_RL_Tokens_from_Vision-Language-Action_Models|Sight-RLT: Control-Oriented RL Tokens from Vision-Language-Action Models]]

![[assets/2612.07033_figure.png|800]]

- **arXiv**: [2612.07033](https://arxiv.org/abs/2612.07033)
- **PDF**: https://arxiv.org/pdf/2612.07033
- **详细分析**: [[20_Research/Papers/具身智能/Sight-RLT_Control-Oriented_RL_Tokens_from_Vision-Language-Action_Models|Sight-RLT: Control-Oriented RL Tokens from Vision-Language-Action Models]]
- **作者**: Zixuan Huang, Yanxiang Ma, Jianyuan Guo, Jiaqi Liu, Leyang Wang, Jiahang Bai, Ze Chen, Kaixin Liu, Erjin Zhou, Chang Xu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 2.3（加权：具身智能 1.8，强化学习 0.2，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Sight-RLT: Control-Oriented RL Tokens from Vision-Language-Action Models》归入 具身智能、机器人、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DSRL, OpenVLA, Real-World, VLA-RL, ZPRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models provide a foundation for lightweight online reinforcement learning in fine manipulation. However, reconstructing their hidden features does not guarantee that control-relevant information is preserved, and a lightweight controller must also learn to use the resulting readouts effectively. To address these challenges, we propose Sight-RLT, a framework for extracting and aggregating control-relevant readouts from frozen VLA features. Hidden pooling serves as our primary readout, exposing the mean response of each original VLA feature channel without additional readout training. We complement hidden pooling with Action-Q, which uses demonstration actions to learn scoped token-wise attention and emphasize local cues that global averaging can dilute. To enable effective joint use of these readouts, we develop context-conditioned late fusion in the actor and critics. Each branch processes its readout with the same control context before fusion. To support controlled comparisons, we introduce ManiSkill-Fine, a simulation suite for evaluating online policy improvement in visual fine manipulation. Sight-RLT achieves state-of-the-art performance on ManiSkill tasks and ManiSkill-Fine, where relative improvements over RLT reach 22.3% on seen initializations and 26.7% on unseen initializations. Real-world experiments, ablation studies, and geometry probes further support the effectiveness of our readouts and fusion design across diverse manipulation tasks. The code will be released.

</details>

---

### [[20_Research/Papers/具身智能/Being_Before_Seeing_Persistent_Video_Worlds_on_Geometric_Scaffolds|Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds]]

![[assets/2612.07009_figure.jpg|800]]

- **arXiv**: [2612.07009](https://arxiv.org/abs/2612.07009)
- **PDF**: https://arxiv.org/pdf/2612.07009
- **详细分析**: [[20_Research/Papers/具身智能/Being_Before_Seeing_Persistent_Video_Worlds_on_Geometric_Scaffolds|Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds]]
- **作者**: Yi-Hua Huang, Peter Hedman, Tuotuo Li, Ziyi Yang, Jan-Michael Frahm, Johannes Kopf, Xiaojuan Qi
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 世界模型, 机器人
- **相关性评分**: 1.2（加权：具身智能 0.6，大模型 0.2，世界模型 0.2，机器人 0.2）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds》归入 具身智能、大模型、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Interactive video worlds for self-driving, embodied AI, and entertainment require controllable navigation, persistent appearance, and dynamic environments that respond to actions and simulation. Existing camera-conditioned causal, few-step video models often drift from commanded trajectories, especially during turns, mislocalize memory inferred from generated frames, and render inconsistent revisits. Onto grounds its causal, few-step renderer in an explicit 3D scaffold established before rendering: it conditions on scaffold depth to follow commanded cameras, stores generated appearance in memory attached to the scene and moving objects, and retrieves this memory on revisits and during object motion. The scaffold also provides a common interface for user actions, physics simulation, and game logic, enabling shared exploration and editing, dynamic objects with persistent appearance, programmable gameplay, and simulations of fluids, fire, and smoke. Across our experiments, Onto precisely tracks commanded cameras, renders consistent revisits, and shows little image-quality degradation, outperforming the causal few-step video world models we evaluate and baselines that place memory with the same scaffold. The same simulated robot trajectory can be rendered under different prompts, offering a route to visual data generation for embodied AI. Scaffolds can be authored from a single photo or text prompt via coding agents, or imported from real-world captures and game engines. We introduce Scene Harness, an optional outdoor authoring tool that encapsulates construction at every level behind semantic parameters set by a lightweight LLM. It builds a 500,m tile in under five minutes on average at low per-tile cost, spanning cities, towns, villages, and natural landscapes in ancient, modern, and futuristic settings.

</details>

---

### [[20_Research/Papers/大模型/EventGS-SLAM_Event-Guided_RGB-D_Gaussian_Splatting_SLAM_under_Motion_Blur_and_Low_Illumination|EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination]]

![[assets/2612.06921_figure.png|800]]

- **arXiv**: [2612.06921](https://arxiv.org/abs/2612.06921)
- **PDF**: https://arxiv.org/pdf/2612.06921
- **详细分析**: [[20_Research/Papers/大模型/EventGS-SLAM_Event-Guided_RGB-D_Gaussian_Splatting_SLAM_under_Motion_Blur_and_Low_Illumination|EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination]]
- **作者**: Tianchen Deng, Zihao Tang, Xinbu Zhou, Wentao Zhao, Siting Zhu, Wenhua Wu, Hesheng Wang, Jingchuan Wang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: LLM, ComputerVision, Systems

#### 研究背景与动机

《EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Motion blur and low illumination degrade tracking and mapping. Neuromorphic event cameras encode brightness changes as asynchronous events. We present EventGS-SLAM, an event-guided RGB-D Gaussian SLAM system coupling luminance reconstruction, learned tracking, and multi-submap optimization. An adapted event--image reconstruction network estimates latent luminance as a shared structural observation. Gaussian mapping decouples luminance and chrominance supervision: reconstructed luminance supervises rendered luminance, RGB observations provide chrominance, and depth constrains geometry. For tracking, we adapt a foundation model-based tracking network through event-guided training on event-camera sequences containing motion-blurred image observations. Its learned cross-view predictions provide a camera-motion estimate, which is refined against the active Gaussian submap using pixel-level luminance, chrominance, and depth residuals. For global consistency, an incremental frame-level pose graph combines sequential odometry, multi-baseline constraints, and loop closures across submaps. Loop candidates are re-searched and re-validated after trajectory correction to recover additional long-range constraints. Corrected frame poses then guide internal Gaussian re-optimization within each submap, propagating trajectory corrections into local map structure rather than only rigid submap placement. Experiments on motion-blurred and low-light sequences demonstrate improved trajectory accuracy and dense reconstruction quality relative to the evaluated baselines.

</details>

---

### [[20_Research/Papers/具身智能/Clutch_Reasoning_by_Consequence_with_Selective_Chain-of-Thought_for_Driving_VLAs|Clutch: Reasoning by Consequence with Selective Chain-of-Thought for Driving VLAs]]

![[assets/2612.06901_figure.png|800]]

- **arXiv**: [2612.06901](https://arxiv.org/abs/2612.06901)
- **PDF**: https://arxiv.org/pdf/2612.06901
- **详细分析**: [[20_Research/Papers/具身智能/Clutch_Reasoning_by_Consequence_with_Selective_Chain-of-Thought_for_Driving_VLAs|Clutch: Reasoning by Consequence with Selective Chain-of-Thought for Driving VLAs]]
- **作者**: Jacob Yeung, Wenyuan Zhang, Nadine Chang, Michael J. Tarr, Deva Ramanan, Jose M. Alvarez, Pichao Wang, Ke Chen
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.0（加权：具身智能 0.9，大模型 0.1）
- **关联关键词**: Multimodal, Agent, EmbodiedAI

#### 研究背景与动机

《Clutch: Reasoning by Consequence with Selective Chain-of-Thought for Driving VLAs》归入 具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：AutoVLA, CAR-VLA, GovernorVLA, Qwen-Drive-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied agents must decide when explicit reasoning improves an action, and then carry out the action the reasoning states. Driving vision-language-action models (VLAs) write their reasoning as a chain of thought (CoT) before they output a trajectory, yet always using CoT yields small gains over never using it and can even degrade driving performance. Across six VLAs, we find that CoT improves driving performance when the car must act, such as passing a stopped car or taking a turn, and degrades it when the car should keep going in its lane. CoT degrades driving performance for two reasons: the CoT can be wrong, or the trajectory can fail to `listen' to a right CoT. We train a router, Clutch, that decides whether to execute the trajectory generated with CoT or the one generated without it, so that the car does not act on a wrong CoT. The trajectory fails to listen because its decoder learns to rely on the high-dimensional sensor input, which predicts the driver's action in most scenes. Counterfactual supervision removes this shortcut: we train the decoder on CoTs that state a different action, each paired with a trajectory that carries it out. Clutch outperforms always and never using CoT for every VLA in every evaluation and achieves over $7\times$ the gain of a prior router. With counterfactual supervision, CoT improves driving performance over $4\times$ more when the car must act, and Clutch achieves its largest closed-loop gain. These findings echo a lesson from human cognition: the value of reasoning depends on both its influence on action and the judgment to use it selectively.

</details>

---

### [[20_Research/Papers/具身智能/CoRGI_Collision-Aware_VLA_Replanning_via_Adaptive_Guidance_and_Tail-to-Latent_Initialization|CoRGI: Collision-Aware VLA Replanning via Adaptive Guidance and Tail-to-Latent Initialization]]

![[assets/2612.06850_figure.png|800]]

- **arXiv**: [2612.06850](https://arxiv.org/abs/2612.06850)
- **PDF**: https://arxiv.org/pdf/2612.06850
- **详细分析**: [[20_Research/Papers/具身智能/CoRGI_Collision-Aware_VLA_Replanning_via_Adaptive_Guidance_and_Tail-to-Latent_Initialization|CoRGI: Collision-Aware VLA Replanning via Adaptive Guidance and Tail-to-Latent Initialization]]
- **作者**: Jumin Lee, Taeyeon Kim, Sebin Lee, Taegeun Yang, Youngju Na, Sung-eui Yoon
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《CoRGI: Collision-Aware VLA Replanning via Adaptive Guidance and Tail-to-Latent Initialization》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World, SafeLIBERO。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) policies trained on task demonstrations generate action chunks from observations. After partial execution, the remaining actions form a tail reflecting planned future motion, and the VLA replans by generating a new chunk from updated observations. However, the generated actions can collide with obstacles introduced at inference time. Inference-time action correction modifies these actions to reduce collision risk, but excessive correction can disrupt task motion. Task continuation also depends on action generation at subsequent replanning steps. We present CoRGI, a framework for flow-based VLAs that connects adaptive collision correction during generation with tail-conditioned latent initialization at the next replanning step. Adaptive Collision Guidance (ACG) adjusts correction strength using predicted distances between robot and obstacle surfaces, limiting unnecessary changes to task motion. Tail-to-Latent Initialization (TLI) predicts the next chunk's initial latent from the tail and current features from the VLA's vision-language module. The frozen VLA generates actions from this initialization to support task continuation. CoRGI achieves the highest average Safe Success Rate among evaluated methods on SafeLIBERO and LIBERO-Safety, and demonstrates its feasibility on a real PiPER robot. Our project page is available at https://sglab.kaist.ac.kr/CoRGI

</details>

---

### [[20_Research/Papers/大模型/CARPO_Calibrated_Affective_Reasoning_Policy_Optimization_for_Multimodal_Emotion_Recognition|CARPO: Calibrated Affective Reasoning Policy Optimization for Multimodal Emotion Recognition]]

![[assets/2612.06841_figure.png|800]]

- **arXiv**: [2612.06841](https://arxiv.org/abs/2612.06841)
- **PDF**: https://arxiv.org/pdf/2612.06841
- **详细分析**: [[20_Research/Papers/大模型/CARPO_Calibrated_Affective_Reasoning_Policy_Optimization_for_Multimodal_Emotion_Recognition|CARPO: Calibrated Affective Reasoning Policy Optimization for Multimodal Emotion Recognition]]
- **作者**: Haobo Liang, Changsheng Ma, Jiajie Jing, Baozhen An, Kai Li, Bin Hu, Minqiang Yang
- **cs 子类**: cs.CV, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.92（加权：大模型 0.4，强化学习 1.36，世界模型 0.16）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《CARPO: Calibrated Affective Reasoning Policy Optimization for Multimodal Emotion Recognition》归入 强化学习、大模型、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning with Group Relative Policy Optimization (GRPO) has improved the reasoning capabilities of multimodal large language models, yet transferring it to emotion reasoning remains difficult. Discrete hard-label rewards cannot capture the continuous and subjective nature of human affect, while unconstrained process rewards reinforce reasoning that is logically coherent but factually incorrect. We identify two interconnected failure modes: reasoning-answer inconsistency and coherent hallucination. To address them, we propose CARPO (Calibrated Affective Reasoning Policy Optimization), a GRPO-based reinforcement learning framework that anchors reasoning consistency in prediction correctness. Its core mechanism, correctness-anchored adaptive modulation, gates the consistency reward quadratically by classification evidence, so that coherence is credited in proportion to correctness rather than independently of it, and requires neither a learned reward model nor an external verifier. Two components supply the quantities this gate acts on. Hierarchical minimal-sufficient evidence distillation compresses free-text reasoning into quantifiable, causally grounded intermediate states, forming an information bottleneck. On these states, process self-consistency measures agreement among cue-level affect, candidate distributions, and the final prediction on the continuous valence-arousal (VA) manifold, while a peak penalty acts as an uncertainty calibrator that keeps plausible ambiguity instead of unwarranted certainty. Experiments on multiple benchmarks demonstrate that CARPO achieves state-of-the-art emotion recognition with competitive reasoning quality, with ablations showing that the correctness gate and the peak penalty each contribute to the imbalance-sensitive metrics.

</details>

---

### [[20_Research/Papers/大模型/Ithaca_Geometry-Aware_3D_Memory_for_Revisiting_Generated_Worlds|Ithaca: Geometry-Aware 3D Memory for Revisiting Generated Worlds]]

![[assets/2612.06631_figure.png|800]]

- **arXiv**: [2612.06631](https://arxiv.org/abs/2612.06631)
- **PDF**: https://arxiv.org/pdf/2612.06631
- **详细分析**: [[20_Research/Papers/大模型/Ithaca_Geometry-Aware_3D_Memory_for_Revisiting_Generated_Worlds|Ithaca: Geometry-Aware 3D Memory for Revisiting Generated Worlds]]
- **作者**: Yingwei Song, Kelly Peng, Yuan Gao, James Koppel, Justin Krenz, Li Fuxin, Huanrui Yang
- **cs 子类**: cs.CV, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习, 大模型
- **相关性评分**: 0.82（加权：大模型 0.1，强化学习 0.16，世界模型 0.56）
- **关联关键词**: LLM, WorldModel, ComputerVision

#### 研究背景与动机

《Ithaca: Geometry-Aware 3D Memory for Revisiting Generated Worlds》归入 世界模型、强化学习、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：LSM-World, R2M-Bench, WorldMemBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The promise of a world model is that anything it generates becomes part of a growing world that stays consistent when revisited. Existing video world models can recall what they observed, yet often fail to recover what they generated themselves, reinventing the scene when the camera returns. We present Ithaca, a video world model that makes its own generations part of a persistent 3D memory. Ithaca maintains a growing 3D representation of everything it has observed or generated. Its points carry RGB appearance and features from a geometry foundation model, both splatted into each target view to condition generation. Generated keyframes are written at the commanded camera poses into regions the memory does not yet cover, so the memory grows without overwriting observed content. On RealEstate10K, Ithaca outperforms four of five baselines in image fidelity on every protocol they run, and it ranks first among video models on R2M-Bench and second on WorldMemBench. Existing benchmarks score revisits of generated regions without ground truth, or returns to ground truth over short loops. We therefore introduce Journey, which does both on one long path: the camera explores unseen regions, revisits the content it generated there, and returns to its starting view. On Journey, Ithaca revisits generated content with 32% lower error than the closest prior 3D-memory model and returns home 5.1 dB closer to the ground truth.

</details>

---

### [[20_Research/Papers/具身智能/Beyond_Visual_Saliency_Physical_Consistency-Guided_Token_Compression_for_Robust_Vision-Language-Action_Models|Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models]]

![[assets/2612.06518_figure.png|800]]

- **arXiv**: [2612.06518](https://arxiv.org/abs/2612.06518)
- **PDF**: https://arxiv.org/pdf/2612.06518
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_Visual_Saliency_Physical_Consistency-Guided_Token_Compression_for_Robust_Vision-Language-Action_Models|Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models]]
- **作者**: Jintao Cheng, Haozhe Wang, Weibin Li, Qiuchi Xiang, Yipu Zhang, Gang Wang, Jin Wu, Xieyuanli Chen, Yunhui Liu, Wei Zhang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 2.1，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OpenVLA, Real-World, RobustVLA, SafeVLA, VLA-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models have achieved remarkable success in embodied intelligence by enabling end-to-end robotic control from visual observations and language instructions. However, processing dense visual tokens with billion-parameter backbones incurs substantial inference latency, limiting real-time deployment on resource-constrained robots. Existing training-free token pruning methods, largely adapted from Vision-Language Models (VLMs), rely on visual saliency or text-image alignment to rank token importance. Such visual-centric strategies overlook whether retained observations remain compatible with the robot's intended physical interactions, making token selection vulnerable to observation noise and causing action-critical information to be discarded. To address this issue, we propose \textbf{PCP} (\textbf{P}hysical \textbf{C}onsistency \textbf{P}runing), a training-free token compression framework guided by \textit{physical consistency proxy}, defined as the compatibility between visual observations and future physical interactions. Rather than explicitly modeling physical dynamics, PCP estimates physical consistency through multi-order action-conditioned covariance between projected robot actions and visual tokens, enabling robust and interpretable token selection. Extensive experiments on simulation and real-world benchmarks show that PCP consistently outperforms existing pruning methods, maintains clean-observation performance comparable to the unpruned baseline, and improves robustness under observation noise. It remains nearly lossless even at a 70% pruning ratio. Code will be released.

</details>

---

### [[20_Research/Papers/具身智能/DejaVenu_Metric-Free_Dynamic_Spatial_Memory_for_Mobile_Robots_in_Changing_Environments|DejaVenu: Metric-Free Dynamic Spatial Memory for Mobile Robots in Changing Environments]]

![[assets/2612.06469_figure.png|800]]

- **arXiv**: [2612.06469](https://arxiv.org/abs/2612.06469)
- **PDF**: https://arxiv.org/pdf/2612.06469
- **详细分析**: [[20_Research/Papers/具身智能/DejaVenu_Metric-Free_Dynamic_Spatial_Memory_for_Mobile_Robots_in_Changing_Environments|DejaVenu: Metric-Free Dynamic Spatial Memory for Mobile Robots in Changing Environments]]
- **作者**: Juexiao Zhang, Luca Macesanu, Yanheng Zhu, Mohammed K Imam, Yaxi Wang, Greta Perez-Haiek, Prem Sukhadwala, Xinhao Liu, Jing Zhang, Chen Feng
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.0（加权：具身智能 0.3，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《DejaVenu: Metric-Free Dynamic Spatial Memory for Mobile Robots in Changing Environments》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：GOAT-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-term robot autonomy requires spatial memory that persists over time and adapts as the environment changes. Most robotic systems build this memory on dense 3D geometric maps, which are costly to keep semantically up-to-date and degrade as pose and depth errors accumulate over large scenes and long deployments. We argue that precise global geometry as spatial memory is no longer a prerequisite: with today's open-vocabulary perception, vision-language understanding, and learned navigation policies, a memory carefully organized in feature space can be an effective format of robot's spatial memory, and an even better one for long-term deployment in dynamic environments. We present DejaVenu, a metric-free dynamic spatial memory built solely from RGB observations. DejaVenu incrementally consolidates visual experiences into a set of semantic place cells that encode places and associated objects as compact visual-semantic representations. These cells form a graph-structured memory that supports efficient and localized recall, update, and forgetting without expensive global re-mapping or dense semantic-geometric integration. We also introduce DejaZoo, a real-world benchmark of 12 scenes traversed repeatedly with scripted object additions, removals, and relocations. On DejaZoo, DejaVenu outperforms eleven geometric and topological memories in change-aware object state estimation by 14.3 F1 points, with the best retrieval accuracy among RGB-only methods. It also matches memories built from ground-truth depth and pose on GOAT-Bench and, in real-world navigation, improves three navigation policies on two robots.

</details>

---

### [[20_Research/Papers/强化学习/DOLA_Latent_Action_Representation_Learning_from_Delta_Observations|DOLA: Latent Action Representation Learning from Delta Observations]]

![[assets/2612.06391_figure.png|800]]

- **arXiv**: [2612.06391](https://arxiv.org/abs/2612.06391)
- **PDF**: https://arxiv.org/pdf/2612.06391
- **详细分析**: [[20_Research/Papers/强化学习/DOLA_Latent_Action_Representation_Learning_from_Delta_Observations|DOLA: Latent Action Representation Learning from Delta Observations]]
- **作者**: Zichen Jeff Cui, Gaoyue Zhou, Pierrick Rugery, Hengkai Pan, Bowen Tan, Yann LeCun, Lerrel Pinto
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 世界模型, 具身智能, 强化学习
- **相关性评分**: 1.32（加权：具身智能 0.3，强化学习 0.16，世界模型 0.36，机器人 0.5）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《DOLA: Latent Action Representation Learning from Delta Observations》归入 机器人、世界模型、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、世界模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AdaWorld, ResNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Latent action models aim to learn action representations from video, enabling visuomotor learning beyond action-labeled demonstrations. Since actions cause state changes, their representations should reflect the visual changes they produce. We present DOLA (Delta-Observation Latent Actions), which builds this prior into a jointly learned visual encoder and inverse dynamics model: latent actions are constructed from differences between consecutive observation embeddings, with autoregressive forward prediction and action grounding shaping the representation. We then evaluate latent action models as action representation learners using two standard measures: linear probing of frozen representations, and downstream task performance of policies trained in latent action space. On simulated benchmarks, DOLA achieves the lowest linear probe error on three manipulation benchmarks, and strong downstream policy performance across all four environments, using less than 7% of the parameters of the strongest baseline. Trained on unpaired demonstrations from two robot embodiments, DOLA learns shared action structure that supports cross-embodiment transfer. On a real Franka arm, a single model trained on random task-agnostic calibration data enables zero-shot execution of generated video plans across diverse manipulation tasks, including language-conditioned object pickup in clutter. Videos are available at https://dola-ssl.github.io

</details>

---
