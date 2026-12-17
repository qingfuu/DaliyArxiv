# cs.CV | Computer Vision and Pattern Recognition | 2026-12-16

#arxiv #ComputerScience

**论文数**: 17

### [[20_Research/Papers/具身智能/NavMoments_Benchmarking_Open-World_Navigation_Reasoning_in_Vision-Language_Models|NavMoments: Benchmarking Open-World Navigation Reasoning in Vision-Language Models]]

![[assets/2612.25045_figure.png|800]]

- **arXiv**: [2612.25045](https://arxiv.org/abs/2612.25045)
- **PDF**: https://arxiv.org/pdf/2612.25045
- **详细分析**: [[20_Research/Papers/具身智能/NavMoments_Benchmarking_Open-World_Navigation_Reasoning_in_Vision-Language_Models|NavMoments: Benchmarking Open-World Navigation Reasoning in Vision-Language Models]]
- **作者**: Zeyu Jiang, Xinhao Liu, Yubin Kuang, Yunsheng Tian, Jiayuan Mao, Jitendra Malik, Chen Feng
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《NavMoments: Benchmarking Open-World Navigation Reasoning in Vision-Language Models》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：EPIC-Bench, EgoPathBench, NavBench, Open-World, UrbanVideo-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language models (VLMs) are increasingly used for robot navigation, yet evaluating them in the open world remains difficult: indoor simulations lack real-world visual complexity, real-robot trials are costly to scale, and episode-level success rates hide individual decision errors. We introduce NavMoments, a benchmark that decomposes navigation into step-level decisions across three core questions: where the robot can go now, where it should go next, and whether it remains on track. NavMoments spans six tasks and over 10K questions drawn from both real-world recordings and indoor simulators. To evaluate open-ended path planning without relying on reference trajectories, we annotate about 20K real frames with layered image-space masks of traversable terrain, embodiment-specific obstacles, and occluded ground. Evaluating sixteen proprietary and open-weight VLMs, we find that while simulation broadly preserves model rankings, it obscures critical failure modes that emerge on real footage. In real scenes, only six models outperform image-blind baselines across all tasks, and the strongest open-weight models still trail leading proprietary ones by 14 to 38 percentage points. Even the top-performing models frequently fail on partially occluded paths and need an estimated 6 to 110 seconds per decision, highlighting challenges in accurate open-world reasoning and real-time deployment.

</details>

---

### [[20_Research/Papers/具身智能/Hierarchical_Policy_Learning_for_Dexterous_Manipulation_Status_and_Future|Hierarchical Policy Learning for Dexterous Manipulation: Status and Future]]

![[assets/2612.24999_first_page.png|800]]

- **arXiv**: [2612.24999](https://arxiv.org/abs/2612.24999)
- **PDF**: https://arxiv.org/pdf/2612.24999
- **详细分析**: [[20_Research/Papers/具身智能/Hierarchical_Policy_Learning_for_Dexterous_Manipulation_Status_and_Future|Hierarchical Policy Learning for Dexterous Manipulation: Status and Future]]
- **作者**: Yunsong Zhou, Kailin Li, Xiaosong Jia, Xuekun Jiang, Hangxu Liu, Chaojian Shi, Kaipeng Fang, Jinchuan Shi, Kaifeng Zhang, Yunzhe Pan, Guanqi He, Xinyu Chen...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 3.6（加权：具身智能 2.7，强化学习 0.2，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Hierarchical Policy Learning for Dexterous Manipulation: Status and Future》归入 具身智能、机器人、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DexGraspNet, DexGraspVLA, UniDex-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and existing surveys have rarely examined them from a system perspective. This survey divides a dexterous manipulation system into System~2 for task decision-making, System~1 for motion generation, and System~0 for contact execution. We review representative methods at each layer and the interfaces linking adjacent layers, then examine how task annotations, motion trajectories and contact data support training at each layer. On this basis, we put forward three views: a dexterous manipulation system should be layered by responsibility and feedback-loop structure, with System~1 and System~0 separated by the interaction-feedback loop and System~2 and System~1 separated by responsibility; the capability bottleneck of dexterous manipulation is moving down from task understanding at the upper layers to contact execution at the lowest layer; and contact data will become the key resource constraining further progress. Finally, we discuss the construction of a reusable contact-execution layer and the corresponding data and evaluation infrastructure, with the aim of informing future research.

</details>

---

### [[20_Research/Papers/具身智能/Anneal_Hand_Pose,_Camera_Trajectory,_and_Action_Language_from_a_Single_World_Model_for_Egocentric_Video|Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video]]

![[assets/2612.24835_figure.png|800]]

- **arXiv**: [2612.24835](https://arxiv.org/abs/2612.24835)
- **PDF**: https://arxiv.org/pdf/2612.24835
- **详细分析**: [[20_Research/Papers/具身智能/Anneal_Hand_Pose,_Camera_Trajectory,_and_Action_Language_from_a_Single_World_Model_for_Egocentric_Video|Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video]]
- **作者**: Pingxin Ku, Runze Lv, Siyuan Chen, Jiahong Zhang, Irvine Lu, Xinlei Yi
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人
- **相关性评分**: 2.4（加权：具身智能 0.9，世界模型 0.8，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video》归入 具身智能、世界模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：AnnealBench, WGO-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with per-hand action language on the same timeline. Existing multi-model pipelines chain independent detectors, SLAM, depth estimators, and VLMs that compound occlusion dropouts, scale drift, and cross-modal desynchronization. We present Anneal, a unified egocentric video annotator built by parameter-efficient adaptation of a single frozen Cosmos 3 Mixture-of-Transformers (MoT) world model to predict action language, bimanual 3D hand pose, and metric head-camera trajectory at once across monocular and synchronized stereo RGB streams. Processing a video clip at a time in one pass amortizes the 15.2B backbone into 6.7 s per 16-second clip on one GPU via deterministic single-forward action readout, while bidirectional temporal context and pretrained world priors provide implicit infilling against occlusion without any hand detector. The generation tower regresses continuous 3D hand skeletons and metric camera motion with camera-intrinsics conditioning; the understanding tower emits untimed macro activities interleaved with dual-slot per-hand timelines. Across ARCTIC, HOT3D, and EgoStandard, Anneal achieves 1.000 / 0.992 / 1.000 hand frame accuracy, 15.33 / 15.22 / 9.19 mm penalized 3D pose error (MP-p), and native metric camera trajectories (0.941 / 0.987 arc-length ratio; 14.4 and 13.3 mm translation RPE with lightweight KLT bundle adjustment). We introduce AnnealBench (49 egocentric manipulation clips), where Anneal scores 69.33 overall (+7.47 over unadapted Cosmos 3, comparable to GPT-6.3 Astra at 72.39, with top 0.820 transition precision). Scaling training data to 20,000 hours cuts wrist error by 61% (57.9 to 22.5 mm) and finger error by 48% (12.7 to 6.6 mm) log-linearly without saturation.

</details>

---

### [[20_Research/Papers/具身智能/RoboTouch_Benchmarking_the_Robustness_of_Visuo-Tactile_Manipulation_under_Tactile_Observation_Failures|RoboTouch: Benchmarking the Robustness of Visuo-Tactile Manipulation under Tactile Observation Failures]]

![[assets/2612.24575_figure.png|800]]

- **arXiv**: [2612.24575](https://arxiv.org/abs/2612.24575)
- **PDF**: https://arxiv.org/pdf/2612.24575
- **详细分析**: [[20_Research/Papers/具身智能/RoboTouch_Benchmarking_the_Robustness_of_Visuo-Tactile_Manipulation_under_Tactile_Observation_Failures|RoboTouch: Benchmarking the Robustness of Visuo-Tactile Manipulation under Tactile Observation Failures]]
- **作者**: Lei Yang, Ziyang Liu, Ziying Song, Lei Ye, Jiangtao Su, Zhuoran Xu, Jian Jin, Zhengxian Chen, Shaoqing Xu, Yulu Gao, Haibao Yu, Yuanpei Chen
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Robotics

#### 研究背景与动机

《RoboTouch: Benchmarking the Robustness of Visuo-Tactile Manipulation under Tactile Observation Failures》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：HT-Bench, ImageNet, MultiBench, MuteBench, SoftVTBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Tactile sensing is essential for precise robotic manipulation, and vision-tactile models have recently made substantial progress on contact-rich tasks. However, tactile sensors operate at the physical contact interface and are prone to wear, contamination, signal delays, and channel misassignment, which often produce no obviously abnormal signals. Existing benchmarks primarily focus on performance under ideal tactile conditions, leaving robustness to tactile failures insufficiently explored. To this end, we introduce RoboTouch, a tactile robustness benchmark for vision-tactile manipulation. Grounded in real sensing and deployment failure mechanisms, RoboTouch defines 14 controlled tactile observation faults spanning four dimensions: Observation Availability, Signal Fidelity, Temporal Integrity, and Contextual Consistency. The faults are injected into the model's tactile input without altering the physical task, and four representative vision-tactile models of different types are evaluated in closed loop under a unified protocol. Across eight manipulation tasks and 406 model-task-fault conditions, tactile faults reduce average success by 8.5-41.2% in relative terms and reveal three key observations: (1) unreliable touch may no longer be beneficial, as two models fall below their no-tactile baselines under faults; (2) sensitivity to fault types varies substantially across models, with the most harmful fault ranging from stream absence to signal saturation to stale frames; (3) degradation concentrates in specific tasks, with one model losing 43% of its success on a lifting task but only 2% on an insertion task. Evaluation under ideal tactile conditions alone therefore cannot reflect model reliability. Interactive examples are available on the project page at https://yanglei18.github.io/RoboTouch-Project/. The open-source code is available at https://github.com/yanglei18/RoboTouch.

</details>

---

### [[20_Research/Papers/具身智能/Knowing_Where_to_Go_Generalizing_Mobile_Manipulation_to_Unseen_Environments_from_a_Single_Video|Knowing Where to Go: Generalizing Mobile Manipulation to Unseen Environments from a Single Video]]

![[assets/2612.24470_figure.png|800]]

- **arXiv**: [2612.24470](https://arxiv.org/abs/2612.24470)
- **PDF**: https://arxiv.org/pdf/2612.24470
- **详细分析**: [[20_Research/Papers/具身智能/Knowing_Where_to_Go_Generalizing_Mobile_Manipulation_to_Unseen_Environments_from_a_Single_Video|Knowing Where to Go: Generalizing Mobile Manipulation to Unseen Environments from a Single Video]]
- **作者**: Albert Wilcox, Carl Brander, Isar Meijer, Animesh Garg, Marc Pollefeys, Oier Mees
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.4（加权：具身智能 0.9，大模型 0.2，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Knowing Where to Go: Generalizing Mobile Manipulation to Unseen Environments from a Single Video》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：EBench, GST-Bench, VSI-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A key limitation of current vision-language-action models (VLAs) for mobile manipulation is that even policies that reliably perform a task in familiar environments often fail to generalize to unseen multi-room layouts. We find that providing these policies with oracle spatial guidance largely prevents this degradation. Motivated by this observation, we propose a hierarchical approach in which a high-level policy infers spatial guidance from a single video tour of an unfamiliar environment, enabling a frozen VLA to reuse its navigation and manipulation skills in new layouts. Specifically, we systematically study how to represent the video tour to enable a vision-language model to predict subtasks and the relative locations of navigation targets. We find that the spatial representations that yield the most accurate in-distribution predictions transfer poorly to new environments, whereas explicitly predicting the 3D structure of the environment yields the strongest generalization. Across ten simulated mobile manipulation tasks, our approach more than doubles the performance of two state-of-the-art VLAs, $π_{0.5}$ and XR-1, in our most challenging unseen layouts. With XR-1 as the low-level policy, our approach increases the task success rate from 4.0% to 18.5% and the fraction of completed object placements from 19.5% to 49.6%, matching oracle spatial guidance and more than doubling that of a zero-shot GPT-6 Astra planner. Videos are available at https://pairlab.github.io/know-where-to-go.

</details>

---

### [[20_Research/Papers/具身智能/Embodied-AD_Industrial_Anomaly_Detection_through_Robotic_View_Acquisition|Embodied-AD: Industrial Anomaly Detection through Robotic View Acquisition]]

![[assets/2612.24290_figure.png|800]]

- **arXiv**: [2612.24290](https://arxiv.org/abs/2612.24290)
- **PDF**: https://arxiv.org/pdf/2612.24290
- **详细分析**: [[20_Research/Papers/具身智能/Embodied-AD_Industrial_Anomaly_Detection_through_Robotic_View_Acquisition|Embodied-AD: Industrial Anomaly Detection through Robotic View Acquisition]]
- **作者**: Xi Jiang, Zesheng Yang, Bingzhang Hu, Feng Zheng
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《Embodied-AD: Industrial Anomaly Detection through Robotic View Acquisition》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Anomaly-ShapeNet, MAD-Sim, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Industrial anomaly detection is an important component of industrial automation because it can identify defects after learning only from defect-free products. Most existing methods are nevertheless designed for fixed viewpoints or isolated object scans, which do not reflect how a robot observes products from reachable viewpoints in a cluttered factory scene. We introduce RoboIAD-40, a 40-category simulated benchmark in which a 7-DoF manipulator with a controllable wrist-mounted camera observes industrial objects with subtle defects in a conveyor environment. We further introduce Embodied-AD, a unified framework for passive and active robotic inspection that conditions a 2D feature-reconstruction detector on pose-aligned normal references rendered from 3D Gaussian templates, combining 3D viewpoint consistency with the sensitivity of 2D features to subtle appearance defects. Its passive mode aggregates anomaly evidence across acquired views, while its active mode reuses the same perception stack and additionally selects reachable views through coverage-aware control, pose-conditioned score calibration, and evidence-guided refinement. The passive mode achieves the strongest average performance on four established multi-view benchmarks and leads all evaluated metrics on RoboIAD-40, including 0.899 object AUROC and 0.530 pixel AP, while the active mode reaches 0.919 object AUROC using roughly one third as many views.

</details>

---

### [[20_Research/Papers/具身智能/Agent-Guided_Ensemble_Planning_nuReasoning_Challenge_2026_1st_Place_Solution|Agent-Guided Ensemble Planning: nuReasoning Challenge 2026 1st Place Solution]]

![[assets/2612.24279_figure.png|800]]

- **arXiv**: [2612.24279](https://arxiv.org/abs/2612.24279)
- **PDF**: https://arxiv.org/pdf/2612.24279
- **详细分析**: [[20_Research/Papers/具身智能/Agent-Guided_Ensemble_Planning_nuReasoning_Challenge_2026_1st_Place_Solution|Agent-Guided Ensemble Planning: nuReasoning Challenge 2026 1st Place Solution]]
- **作者**: Weicheng Zheng, Qiao Sun, Bin Zhang, Baoyun Wang, Wenbo Wang, Fei Su, Yin Zhou, Hang Zhao
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 1.7（加权：具身智能 0.9，大模型 0.5，机器人 0.3）
- **关联关键词**: Multimodal, Agent

#### 研究背景与动机

《Agent-Guided Ensemble Planning: nuReasoning Challenge 2026 1st Place Solution》归入 具身智能、大模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：可见文本中未给出明确实验数字或完整对比表。 可见文本中出现的评测对象/数据集包括：VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autonomous driving is multimodal, and modern end-to-end planners, including vision-language-action (VLA) models that write plans as text, output trajectory distributions; yet a vehicle executes one plan, so the core problem is extracting the best one. Pointwise averaging is the natural start: the mean minimizes expected squared error, and averaging across diverse models cancels errors that extra samples from one model cannot. When samples split into distinct maneuvers, such as turning left or right, however, the mean is an unsafe compromise. A coding agent with tools judges such scenes well but writes slower, less human-like plans than the VLAs, so we average VLA samples within a mode and let the agent choose across modes: we pool 64 samples from each of five diverse VLA models, and where the mean is far from every sample, the agent investigates the scene via tool calls to pick one maneuver. This lifts test planning from 0.7845 (greedy) to 0.8292; with expanded VQA training (0.8373), our entry ranks 1st at 0.8312.

</details>

---

### [[20_Research/Papers/具身智能/STAR_Stratified_Invariance_and_Action_Refinement_Empower_Tiny_Policies_to_Rival_Billion-Parameter_VLAs|STAR: Stratified Invariance and Action Refinement Empower Tiny Policies to Rival Billion-Parameter VLAs]]

![[assets/2612.23995_figure.png|800]]

- **arXiv**: [2612.23995](https://arxiv.org/abs/2612.23995)
- **PDF**: https://arxiv.org/pdf/2612.23995
- **详细分析**: [[20_Research/Papers/具身智能/STAR_Stratified_Invariance_and_Action_Refinement_Empower_Tiny_Policies_to_Rival_Billion-Parameter_VLAs|STAR: Stratified Invariance and Action Refinement Empower Tiny Policies to Rival Billion-Parameter VLAs]]
- **作者**: Yukun Zuo, Xinyuan Yuan, Wandong Zhang, Kailun Yang, Zhao Chen, Jie Fu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.2（加权：具身智能 0.9，机器人 0.3）
- **关联关键词**: Multimodal

#### 研究背景与动机

《STAR: Stratified Invariance and Action Refinement Empower Tiny Policies to Rival Billion-Parameter VLAs》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, RIPT-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Billion-parameter vision-language-action (VLA) models demand server GPUs yet degrade under visual shifts, while sub-million-parameter policies fail under appearance changes despite distillation, and augmentation leaves intra-group collapse and action drift unresolved. We present STAR (STratified invariance and Action Refinement), learning robustness from clean demonstrations alone by using each clean view to teach its online-corrupted copy. Stratified Invariance Distillation (SID) aligns clean and corrupted pre-fusion features with task-camera-stratified variance and covariance penalties to prevent collapse. Self-Distilled Action Refinement (SDAR) refines action chunks through cross-attention over unpooled spatial maps and distills stop-gradient clean actions into corrupted ones before and after refinement. Trained from scratch on LIBERO, STAR-0.5M (0.59M, 4.28 ms) reaches 96.45% clean and 65.95% LIBERO-Plus success, beating MINERVA-0.5M by 29.50 points and every unified 7B VLA on Plus, while STAR-5M (4.96M) reaches 97.80% clean and 66.88% perturbed success, surpassing four-checkpoint RL-tuned RIPT-VLA.

</details>

---

### [[20_Research/Papers/具身智能/Control_First,_Robustness_Next_Decoupled_Representation_Learning_for_Visual_RL_Generalization|Control First, Robustness Next: Decoupled Representation Learning for Visual RL Generalization]]

![[assets/2612.23883_figure.png|800]]

- **arXiv**: [2612.23883](https://arxiv.org/abs/2612.23883)
- **PDF**: https://arxiv.org/pdf/2612.23883
- **详细分析**: [[20_Research/Papers/具身智能/Control_First,_Robustness_Next_Decoupled_Representation_Learning_for_Visual_RL_Generalization|Control First, Robustness Next: Decoupled Representation Learning for Visual RL Generalization]]
- **作者**: Chanyong Heo, Hyelyn Jeong, Jongchan Park, Seungjun Oh, Yusung Kim
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 1.62（加权：具身智能 0.6，强化学习 0.36，世界模型 0.16，机器人 0.5）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Control First, Robustness Next: Decoupled Representation Learning for Visual RL Generalization》归入 具身智能、机器人、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：SimGRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Visual reinforcement learning (RL) is promising for real-world problems such as autonomous driving, robotic locomotion, and manipulation, but remains highly vulnerable to visual distribution shifts between training and deployment. Existing methods improve robustness through Q-consistency regularization, masking, and auxiliary objectives, yet most of them follow a coupled representation learning paradigm in which control-oriented and robustness-oriented representation learning are jointly optimized within the same training framework. We argue that this coupled structure can introduce harmful interference between control learning and robustness learning, degrading original-environment control performance and limiting generalization under visual shifts. To address this issue, we propose Separate Then Align Representations (STAR), which reformulates visual RL generalization as a problem of decoupled representation learning. Specifically, we first learn a control-relevant reference representation through online RL under weak augmentation, and then perform an offline post-representation alignment stage that maps strongly augmented inputs back to this reference representation. Experiments on RL-ViGen benchmarks spanning DMControl and Robosuite show that STAR achieves strong generalization under visual distribution shifts while better preserving performance in the original environment than prior coupled approaches. Our project page is available at https://mark-98.github.io/star-project-page/

</details>

---

### [[20_Research/Papers/强化学习/LargeGS_Efficient_Gaussian_Splatting_Training_for_Large-Scale_UAV_Scene_Reconstruction|LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction]]

![[assets/2612.23870_figure.png|800]]

- **arXiv**: [2612.23870](https://arxiv.org/abs/2612.23870)
- **PDF**: https://arxiv.org/pdf/2612.23870
- **详细分析**: [[20_Research/Papers/强化学习/LargeGS_Efficient_Gaussian_Splatting_Training_for_Large-Scale_UAV_Scene_Reconstruction|LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction]]
- **作者**: Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu
- **cs 子类**: cs.CV, cs.GR, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: RL, ComputerVision

#### 研究背景与动机

《LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Aerial surveys acquired by unmanned aerial vehicles (UAVs) can contain thousands of overlapping photographs. Reconstructing a large scene from these images with 3D Gaussian splatting enables interactive inspection from new viewpoints, but training can exceed the memory of a single graphics processing unit (GPU). Keeping appearance parameters and optimizer states in host memory alleviates this constraint at the cost of frequent data transfers and repeated copying. We propose LargeGS, a view-adaptive training pipeline that uses the Gaussians selected for each camera to organize appearance transfers and size temporary rendering buffers. Within this pipeline, a factored spherical harmonic gradient representation allows the host optimizer to update 48 color coefficients per Gaussian from six values per view. During density control, a lineage-based refinement algorithm tracks how Gaussians inherit appearance and rebuilds the higher-order appearance tables only once per refinement event. We evaluated LargeGS on two real UAV surveys from Mill19 and four synthetic configurations from MatrixCity. LargeGS trained 1.53 to 2.11 times as fast as a baseline using the same host offloading policy. Both systems produced similar image quality on held-out views. On Mill19 Building, training time fell from 59.7 to 28.3 minutes while mean peak GPU memory remained below 4.3 GiB. The number of Gaussians selected for individual cameras varied ninefold within this survey, even at a fixed resolution. This variation helps explain why the total population alone cannot predict the communication required for a view. On the larger synthetic aerial scene, LargeGS trained a model with 29.9 million Gaussians on a workstation where GPU-only training ran out of memory, at the cost of higher host memory use than the offloaded baseline.

</details>

---

### [[20_Research/Papers/机器人/XRetarget_Cross-Robot_Humanoid_Motion_Retargeting_via_Transfer_of_Link_Orientations_and_Foot-Contact_Timing|XRetarget: Cross-Robot Humanoid Motion Retargeting via Transfer of Link Orientations and Foot-Contact Timing]]

![[assets/2612.23821_figure.png|800]]

- **arXiv**: [2612.23821](https://arxiv.org/abs/2612.23821)
- **PDF**: https://arxiv.org/pdf/2612.23821
- **详细分析**: [[20_Research/Papers/机器人/XRetarget_Cross-Robot_Humanoid_Motion_Retargeting_via_Transfer_of_Link_Orientations_and_Foot-Contact_Timing|XRetarget: Cross-Robot Humanoid Motion Retargeting via Transfer of Link Orientations and Foot-Contact Timing]]
- **作者**: Yu Du, Huaijin Pi, Peng Zhang, Renjiao Yi, Ruizhen Hu, Shanshan Li, Kai Xu
- **cs 子类**: cs.CV, cs.GR, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 3.4（加权：具身智能 1.5，机器人 1.9）
- **关联关键词**: Robotics

#### 研究背景与动机

《XRetarget: Cross-Robot Humanoid Motion Retargeting via Transfer of Link Orientations and Foot-Contact Timing》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Computer Vision and Pattern Recognition 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot-to-robot motion retargeting adapts existing humanoid motions to robots with different body proportions and kinematic structures. Existing methods typically scale source keypoint positions by the relative robot sizes and fit the target pose to them through inverse kinematics. However, these positions depend on the source robot's link lengths and proportions, so fitting them can conflict with the target's geometric constraints, causing ground penetration and self-collision. Our key insight is that link orientations provide posture references, while geometric constraints guide how these references are realized on the target robot. Based on this insight, we introduce XRetarget, an orientation-based method for robot-to-robot motion retargeting. Specifically, we transfer link orientations and foot-contact timing to preserve the source posture and support pattern. These references are fitted by trajectory optimization under hard ground-clearance, self-collision, and joint-limit constraints, allowing link positions and footholds to adapt to the target robot. Across 1020 transfers among six humanoid robots, XRetarget improves geometric validity over five baselines, reduces foot skating, and achieves the lowest root-relative body-position error against Unitree's curated references. We further evaluate motions retargeted from different robots by training tracking policies and deploying them on a physical Unitree G1, demonstrating the generality and effectiveness of our method.

</details>

---

### [[20_Research/Papers/具身智能/Rotation-Aware_UAV_Thermal_Geo-localization_with_Uncertainty-Guided_Heading_Search|Rotation-Aware UAV Thermal Geo-localization with Uncertainty-Guided Heading Search]]

![[assets/2612.23820_figure.png|800]]

- **arXiv**: [2612.23820](https://arxiv.org/abs/2612.23820)
- **PDF**: https://arxiv.org/pdf/2612.23820
- **详细分析**: [[20_Research/Papers/具身智能/Rotation-Aware_UAV_Thermal_Geo-localization_with_Uncertainty-Guided_Heading_Search|Rotation-Aware UAV Thermal Geo-localization with Uncertainty-Guided Heading Search]]
- **作者**: Jiuhong Xiao, Ning Zhang, Adrian Bojko, Giuseppe Loianno
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.2（加权：具身智能 0.3，机器人 0.9）
- **关联关键词**: EmbodiedAI, ComputerVision, Systems

#### 研究背景与动机

《Rotation-Aware UAV Thermal Geo-localization with Uncertainty-Guided Heading Search》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Thermal geo-localization enables Unmanned Aerial Vehicles (UAVs) to navigate without a Global Navigation Satellite System (GNSS) during daytime and nighttime. Matching thermal images to a satellite crop requires heading pre-alignment and failure detection. We present RotSTHN, a rotation-aware deep homography estimator whose architecture tolerates heading errors on low-contrast, textureless terrain far beyond those covered by existing methods. We further introduce Rotation-Aware Test-Time Augmentation (RotTTA), which extends this tolerance to arbitrary headings: we define multiple candidate headings, rotate the satellite crop to each of them, keep the least uncertain match, and calibrate the rejection threshold in a data-driven manner. For failure detection, the same uncertainty rejects unreliable matches, and a $χ^2$ test against a Kalman filter's prediction removes the remaining outliers. In replays of nine recorded flights with two different thermal cameras, during the day and at night, accepted matches have a mean error of $5.7$-$27.4$m. When heading errors up to $\pm180^\circ$ and odometry drift up to $3\%$ are injected on four of them, and each estimate determines where the next match searches, the system localizes reliably without losing track. Under these challenging conditions, it achieves a $51$--$93\%$ lower mean error than the state-of-the-art solution at $\pm180^\circ$.

</details>

---

### [[20_Research/Papers/大模型/Knowing_How_Far_Is_Not_Knowing_Which_Way_Robotics_Progress_Ranking_Model_for_Test-Time_Steering|Knowing How Far Is Not Knowing Which Way: Robotics Progress Ranking Model for Test-Time Steering]]

![[assets/2612.23627_first_page.png|800]]

- **arXiv**: [2612.23627](https://arxiv.org/abs/2612.23627)
- **PDF**: https://arxiv.org/pdf/2612.23627
- **详细分析**: [[20_Research/Papers/大模型/Knowing_How_Far_Is_Not_Knowing_Which_Way_Robotics_Progress_Ranking_Model_for_Test-Time_Steering|Knowing How Far Is Not Knowing Which Way: Robotics Progress Ranking Model for Test-Time Steering]]
- **作者**: Wenqi Wang, Runze Li, Sergio Arnaud, Yuwen Tan, Yunhan Zhao, Yilin Wang, Franziska Meier, Yuchi Liu, Kate Saenko, Boqing Gong
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型, 世界模型
- **相关性评分**: 2.0（加权：具身智能 0.3，大模型 0.2，世界模型 0.2，机器人 1.3）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Knowing How Far Is Not Knowing Which Way: Robotics Progress Ranking Model for Test-Time Steering》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Despite strong manipulation performance, generative robot policies remain vulnerable at test time to subtle sampling deviations that compound into task failure. Test-time steering mitigates these errors without retraining by rolling out candidate actions in a simulator or world model and scoring predicted futures with a progress model. However, we identify a fundamental granularity mismatch: most existing progress models estimate global trajectory advancement, yet struggle to discriminate among local candidate rollouts branching from a shared history. To bridge this gap, we introduce Robotics Progress Ranking Model (RoboPRM), an architecture-agnostic framework unifying global progress estimation with fine-grained local candidate ranking. The key to RoboPRM is to align training with test-time behavior; we therefore branch from intermediate demonstration states and perturb actions across multiple scales to synthesize counterfactual rollouts labeled by simulator subgoal outcomes. We validate RoboPRM on both a vision-language model and a lightweight video-latent Q-Former. RoboPRM improves local ranking accuracy over the best existing progress model by 15.7 points on LIBERO and, as a plug-and-play scorer, raises closed-loop success rates of diverse policies across LIBERO, LIBERO-Plus, and RoboTwin 2.0 by up to 7.2 points.

</details>

---

### [[20_Research/Papers/具身智能/A_Few_Minutes_of_Robot_Motion_Make_Location_Words_Usable_for_a_VLA|A Few Minutes of Robot Motion Make Location Words Usable for a VLA]]

![[assets/2612.23524_figure.png|800]]

- **arXiv**: [2612.23524](https://arxiv.org/abs/2612.23524)
- **PDF**: https://arxiv.org/pdf/2612.23524
- **详细分析**: [[20_Research/Papers/具身智能/A_Few_Minutes_of_Robot_Motion_Make_Location_Words_Usable_for_a_VLA|A Few Minutes of Robot Motion Make Location Words Usable for a VLA]]
- **作者**: Zhengcheng Shen, Florian Fleckner, Volodymyr Shcherbyna, Jiaming Wang, Jens Lambrecht, Linh Kästner
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.2（加权：具身智能 2.1，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《A Few Minutes of Robot Motion Make Location Words Usable for a VLA》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Cross-VLA, SimVLA, TraceVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies fine-tuned on LIBERO-Object clear nearly every benchmark episode, yet each target item starts at almost the same table coordinate across its demonstrations, so a policy can memorize where to go without locating what to pick. When object positions swap, the released SimVLA and VLA-Adapter-Pro solve none of 400 test episodes, and SimVLA drives back to the target's training spot in 90.8% of trials (route replay). We address this shortcut without new human demonstrations by pairing two low-cost remedies. First, our location inputs give the policy gripper-relative direction words, which SAM 2 and depth compute from a single operator mark drawn at the beginning of the task, together with a camera crop that moves with the gripper to hide global table coordinates. Second, a scripted robot records 18 minutes of contact-free approaches and carries with no grasps. Neither remedy works alone. On SimVLA, motion data alone reach 0.4% swap success and location inputs reach 12.0%, whereas combining them reaches 67.8% (and pointing the words at a distractor redirects the hand in 81.2% of trials). When a motion planner brings the hand within 6 cm of the target, untouched SimVLA already grasps 78.2% (so the shortcut sits mainly in the reach), while our recipe further raises near-target grasping to 93.5%. Applied without new human grasps, the combined recipe lifts VLA-Adapter-Pro to 48.5% and fine-tuned $π_{0.5}$ to 83.2% on the swap (97.0% in domain on $π_{0.5}$), and location inputs lift physical hover grasping from 0.0% to 40.0% on a Franka arm.

</details>

---

### [[20_Research/Papers/具身智能/SceneFields_Fast_Scene_Representation_for_Robotic_Manipulation|SceneFields: Fast Scene Representation for Robotic Manipulation]]

![[assets/2612.23382_figure.png|800]]

- **arXiv**: [2612.23382](https://arxiv.org/abs/2612.23382)
- **PDF**: https://arxiv.org/pdf/2612.23382
- **详细分析**: [[20_Research/Papers/具身智能/SceneFields_Fast_Scene_Representation_for_Robotic_Manipulation|SceneFields: Fast Scene Representation for Robotic Manipulation]]
- **作者**: Balakumar Sundaralingam, Adithyavairavan Murali, Stan Birchfield
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.0（加权：具身智能 1.5，机器人 1.5）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《SceneFields: Fast Scene Representation for Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic manipulation needs low-latency perception that provides detailed object geometry for contact-rich tasks and collision fields for motion planning. We present SceneFields, which combines a unified perception network with a shared geometric map. A compact network with 12 million parameters, trained from scratch using commercially usable data, jointly estimates stereo depth, detects objects, and segments objects and the robot. These predictions are fused across views and time into a sparse, instance-labeled truncated signed distance field (TSDF). The shared map provides object point clouds for grasp generation and task-conditioned Euclidean signed distance fields (ESDFs) for motion planning. Choosing TSDF and ESDF resolutions independently preserves fine object geometry while controlling collision-field update cost. At 848x480, joint network inference takes a median of 4.12ms on an RTX 5090, comparable to LAS2-H's stereo estimation alone. At matched 5mm TSDF and ESDF resolutions, mapping is 3.6x faster than nvblox. Fine TSDF samples achieve grasp scores close to depth-cloud inputs. We demonstrate the integrated pipeline in real-robot pick-and-drop tasks, with an average latency of 9.73ms from available stereo images to a collision distance field on an RTX 6000 Ada. Project website: https://research.nvidia.com/labs/lpr/scenefields/.

</details>

---

### [[20_Research/Papers/具身智能/RoboWorld4D_A_Coherent_4D_World_Model_Toward_Real-Time_Scene_Forecasting_for_Robotic_Manipulation|RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation]]

![[assets/2612.23210_figure.png|800]]

- **arXiv**: [2612.23210](https://arxiv.org/abs/2612.23210)
- **PDF**: https://arxiv.org/pdf/2612.23210
- **详细分析**: [[20_Research/Papers/具身智能/RoboWorld4D_A_Coherent_4D_World_Model_Toward_Real-Time_Scene_Forecasting_for_Robotic_Manipulation|RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation]]
- **作者**: Penglin Li, Weihang Li, Wanli Ma, Qizhen Ying, Yuan Feng, Brian Sheil, Guangming Wang, Benjamin Busam
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 3.6（加权：具身智能 1.5，世界模型 1，机器人 1.1）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PointWorld, Real-World, UniVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Predictive world models for robotic manipulation face a trade-off between computational cost and physical fidelity. While generative video and latent models require heavy computation and lack metric 3D precision, point-based approaches either compute dense flow across static backgrounds or track isolated query points without capturing the coherent motion of interacting scenes. We introduce RoboWorld4D, a 4D world model that predicts metric 3D scene motion at arbitrary query locations in a single feed-forward pass. By separating scene encoding from trajectory decoding, RoboWorld4D focuses computation selectively on interacting bodies. To capture the intrinsic co-motion of the physical world without object masks, we introduce Rigid Motion Coupling (RMC), which estimates pairwise motion affinities and pulls point predictions towards shared rigid motions via differentiable registration. RoboWorld4D integrates physically coherent trajectories as an explicit 3D goal flow to guide a closed-loop action policy. Across simulation benchmarks, RoboWorld4D achieves success rates of 96.1% on LIBERO and 87.2% on ManiSkill3 while running nearly 20$\times$ faster than Diffusion Transformer-based baselines. On a Franka arm, RoboWorld4D turns coherent 3D scene forecasts into real-time guidance at 10 Hz, outperforming the evaluated real-world baselines in success rate and efficiency, with a success rate exceeding that of the Diffusion-Transformer baseline by over 2$\times$. Project page: https://cnlintum.github.io/RoboWorld4D/

</details>

---

### [[20_Research/Papers/具身智能/What_Should_a_Planner_Tell_an_Action_Model_An_Empirical_Study_of_Context_Conditioning_in_Vision-Language-Action_Models|What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models]]

![[assets/2612.23105_first_page.png|800]]

- **arXiv**: [2612.23105](https://arxiv.org/abs/2612.23105)
- **PDF**: https://arxiv.org/pdf/2612.23105
- **详细分析**: [[20_Research/Papers/具身智能/What_Should_a_Planner_Tell_an_Action_Model_An_Empirical_Study_of_Context_Conditioning_in_Vision-Language-Action_Models|What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models]]
- **作者**: Shuai Liu, Jiawei Gu, Li Siyao, Lingdong Kong, Jingkang Yang, Ziwei Liu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.6（加权：具身智能 1.8，大模型 0.3，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Computer Vision and Pattern Recognition 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In agentic robotic systems, a vision-language model (VLM) planner can call a vision-language-action (VLA) model as a tool to execute instructions. This division of labor raises a natural question: what should the VLM tell the VLA? Existing work shows that added text can help, but bundles text cues, phrasings, and training recipes together without isolating what actually matters. To uncover the properties of context conditioning in VLAs, we decompose context into four levels (perception, knowledge, memory, and prediction) and vary one factor at a time across six VLA families and three benchmarks through controlled experiments. Across the tested settings, we find that (1) visible details fail and only unobserved information helps when trained in, (2) VLAs encode useless text anyway, with layer-wise probing showing even zero-gain text carried into action prediction, (3) redundant context is not free, as longer rewrites and alternative formats add no consistent gain, yet success can still drop by up to 91 points when it is removed, and (4) in our main comparison on seven RoboMME tasks, training VLAs on full outputs from 9B and 27B planners improves success by 15 to 35 points over instruction only. When only the current subgoal is passed, VLAs trained on ground-truth subgoals also benefit from both planners. These findings suggest passing concise, action-relevant information the policy cannot see or infer and matching training to the context provided at deployment.

</details>

---
