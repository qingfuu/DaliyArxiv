# cs.CV | Computer Vision and Pattern Recognition | 2026-12-17

#arxiv #ComputerScience

**论文数**: 15

### [[20_Research/Papers/强化学习/Cardea_Learning_How_Much_Robot_Policies_Should_Rely_on_Imagination|Cardea: Learning How Much Robot Policies Should Rely on Imagination]]

![[assets/2612.27229_figure.png|800]]

- **arXiv**: [2612.27229](https://arxiv.org/abs/2612.27229)
- **PDF**: https://arxiv.org/pdf/2612.27229
- **详细分析**: [[20_Research/Papers/强化学习/Cardea_Learning_How_Much_Robot_Policies_Should_Rely_on_Imagination|Cardea: Learning How Much Robot Policies Should Rely on Imagination]]
- **作者**: Xiuyu Yang, Haoyu Zhen, Yuncong Yang, Junyi Cao, Xueyang Yu, Chuang Gan
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《Cardea: Learning How Much Robot Policies Should Rely on Imagination》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Joint video-action models, or world action models, generate an imagined future with each action chunk, which their actions attend to. The joint-modeling policy always fully relies on it and the video-free policy never does, yet neither is best on every task. We present Cardea, which learns how much to rely on the imagined future in each state. An imagination gate scales the attention from action tokens to the imagined future and leaves the future itself unchanged. Its two ends recover the two fixed policies exactly, and training only at these ends yields plausible actions at every gate in between. A lightweight gate policy, learned from task success on top of the frozen model, then sets the gate before each action chunk. On RoboTwin 2.0, Cardea reaches a success rate of 63.8% on seven hard tasks, outperforming the best endpoint policies (59.7%) and best-of-three fixed gate oracle (61.3%). On a real robot, Cardea (45%) also outperforms both fixed policies (25.0% and 30.0%). Moreover, the learned gates reveal how the reliance on the imagined future changes as the state evolves. Code and models will be released at https://orangesodahub.github.io/Cardea/

</details>

---

### [[20_Research/Papers/具身智能/You_Only_Denoise_Once_$L_1$_Fine-Tuning_for_One-Step_Action_Prediction_in_World_Action_Models|You Only Denoise Once: $L_1$ Fine-Tuning for One-Step Action Prediction in World Action Models]]

![[assets/2612.27170_figure.png|800]]

- **arXiv**: [2612.27170](https://arxiv.org/abs/2612.27170)
- **PDF**: https://arxiv.org/pdf/2612.27170
- **详细分析**: [[20_Research/Papers/具身智能/You_Only_Denoise_Once_$L_1$_Fine-Tuning_for_One-Step_Action_Prediction_in_World_Action_Models|You Only Denoise Once: $L_1$ Fine-Tuning for One-Step Action Prediction in World Action Models]]
- **作者**: Haodong Li, Shaoteng Liu, Wei Huang, Tianyu Wang, Chongjian Ge, Shuai Yang, Chenzhi Liu, Zanyi Wang, Xi Chen, Xiaojuan Qi, Yukang Chen, Zhe Lin...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 0.9（加权：具身智能 0.6，机器人 0.3）
- **关联关键词**: EmbodiedAI

#### 研究背景与动机

《You Only Denoise Once: $L_1$ Fine-Tuning for One-Step Action Prediction in World Action Models》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent advances in world action models (WAMs) have reduced the time spent on future imagination at inference. Yet many of these methods still retain iterative action denoising, which is becoming a major bottleneck of WAMs' inference efficiency. Simply reducing action denoising to one step can substantially degrade task success. We introduce L1FT ($L_1$-based one-step fine-tuning), a simple fine-tuning recipe that turns pretrained WAMs from iterative action denoising to one-pass prediction. L1FT directly supervises one-step denoised actions with only an $L_1$ loss against demonstrated action chunks. It retains the architecture, task conditioning, and non-action training objectives, without relying on teacher distillation or additional critic models. We evaluate L1FT on FastWAM, ImageWAM, and FasterWAM, where multi-step action denoising dominates the inference time. On LIBERO and RoboTwin 2.0, L1FT matches or exceeds all three models' original multi-step success rates with one-pass action prediction. On RoboTwin 2.0, it improves success over native one-step denoising by 22.2, 57.4, and 24.6 percentage points, respectively, and achieves 3.3$\sim$4.3$\times$ speedups over the original multi-step policies. With hardware acceleration, the speedup further becomes 15.6$\sim$24.4$\times$ (I/O excluded). Real-world dynamic grasping results with FastWAM also support L1FT's ability to replace iterative action denoising with one-pass prediction while preserving task success. Project page: https://haodong2000.github.io/L1FT.

</details>

---

### [[20_Research/Papers/机器人/Towards_Performance_Evaluation_of_Object_Tracking_for_Rapid_Drone_Motion_in_LWIR|Towards Performance Evaluation of Object Tracking for Rapid Drone Motion in LWIR]]

![[assets/2612.27072_figure.png|800]]

- **arXiv**: [2612.27072](https://arxiv.org/abs/2612.27072)
- **PDF**: https://arxiv.org/pdf/2612.27072
- **详细分析**: [[20_Research/Papers/机器人/Towards_Performance_Evaluation_of_Object_Tracking_for_Rapid_Drone_Motion_in_LWIR|Towards Performance Evaluation of Object Tracking for Rapid Drone Motion in LWIR]]
- **作者**: Artem Siryk, Roman Pflugfelder, Andraz Frelih, Daniel Cremers, Florian Holzapfel
- **cs 子类**: cs.CV
- **归属领域**: 机器人
- **相关领域**: 机器人
- **相关性评分**: 1.0（加权：机器人 1）
- **关联关键词**: ComputerVision

#### 研究背景与动机

《Towards Performance Evaluation of Object Tracking for Rapid Drone Motion in LWIR》归入 机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The ability to track rapidly moving drones in real time using Long-Wave Infrared (LWIR) videos is crucial for civil and military applications. Unfortunately, the behavior of current algorithms on tiny, rapidly moving targets in thermal video has rarely been studied on embedded hardware. This work therefore evaluates 16 trackers, from correlation filters to Siamese networks and a Transformer. Due to the scarcity of representative LWIR drone footage at the time of writing, this work in a first step varies target size and, separately, simulates rapid motion by temporal sub-sampling on two custom LWIR videos. The evaluation uses OpenVOT, our public fork of the VOT toolkit, with a corrected expected average overlap, crash recovery and failure-rate heatmaps. To test the real-time (60 FPS) requirement, speed was measured on an NVIDIA Jetson Orin NX at 15W and 25W. As a first result, at the original frame rate the deep learning trackers lose the target at most once on our videos, whereas KCF, MOSSE and ASMS are re-initialized 20 to 65 times per sequence, and CSRT, MIL and Boosting crash when started on drones below a 6-pixel diagonal; from a 12-pixel diagonal, every tracker can report a box that fits the target. At 25W, NanoTrack is the only deep learning tracker above 60 FPS (65 FPS), but it follows the target only up to a sub-sampling rate of 12, whereas the correlation filters lose it at rates of 2 to 6. Of the deep learning trackers, only SiamRPN++, at 45 FPS, shows no track loss up to the highest rate tested, 15. We repeat the evaluation on four public thermal anti-UAV benchmarks (1,147 sequences, 687 distinct), where, without sub-sampling, the Siamese trackers lose the target about ten times as often above 0.8 diagonals of motion per frame as at 0.4 to 0.8. Rapid motion therefore remains the main open problem.

</details>

---

### [[20_Research/Papers/大模型/HandLoop_A_Vision-in-the-Loop_Trajectory_World_Model_for_3D_Hand_Motion_Reconstruction|HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction]]

![[assets/2612.27022_figure.png|800]]

- **arXiv**: [2612.27022](https://arxiv.org/abs/2612.27022)
- **PDF**: https://arxiv.org/pdf/2612.27022
- **详细分析**: [[20_Research/Papers/大模型/HandLoop_A_Vision-in-the-Loop_Trajectory_World_Model_for_3D_Hand_Motion_Reconstruction|HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction]]
- **作者**: Junzhou Chen, Yuchen Wang, Huajie Shao, Gang Zhou, Jindong Wang, Kaiwen Guo, Teresa Lyu
- **cs 子类**: cs.CV
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 大模型
- **相关性评分**: 1.1（加权：大模型 0.1，世界模型 0.8，机器人 0.2）
- **关联关键词**: Multimodal, Robotics, WorldModel

#### 研究背景与动机

《HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction》归入 世界模型、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World, WestWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reconstructing 3D hand motion from RGB videos is fundamental to turning human demonstrations into data for robot learning. While recent methods recover plausible hand shapes, they lack knowledge of how hands move, and thus misplace the hand under occlusion and depth ambiguity. Existing motion priors only restore poses after visual estimation; they neither revisit the image nor predict future motion. To address these limitations, we propose HandLoop, a framework that places vision in the loop of a hand trajectory world model. Specifically, we first develop an effective Trajectory World Model (TWM) that captures the kinematic structure and temporal evolution of hand motion. Pretrained on hand trajectories from nine datasets without any images, TWM restores the current hand state and predicts multimodal future trajectories. To bring vision into the loop, we further introduce a trajectory feedback module. It feeds the state restored by TWM back to guide the next image query, and the retrieved evidence in turn corrects the state for the next restoration. Repeated within each frame and across frames, this loop yields hand motion that is consistent with hand dynamics and faithful to the image. Extensive experiments on three datasets, spanning egocentric and third-person views, show that HandLoop achieves state-of-the-art performance on all three benchmarks. Code and models are available on https://junzhouchen.com/HandLoop/.

</details>

---

### [[20_Research/Papers/强化学习/Learn_Your_Geometry_Camera_Geometry-Aware_Multi-View_Transformers_for_View-Robust_Robot_Imitation_Policies|Learn Your Geometry: Camera Geometry-Aware Multi-View Transformers for View-Robust Robot Imitation Policies]]

![[assets/2612.26913_figure.png|800]]

- **arXiv**: [2612.26913](https://arxiv.org/abs/2612.26913)
- **PDF**: https://arxiv.org/pdf/2612.26913
- **详细分析**: [[20_Research/Papers/强化学习/Learn_Your_Geometry_Camera_Geometry-Aware_Multi-View_Transformers_for_View-Robust_Robot_Imitation_Policies|Learn Your Geometry: Camera Geometry-Aware Multi-View Transformers for View-Robust Robot Imitation Policies]]
- **作者**: Momen Khalil, Julia Duerr, Johannes Hechtl, Philipp Schmitt, Benjamin Busam, Slobodan Ilic
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Learn Your Geometry: Camera Geometry-Aware Multi-View Transformers for View-Robust Robot Imitation Policies》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-based robot imitation policies are often sensitive to changes in camera configuration, limiting generalization beyond the viewpoints observed during training. Existing approaches either rely on the policy to infer geometry from visual observations or incorporate camera calibration through absolute geometric encodings. However, how camera geometry should be represented within a robot policy to support viewpoint generalization remains an open question. We introduce Cam-GRIP (Camera-Geometry-aware Robot Imitation Policy), a method that incorporates Relative Projective Camera Encoding into the multi-view transformer encoder of robot imitation policies. This mechanism leverages calibrated camera intrinsics and extrinsics to modulate self-attention according to the projective relationships among camera frustums, thereby encouraging geometrically coherent feature aggregation across views. We further introduce a controlled evaluation protocol designed to assess robustness to out-of-distribution shifts in camera intrinsics and extrinsics. Cam-GRIP consistently outperforms existing baselines under both nominal and shifted camera configurations, demonstrating the value of relative projective camera conditioning for viewpoint-generalizable robot imitation policies.

</details>

---

### [[20_Research/Papers/具身智能/CommunityWeaver_Hierarchical_Generation_of_Connected_Indoor-Outdoor_Communities_for_Embodied_AI|CommunityWeaver: Hierarchical Generation of Connected Indoor-Outdoor Communities for Embodied AI]]

![[assets/2612.26777_figure.png|800]]

- **arXiv**: [2612.26777](https://arxiv.org/abs/2612.26777)
- **PDF**: https://arxiv.org/pdf/2612.26777
- **详细分析**: [[20_Research/Papers/具身智能/CommunityWeaver_Hierarchical_Generation_of_Connected_Indoor-Outdoor_Communities_for_Embodied_AI|CommunityWeaver: Hierarchical Generation of Connected Indoor-Outdoor Communities for Embodied AI]]
- **作者**: Yiji Chen, Yuchen Xi, Youhan Xie, Zhengjie Shu, Lai Jiang, Xincheng Tang, Ruigang Yang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.2（加权：具身智能 2.7，大模型 0.2，机器人 0.3）
- **关联关键词**: Multimodal, Agent, EmbodiedAI

#### 研究背景与动机

《CommunityWeaver: Hierarchical Generation of Connected Indoor-Outdoor Communities for Embodied AI》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：HoloWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A central challenge in embodied AI is generating connected spaces for navigation and objects that respond to physical contact. We present CommunityWeaver, a hierarchical framework that turns a road-layout reference and building requirements into furnished residential communities. It connects pedestrian paths to apartments through interactive doors, corridors, stairs, and elevators, with pedestrians moving indoors and outdoors. CommunityWeaver provides over 30,000 simulation-ready assets and generates more on demand. Each asset combines a metrically scaled mesh, collision geometry, and estimated physical properties such as mass and friction. Support annotations and clearances guide the assembly of functional groups, which agents refine through visual, physical, and accessibility checks. Among five generators, CommunityWeaver achieves the highest mean scores for completeness (8.65), Q-Align (4.40), and whole-home aesthetics (7.00). Mean object stability reaches 98.89% in simulation. Five vision-language agents complete 57 of 100 standalone navigation trials. Across 50 agent-route pairs, simplifying interactions raises building entry from 56% to 92%, while target-apartment entry changes from 12% to 16%.

</details>

---

### [[20_Research/Papers/具身智能/Leaping_Beyond_the_Teacher_via_Reinforced_On-Policy_Distillation_for_Robotic_Manipulation|Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation]]

![[assets/2612.26675_figure.png|800]]

- **arXiv**: [2612.26675](https://arxiv.org/abs/2612.26675)
- **PDF**: https://arxiv.org/pdf/2612.26675
- **详细分析**: [[20_Research/Papers/具身智能/Leaping_Beyond_the_Teacher_via_Reinforced_On-Policy_Distillation_for_Robotic_Manipulation|Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation]]
- **作者**: Zhonghao Yan, Hao Chen, Nuowei Han, Di Wu, Xuheng Zhang, Odin Zhang, Peng Jia, Pheng-Ann Heng
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 3.1（加权：具身智能 1.8，强化学习 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：HIL-SERL, Real-World, SimpleVLA-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In vision-language-action (VLA) post-training, reinforcement learning (RL) with sparse rewards can penalize valid intermediate actions in failed trajectories, slowing early convergence. On-policy distillation (OPD) provides dense teacher guidance but does not directly optimize task success and can constrain later improvements. We propose Reinforced On-Policy Distillation (ReOPD), which dynamically shifts priority from teacher guidance to environmental feedback and retains secondary credits only when they favor the same policy update direction as the leading signal. This supports rapid initial learning by the student policy and continued exploration to surpass the teacher. ReOPD supports both parallel discrete and flow-matching continuous action generation, instantiated as ReOPD-OFT and ReOPD-Flow. We further introduce HIL-ReOPD, which incorporates human-corrected trajectory segments alongside autonomous rollouts for efficient real-world robot learning. On LIBERO and RoboTwin 2.0 benchmarks, both instantiations converge rapidly and outperform RL-only training, with the resulting 1B student policies ultimately surpassing their corresponding 4B teachers in task performance. Across four real-world tasks on two robot embodiments, HIL-ReOPD improves task success and generalization over supervised fine-tuning and RL baselines, while the trained student policies achieve a 2.1x inference speedup over their teachers. Project page: https://zzzyzh.github.io/reopd.github.io/

</details>

---

### [[20_Research/Papers/大模型/MooM_A_Unified_Multimodal_Motion_Engine_for_Heterogeneous_Humanoids|MooM: A Unified Multimodal Motion Engine for Heterogeneous Humanoids]]

![[assets/2612.26521_figure.png|800]]

- **arXiv**: [2612.26521](https://arxiv.org/abs/2612.26521)
- **PDF**: https://arxiv.org/pdf/2612.26521
- **详细分析**: [[20_Research/Papers/大模型/MooM_A_Unified_Multimodal_Motion_Engine_for_Heterogeneous_Humanoids|MooM: A Unified Multimodal Motion Engine for Heterogeneous Humanoids]]
- **作者**: Tianyu Xiong, Yi Lu, Qiu Shen, Xun Cao
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.6，大模型 0.3，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《MooM: A Unified Multimodal Motion Engine for Heterogeneous Humanoids》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Scaling humanoid control requires executable motion across diverse inputs and robot morphologies. Yet conventional pipelines first reconstruct or generate human motion and then retarget it to each robot, creating an information bottleneck that can compound errors across two inference stages. We present MooM, a unified motion engine whose Many-to-one, one-to-Many architecture maps monocular video, SMPL motion capture, text, and sparse keyframes into a shared space from which lightweight decoders directly predict robot joint trajectories. We jointly train observation encoders and robot decoders under cross-embodiment kinematic supervision, using one-way stop-gradient alignment to anchor visual features to motion capture. With this interface frozen, a heading-local diffusion prior with grouped channel masks unifies text-driven synthesis, keyframe control, and cross-modal continuation without generating intermediate SMPL sequences. Across four benchmarks, MooM improves pose accuracy, kinetic fidelity, and keyframe adherence over retargeting pipelines, with pose gains persisting in closed-loop G1 tracking in MuJoCo. Training just one decoder on motion capture extends all four modalities to a new humanoid. Project page: MooM.

</details>

---

### [[20_Research/Papers/强化学习/Correlation_Is_Not_Agreement_Rethinking_World_Models_as_Robot_Policy_Evaluators|Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators]]

![[assets/2612.26425_figure.png|800]]

- **arXiv**: [2612.26425](https://arxiv.org/abs/2612.26425)
- **PDF**: https://arxiv.org/pdf/2612.26425
- **详细分析**: [[20_Research/Papers/强化学习/Correlation_Is_Not_Agreement_Rethinking_World_Models_as_Robot_Policy_Evaluators|Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators]]
- **作者**: Qin Zhao, Haobo Li, Yanhong Zeng, Xinyang Wang, Zeyu Lou, Yujun Shen, Bo Dai
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 世界模型, 具身智能
- **相关性评分**: 2.4（加权：具身智能 0.3，世界模型 1，机器人 1.1）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators》归入 机器人、世界模型、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、世界模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Ctrl-World, GE-Sim, GigaWorld, ProWorld, RoboWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Action-conditioned world models are increasingly used to evaluate robot policies without real rollouts, and recent systems report near-perfect correlation between imagined and real success rates. Yet prior work scores open-loop replay by video fidelity and closed-loop rollouts by aggregate correlation, leaving unclear whether individual verdicts agree with the real robot and which imagined rollouts can be trusted. We introduce TwinTrial, a paired protocol on a Franka DROID setup in which open-loop replay and closed-loop rollouts start from the initial frames of the same 419 real trials of three policies and are scored by one judge calibrated on real video (97.1% agreement with human labels). To study what makes such an evaluator reliable, we design Ego-100k, a world model pretrained on egocentric human video that needs no camera calibration. With its controlled variants and Ctrl-World as an external reference, it separates the effects of human-video pretraining, post-training length, and real policy rollouts. We find that correlation is not agreement: a world model can rank policies in the exact real order ($τ=1$) while getting 46% of its verdicts wrong and underestimating success rates by 43 points. Even on measured motion, world models reproduce only 39-61% of real verdicts, and almost all errors are real successes rendered as clean failures, contrary to the optimism reported in prior work. In closed loop, agreement is only 48-52%, well below the 71% between repeated real trials. Human-video pretraining and longer post-training reduce these false failures, and real policy rollouts improve agreement in the setting they come from. Finally, single-rollout trust signals catch degraded videos and hesitant verdicts but miss the clean false failures on which the judge is most confident, so they must be validated against real outcomes for each world model.

</details>

---

### [[20_Research/Papers/具身智能/Narcissus_Any-Video,_Any-Robot_Real-to-Sim_for_Sim-to-Real_Agent_Evolution|Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution]]

![[assets/2612.26114_first_page.png|800]]

- **arXiv**: [2612.26114](https://arxiv.org/abs/2612.26114)
- **PDF**: https://arxiv.org/pdf/2612.26114
- **详细分析**: [[20_Research/Papers/具身智能/Narcissus_Any-Video,_Any-Robot_Real-to-Sim_for_Sim-to-Real_Agent_Evolution|Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution]]
- **作者**: Jin Cao, Wenkun He, Shixun Huang, Haonan Ge, Yunze Liu, Jing Wang, Yunong Liu, Peter Yichen Chen, Zhen Dong, Yuke Zhu, Linxi "Jim" Fan, Song Han...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.9（加权：具身智能 2.1，大模型 0.5，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-to-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A visually convincing real-to-sim replay does not guarantee a controller will survive on physical hardware. For embodied agents, a digital twin pays off when it serves real-to-sim for sim-to-real--letting agents practice under realistic hardware quirks, deploy to the robot, and use real logs to refine the twin. We present Narcissus, an open-source framework for any-video, any-robot real-to-sim built for sim-to-real agent evolution. From ordinary robot video and known robot geometry (with joint or depth logs when available), Narcissus decouples fast physics from offline path-traced camera optics, unifies rigid bodies with elastic plush, cables, and thin sheets in one weld-free friction solver, and pairs a configurable hardware stress suite and autonomous recovery with real-feedback calibration. Across diverse tabletop, bimanual, mobile, and humanoid robots, Narcissus builds faithful twins where blind vision-language judges classify real and rendered frames near chance, an unmodified $π_{0.5}$ policy runs zero-shot, and a harness-equipped coding agent passes physics and visual checks that the base model fails unaided. On our bimanual YAM workstation, failure-driven rule evolution solves full-board tile assembly in simulation without weight updates, and calibrating once on a single physical mosaic transfers unmodified to five unseen layouts with zero safety halts or human resets, while zero-shot and one-shot real-to-sim baselines fail on hardware.

</details>

---

### [[20_Research/Papers/具身智能/LIBERO-Belt_Benchmarking_Vision-Language-Action_Models_When_the_World_Keeps_Moving|LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving]]

![[assets/2612.25945_figure.png|800]]

- **arXiv**: [2612.25945](https://arxiv.org/abs/2612.25945)
- **PDF**: https://arxiv.org/pdf/2612.25945
- **详细分析**: [[20_Research/Papers/具身智能/LIBERO-Belt_Benchmarking_Vision-Language-Action_Models_When_the_World_Keeps_Moving|LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving]]
- **作者**: Jinhyung Kim, Dowon Kim, Jung Min Lee, Gunhee Lee, Hyunmin Lee, Jisung Kim, Sihaeng Lee, Seung Hwan Kim
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DynaBench, DynamicVLA, ForeTime-VLA, MoveBench, OpenVLA, RLBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In real-world robot deployment, objects are often in motion and the same task repeats, so a policy must act on targets that move. Existing tabletop benchmarks for vision-language-action models mostly run in worlds that hold still. We present LIBERO-Belt, a simulated benchmark that extends LIBERO along two time axes to measure where current models stand. Objects, or their goal container, ride a conveyor belt at controlled speeds, and multi-instance scenes demand repeated cycles under an instruction that does not state the count. Every policy runs as an asynchronous server and is charged its measured inference latency in simulated time. The evaluation of six general-purpose models, two-frame variants, and two models built for moving objects yields three findings. First, a second input frame is the largest single improvement we measure on two of the three models. Second, charged latency changes the ranking of the models. Third, no model generalizes far beyond its training range on either held-out axis. The public $π_{0.5}$, finetuned with two differenced-image channels and served on an optimized path, which we call $π_Δ$, has the highest mean over the ten evaluation settings, 13.7 points above the strongest VLA baseline, the two-frame $π_{0.5}$, with the largest margins on held-out speeds and unseen repetition depths. On a real conveyor belt, $π_Δ$ has the most successes of the five deployed policies.

</details>

---

### [[20_Research/Papers/具身智能/Rethinking_High-Fidelity_View_Synthesis_Simple_Homography_Augmentation_for_Viewpoint-Robust_VLAs|Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs]]

![[assets/2612.25825_figure.png|800]]

- **arXiv**: [2612.25825](https://arxiv.org/abs/2612.25825)
- **PDF**: https://arxiv.org/pdf/2612.25825
- **详细分析**: [[20_Research/Papers/具身智能/Rethinking_High-Fidelity_View_Synthesis_Simple_Homography_Augmentation_for_Viewpoint-Robust_VLAs|Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs]]
- **作者**: Yusei Koen, Taiki Miyanishi, Yuta Oshima, Shu Morikuni, Daichi Azuma, Masahiro Suzuki, Yutaka Matsuo
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.4（加权：具身智能 0.9，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OpenVLA, RLBench, X-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models perform strongly across diverse language-conditioned manipulation tasks but remain sensitive to camera viewpoint changes. Recent 3D-aware augmentation methods address this challenge by generating observations from novel viewpoints through learned view synthesis or 3D reconstruction. However, generating these views is computationally expensive and requires additional pretrained models. To address these limitations, we propose SHARP (Simple Homography Augmentation for Robust Policies), a lightweight view-augmentation method that improves VLA robustness to unseen third-person camera viewpoints. For VLAs that combine third-person and wrist-camera observations, SHARP applies randomly sampled homographies to third-person images during policy finetuning while preserving the paired wrist observations and action labels. These inexpensive 2D transformations enable online augmentation of demonstrations from a single third-person viewpoint, without additional pretrained synthesis or reconstruction models. Evaluations on RLBench, LIBERO, and three real-robot tasks show that SHARP achieves success rates competitive with the evaluated view-synthesis methods at substantially lower augmentation cost. Compared with policies finetuned on the same data without augmentation, SHARP improves average success by 11.8 percentage points on RLBench and 16.4 percentage points on LIBERO across all evaluated viewpoints. On the real robot, the gain is 12.2 percentage points averaged over two shifted viewpoints. Our analyses indicate complementary roles for wrist-grounded control and geometric variation approximating viewpoint changes. These results suggest that lightweight geometric augmentation can suffice without faithful novel-view reconstruction when useful wrist observations remain available.

</details>

---

### [[20_Research/Papers/具身智能/Web-VLA_Pretraining_Generalist_Vision-Language-Action_Models_on_In-the-Wild_Internet_Videos|Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos]]

![[assets/2612.25745_figure.png|800]]

- **arXiv**: [2612.25745](https://arxiv.org/abs/2612.25745)
- **PDF**: https://arxiv.org/pdf/2612.25745
- **详细分析**: [[20_Research/Papers/具身智能/Web-VLA_Pretraining_Generalist_Vision-Language-Action_Models_on_In-the-Wild_Internet_Videos|Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos]]
- **作者**: Feng Jiang, YuAn Wang, Yuntian Wang, Yue Zhang, Shawn Xie, Yu Sun, Yifan Xie, Qian Li, Ruijun Zhang, Siyuan Ma, Xueyu Song, Yunpeng Mei...
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.6（加权：具身智能 3，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：EgoVLA, HumanNet, OpenVLA, Real-World, TransNet, UniVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalist Vision-Language-Action (VLA) models remain bottlenecked by manipulation data scale and diversity: robot-aligned sources such as teleoperation, handheld interfaces, and curated egocentric recordings ease domain alignment but face high collection cost and limited scene coverage, whereas open Internet videos offer rich objects, scenes, and skills yet consist largely of uncontrolled third-person footage, challenging action supervision extraction and cross-viewpoint, cross-embodiment transfer. We present Web-VLA to systematically investigate whether third-person-rich in-the-wild Internet videos provide effective, complementary supervision for VLA action pretraining. We build an automated curation pipeline integrating coarse-to-fine manipulation clip extraction, 3D hand motion estimation, quality filtering, and distribution resampling to distill 85K hours of pretraining data with explicit action supervision from 1.5M hours of raw videos. Within a unified state-action space, Web-VLA follows a three-stage training paradigm: action pretraining on the 85K-hour Internet corpus, heterogeneous mid-training on open-source egocentric human, real-robot, and simulation trajectories to bridge toward physical robot control, and downstream adaptation via agent-guided recursive self-improvement (RSI) that optimizes multi-source fine-tuning mixtures from task feedback. Ablations show that even atop large-scale egocentric human and robot data, third-person-dominated Internet pretraining yields substantial complementary gains across domain gaps. Web-VLA achieves a 76.22% mean success rate on RoboTwin 2.0 C2R---ranking first among evaluated VLA methods---and consistently outperforms $π_{0.5}$ in real-world out-of-distribution evaluations across tabletop arm and dexterous hand platforms. Project page: https://fffstrong.github.io/Web-VLA/.

</details>

---

### [[20_Research/Papers/机器人/Coop3rSLAM_Infrastructure-less_Cooperative_SLAM_with_Feed-forward_3D_Reconstruction_Priors|Coop3rSLAM: Infrastructure-less Cooperative SLAM with Feed-forward 3D Reconstruction Priors]]

![[assets/2612.25705_figure.png|800]]

- **arXiv**: [2612.25705](https://arxiv.org/abs/2612.25705)
- **PDF**: https://arxiv.org/pdf/2612.25705
- **详细分析**: [[20_Research/Papers/机器人/Coop3rSLAM_Infrastructure-less_Cooperative_SLAM_with_Feed-forward_3D_Reconstruction_Priors|Coop3rSLAM: Infrastructure-less Cooperative SLAM with Feed-forward 3D Reconstruction Priors]]
- **作者**: Justin Yue, Anatulya Nandi, Neda Farahmandi, Stanley Lew, Xiang Chen, Jiasi Chen, Srikanth V. Krishnamurthy, Hang Qiu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.7（加权：具身智能 0.3，大模型 0.1，机器人 1.3）
- **关联关键词**: Agent, Robotics, ComputerVision

#### 研究背景与动机

《Coop3rSLAM: Infrastructure-less Cooperative SLAM with Feed-forward 3D Reconstruction Priors》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Cooperative simultaneous localization and mapping (C-SLAM) underpins emerging multi-agent applications such as collaborative AR/VR and multi-agent robotics. While decentralized C-SLAM removes the reliance on central infrastructure, existing systems typically exchange sparse visual features over peer-to-peer links and rely on coupled joint pose graph optimization (PGO), where noisy inter-agent constraints can compound errors and deform locally consistent maps. In this paper, we present Coop3rSLAM, a decentralized, infrastructure-less monocular cooperative SLAM framework powered by dense 3D reconstruction priors from vision foundation models. Rather than coupling peer trajectories all together in a joint PGO, Coop3rSLAM decouples local trajectory optimization from inter-agent alignment: first, incoming peer keyframes are relocalized directly into each receiver's local map, turning the subsequent multi-agent merging and alignment step into a lightweight direct correspondence problem. To remain practical over peer-to-peer links, Coop3rSLAM further combines selective sharing with compression to minimize transmitted feature payloads. Evaluation on a public benchmark demonstrates that Coop3rSLAM achieves the lowest overall error (5.80 cm ATE RMSE), improving global map accuracy by 32.3%-65.7% over decentralized baselines while matching or surpassing centralized systems with 2.7x-43.2x lower data transmission. On real-world benchmarks, Coop3rSLAM further reduces error by 85.9% over a commercial method, while our four-agent prototype incurs minimal overhead of 0.7 GB more GPU memory at 8.6 FPS.

</details>

---

### [[20_Research/Papers/机器人/Comet_Growing_Full-Body_Motion_from_Egocentric_Observations|Comet: Growing Full-Body Motion from Egocentric Observations]]

![[assets/2612.25656_figure.png|800]]

- **arXiv**: [2612.25656](https://arxiv.org/abs/2612.25656)
- **PDF**: https://arxiv.org/pdf/2612.25656
- **详细分析**: [[20_Research/Papers/机器人/Comet_Growing_Full-Body_Motion_from_Egocentric_Observations|Comet: Growing Full-Body Motion from Egocentric Observations]]
- **作者**: Chaitanya Patel, Mathis Petrovich, Davis Rempe, Yufei Ye, Kevin Xie, Ehsan Adeli, Umar Iqbal, Jiefeng Li
- **cs 子类**: cs.CV, cs.GR, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《Comet: Growing Full-Body Motion from Egocentric Observations》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recovering full-body motion from head-mounted sensors is severely underconstrained: the camera trajectory is available, but the wearer's hands and body are observed only intermittently. Image-based detections introduce additional uncertainty, as errors like jitter can propagate into the reconstructed motion. We present Comet, a motion diffusion model that formulates egocentric full-body reconstruction as generative motion inpainting. Our camera-rooted motion representation includes joint ray-depth features, allowing heterogeneous observations to directly overwrite subsets of the motion features during generation. The camera trajectory specifies root motion, 3D wrist observations provide both ray and depth, and 2D body keypoints constrain joint rays while leaving depth unknown. Comet learns to complete the remaining motion through masked conditioning, accommodating varying combinations of sparse and intermittent observations. To handle unreliable detections, we introduce noise-aware conditioning that pairs each observation with a diffusion noise level reflecting its expected error. This allows Comet to follow clean observations closely while refining noisy ones through the learned motion prior. Comet outperforms prior methods in motion accuracy and quality, both on motion-capture benchmarks with simulated clean observations and on real-world benchmarks with noisy detections. We demonstrate its use in augmenting egocentric videos with full-body motion annotations for both human and humanoid robot skeletons.

</details>

---
