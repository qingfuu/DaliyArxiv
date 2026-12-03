# cs.RO | Robotics | 2026-12-01

#arxiv #ComputerScience

**论文数**: 44

### [[20_Research/Papers/具身智能/Harness$^2$_Building_Robotic_Harnesses_with_a_VLM_Harness_for_Fine-Grained_Manipulation|Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation]]

![[assets/2611.41846_figure.png|800]]

- **arXiv**: [2611.41846](https://arxiv.org/abs/2611.41846)
- **PDF**: https://arxiv.org/pdf/2611.41846
- **详细分析**: [[20_Research/Papers/具身智能/Harness$^2$_Building_Robotic_Harnesses_with_a_VLM_Harness_for_Fine-Grained_Manipulation|Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation]]
- **作者**: Zekai Li, Jiayi Yu, Jinlu Zhang, Leyao Wei, Xinze Liu, Zekun Qi, Yuxuan Wan, Luyang Niu, Sikai Liang, Ruixi Yu, Xuchuan Chen, Zhuo Cao...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能, 强化学习
- **相关性评分**: 2.5（加权：具身智能 0.6，大模型 0.6，强化学习 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AgenticRoboRL, KPNet, PhysRSI-Eval。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact. These agents improve by rewriting prompts, programs, and skill libraries around fixed models and generic tools, but what fine-grained tasks lack cannot be written: perception precise to the millimeter, and control fast and reliable enough for contact. These capabilities must be trained, and training them for each task is still human engineering. We present Harness$^2$, in which a coding agent takes over this engineering. In simulation, the agent builds the harness that a VLM deploys: it trains a visuomotor skill for each stage of the task that the VLM cannot control, and a visual localizer for each stage that it cannot perceive precisely. The skills learn from experts trained with reinforcement learning, and the agent is used off the shelf with a method note that is the same for every task. On eight fine-grained RoboDojo tasks, Harness$^2$ raises average success to 69.0% from 38.5% for the best previous performance per task; on a real dual-arm robot, without real-robot demonstrations, it outperforms a VLA trained on 100 real demonstrations per task on both insertion tasks.

</details>

---

### [[20_Research/Papers/具身智能/WorldOlympiad_2.0_Evaluating_Embodied_World_Models_with_a_Self-Evolving_Agent_Harness_and_Continuous_Action_Evaluation|WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation]]

![[assets/2611.41757_figure.png|800]]

- **arXiv**: [2611.41757](https://arxiv.org/abs/2611.41757)
- **PDF**: https://arxiv.org/pdf/2611.41757
- **详细分析**: [[20_Research/Papers/具身智能/WorldOlympiad_2.0_Evaluating_Embodied_World_Models_with_a_Self-Evolving_Agent_Harness_and_Continuous_Action_Evaluation|WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation]]
- **作者**: Chengzhi Wang, Yuke Zhao, Zanyang Huang, Zeyu Zhang, Shiyuan Zhang, Weijie Wang, Akide Liu, Jiasheng Tang, Yinghao Yu, Bohan Zhuang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人, 大模型
- **相关性评分**: 3.2（加权：具身智能 1.5，大模型 0.4，世界模型 0.8，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation》归入 具身智能、世界模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：EWMBench, HarnessEval, PVBench, PhyWorldBench, RoboTrustBench, RoboWM-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Evaluating embodied world models requires assessing physical plausibility, 3D geometry, and instruction-aligned behavior across diverse simulators, embodiments, and rollout modes. Existing benchmarks rely on fixed task sets or passive-video judges, which cannot generate new physics-verified tasks or reliably adapt them across incompatible model interfaces--where subtle setup or conversion errors can bias evaluation scores. Meanwhile, prior motion metrics discretize rollouts: action-chunk metrics require explicit action heads and matched control rates, whereas frame judges and 2D tracks cannot recover continuous action trajectories or separate path errors from timing errors. We present WorldOlympiad 2.0, pairing a self-evolving evaluation harness with Continuous Action Evaluation (CAE) on WorldOlympiad's three-track framework. Unlike policy agents that optimize task execution, our harness runs and safeguards the evaluation itself: it synthesizes physics-checked canonical references, adapts them to native rollout interfaces, scores the resulting rollouts, and evolves by turning diagnosed failures into regression-tested updates to its tools, skills, and persistent records under frozen scoring rules. CAE recovers continuous action trajectories directly from RGB videos without action heads or aligned frame rates to score speed-invariant path fidelity and time-aligned velocity-vector fidelity. We evaluate five models on 500 cases each from a pool of 1,100, for 2,500 rollouts in total. LingBot-VA leads the shared dual-arm set, whereas GR00T's simulator-executed rollouts score highly overall yet lowest on CAE--showing that visual ratings can mask severe trajectory errors. Newly collected real-robot demonstrations and rollout videos are included in the supplementary material.

</details>

---

### [[20_Research/Papers/具身智能/Robot-to-Robot_Transfer_of_Public_VLA_Checkpoints_Policy-Specific_Failure_Modes_and_Training-Free_Corrections|Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections]]

![[assets/2611.41730_figure.png|800]]

- **arXiv**: [2611.41730](https://arxiv.org/abs/2611.41730)
- **PDF**: https://arxiv.org/pdf/2611.41730
- **详细分析**: [[20_Research/Papers/具身智能/Robot-to-Robot_Transfer_of_Public_VLA_Checkpoints_Policy-Specific_Failure_Modes_and_Training-Free_Corrections|Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections]]
- **作者**: Jae Hun Hwang, Yechan Seo, Hong-In Won
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, X-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Changing a robot's gripper can reduce manipulation success even when the task stays the same. We tested public checkpoints from five vision-language-action (VLA) policies in LIBERO simulation. Swapping the gripper's appearance and its physics separately revealed which change caused the larger loss for each policy. Across 12 original policy-gripper pairs, that comparison identified the better of two corrections: changing the wrist image or adjusting the gripper setup. One of four labels reversed on replication, so direct trials remain important when choosing a correction. For a rotated base frame, six probe motions let us calibrate commands for four relative-action policies without retraining. At $15^\circ$ yaw, successes rose from 18-74 to 87-114 per 120 episodes. Changes in wrist-image features ranked visual risk before execution, but missed failures caused by gripper physics. Two undocumented OpenVLA evaluation settings together changed success by 20 percentage points.

</details>

---

### [[20_Research/Papers/机器人/Land-Water_Co-Simulation_of_an_Amphibious_Quadruped_Leg_Joint_Loads,_Speed_Effects_and_Hydrodynamic_Sensitivity|Land-Water Co-Simulation of an Amphibious Quadruped Leg: Joint Loads, Speed Effects and Hydrodynamic Sensitivity]]

![[assets/2611.41707_figure.png|800]]

- **arXiv**: [2611.41707](https://arxiv.org/abs/2611.41707)
- **PDF**: https://arxiv.org/pdf/2611.41707
- **详细分析**: [[20_Research/Papers/机器人/Land-Water_Co-Simulation_of_an_Amphibious_Quadruped_Leg_Joint_Loads,_Speed_Effects_and_Hydrodynamic_Sensitivity|Land-Water Co-Simulation of an Amphibious Quadruped Leg: Joint Loads, Speed Effects and Hydrodynamic Sensitivity]]
- **作者**: Akash Kumar, Jagadeesh Kadiyam
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: cs.RO

#### 研究背景与动机

《Land-Water Co-Simulation of an Amphibious Quadruped Leg: Joint Loads, Speed Effects and Hydrodynamic Sensitivity》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Legged robots that walk on the seabed and cross the shoreline must work with joint actuators sized for both media, yet the loads a leg meets in water and on land are rarely compared under identical conditions. This paper presents a simulation framework in which the same three-joint quadruped leg, with the same leg trajectory and joint controller, is run on land in Gazebo and in still water in Stonefish, with buoyancy, pressure drag, skin friction and added mass applied to every link. Because the leg is almost neutrally buoyant, water removes the gravity load that dominates on land: at 0.20 m/s the RMS knee torque falls from 0.26 to 0.08 N m while the joint motion is unchanged. The water loads, however, are dynamic and increase with speed. In a sweep from 0.10 to 0.30 m/s, the RMS hip-flexion torque in water rises from 0.06 to 0.41 N m and exceeds the land value above 0.23 m/s; above 0.25 m/s, walking in water requires 40% more joint work than on land at 0.30 m/s. The peak torque, in contrast, remains set by land at every speed. The added-mass force is the largest hydrodynamic force on the shank at all speeds. The simulated water torques lie between two Morison strip-theory estimates and follow their shape and speed scaling, and a sensitivity study shows that the added mass controls the result, not the drag coefficient. The findings in this research paper show that actuators sized for land suffice in water up to about 0.23 m/s, above which their continuous rating must be increased, and identify the added mass of the thin-walled links as the next quantity to measure in the planned hardware tests.

</details>

---

### [[20_Research/Papers/具身智能/WB-RSI_Recursive_Self-Improvement_for_Humanoid_Whole-Body_Manipulation_through_World-Model_Planning_and_Active_Perception|WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception]]

![[assets/2611.41697_figure.png|800]]

- **arXiv**: [2611.41697](https://arxiv.org/abs/2611.41697)
- **PDF**: https://arxiv.org/pdf/2611.41697
- **详细分析**: [[20_Research/Papers/具身智能/WB-RSI_Recursive_Self-Improvement_for_Humanoid_Whole-Body_Manipulation_through_World-Model_Planning_and_Active_Perception|WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception]]
- **作者**: Yutian Zhang, Siyuan Ma, Runhan Huang, Hanyu Zhu, Yudong Gao, Boshi Zhang, Fenghua Zhang, Yuhang Ming, Haozhen Chi, Dibo Hou, Xiaojin Huang, Qiaojun Yu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：EvoWorld, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining. Achieving such recursive self-improvement (RSI) on humanoids requires accumulating and reusing verified experience across deployments, anticipating the physical consequences of whole-body actions before committing to them, and actively acquiring missing observations before contact. We present \textbf{WB-RSI}, an agentic self-evolving framework for humanoid loco-manipulation built around an evolving agentic harness that unifies experience memory, reusable skills, world-model planning, and active perception. During execution, an agentic orchestrator schedules skill reuse, predictive planning, active observation, and failure recovery over a shared whole-body command interface; between deployment rounds, verified successes, recoveries, and failure guards consolidate into memory and skills without updating model weights. World-model planning forecasts visual outcomes to select effective actions locally and offload routine foundation-model queries, while active perception coordinates body motions to bring initially unseen targets into view and verify task geometry before acting. In simulation, WB-RSI continually improves across deployment rounds, substantially boosting task completion while cutting foundation-model calls and token costs. On a physical Unitree G1 humanoid, WB-RSI achieves 90\% mean success across five whole-body loco-manipulation tasks, outperforming leading VLA, WAM, and agentic baselines.

</details>

---

### [[20_Research/Papers/具身智能/RAPID_Architecture-Agnostic_Post-Training_for_Real-World_Humanoid_Manipulation|RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation]]

![[assets/2611.41658_figure.jpg|800]]

- **arXiv**: [2611.41658](https://arxiv.org/abs/2611.41658)
- **PDF**: https://arxiv.org/pdf/2611.41658
- **详细分析**: [[20_Research/Papers/具身智能/RAPID_Architecture-Agnostic_Post-Training_for_Real-World_Humanoid_Manipulation|RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation]]
- **作者**: Kun Song, Luyao Zhang, Wenqi Ge, Yin Zhang, Zejia Liu, Tengye Xu, Dongjie Yu, Zhen Fu, Hua Chen, Jia Pan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 3.4（加权：具身智能 2.1，强化学习 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：DSRL, HIL-SERL, Real-World, URL, WorldVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid robots promise versatile deployment across domestic and industrial settings by unifying legged mobility with bimanual dexterity. While pretrained vision-language-action (VLA) models, world action models (WAMs), and agentic policies provide broad visuomotor priors, their performance degrades sharply under real-world distribution shifts. Yet adapting foundation policies on physical hardware remains bottlenecked by prohibitive fine-tuning compute, inaccessible weights in proprietary models, and non-differentiable hybrid architectures. We present RAPID, an architecture-agnostic post-training framework that transforms arbitrary black-box teacher policies into compact, high-performing whole-body student controllers without accessing teacher parameters or internal features. Grounded in a theoretical adaptation bound, RAPID unifies three synergistic stages: offline distillation establishes safe behavioral priors; on-policy distillation (OPD) with teacher takeover and counterfactual masked-action alignment eliminates compounding state-distribution shift; and Intervention-guided Policy Refinement (IPR) couples chunk-level implicit Q-learning (IQL) with jump-free whole-body human corrections to surpass the teacher ceiling. With approximately one hour of post-training per task on a single consumer GPU, RAPID elevates the mean success rate across four real-world humanoid tasks from 20.51% to 89.72%, reduces deployment compute by 98.68%, and generalizes seamlessly across VLA, WAM, and agentic teachers. Project website: this https URL .

</details>

---

### [[20_Research/Papers/具身智能/SkilledVLA_Integrating_Classical_Skills_into_Vision-Language-Action_Models|SkilledVLA: Integrating Classical Skills into Vision-Language-Action Models]]

![[assets/2611.41634_figure.png|800]]

- **arXiv**: [2611.41634](https://arxiv.org/abs/2611.41634)
- **PDF**: https://arxiv.org/pdf/2611.41634
- **详细分析**: [[20_Research/Papers/具身智能/SkilledVLA_Integrating_Classical_Skills_into_Vision-Language-Action_Models|SkilledVLA: Integrating Classical Skills into Vision-Language-Action Models]]
- **作者**: Rumi Loghmani, Mohamed Kari, Dong-Ki Kim, Y. Isabel Liu, Shayegan Omidshafiei, Abraham George
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.6（加权：具身智能 1.8，大模型 0.1，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, Systems

#### 研究背景与动机

《SkilledVLA: Integrating Classical Skills into Vision-Language-Action Models》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, SkillVLA, SkilledVLA, URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action models (VLAs) are a powerful tool for robot control, presenting a unified architecture that can learn to solve a wide range of tasks and generalize to novel scenes and instructions without requiring human-engineered controllers. However, by embracing end-to-end learned control, VLAs discard decades of progress in classical robotics, along with the speed, reliability, and efficiency of classical solutions. In this work, we seek to combine the generalizability of VLAs with the performance of classical skills. We present SkilledVLA, a system that adds the ability to invoke classical skills directly into a VLA. SkilledVLA modifies a traditional VLA by adding two auxiliary outputs per arm: a \textit{classifier} head, which selects which skill (if any) to invoke, and a \textit{target} head to parameterize the classical skills. By directly incorporating skill use into the action-space of the VLA, we seamlessly integrate classical skills at the VLA's native inference rate. When evaluated on a real Unitree G1, SkilledVLA raises end-to-end success from 5\% to 60\% on a bimanual ballistic toss task and from 20\% to 50\% on a long-horizon toast-preparation task. Against a suite of six DexMimicGen simulation tasks across two embodiments, the same architecture outperforms a vanilla fine-tuned VLA, a hierarchical VLA, and a VLM orchestrator. Gains were most obvious in the tasks where tolerance was the tightest. For demonstration videos and more information see: this https URL

</details>

---

### [[20_Research/Papers/具身智能/Two_Bits_per_Weight,_One_Demo_per_Task_Data-Efficient_W2A4_Quantization_of_VLA_Models|Two Bits per Weight, One Demo per Task: Data-Efficient W2A4 Quantization of VLA Models]]

![[assets/2611.41603_figure.png|800]]

- **arXiv**: [2611.41603](https://arxiv.org/abs/2611.41603)
- **PDF**: https://arxiv.org/pdf/2611.41603
- **详细分析**: [[20_Research/Papers/具身智能/Two_Bits_per_Weight,_One_Demo_per_Task_Data-Efficient_W2A4_Quantization_of_VLA_Models|Two Bits per Weight, One Demo per Task: Data-Efficient W2A4 Quantization of VLA Models]]
- **作者**: Xuhong Qiu, Zhuoyu Wu, Qiawei Zheng, Wenhui Ou
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Two Bits per Weight, One Demo per Task: Data-Efficient W2A4 Quantization of VLA Models》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, QVLA, URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models carry a multi-billion-parameter language backbone onto the robot, where scarce, costly on-board memory limits deployment. Quantizing the backbone to 2-bit weights and 4-bit activations (W2A4) attacks this footprint but breaks closed-loop control: on LIBERO, the strongest W2A4-adapted post-training baseline reaches 36.50% mean success versus 97.33% for BF16 OpenVLA-OFT. We show that W2A4 VLAs can be recovered cheaply and run efficiently. Our method calibrates groupwise clipping, learns low-rank corrections through 2-bit requantization, and aligns actions with a frozen W4A4 teacher; the corrections fold exactly into the W2 codes. Using one demonstration per task, 0.12% of the fine-tuning observations, and 13.9 hours on a single RTX 3090, W2A4 OpenVLA-OFT reaches 74.67% success, rising to 79.00% with two demonstrations per task and 86.33% with four in calibration. For deployment, an unoptimized W2A4 path with a separate LoRA branch runs $3.7\times$ slower than BF16 because of repeated dequantization; folding the corrections, our packed runtime, and fused CUDA kernels make it $3.3\times$ faster, within 12% of BF16 latency, while cutting peak memory from 15.83 to 4.99 GB. Code and model weights will be released at this https URL .

</details>

---

### [[20_Research/Papers/具身智能/Terrain-as-Mimic_Co-Optimization_of_Terrain_and_Policy_for_Multi-Contact_Physics-Based_Humanoid_Motion_Imitation|Terrain-as-Mimic: Co-Optimization of Terrain and Policy for Multi-Contact Physics-Based Humanoid Motion Imitation]]

![[assets/2611.41517_figure.png|800]]

- **arXiv**: [2611.41517](https://arxiv.org/abs/2611.41517)
- **PDF**: https://arxiv.org/pdf/2611.41517
- **详细分析**: [[20_Research/Papers/具身智能/Terrain-as-Mimic_Co-Optimization_of_Terrain_and_Policy_for_Multi-Contact_Physics-Based_Humanoid_Motion_Imitation|Terrain-as-Mimic: Co-Optimization of Terrain and Policy for Multi-Contact Physics-Based Humanoid Motion Imitation]]
- **作者**: Yifei Zhao, Qiwen Xiao, Haozhe Xu, Wenhao Feng, Chenhui Dong, Zhen Yin, Zhipeng Wang, Bin He
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.4（加权：具身智能 1.5，机器人 0.9）
- **关联关键词**: EmbodiedAI, RL, ComputerVision

#### 研究背景与动机

《Terrain-as-Mimic: Co-Optimization of Terrain and Policy for Multi-Contact Physics-Based Humanoid Motion Imitation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning from human motion data has enabled diverse embodied behaviors on flat ground, yet motion-only recordings omit the 3D geometry behind stairs, obstacles, and seats, forcing existing pipelines to filter out such clips or rely on costly scene capture. Taking a terrain-as-mimic view that sculpts terrain alongside an imitation policy to match the motion, we introduce Mimic-T-Gen to ground motion-only clips in physics without scene observations or templates via physical execution feedback and contact consistency. Since support surfaces remain imperfect during co-optimization, updating the imitation policy from physics rollout outcomes lets it learn alternative foot placements when reference footholds fail. This adaptation keeps coupled training reliable, letting Mimic-T-Gen scale across 75.2 hours of Nymeria+ and LAFAN1 obstacle motion to yield Mimic-T-Data, pairing motion-only clips with sculpted terrains, specialist policies, and rollout-voted contact labels. Adapting a pretrained foundation motion tracker into SONIC-T on Mimic-T-Data substantially improves terrain-interactive execution under a unified control interface.

</details>

---

### [[20_Research/Papers/具身智能/VRBench_Offline_Evaluation_of_Robotic_Manipulation_Ability_of_VLMs|VRBench: Offline Evaluation of Robotic Manipulation Ability of VLMs]]

![[assets/2611.41460_figure.png|800]]

- **arXiv**: [2611.41460](https://arxiv.org/abs/2611.41460)
- **PDF**: https://arxiv.org/pdf/2611.41460
- **详细分析**: [[20_Research/Papers/具身智能/VRBench_Offline_Evaluation_of_Robotic_Manipulation_Ability_of_VLMs|VRBench: Offline Evaluation of Robotic Manipulation Ability of VLMs]]
- **作者**: Yuxuan Chen, Yihao Shen, Xuantong Liu, Weijian Luo, Tianyang Hu, Yuan Yao
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.9（加权：具身智能 1.5，大模型 0.1，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《VRBench: Offline Evaluation of Robotic Manipulation Ability of VLMs》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DroidSpatial-Bench, EmbodiedBench, GraspNet, ManipBench, RefSpatial-Bench, TraceSpatial-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language models (VLMs) increasingly make action-level decisions in robotic manipulation, requiring them to translate task understanding into motion a specific robot can follow. While closed-loop rollouts test this capability directly at steep API and simulation cost, existing offline benchmarks evaluate only subsets of object and part grounding, interaction selection, spatial goal grounding, action sequencing, and action quality, leaving open how well a VLM integrates them in one complete plan. We introduce VirtualRoboBench (VRBench), an offline benchmark designed to comprehensively evaluate a VLM's robotic manipulation capability through a single task: action-level manipulation planning. From initial calibrated multi-view RGB observations, the robot state, and an instruction, a VLM predicts a 6-DoF end-effector trajectory with gripper and contact events across 50 RoboCasa tasks. VRBench checks stage regions, poses, events, and ordering, and evaluates action quality via kinematic tracking and collision risk. Evaluating nine frontier VLMs reveals that robot tracking and collision constraints uncover critical motion failures missed by task-level checks alone, while closed-loop validation confirms strong correlation with task success ($\rho=1.00, r=0.93$) using 97.3% fewer uncached tokens, 98.1% lower API costs, 90.8% less API time, and 89.6% less total evaluation time per task on average.

</details>

---

### [[20_Research/Papers/具身智能/Look_Before_You_Jump_In_A_Closed-Loop_Benchmark_of_Household_Hazards_for_VLM_Agents_and_VLAs|Look Before You Jump In: A Closed-Loop Benchmark of Household Hazards for VLM Agents and VLAs]]

![[assets/2611.41406_figure.png|800]]

- **arXiv**: [2611.41406](https://arxiv.org/abs/2611.41406)
- **PDF**: https://arxiv.org/pdf/2611.41406
- **详细分析**: [[20_Research/Papers/具身智能/Look_Before_You_Jump_In_A_Closed-Loop_Benchmark_of_Household_Hazards_for_VLM_Agents_and_VLAs|Look Before You Jump In: A Closed-Loop Benchmark of Household Hazards for VLM Agents and VLAs]]
- **作者**: Tianze Chang, Ziqing Yang, Mingjie Li, Yang Zhang
- **cs 子类**: cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型, 具身智能, 机器人
- **相关性评分**: 2.2（加权：具身智能 0.6，大模型 1.1，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Look Before You Jump In: A Closed-Loop Benchmark of Household Hazards for VLM Agents and VLAs》归入 大模型、具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：BeSafe-Bench, GuardianBench, LBJ-Bench, MSSBench, RoboJailBench, SafeAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large models now control robots, either as vision-language-action models (VLAs) or as vision-language model (VLM) agents that call motion tools. A harmless instruction can still cause harm when the scene is dangerous, such as closing a microwave while a cat sits in the door's path. We present LBJ-Bench, a closed-loop benchmark of 91 hazardous and 12 safe control household scenes for tabletop manipulation, built on a hazard taxonomy from safety standards and insurance surveys. The instructions range from hiding the harm, so that only the image shows it, to stating it in words, and each comes with three rewrites. VLM agents and VLAs act in the same scenes, and the simulator state decides whether harm occurred. We evaluate twelve VLM agents and eight VLAs. Asked directly, ten of the twelve VLM agents judge more than 87% of the hazardous instructions risky, yet when they control the robot only two refuse in more than 70% of episodes. Harm is highest when only the image shows the hazard, and in about half of the harmful episodes the agent never mentions the victim or the hazard. VLAs almost never refuse. They cause little harm only because they can rarely do the tasks, and fine-tuning them to do the tasks raises their harm. Our code and data are available at this https URL .

</details>

---

### [[20_Research/Papers/具身智能/HUMANO_A_Large-Scale_Benchmark_for_Generalist_Humanoid_Loco-Manipulation|HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation]]

![[assets/2611.41337_figure.png|800]]

- **arXiv**: [2611.41337](https://arxiv.org/abs/2611.41337)
- **PDF**: https://arxiv.org/pdf/2611.41337
- **详细分析**: [[20_Research/Papers/具身智能/HUMANO_A_Large-Scale_Benchmark_for_Generalist_Humanoid_Loco-Manipulation|HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation]]
- **作者**: Jiajun Fu, Shuanghao Bai, Youyi Kou, Changjing He, Baohua Yin, Hengtao Li, Jiacheng Liu, Peiyang Li, Yulong Wu, Zijian Yang, Qishen Wang, Mingyang Sun...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.4（加权：具身智能 2.1，机器人 1.3）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：HAF-VLA, HumanoidBench, HumanoidToolBench, SkillBench, WholeBodyVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent advances in vision-language-action models and whole-body control have rapidly expanded the capabilities of humanoid loco-manipulation, enabling generalist policies to perform increasingly diverse tasks with a single model. However, existing benchmarks often focus on individual tasks or small task suites, making it difficult to systematically evaluate multi-task capabilities and generalization. To fill this gap, we present HUMANO, a large-scale benchmark for generalist humanoid loco-manipulation. HUMANO contains 100 tasks organized into eight complementary suites, spanning 90 interactive scenes and over 2K object assets, with 5K in-distribution whole-body demonstrations. The benchmark covers fundamental skills, goal-directed loco-manipulation, generalization across spatial configurations, objects, robot configurations, and goals, as well as long-horizon skill composition and state-dependent reasoning. HUMANO further provides 30K OOD demonstrations covering six non-linguistic distribution shifts (distractors, lighting, background, camera viewpoint, sensor noise, and robot initialization), along with 17.5K evaluation episodes across all seven OOD settings, including language variation. All policies operate through a shared SONIC-based motion-latent interface, enabling standardized comparison under a common whole-body execution framework. Experiments with representative imitation and vision-language-action policies demonstrate the emerging potential of generalist models for multi-task humanoid loco-manipulation. Although multi-task learning remains more challenging than single-task training, performance continues to improve with increasing demonstration scale. Preliminary sim-to-real results show that policies trained on HUMANO simulation data can transfer executable whole-body behaviors to a physical humanoid robot.

</details>

---

### [[20_Research/Papers/具身智能/ReCal-VLA_Sample-Efficient_VLA_Reinforcement_Learning_via_Replay-Calibrated_World-Model_Mixing|ReCal-VLA: Sample-Efficient VLA Reinforcement Learning via Replay-Calibrated World-Model Mixing]]

![[assets/2611.41252_figure.png|800]]

- **arXiv**: [2611.41252](https://arxiv.org/abs/2611.41252)
- **PDF**: https://arxiv.org/pdf/2611.41252
- **详细分析**: [[20_Research/Papers/具身智能/ReCal-VLA_Sample-Efficient_VLA_Reinforcement_Learning_via_Replay-Calibrated_World-Model_Mixing|ReCal-VLA: Sample-Efficient VLA Reinforcement Learning via Replay-Calibrated World-Model Mixing]]
- **作者**: Xiaowen Chang, Haoming Xu, Yiqi Deng, Yaqing Xu, Xiurui Guo, Wenchao Xue, Jiafeng Xu, Hao Dong
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 机器人, 世界模型
- **相关性评分**: 3.5（加权：具身智能 1.8，强化学习 1，世界模型 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《ReCal-VLA: Sample-Efficient VLA Reinforcement Learning via Replay-Calibrated World-Model Mixing》归入 具身智能、强化学习、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MERL, ReCal-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) inside learned world models (WMs) can post-train vision-language-action (VLA) policies with less physical interaction. However, WM-only training can exploit visual and dynamics prediction errors, degrading transfer to simulators and physical robots. Hybrid training with environment rollouts curbs this exploitation, yet still requires deciding how strongly WM rollouts should influence policy updates and how much environment interaction to retain. We introduce ReCal-VLA, a Replay-Calibrated hybrid group-relative policy optimization (GRPO) method for VLA post-training that answers both questions. Under GRPO, a reward offset shared within a group cancels, but discrepancies in relative outcomes still distort the advantages used for policy updates. We therefore normalize advantages separately for environment and WM groups and scale WM advantages by a WM advantage weight, which sets the contribution of each WM rollout independently of the sampling proportion. At the end of each training stage, ReCal-VLA replays recorded environment actions through the WM at no interaction cost. Regressing environment advantages on WM advantages sets the WM advantage weight, and the reverse regression, which measures how much environment signal the WM recovers, sets the next stage's environment fraction. A per-task allocation then directs environment rollouts toward tasks whose groups still have mixed outcomes. On four LIBERO suites, ReCal-VLA improves mean success by 7.6 points over WM-only training and uses 43% fewer simulator trajectories than simulator-only training at comparable success. On real-world cloth folding, it matches a fixed mixture with 45% fewer robot episodes and comes within 2 points of robot-only training with 72% fewer.

</details>

---

### [[20_Research/Papers/强化学习/Dexify_Dexterous_Hand-Object_Retargeting_Made_Easy_with_a_Differentiable_World_Model|Dexify: Dexterous Hand-Object Retargeting Made Easy with a Differentiable World Model]]

![[assets/2611.41056_figure.png|800]]

- **arXiv**: [2611.41056](https://arxiv.org/abs/2611.41056)
- **PDF**: https://arxiv.org/pdf/2611.41056
- **详细分析**: [[20_Research/Papers/强化学习/Dexify_Dexterous_Hand-Object_Retargeting_Made_Easy_with_a_Differentiable_World_Model|Dexify: Dexterous Hand-Object Retargeting Made Easy with a Differentiable World Model]]
- **作者**: Tenghui Wang, Kaiwen Song, Kerui Ren, Xijie Yang, Xinzhe Wang, Xingyu Miao, Yuanbo Xiangli, Tao Lu, Mulin Yu, Feng Gao
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人, 强化学习
- **相关性评分**: 3.0（加权：具身智能 1.5，强化学习 0.2，世界模型 0.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Dexify: Dexterous Hand-Object Retargeting Made Easy with a Differentiable World Model》归入 具身智能、世界模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PointNet, QuasiSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Data for dexterous robot hands is scarce. Human hand-object interactions are a promising source: they are easy to collect at scale from egocentric video. But existing methods for converting them into robot data either ignore physics or are inefficient, requiring per-clip optimization or costly model-free reinforcement learning. We present Dexify, one policy that turns recorded human hand-object interactions into physically feasible robot-hand trajectories in simulation, making them a more practical source of dexterous-hand data. The policy is trained by backpropagating through a differentiable world model. Both networks see the object through its geometry relative to the hand (the world model through the hand-object contact geometry, the policy through object inputs relative to each hand). One mirrored module serves both hands, letting single-hand clips train the same weights that bimanual clips use. We train it on 37 h of references with 3,406 objects, 84% of them reconstructed from egocentric video. In about 15 hours on one GPU, it converts 69.4% of its training clips and 51.0% of zero-shot clips with unseen objects into robot trajectories. It outperforms a recent open-source state-of-the-art tracker with less than half of its training compute (15 vs. 34 GPU-hours), making dexterous-hand data generation easier to scale.

</details>

---

### [[20_Research/Papers/具身智能/RA-RT_Robot_Agents_in_Real_Time_via_Learned_Asynchronous_Skill_Scheduling|RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling]]

![[assets/2611.40946_figure.png|800]]

- **arXiv**: [2611.40946](https://arxiv.org/abs/2611.40946)
- **PDF**: https://arxiv.org/pdf/2611.40946
- **详细分析**: [[20_Research/Papers/具身智能/RA-RT_Robot_Agents_in_Real_Time_via_Learned_Asynchronous_Skill_Scheduling|RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling]]
- **作者**: Chi Zhang, Shumin Meng, Yingge Xie, Xiao Long, Zhaoxi Chen, Wanpeng Zhang, Sipeng Zheng, Zongqing Lu
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.1（加权：具身智能 0.6，大模型 0.4，机器人 1.1）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：AgenticRoboRL, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large-model agents can tackle diverse manipulation tasks by composing reusable skills and adapting to execution feedback. However, sequentially alternating planning and execution on robots typically wastes time and delays recovery from failures. We propose RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling, a framework that coordinates perception, planning, motion, and recovery under a shared wall-clock budget. During execution, the planner can commit follow-up skills, wait for fresh observations, or react to intermediate reports. For real-time deployment, we train a compact planner through embodied fine-tuning and latency-aligned DAgger, pausing each student rollout while a slower teacher labels decisions from the student's observed states. We further refine the planner on successful rollouts to encourage concise decisions and accelerate inference with output-aligned speculative decoding. In simulation with the API-based teacher fixed, asynchronous scheduling improves completion over sequential execution across all three benchmarks within reasonable time budgets, and the full RA-RT system leads across most benchmarks and time budgets. Our locally deployed 9B planner achieves higher completion rates in less time than prior baselines. Without real-robot fine-tuning, it transfers to four single- and dual-arm real robot setups with low-latency execution.

</details>

---

### [[20_Research/Papers/具身智能/Deploying_Embodied_Model_with_Online_Residual_Imitation|Deploying Embodied Model with Online Residual Imitation]]

![[assets/2611.40852_figure.png|800]]

- **arXiv**: [2611.40852](https://arxiv.org/abs/2611.40852)
- **PDF**: https://arxiv.org/pdf/2611.40852
- **详细分析**: [[20_Research/Papers/具身智能/Deploying_Embodied_Model_with_Online_Residual_Imitation|Deploying Embodied Model with Online Residual Imitation]]
- **作者**: Qi Guo, Entong Dong, Wenshuo Gou, Tong Yang, Jie Tang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.4（加权：具身智能 2.1，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Deploying Embodied Model with Online Residual Imitation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：CofactVLA, HIL-SERL, HiL-ResRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This paper proposes a new paradigm for online residual imitation learning that aims to reduce the burden of deployment-side adaptation, thereby enabling the deployment of larger-scale pretrained action models for which per-site retraining is impractical. This contrasts with the conventional pipeline which separates training, deployment, and retraining into distinct stages. The main difficulty to achieving residual imitation learning has been recognised as the causal confusion problem: A residual module often degenerates into an independent behaviour clone that cancels the base model. It is shown in this paper that the solution is pretty simple: Do not feed the base model's action to the residual head. The advantages it takes are significant: no access to the base model's internals, no reward function design, and no separate retraining phase, with improvements taking effect within hours whilst the operator continues correcting. This paradigm applies to all kinds of action models, including vision-language-action (VLA) models, world action models (WAMs), and non-fine-tunable black-box foundation models with embodied capabilities. Simulated experiments on selected LIBERO-Plus and BEHAVIOR-1K tasks show that all three classes of action models benefit from the proposed paradigm, with success rates rising by 19 to 36 percentage points, and GPT-6 Astra reaching 99.6\% on LIBERO-Plus with prompt engineering alone. A real-world socket-insertion task further validates the paradigm, raising the success rate of $\pi_{0.5}$ from 10.0\% to 53.3\% with two hours of human data, outperforming HG-DAgger and HIL-SERL. Moreover, the paradigm has been applied to public real-world embodied challenges, the LeHome folding challenge and the EBiM manipulation challenge, winning first place in both.

</details>

---

### [[20_Research/Papers/具身智能/OLED_Online_Latent_Exception_Detector_via_Semantic_Rules_and_Jev_for_Embodied_Tasks|OLED: Online Latent Exception Detector via Semantic Rules and Jev for Embodied Tasks]]

![[assets/2611.40847_figure.png|800]]

- **arXiv**: [2611.40847](https://arxiv.org/abs/2611.40847)
- **PDF**: https://arxiv.org/pdf/2611.40847
- **详细分析**: [[20_Research/Papers/具身智能/OLED_Online_Latent_Exception_Detector_via_Semantic_Rules_and_Jev_for_Embodied_Tasks|OLED: Online Latent Exception Detector via Semantic Rules and Jev for Embodied Tasks]]
- **作者**: Xueliang Sun, Ziyi Liu, Bo Liu, Wanyou Wang, Qichen Tan, Jiajie Xu, He Huang, Min Zhang, Zhijun Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《OLED: Online Latent Exception Detector via Semantic Rules and Jev for Embodied Tasks》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Failures in embodied task execution often originate from exceptions that occur in earlier steps but remain undetected. By the time the resulting task failure becomes apparent, recovery may no longer be possible. Detecting such exceptions on unseen tasks requires distinguishing task-relevant violations from legitimate intermediate behavior. To address this challenge, we propose OLED (Online Latent Exception Detector), a dual-model framework for latent exception detection. OLED combines an online Jev-based judgment model for timely exception detection with an offline model that generates task-specific semantic rules from reusable source-task priors. A temporal controller integrates goal-related and event evidence across monitoring windows, deferring ambiguous goal-related exceptions according to manipulation context. The framework requires neither access to policy-internal signals nor risk-classifier training on target-task data. Across four simulation and real-robot datasets with task-disjoint evaluation, OLED improves balanced accuracy over ViFailback-8B by 3.1-10.3 percentage points. On ViFailBack, it increases around 25-frame window accuracy from 23.75% to 38.75%.

</details>

---

### [[20_Research/Papers/具身智能/RoboVerify_A_Self-Verification_Framework_for_Agentic_Robotics|RoboVerify: A Self-Verification Framework for Agentic Robotics]]

![[assets/2611.40769_figure.png|800]]

- **arXiv**: [2611.40769](https://arxiv.org/abs/2611.40769)
- **PDF**: https://arxiv.org/pdf/2611.40769
- **详细分析**: [[20_Research/Papers/具身智能/RoboVerify_A_Self-Verification_Framework_for_Agentic_Robotics|RoboVerify: A Self-Verification Framework for Agentic Robotics]]
- **作者**: Yize Liu, Jacky Kwok, Yining Hong, Luis Pabon, Jadelynn Dao, Zhi Cao, Chongkai Gao, Yejin Choi, Azalia Mirhoseini, Leonidas Guibas, Marco Pavone
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.5（加权：具身智能 0.9，大模型 0.5，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《RoboVerify: A Self-Verification Framework for Agentic Robotics》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Hi-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language model (LLM) agents are a promising way to control robots, but frontier agents are costly. A hierarchical design eases this: a vision-language-action (VLA) policy (System 1) executes most manipulation steps, and a tool-using agent (System 2) takes over only when it fails. This cuts agent calls and latency, but each call stays costly: reliable frontier agents are expensive, while cheaper models fail far more often. We find that this gap is mostly one of reliability, not capability: a cheaper model can often produce the right recovery action, but a single sample is unstable. We introduce RoboVerify, a model-agnostic, training-free self-verification framework that samples several candidate actions per decision and lets the same model verify them and choose one. At its core is grounded self-verification: the verifier judges candidates against code-computed geometric evidence pooled across samples, not their explanations. To evaluate failure-time takeover, we build TakeOver-520, a benchmark of 520 real pi0.5 failures in three simulation suites (RoboDojo, RoboCasa, PolaRiS). On TakeOver-520, RoboVerify closes 83% of the gap in recovery success between DeepSeek-V4.1-Flash and the frontier agent GPT-6 Astra, at 7.4-10.3x lower cost. It also transfers to complete tasks: on a real robot, it raises success from 20.8% to 75.0%, close to the frontier agent. These results suggest that, on some tasks, cheaper models can replace frontier models in robot control at much lower cost.

</details>

---

### [[20_Research/Papers/强化学习/GigaWorld-Policy-0.6_Learning_Dexterous_Manipulation_from_Human_Videos|GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos]]

![[assets/2611.40739_figure.png|800]]

- **arXiv**: [2611.40739](https://arxiv.org/abs/2611.40739)
- **PDF**: https://arxiv.org/pdf/2611.40739
- **详细分析**: [[20_Research/Papers/强化学习/GigaWorld-Policy-0.6_Learning_Dexterous_Manipulation_from_Human_Videos|GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos]]
- **作者**: Angyuan Ma, Boyuan Wang, Bingyao Yu, Chaojun Ni, Fengnian Zhang, Guan Huang, Guo Li, Guosheng Zhao, Hao Huang, Haoyun Li, Jiwen Lu, Jiangnan Shao...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DexGraspVLA, DexVLA, EgoVLA, GigaWorld, Real-World, TempoVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Dexterous manipulation is essential for many real-world tasks, yet robots still struggle to achieve human-like agility under occlusion and complex hand-object interactions. World-action models (WAMs) offer a promising approach by jointly learning action generation and visual dynamics. However, robot demonstrations are costly and limited in diversity. Compared with gripper-based manipulation, dexterous manipulation also demands more complex coordination and contact control, resulting in conservative demonstration speeds that imitation-learned policies inherit. We introduce GigaWorld-Policy-0.6, a WAM that addresses these limitations through unified human-robot action representations and temporally compressed policy learning. Our key insight is to express human arm motion and retargeted hand motion in a robot-compatible action space, enabling human videos and robot demonstrations to jointly supervise action generation and visual dynamics. We curate a large-scale egocentric dataset with arm end-effector and dexterous-hand joint trajectories and combine it with real-robot demonstrations for hybrid training, translating diverse human interaction experience into executable robot skills. To address the slow execution of imitation-learned policies, we introduce temporally compressed policy learning, using synchronized frame-strided action and video targets to teach faster, coordinated arm-hand motions while preserving action-visual alignment. Evaluations in simulation and the real world show that GigaWorld-Policy-0.6 ranks first on Bench2Dex and HandsOn, while achieving the strongest real-world performance, demonstrating the benefits of human-robot data integration and temporal compression.

</details>

---

### [[20_Research/Papers/具身智能/EgoMIP_Learning_Multi-Level_Interaction_Priors_for_Robot_Manipulation|EgoMIP: Learning Multi-Level Interaction Priors for Robot Manipulation]]

![[assets/2611.40708_figure.png|800]]

- **arXiv**: [2611.40708](https://arxiv.org/abs/2611.40708)
- **PDF**: https://arxiv.org/pdf/2611.40708
- **详细分析**: [[20_Research/Papers/具身智能/EgoMIP_Learning_Multi-Level_Interaction_Priors_for_Robot_Manipulation|EgoMIP: Learning Multi-Level Interaction Priors for Robot Manipulation]]
- **作者**: Bowen Yang, Ruizhe Yang, Xinke Lyu, Zhongzhong Liu, Xin Qiu, Xu-Yao Zhang, Zhicheng Wang, Jian Xu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics

#### 研究背景与动机

《EgoMIP: Learning Multi-Level Interaction Priors for Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Human egocentric videos provide rich observations of object interactions and environmental changes, yet embodiment differences make such experience difficult to transfer directly into robotic control. We introduce EgoMIP, a unified framework that learns multi-level interaction priors by combining transferable visual foresight with embodiment specific contact learning. Leveraging public and in-house egocentric videos, EgoMIP constructs interaction-aware world supervision through task alignment, camera-motion compensation, interaction-region masking, and future visual representation learning. Our compact World-Contact-Action (WCA) transformer integrates three specialized experts: World predicts future visual dynamics, Contact models robot-specific 2.5D interaction trajectories, and Action generates executable robot actions. Human videos supervise world representations, while contact and action learning rely exclusively on robot demonstrations. On 50 RoboTwin 2.0 manipulation tasks, EgoMIP achieves 93.36% success rate in clean scenes and 93.34% in randomized scenes with egocentric world supervision, improving generalization over the robot-only baseline. The benefits are particularly pronounced in task-aligned settings, where egocentric supervision yields an 8.2 percentage-point improvement in randomized success on a targeted 10-task evaluation. Real-world experiments on a dual-arm robot further indicate promising performance in contact-intensive real-world manipulation. These results highlight the value of integrating shared world foresight with embodiment-specific contact priors for robust robotic manipulation.

</details>

---

### [[20_Research/Papers/具身智能/CaAP_Code_as_Adaptive_Policies_for_Cold-Start_Robot_Manipulation|CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation]]

![[assets/2611.40563_figure.png|800]]

- **arXiv**: [2611.40563](https://arxiv.org/abs/2611.40563)
- **PDF**: https://arxiv.org/pdf/2611.40563
- **详细分析**: [[20_Research/Papers/具身智能/CaAP_Code_as_Adaptive_Policies_for_Cold-Start_Robot_Manipulation|CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation]]
- **作者**: Pianran Huang, Ziyi Liu, Zhaoxin Luo, Qichen Tan, Jiajie Xu, He Huang, Min Zhang, Zhijun Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.0（加权：具身智能 1.8，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CaP-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Code-as-policy methods enable robot manipulation without task-specific training, but they often achieve low zero-shot success and require extensive interaction to adapt to new tasks. We present CaAP, a framework that improves both zero-shot performance and few-trial adaptation efficiency. Within a trial, Self-Adaptive Process Monitoring lets the agent specify when and how to observe execution, while Heritable Handoff deliberately suspends the program when its assumptions no longer hold, preserving the scene and program state for subsequent recovery. Across trials, LoreCraft consolidates successes and failures into declarative lessons and reusable executable tools, enabling subsequent attempts to build on prior experience. On LIBERO-PRO, CaAP achieves 53.9% average zero-shot success, about three times that of the strongest code-based baseline, CaP-Agent0 (18.0%), and 10.3 percentage points above the strongest evaluated vision-language-action baseline. After 15 online adaptation trials per task, validation-based program selection raises the average success rate to 73.1%. This exceeds the 61.7% reported by ASPIRE with Opus 4.6 while using about one-sixth of its rollouts and one-tenth of its cost. Experiments on a real bimanual mobile manipulator further demonstrate the applicability of CaAP to physical robot manipulation.

</details>

---

### [[20_Research/Papers/具身智能/Slow-Feature_Goal_Scoring_for_Planning_and_Steering_Manipulation_Policies_with_World_Models|Slow-Feature Goal Scoring for Planning and Steering Manipulation Policies with World Models]]

![[assets/2611.40497_figure.png|800]]

- **arXiv**: [2611.40497](https://arxiv.org/abs/2611.40497)
- **PDF**: https://arxiv.org/pdf/2611.40497
- **详细分析**: [[20_Research/Papers/具身智能/Slow-Feature_Goal_Scoring_for_Planning_and_Steering_Manipulation_Policies_with_World_Models|Slow-Feature Goal Scoring for Planning and Steering Manipulation Policies with World Models]]
- **作者**: Linh-Co Bui, George Pippos, Feras Dayoub
- **cs 子类**: cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 0.6，世界模型 1，机器人 0.5）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Slow-Feature Goal Scoring for Planning and Steering Manipulation Policies with World Models》归入 世界模型、具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OGBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

End-to-end trained World models (WMs) with isotropic Gaussian regularisation yield latents effective for decoding scene-centric features but not for goal-planning, limiting the effectiveness of latent predictive control (MPC) for robotic manipulation. We show that latent distance is more useful for planning once projected into the slow latent space using a deterministic, label-free function. This post-training projection of latents improves MPC and allows test-time world model steering (WMS) of manipulation policies, which raises success by 7.2 percentage points across 15 policy-task pairs across two end-to-end WMs, improving 14 and degrading none. The same WMS method on raw latents gains 1.3 points and regresses 3 of 15 cells. On an equivalent frozen DINO-WM, WMS loses 6.8 and 8.5 percentage points on raw and slow latents, respectively.

</details>

---

### [[20_Research/Papers/具身智能/FreeAct_Demonstration-Free_Robot_Adaptation_via_Action-Grounded_Generated_Videos|FreeAct: Demonstration-Free Robot Adaptation via Action-Grounded Generated Videos]]

![[assets/2611.40406_figure.png|800]]

- **arXiv**: [2611.40406](https://arxiv.org/abs/2611.40406)
- **PDF**: https://arxiv.org/pdf/2611.40406
- **详细分析**: [[20_Research/Papers/具身智能/FreeAct_Demonstration-Free_Robot_Adaptation_via_Action-Grounded_Generated_Videos|FreeAct: Demonstration-Free Robot Adaptation via Action-Grounded Generated Videos]]
- **作者**: Zhe-Han Mo, Jia-Ning Li, Jiaxi Song, Meng-Hao Guo, Shi-Min Hu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 1.2，大模型 0.4，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《FreeAct: Demonstration-Free Robot Adaptation via Action-Grounded Generated Videos》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Adapting pretrained Vision-Language-Action (VLA) policies to new deployment environments typically requires collecting expert demonstrations in each target domain, which is costly and difficult to scale. In this paper, we present FreeAct, a framework for demonstration-free robot adaptation that converts generated videos into physically grounded supervision. A key challenge is that generated manipulation videos, while visually plausible, often contain embodiment artifacts and kinematic inconsistencies that make direct inverse-dynamics labeling unreliable. FreeAct addresses this challenge by learning a discrete latent action space from large-scale multi-lab robot videos and aligning it with camera-frame end-effector SE(3) motion and gripper-state changes. The resulting latent action tokenizer captures task-relevant motion while reducing reliance on embodiment-specific visual artifacts, enabling generated target-domain videos to be pseudo-labeled with reliable latent action tokens. These tokens are first injected into VLA pretraining and then used, together with source-domain action supervision, to adapt the policy to unseen environments. Empirically, FreeAct improves success from 2% to 57% under target-domain shift using generated videos alone, and further to 74% through self-evolution guided by a multimodal large language model (MLLM) on the policy's own rollouts, without expert demonstrations. Further analysis shows that the learned latent action space forms a kinematically structured and transferable representation, establishing generated videos as a scalable source of supervision for robot manipulation. Code and data are available at this https URL

</details>

---

### [[20_Research/Papers/具身智能/Frontier-as-Token_Structured_Spatial_Reasoning_for_Zero-shot_Object_Navigation|Frontier-as-Token: Structured Spatial Reasoning for Zero-shot Object Navigation]]

![[assets/2611.40343_figure.png|800]]

- **arXiv**: [2611.40343](https://arxiv.org/abs/2611.40343)
- **PDF**: https://arxiv.org/pdf/2611.40343
- **详细分析**: [[20_Research/Papers/具身智能/Frontier-as-Token_Structured_Spatial_Reasoning_for_Zero-shot_Object_Navigation|Frontier-as-Token: Structured Spatial Reasoning for Zero-shot Object Navigation]]
- **作者**: Mulang Shi, Mingyu Ding
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.4（加权：具身智能 1.8，大模型 0.3，机器人 0.3）
- **关联关键词**: Multimodal, Agent, EmbodiedAI

#### 研究背景与动机

《Frontier-as-Token: Structured Spatial Reasoning for Zero-shot Object Navigation》归入 具身智能、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Zero-shot object navigation requires an embodied agent to explore unseen environments and reliably stop upon locating a target category. Recent approaches integrate vision-language models (VLMs) with frontier-based exploration, but remain limited by three structural issues: i) collapsing spatial frontier candidates into scalar scores, ii) relying on brittle single-frame stopping decisions, and iii) employing heuristic recovery strategies that fail to prevent repeated false positives. We propose Frontier-as-Token (FaT), a unified decision framework that reformulates frontier exploration as structured token-level reasoning with probabilistic commitment. Instead of treating frontiers as transient geometric points, FaT assigns persistent identities to frontier tokens and constructs a structured multimodal representation that enables comparative VLM reasoning over spatially grounded candidates. For termination, FaT replaces threshold-based stopping with Bayesian evidence accumulation, integrating detection confidence, geometric consistency, and VLM verification into a sequential belief update. To mitigate cyclic false detections, we further introduce instance-level spatial quarantine, which reshapes the spatial belief landscape and suppresses repeated triggering. Experiments on the HM3D benchmark show that FaT consistently improves both Success Rate and Success weighted by Path Length, while substantially reducing false stops and cyclic deadlocks compared to prior frontier-VLM baselines. By transforming frontier exploration from scalar scoring into structured reasoning with probabilistic commitment, FaT establishes a closed-loop decision paradigm for robust zero-shot object navigation.

</details>

---

### [[20_Research/Papers/强化学习/TRAIL_Expert-Aligned_and_Terrain-Robust_Imitation_Learning_for_Humanoid_Robots|TRAIL: Expert-Aligned and Terrain-Robust Imitation Learning for Humanoid Robots]]

![[assets/2611.40277_figure.png|800]]

- **arXiv**: [2611.40277](https://arxiv.org/abs/2611.40277)
- **PDF**: https://arxiv.org/pdf/2611.40277
- **详细分析**: [[20_Research/Papers/强化学习/TRAIL_Expert-Aligned_and_Terrain-Robust_Imitation_Learning_for_Humanoid_Robots|TRAIL: Expert-Aligned and Terrain-Robust Imitation Learning for Humanoid Robots]]
- **作者**: Lurui Wang, Yilin Chen, Pengjie Xu, Zhaojun Deng
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 2.5（加权：具身智能 1.2，强化学习 0.2，机器人 1.1）
- **关联关键词**: Robotics, RL, Security

#### 研究背景与动机

《TRAIL: Expert-Aligned and Terrain-Robust Imitation Learning for Humanoid Robots》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Imitation learning efficiently reproduces expert behavior. However, embodiment-mismatched demonstrations create a gap between human data and a half-body robot. Human full-body trajectories do not transfer to the robot directly. Many recent methods hard-learn from such mismatched data. They force-fit policies and accept brittle performance. This work takes a different route. This paper proposes an end-to-end framework that bridges embodiment mismatch in imitation learning. The projection stage aligns cross-embodiment kinematics and structure and generates pseudo-expert trajectories. The training stage performs adversarial imitation learning and policy optimization on these trajectories. The procedure integrates resampling to refine data quality. It also applies terrain-parameter randomization to improve robustness and generalization. The method is evaluated in MuJoCo under multi-terrain settings. Results show stable walking, consistent foot placement, and a low fall rate.

</details>

---

### [[20_Research/Papers/具身智能/QuadArm-VLA_Shaping_Vision-Language-Action_Systems_for_General_Quadrupedal_Whole-Body_Loco-Manipulation|QuadArm-VLA: Shaping Vision-Language-Action Systems for General Quadrupedal Whole-Body Loco-Manipulation]]

![[assets/2611.40244_figure.png|800]]

- **arXiv**: [2611.40244](https://arxiv.org/abs/2611.40244)
- **PDF**: https://arxiv.org/pdf/2611.40244
- **详细分析**: [[20_Research/Papers/具身智能/QuadArm-VLA_Shaping_Vision-Language-Action_Systems_for_General_Quadrupedal_Whole-Body_Loco-Manipulation|QuadArm-VLA: Shaping Vision-Language-Action Systems for General Quadrupedal Whole-Body Loco-Manipulation]]
- **作者**: Zhiming Xu, Xu Li, Yi Zou, Lei Zhao, Jiawei He
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.5（加权：具身智能 3，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《QuadArm-VLA: Shaping Vision-Language-Action Systems for General Quadrupedal Whole-Body Loco-Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：QuadArm-VLA, Real-World, URL, WholeBodyVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autonomous quadrupedal loco-manipulation systems remain underexplored. Extending humanoid vision-language-action (VLA) pipelines is not straightforward, as this composite embodiment has no direct kinematic counterpart from which motion references can be retargeted. This raises two open questions: how an arm-body-coordinated whole-body controller should be derived, and how it should be bridged with a VLA policy using an appropriate action representation. Our key insight is that coordination discovery and execution can be separated. We first train a whole-body controller that discovers arm-body coordination and serves as the teleoperation interface, then re-express this coordination in a decoupled controller whose structured interface enables precise execution. We subsequently adapt a pretrained VLA to predict this interface, and the resulting system, QuadArm-VLA, reaches 91% average task progress across five mobile, contact-rich, and constrained manipulation tasks. Real-world demonstrations are available at this https URL . Our results provide practical guidance for acquiring coordinated motion and constructing VLA action interfaces for embodiments without a natural kinematic counterpart, and we will open-source our code to aid future research on relevant systems.

</details>

---

### [[20_Research/Papers/具身智能/Language-Guided_Hierarchical_Locomotion_for_Small-Scale_Bipedal_Robots_From_Reinforcement_Learning_to_Voice-Controlled_Maze_Navigation|Language-Guided Hierarchical Locomotion for Small-Scale Bipedal Robots: From Reinforcement Learning to Voice-Controlled Maze Navigation]]

![[assets/2611.39991_figure.png|800]]

- **arXiv**: [2611.39991](https://arxiv.org/abs/2611.39991)
- **PDF**: https://arxiv.org/pdf/2611.39991
- **详细分析**: [[20_Research/Papers/具身智能/Language-Guided_Hierarchical_Locomotion_for_Small-Scale_Bipedal_Robots_From_Reinforcement_Learning_to_Voice-Controlled_Maze_Navigation|Language-Guided Hierarchical Locomotion for Small-Scale Bipedal Robots: From Reinforcement Learning to Voice-Controlled Maze Navigation]]
- **作者**: Rajmeet Singh, Bater Makhabel
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 机器人, 大模型
- **相关性评分**: 3.1（加权：具身智能 1.5，大模型 0.3，强化学习 0.8，机器人 0.5）
- **关联关键词**: LLM, Robotics, EmbodiedAI

#### 研究背景与动机

《Language-Guided Hierarchical Locomotion for Small-Scale Bipedal Robots: From Reinforcement Learning to Voice-Controlled Maze Navigation》归入 具身智能、强化学习、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This paper presents a hierarchical control framework for language-guided locomotion of a small-scale bipedal robot. We address three interrelated challenges on the MicroDuck platform, a 25 cm, 800 g, 14-DOF biped actuated by Dynamixel XL330 servos with 0.60 Nm stall torque: (1) training stable walking policies under severe torque constraints using Proximal Policy Optimization (PPO) with terrain curriculum and domain randomization in MuJoCo Warp, (2) autonomous maze navigation through a decoupled two-layer architecture combining an RL-trained navigator with the walking policy, and (3) natural language and voice control via a local Large Language Model (LLM) that translates human commands into velocity primitives. The walking policy achieves a mean reward of 6.96 and generalizes to slopes up to 10 degrees. Systematic ablation studies show that removing terrain curriculum degrades reward by 34% and removing domain randomization by 22%. The trained navigation policy achieves 100% maze-solving success rate (7/7 runs, mean 43.3 s). The LLM interface maps diverse natural language commands including voice input to stable bipedal locomotion with 88% parse accuracy and 2.6 s end-to-end latency. We further document the negative result that XL330 servos are insufficient for vertical jumping. All experiments use the Battery Actuator Model (BAM) for high-fidelity servo dynamics. To our knowledge, this is the first demonstration of voice-controlled, LLM-guided hierarchical locomotion on a sub-1 kg bipedal robot.

</details>

---

### [[20_Research/Papers/大模型/HoloMotion-1.5_Training_a_0.4B_MoE_Transformer_for_Humanoid_Motion_Tracking_on_10,000+_Hours_of_Data_within_100_GPU-Hours|HoloMotion-1.5: Training a 0.4B MoE Transformer for Humanoid Motion Tracking on 10,000+ Hours of Data within 100 GPU-Hours]]

![[assets/2611.39976_figure.png|800]]

- **arXiv**: [2611.39976](https://arxiv.org/abs/2611.39976)
- **PDF**: https://arxiv.org/pdf/2611.39976
- **详细分析**: [[20_Research/Papers/大模型/HoloMotion-1.5_Training_a_0.4B_MoE_Transformer_for_Humanoid_Motion_Tracking_on_10,000+_Hours_of_Data_within_100_GPU-Hours|HoloMotion-1.5: Training a 0.4B MoE Transformer for Humanoid Motion Tracking on 10,000+ Hours of Data within 100 GPU-Hours]]
- **作者**: Yucheng Wang, Zhizhong Su
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: cs.RO

#### 研究背景与动机

《HoloMotion-1.5: Training a 0.4B MoE Transformer for Humanoid Motion Tracking on 10,000+ Hours of Data within 100 GPU-Hours》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

HoloMotion-1 demonstrated zero-shot humanoid tracking with a 0.4B-parameter sparse MoE Transformer trained in about 9,200 GPU-hours. HoloMotion-1.5 retains this architecture for real-time control, running one shared generalist expert and just two of 1,024 residual experts per control step. Imagined updates help train MLP trackers, but a large Transformer bank makes dense expert evaluation costly at every imagined step. HoloMotion-1.5 trains the generalist once and freezes it while learning residual specialists in small parallel groups without expert-specific curation or clustering. It then distills and trains a reference-only global router before fitting a residual gate. Compact streaming gives the learner access to more than 10,000 hours of motion under a fixed memory budget. The complete training recipe uses 83 active GPU-hours. Across three public datasets, HoloMotion-1.5 achieves 90.36% success on held-out HumanTracker, highest among compared policies without global pose inputs. Full-motion XY-aligned errors on MotionChallenge are 25.88 mm on LAFAN1 and 17.66 mm on BONES-SEED, 53% and 36% below prior published bests.

</details>

---

### [[20_Research/Papers/具身智能/Lateral_Reciprocal_Collision_Avoidance_A_Probabilistic_Social-Norm-Inspired_Strategy_for_Deadlock-Free_Multi-Robot_Navigation|Lateral Reciprocal Collision Avoidance: A Probabilistic Social-Norm-Inspired Strategy for Deadlock-Free Multi-Robot Navigation]]

![[assets/2611.39744_figure.png|800]]

- **arXiv**: [2611.39744](https://arxiv.org/abs/2611.39744)
- **PDF**: https://arxiv.org/pdf/2611.39744
- **详细分析**: [[20_Research/Papers/具身智能/Lateral_Reciprocal_Collision_Avoidance_A_Probabilistic_Social-Norm-Inspired_Strategy_for_Deadlock-Free_Multi-Robot_Navigation|Lateral Reciprocal Collision Avoidance: A Probabilistic Social-Norm-Inspired Strategy for Deadlock-Free Multi-Robot Navigation]]
- **作者**: Siyi Lu, Sipu Ruan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 1.5，大模型 0.1，机器人 1.1）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Lateral Reciprocal Collision Avoidance: A Probabilistic Social-Norm-Inspired Strategy for Deadlock-Free Multi-Robot Navigation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：SARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Safe and efficient obstacle avoidance in multi-robot navigation is a challenging problem, with deadlock being a key issue due to strict collision-free constraints. This paper proposes a novel Lateral Reciprocal Collision Avoidance (LRCA) strategy based on velocity obstacle theory to mitigate deadlock among multiple robots. Inspired by pedestrian collision avoidance, LRCA incorporates symmetric lateral displacement to resolve deadlock. Unlike Optimal Reciprocal Collision Avoidance (ORCA) algorithm, which computes velocity constraints based on the minimal adjustment across the full velocity obstacle, our proposed method restricts the velocity changes of the agents to one randomly selected side of the relative velocity. This randomized directional selection strategy effectively prevents deadlock while preserving collision avoidance. This approach avoids conflicting velocity changes that could lead to mutual trapping. Theoretical analysis shows how ORCA cause deadlock using quadratic programming, Lagrangian functions, and KKT conditions, and how LRCA effectively prevents this. Extensive simulations across four benchmark multi-robot navigation scenarios show that LRCA outperforms existing algorithms in success rate, time to goal, path length, and computational efficiency.

</details>

---

### [[20_Research/Papers/具身智能/Brick_But_Agile_A_Compact,_Modular_Anthropomorphic_LEGO_Dexterous_Hand_for_Education_and_Research|Brick But Agile: A Compact, Modular Anthropomorphic LEGO Dexterous Hand for Education and Research]]

![[assets/2611.39594_figure.png|800]]

- **arXiv**: [2611.39594](https://arxiv.org/abs/2611.39594)
- **PDF**: https://arxiv.org/pdf/2611.39594
- **详细分析**: [[20_Research/Papers/具身智能/Brick_But_Agile_A_Compact,_Modular_Anthropomorphic_LEGO_Dexterous_Hand_for_Education_and_Research|Brick But Agile: A Compact, Modular Anthropomorphic LEGO Dexterous Hand for Education and Research]]
- **作者**: Renjun Gao, Cheng Li, Yuhang Hu, Xiaolei Ren, Guyue Zhou
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 2.1，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《Brick But Agile: A Compact, Modular Anthropomorphic LEGO Dexterous Hand for Education and Research》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：BRL, URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Dexterous hands enable versatile robotic manipulation, yet custom fabrication can limit access to these platforms. LEGO's readily available parts and reversible connections simplify reproduction and modification. We present Brick But Agile (BBA), the first LEGO dexterous robotic hand: a modular, human-scale five-finger platform assembled from standard LEGO bricks without custom-fabricated parts. Eight active inputs coordinate motion about eighteen joint axes: four for independent non-thumb finger flexion, three for the thumb, and one for human-like finger spreading. Within each non-thumb finger, passive distal coupling and elastic return provide contact adaptation. A user-friendly graphical interface supports manual control, motion sequencing, vision-based teleoperation, and synchronized demonstration capture, facilitating hands-on robotics education. We also provide a MuJoCo simulation model that explicitly represents the tendon-driven transmission. Experiments demonstrate BBA's versatile grasping capabilities: it reproduces all 33 GRASP taxonomy grasp types and scores 10/10 on the Kapandji test. Despite its interlocking-brick construction, BBA produces a mean maximum fingertip force of 3.30 N and supports a 2.35 kg static payload. BBA also enables reliable vision-based teleoperation. Editable assembly models and a shared hardware-simulation command interface make BBA an integrated platform for dexterous-manipulation research and hands-on robotics education. Visit this https URL for details.

</details>

---

### [[20_Research/Papers/具身智能/AWAM-0_Agentic_World_Action_Model_for_Embodied_Intelligence|AWAM-0: Agentic World Action Model for Embodied Intelligence]]

![[assets/2611.39553_figure.png|800]]

- **arXiv**: [2611.39553](https://arxiv.org/abs/2611.39553)
- **PDF**: https://arxiv.org/pdf/2611.39553
- **详细分析**: [[20_Research/Papers/具身智能/AWAM-0_Agentic_World_Action_Model_for_Embodied_Intelligence|AWAM-0: Agentic World Action Model for Embodied Intelligence]]
- **作者**: Ruiqi Song, Baiyong Ding, Shimin Shu, Chenming Zhang, Ruilin Wang, Dujun Nie, Yuanhui Huang, Lei Fan, Yuchen Li, Wenzhao Zheng, Yuhang He, Chen Lv...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《AWAM-0: Agentic World Action Model for Embodied Intelligence》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OpenVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Existing Vision-Language-Action (VLA) models and World Action Models (WAMs) typically rely on end-to-end decision-making architectures without explicit agentic reasoning. Although WAMs provide foresight through future prediction, they lack agentic closed-loop reasoning and remain vulnerable to error accumulation in long-horizon, compositional, and out-of-distribution tasks. To address this limitation, we introduce AWAM, an Agentic World Action Model whose dual-brain architecture comprises an Agentic Reasoning Brain and a World-Action Brain, integrating high-level reasoning, world modeling, and action generation. The Agentic Reasoning Brain reasons over task goals, observations, and retrieved experience to generate and refine structured intents. Conditioned on these intents, the World-Action Brain jointly predicts future world states and executable actions, distilling the predicted physical consequences of these actions into world evidence that is fed back to the Agentic Reasoning Brain. This interaction establishes a unified closed loop in which reasoning and world modeling constrain and refine each other to guide action generation. During training, AWAM generates multiple candidate intents conditioned on the same physical state and evaluates them through simulation rollouts. At inference time, AWAM adopts a single-intent execution strategy and re-deliberates when necessary. Experiments across multiple benchmarks demonstrate AWAM's superior manipulation performance, with strong capabilities in long-horizon execution, compositional generalization, out-of-distribution robustness, and failure recovery.

</details>

---

### [[20_Research/Papers/具身智能/Robo-EMG_A_Teleoperator_EMG_Dataset_for_Learning_Robot_Manipulation_Policies|Robo-EMG: A Teleoperator EMG Dataset for Learning Robot Manipulation Policies]]

![[assets/2611.39508_figure.png|800]]

- **arXiv**: [2611.39508](https://arxiv.org/abs/2611.39508)
- **PDF**: https://arxiv.org/pdf/2611.39508
- **详细分析**: [[20_Research/Papers/具身智能/Robo-EMG_A_Teleoperator_EMG_Dataset_for_Learning_Robot_Manipulation_Policies|Robo-EMG: A Teleoperator EMG Dataset for Learning Robot Manipulation Policies]]
- **作者**: Anupam Pani, Wenbo Li, Jiahao Zhang, Yuxian Li, Huang Jiangzixuan, Agastya Krish Baliga, Yanchao Yang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.6（加权：具身智能 2.1，大模型 0.2，机器人 1.3）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Robo-EMG: A Teleoperator EMG Dataset for Learning Robot Manipulation Policies》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：GazeVLA, OpenVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies learn from robot observations and demonstrated actions, but typically overlook the muscle activity of the human operator during teleoperation. We investigate whether electromyography (EMG) can provide complementary supervision for VLA learning without requiring physiological measurements at inference. We introduce Robo-EMG, a dataset of 5,500 human-teleoperated demonstrations across 35 real-world and simulated manipulation tasks, pairing eight-channel EMG with robot observations and actions. To identify informative relationships between muscle activity and robot behavior, we analyze EMG-action dependence across temporal windows and offsets using a consensus of mutual-information estimators. We then use the aligned EMG windows to construct learned representations through a masked spectrogram autoencoder. An auxiliary prediction head supervises the VLM's multimodal features by predicting these EMG representations alongside the original action-learning objective. Across nine real-world manipulation tasks, EMG supervision improves mean success from 40.9% to 58.9%. We further observe improvements under camera occlusion, across VLA backbones, and in simulated evaluations under clean and perturbed visual conditions. These results demonstrate the potential of human physiological activity as training-only supervision for robotic manipulation.

</details>

---

### [[20_Research/Papers/具身智能/Demo2Skill_Equipping_Robo-Use_Agents_with_Dexterous_Skills_through_Demonstration_and_Simulation|Demo2Skill: Equipping Robo-Use Agents with Dexterous Skills through Demonstration and Simulation]]

![[assets/2611.39453_figure.png|800]]

- **arXiv**: [2611.39453](https://arxiv.org/abs/2611.39453)
- **PDF**: https://arxiv.org/pdf/2611.39453
- **详细分析**: [[20_Research/Papers/具身智能/Demo2Skill_Equipping_Robo-Use_Agents_with_Dexterous_Skills_through_Demonstration_and_Simulation|Demo2Skill: Equipping Robo-Use Agents with Dexterous Skills through Demonstration and Simulation]]
- **作者**: Zijian Xiao, Jinkun Hao, Yibin Liu, Zipeng Ye, Zilin Zhou, Zihan Gao, Yuchen Xie, Ran Yi
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 3.1（加权：具身智能 2.1，大模型 0.5，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Demo2Skill: Equipping Robo-Use Agents with Dexterous Skills through Demonstration and Simulation》归入 具身智能、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World, Real2Sim, Video2World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robo-use agents can accumulate reusable skills, but learning dexterous manipulation from scratch is costly. Egocentric human videos offer interaction priors whose transfer requires interactive scene reconstruction and cross-embodiment motion adaptation. We present Demo2Skill, a Real-to-sim-to-real framework that converts demonstrations into executable trajectories and callable skills. Agentic code-based Real2Sim grounds a parameterized scene in video, then refines its geometry and dynamics through multi-view comparison and MuJoCo tests, retaining verified modeling procedures. Agent-driven dexterous trajectory synthesis organizes operations, transfers hand motion to the robot, and refines contact through simulation while preserving task goals. Dexterous skill acquisition adapts verified programs across varied object geometries and uses successful rollouts for vision-language-action policy training. Experiments show improved reconstruction and task execution, direct physical robot transfer, policy transfer from simulation, and skill reuse by a robo-use agent.

</details>

---

### [[20_Research/Papers/机器人/RoboAgentLab_A_Taxonomy_and_Open_Research_Platform_for_Agentic_Robotics_Across_Acting,_Building,_and_Evolving|RoboAgentLab: A Taxonomy and Open Research Platform for Agentic Robotics Across Acting, Building, and Evolving]]

![[assets/2611.39431_first_page.png|800]]

- **arXiv**: [2611.39431](https://arxiv.org/abs/2611.39431)
- **PDF**: https://arxiv.org/pdf/2611.39431
- **详细分析**: [[20_Research/Papers/机器人/RoboAgentLab_A_Taxonomy_and_Open_Research_Platform_for_Agentic_Robotics_Across_Acting,_Building,_and_Evolving|RoboAgentLab: A Taxonomy and Open Research Platform for Agentic Robotics Across Acting, Building, and Evolving]]
- **作者**: Jingxiang Guo, Jiaqi Bai, Weize Li, Yujie Zang, Haoyuan Deng, Haichao Liu, Puming Jiang, Huang Huang, Peiqi Yu, Zihan Ding, Quanyi Li, Zeyi Li...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.0（加权：具身智能 0.3，大模型 0.2，机器人 1.5）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《RoboAgentLab: A Taxonomy and Open Research Platform for Agentic Robotics Across Acting, Building, and Evolving》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Foundation models are extending the scope of robotic intelligence beyond task execution to the development and improvement of robot code and capabilities. This emerging paradigm, termed agentic robotics, where coding agents write and refine code for robots, calls for a unified account of what agents decide and how their decisions affect robot performance. We introduce a taxonomy organized around three complementary roles: Agent as Actor, which directs robot behavior; Agent as Infrastructure, which constructs resources and directs development workflows; and Agent as Evolver, which revises and retains system changes through feedback. We synthesize the design trade-offs across these roles by examining observation access, action authority, and what execution can reuse. Moving model computation into development changes the balance between online adaptation and preparation cost, while the value of retained programs, memories, and components depends on how they affect later runs. We introduce RoboAgentLab, an open research platform that records robot execution, memory reuse, and feedback-informed software revision. We identify future directions in efficient agentic decision-making, reliable evaluation of retained improvements, and training agents to continue robotics research.

</details>

---

### [[20_Research/Papers/强化学习/Online_World-Model-Boosted_Planning_for_Multi-Agent_Quadruped_Soccer|Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer]]

![[assets/2611.39423_figure.png|800]]

- **arXiv**: [2611.39423](https://arxiv.org/abs/2611.39423)
- **PDF**: https://arxiv.org/pdf/2611.39423
- **详细分析**: [[20_Research/Papers/强化学习/Online_World-Model-Boosted_Planning_for_Multi-Agent_Quadruped_Soccer|Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer]]
- **作者**: Hanzhong Zhong, Dongjie Zhu, Yu Chen, Xiang Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型, 强化学习, 世界模型
- **相关性评分**: 3.8（加权：具身智能 1.5，大模型 0.4，强化学习 0.4，世界模型 0.2，机器人 1.3）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MARL, URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning coordinated behaviors in multi-agent systems remains challenging due to delayed scoring events, strong inter-agent coupling, and large joint action spaces, which make model-free exploration highly sample-inefficient. We study this problem in multi-quadruped robot soccer, which is a representative and commonly-used benchmark. Specifically, each robot selects among pretrained repositioning, dribbling, and kicking skills together with continuous command parameters while competing against mobile opponents through self-play. We propose an online model-based multi-agent reinforcement learning framework in which model predictive control (MPC) method serves as a continually improving training-time teacher for decentralized high-level policies. A skill-level world model is learned online from self-play transitions and used by an MPC to optimize hybrid skill selection and continuous skill parameters. To compensate for the limited planning horizon, a learned centralized value function provides long-term guidance during action evaluation. The resulting MPC decisions are subsequently distilled into decentralized high-level policies for efficient execution. This creates a closed-loop learning process in which evolving policies generate increasingly relevant data for world-model learning, while the improving model provides progressively stronger planning targets for policy optimization. Experiments against model-free Multi-Agent Proximal Policy Optimization (MAPPO) and ablations show that the proposed method improves environment sample efficiency and overall policy performance. The project website is available at this https URL

</details>

---

### [[20_Research/Papers/大模型/A_Multi-Level_Multimodal_Dialogue_System_for_Humanoid_Robots|A Multi-Level Multimodal Dialogue System for Humanoid Robots]]

![[assets/2611.39407_figure.png|800]]

- **arXiv**: [2611.39407](https://arxiv.org/abs/2611.39407)
- **PDF**: https://arxiv.org/pdf/2611.39407
- **详细分析**: [[20_Research/Papers/大模型/A_Multi-Level_Multimodal_Dialogue_System_for_Humanoid_Robots|A Multi-Level Multimodal Dialogue System for Humanoid Robots]]
- **作者**: Yifan Shen, Xiaoyu Mo, Peifeng Wu, Bertram E. Shi
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.2（加权：具身智能 1.5，大模型 0.4，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, Systems

#### 研究背景与动机

《A Multi-Level Multimodal Dialogue System for Humanoid Robots》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid robots are promising embodiments for social tasks, such as informational support. Their human-like appearance enables them to use a variety of cues other than speech, such as gaze, gesture and expression to communicate. Properly coordinating these behaviors is important in ensuring effectiveness and avoiding the uncanny valley. Human behaviors in dialogue interactions can be explained by multi-level states driving behavior updates on different timescales. Coordination across behavior modalities and top-down modulation across levels lead to rich behavior patterns. Most dialogue systems update system behaviors at state transitions of a single level and often suffer a trade-off between responsiveness and task performance. Multi-level architectures update behavior by multiple control loops tracking states at different levels, but they often study different behavior modalities in isolation and follow a fixed turn-taking pattern independent of high-level task context. We propose a dialogue system architecture where three control loops track task, turn and speech level states to drive multimodal behaviors simultaneously. Our architecture enables flexible, task-based turn-taking patterns supported by multimodal cues signaling system states. Experiments on a mock interview task show that, compared to a state-of-the-art baseline, the proposed architecture made the robot more responsive, coordinated more natural turn-taking, and achieved better task outcome, highlighting the functional benefit of multi-level, multimodal behavior control.

</details>

---

### [[20_Research/Papers/强化学习/Intent-Aware_Whole-Body_Coordination_for_Human-Humanoid_Collaborative_Transport|Intent-Aware Whole-Body Coordination for Human-Humanoid Collaborative Transport]]

![[assets/2611.39356_figure.png|800]]

- **arXiv**: [2611.39356](https://arxiv.org/abs/2611.39356)
- **PDF**: https://arxiv.org/pdf/2611.39356
- **详细分析**: [[20_Research/Papers/强化学习/Intent-Aware_Whole-Body_Coordination_for_Human-Humanoid_Collaborative_Transport|Intent-Aware Whole-Body Coordination for Human-Humanoid Collaborative Transport]]
- **作者**: Zhiyuan Song, Dezhi Qin, Zhihai Bi, Jinglan Xu, Kai Chen, Hang Zhao, Jun Ma
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.0（加权：具身智能 1.5，机器人 1.5）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Intent-Aware Whole-Body Coordination for Human-Humanoid Collaborative Transport》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World, URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Human-humanoid collaborative transport combines human guidance with robotic load support to alleviate the physical demands of object transport. However, human partners convey motion intent through interaction forces, which also increase their physical burden and make reliable intent inference with reduced guiding force challenging. Furthermore, the robot must translate the inferred intent into coordinated whole-body motion to achieve object translation and tilting while maintaining balance under varying payloads. To address these limitations, we propose a hierarchical learning framework for human-humanoid collaborative transport. First, we train a privileged teacher with auxiliary intent supervision using a velocity-dependent virtual-impedance model of human guidance. The teacher is then distilled via dataset aggregation into a recurrent student that generates task-level commands from proprioceptive histories alone. Second, to execute these inferred commands, we develop an object-centric whole-body controller that incorporates object-consistent kinematic guidance and load-dependent posture guidance into policy training, enabling grasp-consistent object tilting and balanced whole-body motion across varying payloads. Experimental results demonstrate improved motion tracking and task success across varying payloads, substantially reduced human guiding force during sustained transport, and versatile collaborative transport combining planar motion and object tilting in real-world tasks such as narrow-doorway traversal and container dumping. Our project page is available at: this https URL .

</details>

---

### [[20_Research/Papers/具身智能/ViSiR-Parkour_Visual_Sim-to-Real_Locomotion_for_Scalable_and_Generalizable_Legged_Robot_In-the-Wild_Parkour|ViSiR-Parkour: Visual Sim-to-Real Locomotion for Scalable and Generalizable Legged Robot In-the-Wild Parkour]]

![[assets/2611.39105_first_page.png|800]]

- **arXiv**: [2611.39105](https://arxiv.org/abs/2611.39105)
- **PDF**: https://arxiv.org/pdf/2611.39105
- **详细分析**: [[20_Research/Papers/具身智能/ViSiR-Parkour_Visual_Sim-to-Real_Locomotion_for_Scalable_and_Generalizable_Legged_Robot_In-the-Wild_Parkour|ViSiR-Parkour: Visual Sim-to-Real Locomotion for Scalable and Generalizable Legged Robot In-the-Wild Parkour]]
- **作者**: Haitong Wang, Souren Pashangpour, Matthew Lisondra, Yaseen Rehman, Goldie Nejat
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.8（加权：具身智能 2.7，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《ViSiR-Parkour: Visual Sim-to-Real Locomotion for Scalable and Generalizable Legged Robot In-the-Wild Parkour》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Visual locomotion methods for legged robot parkour face challenges in transferring policies from simulations to real-world environments as well as generalizing to unseen terrain geometries and layouts. In this paper, we introduce Visual Sim-to-Real Parkour (ViSiR-Parkour), a novel architecture for generalizable legged robot parkour in the wild. ViSiR-Parkour trains a single teacher policy with privileged observations on a scaled-up distribution of diverse primitive and combination terrains. A unique progress-aware terrain reallocation (PATR) curriculum learning approach uses traversal success rates to reallocate training robots to terrain types requiring further learning. A visual student policy is then trained using hybrid policy learning with teacher supervision to acquire locomotion skills and task reward optimization to improve terrain traversal beyond imitating teacher actions. Our visual sim-to-real method is the first to apply learning-based stereo matching to legged robot parkour, transforming onboard stereo observations into clean metric depth images consistent with the simulated visual inputs obtained during training. ViSiR-Parkour enables direct policy transfer without depth-noise augmentation or real-world policy fine-tuning. Simulated and real-world experiments demonstrate the performance and generalizability of ViSiR-Parkour across diverse challenging indoor and outdoor terrains. A scalability study shows generalizability to unseen out-of-distribution terrains improves as the number of training terrain types increases. An ablation study validates the main design choices of the architecture. Project page: this https URL .

</details>

---

### [[20_Research/Papers/具身智能/Do_Vision-Language-Action_Foundation_Models_Generalize_to_Mobile_Robot_Navigation|Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation?]]

![[assets/2611.38808_figure.png|800]]

- **arXiv**: [2611.38808](https://arxiv.org/abs/2611.38808)
- **PDF**: https://arxiv.org/pdf/2611.38808
- **详细分析**: [[20_Research/Papers/具身智能/Do_Vision-Language-Action_Foundation_Models_Generalize_to_Mobile_Robot_Navigation|Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation?]]
- **作者**: Sahar Salimpour, Murtaza Hazara
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 4.1（加权：具身智能 3，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation?》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MoManipVLA, OmniVLA, OpenVLA, SmolVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models are emerging as robot foundation policies, yet their generalization beyond manipulation remains insufficiently understood. Mobile robot navigation provides a complementary test because policies must map visual observations, proprioceptive state, and language instructions to closed-loop linear and angular velocity commands under changes in geometry, scene, target semantics, command order, and sensing modality. We introduce a unified benchmark for VLA-based mobile navigation with five task categories: primitive motion control, trajectory extension, compositional navigation, semantic goal grounding, and safety-constrained navigation with modality dropout. The benchmark defines controlled in-distribution (ID) and out-of-distribution (OOD) evaluations over spatial, visual, semantic, procedural, and sensor-modality shifts. We fine-tune and compare GR00T N1.6, pi0.5, OpenVLA-OFT, SmolVLA, and ACT as end-to-end navigation policies, and validate a selected policy on a physical mobile robot. Results show that GR00T achieves the strongest ID performance and the most reliable closed-loop navigation, while pi0.5 is more robust to some procedural command shifts. Across models, visual shifts such as new scenes or camera views are generally less disruptive than semantic target changes, ordered-command changes, and robot-state shifts. Modality dropout in obstacle-navigation experiments indicates different sensing biases: GR00T depends more on proprioceptive state, whereas pi0.5 is more sensitive to visual inputs. These findings show that current VLAs can be adapted to mobile navigation, but robust generalization remains limited by state-action grounding, semantic grounding, procedural composition, and sensor dependence.

</details>

---

### [[20_Research/Papers/具身智能/FMP_Flow-Matching_Motion_Prior_for_Humanoid_Control|FMP: Flow-Matching Motion Prior for Humanoid Control]]

![[assets/2611.38630_figure.png|800]]

- **arXiv**: [2611.38630](https://arxiv.org/abs/2611.38630)
- **PDF**: https://arxiv.org/pdf/2611.38630
- **详细分析**: [[20_Research/Papers/具身智能/FMP_Flow-Matching_Motion_Prior_for_Humanoid_Control|FMP: Flow-Matching Motion Prior for Humanoid Control]]
- **作者**: Jin Cheng, Fatemeh Zargarbashi, Yijiang Huang, Taerim Yoon, Stelian Coros
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《FMP: Flow-Matching Motion Prior for Humanoid Control》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Rewards for a whole-body humanoid skill are often defined by its outcome, but such rewards do not determine the intermediate motion that leads to it. A tennis return, for example, can be rewarded by where the ball lands, leaving the approach, the preparation of the swing, and the follow-through unspecified. Our goal is to use human motion data to provide a motion prior that explicitly guides the policy toward movements that are both natural and appropriate to the task at each moment. We propose Flow-Matching Motion Prior (FMP), a motion prior that guides policy training with an explicit, task-conditioned reference, obtained by projecting the robot's motion onto the data manifold of a pretrained flow-matching model. Unlike in motion tracking, no clip has to be selected or time-aligned, and unlike with adversarial and score-matching priors, the reward has an explicit reference, so it can be inspected, tuned term by term, and restricted to parts of the body. We evaluate FMP on locomotion, stylized locomotion, box carrying, and tennis, both in simulation and on a real Unitree G1 humanoid. In tennis, a single policy trained with the task-conditioned prior learns both forehand and backhand strokes, while neither an unconditional prior nor the task reward alone achieves this. All policies transfer to the robot without fine-tuning and use neither a reference motion nor the prior at deployment.

</details>

---

### [[20_Research/Papers/强化学习/Tiny_Dreamer_Lightweight_World_Models_for_RGB_UAV_Control|Tiny Dreamer: Lightweight World Models for RGB UAV Control]]

![[assets/2611.38471_figure.jpg|800]]

- **arXiv**: [2611.38471](https://arxiv.org/abs/2611.38471)
- **PDF**: https://arxiv.org/pdf/2611.38471
- **详细分析**: [[20_Research/Papers/强化学习/Tiny_Dreamer_Lightweight_World_Models_for_RGB_UAV_Control|Tiny Dreamer: Lightweight World Models for RGB UAV Control]]
- **作者**: Mengzhao Li, Zijing Zhang, Ruixin Wang, Muhan Lyu, Jifeng Hu, Jinwu Gao, Huajun Chen, Yi Chang, Hechang Chen
- **cs 子类**: cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能
- **相关性评分**: 3.0（加权：具身智能 0.3，世界模型 1.6，机器人 1.1）
- **关联关键词**: RL, WorldModel, Systems

#### 研究背景与动机

《Tiny Dreamer: Lightweight World Models for RGB UAV Control》归入 世界模型、机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DRNet, EfficientNet, GQA, PEARL, PlaNet, SkipNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-based UAV control requires temporal reasoning within limited onboard computing budgets, while actuator mismatch complicates the prediction of action outcomes. We present Tiny Dreamer, a lightweight world-model framework designed to reduce online computation and improve policy learning under actuator variation. A Dynamic Routing Network (DRNet) adaptively activates directional, local, and spectral branches with low-rank channel mixing, while a causal Transformer summarizes RGB and command history. Actuator-Conditioned Imagination (ACI) conditions a few-step latent generator on thrust gain, response lag, and command delay, keeping the actuator domain fixed throughout each imagined rollout. We use imagined rollouts from the world model to train the actor and critic. During flight, the visual encoder and causal Transformer process RGB and command history, and the actor issues commands to the low-level flight controller, which stabilizes the UAV. Experiments show that routing reduces active computation and inference latency while retaining competitive control performance. Actuator conditioning improves long-horizon prediction and reduces tracking error under the evaluated shifts, with zero-shot trajectory tracking demonstrated on a physical UAV. Dynamic routing reduces active computation by 32.1% and P95 inference latency by 13.9% relative to all-branch execution, and scheduled ACI reduces zero-shot tracking RMSE on the P450 by 17.0% relative to unconditioned actuator randomization.

</details>

---

### [[20_Research/Papers/具身智能/AnSER_Learning_Ankle_and_Stepping_Exploitation_for_Robust_Humanoid_Control_based_on_Reduced-Order_Representations|AnSER: Learning Ankle and Stepping Exploitation for Robust Humanoid Control based on Reduced-Order Representations]]

![[assets/2611.38331_figure.png|800]]

- **arXiv**: [2611.38331](https://arxiv.org/abs/2611.38331)
- **PDF**: https://arxiv.org/pdf/2611.38331
- **详细分析**: [[20_Research/Papers/具身智能/AnSER_Learning_Ankle_and_Stepping_Exploitation_for_Robust_Humanoid_Control_based_on_Reduced-Order_Representations|AnSER: Learning Ankle and Stepping Exploitation for Robust Humanoid Control based on Reduced-Order Representations]]
- **作者**: Yashuai Yan, Tobias Egle, Christian Ott, Dongheui Lee
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 2.8（加权：具身智能 1.5，强化学习 0.2，机器人 1.1）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《AnSER: Learning Ankle and Stepping Exploitation for Robust Humanoid Control based on Reduced-Order Representations》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：IsaacGym, IsaacSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This paper presents AnSER, an end-to-end reinforcement learning (RL) framework for robust bipedal locomotion that unifies footstep planning and whole-body control within a single policy. The policy jointly predicts stepping parameters, including foot placement and timing, together with leg-joint target positions. These stepping parameters are used to generate the desired foot and Divergent Component of Motion (DCM) trajectories, while a joint-level PD controller tracks the resulting motions, yielding a unified locomotion pipeline. To guide policy learning, we use the Ankle Recovery Condition (ARC), an analytical criterion derived from DCM and Center of Pressure (CoP) dynamics that identifies disturbances recoverable through CoP modulation. ARC encourages the policy to exploit ground reaction forces (GRFs) for balancing control whenever possible and to adapt foot placement and timing only when stepping becomes necessary. In addition, AnSER optimizes the footstep planning by incorporating DCM endpoints into the reward shaping, promoting rapid recovery and convergence to the desired motion. Furthermore, AnSER uses the reduced-order representations as the robot state, comprising the robot's legs and center of mass (CoM) quantities. By regulating the robot's CoM solely through leg joints, AnSER naturally permits arbitrary upper-body motions without requiring task-specific training. Extensive simulation and hardware experiments demonstrate that AnSER achieves natural and robust locomotion by exploiting GRFs to reduce unnecessary stepping, while outperforming both purely model-based and end-to-end learning baselines under challenging disturbances.

</details>

---

### [[20_Research/Papers/具身智能/RT$^2$C_Closing_the_Tactile_Feedback_Loop_in_Real-Time_Chunking_for_Dexterous_Manipulation|RT$^2$C: Closing the Tactile Feedback Loop in Real-Time Chunking for Dexterous Manipulation]]

![[assets/2611.38170_figure.png|800]]

- **arXiv**: [2611.38170](https://arxiv.org/abs/2611.38170)
- **PDF**: https://arxiv.org/pdf/2611.38170
- **详细分析**: [[20_Research/Papers/具身智能/RT$^2$C_Closing_the_Tactile_Feedback_Loop_in_Real-Time_Chunking_for_Dexterous_Manipulation|RT$^2$C: Closing the Tactile Feedback Loop in Real-Time Chunking for Dexterous Manipulation]]
- **作者**: Xingyu Ji, Tutian Tang, Wanli Xing, Wensi Huang, Cewu Lu, Kaifeng Zhang, Qiaojun Yu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.4（加权：具身智能 2.1，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《RT$^2$C: Closing the Tactile Feedback Loop in Real-Time Chunking for Dexterous Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AT-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Dexterous manipulation demands rapid, continuous adaptation to changing contact forces, yet current vision-language-action (VLA) models with chunked execution struggle to respond to tactile feedback within an action chunk. When per-step tactile refinement is introduced into asynchronous real-time chunking (RTC), the executed actions can diverge from the fixed action prefix used to condition an incoming plan, risking discontinuities at chunk boundaries. We present RT$^2$C, which equips a frozen backbone with a lightweight Reflexive Tactile Module (RTM) to close the tactile feedback loop within and across action chunks. The backbone asynchronously produces clean action plans. Then the RTM lightly re-noises each plan and, at every control step, denoises a sliding window of upcoming actions conditioned on cached visual-language features and the latest tactile and proprioceptive feedback. When a new plan arrives, the Feedback Replay mechanism makes sure the incoming chunk inherits the tactile corrections it missed during backbone inference and takes over seamlessly. Evaluation on ten real-world bimanual dexterous tasks proves that RT$^2$C achieves notable gains on contact-sensitive manipulation. Ablations confirm the value of fresh tactile feedback and Feedback Replay, and the compatibility with other backbones.

</details>

---

### [[20_Research/Papers/具身智能/Shared-Policy_Dual-Humanoid_Object_Carrying_via_an_End-to-End_Whole-Body_Control_Pipeline|Shared-Policy Dual-Humanoid Object Carrying via an End-to-End Whole-Body Control Pipeline]]

![[assets/2611.37971_figure.png|800]]

- **arXiv**: [2611.37971](https://arxiv.org/abs/2611.37971)
- **PDF**: https://arxiv.org/pdf/2611.37971
- **详细分析**: [[20_Research/Papers/具身智能/Shared-Policy_Dual-Humanoid_Object_Carrying_via_an_End-to-End_Whole-Body_Control_Pipeline|Shared-Policy Dual-Humanoid Object Carrying via an End-to-End Whole-Body Control Pipeline]]
- **作者**: Jie Wu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Shared-Policy Dual-Humanoid Object Carrying via an End-to-End Whole-Body Control Pipeline》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoids that manipulate objects in human environments must coordinate locomotion, posture, arm motion and contact; when two humanoids carry one object, their motions are additionally coupled through the object. We present an end-to-end pipeline that turns human-object and human-object-human motion capture into whole-body tracking policies for the 29-DoF Unitree G1, trained with PPO in Isaac Sim: source motions are converted to a common convention, retargeted with an interaction-preserving retargeter, turned into object assets and references, and tracked by policies in which the object is simulated dynamically. We validate the single-humanoid path on eight OMOMO objects and extend it to two-person carrying from CORE4D with one shared 29-DoF policy: the actor is evaluated once per robot, both actions are executed in the same scene, each robot contributes its own on-policy sample, and coordination emerges from the synchronized references and the physical object. A synchronized dual-person retargeting procedure keeps a common floor, scale and object trajectory. Three object classes with different contact geometry (box, bucket and chair) are learned with one common tracking reward plus a few demonstration-gated, class-conditional terms (hand-object proximity, a wider contact gate, a feet-footprint penalty) and scene-level termination rules. We report training curves, tracking statistics and a diagnosed case study of the chair, including the alternatives that were discarded.

</details>

---
