# cs.CV | Computer Vision and Pattern Recognition | 2026-12-01

#arxiv #ComputerScience

**论文数**: 16

### [[20_Research/Papers/具身智能/LoopCA_Joint_Embodied_4D_World_Modeling_with_Looped_Computation_and_Aligned_Camera-Action_Control|LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control]]

![[assets/2611.41903_first_page.png|800]]

- **arXiv**: [2611.41903](https://arxiv.org/abs/2611.41903)
- **PDF**: https://arxiv.org/pdf/2611.41903
- **详细分析**: [[20_Research/Papers/具身智能/LoopCA_Joint_Embodied_4D_World_Modeling_with_Looped_Computation_and_Aligned_Camera-Action_Control|LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control]]
- **作者**: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 2.6（加权：具身智能 1.5，世界模型 0.4，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control》归入 具身智能、机器人、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Anticipating how actions and cameras reshape the observed world is central to embodied intelligence. Joint embodied 4D world models achieve this by predicting future appearance and 3D geometry, serving as learned simulators for policy training and data generation. Video diffusion Transformers have become the mainstream backbone for such models, but face two challenges in robotics. First, joint appearance-geometry generation increases both parameters and latency with depth, making deployment on robots costly. Second, generalized camera-action control remains challenging, as actions and cameras are heterogeneous modalities lacking unified alignment. We present LoopCA, a looped dual-stream diffusion Transformer for efficient and accurate 4D world modeling under generalized camera-action control. LoopCA jointly generates RGB videos and pointmaps through dual streams that share a backbone, using stop-gradient laterals to pass RGB context to geometry. A looped core with logical-depth-specific conditioning and multi-exit supervision reduces backbone parameters and enables adjustable inference depth for lower latency. We render camera parameters and robot motion onto a shared pixel grid as per-pixel Plücker ray fields and Rendering-Aligned Action Fields (RAAFs), aligning camera and action conditions. On a camera-diverse RoboTwin benchmark, LoopCA achieves 27.91 dB PSNR and 3.67 cm 3D point error while reducing parameters by 35.7% relative to the non-looped baseline. Furthermore, two-loop inference reduces latency by 25.7% with only a 0.15 dB PSNR drop, and augmenting policies with LoopCA-generated views raises manipulation success by 61.8 percentage points. These results establish LoopCA as an efficient, accurate, and controllable 4D world model for robotics.

</details>

---

### [[20_Research/Papers/具身智能/Art2Sim_Learning_Physically_Executable_Full-Body_Humanoid_Interaction_with_Articulated_Objects_from_Video_Priors|Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors]]

![[assets/2611.41803_figure.png|800]]

- **arXiv**: [2611.41803](https://arxiv.org/abs/2611.41803)
- **PDF**: https://arxiv.org/pdf/2611.41803
- **详细分析**: [[20_Research/Papers/具身智能/Art2Sim_Learning_Physically_Executable_Full-Body_Humanoid_Interaction_with_Articulated_Objects_from_Video_Priors|Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors]]
- **作者**: Hang Ye, Yuan Xu, Baiting Zhan, Jinlu Zhang, Tianshu Wu, Qin Xu, Hao Dong, Yizhou Wang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Art2Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Videos offer a scalable source of whole-body human-object interactions, yet visually coherent trajectories recovered from them do not guarantee successful physical execution. This gap is especially acute for articulated objects, where a humanoid must sustain contact with the correct moving link and coordinate its whole body to drive the passive joint. We present Art2Sim, a complete video-to-physics pipeline that turns monocular interaction videos paired with articulated assets into physically executable humanoid skills. Contact-Aware Articulated Reconstruction tracks the articulation at the trajectory level and aligns the arm and hand with the moving link using vision-language contact cues and a grasp prior on the link surface. It recovers more accurate hand-link contact and smoother motion than prior articulated HOI reconstruction methods, while optimizing nearly 10 times faster on generated videos. Articulation-Guided Physics Refinement then learns a residual policy on top of a frozen pretrained whole-body tracker, allowing each per-asset policy to focus on contact and actuation across diverse trajectories of that object. Fine-grained contact and phase-grounded progress rewards keep the fingers on the moving link and pace the passive joint along the reference. On real videos, Art2Sim improves execution success from 38.6% for the strongest physics-based HOI baseline to 68.1%, while also leading on generated videos and motion-captured references. Moreover, under the same physics refiner, our reconstructions consistently outperform those of the strongest reconstruction baseline. Preliminary experiments on policy distillation and humanoid-robot retargeting suggest potential for downstream embodied applications.

</details>

---

### [[20_Research/Papers/大模型/RoMA_VLM_as_Universal_Robot_Policy_via_Environment_Scaling|RoMA: VLM as Universal Robot Policy via Environment Scaling]]

![[assets/2611.41797_first_page.png|800]]

- **arXiv**: [2611.41797](https://arxiv.org/abs/2611.41797)
- **PDF**: https://arxiv.org/pdf/2611.41797
- **详细分析**: [[20_Research/Papers/大模型/RoMA_VLM_as_Universal_Robot_Policy_via_Environment_Scaling|RoMA: VLM as Universal Robot Policy via Environment Scaling]]
- **作者**: Siyuan Hu, Haiwen Diao, Kairui Hu, Weichen Fan, Ziwei Liu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能, 世界模型
- **相关性评分**: 2.2（加权：具身智能 0.3，大模型 0.6，世界模型 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《RoMA: VLM as Universal Robot Policy via Environment Scaling》归入 机器人、大模型、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Computer Vision and Pattern Recognition 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images. We introduce RoMA, showing that VLMs can turn these native capabilities into both an agentic world model and an end-to-end robot policy. (i) VLM as agentic world model: a VLM coding agent synthesizes 5,000 executable simulation environments, each with an automatically verified success check, enabling RoMA-27B to train with zero external robot data or human demonstrations. (ii) VLM as robot policy: post-training Qwen3.8-27B inside these environments activates closed-loop physical reasoning, combining native 2D grounding, calibrated math over numerical camera and robot inputs, and iterative feedback to plan primitive actions without external perception tools while preserving multimodal and mathematical reasoning on seven benchmarks. (iii) Zero-shot transfer: RoMA-27B transfers directly to unseen simulators, hardware setups, and the real world. Scaling the pool from 100 to 5,000 environments lifts LIBERO-Pro success from 11.07% to 56.07%, with Spatial reaching 70.8% and surpassing policies trained directly with RL on LIBERO. On RoboLab-120, RoMA-27B achieves the highest overall success at 39.3% and a 53.0 Score, outperforming both DROID-trained policies and Isaac Sim RL models. In the real world, it achieves 76.7% success across 30 trials on high-precision tasks including tight-clearance insertion, upright stacking, and multi-stage manipulation. These results show that VLMs can both model physical worlds and act zero-shot via environment scaling, offering a direct path toward universal robot policies.

</details>

---

### [[20_Research/Papers/具身智能/GRAF-VLA_Gradient-Weighted_Relevance_Attribution_for_Flow-Matching_Vision-Language-Action_Models|GRAF-VLA: Gradient-Weighted Relevance Attribution for Flow-Matching Vision-Language-Action Models]]

![[assets/2611.40869_figure.png|800]]

- **arXiv**: [2611.40869](https://arxiv.org/abs/2611.40869)
- **PDF**: https://arxiv.org/pdf/2611.40869
- **详细分析**: [[20_Research/Papers/具身智能/GRAF-VLA_Gradient-Weighted_Relevance_Attribution_for_Flow-Matching_Vision-Language-Action_Models|GRAF-VLA: Gradient-Weighted Relevance Attribution for Flow-Matching Vision-Language-Action Models]]
- **作者**: Vidhi Agrawal, Konstantinos Stefanidis, Alexandros Iosifidis
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.0（加权：具身智能 2.7，机器人 0.3）
- **关联关键词**: Multimodal

#### 研究背景与动机

《GRAF-VLA: Gradient-Weighted Relevance Attribution for Flow-Matching Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：GRAF-VLA, Meta-World, OpenVLA, U-Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models increasingly combine pretrained vision-language backbones with diffusion- or flow-matching-based action decoders, whose cross-attention is rectangular and repeatedly evaluated across denoising steps. However, existing post-hoc explainability methods do not explicitly account for this structure. We introduce GRAF-VLA, which aggregates rectangular cross-attention relevance across steps, heads, and layers, combining it with self-attention relevance and Grad x Input state attribution to produce relevance maps over visual, language, and state inputs in a single backward pass. We evaluate the resulting explanations through causal interventions, using per-step action-distance measurements and adaptive closed-loop rollouts on Meta-World MT50 and LIBERO, with Evo-1 as the evaluation model. Comparisons with attention-based baselines (AGVP) and random-region controls demonstrate that GRAF-VLA identifies task-relevant input regions, consistently outperforming random controls and achieving competitive performance against AGVP across both environments. Its results further highlight the benefits of explicitly accounting for different structures of diffusion-based VLA policies. Overall, we contribute an attribution method tailored to diffusion-based VLA policies and a causal evaluation methodology for assessing their explanations.

</details>

---

### [[20_Research/Papers/具身智能/MOSAIC-VLA_Merged_Visual_Tokens_Need_Their_Weight_Back|MOSAIC-VLA: Merged Visual Tokens Need Their Weight Back]]

![[assets/2611.40787_figure.png|800]]

- **arXiv**: [2611.40787](https://arxiv.org/abs/2611.40787)
- **PDF**: https://arxiv.org/pdf/2611.40787
- **详细分析**: [[20_Research/Papers/具身智能/MOSAIC-VLA_Merged_Visual_Tokens_Need_Their_Weight_Back|MOSAIC-VLA: Merged Visual Tokens Need Their Weight Back]]
- **作者**: Jinghao Zhou, Qichen Tan, Xiaojie Zhang, Ziyi Liu, Jiajie Xu, He Huang, Xing Gao, Min Zhang, Zhijun Li
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《MOSAIC-VLA: Merged Visual Tokens Need Their Weight Back》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：MOSAIC-VLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Visual token merging accelerates vision-language-action (VLA) policies but can reduce the attention allocated to retained visual information. A representative of multiple patches contributes only one attention key, reducing the region's attention weight relative to unchanged nonvisual tokens. We identify this effect as readout dilution and isolate its impact on closed-loop control in $\pi_{0.5}$ and OpenVLA-OFT. Reducing visual attention while retaining all tokens roughly halves LIBERO success. Conversely, adding the log member count to uniformly merged tokens' attention logits raises $\pi_{0.5}$ success from 12.0% to 67.5% at 16 tokens per camera, without changing the merged representations. An attention-mass decomposition separates a query-independent count deficit from a representation-dependent residual. Experiments further show that encoder-only correction cannot substitute for correction along the policy's readout paths, where visual and nonvisual keys compete. These findings motivate MOSAIC-VLA, a training-free compressor that combines a parameter-free count bias across all visual readout paths with an adaptive spatial partition to reduce merging distortion. With 75% fewer visual tokens, MOSAIC-VLA keeps average LIBERO success within 0.8 percentage points of the uncompressed policy in both families, with a $1.7$-$1.8\times$ request-level speedup. Across two real-robot tasks with 100 trials per configuration in total, uniform merging succeeds once, count correction raises this to 30 successes, and the full method reaches 85, compared with 81 for the uncompressed policy.

</details>

---

### [[20_Research/Papers/具身智能/PruneCheck_Closed-Loop_Selection_for_Safe_Pruning_of_Vision-Language-Action_Policies|PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies]]

![[assets/2611.40453_figure.png|800]]

- **arXiv**: [2611.40453](https://arxiv.org/abs/2611.40453)
- **PDF**: https://arxiv.org/pdf/2611.40453
- **详细分析**: [[20_Research/Papers/具身智能/PruneCheck_Closed-Loop_Selection_for_Safe_Pruning_of_Vision-Language-Action_Policies|PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies]]
- **作者**: Duy Tran Thanh, Thien-Phuc Doan, Long Nguyen-Vu, Ngo Tan Vu Khanh
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 2.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DeeR-VLA, EfficientVLA, MoLe-VLA, OpenVLA, SmolVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies achieve strong results in robot manipulation. Their size makes deployment on robot hardware costly, so they are pruned. Current methods select the components to remove with importance scores borrowed from language-model pruning. These scores are computed without running the policy. They can select components that the closed-loop policy cannot run without. One aggregate success rate does not reveal this error. We propose PruneCheck, a closed-loop pruning framework that selects the components to keep by paired ablation instead of by score. Cheap scores only rank the candidates. Exact paired tests on identical initial states, registered in advance, decide which candidate is kept. On eight public VLA-Adapter checkpoints, PruneCheck reduces 24 gated fusion connections to one while preserving task success on all eight. The learned gate selects a sufficient connection on five checkpoints. Block Influence, the score of ShortGPT and EfficientVLA, does so on two. Its choices reduce success from 100% to 0% on one task suite. On the shipped checkpoint, the pruned policy reaches 91.8% success against 93.0% over 500 episodes. PruneCheck costs 6 to 9 GPU-hours per checkpoint on one GPU.

</details>

---

### [[20_Research/Papers/具身智能/WorldAug_Augmenting_Robot_Demonstrations_through_Physical-World_Randomization_and_Controlled_Perturbations|WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations]]

![[assets/2611.40282_figure.png|800]]

- **arXiv**: [2611.40282](https://arxiv.org/abs/2611.40282)
- **PDF**: https://arxiv.org/pdf/2611.40282
- **详细分析**: [[20_Research/Papers/具身智能/WorldAug_Augmenting_Robot_Demonstrations_through_Physical-World_Randomization_and_Controlled_Perturbations|WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations]]
- **作者**: Imran Kabir, Yaoyu He, Md Alimoor Reza, Syed M. Billah
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.9，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Physical-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning from demonstration requires data that cover the visual and physical conditions a robot will encounter. Collecting this variation manually is labor-intensive, while augmentation must preserve consistency between observations and executable actions. We present WorldAug, a system that turns a verified seed demonstration into a repeatable physical data-generation process. For each task variant, the system reuses the authored task structure: a Doer robot executes the task with controlled perturbations and resets the target, while a Randomizer robot adds and relocates physical objects between episodes. Each additional episode records observations and actions from the same physical interaction. Our prototype pairs a fixed-base Trossen WidowX arm with a Stretch 3 mobile manipulator and supports variation in target placement, distractors, illumination, and pre-grasp approaches. In a pick-and-place study with eight target objects, eight seed demonstrations produce 480 additional physical episodes. Fine-tuning $\pi_{0.5}$, a vision-language-action (VLA) model, on the generated dataset increases success from 8.33% to 95.83% under target-position variation and from 4.17% to 66.67% with 11 distractors, compared with a 16-demonstration manual baseline. MT-ACT, a policy trained from scratch, also benefits from the generated data. With varied target positions, its success rate increases from 0.00% to 45.83% without distractors and from 0.00% to 29.17% with 11 distractors.

</details>

---

### [[20_Research/Papers/机器人/DexHOI_A_Dataset_of_High-Speed_Hand-Object_Interactions_for_Understanding_and_Learning_Dexterous_Manipulation|DexHOI: A Dataset of High-Speed Hand-Object Interactions for Understanding and Learning Dexterous Manipulation]]

![[assets/2611.39826_figure.png|800]]

- **arXiv**: [2611.39826](https://arxiv.org/abs/2611.39826)
- **PDF**: https://arxiv.org/pdf/2611.39826
- **详细分析**: [[20_Research/Papers/机器人/DexHOI_A_Dataset_of_High-Speed_Hand-Object_Interactions_for_Understanding_and_Learning_Dexterous_Manipulation|DexHOI: A Dataset of High-Speed Hand-Object Interactions for Understanding and Learning Dexterous Manipulation]]
- **作者**: Leiyao Cui, Lifang Liang, Lecheng Ruan, Zihang Zhao
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.2（加权：具身智能 1.5，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI, Systems

#### 研究背景与动机

《DexHOI: A Dataset of High-Speed Hand-Object Interactions for Understanding and Learning Dexterous Manipulation》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：HandOccNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Capturing fine-grained human hand-object interactions (HOIs) is essential for machines to understand and learn manipulation skills. However, existing datasets offer limited coverage of dexterous manipulation involving intricate hand movements and complex object dynamics, such as pen spinning. To address this gap, we introduce DexHOI, a high-speed, multi-view dataset of HOIs captured by eight synchronized cameras operating at 400Hz. DexHOI comprises 272 sequences across 17 dexterous manipulation tasks, totaling 11 million frames, and provides fine-grained observations of rapid hand movements and object dynamics. To demonstrate its broad utility, we establish three complementary benchmarks spanning perception, prediction, and robot learning: (1) egocentric hand reconstruction, which recovers hand poses from egocentric visual observations; (2) hand-conditioned object dynamics prediction, which forecasts future object states conditioned on the current object state and hand actions; and (3) dexterous robot learning, which leverages human interaction data to learn robotic dexterous manipulation policies. We envision DexHOI as a foundation for advancing high-speed hand-object interaction understanding, object dynamics modeling, and human-inspired dexterous robot learning.

</details>

---

### [[20_Research/Papers/具身智能/EmbodiedBrain_3D_Visual_Harness_for_Embodied_Agents|EmbodiedBrain: 3D Visual Harness for Embodied Agents]]

![[assets/2611.39655_figure.png|800]]

- **arXiv**: [2611.39655](https://arxiv.org/abs/2611.39655)
- **PDF**: https://arxiv.org/pdf/2611.39655
- **详细分析**: [[20_Research/Papers/具身智能/EmbodiedBrain_3D_Visual_Harness_for_Embodied_Agents|EmbodiedBrain: 3D Visual Harness for Embodied Agents]]
- **作者**: Xinze Du, Haokai Zhang, Chi Zhang, Yunze Zhang, Zichong Shi, Linhao Zhong, Kaijun Wang, Changtao Miao, Chenchen Jing, Yuhang Ding, Liyang Li, Muzhi Zhu...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.2（加权：具身智能 1.5，大模型 0.4，机器人 0.3）
- **关联关键词**: Agent, EmbodiedAI, RL

#### 研究背景与动机

《EmbodiedBrain: 3D Visual Harness for Embodied Agents》归入 具身智能、大模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EXPRESS-Bench, EmbodiedEval, GOAT-Bench, HM-EQA, SpatialWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

What do embodied agents call for in a 3D visual harness? To unleash the capabilities of existing vision--language models (VLMs) for embodied decision-making, we present EmbodiedBrain, a 3D visual harness that combines a model-managed memory bank, a flexible joint action space and pluggable task interfaces. The memory bank retains task-relevant information, including progress records, object locations, visual evidence and scene knowledge, while stored locations are visualized on bird's-eye views (BEV) alongside scene geometry and interaction history. Through joint action space, the model actively manages the memory bank and selects navigation targets by pointing in overhead view or BEV. Moreover, pluggable task interfaces then translate model actions into task-specific operations, adapting EmbodiedBrain to multiple embodied tasks. Experiments across vision-and-language navigation, object-goal navigation, lifelong tasks, embodied question answering and interaction tasks show competitive results without task-specific policy fine-tuning. Deployment on a Unitree G1 further validates EmbodiedBrain's effectiveness on a real-world long-horizon task requiring planning and memory. Further analyses offer insights into the design principles underlying its effectiveness. Code will be released.

</details>

---

### [[20_Research/Papers/具身智能/UAV-CinePilot_Can_Embodied_Foundation_Models_Master_Autonomous_Aerial_Cinematography|UAV-CinePilot: Can Embodied Foundation Models Master Autonomous Aerial Cinematography?]]

![[assets/2611.39384_figure.png|800]]

- **arXiv**: [2611.39384](https://arxiv.org/abs/2611.39384)
- **PDF**: https://arxiv.org/pdf/2611.39384
- **详细分析**: [[20_Research/Papers/具身智能/UAV-CinePilot_Can_Embodied_Foundation_Models_Master_Autonomous_Aerial_Cinematography|UAV-CinePilot: Can Embodied Foundation Models Master Autonomous Aerial Cinematography?]]
- **作者**: Xiangdong Li, Jianli Sun, Sibing Wei, Siyao Liu, Changtao Miao, Jian Di, Deyi Ji, Yonglin Tian
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: EmbodiedAI, ComputerVision

#### 研究背景与动机

《UAV-CinePilot: Can Embodied Foundation Models Master Autonomous Aerial Cinematography?》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AIR-VLA, AirSim, CineTechBench, CosFly-VLA, EmbodiedBench, MM-UAVBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Language-guided aerial cinematography requires an unmanned aerial vehicle (UAV) to translate natural-language instructions into coordinated flight and camera motions while maintaining desired visual relationships with a subject. Unlike point-goal navigation or generic target tracking, autonomous filming demands simultaneous control over target-relative geometry, camera trajectory, and image framing. To systematically benchmark end-to-end embodied policies on this task, we introduce UAV-CinePilot, a closed-loop aerial cinematography benchmark. We define a structured photography task space with five factors: target state, relative distance, relative azimuth, relative elevation, and framing. Within this space, we instantiate four foundational shot families into 41 concrete cinematography semantics. Using Unreal Engine 5.5 and AirSim, we collect 9,840 language-annotated filming episodes across ten simulation environments and 149 subject instances. We further propose six complementary metrics to decouple motion correctness, task progress, subject retention, image framing, and extraneous motion. Closed-loop evaluations of nine representative policies across 2,460 test cases reveal a clear capability gap: while current embodied foundation models and action policies execute basic camera motions and keep subjects broadly in view, they struggle to sustain requested framing during motion, adapt to moving targets, and coordinate multiple simultaneous filming constraints.

</details>

---

### [[20_Research/Papers/强化学习/Amortizing_Object-Trajectory_Tracking_with_a_Differentiable_Contact_World_Model|Amortizing Object-Trajectory Tracking with a Differentiable Contact World Model]]

![[assets/2611.39343_figure.png|800]]

- **arXiv**: [2611.39343](https://arxiv.org/abs/2611.39343)
- **PDF**: https://arxiv.org/pdf/2611.39343
- **详细分析**: [[20_Research/Papers/强化学习/Amortizing_Object-Trajectory_Tracking_with_a_Differentiable_Contact_World_Model|Amortizing Object-Trajectory Tracking with a Differentiable Contact World Model]]
- **作者**: Zhewen He, Junyi Hu, Jiazhao Liang, Haomian Huang, Shuaihang Yuan, Yi Fang
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 强化学习, 具身智能
- **相关性评分**: 2.12（加权：具身智能 0.3，强化学习 0.36，世界模型 0.96，机器人 0.5）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《Amortizing Object-Trajectory Tracking with a Differentiable Contact World Model》归入 世界模型、机器人、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OrbiSim, PointWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Teaching a robot arm a large library of contact-rich skills typically requires repeated model-free reinforcement learning, whose cost grows with every new task. We cast manipulation as object-trajectory imitation, where a single policy must make an object follow a target 6-DoF trajectory, and ask whether one differentiable world model can amortize policy learning across tens of thousands of such trajectories. We introduce ObjMimic, whose contact-patch world model operates on partial point clouds and couples contacts through friction-cone-constrained impulses. A learned reliability gate controls analytic policy gradients near contact transitions, without requiring a differentiable simulator. Trajectories are drawn from a procedural generator with controlled contact regimes and from 6-DoF object motions recovered from human-object interaction videos. On these trajectories, ObjMimic reaches 78.2% tracking success and matches a fixed target success rate with 12.7 times fewer simulator steps than PPO in the same simulator, and its training cost grows far more slowly with the number of trajectories than that of PPO, rising mainly with the number of distinct contact regimes. The resulting policy tracks trajectories of unseen objects and transfers to a real arm.

</details>

---

### [[20_Research/Papers/具身智能/TrackWAM_Learning_Predictive_Dynamics_for_Embodied_Visual_Tracking|TrackWAM: Learning Predictive Dynamics for Embodied Visual Tracking]]

![[assets/2611.39292_figure.png|800]]

- **arXiv**: [2611.39292](https://arxiv.org/abs/2611.39292)
- **PDF**: https://arxiv.org/pdf/2611.39292
- **详细分析**: [[20_Research/Papers/具身智能/TrackWAM_Learning_Predictive_Dynamics_for_Embodied_Visual_Tracking|TrackWAM: Learning Predictive Dynamics for Embodied Visual Tracking]]
- **作者**: Zeying Gong, Heting Ying, Peng Liu, Yangyi Zhong, Rong Li, Tiancheng Zhao, Junwei Liang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.1（加权：具身智能 1.5，大模型 0.1，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《TrackWAM: Learning Predictive Dynamics for Embodied Visual Tracking》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：EVT-Bench, ForkTrack-Bench, OmTrackVLA, Real-World, TrackVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied visual tracking requires a robot to follow a moving target from egocentric observations. Visually similar distractors and occlusions create perceptual ambiguity, while uncertainty in target motion complicates planning. Inference latency further limits how quickly the robot can adapt. We propose TrackWAM, a lightweight tracking framework that combines spatial supervision with prediction-conditioned control. Its Track Perceiver Blocks fuse the target template with visual history to form target-conditioned spatiotemporal representations. The World Expert combines these representations with current and predicted visual features to estimate the target's current and future spatial states. The Action Expert uses both states and their latent representations to generate a short robot trajectory. We also introduce ForkTrack-Bench, a benchmark with controlled target-distractor appearance similarity and alternative target trajectories that branch from shared observation-action histories. TrackWAM achieves state-of-the-art performance on both EVT-Bench and ForkTrack-Bench, with lower inference latency than all evaluated open-source MLLM-based baselines. On the Unitree Go2 robot, TrackWAM achieves an overall success rate of 80.0% and an average inference latency of 100.2 ms across indoor layouts, outdoor walkways, and crowded scenes. Code and dataset are available on our project page.

</details>

---

### [[20_Research/Papers/具身智能/ActPrune_Action-Sensitive_Pruning_of_Gaussian_World_Models_for_Robotic_Manipulation|ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation]]

![[assets/2611.39215_figure.png|800]]

- **arXiv**: [2611.39215](https://arxiv.org/abs/2611.39215)
- **PDF**: https://arxiv.org/pdf/2611.39215
- **详细分析**: [[20_Research/Papers/具身智能/ActPrune_Action-Sensitive_Pruning_of_Gaussian_World_Models_for_Robotic_Manipulation|ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation]]
- **作者**: Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型
- **相关性评分**: 3.5（加权：具身智能 1.2，世界模型 1，机器人 1.3）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation》归入 机器人、具身智能、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用 Transformer/基础模型结构；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EfficientVLA, PhysMani-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

3D Gaussian Splatting is moving from view synthesis into robotics, where online Gaussian world models let manipulation policies act on the predicted motion of objects. Fitting and reading tens of thousands of Gaussians at every step is costly, so these models need pruning, but existing pruning criteria were designed for rendering: they rank a Gaussian by its contribution to the image. A robot is judged by whether its task succeeds, not by how the scene renders. We show that the rendering quality of a pruned world model does not decide the success of the policy that reads it, and we redesign the pruning criterion around the action. ActPrune (action-sensitive pruning) scores each Gaussian by the sensitivity of the predicted action to its position and motion coefficients, the only quantities the policy reads, estimated once per episode with two randomized Jacobian projections. It keeps all robot Gaussians and fills the budget with the highest-scoring others, without retraining. On PhysMani-Bench we prune 97% of the non-robot Gaussians with ActPrune and, at the same budget, with five existing criteria: opacity and four rendering-based ones. ActPrune stays on par with the full model (46.3% against 44.7% mean success rate over the 16 task variants), whereas the other criteria fall to between 42.8% and 37.3%, the latter barely above the 36.6% of a policy that keeps only the robot. The criteria that render the pruned scene best (up to XX.X dB PSNR) keep almost none of the task objects, while ActPrune renders it worst (YY.Y dB). At this budget, the peak GPU memory of world model and policy falls from 3.6 to 2.2 GiB and each decision is 1.13x faster.

</details>

---

### [[20_Research/Papers/具身智能/Compatibility-Conditioned_Policy_Preservation_for_Continual_Vision-Language-Action_Learning|Compatibility-Conditioned Policy Preservation for Continual Vision-Language-Action Learning]]

![[assets/2611.38725_figure.png|800]]

- **arXiv**: [2611.38725](https://arxiv.org/abs/2611.38725)
- **PDF**: https://arxiv.org/pdf/2611.38725
- **详细分析**: [[20_Research/Papers/具身智能/Compatibility-Conditioned_Policy_Preservation_for_Continual_Vision-Language-Action_Learning|Compatibility-Conditioned Policy Preservation for Continual Vision-Language-Action Learning]]
- **作者**: Li-Jun Zhao, Haowen Xiao, Haoqian Wang, Bairan Zhang, Shizhe Zhang, Zhen-Duo Chen, Xin-Shun Xu, Wanhua Li
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 2.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Compatibility-Conditioned Policy Preservation for Continual Vision-Language-Action Learning》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：AtomicVLA, Continual-VLA, Info-VLA, Real-World, URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Continual learning of vision-language-action (VLA) models aims to preserve previously learned behaviors while acquiring new manipulation tasks, requiring a careful balance between stability and plasticity. However, conventional preservation strategies from continual learning, including experience replay and knowledge distillation, face two challenges when applied to VLA policies. Experience replay provides limited supervision over historical observation-instruction conditions, leaving potentially useful conditions without explicit preservation constraints. Meanwhile, knowledge distillation may introduce conflicting supervision targets when applied under the task-aligned conditions, restricting new-task acquisition. To address these challenges, we propose a novel Compatibility-Conditioned Policy Preservation (C2P2) method. Cross-condition policy preservation pairs available observations with instructions from different tasks, using distinct instruction conditions to separate preservation targets from ground-truth action supervision. Furthermore, perceptual compatibility is estimated from instruction-derived object cues and vision-language similarities to adaptively select observations and weight preservation constraints. Experiments on simulation benchmarks and real-world robotic manipulation tasks demonstrate that our method improves policy preservation and overall continual learning performance. Project website: this https URL .

</details>

---

### [[20_Research/Papers/强化学习/DexWM-Bench_Evaluating_Fine-Grained_Control_and_Interaction_Fidelity_for_Dexterous_World_Models|DexWM-Bench: Evaluating Fine-Grained Control and Interaction Fidelity for Dexterous World Models]]

![[assets/2611.38699_figure.png|800]]

- **arXiv**: [2611.38699](https://arxiv.org/abs/2611.38699)
- **PDF**: https://arxiv.org/pdf/2611.38699
- **详细分析**: [[20_Research/Papers/强化学习/DexWM-Bench_Evaluating_Fine-Grained_Control_and_Interaction_Fidelity_for_Dexterous_World_Models|DexWM-Bench: Evaluating Fine-Grained Control and Interaction Fidelity for Dexterous World Models]]
- **作者**: Xinyi Chen, Bin Wang, Zhongxi Chen, Haotian Liang, Kailin Li, Zhixuan Liang, Yao Mu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，世界模型 0.8，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《DexWM-Bench: Evaluating Fine-Grained Control and Interaction Fidelity for Dexterous World Models》归入 具身智能、世界模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Ctrl-World, DexWM-Bench, H2R-Bench, KineBench, RoboWM-Bench, UniSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models for dexterous manipulation promise to support planning and policy learning by predicting the consequences of robot actions. Their utility depends on faithfully capturing fine-grained finger motions and hand-object interactions, where small control differences can change manipulation outcomes. However, existing evaluation methods provide limited systematic coverage of these dynamics. To address this gap, we introduce DexWM-Bench, a dedicated benchmark that evaluates dexterous world models along three complementary dimensions, namely fine-grained control accuracy, interaction fidelity, and downstream execution utility. It combines full-task sequences, critical interaction clips covering both successful and failed outcomes, and controlled action comparisons that isolate the motion of a targeted arm or finger. These evaluations examine whether commanded motions are realized, whether object responses and interaction outcomes match the reference, and whether generated videos support task execution when decoded into robot actions. We further evaluate generalization across appearance changes, object replacements, and novel tasks. We evaluate multiple widely-used world models spanning general-purpose video generators, action-conditioned world models, and world action models under the same protocol. Our results motivate action-conditioning mechanisms tailored to dexterous hands and persistent modeling of object states through occlusion.

</details>

---

### [[20_Research/Papers/具身智能/InterScenes_A_Multimodal_Interaction-Evolution_Dataset_for_VLA_Evaluation_and_Safety_Validation_in_Automated_Driving|InterScenes: A Multimodal Interaction-Evolution Dataset for VLA Evaluation and Safety Validation in Automated Driving]]

![[assets/2611.38619_figure.jpg|800]]

- **arXiv**: [2611.38619](https://arxiv.org/abs/2611.38619)
- **PDF**: https://arxiv.org/pdf/2611.38619
- **详细分析**: [[20_Research/Papers/具身智能/InterScenes_A_Multimodal_Interaction-Evolution_Dataset_for_VLA_Evaluation_and_Safety_Validation_in_Automated_Driving|InterScenes: A Multimodal Interaction-Evolution Dataset for VLA Evaluation and Safety Validation in Automated Driving]]
- **作者**: Mengjie Tian, Xinrui Zhang, Peizhi Zhang, Guirong Zhuo, Zhuoren Li, Qixiang Zhang, Junpeng Huang, Haojie Feng, Lu Xiong
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.8，大模型 0.7，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《InterScenes: A Multimodal Interaction-Evolution Dataset for VLA Evaluation and Safety Validation in Automated Driving》归入 具身智能、大模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Understanding and responding to dynamic interactions is fundamental to automated driving systems (ADSs), particularly end-to-end and vision-language-action (VLA) models. However, many existing interaction-oriented datasets primarily support short-horizon motion forecasting and rarely characterize the temporal evolution of traffic interactions, including conflict formation, risk escalation, and eventual resolution. Moreover, these datasets are often trajectory-centric and lack synchronized onboard multimodal observations and physically grounded descriptions of interaction evolution, limiting their utility for VLA evaluation and safety validation. We introduce InterScenes, a real-world multimodal interaction-evolution dataset for VLA evaluation and safety validation. InterScenes represents traffic interactions as temporal processes and provides synchronized multi-view images, LiDAR point clouds, ego and surrounding-agent trajectories, and physically grounded interaction-evolution descriptions. We develop a trajectory-enhanced vision-language model annotation pipeline integrating visual observations with trajectory-derived physical cues to automatically generate these descriptions. The dataset contains 1,190 interaction episodes spanning diverse road environments, traffic participants, and interaction types, including interactive takeovers, with 24.2% of episodes exhibiting a minimum time-to-conflict-point difference below 3 s. Cross-dataset evaluation shows that InterScenes poses greater challenges to VLA-based trajectory planning, while physically grounded interaction-evolution descriptions improve the physical fidelity of semantic-guided scenario generation in simulation and support proving-ground deployment for ADS safety validation. Project page: this https URL .

</details>

---
