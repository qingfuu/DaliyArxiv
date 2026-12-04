# cs.CV | Computer Vision and Pattern Recognition | 2026-12-03

#arxiv #ComputerScience

**论文数**: 17

### [[20_Research/Papers/具身智能/EgoCo_From_Egocentric_Perception_to_Object-Centric_Collaborative_Carrying|EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying]]

![[assets/2612.04361_figure.png|800]]

- **arXiv**: [2612.04361](https://arxiv.org/abs/2612.04361)
- **PDF**: https://arxiv.org/pdf/2612.04361
- **详细分析**: [[20_Research/Papers/具身智能/EgoCo_From_Egocentric_Perception_to_Object-Centric_Collaborative_Carrying|EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying]]
- **作者**: Qixin Xiao, Zhengjie Xu, Ye Li, Haochen Liu, Stella X. Yu
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能, 世界模型
- **相关性评分**: 1.32（加权：具身智能 0.3，强化学习 0.36，世界模型 0.16，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying》归入 机器人、强化学习、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：KinCo-RL, MARL, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Two humanoids carrying a long object through unfamiliar rooms must navigate narrow passages, coordinate their motions, and maintain stable support. Existing methods typically rely on external tracking or prescribed motion guidance. We propose EgoCo, a hierarchical framework that organizes navigation and coordination around the shared object using onboard LiDAR, proprioception, and inter-robot communication. A situation-centric planner selects object waypoints from egocentric perception through privileged imitation and reinforcement learning, without requiring a prior map or route. For coordination, Kinematic-Consensus RL combines object-motion proposals and uses rigid-body kinematics to derive compatible robot commands, with learned corrections for slippage and tracking errors. A low-level controller trained for carrying executes these commands while maintaining balance and steady load support. Experiments on 2,000 simulated routes across ten multi-room layouts, together with real-world deployment on two Unitree G1 humanoids, demonstrate the effectiveness of EgoCo without external tracking.

</details>

---

### [[20_Research/Papers/世界模型/DoomShift_How_Much_Adaptation_Do_World_Models_Need_Under_Domain_Shift|DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?]]

![[assets/2612.04225_figure.png|800]]

- **arXiv**: [2612.04225](https://arxiv.org/abs/2612.04225)
- **PDF**: https://arxiv.org/pdf/2612.04225
- **详细分析**: [[20_Research/Papers/世界模型/DoomShift_How_Much_Adaptation_Do_World_Models_Need_Under_Domain_Shift|DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?]]
- **作者**: Rohan Nagabhirava, Keerthana Chirumamilla, Changliu Liu
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: WorldModel, ComputerVision

#### 研究背景与动机

《DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?》归入 世界模型、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AdaWorld, U-Net, XEWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models have become capable simulators, but they are evaluated almost exclusively on held-out rollouts from the domain they were trained on. A small domain shift, such as a new map of the same game, lighting, textures or enemies, can make their outputs drift even when the underlying physics and game engine are unchanged. With DoomShift, a controlled version of this shift in Doom, we measure what breaks and how much adaptation is needed to repair it. We train three diffusion backbones, initialized from pretrained diffusion image models, on four Doom maps and evaluate them on 13 unseen maps. All three preserve their response to controls but fail to reproduce the new scene: scene PSNR drops by 2.8-3.3 dB and LPIPS rises by 0.126-0.145 across the three backbones. This consistent gap shows that action-conditioned behavior transfers more reliably than scene appearance, independent of architecture or model scale. Yet the lost appearance is relatively cheap to recover: rank-16 adapters trained on only eight episodes with 2% of the original training updates recover 72-76% of the LPIPS rise and about half of the lost PSNR. Together, these results suggest that adapting a world model to a new environment may require restoring the scene's appearance rather than relearning the underlying game.

</details>

---

### [[20_Research/Papers/具身智能/SpatioSight_From_Motion_Intent_to_Spatially_Informed_Flight_Actions_for_Aerial_Vision-Language_Navigation|SpatioSight: From Motion Intent to Spatially Informed Flight Actions for Aerial Vision-Language Navigation]]

![[assets/2612.04110_figure.png|800]]

- **arXiv**: [2612.04110](https://arxiv.org/abs/2612.04110)
- **PDF**: https://arxiv.org/pdf/2612.04110
- **详细分析**: [[20_Research/Papers/具身智能/SpatioSight_From_Motion_Intent_to_Spatially_Informed_Flight_Actions_for_Aerial_Vision-Language_Navigation|SpatioSight: From Motion Intent to Spatially Informed Flight Actions for Aerial Vision-Language Navigation]]
- **作者**: Zhen Li, Zhongrui You, Junli Liu, Bin Zhao, Zhigang Wang, Xuelong Li
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 1.6（加权：具身智能 0.9，世界模型 0.2，机器人 0.5）
- **关联关键词**: Multimodal, EmbodiedAI, RL

#### 研究背景与动机

《SpatioSight: From Motion Intent to Spatially Informed Flight Actions for Aerial Vision-Language Navigation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AeroVLA, GeoVLA, IndoorUAV-VLA, Real-World, SpatialVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Aerial vision-language navigation requires a UAV to translate high-level task intent into 3D actions as motion continuously changes its pose and observation. Direct-prediction vision-language-action models learn spatial regularities implicitly through action supervision, but do not explicitly model the relation between intended motion and subsequent scene geometry. This spatial understanding is particularly important for continuous flight in open 3D space without predefined route-network constraints. We introduce SpatioSight to provide spatial context aligned with intended motion, connecting task understanding and continuous flight through motion-intent-conditioned geometric prediction. The model extracts short-horizon relative motion intent from vision-language context, predicts the corresponding future 3D geometric features with a lightweight spatial world model, and combines these features with semantic context and the current state to generate fine-grained action sequences. Two-stage training separates geometric transition learning from navigation policy adaptation, allowing the policy to use predicted geometry while preserving the learned motion-to-geometry mapping. On IndoorUAV-VLA, OpenFly, and OpenFlyV2, SpatioSight achieves overall success rates of 49.53%, 46.55%, and 60.00%, exceeding the strongest compared baselines by 7.77%, 15.09%, and 21.73%, respectively.

</details>

---

### [[20_Research/Papers/具身智能/PACE_Progress_Actively-internalized_Conditioning_Execution_for_Long-horizon_Manipulation|PACE: Progress Actively-internalized Conditioning Execution for Long-horizon Manipulation]]

![[assets/2612.04051_figure.png|800]]

- **arXiv**: [2612.04051](https://arxiv.org/abs/2612.04051)
- **PDF**: https://arxiv.org/pdf/2612.04051
- **详细分析**: [[20_Research/Papers/具身智能/PACE_Progress_Actively-internalized_Conditioning_Execution_for_Long-horizon_Manipulation|PACE: Progress Actively-internalized Conditioning Execution for Long-horizon Manipulation]]
- **作者**: Fei Ni, Zhuo Chen, Xianze Yao, Zerui Chen, Changrui Chen, Yifu Yuan, Shan Luo, Jianye Hao, Jiankang Deng
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.9（加权：具身智能 1.2，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《PACE: Progress Actively-internalized Conditioning Execution for Long-horizon Manipulation》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EVOLVE-VLA, FPC-VLA, ProgressVLA, Real-World, SeqVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models have made rapid progress in robotic manipulation, yet the policy acts with no sense of the pace at which its own execution unfolds, whether it is advancing, stalling, or has quietly gone wrong, especially for long-horizon tasks. Recent methods supply progress through external reward models or as an auxiliary prediction inside the policy, but the signal runs alongside action generation rather than actively shaping it. Moreover, progress is inherently tied to the terminal state, making estimation fragile when the policy lacks an internal awareness of where the task should end. To this end, we propose PACE, which actively internalizes task progress as a predictive interface bridging commitment and execution, equipping the policy with a calibrated sense of the pace at which it advances toward task completion. Specifically, we first equip the VLA with a foresight anchor, a predicted terminal representation from observation and instruction, from which progress emerges as a geometric projection. Building on this anchor, the model perceives a compact past-present-future progress state capturing how much the last step advanced, how far execution has come, and how far the next step should go. This predicted progress further actively conditions the action decoder to guide the prediction, while the gap between committed and realized increments provides a built-in consistency check for lightweight failure detection. Experiments across LIBERO, SimplerEnv, and real-world single-arm and bimanual platforms show that PACE achieves 98.7% on LIBERO and 74% on real-world manipulation, with consistent gains especially on long-horizon tasks. Robustness and stable generalization across diverse scenarios confirm the advantage of internalizing progress within the policy, validating a calibrated sense of execution pace as an effective paradigm for long-horizon robot control.

</details>

---

### [[20_Research/Papers/具身智能/Robot_Only_Looks_Once_Advancing_ERP-Native_Open-Vocabulary_Panoramic_Referring_Segmentation_for_Embodied_Target_Acquisition_and_Inspection|Robot Only Looks Once: Advancing ERP-Native Open-Vocabulary Panoramic Referring Segmentation for Embodied Target Acquisition and Inspection]]

![[assets/2612.04024_figure.png|800]]

- **arXiv**: [2612.04024](https://arxiv.org/abs/2612.04024)
- **PDF**: https://arxiv.org/pdf/2612.04024
- **详细分析**: [[20_Research/Papers/具身智能/Robot_Only_Looks_Once_Advancing_ERP-Native_Open-Vocabulary_Panoramic_Referring_Segmentation_for_Embodied_Target_Acquisition_and_Inspection|Robot Only Looks Once: Advancing ERP-Native Open-Vocabulary Panoramic Referring Segmentation for Embodied Target Acquisition and Inspection]]
- **作者**: Yunxiao Yang, Kai Luo, Haoran Lin, Di Wen, Ruiping Liu, Kunyu Peng, Kailun Yang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.0（加权：具身智能 1.5，机器人 1.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Robot Only Looks Once: Advancing ERP-Native Open-Vocabulary Panoramic Referring Segmentation for Embodied Target Acquisition and Inspection》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PanoWorld, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Language-guided robotic inspection requires identifying a specific physical target before navigation, yet limited-field-of-view sensing may require exploratory robot motion. A single equirectangular projection (ERP) panorama provides omnidirectional coverage, but pixel-level grounding remains challenging due to instance ambiguity, panoramic geometry, and open-vocabulary generalization. We introduce Robot Only Looks Once (ROLO), a setting for grounding language-referred targets visible in one initial panorama. To enable this setting, we propose OV-PRS, an ERP-native open-vocabulary panoramic referring segmentation framework. OV-PRS integrates a panorama-native vision-language point prior and multi-layer features to guide class-agnostic mask proposals directly in ERP coordinates, followed by dual-path semantic alignment and learned ranking for instance selection. We also construct OV-PanoReferSeg, containing 4,968 panoramas and 11,013 referring instances across 405 categories, with category-disjoint Base, Novel, and OOD partitions. OV-PRS achieves instance-averaged IoUs of 0.7554, 0.5410, and 0.4695 on these partitions, respectively, improving the Base-Novel harmonic mean from 0.5552 to 0.6305 over the baseline. Real-world quadruped experiments demonstrate depth-assisted target localization and target-directed navigation following single-panorama grounding. The project page is at https://cloudtenacity.github.io/ROLO.

</details>

---

### [[20_Research/Papers/具身智能/DuAG_Dual-Path_Hopfield_Attention_Guidance_for_Flow-Based_Vision-Language-Action_Policies|DuAG: Dual-Path Hopfield Attention Guidance for Flow-Based Vision-Language-Action Policies]]

![[assets/2612.03855_figure.png|800]]

- **arXiv**: [2612.03855](https://arxiv.org/abs/2612.03855)
- **PDF**: https://arxiv.org/pdf/2612.03855
- **详细分析**: [[20_Research/Papers/具身智能/DuAG_Dual-Path_Hopfield_Attention_Guidance_for_Flow-Based_Vision-Language-Action_Policies|DuAG: Dual-Path Hopfield Attention Guidance for Flow-Based Vision-Language-Action Policies]]
- **作者**: Kwanjoon Park, Kwanyoung Kim
- **cs 子类**: cs.CV, cs.LG
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.7（加权：具身智能 1.5，机器人 0.2）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《DuAG: Dual-Path Hopfield Attention Guidance for Flow-Based Vision-Language-Action Policies》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Flow-based Vision-Language-Action (VLA) policies generate actions with flow matching, yet their vanilla sampling remains sensitive to variations in instructions, robot states, and observations, often yielding suboptimal actions. Image generators faced the same limitation, which inference-time guidance has addressed, and recent guidance for VLA policies brings this remedy at the cost of additional policy evaluations. In image generation, attention-space guidance avoids this cost by regulating attention as modern Hopfield retrieval, either sparsifying text cross-attention or rebalancing the symmetric and skew-symmetric components of self-attention. However, each method regulates a single attention type, and whether such guidance benefits robot policies remains elusive. Interestingly, we find that VLA policies depart from the image-generation picture: text retrieval benefits from sharpening rather than sparsification, and the asymmetry of self-attention shifts around grasp and release events. Based on these findings, we propose DuAG, a training-free dual-path attention guidance grounded in modern Hopfield retrieval, which sharpens text retrieval in cross-attention and adapts asymmetric interactions in self-attention within a single policy evaluation. In extensive simulations on LIBERO-Plus and SimplerEnv, DuAG consistently improves the success of GR00T N1.7 across language, robot-state, and visual perturbations, and also improves MolmoAct2 on LIBERO-Plus and MolmoSpaces. DuAG further extends to text-to-image generation on SDXL, suggesting that the guidance generalizes across domains.

</details>

---

### [[20_Research/Papers/具身智能/KnowinBrain-1.5_Building_an_Embodied_Vision-Language_Model_through_Supervision_and_Capability_Integration|KnowinBrain-1.5: Building an Embodied Vision-Language Model through Supervision and Capability Integration]]

![[assets/2612.03702_figure.png|800]]

- **arXiv**: [2612.03702](https://arxiv.org/abs/2612.03702)
- **PDF**: https://arxiv.org/pdf/2612.03702
- **详细分析**: [[20_Research/Papers/具身智能/KnowinBrain-1.5_Building_an_Embodied_Vision-Language_Model_through_Supervision_and_Capability_Integration|KnowinBrain-1.5: Building an Embodied Vision-Language Model through Supervision and Capability Integration]]
- **作者**: Tan Su, HaoXiang Yang, Binghui Xie, Yangkai Wei, Ruxin Wang, Bingjie Wang, Xinyi Li, Jinghao Li, Peiran Dong, Tianyi Zhang, Zexi Li, Ruize Gao...
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.8（加权：具身智能 1.2，大模型 0.6）
- **关联关键词**: LLM, Multimodal, EmbodiedAI

#### 研究背景与动机

《KnowinBrain-1.5: Building an Embodied Vision-Language Model through Supervision and Capability Integration》归入 具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ERQA, OpenEQA, RoboVQA, UniEQA, VABench, VSIBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied vision-language tasks require scene question answering, visual reasoning, and spatial grounding. We present KnowinBrain-1.5, built on Qwen3-VL-8B-Instruct, along with its training and evaluation recipe. We first train a shared foundation on approximately 1.05 million examples of multisource embodied supervision and then train a reasoning expert on 10,000 multiple-choice examples spanning eight capability groups. We initialize the student from this expert and use the original backbone and a scene question-answering expert to supervise mixed embodied prompts and scene prompts, respectively. Distillation matches hidden representations on student-generated responses, with equal base weights for the two domains. KnowinBrain-1.5 ranks first by average score in both views of the official Embodied-Arena Question Answering leaderboard, with 60.89 in the capability view and 66.42 in the benchmark view. Our studies of data composition, parameter merging, and teacher distillation show that increasing replay does not always improve scores, merging methods change performance across tasks, and continued distillation can improve individual tasks while lowering the overall average. These results reveal trade-offs between specialization and capability retention across tasks. We provide the training recipe and task-level evaluations and plan to release the model weights.

</details>

---

### [[20_Research/Papers/具身智能/Beyond_Correspondence_Cross-View_Robot_State_Geometric_Similarity_from_VGGT-$Ω$|Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-$Ω$]]

![[assets/2612.03699_figure.jpg|800]]

- **arXiv**: [2612.03699](https://arxiv.org/abs/2612.03699)
- **PDF**: https://arxiv.org/pdf/2612.03699
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_Correspondence_Cross-View_Robot_State_Geometric_Similarity_from_VGGT-$Ω$|Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-$Ω$]]
- **作者**: Tsun-Yi Yang, Ishan Khatri, Michael Arthur Leopold Pearce, Jarrod Lewis Williams, Thomas J. Cashman
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.9（加权：具身智能 0.6，机器人 1.3）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-$Ω$》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：AlexNet, D2-Net, DreamSim, VBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In robotic manipulation, task success often hinges on fine-grained geometric detail, which motivates a consistency measure that is invariant to viewpoint and imaging conditions yet sensitive to changes in scene configuration, object pose, and contact state. A straightforward strategy is to compute consistency from learned depth or dense correspondence maps. However, because these are aggregated over the whole image without isolating an object of interest, fine foreground detail is diluted and static backgrounds inflate the score. We observe that pretrained VGGT-$Ω$ features contain strong evidence of geometric consistency or the lack thereof, particularly for dynamic objects such as robots, allowing us to learn geometric-state similarity with only lightweight supervision. Thus we propose learned perceptual geometric-state similarity (LPEGS), a compact comparator that extracts salient information from frozen VGGT-$Ω$ features. Controlled experiments on synthetic data characterize the sensitivity of LPEGS to physical changes with controlled viewpoint and lighting variation. LPEGS transfers zero-shot across robot recordings, camera viewpoints, and scene appearances, and generalizes beyond rigid object manipulation. These results show that pretrained geometric transformers encode features suited to geometric consistency, and that our lightweight, learned feature selector can successfully isolate them.

</details>

---

### [[20_Research/Papers/具身智能/Complete3D_Unified_3D_Scene_Reconstruction_and_Completion|Complete3D: Unified 3D Scene Reconstruction and Completion]]

![[assets/2612.03578_figure.png|800]]

- **arXiv**: [2612.03578](https://arxiv.org/abs/2612.03578)
- **PDF**: https://arxiv.org/pdf/2612.03578
- **详细分析**: [[20_Research/Papers/具身智能/Complete3D_Unified_3D_Scene_Reconstruction_and_Completion|Complete3D: Unified 3D Scene Reconstruction and Completion]]
- **作者**: Zirui Wang, Weikai Huang, Jieyu Zhang, Xiang Li, James M. Rehg, Zhongzheng Ren
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.9，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Complete3D: Unified 3D Scene Reconstruction and Completion》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：IBRNet, ScanNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot simulation and embodied AI require complete, faithful 3D environments, yet occlusions and limited viewpoint coverage leave real-world captures incomplete. Reconstruction methods recover observed surfaces but offer limited completion, while completion methods risk altering observed geometry. We present Complete3D, a unified framework for reconstruction and completion from captured or image-predicted point clouds, with optional posed images and layout guidance. Complete3D combines three innovations. First, it integrates spatially aligned multimodal evidence to distinguish observed surfaces, observed free space, and unknown regions. Second, decoded-space preservation objectives constrain structure, geometry, and appearance generation in observation-supported regions while allowing learned priors to complete unknown space, without additional inference-time optimization. Third, privileged teacher-student adaptation uses predictions from richer observations to train on sparse real captures without treating incomplete scans as complete ground truth. Using image-predicted point clouds, Complete3D reduces observed-region Chamfer distance relative to GenRecon by 22.6% on ScanNet++ and 44.4% on Replica, while increasing unobserved-region recall by 7.1 and 7.2 percentage points, respectively. By enabling point-goal navigation in completed scenes, Complete3D turns incomplete captures into functional simulation environments for embodied AI.

</details>

---

### [[20_Research/Papers/世界模型/Meta-Learned_Test-Time_Adaptation_of_Latent_World_Models_via_Counterfactual_Supervision|Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision]]

![[assets/2612.03543_figure.png|800]]

- **arXiv**: [2612.03543](https://arxiv.org/abs/2612.03543)
- **PDF**: https://arxiv.org/pdf/2612.03543
- **详细分析**: [[20_Research/Papers/世界模型/Meta-Learned_Test-Time_Adaptation_of_Latent_World_Models_via_Counterfactual_Supervision|Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision]]
- **作者**: Riku Inoue, Yu Mitsuzumi, Tomoyasu Shimada, Shogo Sato, Kazuhiko Murasaki, Hideo Saito
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: Agent, WorldModel

#### 研究背景与动机

《Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision》归入 世界模型、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；引入智能体式建模或搜索；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Latent world models enable closed-loop planning by predicting future states under candidate action sequences, but distribution shifts can degrade these predictions. To mitigate this degradation, test-time adaptation updates the world model using recent executed transitions. However, planning relies on predictions under unexecuted candidate action sequences, and these updates do not necessarily improve those predictions. We analyze this mismatch by comparing predictions before and after each update at the same planning state using identical candidate action sequences. We find that updates reduce candidate prediction error on average, but their benefits weaken and the fraction of degraded predictions increases as candidate actions differ more from the preceding executed action and as prediction horizons increase. A further analysis shows that supervising adaptation with the future observations that would result from executing the candidates improves closed-loop task success. However, these ground-truth futures are unavailable at test time because the candidates have not been executed. They can instead be obtained through simulator branching during training and used as counterfactual supervision. We therefore propose MeTAPlan, which uses this supervision during meta-training to learn how to scale updates computed from executed transitions, separately for each parameter group. At test time, the learned scaling model predicts these scaling factors without requiring ground-truth futures. With AdaJEPA, MeTAPlan improves closed-loop task success over baseline test-time adaptation by 1.1, 3.0, and 5.6 percentage points on unseen object shapes, visual shifts, and unseen maze layouts, respectively.

</details>

---

### [[20_Research/Papers/具身智能/EPGS-World_Contactable_Physical_Gaussian_Worlds_for_Real-Time_Simulation_of_Robot_Interaction_with_Elastoplastic_Environments|EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments]]

![[assets/2612.03496_figure.png|800]]

- **arXiv**: [2612.03496](https://arxiv.org/abs/2612.03496)
- **PDF**: https://arxiv.org/pdf/2612.03496
- **详细分析**: [[20_Research/Papers/具身智能/EPGS-World_Contactable_Physical_Gaussian_Worlds_for_Real-Time_Simulation_of_Robot_Interaction_with_Elastoplastic_Environments|EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments]]
- **作者**: Zhenyu Liang, Taicong Chen, Luyu Ju, Jack C. P. Cheng, Chi-Keung Tang
- **cs 子类**: cs.CV
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.2（加权：具身智能 0.3，大模型 0.1，机器人 0.8）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：EPGS-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Physically augmented Gaussian splatting can turn real environments into digital twins for training embodied agents. Extending these worlds to deformable terrain is difficult: Gaussian primitives usually serve only as a visual layer, so contact acts on geometry other than the rendered one, and accurate elastoplastic solvers such as the material point method (MPM) are too costly for real-time interaction. We present EPGS-World, a framework for real-time simulation of robot interaction with elastoplastic Gaussian environments. Contactable deformable Gaussian primitives share one evolving covariance for rendering and contact, and an elastic fabric (EF) law prevents elongated or flattened Gaussians under plastic flow. Windowed multiresolution simulation concentrates fine resolution around anticipated robot contact and integrates only an active window following the robot. A cooperative multi-GPU solver groups coupled contacts into clusters and exchanges data through host memory without peer-to-peer links. Experiments on five reconstructed scenes show that EPGS-World keeps contact on the rendered Gaussians more faithfully than prior physical Gaussian methods and, unlike prior elastoplastic solvers, runs in real time on consumer GPUs. EPGS-World provides embodied agents with simulation worlds for training, testing, and benchmarking interactive behaviors on deformable terrains, combining visual realism, continuum physical fidelity, and real-time throughput on consumer hardware.

</details>

---

### [[20_Research/Papers/具身智能/VLA-ED_View-Level_Asymmetric_Environmental_Change_Detection_via_Adaptive_Gaussian_Splatting_and_Probabilistic_Mask_Learning|VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning]]

![[assets/2612.03148_figure.png|800]]

- **arXiv**: [2612.03148](https://arxiv.org/abs/2612.03148)
- **PDF**: https://arxiv.org/pdf/2612.03148
- **详细分析**: [[20_Research/Papers/具身智能/VLA-ED_View-Level_Asymmetric_Environmental_Change_Detection_via_Adaptive_Gaussian_Splatting_and_Probabilistic_Mask_Learning|VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning]]
- **作者**: Teng Wang, Teng Yan, Zhenchao Qi, Beibei Du, Bingzhuo Zhong
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能
- **相关性评分**: 1.2（加权：具身智能 1.2）
- **关联关键词**: Multimodal, ComputerVision

#### 研究背景与动机

《VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning》归入 具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-view environmental change detection is challenging because viewpoint variation introduces severe projection ambiguity and makes direct 2D comparison unreliable. Existing methods either depend on viewpoint-sensitive image differencing or model all scene changes jointly, which often entangles deletion and addition cues in 3D. We present VLA-ED(\textbf{V}iew-\textbf{L}evel \textbf{A}symmetric \textbf{E}nvironmental \textbf{D}etection), a 3D Gaussian Splatting based framework that formulates change detection as an asymmetric decomposition problem. The method first reconstructs a reference scene from before-state views, then learns deletion masks on the anchored reference representation, and finally reconstructs residual additions from after-state observations. To enable multi-view consistent change localization, we attach learnable mask parameters to 3D Gaussians and optimize them with camera-specific objectives that separate reconstruction-preserving supervision from change-seeking supervision. We further use conservative dual-cue pruning to suppress unreliable changed primitives. Experiments on PASLCD show that VLA-ED improves average mIoU under the adopted scene-level evaluation protocol while maintaining competitive F1, with particularly clear benefits in scenes with larger viewpoint shifts. These results indicate that asymmetric 3D decomposition is a useful direction for pose-agnostic environmental change detection.

</details>

---

### [[20_Research/Papers/具身智能/WAVE-Nav_Weather-Aware_Visual_Forecasting_for_UAV_Object_Navigation|WAVE-Nav: Weather-Aware Visual Forecasting for UAV Object Navigation]]

![[assets/2612.03100_figure.png|800]]

- **arXiv**: [2612.03100](https://arxiv.org/abs/2612.03100)
- **PDF**: https://arxiv.org/pdf/2612.03100
- **详细分析**: [[20_Research/Papers/具身智能/WAVE-Nav_Weather-Aware_Visual_Forecasting_for_UAV_Object_Navigation|WAVE-Nav: Weather-Aware Visual Forecasting for UAV Object Navigation]]
- **作者**: Yunkai Yang, Leyuan Fang, Wei Fu, Yinglong Yan
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 2.4（加权：具身智能 1.2，世界模型 0.2，机器人 1）
- **关联关键词**: Agent, EmbodiedAI, WorldModel

#### 研究背景与动机

《WAVE-Nav: Weather-Aware Visual Forecasting for UAV Object Navigation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Computer Vision and Pattern Recognition 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：AirSim, DroNet, Real-World, SearchWorld, ViWS-Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

UAV object navigation with image-specified goals guides drones toward target objects, supporting tasks such as search and rescue and infrastructure inspection. In real-world applications, UAVs often operate under adverse conditions such as rain, snow, fog, and low light, which severely affect visual perception and path planning. Existing methods mainly restore degraded observations or adapt perception and decision-making using current weather cues. However, they do not explicitly forecast how visual degradation evolves under candidate UAV actions. To address this issue, we propose WAVE-Nav, a weather-aware world model that predicts future visual conditions to guide UAV navigation. First, we introduce a Static-Dynamic Weather Representation to capture current visual degradation and its temporal changes. Second, we develop a Scene-Weather Joint World Model to predict future scene and weather features under candidate actions. Third, we design Weather-Aware Action Evaluation to select actions based on predicted weather changes, goal progress, and geometric constraints. We also introduce AW-UON, a dataset with over 25,000 trajectories across 19 environments under single and mixed adverse conditions. Experiments show improved navigation success and fewer collisions compared with evaluated baselines, while real-world UAV tests further demonstrate its practical potential. Our code and dataset will be publicly available.

</details>

---

### [[20_Research/Papers/具身智能/When_Vision_Falters_Vision-Language-Action_Control_for_Indoor_UAVs|When Vision Falters: Vision-Language-Action Control for Indoor UAVs]]

![[assets/2612.03092_figure.png|800]]

- **arXiv**: [2612.03092](https://arxiv.org/abs/2612.03092)
- **PDF**: https://arxiv.org/pdf/2612.03092
- **详细分析**: [[20_Research/Papers/具身智能/When_Vision_Falters_Vision-Language-Action_Control_for_Indoor_UAVs|When Vision Falters: Vision-Language-Action Control for Indoor UAVs]]
- **作者**: Zhouyi Zheng, Yaoyang Xu, Hongde Shen, Xin Ge, Bi Yuanjie, Yong-Sheng Huang
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.7（加权：具身智能 1.5，机器人 0.2）
- **关联关键词**: Multimodal

#### 研究背景与动机

《When Vision Falters: Vision-Language-Action Control for Indoor UAVs》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CoT-VLA, FlowVLA, IndoorUAV-VLA, OpenVLA, PHR-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In indoor applications such as inspection and search, unmanned aerial vehicles (UAVs) need to execute precise flight maneuvers following language instructions. However, visual degradation can weaken spatial and motion cues in observations, affecting the instruction-following accuracy and trajectory quality of vision-language-action (VLA) models. To mitigate this issue, we draw on cross-frame relationships in visual sequences and introduce the prediction of future correspondence distributions as an auxiliary task for action learning. Our method represents similarities between local features across frames as correspondence distributions, preserving relative similarity information among multiple candidate matches within each neighborhood. The auxiliary prediction objective is jointly optimized with the action prediction objective. We evaluate the method on IndoorUAV-VLA under different types and severity levels of visual degradation. The experimental results show the method's potential for improving indoor UAV control under degraded visual conditions.

</details>

---

### [[20_Research/Papers/具身智能/SafeRoute-MoE_Safety-Criticality-Aware_Deterministic_Routing_for_Real-Time_Driving_Vision-Language-Action_Models|SafeRoute-MoE: Safety-Criticality-Aware Deterministic Routing for Real-Time Driving Vision-Language-Action Models]]

![[assets/2612.03080_figure.png|800]]

- **arXiv**: [2612.03080](https://arxiv.org/abs/2612.03080)
- **PDF**: https://arxiv.org/pdf/2612.03080
- **详细分析**: [[20_Research/Papers/具身智能/SafeRoute-MoE_Safety-Criticality-Aware_Deterministic_Routing_for_Real-Time_Driving_Vision-Language-Action_Models|SafeRoute-MoE: Safety-Criticality-Aware Deterministic Routing for Real-Time Driving Vision-Language-Action Models]]
- **作者**: Zikun Guo, Chongchong Song, Minglan Chen, Jinyou Zhai, Rongjin Zou
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能
- **相关性评分**: 1.5（加权：具身智能 1.5）
- **关联关键词**: Multimodal

#### 研究背景与动机

《SafeRoute-MoE: Safety-Criticality-Aware Deterministic Routing for Real-Time Driving Vision-Language-Action Models》归入 具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AutoVLA, BranchyNet, Impromptu-VLA, ReflexVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Driving vision-language-action (VLA) models increasingly adopt Mixture-of-Experts (MoE) routing to balance representation capacity and computational cost across diverse driving maneuvers. However, real-world driving safety depends on rare sudden hazards near physical braking deadlines, where routine cruising logs dominate router training. Empirical diagnosis on the sudden-hazard benchmark shows that semantic MoE routers misroute 77.6% to 85.3% of sudden hazards to non-emergency experts across compute tiers. Even spatially attentive semantic routers misroute 50.2% to 60.1% of hazards. On Tier M, misrouted hazards suffer more than double the collision rate of correctly routed hazards (26.00% vs. 11.79%). This paper introduces a dual-channel deterministic routing head for real-time driving VLAs across multiple compute budgets. The method decouples a multi-query spatial-attention criticality gate from semantic skill routing and deterministically overrides the skill router to activate an isolated safety expert. Post-hoc validation temperature scaling further calibrates criticality probabilities in float64 precision across shallow and deep backbone exits. We evaluate the method over nine real-time settings (Tiers S through L) across Qwen-Drive, AutoVLA, and Impromptu-VLA. It ranks first in Col@2%FB on seven real-time settings and ranks first in hazard-versus-control AUC on 9 of 12 total tier settings. It lowers collision rates by up to 8.82 percentage points on Impromptu-VLA Tier L and 7.55 percentage points on AutoVLA Tier M. Out of 72 pairwise comparisons on Col@2%FB, 48 achieve Holm-corrected significance (p &lt; 0.05). The routing head adds 1.44 to 1.51 ms latency on routine frames and 0.66 ms on emergency overrides. It also preserves normal-driving trajectory accuracy and generalizes under physical occlusion and fog.

</details>

---

### [[20_Research/Papers/强化学习/Judging_the_Robot_Arena_Cheap_Video-Language_Models_versus_Human_A_B_Votes|Judging the Robot Arena: Cheap Video-Language Models versus Human A/B Votes]]

![[assets/2612.02846_figure.png|800]]

- **arXiv**: [2612.02846](https://arxiv.org/abs/2612.02846)
- **PDF**: https://arxiv.org/pdf/2612.02846
- **详细分析**: [[20_Research/Papers/强化学习/Judging_the_Robot_Arena_Cheap_Video-Language_Models_versus_Human_A_B_Votes|Judging the Robot Arena: Cheap Video-Language Models versus Human A/B Votes]]
- **作者**: Soovadeep Bakshi, Apurba Bose
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Judging the Robot Arena: Cheap Video-Language Models versus Human A/B Votes》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AutoEval, RoboWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Crowd-sourced real-robot arenas rank generalist policies from human A/B votes, but each vote costs a robot session and a person's attention. We ask whether off-the-shelf video-language models (VLMs) can cast those votes, a hard test of fine-grained, multi-view robot video understanding. We judge all 3,879 public RoboArena sessions with a cheap VLM and compare four judges on random subsets. How the judge is asked matters most: scoring each attempt's progress in both viewing orders agrees with the evaluator on 77.5% of decisive votes at $0.00014 per session, 12.5 points above asking which attempt was better. A stronger judge reaches 86.8%, and the cheap one comes within 1.4 points of it with four times the frames. People re-voting 250 sessions blind agree with the evaluator on 93% of the sessions where they pick a side, against 85% for the cheap judge and 90% for the best one. A judge-only leaderboard reverses 6 of 36 pairs (Kendall's tau = 0.67), more than noise explains. Most reversals involve one policy, towards which the judge leans even within matched sessions; this lean is borderline once corrected for selection, and which closely ranked pairs it flips is not stable. Sending people the judge's least confident sessions halves the error of the policy scores when only 10% of sessions get a human vote, but no hybrid reliably improves the ranking. Two short results explain why: noise keeps each pair's direction in expectation but a per-policy bias does not, and the judge-human correlation caps prediction-powered hybrids at about 1.5 times their human votes. Cheap judges can triage a robot arena; they cannot yet replace it.

</details>

---

### [[20_Research/Papers/具身智能/SageVLA-D0_A_Dual-System_Framework_for_High-Frequency_Interaction-Aware_Dexterous_Manipulation|SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation]]

![[assets/2612.02556_figure.png|800]]

- **arXiv**: [2612.02556](https://arxiv.org/abs/2612.02556)
- **PDF**: https://arxiv.org/pdf/2612.02556
- **详细分析**: [[20_Research/Papers/具身智能/SageVLA-D0_A_Dual-System_Framework_for_High-Frequency_Interaction-Aware_Dexterous_Manipulation|SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation]]
- **作者**: Yangkun Zhu, Yifan Zhu, Chengyu Lin, Jiaqi Quan, Zilong Xie, Wensi Huang, Yang Li, Minghao Liu, Jinda Du, Xingyu Ji, Yao Mu, Tutian Tang...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 2.1，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AT-VLA, DeltaNet, FAVLA, ForceVLA, InternVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalist vision-language-action(VLA) policies can generate task-level plans, but dexterous manipulation requires adapting ongoing actions to changing contact conditions while preserving task intent. We present SageVLA-D0, an asynchronous dual-system framework that, to our knowledge, is the first VLA framework to couple a generalist task-level planner with a dedicated high-frequency interaction expert pretrained on paired end-effector pose-wrench data. We adopt a two-stage pretraining paradigm: System 1 learns coordinated arm-hand planning from human and robot trajectories with vision-language data, followed by pose-wrench pretraining of System 0 with System 1 frozen. System 0 learns to predict future end-effector poses from pose-wrench histories, with future wrench prediction as auxiliary supervision. Hybrid guidance, combining cached vision-language context and System 1's predicted arm trajectory, is shared across pretraining and deployment. At deployment, System 1 plans at 10Hz, while System 0 refines arm motion at 40Hz using fresh physical feedback without repeated VLM inference. We further develop a reusable agentic skill that enables GPT to profile VLA inference, optimize code, and validate numerical equivalence and GPU latency. On an NVIDIA RTX 5090, it achieves 4.29x and 5.6x single-module inference speedups for System 1 and System 0. In simulation, standalone System 1 achieves 66.18% on DexJoCo, leading evaluated policies without tactile input, 53.79% on the 19-task DexVerse benchmark, leading compared methods, and 33.6% stable success on Bench2Dex. Across 6 real-world contact-rich dexterous manipulation tasks, the complete SageVLA-D0 system achieves 85.7% mean success, exceeding System 1 alone by 40.0%, $π_{0.5}$ by 32.38%, and ForceVLA by 52.38%.

</details>

---
