# cs.CV | Computer Vision and Pattern Recognition | 2026-11-30

#arxiv #ComputerScience

**论文数**: 19

### [[20_Research/Papers/具身智能/Localization_Is_Sufficient_for_GPS-Denied_Aerial_Navigation|Localization Is Sufficient for GPS-Denied Aerial Navigation]]

![[assets/2611.37888_figure.png|800]]

- **arXiv**: [2611.37888](https://arxiv.org/abs/2611.37888)
- **PDF**: https://arxiv.org/pdf/2611.37888
- **详细分析**: [[20_Research/Papers/具身智能/Localization_Is_Sufficient_for_GPS-Denied_Aerial_Navigation|Localization Is Sufficient for GPS-Denied Aerial Navigation]]
- **作者**: Rukai Gao, Michael Lanier, Eric Xing, Nathan Jacobs
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，强化学习 0.4，机器人 0.7）
- **关联关键词**: EmbodiedAI, RL

#### 研究背景与动机

《Localization Is Sufficient for GPS-Denied Aerial Navigation》归入 机器人、强化学习、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Zero-shot visual place recognition against georeferenced aerial imagery supports accurate GPS-denied UAV position estimation without task-specific training, but existing results rely on prescribed flight paths, inertial odometry, and maps that describe the current scene. We study what happen when the loop is closed: a UAV released at an unknown position must reach a known goal using only sequential observations and a pre-acquired reference map, with no route, no inertial odometry in the localization chain, and no training. We formalize this setting as a continuous POMDP and prove a finite-sample bound showing that the belief concentrates at a rate given by the difference between two divergences, terrain distinctiveness and reference-map staleness, and that the controller enters this rate only by choosing where the margin is sampled. A matching lower bound follows: where the margin is near-uniform over the reachable region, an information-seeking detour can improve concentration by at most a map-determined factor, and where staleness dominates it cannot help at all. Between these lies a regime of sharply varying margin in which a detour can pay, and which our benchmarks do not isolate. Empirically, we find that localization is the binding constraint: a particle filter weighted by off-the-shelf foundation-model descriptors and guided by direct goal-pointing reaches success rates of 0.91 and 0.60 across mild and severe mapchange benchmarks (temporally extended SwissView and post-disaster xBD), outperforming the strongest reinforcement learning baseline (0.76 and 0.36) and a SLAM+A pipeline (0.51 and 0.08). The advantage widens as the map ages: SLAM+A falls from 0.51 to 0.08 under structural change, the belief-space approach from 0.91 to 0.60. As the analysis predicts, four active-localization mechanisms give no improvement on these two benchmarks and often cost efficiency.

</details>

---

### [[20_Research/Papers/具身智能/Metric-VLA_Closing_the_Loop_Between_3D_Object_Pose_and_Action|Metric-VLA: Closing the Loop Between 3D Object Pose and Action]]

![[assets/2611.37830_first_page.png|800]]

- **arXiv**: [2611.37830](https://arxiv.org/abs/2611.37830)
- **PDF**: https://arxiv.org/pdf/2611.37830
- **详细分析**: [[20_Research/Papers/具身智能/Metric-VLA_Closing_the_Loop_Between_3D_Object_Pose_and_Action|Metric-VLA: Closing the Loop Between 3D Object Pose and Action]]
- **作者**: Weihang Li, Junwen Huang, Muayad Chalabi, Yuan Feng, Yuming Li, Junsheng Ding, Yuan Tian, Can Lin, Slobodan Ilic, Benjamin Busam
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Metric-VLA: Closing the Loop Between 3D Object Pose and Action》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：GSNet, Metric-VLA, Pose-VLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies learn diverse manipulation skills from large-scale, task-oriented datasets, yet often struggle with metric instructions such as "move the bottle 10 cm to the right". Following these commands requires tracking the object's motion and determining how much remains to reach the target, quantities that current VLAs typically leave implicit. We present Metric-VLA, which closes the loop directly between 3D object pose and action. A goal reasoner combines visual grounding with geometric composition to translate the instruction into a 3D object goal pose. Two continuous pose tokens provide the action expert with the current pose of the commanded object and its remaining residual to the goal. After each action chunk, a CAD-free tracker fuses visual tracks with gripper kinematics to update the object pose and goal residual. The consequence of acting becomes the next condition for planning. We evaluate metric instructions, spatial relations, and their compositions using the achieved object pose. For this, we introduce LIBERO-Pose and ROP to benchmark simulated and real robot actions. On LIBERO-Pose, Metric-VLA outperforms the strongest of seven learned baselines, raising overall success from 17.4% to 71.3%; on ROP, it improves over $π_{0.5}$ from 24.0% to 72.7%. Project page: https://colin-de.github.io/Metric-VLA/

</details>

---

### [[20_Research/Papers/具身智能/RoboHome_Whole-Home_Simulation_Scene_and_Data_Generation_for_Embodied_Long-Horizon_Loco-Manipulation|RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation]]

![[assets/2611.37700_figure.png|800]]

- **arXiv**: [2611.37700](https://arxiv.org/abs/2611.37700)
- **PDF**: https://arxiv.org/pdf/2611.37700
- **详细分析**: [[20_Research/Papers/具身智能/RoboHome_Whole-Home_Simulation_Scene_and_Data_Generation_for_Embodied_Long-Horizon_Loco-Manipulation|RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation]]
- **作者**: Haifeng Zhang, Yuchen Wang, Yuchen Bian, Ningze Qi, Shengze Xu, Qizhao Geng, Haoyang Luo, Hanbing Zhang, Qimai Yan, Zhexiong Wang, Zengxiang Huang, Rui Song...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.8，大模型 0.1，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：HomeWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied AI is moving toward long-horizon loco-manipulation and large-scale pretraining, yet such data are costly to collect on real robots, which calls for generating whole-home scenes and trajectories automatically in simulation. We present RoboHome, a whole-home simulation scene and data generation framework for embodied long-horizon loco-manipulation. Scene generation is constrained by robot loco-manipulation affordance: on real floorplans, it performs floorplan selection, room pre-layout, and joint asset-pose search, keeping assets at their original dimensions and checking robot traversal from the entrance. For data generation, a coding agent specifies the task goals and writes each task as a program, with generated videos providing human-like motion references; simulation ground truth, state rollback, and deterministic replay yield dynamically feasible long-horizon trajectories without human demonstrations. Over 60 generation attempts on 20 real floorplans, RoboHome saves a scene in 91.7% of the attempts, 28.3 and 43.3 percentage points more than Holodeck and EmbodiedGen V2; its functional completeness and layout plausibility exceed the strongest baseline by 23.9 and 22.8 points, with a collision object rate of only 0.2%. We generate data for six long-horizon tasks on the Unitree G1, the RoboParty RP1, and the wheeled dual-arm Luna. On G1, the average generation pass rate is 87.3%, authoring the expert programs costs about $70 of API fees per hour of generated data, and the generated trajectories are validated effective across multiple policy models.

</details>

---

### [[20_Research/Papers/具身智能/ZEGO_Large-Scale_Egocentric_Human_Manipulation_Video_Curation_from_Unconstrained_Web_Videos|ZEGO: Large-Scale Egocentric Human Manipulation Video Curation from Unconstrained Web Videos]]

![[assets/2611.37282_first_page.png|800]]

- **arXiv**: [2611.37282](https://arxiv.org/abs/2611.37282)
- **PDF**: https://arxiv.org/pdf/2611.37282
- **详细分析**: [[20_Research/Papers/具身智能/ZEGO_Large-Scale_Egocentric_Human_Manipulation_Video_Curation_from_Unconstrained_Web_Videos|ZEGO: Large-Scale Egocentric Human Manipulation Video Curation from Unconstrained Web Videos]]
- **作者**: Qiushen Pan, Haoming Zhao, Chen Lin, Song Ran, Ruicheng Zhong
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.6（加权：具身智能 1.2，大模型 0.1，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《ZEGO: Large-Scale Egocentric Human Manipulation Video Curation from Unconstrained Web Videos》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large-scale egocentric human manipulation video provides essential physical interaction priors for embodied intelligence and vision-language-action (VLA) pretraining. Although open web videos span diverse chores, crafts, and repairs, clean continuous manipulation is scarce---diluted by non-manipulative footage, narration, and rapid cuts, while tool occlusions and blur cause single hand detectors to drop frames intermittently. We present a scalable multi-stage curation and annotation methodology for mining egocentric manipulation clips from web videos, together with the ZEGO dataset. Across $\sim$230M candidate videos queried via $\sim$900K multilingual search keywords, a sparse preview gate evaluates keyframes via heterogeneous hand-and-face voting prior to full download, discarding $\sim$96% of deduplicated candidates ($\sim$4% admitted), followed by decode-level integrity checks and neural shot-boundary partitioning ($\le$10 s cuts removed). Over 1 Hz streams, our pipeline jointly runs cascaded palm-to-landmark regression and full-frame 2D hand detection, performing same-frame instance association and confidence-weighted 2D keypoint fusion alongside face-hand detachment, dual-track occlusion tolerance, and palm-scale-normalized kinematic trimming. Multimodal large models then inspect ordered frame sequences to reject virtual/CG scenes, vehicle driving, and residual non-first-person angles while generating structured English action, object, tool, and overlay annotations. Controlled ablations show 30.7% to 238.5% higher continuous yield over single detectors. Across 6.66M admitted videos (2.07M hours), front-end curation isolates 314.5K hours of candidates at 89.71% precision ($\approx$0.54% net yield). ZEGO comprises 5,117,314 $\ge$1080p clips (39,400.16 hours) from 686,914 videos, including ZEGO-Clean, a 2,583,138-clip (21,018.85-hour) watermark- and subtitle-free single-view subset.

</details>

---

### [[20_Research/Papers/具身智能/Long-horizon_Compositional_Manipulation_via_Meta-Network_Dynamic_Adaptation|Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation]]

![[assets/2611.37211_figure.png|800]]

- **arXiv**: [2611.37211](https://arxiv.org/abs/2611.37211)
- **PDF**: https://arxiv.org/pdf/2611.37211
- **详细分析**: [[20_Research/Papers/具身智能/Long-horizon_Compositional_Manipulation_via_Meta-Network_Dynamic_Adaptation|Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation]]
- **作者**: Christian Bianchi, Mehdi Amlal, Alessio Palma, Matteo Gioia, Edoardo Ensoli, Alessio Sampieri, Andrea Roberti, Fabio Galasso, Luca Franco
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.7（加权：具身智能 1.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies have greatly expanded the range of robotic manipulation behaviors learned from large-scale imitation data. However, adapting them to new long-horizon tasks remains challenging, as a single policy must identify, sequence, and execute multiple skills within a novel task composition. We introduce SPELL, a Skill-level Parameter Encoding framework for Long-horizon Learning that addresses this problem by composing task-specific adaptations directly in weight space. SPELL starts from LoRA experts trained on individual skills and learns a meta-network that, given a language instruction and visual demonstration, generates the adapters required for the skills composing a new task. During execution, SPELL dynamically activates the appropriate skill adapter as the task progresses, enabling adaptation to unseen compositions without target-task action labels or test-time gradient updates. We evaluate SPELL on held-out task compositions in CALVIN and LIBERO-10, on state-dependent compositions in Isaac Sim, and on a real-world Franka Emika Panda setup. Across these settings, SPELL improves long-horizon execution over monolithic policies and non-compositional adapter generation, showing that skill-level weight-space composition provides an effective mechanism for reusing learned expertise in novel task sequences.

</details>

---

### [[20_Research/Papers/具身智能/Who_and_Where_Am_I_Embodied_Cognition-Aware_Humanoid_Agents|Who and Where Am I? Embodied Cognition-Aware Humanoid Agents]]

![[assets/2611.37012_figure.png|800]]

- **arXiv**: [2611.37012](https://arxiv.org/abs/2611.37012)
- **PDF**: https://arxiv.org/pdf/2611.37012
- **详细分析**: [[20_Research/Papers/具身智能/Who_and_Where_Am_I_Embodied_Cognition-Aware_Humanoid_Agents|Who and Where Am I? Embodied Cognition-Aware Humanoid Agents]]
- **作者**: Fan Lu, Wentao Zhu, Kwan-Yee Lin, Wayne Wu, Yizhou Wang, Guang Chen
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 4.5（加权：具身智能 2.7，大模型 0.5，机器人 1.3）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Who and Where Am I? Embodied Cognition-Aware Humanoid Agents》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：V-IRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The ability to simulate humanoid agents with human-like daily behavior is a crucial step toward developing intelligent robotic systems, as these systems are expected to operate and interact in human-centric environments. However, current humanoid agents in simulation environments typically emphasize either high-level reasoning or repeated low-level motion execution. As framed by the concept of embodied cognition, humanoid behavior simulation demands capturing the intricate interplay between internal cognitive states, external environments, and physically grounded motion behavior. In this work, we investigate how to endow humanoid agents with such embodied cognitive intelligence. We propose EmbodiedHuman, a unified embodied cognitive architecture that tightly couples a structured "Mind" module with generative motor control to drive purposeful behavior in interactive 3D environments. The framework comprises three novel components: 1) a cognition-inspired Mind structure, which models and modularize high-level reasoning and decision-making through key causal variables (value, belief, desire, and intention); 2) a generative-based action execution module, which translates internal intentions into embodied movements, enabling physically grounded interactions; and 3) an exploration module, which empowers the agent to actively explore the unknown environment and update its mental states via feedback of actions. Our approach demonstrates a flexible way to populate any simulation scenes with humanoid agents, enabling them to continuously adapt, learn, and evolve their behavior and show dynamic and natural human-like interactions in the long horizon. Extensive experiments demonstrate the flexibility and scalability of our method as a solid baseline in simulating individualized, daily-level behaviors in unknown environments. Videos are available at https://embodiedhuman.github.io.

</details>

---

### [[20_Research/Papers/具身智能/SAGE-3D_Semantic-Aware_3D_Representations_for_Generalizable_Vision-Language-Action_Models|SAGE-3D: Semantic-Aware 3D Representations for Generalizable Vision-Language-Action Models]]

![[assets/2611.36815_figure.png|800]]

- **arXiv**: [2611.36815](https://arxiv.org/abs/2611.36815)
- **PDF**: https://arxiv.org/pdf/2611.36815
- **详细分析**: [[20_Research/Papers/具身智能/SAGE-3D_Semantic-Aware_3D_Representations_for_Generalizable_Vision-Language-Action_Models|SAGE-3D: Semantic-Aware 3D Representations for Generalizable Vision-Language-Action Models]]
- **作者**: Pengxiang Ding, Xuanxuan An, Kexian Yu, Haoying Wang, Minghui Lin, Xuhao Wan, Wenxuan Song, Han Zhao, Yihao Wang, Donglin Wang, Ning Ding
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 2.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《SAGE-3D: Semantic-Aware 3D Representations for Generalizable Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Any3D-VLA, CAVLA, CoRL, CoT-VLA, DepthVLA, GeoVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models have shown strong potential for language-conditioned robotic manipulation, but their reliance on 2D visual backbones limits precise reasoning about depth, spatial relations, and contact-rich actions. We propose SAGE-3D, a semantic-aware 3D VLA framework that aligns geometric structure with task semantics for instruction-conditioned action prediction. Motivated by representation analysis, our key insight is that effective 3D VLA policies require both transferable geometric cues and instruction-relevant semantic grounding: geometry should not be injected as an isolated modality, but organized around objects, relations, and affordances relevant to the task. To realize this, SAGE-3D introduces a 3D Semantic-Aware Feature Generator (SAFG), which integrates RGB semantics, depth information, and task instructions to produce 3D Reasoning Tokens. These tokens are injected into the action head through a FiLM-based geometry-conditioned decoder, allowing semantic-aware spatial context to directly modulate action generation. Extensive experiments in simulation and real-world manipulation show that SAGE-3D improves overall benchmark performance and training efficiency, with the largest gains on spatially demanding tasks. Notably, SAGE-3D reaches 100% success on LIBERO-Spatial, establishing a new state-of-the-art result and, to our knowledge, the first result to saturate this benchmark.

</details>

---

### [[20_Research/Papers/具身智能/Seeing_Through_the_Feet_Vision-Supervised_Proprioceptive_Terrain_Physics_Under_Occlusion|Seeing Through the Feet: Vision-Supervised Proprioceptive Terrain Physics Under Occlusion]]

![[assets/2611.36777_figure.png|800]]

- **arXiv**: [2611.36777](https://arxiv.org/abs/2611.36777)
- **PDF**: https://arxiv.org/pdf/2611.36777
- **详细分析**: [[20_Research/Papers/具身智能/Seeing_Through_the_Feet_Vision-Supervised_Proprioceptive_Terrain_Physics_Under_Occlusion|Seeing Through the Feet: Vision-Supervised Proprioceptive Terrain Physics Under Occlusion]]
- **作者**: Fatemeh Alvankarian, Samarth Chopra, Juan Esteban Carlier Blanco, Owen M. Hoffman, Jianyu An, Jing Liang, Dinesh Manocha
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.7（加权：具身智能 0.6，大模型 0.4，机器人 0.7）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Seeing Through the Feet: Vision-Supervised Proprioceptive Terrain Physics Under Occlusion》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We present VisPro-Phys, a vision-supervised learning-based framework for estimating terrain physical properties from proprioceptive data to support outdoor navigation. This is motivated by the limitations of exteroceptive sensors to identify occluded terrain. We consider three terrain properties: static friction, stiffness, and geometric roughness. Rather than estimating precise physical property values, which would require costly ground-truth measurements across large-scale outdoor environments, we employ a vision-language model (VLM) to generate pseudo-ground-truth labels for physical property ranges. Given noisy VLM outputs, we formulate the problem as classification of properties into ranges with resolutions feasible for navigation decisions. To support this approach, we collect a multimodal dataset comprising $\sim3.3km$ track length of visual, LiDAR, and proprioceptive data across diverse outdoor terrains, including pavement, sand, mulch, dense vegetation, and rocky surfaces. We train a neural network to predict these vision-generated properties from proprioceptive time-series data. Real-world experiments on a Ghost Robotics Vision 60 quadruped demonstrate an application of the proposed method in avoiding high-risk terrain that exteroceptive sensors fail to identify. Across the evaluated scenarios and compared with baseline methods, our method reduces vibration cost, root-mean-square IMU angular velocity and mean joint effort by 22.7%, 27.2%, 2.4% respectively, on average.

</details>

---

### [[20_Research/Papers/大模型/MedFrame-R1_Reliable_Reinforcement_Learning_Framework_for_a_Baseline_Medical_MLLM_with_Multimodal_Reasoning|MedFrame-R1: Reliable Reinforcement Learning Framework for a Baseline Medical MLLM with Multimodal Reasoning]]

![[assets/2611.36732_figure.png|800]]

- **arXiv**: [2611.36732](https://arxiv.org/abs/2611.36732)
- **PDF**: https://arxiv.org/pdf/2611.36732
- **详细分析**: [[20_Research/Papers/大模型/MedFrame-R1_Reliable_Reinforcement_Learning_Framework_for_a_Baseline_Medical_MLLM_with_Multimodal_Reasoning|MedFrame-R1: Reliable Reinforcement Learning Framework for a Baseline Medical MLLM with Multimodal Reasoning]]
- **作者**: Shayan Nasiriboukani, Sara Atito, Umar Marikkar, Iqra Farooq, Jiantao Wu, Adinath Madhavrao Dukre, Imran Razzak, Muhammad Awais
- **cs 子类**: cs.CV
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习
- **相关性评分**: 1.7（加权：大模型 0.9，强化学习 0.8）
- **关联关键词**: LLM, Multimodal, RL

#### 研究背景与动机

《MedFrame-R1: Reliable Reinforcement Learning Framework for a Baseline Medical MLLM with Multimodal Reasoning》归入 大模型、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) with rewards from LLM judges is increasingly used to improve medical multimodal large language models (MLLMs), yet the reliability and reproducibility of these pipelines remain insufficiently examined. We identify four fundamental limitations: uninformative reward groups when sampled answers receive identical scores, reward exploitation through listing multiple possible answers or repetitive reasoning, insufficient domain knowledge in the starting model, and evaluation bias from reliance on a single judge. We introduce MedFrame-R1, an open-source framework in an effort to make medical MLLM reinforcement learning more reliable and reproducible. MedFrame-R1 measures and addresses the aforementioned limitations of existing medical MLLMs through four complementary components: dynamic sampling based on judge decisions, an embedding gate and length reward to discourage reward exploitation, a supervised cold start with chain-of-thought (CoT) reasoning, and an evaluation protocol. In a fair comparison with state-of-the-art (SoTA) medical MLLMs, averaged over the 4B and 8B/9B variants and 17 medical benchmarks, MedFrame-R1 achieves 1.5 macro and 3.3 micro average points over the existing SoTA on Qwen3-VL, and 3.0 macro and 5.2 micro average points over Qwen3.5, where only its RL stage is used. Code and models are publicly available at https://github.com/shayan137/MedFrame-R1.

</details>

---

### [[20_Research/Papers/具身智能/MotionMEM_Self-Supervised_Motion_Tokens_as_Memory_for_Vision-Language-Action_Policies|MotionMEM: Self-Supervised Motion Tokens as Memory for Vision-Language-Action Policies]]

![[assets/2611.36715_figure.png|800]]

- **arXiv**: [2611.36715](https://arxiv.org/abs/2611.36715)
- **PDF**: https://arxiv.org/pdf/2611.36715
- **详细分析**: [[20_Research/Papers/具身智能/MotionMEM_Self-Supervised_Motion_Tokens_as_Memory_for_Vision-Language-Action_Policies|MotionMEM: Self-Supervised Motion Tokens as Memory for Vision-Language-Action Policies]]
- **作者**: Hongze Fu, Shaolong Li, Byeongju Woo, Yunhao Luo, Yinpei Dai, Joyce Chai, Nima Fazeli
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《MotionMEM: Self-Supervised Motion Tokens as Memory for Vision-Language-Action Policies》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：RB-VLA, SimpleMemVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot manipulation often requires memory of earlier events, such as how many objects have been placed into a bin. A common memory for vision-language-action policies is a sparse set of sampled past frames. However, frames miss what happens between the sampled instants, and denser sampling raises the computational cost with every added frame. We introduce MotionMEM, which augments the frame memory with self-supervised motion tokens that record the changes between the sampled frames. A motion encoder, built on a frozen video VAE, summarizes each completed window of video into a single token. It is trained to reconstruct the rest of a window from its first frame, so the token captures what changed rather than appearance. On four motion-centric tasks derived from RoboMME, with the memory injected by modulation, adding frames to $π_{0.5}$ stops helping at 45% success, even with eight times the memory. In contrast, MotionMEM reaches 54% with about one sixth of those tokens. Frozen video features and an encoder trained by the action loss alone do not close this gap. The gain carries over to context injection on the same tasks, and to the 16 general memory tasks of RoboMME. Project website: https://hongzefu.github.io/motionmem

</details>

---

### [[20_Research/Papers/具身智能/LEAP_Lean_as_Policy_for_Verifiable_Robot_Control|LEAP: Lean as Policy for Verifiable Robot Control]]

![[assets/2611.36564_figure.png|800]]

- **arXiv**: [2611.36564](https://arxiv.org/abs/2611.36564)
- **PDF**: https://arxiv.org/pdf/2611.36564
- **详细分析**: [[20_Research/Papers/具身智能/LEAP_Lean_as_Policy_for_Verifiable_Robot_Control|LEAP: Lean as Policy for Verifiable Robot Control]]
- **作者**: Weichen Fan, Kairui Hu, Haiwen Diao, Siyuan Hu, Ziyi Wang, Ziqi Huang, Ziwei Liu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.8（加权：具身智能 0.6，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《LEAP: Lean as Policy for Verifiable Robot Control》归入 机器人、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A manipulation task such as picking up a mug admits many valid actions: the mug can be grasped by its handle or its rim and lifted along countless paths. Yet vision-language-action models, Code-as-Policies and human teleoperation each generate a single action whose validity is found only by running it on the robot. We argue for the opposite order: first define all valid actions, then choose one. We introduce LEAP (Lean-as-Policy), in which a language-model agent writes the feasible set of a task as a Lean 4 action family over a shared library of physical laws, separating goal, physics and embodiment constraints from user preferences. An objective selects one member of the set, which is checked against the same specification before the robot moves, using exact interval arithmetic and, optionally, the Lean kernel; the check covers only what the family states. Lean thus serves as a unified representation of actions. We instantiate it in LEAP-Harness, which writes feasible actions in Lean from observations and an instruction, then samples verified joint commands. We validate its effectiveness on RoboDojo, RoboCasa365, and LIBERO-Pro.

</details>

---

### [[20_Research/Papers/世界模型/Peeled_Depth_as_a_Unified_Action_Interface_for_Dexterous_World_Models|Peeled Depth as a Unified Action Interface for Dexterous World Models]]

![[assets/2611.36535_figure.png|800]]

- **arXiv**: [2611.36535](https://arxiv.org/abs/2611.36535)
- **PDF**: https://arxiv.org/pdf/2611.36535
- **详细分析**: [[20_Research/Papers/世界模型/Peeled_Depth_as_a_Unified_Action_Interface_for_Dexterous_World_Models|Peeled Depth as a Unified Action Interface for Dexterous World Models]]
- **作者**: Alara Dirik, Rolandos Alexandros Potamias, Stefanos Zafeiriou
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人
- **相关性评分**: 3.3（加权：具身智能 1.8，世界模型 1，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, WorldModel

#### 研究背景与动机

《Peeled Depth as a Unified Action Interface for Dexterous World Models》归入 具身智能、世界模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ControlNet, EgoSim, HOIWorld, Hand2World, HandWorld, HandsOnWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Emerging dexterous world models predict how a scene evolves under hand-object interaction, but are driven by hand trajectories alone. Hand trajectories offer fine-grained control, but the natural command is often what should happen to the object. We present HOIWorld, a flexible dexterous world model that can be driven by bimanual hand trajectories, 6-DoF object trajectories, or both, and imagines whatever the action leaves unspecified. Our key idea is a geometric action compiler that renders scene, camera, and action into a hybrid control video, in which the controlled hands or objects appear as peeled depth that retains surfaces hidden by occlusion, such as self-occluded fingers and grasped objects, and drives our action-biased attention. Trained only on HOT3D, HOIWorld outperforms specialized baselines in both modes on HOT3D and, zero-shot, on EgoDex and OakInk2. Under hand control, it achieves the lowest hand pose error and reduces camera rotation error by 67% over the strongest dexterous world model; under object control, it reduces object pose error by 89% over the strongest object-conditioned generator, while enabling 4D sim-to-real generation and robot retargeting.

</details>

---

### [[20_Research/Papers/具身智能/POINT_Robust_Humanoid_Tennis_on_Real-World_Courts_with_Single-View_Perception|POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception]]

![[assets/2611.36413_figure.png|800]]

- **arXiv**: [2611.36413](https://arxiv.org/abs/2611.36413)
- **PDF**: https://arxiv.org/pdf/2611.36413
- **详细分析**: [[20_Research/Papers/具身智能/POINT_Robust_Humanoid_Tennis_on_Real-World_Courts_with_Single-View_Perception|POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception]]
- **作者**: Yiming Ren, Yichuan Yu, Aoru Xue, Yujing Sun, Zhenxuan Wu, Gang Wang, Wenhan Liu, Feixiang Lu, Zhouye Chen, Yuexin Ma
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 大模型
- **相关性评分**: 3.4（加权：具身智能 1.8，大模型 0.1，世界模型 0.2，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, WorldModel

#### 研究背景与动机

《POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception》归入 具身智能、机器人、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PointNet, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid tennis requires accurate 3D perception and coordinated whole-body control, yet existing systems rely heavily on motion-capture infrastructure, limiting their deployment on ordinary courts. We present POINT, a unified perception-to-action framework that enables reactive humanoid tennis using a single external LiDAR and onboard proprioception. To recover continuous 3D world states from sparse, asynchronous observations, POINT combines multimodal humanoid localization with physics-guided ball tracking, integrating proprioceptive motion, contact constraints, and bounce-aware trajectory refinement. To address uncertain interception decisions, we further introduce an Outcome-Aware Interception Planner that learns contact-time preferences and employs a rollout-supervised Contact-Event World Model to predict racket-ball interactions and return outcomes. This enables execution-aware plan selection from online observations without privileged future information. Under simulated perception, POINT achieves a 79.0% task-return rate, compared with 53.9% for our LATENT reproduction. On a regulation-size outdoor tennis court, POINT achieves a 70% racket-contact rate and a 20% successful-return rate across 20 trials with unmodified balls traveling at approximately 13.1 m/s, despite restricted robot locomotion.

</details>

---

### [[20_Research/Papers/具身智能/DexHLM_An_Egocentric_Dexterous_Human_Loco-Manipulation_Dataset_for_Humanoids_with_Tactile_Prediction|DexHLM: An Egocentric Dexterous Human Loco-Manipulation Dataset for Humanoids with Tactile Prediction]]

![[assets/2611.35954_figure.png|800]]

- **arXiv**: [2611.35954](https://arxiv.org/abs/2611.35954)
- **PDF**: https://arxiv.org/pdf/2611.35954
- **详细分析**: [[20_Research/Papers/具身智能/DexHLM_An_Egocentric_Dexterous_Human_Loco-Manipulation_Dataset_for_Humanoids_with_Tactile_Prediction|DexHLM: An Egocentric Dexterous Human Loco-Manipulation Dataset for Humanoids with Tactile Prediction]]
- **作者**: Zhenyu Wei, Haoyang Luo, Chixuan Zhang, Guo Chen, Suting Ni, Siyuan Huang, Baoxiong Jia, Jingya Wang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 2.1，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《DexHLM: An Egocentric Dexterous Human Loco-Manipulation Dataset for Humanoids with Tactile Prediction》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid whole-body loco-manipulation requires scalable and physically reliable demonstrations, yet existing human-object interaction (HOI) datasets lack direct contact supervision and egocentric observability, often resulting in physically inconsistent interactions. We present DexHLM, a multimodal egocentric HOI benchmark for humanoid whole-body dexterous manipulation, featuring synchronized tactile sensing, egocentric RGB-D, body motion, object trajectories, and hand motion across diverse spatial layouts and long-horizon activities. To improve physical consistency, we introduce a tactile-guided refinement pipeline that leverages measured pressure to correct hand-object interactions while preserving global motion fidelity. We further establish an Egocentric HOI Recovery method for tactile-guided reconstruction from first-person observations, along with an egocentric tactile prediction model that supplies contact evidence at recovery time. Together, our work provides a scalable and physically grounded foundation for learning humanoid whole-body dexterous interaction, pointing toward low-cost egocentric data collection for embodied intelligence.

</details>

---

### [[20_Research/Papers/世界模型/EgoMirror_Generating_Multi-View_Robot_Demonstrations_from_Egocentric_Data|EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data]]

![[assets/2611.35934_figure.png|800]]

- **arXiv**: [2611.35934](https://arxiv.org/abs/2611.35934)
- **PDF**: https://arxiv.org/pdf/2611.35934
- **详细分析**: [[20_Research/Papers/世界模型/EgoMirror_Generating_Multi-View_Robot_Demonstrations_from_Egocentric_Data|EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data]]
- **作者**: Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang, Yuxing Long, Jiafeng Xu, Xiaoqi Li, Hao Dong
- **cs 子类**: cs.CV, cs.GR, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics, ComputerVision, Systems

#### 研究背景与动机

《EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World, Real2Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

General-purpose robot learning requires diverse demonstration data, yet collecting such data on physical robots is costly. Egocentric human videos offer a scalable alternative, but converting them into robot demonstrations remains challenging due to the observation gap between human egocentric views and multi-view robotic observations. To bridge this gap, we propose EgoMirror, a framework that converts egocentric human demonstrations into multi-view robot demonstrations. Our multi-view video generation model jointly generates head and wrist videos conditioned on shared 4D scene geometry, robot renderings, and human hand poses. To train this model without collecting human-robot paired data, we construct paired supervision through reverse synthesis, retargeting robot gripper motions into diverse human hand poses and reconstructing 4D scenes. We further develop an end-to-end system that converts VR-collected human videos into multi-view robot demonstrations with robot actions. Experiments on five real-world manipulation tasks show that policies trained on 50 converted human demonstrations per task achieve a 57% average success rate, comparable to 52% with the same number of real-robot demonstrations. Further experiments on spatial and texture editing highlight the potential of EgoMirror for generating diverse robot demonstrations.

</details>

---

### [[20_Research/Papers/具身智能/Focus_and_Follow_Action-Guided_Patch_Allocation_with_Temporal_Priors_for_Vision-Language-Action_Models|Focus and Follow: Action-Guided Patch Allocation with Temporal Priors for Vision-Language-Action Models]]

![[assets/2611.35694_figure.png|800]]

- **arXiv**: [2611.35694](https://arxiv.org/abs/2611.35694)
- **PDF**: https://arxiv.org/pdf/2611.35694
- **详细分析**: [[20_Research/Papers/具身智能/Focus_and_Follow_Action-Guided_Patch_Allocation_with_Temporal_Priors_for_Vision-Language-Action_Models|Focus and Follow: Action-Guided Patch Allocation with Temporal Priors for Vision-Language-Action Models]]
- **作者**: Yunkai Guo, Chenhui Shi, Genming Cui, Zonghao Guo, Hao Wei, Haoran Jiang, Yihong Wu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《Focus and Follow: Action-Guided Patch Allocation with Temporal Priors for Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AVA-VLA, ActiveVLA, AtVLA, Fisheye-VLA, FoveaVLA, HiF-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recently, vision-language-action (VLA) models have demonstrated exceptional capability in completing specified tasks. However, most VLAs allocate the same patch density to task-relevant regions as to the background. Existing solutions attempt to implicitly strengthen attention of encoded patch features or explicitly increase patches of task-relevant regions through local image cropping, but the former leaves the initial patch allocation unchanged and the latter needs a substantial computational cost. In addition, we observe that the internal attention distribution of the VLA exhibits short-term continuity along manipulation trajectories. Based on these insights, we propose Focus and Follow (FoFo), an action-guided patch density allocation framework that uses historical attention as a temporal prior. Specifically, Focus uses an action-guided allocation state to assign more patches to task-relevant regions before visual encoding while preserving full-image coverage. Follow uses the historical frame's attention to determine the allocation state of the current frame and repeats this process at each step. We further introduce a training strategy, which reuses the allocation state of the current frame to provide temporal priors for two adjacent frames along the trajectory, avoiding repeated historical-attention computation. Extensive evaluations in simulation and real-world environments demonstrate that FoFo can significantly improve model success rates with only a few fine-tuning steps and 2.6 ms of additional inference delay, while achieving a significant $5.31\times$ training speedup over historical-attention recomputation.

</details>

---

### [[20_Research/Papers/具身智能/Benchmarking_Without_Teaching_Unlearnable_Robotic_Demonstrations_for_Vision-Language-Action_Models|Benchmarking Without Teaching: Unlearnable Robotic Demonstrations for Vision-Language-Action Models]]

![[assets/2611.35392_figure.png|800]]

- **arXiv**: [2611.35392](https://arxiv.org/abs/2611.35392)
- **PDF**: https://arxiv.org/pdf/2611.35392
- **详细分析**: [[20_Research/Papers/具身智能/Benchmarking_Without_Teaching_Unlearnable_Robotic_Demonstrations_for_Vision-Language-Action_Models|Benchmarking Without Teaching: Unlearnable Robotic Demonstrations for Vision-Language-Action Models]]
- **作者**: Jiaming He, Shizhe Zhang, Jingsong Liang, Yi Yu, Chen Lv, Wanhua Li, Xudong Jiang
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.2，机器人 0.8）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Benchmarking Without Teaching: Unlearnable Robotic Demonstrations for Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：GuardVLA, Meta-World, OpenVLA, SmolVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A public benchmark for offline policy evaluation also exposes the same robot demonstrations to unauthorized training. Existing unlearnable examples can undermine training, but preserving the appearance of demonstrations does not ensure that frozen policies make comparable predictions on them. We introduce Mute to protect robot demonstrations for vision-language-action models while preserving their value as an offline benchmark. The method builds on an asymmetry between training and evaluation: a perturbation can be a shortcut for a learner even when it barely changes a frozen policy's predictions. Mute encodes continuous action windows as weights over shared noise patterns, selecting patterns that strongly activate pretrained visual encoders while eliciting weak responses from frozen reference policies. It places these patterns on the least sensitive image tiles and verifies both action-error changes and prediction drift before release. Across three LIBERO suites, SmolVLA trained on protected demonstrations achieves at most 7% task success, compared with 74--85% of clean training, while the reference's action error changes by at most 2%. Protection also extends to Meta-World, RoboTwin and SO-100, and transfers to OpenVLA. On a real bimanual robot, $π_0$ trained on protected demonstrations fails every trial for which clean training achieves high success.

</details>

---

### [[20_Research/Papers/具身智能/RoboTrack_Point_Tracking_for_Real-World_Robotic_Manipulation|RoboTrack: Point Tracking for Real-World Robotic Manipulation]]

![[assets/2611.35306_figure.png|800]]

- **arXiv**: [2611.35306](https://arxiv.org/abs/2611.35306)
- **PDF**: https://arxiv.org/pdf/2611.35306
- **详细分析**: [[20_Research/Papers/具身智能/RoboTrack_Point_Tracking_for_Real-World_Robotic_Manipulation|RoboTrack: Point Tracking for Real-World Robotic Manipulation]]
- **作者**: Vincent Shao, Max Argus, Winson Han, Eli VanderBilt, Carissa Schoenick, Ali Farhadi, Ranjay Krishna, Zhongzheng Ren, Jae Sung Park
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.0（加权：具身智能 1.5，机器人 1.5）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《RoboTrack: Point Tracking for Real-World Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World, RoboTrack-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Point trackers turn video into motion trajectories that robotic systems can rely on to learn from demonstrations and guide their manipulation. However, we find that off-the-shelf trackers with strong performance on established benchmarks struggle with the varied interactions and viewpoints of real-world manipulation. To address this gap, we introduce \textbf{\benchmark{}}, a benchmark and training suite for point tracking in robotic manipulation. Our benchmark, \textbf{\benchmarkreal{}}, contains 307 real-world clips with 2,522 human-annotated tracks covering four robot embodiments and human manipulation from exocentric and egocentric views. Evaluation shows that many existing trackers achieve lower scores on \benchmarkreal{} than on prior robotics benchmarks, with even the strongest baseline achieving only 63.9 Average Jaccard (AJ), compared with 85.5 on RGB-Stacking and \proto{73.5}{70.5} on RoboTAP. To improve tracking in robotic manipulation, we extend the MolmoSpaces simulator to generate \textbf{\benchmarkdata{}}, a synthetic training set of manipulation-aligned point tracks. We find that fine-tuning on this data improves \benchmarkreal{} by up to 2.1 AJ without hurting general-video tracking and yields state-of-the-art results on all robotics benchmarks, reaching 66.0 AJ on \benchmarkreal{}. Lastly, we demonstrate how point tracking can be applied to a realistic robotics task in a wet lab setting. Using point tracks from our fine-tuned tracker, a robot can transfer liquid between two vials in 17 of 20 trials despite occlusions, compared with at most 8 for flow- and mask-based alternatives.

</details>

---

### [[20_Research/Papers/具身智能/What_Transfers_from_Judging_Grasps_Graded_Action_Assessment_as_Pre-Training_for_Vision-Language-Action_Models|What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models]]

![[assets/2611.35161_figure.png|800]]

- **arXiv**: [2611.35161](https://arxiv.org/abs/2611.35161)
- **PDF**: https://arxiv.org/pdf/2611.35161
- **详细分析**: [[20_Research/Papers/具身智能/What_Transfers_from_Judging_Grasps_Graded_Action_Assessment_as_Pre-Training_for_Vision-Language-Action_Models|What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models]]
- **作者**: Jayaraman J. Thiagarajan, Rushil Anirudh, Bharathan Balaji
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 2.1，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ACoT-VLA, Contact-GraspNet, GraspNet, VLM4VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies inherit their visual and spatial understanding from a pre-trained vision-language backbone, yet further pre-training with descriptive robot objectives such as embodied visual question answering yields little downstream benefit. We ask whether an evaluative objective, judging which of several nearby candidate actions is physically viable, transfers better. We introduce Action Assessment Pre-Training (AAPT), which trains a VLM to assess a scene and a candidate grasp, given as a 6-DoF pose and a gripper width, generate a physical reasoning trace about the contact geometry, and output a graded viability score. Candidates are synthesized around annotated successes, so many comparisons involve near-misses that differ by millimeters or degrees. After pre-training, the assessment interface is discarded and only the backbone initializes the policy. Controls on identical candidates and matched seeds probe what transfers. Graded targets beat a predictive control supervised by simulated collision and stability outcomes on every seed, a ranking reward adds a gain that compute-matched continued training does not reproduce, and breaking the correspondence between a candidate and either its trace or its score removes the gain in seed-1 alignment diagnostics. Across two VLA pipelines, AAPT reaches $88.8\%$ on zero-shot LIBERO-Plus and $4.54$ on CALVIN ABC$\rightarrow$D, gains most under camera and sensor perturbations, and with half of the demonstrations already exceeds a base policy trained on all of them.

</details>

---
