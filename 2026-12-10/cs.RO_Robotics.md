# cs.RO | Robotics | 2026-12-10

#arxiv #ComputerScience

**论文数**: 32

### [[20_Research/Papers/机器人/RobotArena$_infty$_360_Open-World_Robot_Evaluation_with_Simulation-Native_Agentic_Scoring|RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring]]

![[assets/2612.15479_figure.png|800]]

- **arXiv**: [2612.15479](https://arxiv.org/abs/2612.15479)
- **PDF**: https://arxiv.org/pdf/2612.15479
- **详细分析**: [[20_Research/Papers/机器人/RobotArena$_infty$_360_Open-World_Robot_Evaluation_with_Simulation-Native_Agentic_Scoring|RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring]]
- **作者**: Pang-Chi Lo, Kashu Yamazaki, Yash Jangir, Brian Yang, Yidi Zhang, Katerina Fragkiadaki
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.3，大模型 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AutoEval, Open-World, RLBench, Re3Sim, Real-to-Sim, Real2Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Evaluating robot policies at scale remains a fundamental bottleneck: real-world testing is costly and difficult to reproduce, while simulation benchmarks require substantial environment engineering and manually designed task evaluators. We introduce RobotArena$\infty$ 360, a framework for scalable, simulation-native evaluation of robot policies. Given a single image of a real manipulation environment, RobotArena$\infty$ 360 constructs a fully 3D interactive digital twin by combining generative Gaussian reconstruction with metric alignment and collision-aware geometry, supporting arbitrary camera viewpoints including wrist cameras and exposing privileged physical state for evaluation. RobotArena$\infty$ 360 further introduces agentic scoring: rather than using foundation models to evaluate rollout videos directly, we harness a coding agent to translate natural-language tasks into deterministic programs over simulator state. These programs decompose tasks into interpretable physical milestones and measure both binary success and continuous progress without model inference at evaluation time. We instantiate 20 environments from DROID and benchmark six state-of-the-art policies spanning diverse architectures. Our experiments uncover substantial performance differences obscured by binary success alone and show that agent-generated evaluators align more closely with human judgment than VLM-based scoring does. We also pinpoint key sources of simulation-evaluation mismatch, including shadows, controller dynamics, and inference latency. Together, RobotArena$\infty$ 360 turns existing robot datasets into programmable evaluation platforms even under limited camera views or lack of complete environment or object scans, while substantially reducing human effort and cost.

</details>

---

### [[20_Research/Papers/机器人/The_Learning_Self-Tuning_Regulator_Revived_and_Extended_for_Robot_Tasks_That_Repeat_but_Not_Exactly|The Learning Self-Tuning Regulator Revived and Extended for Robot Tasks That Repeat but Not Exactly]]

![[assets/2612.15397_figure.png|800]]

- **arXiv**: [2612.15397](https://arxiv.org/abs/2612.15397)
- **PDF**: https://arxiv.org/pdf/2612.15397
- **详细分析**: [[20_Research/Papers/机器人/The_Learning_Self-Tuning_Regulator_Revived_and_Extended_for_Robot_Tasks_That_Repeat_but_Not_Exactly|The Learning Self-Tuning Regulator Revived and Extended for Robot Tasks That Repeat but Not Exactly]]
- **作者**: Homayoon Beigi
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《The Learning Self-Tuning Regulator Revived and Extended for Robot Tasks That Repeat but Not Exactly》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：Self-Set。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots repeat their tasks, but rarely identically. The Learning Self-Tuning Regulator (LSTR) of Li, Beigi, et al. (1990, 1993) learns a local model of the robot at every sampling instant across the repetitions. It was tested then on a piezoelectric actuator, when computers allowed only limited simulation. This paper revives it, with simulations at scale and bounds. It introduces the Extended LSTR (ELSTR), which also learns along the sampling instants, fusing the two priors by covariance intersection, and its hybrid start, the H-ELSTR. Every regulator sets its own gain. Qualitative bounds, under assumed bounded signals, show that beyond the first samples of a trip the information of the ELSTR stays bounded below if each trip excites its regressor. With exact data, the information of the LSTR decays in the directions that a converging identical task stops exciting. The simulations cover six-link chains and three robots with unmodeled friction, under small variations of one motion, task families, payloads, and drifting friction. Specified before the runs, the LSTR and the ELSTR tracked significantly better than the strongest classical iterative learning control (ILC) in 45 and 44 of 48 conditions (46 and 48 at 240 repetitions). Of the three regulators, the LSTR was the most accurate in 33 (38 at 240). Against the baseline hardest for it to beat, a self-tuning regulator that keeps its model and learns a reference offset, the ELSTR was better in 24, worse in 17, and level in 7. While the plant or the task changed, the ELSTR's error over the first 20 repetitions and its worst repetition were significantly lower than the LSTR's in 33 and 31 of 38 conditions. At a payload step on the one robot where the LSTR exhibited a burst, the ELSTR and the H-ELSTR did not. At convergence the LSTR ended significantly lower in 22 of the 48 conditions, the ELSTR in 6.

</details>

---

### [[20_Research/Papers/具身智能/Efficient_Real-World_RL_Post-Training_in_OOD_Environments|Efficient Real-World RL Post-Training in OOD Environments]]

![[assets/2612.15351_figure.png|800]]

- **arXiv**: [2612.15351](https://arxiv.org/abs/2612.15351)
- **PDF**: https://arxiv.org/pdf/2612.15351
- **详细分析**: [[20_Research/Papers/具身智能/Efficient_Real-World_RL_Post-Training_in_OOD_Environments|Efficient Real-World RL Post-Training in OOD Environments]]
- **作者**: Fan Yang, Ziqian Wang, Jialan Wu, Dmitry Berenson
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 2.0（加权：具身智能 0.9，强化学习 0.4，世界模型 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Efficient Real-World RL Post-Training in OOD Environments》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：HIL-SERL, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Pretrained robot policies, such as Vision-Language-Action (VLA) models, can fail after supervised fine-tuning (SFT) when the task setup changes, especially on contact-rich tasks. Real-world reinforcement learning (RL) is widely used to adapt such policies, but when the SFT policy rarely succeeds in the target environment, existing real-world RL methods become inefficient and can fail to improve the policy. We study real-world RL in such out-of-distribution (OOD) target environments. Unlike most real-world RL methods, we collect no additional demonstrations in the OOD target environment, and instead reuse the demonstrations already collected for SFT. Our key insight is that the dynamics and the task progress captured by the demonstrations transfer to the OOD target environment even when the demonstrated actions do not. We propose DEPO, Dynamics-guided Exploration and Policy Optimization, which pretrains a dynamics model and a value function from the demonstrations, and uses both models to steer the exploration of the policy and to provide model-based gradients for optimizing flow-matching policies. On two contact-rich real-world tasks where the SFT policy has a near-zero success rate, DEPO reaches a success rate of 96.7% within 75 minutes of wall-clock training time and 73.3% within 54 minutes, while the strongest baseline reaches 56.7% and 13.3% with the same number of training episodes. Project page: https://um-arm-lab.github.io/DEPO/

</details>

---

### [[20_Research/Papers/具身智能/Soft_Aerial_Grasping_with_GP-Corrected_Constant-Curvature_Whole_Body_Planning|Soft Aerial Grasping with GP-Corrected Constant-Curvature Whole Body Planning]]

![[assets/2612.15255_figure.png|800]]

- **arXiv**: [2612.15255](https://arxiv.org/abs/2612.15255)
- **PDF**: https://arxiv.org/pdf/2612.15255
- **详细分析**: [[20_Research/Papers/具身智能/Soft_Aerial_Grasping_with_GP-Corrected_Constant-Curvature_Whole_Body_Planning|Soft Aerial Grasping with GP-Corrected Constant-Curvature Whole Body Planning]]
- **作者**: Aabhash Bhandari, Jason Wakim Richards, Miguel Fernandez-Cortizas, Holger Voos
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.2（加权：具身智能 1.5，机器人 0.7）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Soft Aerial Grasping with GP-Corrected Constant-Curvature Whole Body Planning》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Soft continuum arms offer inherent compliance, making them well suited for manipulation tasks where tolerance to positioning errors is essential. However, their integration with aerial platforms introduces significant control and planning challenges due to collision constraints, coupled UAV-arm motion, and inaccuracies in modelling soft arm deformations. This paper presents a hierarchical planning and control framework for a whole-body system comprising a soft continuum arm mounted on a fully actuated UAV, designed for grasping tasks. The proposed method combines constrained Inverse Kinematics (IK) for terminal configuration selection, RRT* for global collision-free path planning, and Nonlinear Model Predictive Control (NMPC) for real-time trajectory generation, complemented by a Gaussian Process (GP)-based correction to improve end-effector prediction accuracy. Extensive software-in-the-loop (SITL) experiments across two scenarios demonstrate the framework's ability to plan and execute grasping missions while satisfying system's physical and collision constraints. The GP correction reduced arm-model error by 60% on a bench and approximately one-third during flight, improving the grasp success from 20% to 80% in the cluttered obstacle scenario.

</details>

---

### [[20_Research/Papers/具身智能/LoNG_Learning_Unified_Humanoid_Locomotion,_Navigation,_and_Gaze|LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze]]

![[assets/2612.15247_first_page.png|800]]

- **arXiv**: [2612.15247](https://arxiv.org/abs/2612.15247)
- **PDF**: https://arxiv.org/pdf/2612.15247
- **详细分析**: [[20_Research/Papers/具身智能/LoNG_Learning_Unified_Humanoid_Locomotion,_Navigation,_and_Gaze|LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze]]
- **作者**: Fan Yang, David Hoeller, Mitja Alge, Dylan Vogel, Julian Nubert, Nikita Rudin, Cesar Cadena, Marco Hutter
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 4.0（加权：具身智能 2.7，机器人 1.3）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid navigation on rough terrain often uses perception, planning, and locomotion modules with fixed interfaces, or multi-stage teacher-student training. We present LoNG, which learns locomotion, navigation, and gaze in one policy and one training stage, without human motion references, a teacher policy, or pretrained modules. Learning them at once is hard: decisions range from subsecond balance corrections to route choices rewarded seconds later, and no label says where to look. LoNG separates these time scales in the objective: a dense stability channel and a sparse navigation channel each have their own critic and horizon. Navigation is learned from a goal reward that prescribes no path. Gaze is part of the action, guided by a self-supervised hindsight prior that rewards the head for having looked where the robot walked next. Each depth frame is reprojected into a robot-centric height grid that stays aligned as the head moves. In simulation, LoNG reaches 80.9% of goals on terrain with obstacles and mazes, against at most 20.2% with the same reward at a shared horizon. On the robot, one policy walks over stairs, detours around obstacles, and reaches goals beyond 20 m.

</details>

---

### [[20_Research/Papers/世界模型/RoboExam_A_Shared-Task_Benchmark_for_Robotic_Components_and_Systems|RoboExam: A Shared-Task Benchmark for Robotic Components and Systems]]

![[assets/2612.15228_figure.png|800]]

- **arXiv**: [2612.15228](https://arxiv.org/abs/2612.15228)
- **PDF**: https://arxiv.org/pdf/2612.15228
- **详细分析**: [[20_Research/Papers/世界模型/RoboExam_A_Shared-Task_Benchmark_for_Robotic_Components_and_Systems|RoboExam: A Shared-Task Benchmark for Robotic Components and Systems]]
- **作者**: Weimin Ouyang, Jixian Wu, Ziyi Wang, Yi Zhang, Xiaobao Wei, Hao Jiang, Bohua Zhang, Yichen Guo, Sixiang Chen, Zhimo Song, Shilong Zou, Haoran Li...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能, 世界模型
- **相关性评分**: 2.1（加权：具身智能 0.3，大模型 0.3，世界模型 0.2，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《RoboExam: A Shared-Task Benchmark for Robotic Components and Systems》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：CheckVLA, EmbodiedBench, IRASim, OpenEQA, VBench, VLABench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic agents increasingly integrate vision-language reasoning, action-outcome prediction, and robot control into interactive control loops. However, vision-language models (VLMs), action-conditioned world models (ACWMs), and robot policies are typically evaluated on separate benchmarks with different tasks and conditions. This makes it difficult to compare their task-specific strengths and trace how component outputs inform execution. We therefore introduce RoboExam, a benchmark and evaluation toolkit with three simulation tracks for VLM agents, ACWMs, and robot policies. The tracks share manipulation tasks and evaluation conditions while retaining track-specific inputs and metrics. RoboExam comprises 24 manipulation tasks on a dual-arm platform, 2,400 training demonstrations, and 600 shared simulation evaluation cases under five conditions: in-distribution, visual, semantic, and behavioral variation, and failure recovery. A fourth track evaluates real-robot deployment. To study how forecasts are used within a system, we build a hybrid agent combining VLM reasoning, robotic skill execution, and an optional ACWM forecasting tool. Across tracks, VLM agents and robot policies excel on different tasks, and visual variation is the condition that most affects policies, ACWMs, and the hybrid agent. Decision replay shows that even with ground-truth futures, the agent rarely attains the local goal after a failed plan, even at states where an executable repair is known to exist.

</details>

---

### [[20_Research/Papers/具身智能/Atom-0.5_Continual_Pretraining_of_World_Action_Models_from_Human_Egocentric_and_Robot_Data|Atom-0.5: Continual Pretraining of World Action Models from Human Egocentric and Robot Data]]

![[assets/2612.15177_figure.png|800]]

- **arXiv**: [2612.15177](https://arxiv.org/abs/2612.15177)
- **PDF**: https://arxiv.org/pdf/2612.15177
- **详细分析**: [[20_Research/Papers/具身智能/Atom-0.5_Continual_Pretraining_of_World_Action_Models_from_Human_Egocentric_and_Robot_Data|Atom-0.5: Continual Pretraining of World Action Models from Human Egocentric and Robot Data]]
- **作者**: Xiaoquan Sun, Dongchen Zheng, Junyang Zheng, Xinyu Tong, Can Chen, Jiayu Chen
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.9（加权：具身智能 0.6，机器人 1.3）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《Atom-0.5: Continual Pretraining of World Action Models from Human Egocentric and Robot Data》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：AgiBotWorld, MemoryVLA, Open-World, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World action models jointly learn visual dynamics and robot actions, providing a foundation for robotic manipulation. As human and robot datasets expand, incorporating new interaction experience requires addressing differences in data quality and supervision. We present Atom-0.5, a world action model developed through two stages of continual pretraining on human and robot data. Our Atom-Cur pipeline screens visual quality, motion consistency across modalities, and videoand instruction alignment. The two stages use approximately 6,100 hours of data in total from 14 datasets spanning human egocentric videos, real robot data, and simulation data, with historical data accounting for 15% of the duration in each stage. Video and action experts interact through joint attention and learn visual dynamics and continuous control using flow matching. For tasks where current observations do not reveal completed interactions, we introduce a Memory Module that stores subtask descriptions paired with key observations, allowing the planner to predict the current subtask using interaction history. An auxiliary Progress Head estimates normalized demonstration progress and provides progress supervision to the history representation shared with the actionbranch. Temporal rewind augmentation assigns decreasing progress targets to reversed segments to reduce reliance on sequence position for progress prediction.Evaluations on four simulation benchmarks and real robotic platforms demonstrate strong performance across diverse manipulation tasks.

</details>

---

### [[20_Research/Papers/具身智能/RoboLive_Real-Time_Robot_Manipulation_with_Vision_Language_Models_through_Latent_Grounding|RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding]]

![[assets/2612.15093_figure.png|800]]

- **arXiv**: [2612.15093](https://arxiv.org/abs/2612.15093)
- **PDF**: https://arxiv.org/pdf/2612.15093
- **详细分析**: [[20_Research/Papers/具身智能/RoboLive_Real-Time_Robot_Manipulation_with_Vision_Language_Models_through_Latent_Grounding|RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding]]
- **作者**: Bingxuan Li, Yizhuo Wu, Siqi Song, Rui Yang, Tong Zhang, Huan Zhang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.9（加权：具身智能 1.5，大模型 0.3，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AgenticRoboRL, DynamicVLA, OpenVLA, SmolVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

General-purpose vision-language models (VLMs) enable robots to follow novel instructions without task-specific policy training, yet existing VLM-based agentic robots frameworks or robot use agents are too slow for dynamic environments, because they pause to generate code or invoke tools. Motivated by the hypothesis that the frozen VLM's internal attention already encodes rich spatial and action information, we present Latent2Target, a control interface that reads continuous action targets directly from VLM latents. The lightweight probe extracts these targets from attention maps after the prefill, requiring neither token decoding nor external perception models. The trained probe with Latent2Target localizes targets more accurately than decoded bounding boxes, decoded points, and VLM-assisted SAM~3, while running 17 times faster than decoded boxes. Built around Latent2Target, we develop RoboLive to leverage the VLM to compose compact motion blocks into task-specific plans, executed by a multi-rate harness that decouples event-driven composition, continuous latent grounding, and 20\,Hz control. On LIBERO-PRO evaluated without pausing the simulator, \SystemName{} succeeds 6 times faster than the strongest robot use agent baseline, and achieves the highest success rate at every time budget. On a real-time benchmark for grasping moving objects, RoboLive succeeds where all baselines fail, and it transfers zero-shot to a real robot without retraining.

</details>

---

### [[20_Research/Papers/机器人/SoRoLily_Coupling_Strain-based_Models_with_Unsteady_Flow_for_Soft_Robot_Simulation|SoRoLily: Coupling Strain-based Models with Unsteady Flow for Soft Robot Simulation]]

![[assets/2612.14937_first_page.png|800]]

- **arXiv**: [2612.14937](https://arxiv.org/abs/2612.14937)
- **PDF**: https://arxiv.org/pdf/2612.14937
- **详细分析**: [[20_Research/Papers/机器人/SoRoLily_Coupling_Strain-based_Models_with_Unsteady_Flow_for_Soft_Robot_Simulation|SoRoLily: Coupling Strain-based Models with Unsteady Flow for Soft Robot Simulation]]
- **作者**: Mohammed Tarnini, Mrunal Kanti Mishra, Tobias Cook, Francesco Giorgio-Serchi, Imran Afgan, Federico Renda
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics, ComputerVision, Systems

#### 研究背景与动机

《SoRoLily: Coupling Strain-based Models with Unsteady Flow for Soft Robot Simulation》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Predicting underwater soft robot behavior requires capturing how actuation, structural compliance, and unsteady flow jointly determine deformation and hydrodynamic loading. We present SoRoLily, a two-way fluid--structure interaction framework coupling strain-based structural dynamics with WaterLily for soft robot simulation in 2D and 3D. Structural deformation is described by a finite strain basis, whose size can be selected independently of the surface sampling used for fluid coupling. A virtual boundary formulation transfers motion and interaction forces between the moving surface and the fixed Eulerian grid, with distributed loads mapped consistently into the structural coordinates. The framework is assessed through passive-deformation and free-swimming benchmarks. In the Turek--Hron FSI2 benchmark, both horizontal and vertical tip-oscillation amplitudes are reproduced with relative errors below 2.3%. Simulations of a rotating flexible flagellum reveal that structural compliance can reverse the direction of axial thrust, with intermediate stiffness producing the largest positive thrust at higher rotational speeds. Experimental comparisons show that the model captures the flagellum's overall three-dimensional deformation, with local differences along the flexible body. A final demonstration on a branched three-flagella robot combines rigid components, multiple deformable links, prescribed rotary actuation, and load-driven translation in a 47-coordinate structural model. At 60 rpm, the predicted mean swimming speed is approximately 13.0 body lengths per minute, in agreement with the reported experimental speed. SoRoLily provides a computational foundation for investigating the coupled dynamics of soft robots and surrounding flows and opens a path towards the design and shape optimization of underwater soft robotic systems.

</details>

---

### [[20_Research/Papers/具身智能/SpecRUA_Speculative_Robot-Use_Agents|SpecRUA: Speculative Robot-Use Agents]]

![[assets/2612.14929_first_page.png|800]]

- **arXiv**: [2612.14929](https://arxiv.org/abs/2612.14929)
- **PDF**: https://arxiv.org/pdf/2612.14929
- **详细分析**: [[20_Research/Papers/具身智能/SpecRUA_Speculative_Robot-Use_Agents|SpecRUA: Speculative Robot-Use Agents]]
- **作者**: Yu-Yang Qian, Xinghao Xie, Yuanbo Yang, Lanxiang Hu, Shaoxiong Duan, Hao Zhang, Peng Zhao
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.9（加权：具身智能 0.9，大模型 0.7，机器人 1.3）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《SpecRUA: Speculative Robot-Use Agents》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot-use agents (RUAs) have emerged as a promising paradigm for robotic manipulation, where a large language model (LLM) operates a robot through a multi-turn loop of reasoning, tool calls, and actions. However, a critical issue of RUAs is the high end-to-end latency, since each action requires multiple rounds of reasoning and tool calls. Speculation is a natural way to reduce such latency and improve efficiency, but it is challenging to extend existing speculation from digital agents to the physical world, where actions are irreversible, slow, and state-changing. In this work, we propose SpecRUA (Speculative Robot-Use Agents), a parallel speculation framework tailored to physical embodied agents. SpecRUA uses a fast local drafter to overlap speculative work with both LLM reasoning and robot execution. Specifically, we view an RUA episode as a sequence of stages separated by actions, and introduce two components: (i) read-only speculation, which, within a stage, predicts the tool calls needed by the LLM and executes them in parallel with its reasoning, thereby reducing the query rounds of the LLM; and (ii) action speculation, which, between stages, prepares the follow-up tool calls during robot execution, and completes them on the actual new observation. Experiments on LIBERO-Pro and RoboTwin demonstrate that SpecRUA reduces the end-to-end latency by up to 19.0% and the output tokens of the LLM by up to 20.3%, with comparable task success rates.

</details>

---

### [[20_Research/Papers/机器人/Tube_Certified_Motion_Planning_with_Bounded_Disturbances_via_Graphs_of_Convex_Sets|Tube Certified Motion Planning with Bounded Disturbances via Graphs of Convex Sets]]

![[assets/2612.14810_first_page.png|800]]

- **arXiv**: [2612.14810](https://arxiv.org/abs/2612.14810)
- **PDF**: https://arxiv.org/pdf/2612.14810
- **详细分析**: [[20_Research/Papers/机器人/Tube_Certified_Motion_Planning_with_Bounded_Disturbances_via_Graphs_of_Convex_Sets|Tube Certified Motion Planning with Bounded Disturbances via Graphs of Convex Sets]]
- **作者**: Zhiheng Lai, Yu Chen, Xiao Yu, Xiang Yin
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Agent

#### 研究背景与动机

《Tube Certified Motion Planning with Bounded Disturbances via Graphs of Convex Sets》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We study the robust motion planning problem under bounded disturbances with limits on states and actuator inputs. We formulate planning as a shortest-path problem over a graph of convex sets to combine efficient route search with robust trajectory optimization. We bound tracking errors using a time-varying polyhedral error tube. Given a feedback controller, the planner jointly optimizes the reference state trajectory, feedforward input, and offsets defining this tube. Using region-specific disturbance bounds, we express tube propagation and robust collision avoidance conditions as convex constraints on Bézier control points. The formulation covers linear systems and nonlinear systems whose nominal dynamics admit exact feedback linearization. Under the stated assumptions, a feasible solution of the mixed-integer formulation certifies collision-free closed-loop execution within state and actuator limits for every admissible disturbance. We evaluate the method on planar benchmarks and in quadrotor and UR3 simulations. The results show efficient planning and safe execution on long-horizon tasks in cluttered environments.

</details>

---

### [[20_Research/Papers/具身智能/FlashVLA_Wiener-Gated_Asynchronous_Event-VLA_for_High-Speed,_Extreme_Low-Light,_and_3D_Dynamic_Manipulation|FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation]]

![[assets/2612.14717_figure.png|800]]

- **arXiv**: [2612.14717](https://arxiv.org/abs/2612.14717)
- **PDF**: https://arxiv.org/pdf/2612.14717
- **详细分析**: [[20_Research/Papers/具身智能/FlashVLA_Wiener-Gated_Asynchronous_Event-VLA_for_High-Speed,_Extreme_Low-Light,_and_3D_Dynamic_Manipulation|FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation]]
- **作者**: Zizhe Wang, Yi Huang, Jia Deng, Jianing Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 2.1，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：ConvNet, DynamicVLA, E-VLA, Event-VLA, FlashVLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models built on 10-30 Hz RGB cameras suffer severe motion blur, sensing-and-inference lag, and low-light signal-to-noise ratio (SNR) collapse during dynamic robotic manipulation. Conversely, synchronous event-frame VLA adapters lack physical reliability gating, causing dark-scene RGB noise contamination and global flicker flooding under illumination shocks. We present FlashVLA, an asynchronous Event-VLA that anchors a pretrained Vision-Language backbone onto a 50 Hz 5-bin event voxel stream via Event-Anchored Residual Fusion. We derive a scene-threshold-free, linear-radiance Wiener reliability estimator that self-calibrates a spatial-global RGB gate $g_{\mathrm{rgb}} \in [0,1]$ without privileged labels or scene-dependent thresholds, eliminate proprioceptive causal confusion in flow-matching action experts, enable 10 Hz-VLM / 50 Hz-Event asynchronous control, and introduce 3-line Action-Chunk Glide common-mode rejection (TG-CMR) against lighting strobes. Across four 500 Hz-subframe manipulation benchmarks, FlashVLA achieves 92.4 +/- 7.3% 3-seed grasp success on high-speed/dark interception (77.8 +/- 7.7% at 0.70 m/s vs. 4.4 +/- 3.8% for PUMA), 93.3% catching (100.0% semantic accuracy) on identical moving objects, 92.0% zero-shot 6.25 Hz strobe catching (100.0% dark-to-flash), and 66.7 +/- 9.9% on 3D gravity-accelerated ramps (6.4x PUMA).

</details>

---

### [[20_Research/Papers/具身智能/Loss_Goes_Down,_the_Robot_Picks_the_Wrong_Bowl_Embodied_Priors_Make_Coding_Agents_Lifelong_Robot_Learners|Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners]]

![[assets/2612.14682_figure.png|800]]

- **arXiv**: [2612.14682](https://arxiv.org/abs/2612.14682)
- **PDF**: https://arxiv.org/pdf/2612.14682
- **详细分析**: [[20_Research/Papers/具身智能/Loss_Goes_Down,_the_Robot_Picks_the_Wrong_Bowl_Embodied_Priors_Make_Coding_Agents_Lifelong_Robot_Learners|Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners]]
- **作者**: Zirui Li, Zhiqi Mao, Kuiyu Chen, Zhi Hou, Yangang Ren, Dongming Wu, Qihang Huang, Ziwei Liu, Chen Lv
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.7（加权：具身智能 2.1，大模型 0.5，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies must keep learning after deployment, yet continual fine-tuning erases skills in ways that training signals do not reveal: the loss falls while the robot reaches for the wrong object. Coding agents that rewrite training loops promise to automate continual learning, but what should such an agent look at to decide what a robot must not forget? We formalize agentic embodied continual learning as a sequential decision problem and argue that its success hinges on the agent's observation interface. We present PACE (Prior-guided Agentic Continual Embodied learning), which hands a coding agent three embodied priors as executable tools: the phase structure of manipulation, an ordered chain of counterfactual probes, and paired verification. On a $π_{0.5}$ policy learning four LIBERO-Spatial tasks, an agent limited to training telemetry selects adapter channels no better than random ones, and its weight patches lower the loss without completing a single new-task episode. PACE's probes instead reveal that each old task is forgotten at its own phase and that apparent instruction following can be a spatial habit. A replay rule derived from this diagnosis learns the new task while keeping 53 of 68 old-task episodes that naive fine-tuning forgets.

</details>

---

### [[20_Research/Papers/具身智能/DexCoRe_Hand-Only_Dexterous_Retargeting_from_Offline_Hand--Object_Interactions|DexCoRe: Hand-Only Dexterous Retargeting from Offline Hand--Object Interactions]]

![[assets/2612.14623_figure.png|800]]

- **arXiv**: [2612.14623](https://arxiv.org/abs/2612.14623)
- **PDF**: https://arxiv.org/pdf/2612.14623
- **详细分析**: [[20_Research/Papers/具身智能/DexCoRe_Hand-Only_Dexterous_Retargeting_from_Offline_Hand--Object_Interactions|DexCoRe: Hand-Only Dexterous Retargeting from Offline Hand--Object Interactions]]
- **作者**: Kai Miao, Jiayun Li, Bihui Yin, Yilin Mo
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《DexCoRe: Hand-Only Dexterous Retargeting from Offline Hand--Object Interactions》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Dexterous-hand teleoperation must bridge morphological differences between human and robot hands, which generally lack a canonical correspondence. Hand-only retargeters are practical to deploy but do not reliably preserve interaction geometry, whereas object-aware methods anchor contacts at the cost of runtime object perception. In precision grasping, we hypothesize that supervising a hand-only retargeter with offline contact-consistent pairs improves unseen-object interaction fidelity over existing baselines, narrows the gap to object-aware methods, and supports live teleoperation. We present DexCoRe, which generates these pairs offline from simulated glove-driven grasps via interaction graphs with contact memory, and runs a structured hand-only predictor with constrained kinematic decoding at 0.99ms on CPU. In preliminary unseen-object evaluation, DexCoRe outperforms DexPilot and GeoRT on most posture, contact, and control metrics while approaching an object-aware reference. Across three real-world tasks (cap unscrewing, nested-cup separation, and in-hand pen regrasp), it raises mean success from 50.0% for DexPilot and 48.3% for GeoRT to 88.3% with shorter timeout-capped completion times.

</details>

---

### [[20_Research/Papers/具身智能/Unified_Grasp_Planning_Feasibility-Aware_Refinement_for_Dexterous_Grasping|Unified Grasp Planning: Feasibility-Aware Refinement for Dexterous Grasping]]

![[assets/2612.14616_figure.png|800]]

- **arXiv**: [2612.14616](https://arxiv.org/abs/2612.14616)
- **PDF**: https://arxiv.org/pdf/2612.14616
- **详细分析**: [[20_Research/Papers/具身智能/Unified_Grasp_Planning_Feasibility-Aware_Refinement_for_Dexterous_Grasping|Unified Grasp Planning: Feasibility-Aware Refinement for Dexterous Grasping]]
- **作者**: Swapnil Mane, Malak Mansour, Ashok Kumar, Aditya Narendra, Fares Abu-Dakka, Cesare Stefanini, Abdeldjallil Naceri, Abdalla Swikir
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 2.4，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Unified Grasp Planning: Feasibility-Aware Refinement for Dexterous Grasping》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DexGraspNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A dexterous grasp generated around an isolated object may be unreachable or collision-prone when executed by a mounted manipulator. Unified Grasp Planning (UGP) builds on DexGraspNet's hand-object energies to refine final hand and manipulator configurations under robot and scene constraints. We separately evaluate five-gate acceptance, simulated lifting, and conditional hardware transfer. Across 23 reconstructed household objects, UGP achieves 626/1,150 simulated lifts (54.43%) versus 494/1,150 (42.96%) for DexGraspNet, an increase of 11.48 percentage points. In a five-object comparison, UGP achieves 165/250 lifts versus 143/250. Hardware testing of simulation-successful grasps yields 21/25 successes for UGP and 18/25 for DexGraspNet. These pipeline-level results do not isolate the effect of refinement from execution control, and endpoint feasibility does not guarantee successful lifting.

</details>

---

### [[20_Research/Papers/具身智能/GeoAct_Explicit_Geometric_Action_Decoding_for_Vision-Language-Action_Models|GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models]]

![[assets/2612.14599_figure.png|800]]

- **arXiv**: [2612.14599](https://arxiv.org/abs/2612.14599)
- **PDF**: https://arxiv.org/pdf/2612.14599
- **详细分析**: [[20_Research/Papers/具身智能/GeoAct_Explicit_Geometric_Action_Decoding_for_Vision-Language-Action_Models|GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models]]
- **作者**: Jiahui Zhang, Dingran Dong, Yanfang Li, Jianhui Zhang, Liqi Yan, Bin Lin, Chao Yang, Pan Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 2.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：ACoT-VLA, BridgeVLA, CoT-VLA, DynamicVLA, GeomVLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models provide an important foundation for generalist robot manipulation. Existing methods typically predict control commands conditioned on visual and language features. Although visual features retain information about changes in target position, the action expert must implicitly learn to translate this information into robot motion. Generated actions can therefore depend on demonstration layouts and struggle to adjust to target position changes during execution. We propose GeoAct, an Explicit Geometric Action Decoding framework that changes the action expert's output representation and decoding to generate motion relative to the interaction target. It consists of two connected modules. Task-related target selection (TTS) selects interaction targets from instructions and observations, providing a reference position for action generation. Geometric action decoding (GAD) defines image-plane motion directions relative to the target, uses the action expert's predictions to determine movement magnitudes, and converts the resulting image displacement and depth change into three-dimensional control commands using camera intrinsics and extrinsics. Thus, the action expert learns motion relative to the target, allowing actions to adjust as its position changes. Extensive experiments across multiple simulation benchmarks and real-world robot tasks demonstrate the superiority of our proposed method, particularly in adapting to changes in object layouts and perturbations to the robot's initial state, while maintaining a lightweight model.

</details>

---

### [[20_Research/Papers/具身智能/ESIMoF_Embodied_Safety-Informed_Motion_Filtering_for_Robot_Manipulators|ESIMoF: Embodied Safety-Informed Motion Filtering for Robot Manipulators]]

![[assets/2612.14562_figure.png|800]]

- **arXiv**: [2612.14562](https://arxiv.org/abs/2612.14562)
- **PDF**: https://arxiv.org/pdf/2612.14562
- **详细分析**: [[20_Research/Papers/具身智能/ESIMoF_Embodied_Safety-Informed_Motion_Filtering_for_Robot_Manipulators|ESIMoF: Embodied Safety-Informed Motion Filtering for Robot Manipulators]]
- **作者**: Ashok Kumar, Salamah Almazrouei, Hugo T. M. Kussaba, Fares J. Abu-Dakka, Abdalla Swikir
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.2，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《ESIMoF: Embodied Safety-Informed Motion Filtering for Robot Manipulators》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Candidate trajectories for redundant multi-robot manipulators may satisfy their intended Cartesian tasks while violating kinematic or collision constraints. We present ESIMoF, an offline full-body motion-filtering framework that locally modifies such trajectories before execution. Given a candidate pose and twist sequence, ESIMoF performs a forward numerical rollout in which the Cartesian twist and redundant nullspace motion of each manipulator are jointly optimized. Closest-point signed-distance queries yield locally linearized barrier constraints for robot-environment, self-collision, and inter-robot body pairs, while locally linearized workspace and orientation constraints, sampled Cartesian-motion limits, and joint limits are incorporated in the same per-sample optimization. Each fixed-data per-sample problem is convex, and completed rollouts undergo samplewise post-validation. Dual-FR3 evaluations show negligible changes to feasible trajectories, correction of modeled geometric and motion-limit violations at sampled states, and hardware execution of selected outputs.

</details>

---

### [[20_Research/Papers/具身智能/PRUDENT-Nav_A_Deliberative_Harness_for_Reliable_Lifelong_Embodied_Navigation|PRUDENT-Nav: A Deliberative Harness for Reliable Lifelong Embodied Navigation]]

![[assets/2612.14496_figure.png|800]]

- **arXiv**: [2612.14496](https://arxiv.org/abs/2612.14496)
- **PDF**: https://arxiv.org/pdf/2612.14496
- **详细分析**: [[20_Research/Papers/具身智能/PRUDENT-Nav_A_Deliberative_Harness_for_Reliable_Lifelong_Embodied_Navigation|PRUDENT-Nav: A Deliberative Harness for Reliable Lifelong Embodied Navigation]]
- **作者**: Mingjie Han, Tongyun Li, Mingyang Yin, Hanzhe Yao, Jiaao Yu, Yang Gao, Yang Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.9（加权：具身智能 1.5，大模型 0.1，机器人 0.3）
- **关联关键词**: Agent, EmbodiedAI

#### 研究背景与动机

《PRUDENT-Nav: A Deliberative Harness for Reliable Lifelong Embodied Navigation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：GOAT-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Lifelong embodied navigation requires agents to accomplish successive goals under incomplete scene observations while accumulating and reusing experience across tasks. Although existing navigation systems can retrieve plausible goal candidates from scene memory, such candidates do not necessarily provide appropriate viewpoints for inspection or sufficient evidence for task completion. Moreover, verification failures should inform subsequent decisions rather than merely terminate individual attempts. To address these challenges, we propose PRUDENT-Nav, a deliberative navigation harness that integrates verification feedback into a closed-loop decision-making process. Specifically, a Verification-Gated Decision Loop (VGDL) coordinates candidate assessment, goal-conditioned viewpoint grounding, and arrival validation, where rejection updates candidate eligibility and guides subsequent search and recovery. Dual-Perspective Episodic Memory (DPEM) maintains a Query Bank of confirmed request-stop associations and Scene Notes of candidate-specific verification findings, enabling conditional experience reuse across tasks. Cost-Aware Exploration (CAE) further balances frontier potential against navigation cost to improve exploration efficiency. On GOAT-Bench, PRUDENT-Nav achieves 81.65% SR and 55.50% SPL, surpassing the strongest reported SR among the compared methods by 4.05% . Under the stricter 0.25 m success criterion, it improves the best reported SR and SPL by 13.89% and 10.67%, respectively. PRUDENT-Nav further achieves 81.10% SR on HM3D-v2 and 63.35% SR on HM3D-OVON, exceeding the highest reported SR among the compared methods by 0.30% and 4.05\%, respectively. Extensive ablations demonstrate the complementary benefits of verification-driven decisions, episodic memory, and cost-aware exploration.

</details>

---

### [[20_Research/Papers/具身智能/ViewLA_Recovering_Frozen_VLA_Performance_through_Active_Camera_Control|ViewLA: Recovering Frozen VLA Performance through Active Camera Control]]

![[assets/2612.14488_figure.png|800]]

- **arXiv**: [2612.14488](https://arxiv.org/abs/2612.14488)
- **PDF**: https://arxiv.org/pdf/2612.14488
- **详细分析**: [[20_Research/Papers/具身智能/ViewLA_Recovering_Frozen_VLA_Performance_through_Active_Camera_Control|ViewLA: Recovering Frozen VLA Performance through Active Camera Control]]
- **作者**: Woojin Jang, Seojin Ji, Junseo Park, Seungchan Kim, Hyung-Sin Kim
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《ViewLA: Recovering Frozen VLA Performance through Active Camera Control》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ActiveVLA, AnyCamVLA, CamVLA, OpenVLA, X-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies can fail familiar manipulation tasks when camera orientation or focal length changes. We propose ViewLA, a camera control framework that recovers task performance by aligning observations with the training camera geometry while keeping the VLA policy frozen. Assuming known training camera parameters and a fixed camera center, ViewLA uses the robot as a geometric reference. A lightweight prediction module reuses frozen VLA features to estimate image keypoint locations and a focal length correction factor, while proprioception provides the corresponding 3D keypoint positions. These measurements guide pan, tilt, and zoom control through PreAlign before manipulation and ChunkAlign during execution. Experiments with VLA policies across LIBERO suites show the highest average success for each policy under combined rotation and focal length perturbations, reaching 92.6-96.2% compared with 21.7-88.1% without correction. Through physical recapture, ViewLA also recovers task performance when both the gripper and target object are initially outside the external camera's field of view. These results show that active camera control can improve the robustness of frozen VLA policies.

</details>

---

### [[20_Research/Papers/具身智能/Physical-Action_Distillation_Learning_VLA_Policies_from_Heterogeneous_Black-Box_Teachers|Physical-Action Distillation: Learning VLA Policies from Heterogeneous Black-Box Teachers]]

![[assets/2612.14407_figure.png|800]]

- **arXiv**: [2612.14407](https://arxiv.org/abs/2612.14407)
- **PDF**: https://arxiv.org/pdf/2612.14407
- **详细分析**: [[20_Research/Papers/具身智能/Physical-Action_Distillation_Learning_VLA_Policies_from_Heterogeneous_Black-Box_Teachers|Physical-Action Distillation: Learning VLA Policies from Heterogeneous Black-Box Teachers]]
- **作者**: Linglin Jing, Junpan Wu, Yuki Huang, bin Hu, Jun Yang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Physical-Action Distillation: Learning VLA Policies from Heterogeneous Black-Box Teachers》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Specialist robot policies often outperform generalist vision-language-action (VLA) models on hard tasks, which makes distilling them back into the generalist attractive. A common approach is on-policy distillation, and recent methods for VLAs supervise the student with the teacher's internal outputs, such as action-token distributions or flow-matching velocities. This requires white-box access to a teacher whose outputs have the same form as the student's, which excludes teachers from other model families or without a velocity field. It also requires both policies to share one action normalization, which does not hold even for two public pi0.5 checkpoints fine-tuned on the same benchmark. To remove both constraints, we propose Physical-Action Distillation (PAD), which treats the teacher purely as a black-box source of physical actions. PAD queries the teacher only for the actions it would execute at states visited by mixed teacher-student rollouts, normalizes these actions with the student's own statistics, and uses them as targets for the student's native flow-matching loss, so the training target is independent of the teacher's normalization, architecture and action chunking. Training jointly on general-skill demonstrations preserves the student's existing capabilities. On LIBERO-Long, PAD raises a pi0.5 student that has never seen a LIBERO-Long demonstration from 0.2% to 91.9%, close to its 93.8% teacher, and loses only 4 points under mismatched normalization, whereas velocity distillation loses 11 even with a static affine adapter. The same recipe distills pi0, GR00T N1.5, RL-refined and OpenVLA-OFT teachers without modifying the teachers.

</details>

---

### [[20_Research/Papers/强化学习/Principal_Policy_Refinement|Principal Policy Refinement]]

![[assets/2612.14365_figure.png|800]]

- **arXiv**: [2612.14365](https://arxiv.org/abs/2612.14365)
- **PDF**: https://arxiv.org/pdf/2612.14365
- **详细分析**: [[20_Research/Papers/强化学习/Principal_Policy_Refinement|Principal Policy Refinement]]
- **作者**: Inkyu Jang, Ian Chuang, Gechen Qu, Chams Eddine Mballo, Ebonye Smith, Jason Jangho Choi, Claire Tomlin
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.6（加权：具身智能 0.9，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Principal Policy Refinement》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot policy refinement aims at improving a selected behavioral quality of a pretrained policy while retaining its other useful features. As excessive modifications to the policy can compromise these features, refinement is inherently subject to a tradeoff between achieving greater improvement and limiting intervention. Users may wish to explore this tradeoff at deployment time without heavy computation. Principal Policy Refinement (PPR) uses a scaled action correction field as a residual policy. This allows users to adjust the intervention magnitude through the scaling factor at deployment time without retraining. We choose the principal right singular function of the policy-to-value sensitivity operator as the correction field. This choice maximizes local improvement in the refinement objective value per unit intervention effort under user-specified metrics. We develop a data-driven method to approximate the principal direction from nominal-policy rollouts. In simulation and hardware experiments spanning humanoid control and dexterous manipulation, the learned refinements yield meaningful behavioral improvements, while largely preserving the original behavior.

</details>

---

### [[20_Research/Papers/强化学习/Balanced_Population_Evolution_for_Coordinated_Teamplay_in_Multi-Agent_Robot_Soccer|Balanced Population Evolution for Coordinated Teamplay in Multi-Agent Robot Soccer]]

![[assets/2612.14348_figure.png|800]]

- **arXiv**: [2612.14348](https://arxiv.org/abs/2612.14348)
- **PDF**: https://arxiv.org/pdf/2612.14348
- **详细分析**: [[20_Research/Papers/强化学习/Balanced_Population_Evolution_for_Coordinated_Teamplay_in_Multi-Agent_Robot_Soccer|Balanced Population Evolution for Coordinated Teamplay in Multi-Agent Robot Soccer]]
- **作者**: Jiayi Zhao, Haitong He, Kangyu Huang, Pucheng Shao, Jianfeng Liao, Zhongyu Li, Zike Yan
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能, 强化学习
- **相关性评分**: 2.0（加权：具身智能 0.3，大模型 0.4，强化学习 0.2，机器人 1.1）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Balanced Population Evolution for Coordinated Teamplay in Multi-Agent Robot Soccer》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：BiCNet, CommNet, MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-agent robot soccer is a challenging mixed cooperative-competitive game, combining long-horizon decision making, complex physical interactions, and complex coordination strategies. Such a setting exhibits substantial non-transitivity, making population-based training a promising approach for effective multi-agent reinforcement learning (MARL). Fictitious Cross-Play (FXP) combines continuous policy learning with counter-policy training to overcome suboptimal team strategies in methods based on self-play (SP) while alleviating the high cost of iteratively training best responses (BRs). However, in robot soccer, with its high-dimensional control and large joint action spaces, we observe that FXP can stagnate in overly conservative play, while growing populations incur increasing evaluation costs. We propose FXP*, a variant of FXP with balanced population evolution that combines empirical dominance pruning with an additive sampling floor to maintain exposure to moderately challenging opponents that can provide useful training signals while reducing payoff evaluation costs. We further introduce causal message aggregation (CMA) to leverage teammate information for better team performance. The framework is instantiated with a hierarchical policy that combines high-level teamplay with pretrained low-level skills. We evaluate the proposed method in wheeled robot soccer, where it outperforms all compared methods in direct competition, with ablation studies supporting the contribution of each component. We further demonstrate teamplay with mid-sized and small-sized humanoids up to 3v3 matches, where the learned policies exhibit emergent coordination behaviours including passing, division of labour, and tactical off-ball movement. More complex teamplay behaviours are showcased on our project page: https://aplumcat.github.io/balanced-population-evolution-website/

</details>

---

### [[20_Research/Papers/机器人/Investigating_the_Impact_of_Robot_Degree_of_Redundancy_on_Learning_from_Demonstration|Investigating the Impact of Robot Degree of Redundancy on Learning from Demonstration]]

![[assets/2612.14345_figure.png|800]]

- **arXiv**: [2612.14345](https://arxiv.org/abs/2612.14345)
- **PDF**: https://arxiv.org/pdf/2612.14345
- **详细分析**: [[20_Research/Papers/机器人/Investigating_the_Impact_of_Robot_Degree_of_Redundancy_on_Learning_from_Demonstration|Investigating the Impact of Robot Degree of Redundancy on Learning from Demonstration]]
- **作者**: Muhammad Bilal, D. Antony Chacon, Nir Lipovetzky, Denny Oetomo, Wafa Johal
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics, Systems

#### 研究背景与动机

《Investigating the Impact of Robot Degree of Redundancy on Learning from Demonstration》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning from Demonstration allows robots to acquire skills from human demonstrations, making them more accessible to a wider range of users. Among different approaches, kinesthetic teaching allows humans to manipulate the robot joints directly, making it effective method for demonstrating constrained tasks. However, robots with kinematic redundancy enable multiple joint configurations to achieve a desired task, which could influence human teaching performance. One one hand, it could make it easier, allowing more freedom to demonstrate the task, but on the other, it also increases the number of joints that needs to be manipulated, potentially affecting cognitive and physical load of the demonstrator. Therefore, it is crucial to investigate how the number of degrees of redundancy (DoR) impact human performance during kinesthetic demonstrations, and then how these demonstrations influence robot performance. We simulated high and low DoR by locking one of the robot joint on a 7-DoF Panda robotic arm. We conducted a within-subject user study (N = 24) with two conditions: unconstrained condition (high DoR) and constrained condition (low DoR). We used a motion capture system to capture participants physical interaction with the robot when demonstrating two tasks: button pressing and cuboid block insertion. The results show that the robot DoR significantly affects mental workload, demonstration time, number of failed attempts, and physical interaction with the robot. Likewise, joint constraints significantly influence robot performance, measured by task completion using the learned model. These findings highlight the importance of considering robot DoR during demonstrating constrained tasks, allowing novice users to provide effective demonstrations.

</details>

---

### [[20_Research/Papers/大模型/When_and_What_to_Query_in_Robot_Task_Planning_under_Partial_Observability|When and What to Query in Robot Task Planning under Partial Observability]]

![[assets/2612.14322_figure.png|800]]

- **arXiv**: [2612.14322](https://arxiv.org/abs/2612.14322)
- **PDF**: https://arxiv.org/pdf/2612.14322
- **详细分析**: [[20_Research/Papers/大模型/When_and_What_to_Query_in_Robot_Task_Planning_under_Partial_Observability|When and What to Query in Robot Task Planning under Partial Observability]]
- **作者**: Changmin Park, Seongah Park, Nayoung Kim, Sungjin Park, Gayoung Ryu, Geonyeong Ko, Junho Lee, Changjoo Nam
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.8（加权：具身智能 0.3，大模型 0.2，机器人 1.3）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《When and What to Query in Robot Task Planning under Partial Observability》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In this paper, we present a method for deciding when a robot should request external information and what it should ask during task planning. A robot with incomplete information may fail to determine the current state of the world, which can lead to task failure. However, resolving all uncertainty through external queries would incur unnecessary costs. Therefore, a robot must determine both when to query and what information to request. To solve this problem, we construct a weighted belief over possible current states. We use belief uncertainty to decide when to query and select the query expected to reduce uncertainty the most. After receiving an answer from an external agent, we update the belief and continue task planning. We evaluate the framework in two robotic domains against existing proactive querying systems during task planning. Our system achieves higher task success rates than the baselines in simulation and in physical robot trials with vision language model or human feedback. Ablation results show that our timing method improves task success and our selection method reduces the number of queries.

</details>

---

### [[20_Research/Papers/强化学习/The_Missing_Data_for_Human-Interactive_Physical_Intelligence_Wearable-Free_Human_Real2Sim2Real|The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real]]

![[assets/2612.14294_figure.png|800]]

- **arXiv**: [2612.14294](https://arxiv.org/abs/2612.14294)
- **PDF**: https://arxiv.org/pdf/2612.14294
- **详细分析**: [[20_Research/Papers/强化学习/The_Missing_Data_for_Human-Interactive_Physical_Intelligence_Wearable-Free_Human_Real2Sim2Real|The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real]]
- **作者**: Sookwan Han, Junsu Kim, Sihun Lim, Hoseung Choi, Haeun Ji
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.4（加权：具身智能 0.6，大模型 0.1，机器人 0.7）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-to-Sim, UniVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots that interact with people need natural interaction data, which records both sides of an interaction together with the actions behind them. Such data is conventionally collected by teleoperating robots or by recording people with head-worn cameras, handheld grippers and gloves, but these devices change how people interact, interrupt long sessions and record only their user. We present Wearable-Free Human Real2Sim2Real, which records people interacting naturally with room cameras and without any gadgets, for sessions as long as 13.8 hours, and recreates everyone present in a physics twin of the room together with the objects they handle. Because every person becomes a posed 3D body in the twin, one recording turns into many, since each person's first-person view and any robot viewpoint can be rendered with the actions behind it and among the objects of other recordings, and the recorded people remain in the twin as partners that a robot is trained and tested against. The twin is accurate on public benchmarks it was never trained on and consistent with physics, and a learner trained only on its renders carries over to real camera frames, where it chooses the named one of four real objects more often than the same learner trained on the room cameras' own video. Because both sides are recorded, the pointing person's 3D arm, reconstructed without any device, predicts which object the partner brought while a learner on pixels stays at chance, and a coding agent writes humanoid controllers that choose the box that people they never met point at, well above chance. On a physical humanoid in a building that no recording saw, the same policy as in the twin greets a live person back in every trial and picks up the box the person points at in two of five.

</details>

---

### [[20_Research/Papers/具身智能/From_a_Rider's_Manual_to_Riding_Like_a_Pro_Skill-Retaining_Reinforcement_Learning_for_a_Humanoid_on_a_Self-Balancing_Wheel|From a Rider's Manual to Riding Like a Pro: Skill-Retaining Reinforcement Learning for a Humanoid on a Self-Balancing Wheel]]

![[assets/2612.14151_figure.png|800]]

- **arXiv**: [2612.14151](https://arxiv.org/abs/2612.14151)
- **PDF**: https://arxiv.org/pdf/2612.14151
- **详细分析**: [[20_Research/Papers/具身智能/From_a_Rider's_Manual_to_Riding_Like_a_Pro_Skill-Retaining_Reinforcement_Learning_for_a_Humanoid_on_a_Self-Balancing_Wheel|From a Rider's Manual to Riding Like a Pro: Skill-Retaining Reinforcement Learning for a Humanoid on a Self-Balancing Wheel]]
- **作者**: Aliasghar Arab, Farshad Khorrami
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 3.2（加权：具身智能 1.5，强化学习 0.6，机器人 1.1）
- **关联关键词**: EmbodiedAI, RL

#### 研究背景与动机

《From a Rider's Manual to Riding Like a Pro: Skill-Retaining Reinforcement Learning for a Humanoid on a Self-Balancing Wheel》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Net2Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Can a humanoid learn to ride a self-balancing wheel the way a person does: from a few vague rules in a manual, through supervised practice, to riding like a pro? The rider never commands the wheel; it leans to move and twists its hips to turn. We write the manual as goal and failure predicates, a safe set, and sign rules, and pose each new skill as a constrained problem: improve it while every earlier skill keeps its certificate. Earned-Authority Apprenticeship gives a residual policy more authority over a manual-based prior one tier at a time and keeps a checkpoint only when fresh episodes certify the earlier skills; we prove that kept checkpoints retain them with probability at least $1-δ$. In MuJoCo, practice turns a prior that completes no turn into a rider with at least 87% turn and 90% polygon success, a navigation layer added without retraining raises held-out maze and park success from 17% to 91%, and with an earned posture schedule the rider keeps a quarter of the pro crouch, finishing 9 of 10 polygons without a fall, but does not hold half of it. The retention filter has not yet been run, and all results are single-seed simulation. Videos and interactive demonstrations are at https://aliarb.github.io/humanoid-ride/.

</details>

---

### [[20_Research/Papers/具身智能/Gaia-VLA_A_Geometric_Spatial-Adaptive_Vision-Language-Action_Model|Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model]]

![[assets/2612.14139_figure.png|800]]

- **arXiv**: [2612.14139](https://arxiv.org/abs/2612.14139)
- **PDF**: https://arxiv.org/pdf/2612.14139
- **详细分析**: [[20_Research/Papers/具身智能/Gaia-VLA_A_Geometric_Spatial-Adaptive_Vision-Language-Action_Model|Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model]]
- **作者**: Xin Liu, Qichen Tan, Ziyi Liu, Pingfu Chao, Zhijun Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 4.0（加权：具身智能 3，大模型 0.3，机器人 0.7）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：FocusVLA, Gaia-VLA, GeomVLA, Real-World, SmolVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models have shown strong performance in robotic manipulation, but their performance can degrade when camera viewpoints and object poses differ from those encountered during training. Existing VLAs enhance spatial perception through multi-view fusion or explicit geometric representations, yet often cannot effectively model the relative geometry between visual observations and the robot's end-effector or integrate this geometry into action generation. To address this limitation, we propose Gaia-VLA, a hierarchical VLA framework with Visual-Action Spatial Guidance. Gaia-VLA transforms spatial geometric embeddings corresponding to external-view image regions into the end-effector coordinate frame, with global task semantics extracted by a vision-language model (VLM). With a task-guided geometry-aware attention mechanism, the model jointly fuses global task semantics, explicit visual-action geometric representations, and local observations for low-level action generation. This builds an explicit spatial bridge between high-level task understanding and local action execution. We evaluate Gaia-VLA on robosuite, ManiSkill, LIBERO-Spatial, and a real robotic platform. Across three simulation benchmarks, Gaia-VLA achieves the highest average success rates among the compared baselines under all three out-of-distribution settings. Under jointly unseen object and camera poses, Gaia-VLA achieves an average success rate of 59.3%, outperforming the representative geometry-aware VLA baseline and a large-scale VLA model by 7.3% and 14.3%, respectively.

</details>

---

### [[20_Research/Papers/具身智能/Asking_Only_When_Necessary_Selective_Human_Intervention_for_Lab-Protocol-Aware_VLA_Adaptation|Asking Only When Necessary: Selective Human Intervention for Lab-Protocol-Aware VLA Adaptation]]

![[assets/2612.14004_figure.png|800]]

- **arXiv**: [2612.14004](https://arxiv.org/abs/2612.14004)
- **PDF**: https://arxiv.org/pdf/2612.14004
- **详细分析**: [[20_Research/Papers/具身智能/Asking_Only_When_Necessary_Selective_Human_Intervention_for_Lab-Protocol-Aware_VLA_Adaptation|Asking Only When Necessary: Selective Human Intervention for Lab-Protocol-Aware VLA Adaptation]]
- **作者**: Yu Zhou, Guoyue Xu, Zhiyuan Li, Ruochu Yang, Mengzhao Jia, Meng Jiang, Tengfei Luo, Mengxue Hou
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Asking Only When Necessary: Selective Human Intervention for Lab-Protocol-Aware VLA Adaptation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, PointVLA, SafeVLA, SlotVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Self-driving laboratories (SDLs) aim to reduce human effort through robotic automation, yet laboratory operation often involves site-specific safety protocols that require contextual human judgment unknown to a pretrained vision-language-action (VLA) policy. Continuous human supervision provides safeguards, but limits the autonomy and scalability that SDLs seek to achieve. We introduce ProtoAsk, a protocol-aware human-intervention framework that learns when a pretrained VLA-generated action chunk should request human review, therefore reducing the human effort in providing corrective demonstrations. ProtoAsk maintains a context-action graph representing relational patterns of candidate motion, objects, scene changes, interaction history, and implicitly captures information of protocols from online human intervention data. When intervention is requested, the corrective human demonstration is further used to finetune the underlying VLA, enabling progressive adaptation to meet the unknown protocols. We validate performance of ProtoAsk through experiments in chemical lab setups. Across three laboratory protocols, our algorithm achieves 0.921 +/- 0.009 ASK/EXECUTE AUROC and reduces human queries by 41.5% relative to random querying at the same 10% missed-intervention tolerance. The learned ASK decision also generalizes to unseen objects and scene configurations, achieving 0.915 +/- 0.013 AUROC. Project website https://sites.google.com/view/protoask

</details>

---

### [[20_Research/Papers/强化学习/Proprioceptive_Generalist_Humanoid_Skateboarding_Trick_Lines_Distilled_from_Reference-Free_Specialist_RL_Trick_Policies|Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies]]

![[assets/2612.13867_figure.png|800]]

- **arXiv**: [2612.13867](https://arxiv.org/abs/2612.13867)
- **PDF**: https://arxiv.org/pdf/2612.13867
- **详细分析**: [[20_Research/Papers/强化学习/Proprioceptive_Generalist_Humanoid_Skateboarding_Trick_Lines_Distilled_from_Reference-Free_Specialist_RL_Trick_Policies|Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies]]
- **作者**: William Thibault, William Melek, Katja Mombaur
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 3.0（加权：具身智能 1.5，强化学习 0.2，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Whole-body loco-manipulation for humanoid robots is becoming more complex with the advancement of the technical skills that can be produced. Performing skateboard tricks is one case where the robot must manipulate a skateboard, which is articulated and unactuated, with the feet through a series of unilateral contacts while maintaining balance. However, complex trick like those performed by human skateboarders on humanoid robots remains an active area of study, particularly for continuous, chained trick sequences. This work develops a pipeline for performing airborne and ground-based skateboard trick sequences, otherwise known as trick lines. The pipeline consists of a reference-free approach to teaching specialist reinforcement learning (RL) policies for ollies, kickflips, pop shove-its and manuals using a state machine and contact stage rewards approach, followed by a Teacher-Student distillation stage with behaviour cloning and DAgger to distill the tricks into a proprioceptive generalist policy that facilitates riding the trick lines. The proposed causal transformer generalist is compared with a history-multilayer perceptron (history-MLP) for a variety of history windows as well as a sequenced specialist reference. Using detailed modelling and high-fidelity MuJoCo simulations, both the tricks and trick lines are demonstrated on the Unitree G1 robot.

</details>

---

### [[20_Research/Papers/大模型/HARP_Hindsight_Reflection_Autonomously_Improves_Robot_Policies|HARP: Hindsight Reflection Autonomously Improves Robot Policies]]

![[assets/2612.13865_figure.png|800]]

- **arXiv**: [2612.13865](https://arxiv.org/abs/2612.13865)
- **PDF**: https://arxiv.org/pdf/2612.13865
- **详细分析**: [[20_Research/Papers/大模型/HARP_Hindsight_Reflection_Autonomously_Improves_Robot_Policies|HARP: Hindsight Reflection Autonomously Improves Robot Policies]]
- **作者**: Catherine Glossop, Celine Tan, Surya Krishnapillai, Kyle Stachowicz, Sergey Levine
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.3，大模型 0.3，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《HARP: Hindsight Reflection Autonomously Improves Robot Policies》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Real-world robot policies must operate in unseen settings and perform tasks beyond the support of their training data. While scaling up pretraining has enabled broadly capable robot policies, learning autonomously from experience allows policies to continually improve as they encounter new scenarios. A central challenge to achieving this is incorporating prior knowledge into the learning process, allowing robots to interpret their mistakes and determine how to improve their behavior with the benefit of hindsight. To address this, we introduce HARP, a general framework for autonomous improvement of language-conditioned robot policies through hindsight reflection. HARP uses the prior knowledge and semantic reasoning capabilities of a vision-language model to reflect on robot experience, determining which decisions led to successful outcomes, caused failures, or introduced risks even when no failure occurred. This feedback is converted into subtask-level corrections, aligned with an overall task strategy. These corrections supervise ongoing updates to a high-level policy, improving its ability to guide the language-conditioned low-level policy through subsequent interactions. To incorporate prior-knowledge guidance at inference time, we apply best-of-N using a VLM-based foresight critic, which we term FLUTE, that judges the policy's outputs and selects the most promising candidate. We instantiate HARP and FLUTE for autonomous driving. Combined, they yield an 8.5% improvement over the base policy in driving performance on a challenging subset of the Bench2Drive benchmark and a 17.5% improvement on a subset of the Fail2Drive benchmark. For code, checkpoints, and more examples, please visit our website: harp-flute.github.io

</details>

---

### [[20_Research/Papers/世界模型/EgoExoWM_Agent-Environment_Factorization_for_World_Models|EgoExoWM: Agent-Environment Factorization for World Models]]

![[assets/2612.13857_figure.png|800]]

- **arXiv**: [2612.13857](https://arxiv.org/abs/2612.13857)
- **PDF**: https://arxiv.org/pdf/2612.13857
- **详细分析**: [[20_Research/Papers/世界模型/EgoExoWM_Agent-Environment_Factorization_for_World_Models|EgoExoWM: Agent-Environment Factorization for World Models]]
- **作者**: Raktim Gautam Goswami, Prashanth Krishnamurthy, Mike Rabbat, Farshad Khorrami, Yann LeCun
- **cs 子类**: cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 大模型, 具身智能
- **相关性评分**: 2.4（加权：具身智能 0.3，大模型 0.4，世界模型 1，机器人 0.7）
- **关联关键词**: Agent, Robotics, WorldModel

#### 研究背景与动机

《EgoExoWM: Agent-Environment Factorization for World Models》归入 世界模型、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OGBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models learn system dynamics from observation, typically by training large networks to predict future states from the current state and actions. Most natural systems, however, split into an agent (ego) and the environment (exo) it acts on, such as a robot arm manipulating objects on a table. The full system may be high-dimensional and noisy, but the agent itself is low-dimensional and well defined, and its motion follows well-known deterministic equations. As such, learning the agent's dynamics from data spends capacity on a solved problem. We, therefore, propose EgoExoWM, a world model in which the agent predicts its own future states with a minimal analytical ego model, and these predictions condition a learned model that captures the agent-environment interaction. We show that this reduces the complexity of the dynamics the overall model must learn, so it needs significantly fewer parameters. In fact, on the OGBench Cube and Scene robotic tasks, EgoExoWM outperforms established baselines by 13 percentage points with roughly a third of their predictor parameters. Beyond saving compute, its ego model lets EgoExoWM adapt to changes in the agent, such as controller gains and frequencies, with minimal performance drop. Project Page: https://raktimgg.github.io/egoexowm-website/

</details>

---

### [[20_Research/Papers/具身智能/Contact-Centric_Intelligence_for_Physical_AI_Action-Dependent_Perception,_Embodied_Learning,_and_Predictive_Robotic_Manipulation|Contact-Centric Intelligence for Physical AI: Action-Dependent Perception, Embodied Learning, and Predictive Robotic Manipulation]]

![[assets/2612.13773_first_page.png|800]]

- **arXiv**: [2612.13773](https://arxiv.org/abs/2612.13773)
- **PDF**: https://arxiv.org/pdf/2612.13773
- **详细分析**: [[20_Research/Papers/具身智能/Contact-Centric_Intelligence_for_Physical_AI_Action-Dependent_Perception,_Embodied_Learning,_and_Predictive_Robotic_Manipulation|Contact-Centric Intelligence for Physical AI: Action-Dependent Perception, Embodied Learning, and Predictive Robotic Manipulation]]
- **作者**: Mohsen Kaboli
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 大模型
- **相关性评分**: 4.1（加权：具身智能 2.7，大模型 0.1，世界模型 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Contact-Centric Intelligence for Physical AI: Action-Dependent Perception, Embodied Learning, and Predictive Robotic Manipulation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots must acquire physical information through contact and use it to regulate subsequent actions. Tactile measurements of geometry, loading, deformation and friction depend on the exploratory motion, transduction mechanism and robot embodiment. This narrative review examines that dependency across active and interactive perception, multimodal representation learning, grasping and dexterous manipulation, foundation models and action-conditioned world models. We formulate tactile inference as a partially observable interaction problem and organize the literature by measurable physical quantities, learning objectives and decision making capabilities. Particular attention is given to the limits of optical tactile interfaces, distributed sensing, and the distinction between semantic transfer and prediction of physical consequences. We identify evaluation requirements for comparing sensing and learning systems under controlled interventions, sensor shifts and real-time control constraints. The resulting framework treats touch as evidence generated through action, rather than as an independent input to a general-purpose model.

</details>

---
