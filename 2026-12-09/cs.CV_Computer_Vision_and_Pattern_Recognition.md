# cs.CV | Computer Vision and Pattern Recognition | 2026-12-09

#arxiv #ComputerScience

**论文数**: 11

### [[20_Research/Papers/具身智能/VAGA_Towards_Scalable_Subtask_Supervision_for_Robot_Foundation_Models|VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models]]

![[assets/2612.13611_figure.png|800]]

- **arXiv**: [2612.13611](https://arxiv.org/abs/2612.13611)
- **PDF**: https://arxiv.org/pdf/2612.13611
- **详细分析**: [[20_Research/Papers/具身智能/VAGA_Towards_Scalable_Subtask_Supervision_for_Robot_Foundation_Models|VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models]]
- **作者**: Zijing Hu, Fengda Zhang, Kesen Zhao, Jiachun Pan, Mingze Zhou, Weijia Wu, Kun Kuang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型, 大模型
- **相关性评分**: 2.3（加权：具身智能 0.9，大模型 0.1，世界模型 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models》归入 机器人、具身智能、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：VAGA-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation. Existing approaches based on vision-language models (VLMs) can overlook key events in robot videos, limiting the accuracy of subtask annotations. To address this issue, we propose Visual Action-Grounded subtask Annotation (VAGA). Our key insight is that visual observations around changes in the motion patterns of individual robot body parts provide key evidence of task progress. VAGA detects visual signal changes to localize action event boundaries, then uses visual evidence from boundary frames to guide a VLM in aggregating action events into subtasks. Experiments on our human-annotated VAGA-Bench and downstream robot learning tasks demonstrate improved temporal annotation quality and effective supervision for high-level policies, VLA models, and world models. The project page of this work is available at https://hu-zijing.github.io/VAGA/

</details>

---

### [[20_Research/Papers/机器人/A_Temporal_Geometric-Information_Coordination_Framework_for_Smile_Authenticity_Recognition_Toward_Socially_Aware_Robotics|A Temporal Geometric-Information Coordination Framework for Smile Authenticity Recognition: Toward Socially Aware Robotics]]

![[assets/2612.13598_figure.png|800]]

- **arXiv**: [2612.13598](https://arxiv.org/abs/2612.13598)
- **PDF**: https://arxiv.org/pdf/2612.13598
- **详细分析**: [[20_Research/Papers/机器人/A_Temporal_Geometric-Information_Coordination_Framework_for_Smile_Authenticity_Recognition_Toward_Socially_Aware_Robotics|A Temporal Geometric-Information Coordination Framework for Smile Authenticity Recognition: Toward Socially Aware Robotics]]
- **作者**: Seyed Ali Eshtehardian, Jason Moore, Christoph Adami
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics

#### 研究背景与动机

《A Temporal Geometric-Information Coordination Framework for Smile Authenticity Recognition: Toward Socially Aware Robotics》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Distinguishing genuine from posed smiles is a challenging aspect of facial behavior recognition in socially aware robotics. We propose Temporal Geometric Information Coordination (T-GIC), a compact feature extraction framework that augments conventional facial geometry with signed, symmetric short-lag correlations between eyebrow and cheek trajectories. On PEDFE, T-GIC improves mean ROC-AUC from 0.7905 to 0.8109 under repeated nested subject-disjoint cross-validation, adding only 12 coordination features. Lag-specific ablations, adapted facial-dynamics baselines, temporal surrogate controls, and subject-level robustness analyses provide evidence of its complementary discriminative value on PEDFE. Supplementary feature-level investigations on KDEF-dyn, DISFA, and DISFA+ characterize cross-region temporal dependencies across different facial-expression conditions. These findings highlight the potential of compact, interpretable temporal representations for smile authenticity recognition in socially aware robotic systems.

</details>

---

### [[20_Research/Papers/机器人/AERIS-SLAM_Active-Emitter_Robust_Infrared_Structural_SLAM_for_Extreme_Low-Light_Scenes|AERIS-SLAM: Active-Emitter Robust Infrared Structural SLAM for Extreme Low-Light Scenes]]

![[assets/2612.13533_figure.png|800]]

- **arXiv**: [2612.13533](https://arxiv.org/abs/2612.13533)
- **PDF**: https://arxiv.org/pdf/2612.13533
- **详细分析**: [[20_Research/Papers/机器人/AERIS-SLAM_Active-Emitter_Robust_Infrared_Structural_SLAM_for_Extreme_Low-Light_Scenes|AERIS-SLAM: Active-Emitter Robust Infrared Structural SLAM for Extreme Low-Light Scenes]]
- **作者**: Nathan Shankar, Hujun Yin, Pawel Ladosz
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: ComputerVision, Systems

#### 研究背景与动机

《AERIS-SLAM: Active-Emitter Robust Infrared Structural SLAM for Extreme Low-Light Scenes》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：CIDNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Active infrared (IR) stereo cameras provide intensity and depth even when lights are absent, making them an alternative for robots in low-light and unlit environments. Their projector, however, also projects a dense dot pattern onto every IR frame. Because a dot's image position follows the depth of the surface it lands on rather than camera motion, a feature tracker that locks onto the pattern can report almost no movement while the camera travels several metres. We present AERIS-SLAM, a sparse IR-depth SLAM system that removes projector responses with morphological opening and tracks scene boundaries instead. On six Vicon referenced indoor recordings, unmodified ORB-SLAM3 stays initialised on raw IR yet fails to detect any motion over 7.9 to 26.4m paths, while AERIS-SLAM tracks every frame with minimal absolute trajectory error. Component tests show that suppressing the pattern alone is not enough, and that the correlated residual and directional weighting are what make tracking reliable.

</details>

---

### [[20_Research/Papers/具身智能/WorldRehearsal_A_Training-Free_Agent_System_for_Control_and_Memory_in_Video_World_Models|WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models]]

![[assets/2612.13168_figure.jpg|800]]

- **arXiv**: [2612.13168](https://arxiv.org/abs/2612.13168)
- **PDF**: https://arxiv.org/pdf/2612.13168
- **详细分析**: [[20_Research/Papers/具身智能/WorldRehearsal_A_Training-Free_Agent_System_for_Control_and_Memory_in_Video_World_Models|WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models]]
- **作者**: Yangbo Bian, Donghai Hong, Jiayi Zhou, Yaodong Yang, Juntao Dai, Jiaming Ji, Boyuan Chen
- **cs 子类**: cs.CV
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型
- **相关性评分**: 1.2（加权：大模型 0.4，世界模型 0.8）
- **关联关键词**: Agent, EmbodiedAI, ComputerVision

#### 研究背景与动机

《WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models》归入 世界模型、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：LingBot-World, WBench, WonderWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models aim to simulate environments that respond to actions and remain coherent over time. Yet pretrained video models face a trade-off between visual fidelity and their ability to follow instructions reliably and preserve scene consistency over long interactions. We introduce WorldRehearsal, a training-free agent system that separates world reasoning and memory from visual generation. The system harness interprets instructions, plans motion, and maintains a persistent world state, while a frozen video model synthesizes visual observations. Visual references and prompts convey the agent's plans and memory to the generator, whose outputs inform subsequent interactions. Across five backbones, WorldRehearsal achieves average improvements of 31.84 pts in navigation and 36.92 pts in scene revisits, while largely preserving average image quality. These results demonstrate its ability to enhance control and memory across diverse pretrained world models without additional training.

</details>

---

### [[20_Research/Papers/具身智能/State-Aware_Adaptive_Task_Synthesis_for_Goal-Oriented_Multimodal_Planning|State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning]]

![[assets/2612.12715_figure.png|800]]

- **arXiv**: [2612.12715](https://arxiv.org/abs/2612.12715)
- **PDF**: https://arxiv.org/pdf/2612.12715
- **详细分析**: [[20_Research/Papers/具身智能/State-Aware_Adaptive_Task_Synthesis_for_Goal-Oriented_Multimodal_Planning|State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning]]
- **作者**: Barry Menglong Yao, Zaishuo Xia, Dechen Gao, Gang Cheng, Lifu Huang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.1（加权：具身智能 1.2，大模型 0.4，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：VisGym。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Goal-oriented multimodal planning aims to predict actions that carry the world from its current state to a desired goal state, where states and actions are represented as video, images or text. However, continuously improving such planners remains challenging: existing approaches rely on either costly simulation environments that suffer from sim-to-real gaps or fixed annotated video datasets that cannot adapt to a planner's evolving weaknesses. We propose STAMP, a two-stage proposer-planner co-evolution framework that adaptively synthesizes training tasks to address these limitations. In Stage 1, we optimize the proposer's task distribution using two complementary rewards: a difficulty-anchor reward that prioritizes feasible tasks near the planner's current capability, and a state-aware reward that identifies tasks whose difficulty stems from insufficient understanding of the underlying world state. In Stage 2, we sample targeted tasks from the adapted distribution and train the planner using a Thought-Action-State format that explicitly models action reasoning and state transitions. By alternating these stages, STAMP progressively adapts its training distribution to the planner's evolving capabilities. We evaluate STAMP on five datasets spanning three domains: video-based goal-oriented planning, visual puzzle solving, and embodied robot manipulation. Without directly training the planner on annotated benchmark videos, STAMP consistently outperforms untargeted task synthesis and achieves competitive or superior performance against strong baselines. Ablation studies further demonstrate the contributions of the proposed components and the benefits of iterative co-evolution. These results establish adaptive, state-aware task synthesis as a promising direction for continually improving multimodal planning beyond fixed annotated training datasets.

</details>

---

### [[20_Research/Papers/强化学习/Contact_as_a_Unified_World-Model_Interface_for_Humanoid_Whole-Body_Interaction|Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction]]

![[assets/2612.12429_figure.png|800]]

- **arXiv**: [2612.12429](https://arxiv.org/abs/2612.12429)
- **PDF**: https://arxiv.org/pdf/2612.12429
- **详细分析**: [[20_Research/Papers/强化学习/Contact_as_a_Unified_World-Model_Interface_for_Humanoid_Whole-Body_Interaction|Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction]]
- **作者**: Yifei Yang, Yueyue Hou, Cheng Xu, Zhexin Zhang, Zhixin Wu, Yangyang Xu, Jiannan Li, Shengfeng He
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 强化学习
- **相关性评分**: 3.72（加权：具身智能 1.5，强化学习 0.36，世界模型 0.56，机器人 1.3）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction》归入 具身智能、机器人、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models offer an efficient path to humanoid motion tracking compared to costly model-free reinforcement learning. However, existing humanoid world models observe only the robot state, or add local ground height and clearance, which describe static terrain but not movable objects. We introduce ContactWM, a world model that represents the environment through pairwise contact tokens. Our key insight is that diverse interactions share the same physical mechanism of local body-surface contact, enabling a uniform token representation across scenes and objects. At each imagined state, a differentiable geometry query finds the nearest body-surface pairs among robot links, objects, and the scene, and encodes each pair as a token, including surfaces that are close but not yet touched. The world model can therefore anticipate contact before impact, predict robot and object states from the same tokens, and pass policy gradients through the approaching geometry. We hypothesize that contact tokens serve as a unified world-model interface across terrain, static scenes, and movable objects, while achieving substantially higher training efficiency than model-free reinforcement learning. We train one policy per dataset from scratch, using 2,031 OmniRetarget clips, 3,185 GRAIL clips, and 201 multi-object clips adapted from OmniRetarget. On OmniRetarget platform climbing, tracking success reaches 56.0% with contact tokens, compared with 38.6% with foot and pelvis clearance, 18.4% with a height grid, and 3.5% with geometry omitted from the world-model input. Across the full OmniRetarget training set, ContactWM achieves 80.3% success versus 26.4% for PPO at equal simulator steps.

</details>

---

### [[20_Research/Papers/具身智能/Visuo-Functional_Semantic_Anchors_for_Cross-Category_Grasp_Region_Transfer_between_Construction_Hand_Tools|Visuo-Functional Semantic Anchors for Cross-Category Grasp Region Transfer between Construction Hand Tools]]

![[assets/2612.12425_figure.png|800]]

- **arXiv**: [2612.12425](https://arxiv.org/abs/2612.12425)
- **PDF**: https://arxiv.org/pdf/2612.12425
- **详细分析**: [[20_Research/Papers/具身智能/Visuo-Functional_Semantic_Anchors_for_Cross-Category_Grasp_Region_Transfer_between_Construction_Hand_Tools|Visuo-Functional Semantic Anchors for Cross-Category Grasp Region Transfer between Construction Hand Tools]]
- **作者**: Yifan Wang, Weiming Zhi, Xiaoshan Zhou
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.8（加权：具身智能 0.9，大模型 0.2，机器人 0.7）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Visuo-Functional Semantic Anchors for Cross-Category Grasp Region Transfer between Construction Hand Tools》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PartNet, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Being able to use construction tools is critical for dexterous robotic assistance. Recognising the correct part to grasp is the first step. To avoid manually annotating the grasp region of every tool, this study establishes correspondences between objects that differ in geometry and appearance but share functional roles so that manipulation knowledge can be transferred. Building upon visual-geometric correspondence (parts look alike) in SemAnCorr, we propose visuo-functional semantic anchors (VF-Anchors), which incorporate functional semantics (parts do the same job) by querying a vision-language model (Qwen3-VL-4B) about the functional role of each tool part (segmented by SigLIP2 from 5000 surface points). We evaluated our method on five categories of construction hand tools (hammer, pliers, screwdriver, trowel and wrench) and five categories of household and power tools (392 ordered pairs). We found that adding functional semantics can effectively overcome handle mismatches driven by geometric similarity in existing methods (e.g., from pliers to a trowel, with area-weighted region accuracy improving from 0.00 to 0.81). Learned affordance features from GREAT do not help. Challenges remain in establishing one-to-none and one-to-many functional correspondences (e.g., one handle of a screwdriver corresponding to two handles of pliers). On a robot arm, grasps planned with VF-Anchors succeeded in 12/12 trials, against 3/12 for SemAnCorr. For stable grasping, physical properties such as the center of mass must also be considered when selecting the grasp location within the handle region.

</details>

---

### [[20_Research/Papers/大模型/AgentMimic_Cross-Embodiment_Transfer_for_Humanoid_Whole-Body_Control_with_Agentic_Weight_Editing|AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing]]

![[assets/2612.12289_figure.png|800]]

- **arXiv**: [2612.12289](https://arxiv.org/abs/2612.12289)
- **PDF**: https://arxiv.org/pdf/2612.12289
- **详细分析**: [[20_Research/Papers/大模型/AgentMimic_Cross-Embodiment_Transfer_for_Humanoid_Whole-Body_Control_with_Agentic_Weight_Editing|AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing]]
- **作者**: Jason Chen, Toan Nguyen, Yue Wang, Daniel Seita
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.4（加权：具身智能 1.8，大模型 0.3，机器人 1.3）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Whole-body motion tracking enables humanoids to imitate diverse behaviors, yet extending existing trained policies to a new embodiment typically requires substantial retraining with large-scale motion data and compute. We present AgentMimic, which transfers a tracking policy pretrained on one humanoid to new humanoids by directly editing its weights, without gradient-based training. Editing the weights does not require GPU training, the original training data, or its training pipeline. Since each edit is derived by reasoning about how the network controls the robot, editing weights enables a greater understanding of the policy rather than treating it as a black box. AgentMimic leverages a closed loop of four frontier LLM agents. A network agent inspects the pretrained policy and identifies which weights or layers to modify and whether additional layers are needed. A study agent investigates different parts of the network in simulation to find how the model's internal features control the robot's motion. An edit agent leverages these findings into structured edits. A sim-to-real agent stress-tests the edited policy under control delays and randomized physics, using observed failures to guide subsequent iterations. We use AgentMimic to transfer SONIC and SuperMimic, pretrained on the Unitree G1, to the larger Unitree H2 that is substantially different in morphology, scale, and dynamics. We further demonstrate transfer to additional embodiments and validate the approach in real-world experiments on the H2. These results suggest that agentic weight editing is a practical alternative to retraining for cross-embodiment humanoid control. Our project website is available at https://agentmimic.github.io/.

</details>

---

### [[20_Research/Papers/具身智能/Listen,_Speak,_and_Move_Controllable_Whole-Body_Conversational_Interaction_from_Avatars_to_Humanoids|Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids]]

![[assets/2612.12202_figure.png|800]]

- **arXiv**: [2612.12202](https://arxiv.org/abs/2612.12202)
- **PDF**: https://arxiv.org/pdf/2612.12202
- **详细分析**: [[20_Research/Papers/具身智能/Listen,_Speak,_and_Move_Controllable_Whole-Body_Conversational_Interaction_from_Avatars_to_Humanoids|Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids]]
- **作者**: David D. Yuan, Juze Zhang, Heng Yu, Ali Sartaz Khan, Nihar Mudigonda, Logan Wang, Yue Zhao, Ehsan Adeli
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.8（加权：具身智能 0.9，大模型 0.2，机器人 0.7）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Speech language models now hold fluent spoken conversations, but speech alone does not determine how an embodied agent should move. Voice largely sets when to move, yet what kind of behavior to produce depends on whether the agent is speaking or listening, and how much to move varies between people. We present LISMO, which gives a frozen voice language model a controllable whole body, on avatars and humanoid robots alike. The agent's and its partner's speech are routed by role into the voice model, and four motion experts for the face, upper body, hands, and lower body attend to it through one-way shared attention; the voice model is unchanged, and instructions it processes reach the body without a separate text encoder. An annotation-free activity level, computed from motion, controls how much each region moves in each role. Motion is generated in 4 s chunks of block-causal latents with rectified flow and is never revised once emitted, as required for execution on a robot. On held-out conversations, LISMO more than halves the upper-body velocity Fréchet distance of the closest of three released conversational models (6.0 vs. 14.0), is the only one whose speaking motion is synchronized with its own speech, and follows a person's activity level when given it ($R^2$ 0.51-0.78 vs. at most 0.28 without it). The same motion is retargeted to three humanoid robots and tracked on two, with its activity control preserved.

</details>

---

### [[20_Research/Papers/具身智能/WorldTruth_Benchmarking_Failure_Fidelity_in_Robotic_World_Models|WorldTruth: Benchmarking Failure Fidelity in Robotic World Models]]

![[assets/2612.11851_figure.png|800]]

- **arXiv**: [2612.11851](https://arxiv.org/abs/2612.11851)
- **PDF**: https://arxiv.org/pdf/2612.11851
- **详细分析**: [[20_Research/Papers/具身智能/WorldTruth_Benchmarking_Failure_Fidelity_in_Robotic_World_Models|WorldTruth: Benchmarking Failure Fidelity in Robotic World Models]]
- **作者**: WorldMind Team
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 世界模型, 具身智能, 大模型
- **相关性评分**: 2.8（加权：具身智能 0.6，大模型 0.1，世界模型 0.8，机器人 1.3）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《WorldTruth: Benchmarking Failure Fidelity in Robotic World Models》归入 机器人、世界模型、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、世界模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ABot-PhysWorld, Ctrl-World, HarnessEval, IRASim, MiraBench, PhyGenBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic world models simulate action consequences for planning and policy evaluation. When they simulate successful outcomes for failed robot actions, this success hallucination obscures risks and leads to overly optimistic policy assessments. To address this problem, we introduce a benchmark for evaluating whether world models faithfully simulate robot action failures. We propose a failure mode taxonomy comprising approach and localization failures, contact and grasping failures, motion and bimanual coordination failures, and placement failures. Scenarios cover object handling, bimanual manipulation, and other tabletop operations. Building on this taxonomy, an agent-driven harness constructs and reviews robot executions through iterative task-program refinement, yielding a benchmark of 506 task-specific failure-mode templates. We then establish an evaluation framework covering visual fidelity, temporal stability, action consistency, physical consistency, and failure-event consistency. We evaluate text-conditioned and action-conditioned world models on our benchmark alongside successful scenarios for comparison, and analyze the limitations of existing world models.

</details>

---

### [[20_Research/Papers/大模型/ThermoWeaver_Thermal_Data_Policies_for_Task-Valid_Manipulation_Data|ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data]]

![[assets/2612.11780_figure.png|800]]

- **arXiv**: [2612.11780](https://arxiv.org/abs/2612.11780)
- **PDF**: https://arxiv.org/pdf/2612.11780
- **详细分析**: [[20_Research/Papers/大模型/ThermoWeaver_Thermal_Data_Policies_for_Task-Valid_Manipulation_Data|ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data]]
- **作者**: Biwen Yang, Zonglu Hu, Zhehao Zhang, Kaizheng Chen, Ruiheng Zhang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型, 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.3，大模型 0.5，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data》归入 大模型、机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Computer Vision and Pattern Recognition 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：GenSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot can carry an object to its destination even as the surface under its fingers warms past the task limit. To turn such executions into useful training demonstrations, we must check the contact history and change the behavior when it fails. We present ThermoWeaver, an agent framework that produces task-valid RGB--thermal--action demonstrations from dynamic thermal simulation. A general-purpose multimodal large language model (MLLM) builds executable checks from the task requirements. These checks locate violations in the recorded contacts and temperatures, giving the agent evidence to revise the grasp or action timing. Each revision starts from the original thermal conditions and is checked against the same task before entering the dataset. On the same twelve requests across four MLLM backbones without thermal-task fine-tuning, ThermoWeaver delivers valid demonstrations in 24 of 48 trials, compared with 13 for direct tool use. It retains more valid sources and doubles successful revisions from 6 to 12. Verification guides both demonstration selection and the production of valid alternatives.

</details>

---
