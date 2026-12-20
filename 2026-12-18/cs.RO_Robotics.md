# cs.RO | Robotics | 2026-12-18

#arxiv #ComputerScience

**论文数**: 36

### [[20_Research/Papers/具身智能/EgoCraft_A_Recipe_for_Turning_Human_Experience_into_Robot_Skills|EgoCraft: A Recipe for Turning Human Experience into Robot Skills]]

![[assets/2612.29351_figure.png|800]]

- **arXiv**: [2612.29351](https://arxiv.org/abs/2612.29351)
- **PDF**: https://arxiv.org/pdf/2612.29351
- **详细分析**: [[20_Research/Papers/具身智能/EgoCraft_A_Recipe_for_Turning_Human_Experience_into_Robot_Skills|EgoCraft: A Recipe for Turning Human Experience into Robot Skills]]
- **作者**: Yan Huang, Linqing Zhong, Yang Zhao, Yingqiao Wang, Xinyue Zhang, Yuan Xu, Ziyu Xiong, Jing Wu, Renxue Wan, Bingcheng Peng, Aogelijiang Niyazi, Daizhen Lv...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《EgoCraft: A Recipe for Turning Human Experience into Robot Skills》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World, VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Egocentric human videos capture everyday manipulation at scale, providing diverse interactions and environmental contexts for robot policy learning. However, unlike robot teleoperation data, they lack reliable action labels and differ in visual perspective and end-effector kinematics. Hence, careful design is required to harness the full potential of egocentric data. In this work, we investigate how to comprehensively incorporate egocentric data to effectively transfer human experience into robot skills. To begin with, we devise an automated data processing pipeline, which transforms raw recordings into a comprehensive training corpus spanning multiple dimensions of supervision: visual sequences capturing environmental dynamics, diverse visual question answering (VQA) pairs supporting semantic understanding and embodied grounding, and reliable action trajectories representing manipulation behaviors. Building on this pipeline, we introduce EgoCraft, a vision-language-action (VLA) model pre-trained on over 100,000 hours of egocentric human videos. A unified architecture is designed to enable joint, end-to-end learning of visual dynamics, language grounding, and manipulation from these heterogeneous data sources. Then, we perform extensive simulation and real-world evaluations, covering zero-shot transfer, few-shot adaptation, long-horizon execution, and dexterous manipulation. EgoCraft achieves 58.56% average success rate on RoboCasa365 and 87.08% on RoboCasa GR1 Tabletop, demonstrating the effectiveness of our approach. Moreover, detailed ablation studies are conducted to further evaluate the contributions of visual prediction and embodied grounding, as well as the effects of action supervision quality and representation granularity. These findings provide empirical guidance, from supervision design to training strategy, for effective use of egocentric data.

</details>

---

### [[20_Research/Papers/具身智能/Metamorphysics_A_GPU_Physics_Engine_for_Real2Sim2Real_Robotics|Metamorphysics: A GPU Physics Engine for Real2Sim2Real Robotics]]

![[assets/2612.29337_figure.png|800]]

- **arXiv**: [2612.29337](https://arxiv.org/abs/2612.29337)
- **PDF**: https://arxiv.org/pdf/2612.29337
- **详细分析**: [[20_Research/Papers/具身智能/Metamorphysics_A_GPU_Physics_Engine_for_Real2Sim2Real_Robotics|Metamorphysics: A GPU Physics Engine for Real2Sim2Real Robotics]]
- **作者**: Erwin Coumans, Eric Heiden, Stan Birchfield
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.9，机器人 1.1）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《Metamorphysics: A GPU Physics Engine for Real2Sim2Real Robotics》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：PhysiCalWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Metamorphysics (MMP) is a GPU physics engine for real-to-sim modeling, policy training in simulation and sim-to-real transfer. It combines Bullet 4, the next generation of Bullet Physics, with articulated dynamics from the Tiny Differentiable Simulator and supports analytical and neural solvers. MMP runs a calibrated digital twin alongside a real robot. The twin tracks the robot and objects online, comparing observed and predicted motion to reveal gaps between simulation and reality. The robot can preview policies and select camera views to recover the pose of an occluded part. Under simulated occlusion, active viewing reduced median translation error from 21.9 to 1.08 mm. From one snapshot of an AgileX Piper cell with NIST Task Board 1, we ran 4,096 parallel rollouts of a gear-lifting policy. In a half-speed open-loop replay, the arm reproduced a regrasp predicted in an earlier preview. A prototype bridge connects the Piper simulation to RoboSimStudio. By replacing PyTorch PPO with custom CUDA PPO, we capture the CUDA physics engine, CUDA environment and PPO updates in a single CUDA graph. On one RTX 5090, training throughput increased by at least an order of magnitude on three tasks. The speedup over MuJoCo Warp + PyTorch PPO was 15.0x for Unitree Go2 locomotion. Against Isaac Lab + PyTorch PPO, speedups were 20.3x for NVIDIA Dex lifting with matched network widths and 10.2x for Wuji Hand 2 cube reorientation. In MMP, simulations can morph along a continuum of cost and fidelity during training and inference. A physics curriculum can vary the level of detail, tune solver iteration counts, switch solvers or combine analytical and neural models. In single-seed trials, our curricula cut training-loop time by 35.4% on MicroDuck and 11.1% on Wuji Hand 2 compared with using the final physics throughout. We also compare direct state prediction with iterative learned optimization using NeDO.

</details>

---

### [[20_Research/Papers/大模型/WISP_Dexterous_Manipulation_Policies_from_Scratch_via_Weight_Space_Programming|WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming]]

![[assets/2612.29333_figure.png|800]]

- **arXiv**: [2612.29333](https://arxiv.org/abs/2612.29333)
- **PDF**: https://arxiv.org/pdf/2612.29333
- **详细分析**: [[20_Research/Papers/大模型/WISP_Dexterous_Manipulation_Policies_from_Scratch_via_Weight_Space_Programming|WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming]]
- **作者**: Ziqian Wang, Haoyang Wu, Fan Yang, Dmitry Berenson
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人, 强化学习
- **相关性评分**: 2.3（加权：具身智能 1.5，大模型 0.3，强化学习 0.2，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming》归入 具身智能、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Can a vision-language model (VLM) use its knowledge of a task to control a dexterous hand without being queried at every control step? We introduce WISP (Weight-space Iterative Synthesis of Policies), in which a VLM designs a small neural network and writes its weights from scratch. During each rollout, the network controls the hand using joint and tactile feedback. Between rollouts, the VLM reviews camera images and sensor traces to revise the policy without gradients, demonstrations, rewards, or success labels. In simulation, WISP used at most 32 rollouts per task and achieved success rates within 2.5 percentage points of those of proximal policy optimization on all three tasks, which required tens of thousands of rollouts. On real hardware, WISP developed policies for six tasks in 2--13 rollouts (3.3--20 minutes) per task, with three policies succeeding in all 30 evaluation runs.

</details>

---

### [[20_Research/Papers/具身智能/Flow_Policy_Optimization_with_Steerable_Editing|Flow Policy Optimization with Steerable Editing]]

![[assets/2612.29330_figure.png|800]]

- **arXiv**: [2612.29330](https://arxiv.org/abs/2612.29330)
- **PDF**: https://arxiv.org/pdf/2612.29330
- **详细分析**: [[20_Research/Papers/具身智能/Flow_Policy_Optimization_with_Steerable_Editing|Flow Policy Optimization with Steerable Editing]]
- **作者**: Wenkai Guo, Ziwei Wang
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 具身智能, 机器人, 大模型
- **相关性评分**: 2.0（加权：具身智能 0.6，大模型 0.1，强化学习 0.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Flow Policy Optimization with Steerable Editing》归入 强化学习、具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OGBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Flow policies model multimodal actions and scale to generalist robot control, but optimizing them with online reinforcement learning remains costly in both interaction data and multi-step generation. Prior methods tilt the flow toward high-value actions or edit its samples, yet an action with low current value is still worth generating if an edit moves it into a high-value region. We introduce Steerable Flow Editing (SFEdit), which accounts for this by deriving both the tilt and the edit from a single proximal policy-improvement objective. A Wasserstein-smoothed KL regularizer yields an exact tilt-transport factorization: the flow favors actions by the value attainable after correction, net of the movement cost, and a proximal map performs the correction. The scaled proximal displacement provides the actor learning signal, and the same map determines the actions used for interaction and critic backups. We realize the resulting tilt through adjoint matching and introduce iQAM, an integrating-factor discretization that reduces the degradation of few-step learning without additional vector-Jacobian products. On 50 OGBench tasks across ten domains, SFEdit sets the state of the art with the highest final aggregate success online and in offline-to-online training on seven domains. On two fine-grained real-robot manipulation tasks, it nearly triples the success of a frozen $π_{0.5}$ policy within 45 minutes of online training. Project page: https://wkguo.github.io/SFEdit

</details>

---

### [[20_Research/Papers/强化学习/DexLoop_A_Scalable,_Generalizable,_Asynchronous_Learning_System_for_Real-World_Robot_Post-Training|DexLoop: A Scalable, Generalizable, Asynchronous Learning System for Real-World Robot Post-Training]]

![[assets/2612.29272_figure.png|800]]

- **arXiv**: [2612.29272](https://arxiv.org/abs/2612.29272)
- **PDF**: https://arxiv.org/pdf/2612.29272
- **详细分析**: [[20_Research/Papers/强化学习/DexLoop_A_Scalable,_Generalizable,_Asynchronous_Learning_System_for_Real-World_Robot_Post-Training|DexLoop: A Scalable, Generalizable, Asynchronous Learning System for Real-World Robot Post-Training]]
- **作者**: Long Yang, Xiaohang Shi, Xianchi Deng, Chao Wang, Siyu Zhang, Biao Wang, Zhiyu Duan, Ze Yu, Botao Liu, Kangjun Guo, Jie Zhao, Kai Liu...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《DexLoop: A Scalable, Generalizable, Asynchronous Learning System for Real-World Robot Post-Training》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：HIL-SERL, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Obtaining high-performance, deployable robot policies from real-world interaction remains costly in time, computation, and human effort. We present DexLoop, an asynchronous edge-cloud infrastructure for efficient real-robot policy post-training. DexLoop decouples robot execution from cloud-side learning, enabling asynchronous real-world interaction and policy improvement. In single-task evaluations on Dexmal Mirror robots, policies post-trained with DexLoop achieve 95.0% average autonomous success on 10 tasks from RoboChallenge Table30 V2 and 93.1% across 16 challenging manipulation tasks spanning long-horizon, deformable-object, contact-rich, and open-set scenarios. Moreover, the online HIL workflow reduces end-to-end post-training turnaround by 3.9-8.3x and operator collection time by 2x compared with iterative offline SFT + HG-DAgger. System evaluations further demonstrate concurrent operation across 1-16 physical robots and continued cloud training during injected client failures.

</details>

---

### [[20_Research/Papers/机器人/Multi-Robot_Pushing_with_Differential_Drive_Dynamics_in_Cluttered_Scenes|Multi-Robot Pushing with Differential Drive Dynamics in Cluttered Scenes]]

![[assets/2612.29101_figure.png|800]]

- **arXiv**: [2612.29101](https://arxiv.org/abs/2612.29101)
- **PDF**: https://arxiv.org/pdf/2612.29101
- **详细分析**: [[20_Research/Papers/机器人/Multi-Robot_Pushing_with_Differential_Drive_Dynamics_in_Cluttered_Scenes|Multi-Robot Pushing with Differential Drive Dynamics in Cluttered Scenes]]
- **作者**: Tilman Burghoff, Christoph Scherer, Marc Toussaint, Wolfgang Hönig
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《Multi-Robot Pushing with Differential Drive Dynamics in Cluttered Scenes》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Non-prehensile mobile manipulation is challenging, especially with non-holonomic robots. We plan motions for a team of differential drive robots to push an object in environments cluttered with obstacles. A central insight is that for fixed robot positions, the system kinematically behaves like a swerve-steering car, where each robot acts as a wheel and the robots' headings determine the center of rotation. Unlike a car, however, the robots can reposition themselves around the object. While this costs time, it enables sharper turns. A planner therefore has to decide when to push using an existing configuration and when to reconfigure. We propose an optimization-based planner that plans a sequence of arcs and reconfigurations. We propose constraints that avoid fixed time discretization and use a closed-form collision formulation, which enables long-horizon planning and pushing through narrow gaps. We show probabilistic completeness and that, empirically, our planner significantly outperforms the current state-of-the-art for holonomic robots and can compute effective solutions efficiently for the non-holonomic case. Additionally, we demonstrate that our model assumptions transfer successfully to the real world.

</details>

---

### [[20_Research/Papers/大模型/HERON-WorldRUA-Preview_Agentic_Robots_That_Understand_Their_World_Instead_of_Memorizing_Tasks|HERON-WorldRUA-Preview: Agentic Robots That Understand Their World Instead of Memorizing Tasks]]

![[assets/2612.29099_figure.png|800]]

- **arXiv**: [2612.29099](https://arxiv.org/abs/2612.29099)
- **PDF**: https://arxiv.org/pdf/2612.29099
- **详细分析**: [[20_Research/Papers/大模型/HERON-WorldRUA-Preview_Agentic_Robots_That_Understand_Their_World_Instead_of_Memorizing_Tasks|HERON-WorldRUA-Preview: Agentic Robots That Understand Their World Instead of Memorizing Tasks]]
- **作者**: Baorui Ma, Qihao Sun, Jiahui Yang, Zhiqiang Wang, Zheyuan Jiang, Chen Yu
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.1（加权：具身智能 0.3，大模型 0.3，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《HERON-WorldRUA-Preview: Agentic Robots That Understand Their World Instead of Memorizing Tasks》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Agentic robots place a frozen vision-language model in the control loop, promising generality where a new task requires only a new instruction. However, leading agents rely on per-task programs, skill pages, and practice memories, memorizing scene-tuned execution details that fail to transfer across tasks or novel objects. Our analysis of released agents places the bottleneck in execution rather than reasoning, as these per-task priors prove critical not over long horizons but in fine-grained contact and part mating, where most agents fail. This failure stems from encoding policies as code while leaving the physical environment unmodeled. Without tracking scene and grasped objects to validate motions before execution, agents detect unexpected contacts or missed grasps only in subsequent observations, precluding recovery. We therefore propose WorldRUA, a two-level agentic robot whose shared capability level models the robot embodiment, scene geometry, and grasped objects as an explicit state in code. Within each episode, an inner loop writes this state from calibrated RGB views, validates candidate trajectories via zero-step dry runs before execution, and corrects the state online through wrist-camera finger aperture sensing and contact reflexes. At the task level, specification reduces to the success criterion and at most five optional textual hints free of numerical values. Without practice, per-task programs, or depth input, WorldRUA achieves 71.74% success without hints and 74.44% with hints on RoboDojo, surpassing the 68.87% official leader, and transfers zero-shot to 126 unseen RoboVoLo tasks at 89.7%. Code will be released publicly.

</details>

---

### [[20_Research/Papers/强化学习/PEAR-Go_Learning_to_Use_Robots_Efficiently|PEAR-Go: Learning to Use Robots Efficiently]]

![[assets/2612.29072_figure.png|800]]

- **arXiv**: [2612.29072](https://arxiv.org/abs/2612.29072)
- **PDF**: https://arxiv.org/pdf/2612.29072
- **详细分析**: [[20_Research/Papers/强化学习/PEAR-Go_Learning_to_Use_Robots_Efficiently|PEAR-Go: Learning to Use Robots Efficiently]]
- **作者**: Zigeng Chen, Zhenxiong Tan, Ruonan Yu, Xinchao Wang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 强化学习, 大模型
- **相关性评分**: 1.1（加权：具身智能 0.3，大模型 0.1，强化学习 0.2，机器人 0.5）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《PEAR-Go: Learning to Use Robots Efficiently》归入 机器人、具身智能、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot-use agents (RUAs) control robots with general-purpose reasoning models. Reinforcement learning with a binary success reward trains them well but at a high cost. We trace this cost to two limitations of the binary reward. It cannot separate failures that nearly succeed from those that make no progress. Nor can it separate successes with brief reasoning from those with long reasoning. To address both limitations, we propose PEAR-Go, an efficient post-training method that improves RUA capabilities while substantially reducing training costs. Specifically, Atomic-Task Training addresses the first limitation by splitting demonstrations into short and verifiable tasks. The Thinking Allowance Reward addresses the second by discounting a success only for thinking beyond a per-turn allowance. At inference, we propose Action-aware Context Dropping to keep the context short by removing the reasoning and images of finished subtasks. On LIBERO, PEAR-Go reduces training costs by over 80% and inference token costs by 78%, while improving success rates from 73.4% to 76.5%. On the zero-shot RoboLab benchmark, it reduces inference token costs by 80% while improving success rates from 20.4% to 26.8%.

</details>

---

### [[20_Research/Papers/世界模型/URA_Universal_Real-World_Adaptation_for_Humanoid_Motion_Tracking_in_Minutes|URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes]]

![[assets/2612.29055_figure.png|800]]

- **arXiv**: [2612.29055](https://arxiv.org/abs/2612.29055)
- **PDF**: https://arxiv.org/pdf/2612.29055
- **详细分析**: [[20_Research/Papers/世界模型/URA_Universal_Real-World_Adaptation_for_Humanoid_Motion_Tracking_in_Minutes|URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes]]
- **作者**: Haozhe Jia, Yufan Zhou, Chunlin Peng, Youcheng Fan, Yuan Zhang, Boyu Yue, Haofei Lu, Chenghuai Lin, Yuxuan Ma, Xudong Xu, Jilong Wang, Li Yi...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 3.0（加权：具身智能 1.5，世界模型 0.2，机器人 1.3）
- **关联关键词**: Robotics, WorldModel

#### 研究背景与动机

《URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid motion trackers trained in simulation can lose accuracy on real hardware due to dynamics mismatches. We present URA (Universal Real-World Adaptation), which improves existing trackers from minutes of real experience without repeated simulator tuning. Our key idea is to retain dynamics knowledge acquired across humanoid embodiments as a reusable adaptation prior. URA builds on a privilege-free World-Action-Value (WAV) transformer pretrained across 61 humanoids to infer dynamics from proprioceptive history and robot physical descriptors. Limited real rollouts calibrate its world model, and differentiable imagined rollouts improve both its own actor and independently trained trackers, including GEAR-SONIC and ScaleBFM. On a healthy and an aged Unitree-G1, 5-10 minutes of rollouts reduce global tracking error on held-out motions by 5-21% across all 12 settings. Even calibration on a single walk improves other motions, demonstrating that physical experience can benefit a broader motion repertoire. A challenging dance specialist also benefits: four minutes of rollouts reduce global tracking error by 69%, addressing a remaining deployment gap without returning to a physics simulator. In simulation, URA recovers failing aerial skills, adapts to unseen humanoids, and outperforms a single-robot world model. Together, these results demonstrate data-efficient real-world improvement of both generalist and specialist humanoid trackers.

</details>

---

### [[20_Research/Papers/机器人/Generalized_Mean_Reflected_Mass_for_Subspace-Aware_Robot_Motion_and_Impact_Evaluation|Generalized Mean Reflected Mass for Subspace-Aware Robot Motion and Impact Evaluation]]

![[assets/2612.28982_figure.png|800]]

- **arXiv**: [2612.28982](https://arxiv.org/abs/2612.28982)
- **PDF**: https://arxiv.org/pdf/2612.28982
- **详细分析**: [[20_Research/Papers/机器人/Generalized_Mean_Reflected_Mass_for_Subspace-Aware_Robot_Motion_and_Impact_Evaluation|Generalized Mean Reflected Mass for Subspace-Aware Robot Motion and Impact Evaluation]]
- **作者**: Chaoyue Fei, Hafsa Nouhi, Gaoyuan Liu, Tom Lefebvre, Bram Vanderborght, Frederik Ostyn, Guillaume Crevecoeur, Greet Van de Perre
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Generalized Mean Reflected Mass for Subspace-Aware Robot Motion and Impact Evaluation》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reflected mass is widely used to assess collision severity in physical human-robot interaction. Mean reflected mass (MRM) summarizes this quantity by averaging over the full three-dimensional translational space. In rank-deficient or constrained settings, however, unreachable or task-irrelevant directions can dominate this average, and unbounded reflected mass causes MRM to diverge. We propose generalized mean reflected mass (GMRM), a dimension-adaptive metric that averages reflected mass over the reachable or task-specified subspace; it recovers MRM in full-rank three-dimensional task spaces and admits closed-form expressions for one- and two-dimensional subspaces. At the all-zero configuration of a SCARA manipulator, where the translational Jacobian has rank 2, GMRM was finite at 1.04 kg, whereas MRM diverged; on a Franka Panda, GMRM optimization reduced reflected mass within the selected subspace while increasing it outside. Hardware experiments further showed that GMRM can support reflected-mass-based motion optimization and control. The results illustrate the importance of aligning the evaluation subspace with expected contact directions.

</details>

---

### [[20_Research/Papers/具身智能/MOTIF_A_Language-Annotated_Motion_Capture_Dataset_with_Integrated_Fingers|MOTIF: A Language-Annotated Motion Capture Dataset with Integrated Fingers]]

![[assets/2612.28923_figure.png|800]]

- **arXiv**: [2612.28923](https://arxiv.org/abs/2612.28923)
- **PDF**: https://arxiv.org/pdf/2612.28923
- **详细分析**: [[20_Research/Papers/具身智能/MOTIF_A_Language-Annotated_Motion_Capture_Dataset_with_Integrated_Fingers|MOTIF: A Language-Annotated Motion Capture Dataset with Integrated Fingers]]
- **作者**: Jooyoung Bae, Kyung-Rok Rho, Chaeyoung Lee, Seong-Woo Kim
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.6（加权：具身智能 0.9，机器人 0.7）
- **关联关键词**: Robotics

#### 研究背景与动机

《MOTIF: A Language-Annotated Motion Capture Dataset with Integrated Fingers》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Human motion capture datasets, long used in computer graphics and animation, are now essential resources for humanoid robot learning. By retargeting human motions to robots and training them to track these motions, humanoid robots can perform diverse, natural human-like movements, including locomotion, sports, and object interaction. Motion capture datasets have recently also been released to support humanoid robot learning. However, existing human motion datasets primarily focus on whole-body motion and cover only a limited range of motion categories. We present MOTIF, a language-annotated motion capture dataset with integrated finger motion. MOTIF contains 7,620 motion clips (65.7 hours), including finger data. To support both computer animation and humanoid robot learning, we release the motions in BVH, SMPL-X, and Unitree G1 formats. We describe challenges in converting between these formats and present two solutions: rotation repair for BVH-to-SMPL-X conversion and T-pose continuation for robot retargeting. Each motion is annotated with three language captions designed for different use cases. MOTIF achieves motion quality comparable to state-of-the-art baselines for both whole-body and finger motion. Rotation repair reduces incorrect joint jumps from 7.65 to 2.71 per 100,000 steps, while T-pose continuation reduces mean wrist orientation error from 8.6 degrees to 1.7 degrees compared with the baseline. Finally, we demonstrate the dataset's utility for computer animation and humanoid motion tracking. A motion tracker trained only on MOTIF completes 98.2 percent of rollouts on unseen BONES-SEED clips.

</details>

---

### [[20_Research/Papers/机器人/Pose_Error_in_Robotics_A_Geometric_Tutorial_with_Complex_Numbers,_Quaternions_and_Dual_Quaternions|Pose Error in Robotics: A Geometric Tutorial with Complex Numbers, Quaternions and Dual Quaternions]]

![[assets/2612.28861_figure.png|800]]

- **arXiv**: [2612.28861](https://arxiv.org/abs/2612.28861)
- **PDF**: https://arxiv.org/pdf/2612.28861
- **详细分析**: [[20_Research/Papers/机器人/Pose_Error_in_Robotics_A_Geometric_Tutorial_with_Complex_Numbers,_Quaternions_and_Dual_Quaternions|Pose Error in Robotics: A Geometric Tutorial with Complex Numbers, Quaternions and Dual Quaternions]]
- **作者**: Andrea Pupa, Dario Onfiani, Cristian Secchi
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics

#### 研究背景与动机

《Pose Error in Robotics: A Geometric Tutorial with Complex Numbers, Quaternions and Dual Quaternions》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕论文提出的建模、算法或系统设计进行实验验证。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Regulating the pose of a robot, i.e. its position and orientation, is one of the most common tasks in robotics. However, the error between two orientations is a frequent source of confusion and of implementation errors, since rotations do not form a vector space. Moreover, several orientation errors, based on Euler angles, rotation matrices or quaternions, are often used interchangeably, and position and orientation errors are typically stacked into a single vector, while dual quaternions lead to a coupled error. This work presents a tutorial for roboticists that derives the pose error from a single geometric principle: the error coincides in value with the velocity that, held constant for a unit of time, brings the robot from the current configuration to the desired one. This principle is applied to planar rotations with unit complex numbers, to spatial rotations with unit quaternions, and to rigid-body poses with unit dual quaternions, where the resulting motion is the screw motion of the Mozzi-Chasles theorem. In all cases the error follows from the logarithm of the relative configuration, and the kinematic proportional law makes it decay exponentially along this motion. These results are known in geometric control, and the aim of this work is to make them accessible to roboticists, together with the numerical details that a correct implementation requires and reference implementations in Python and C++. Three simulations in MuJoCo, on a differential-drive robot and on a UR5e manipulator, compare the logarithmic error with the classical alternatives, and the coupled with the decoupled pose error. The logarithmic error turns the mobile robot by 36 instead of 324 degrees, and on 200 random reorientations of a rigid body it reaches 1 degree within 5.2 seconds, while the Euler-angle error moves the orientation away from the target in 39 cases.

</details>

---

### [[20_Research/Papers/具身智能/Timestep_Sampling_A_Framework_for_Adding_Explicit_Time_Optimisation_to_MPPI_in_Robot_Motion_Planning|Timestep Sampling: A Framework for Adding Explicit Time Optimisation to MPPI in Robot Motion Planning]]

![[assets/2612.28852_figure.png|800]]

- **arXiv**: [2612.28852](https://arxiv.org/abs/2612.28852)
- **PDF**: https://arxiv.org/pdf/2612.28852
- **详细分析**: [[20_Research/Papers/具身智能/Timestep_Sampling_A_Framework_for_Adding_Explicit_Time_Optimisation_to_MPPI_in_Robot_Motion_Planning|Timestep Sampling: A Framework for Adding Explicit Time Optimisation to MPPI in Robot Motion Planning]]
- **作者**: Zhenyu Gao, Yuanchang Liu, Cunjia Liu, Yunda Yan
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.3（加权：具身智能 0.6，机器人 1.7）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Timestep Sampling: A Framework for Adding Explicit Time Optimisation to MPPI in Robot Motion Planning》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots often need to complete tasks as quickly as possible while respecting physical constraints. Several variants of model predictive path integral (MPPI) control encourage faster task completion indirectly by rewarding progress over a fixed time horizon. To optimise the time horizon explicitly, we propose Time-Optimal MPPI (TO-MPPI), a flexible extension to existing MPPI methods that introduces only one additional continuous decision variable. By jointly sampling the control sequence and the prediction timestep, TO-MPPI allows rollouts within the same update to span different time horizons while keeping the number of prediction steps fixed. A variational inference formulation yields shared importance weights for updating both variables. When the optimised timestep is shorter than the system's control period, an execution alignment step adapts the resulting plan for execution. Across three case studies involving autonomous racing, rocket landing and mobile robot navigation, timestep sampling reduces mean task completion time by 19-52% for standard MPPI and 19-44% for MPPI with progress costs, with modest computational overhead.

</details>

---

### [[20_Research/Papers/具身智能/Graph2Act-VLA_Enhancing_Long-Horizon_Manipulation_with_Object-Centric_Graph_Representations_of_Stage_Goals|Graph2Act-VLA: Enhancing Long-Horizon Manipulation with Object-Centric Graph Representations of Stage Goals]]

![[assets/2612.28606_figure.png|800]]

- **arXiv**: [2612.28606](https://arxiv.org/abs/2612.28606)
- **PDF**: https://arxiv.org/pdf/2612.28606
- **详细分析**: [[20_Research/Papers/具身智能/Graph2Act-VLA_Enhancing_Long-Horizon_Manipulation_with_Object-Centric_Graph_Representations_of_Stage_Goals|Graph2Act-VLA: Enhancing Long-Horizon Manipulation with Object-Centric Graph Representations of Stage Goals]]
- **作者**: Shuai Shao, Yao Li, Chenxi Li, Yuxuan Xiao, WeiKai Shi, Wuyang Zhang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Graph2Act-VLA: Enhancing Long-Horizon Manipulation with Object-Centric Graph Representations of Stage Goals》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：GraSP-VLA, Graph2Act-VLA, GraphCoT-VLA, ProGAL-VLA, RLBench, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent Vision-Language-Action (VLA) models have explored intermediate subgoal representations to guide action generation in long-horizon manipulation. However, existing representations face a fundamental trade-off: semantic subtasks provide concise task descriptions but lack explicit object-state and spatial constraints at the subgoal stage, whereas subgoal images capture complete target object configurations but introduce task-irrelevant background information. To address these limitations, we propose Graph2Act-VLA, a VLA model that learns object-centric stage goals to guide coarse-to-fine action generation. Specifically, we represent each stage goal as a Subgoal Object-State Graph, where nodes encode target object positions and edges capture pairwise spatial relations, providing a compact representation of desired object configurations without reconstructing entire target scenes. An Object-Slot Goal Prediction (OSGP) module encodes these structured goals into intermediate tokens for VLA policy conditioning. To translate object-level goals into actionable motion guidance, a Coarse Motion Guidance (CMG) module in the action expert predicts coarse 3D waypoints towards the stage goal, which guide fine-grained action chunk generation. Extensive experiments across seven simulation tasks and four long-horizon real-world tasks demonstrate that Graph2Act-VLA achieves mean manipulation success rates of 62.4% and 73.5%, respectively, outperforming the strongest baselines by 9.7 and 22.5 percentage points. Ablation studies further validate the benefits of structured subgoal representations and coarse-to-fine action generation.

</details>

---

### [[20_Research/Papers/强化学习/Agent-Centric_Scene_Initialization_and_Future-Replacement_Policy_Optimization_for_Realistic_Traffic_Simulation|Agent-Centric Scene Initialization and Future-Replacement Policy Optimization for Realistic Traffic Simulation]]

![[assets/2612.28604_figure.png|800]]

- **arXiv**: [2612.28604](https://arxiv.org/abs/2612.28604)
- **PDF**: https://arxiv.org/pdf/2612.28604
- **详细分析**: [[20_Research/Papers/强化学习/Agent-Centric_Scene_Initialization_and_Future-Replacement_Policy_Optimization_for_Realistic_Traffic_Simulation|Agent-Centric Scene Initialization and Future-Replacement Policy Optimization for Realistic Traffic Simulation]]
- **作者**: Ke Guo, Chen Lv
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.1（加权：大模型 0.5，强化学习 0.6）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Agent-Centric Scene Initialization and Future-Replacement Policy Optimization for Realistic Traffic Simulation》归入 强化学习、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：RLFTSim, VectorWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Testing autonomous vehicles in simulation requires realistic scene initialization and closed-loop behavior simulation. Existing scene initializers predict all poses in the ego vehicle's frame, which can cause vehicle overlap and lane misalignment. We propose Agent-Centric Flow (ACF), a flow-matching scene initializer that predicts each agent's pose in its own frame to learn local relations and applies collision guidance to physical states. For behavior simulation, recent policy fine-tuning methods give all actions of a rollout the same credit, so a collision can penalize unrelated agents. We therefore propose future-replacement (FR) credit, which credits each action by replacing the acting agent's future statistics with their mean over the other rollouts and recomputing the reward, without a critic or computationally expensive additional simulation. ACF outperforms state-of-the-art scene initializers on nearly all initial-scene metrics and all closed-loop metrics. A SMART-based policy fine-tuned with FR achieves state-of-the-art realism on the Waymo Sim Agents benchmark, and our simulator ranks first among closed-loop methods on the Waymo Scenario Generation benchmark.

</details>

---

### [[20_Research/Papers/具身智能/One_Space,_Dynamically_Many_Detectors_OOD_and_Few-Shot_Detection_of_Adversarial_Inputs_to_VLA_Policies,_Toward_Self-Evolving_Robot_Defenses|One Space, Dynamically Many Detectors: OOD and Few-Shot Detection of Adversarial Inputs to VLA Policies, Toward Self-Evolving Robot Defenses]]

![[assets/2612.28459_figure.png|800]]

- **arXiv**: [2612.28459](https://arxiv.org/abs/2612.28459)
- **PDF**: https://arxiv.org/pdf/2612.28459
- **详细分析**: [[20_Research/Papers/具身智能/One_Space,_Dynamically_Many_Detectors_OOD_and_Few-Shot_Detection_of_Adversarial_Inputs_to_VLA_Policies,_Toward_Self-Evolving_Robot_Defenses|One Space, Dynamically Many Detectors: OOD and Few-Shot Detection of Adversarial Inputs to VLA Policies, Toward Self-Evolving Robot Defenses]]
- **作者**: Jonathan Brokman, Sindhu Padakandla, Roman Vainshtein
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.7（加权：具身智能 1.8，机器人 0.9）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《One Space, Dynamically Many Detectors: OOD and Few-Shot Detection of Adversarial Inputs to VLA Policies, Toward Self-Evolving Robot Defenses》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DropVLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies are vulnerable to adversarial patches, pixel perturbations, malicious instructions, and backdoor triggers. Attacks arising mid-execution are particularly dangerous, as they can induce irreversible physical damage. Existing defences face a trade-off: out-of-distribution (OOD) detectors can identify unseen threats, while supervised detectors recognise known attacks but require labelled data, maintenance, and deployment delays. We propose a unified detection framework operating in the policy's internal activation space, enabling immediate adaptation to newly observed attacks without training separate classifiers. Our few-shot approach builds on a mechanistic observation: within an OOD-sensitive subspace, activations exhibit largely random directions during clean execution, whereas attack onset induces directions that are consistent across episodes and tasks. The main result is a highly efficient OOD $\rightarrow$ few-shot supervision detector. For practical use we propose to exploit this by dynamically identifying and storing attack-induced directions in a reusable bank, constructed from verified alerts without hand-labelled training data. Evaluations across VLA policies and attack types show that this bank substantially improves detection over the initial OOD baseline, achieving detection rates of 82--97\%, while maintaining zero execution lag.

</details>

---

### [[20_Research/Papers/具身智能/GAF-WAM_Geometry-Aligned_Features_for_Direct_Geometric_Conditioning_within_the_Action_Expert_in_World_Action_Models|GAF-WAM: Geometry-Aligned Features for Direct Geometric Conditioning within the Action Expert in World Action Models]]

![[assets/2612.28387_figure.png|800]]

- **arXiv**: [2612.28387](https://arxiv.org/abs/2612.28387)
- **PDF**: https://arxiv.org/pdf/2612.28387
- **详细分析**: [[20_Research/Papers/具身智能/GAF-WAM_Geometry-Aligned_Features_for_Direct_Geometric_Conditioning_within_the_Action_Expert_in_World_Action_Models|GAF-WAM: Geometry-Aligned Features for Direct Geometric Conditioning within the Action Expert in World Action Models]]
- **作者**: Ying Chai, Chenghong Li, Yu Li, Rong Zhang, Yushuo Chen, Kaida Shi, Wei Min, Yebin Liu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《GAF-WAM: Geometry-Aligned Features for Direct Geometric Conditioning within the Action Expert in World Action Models》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World, SpatialVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic manipulation requires precise 3D spatial reasoning, yet world action models (WAMs) built on pretrained video generators operate on appearance-centric representations that are poorly matched to the 3D space in which actions are defined. Geometry naturally bridges this gap, but many existing geometry-aware WAMs primarily introduce geometric information through auxiliary supervision on the video backbone, leaving the action expert to access geometric cues indirectly through visual representations rather than direct geometric conditioning. We propose GAF-WAM, a world action model in which geometry serves as an explicit interface between future prediction and action generation. A frozen VGGT encodes current geometry, while a lightweight Geometry Adapter maps predictive video features to future geometric features; both directly condition the action expert through parallel cross-attention. GAF-WAM achieves average success rates of 99.15% on LIBERO and 92.37% on RoboTwin 2.0, and ablations show that both geometric anchoring and action-driven adaptation contribute. Real-world dual-arm experiments further show effective manipulation as spatial relationships evolve.

</details>

---

### [[20_Research/Papers/具身智能/GrimoDex_How_Far_Can_Robot-Use_Agents_Reach_in_Cross-Embodiment_Dexterous_Manipulation|GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?]]

![[assets/2612.28344_figure.png|800]]

- **arXiv**: [2612.28344](https://arxiv.org/abs/2612.28344)
- **PDF**: https://arxiv.org/pdf/2612.28344
- **详细分析**: [[20_Research/Papers/具身智能/GrimoDex_How_Far_Can_Robot-Use_Agents_Reach_in_Cross-Embodiment_Dexterous_Manipulation|GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?]]
- **作者**: Wenhui Huang, Tianyu Li, Yuman Gao, Daoyuan Zhu, Jianfei Yang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.4（加权：具身智能 1.8，大模型 0.5，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：GigaWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent work has shown that robot-use agents (RUA) can develop policies for gripper-based manipulation through online exploration and recursive self-improvement (RSI). Yet it remains unclear how far RUA can reach in dexterous manipulation across embodiments. A central challenge is that coordinating multiple fingers for stable manipulation requires physical knowledge of each dexterous hand, which varies across embodiments, and inference of contact states that vision alone cannot reliably reveal. To bridge this gap, we present GrimoDex, a physically grounded RUA framework for cross-embodiment dexterous manipulation that follows the code-as-policy (CaP) paradigm. Our key idea is to guide exploration across embodiments with physical knowledge while leveraging tactile feedback to refine policies. GrimoDex combines this knowledge with object-agnostic gestures and robot-agnostic primitives to discover object-centric grasps and accumulate reusable skills across tasks. At test time, the resulting policies run as standalone programs without demonstrations or language model calls. Across all 26 contact-rich bimanual tasks and 12 arm--hand configurations in Bench2Dex, GrimoDex achieves the state-of-the-art success rate of 80.3%, outperforming all the existing vision-language-action models, world action models, and RUA on the leaderboard. Our primary aim, however, is to understand what determines this performance. By tracing policy revisions across trials and conducting targeted ablations, we derive four insights into what enables and limits RUA in dexterous manipulation. At this early stage of RUA research, we hope our findings guide efforts to scale dexterous manipulation for agentic robots with fewer human demonstrations and that our programs can in turn generate demonstrations for cross-embodiment policy learning.

</details>

---

### [[20_Research/Papers/具身智能/Unsupervised_Discovery_of_Kinematics-Regularized_Action_Abstractions_for_Robotic_Manipulation|Unsupervised Discovery of Kinematics-Regularized Action Abstractions for Robotic Manipulation]]

![[assets/2612.28315_figure.png|800]]

- **arXiv**: [2612.28315](https://arxiv.org/abs/2612.28315)
- **PDF**: https://arxiv.org/pdf/2612.28315
- **详细分析**: [[20_Research/Papers/具身智能/Unsupervised_Discovery_of_Kinematics-Regularized_Action_Abstractions_for_Robotic_Manipulation|Unsupervised Discovery of Kinematics-Regularized Action Abstractions for Robotic Manipulation]]
- **作者**: Weiyuan Liu, Zhexi Wen, Zhi Hou, Bing Han, Zelin Nie, Zhibin Zhao, Xuefeng Chen
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.2，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Unsupervised Discovery of Kinematics-Regularized Action Abstractions for Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：ATOM-Bench, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots can perform increasingly diverse manipulation tasks, yet bridging short action chunks and whole processes for long-horizon execution remains challenging. In this work, we propose a variational framework for the unsupervised discovery of action abstractions from unsegmented demonstrations. Our central insight is that an effective action abstraction should capture a manipulation segment that is both learnable by the action policy and consistent in its local kinematic process. To realize this, we jointly infer variable-length skill segments and assignments by coupling action reconstruction with shared motion templates. These discovered abstractions in turn supervise specialized action experts and a causal router, enabling adaptive, coherent skill execution across long horizons. On RoboTwin, our method discovers four reusable skills, each parameterized by a 65M-parameter MLP expert, achieving a 90.7% average success rate. Real-robot evaluations across four tasks further yield a 79.5% mean success rate, outperforming $π_{0.5}$ by 14.5 percentage points while enabling multi-stage towel manipulation and few-shot cross-task adaptation.

</details>

---

### [[20_Research/Papers/强化学习/PianoDream_Sample-Efficient_Dexterous_Piano_Playing_through_Differentiable_World_Models|PianoDream: Sample-Efficient Dexterous Piano Playing through Differentiable World Models]]

![[assets/2612.28310_first_page.png|800]]

- **arXiv**: [2612.28310](https://arxiv.org/abs/2612.28310)
- **PDF**: https://arxiv.org/pdf/2612.28310
- **详细分析**: [[20_Research/Papers/强化学习/PianoDream_Sample-Efficient_Dexterous_Piano_Playing_through_Differentiable_World_Models|PianoDream: Sample-Efficient Dexterous Piano Playing through Differentiable World Models]]
- **作者**: Shengyuan Wang, Chunjia Zhu, Fengli Xu, Wei Wu, Chen Gao, Yong Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人, 强化学习
- **相关性评分**: 2.6（加权：具身智能 1.5，强化学习 0.2，世界模型 0.6，机器人 0.3）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《PianoDream: Sample-Efficient Dexterous Piano Playing through Differentiable World Models》归入 具身智能、世界模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Bimanual piano playing is a demanding test of dexterous manipulation. Reinforcement learning for this task typically trains a separate model-free policy for each piece over millions of environment steps, and the contact physics it acquires remains implicit in a value function tied to that piece's score. Different pieces, however, share the same hand and key dynamics and differ only in the score, which also specifies the reward directly. We introduce PianoDream, a differentiable world-model reinforcement learning method that learns a single score-independent model of these dynamics and turns a score into motion by differentiating its reward through a few predicted steps. Three designs adapt it to contact-rich control: idle fingers are prepared before their notes, short rollouts cover the near-term effects of each action, and state values are learned at real states for the current policy. Across the 12 ETUDE-12 pieces, PianoDream reaches a mean F1 of 0.785, compared with 0.561 for DroQ, scores higher on every piece, and reaches 0.522 after only 64k environment steps, compared with 0.122. One multi-piece PianoDream policy plays ten held-out pieces zero-shot with F1 0.516, compared with 0.270 for DroQ. Our analysis bounds the policy-gradient error by model and critic errors, explaining why a few model steps from real states suffice and why experience transfers across pieces only with reachable goals.

</details>

---

### [[20_Research/Papers/机器人/An_Effective_Energy_Consumption_Prediction_Model_in_Robot-assisted_Additive_Manufacturing_Using_Physics-informed_LSTM_Neural_Network|An Effective Energy Consumption Prediction Model in Robot-assisted Additive Manufacturing Using Physics-informed LSTM Neural Network]]

![[assets/2612.28301_first_page.png|800]]

- **arXiv**: [2612.28301](https://arxiv.org/abs/2612.28301)
- **PDF**: https://arxiv.org/pdf/2612.28301
- **详细分析**: [[20_Research/Papers/机器人/An_Effective_Energy_Consumption_Prediction_Model_in_Robot-assisted_Additive_Manufacturing_Using_Physics-informed_LSTM_Neural_Network|An Effective Energy Consumption Prediction Model in Robot-assisted Additive Manufacturing Using Physics-informed LSTM Neural Network]]
- **作者**: Chenglin Li, Yecheng Jiao, Kai Ren, Ning Liu, Yunfeng Zhang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.3，机器人 1.5）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《An Effective Energy Consumption Prediction Model in Robot-assisted Additive Manufacturing Using Physics-informed LSTM Neural Network》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot-assisted additive manufacturing (AM) has been widely adopted in industrial applications, particularly for fabricating large-scale parts. This requires long-duration robotic operation and irregular motor motion, making energy consumption (EC) modeling particularly challenging. Existing robotic dynamics analysis and pure data-driven approaches fail to capture the nonlinear EC patterns under complex constraints, restricting further application in energy-efficient AM planning. This paper presents a novel hybrid robot EC modeling framework that combines robot physics model with long short-term memory(LSTM) networks. It enables accurate EC prediction for unseen deposition patterns in robot-assisted AM. The framework firstly computes joint-level motor currents from the robot physics model and then applies joint-specific current LSTM (C-LSTM) networks to compensate for residual errors. A separate EC LSTM model further maps the compensated currents to instantaneous power and total EC. Experimental validation on six representative deposition patterns showed that the proposed method reduces EC prediction error from 9.78% to 1.01% on fully unseen trajectories. More importantly, the framework supports pre-execution EC estimation for arbitrary deposition paths, enabling energy-efficient motion planning prior to actual printing. To the best of authors' knowledge, this is the first trajectory-dependent EC modeling framework for robot-assisted AM, offering a physically interpretable yet generalizable solution for next-generation intelligent and sustainable manufacturing systems.

</details>

---

### [[20_Research/Papers/大模型/SuperServo_How_Can_Precise_System_0_Empower_System_2_for_Robotics|SuperServo: How Can Precise System 0 Empower System 2 for Robotics?]]

![[assets/2612.28275_figure.png|800]]

- **arXiv**: [2612.28275](https://arxiv.org/abs/2612.28275)
- **PDF**: https://arxiv.org/pdf/2612.28275
- **详细分析**: [[20_Research/Papers/大模型/SuperServo_How_Can_Precise_System_0_Empower_System_2_for_Robotics|SuperServo: How Can Precise System 0 Empower System 2 for Robotics?]]
- **作者**: Jindou Jia, Tuo An, Kuangji Zuo, Zhuoyuan Yu, Jingliang Li, Bofan Lyu, Jiaqi Bai, Jiahua Dong, Jianfei Yang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《SuperServo: How Can Precise System 0 Empower System 2 for Robotics?》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A foundation model such as Skydive (System 2) can plan robot actions from visual feedback without a separately trained visuomotor policy (System 1). What the model sees next depends on how accurately the low-level controller (System 0) executes its plan. Here we introduce SuperServo, which combines smooth trajectory planning with precise control to execute the decisions of a foundation model. The model plans a sequence of three-dimensional waypoints and can revise them as the scene changes. Between decisions, the controller tracks the trajectory and compensates for disturbances at 500 Hz. In simulation, SuperServo enables fast transfers, precision insertion, long-horizon manipulation, and disturbance rejection, as well as conveyor picking and dynamic obstacle avoidance. In socket placement, Skydive completes the task with one plan and takes 75% less time than with directional control. Under a 10 N lateral push, SuperServo reduces RMS tracking error on the same trajectory by 94% relative to computed torque control. These results suggest that precise execution can help foundation models carry out longer sequences of actions between decisions.

</details>

---

### [[20_Research/Papers/大模型/Ego2Robot_Generating_Object-Centric_Robot_Demonstrations_from_Egocentric_Videos_with_Astra|Ego2Robot: Generating Object-Centric Robot Demonstrations from Egocentric Videos with Astra]]

![[assets/2612.28251_figure.png|800]]

- **arXiv**: [2612.28251](https://arxiv.org/abs/2612.28251)
- **PDF**: https://arxiv.org/pdf/2612.28251
- **详细分析**: [[20_Research/Papers/大模型/Ego2Robot_Generating_Object-Centric_Robot_Demonstrations_from_Egocentric_Videos_with_Astra|Ego2Robot: Generating Object-Centric Robot Demonstrations from Egocentric Videos with Astra]]
- **作者**: Jianli Sun, Yonglin Tian
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《Ego2Robot: Generating Object-Centric Robot Demonstrations from Egocentric Videos with Astra》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Converting monocular human videos into robot demonstrations remains fragile: direct hand-retargeting breaks under camera shake, contact occlusion, and human-to-robot morphology mismatch, while full-scene 3D reconstruction fails at millimeter contact tolerances in cluttered environments. Building on the multimodal spatial reasoning and program-synthesis capabilities of GPT 6.3 Astra, we present Ego2Robot, an object-centric real-to-sim replay framework that recovers task outcomes, support surfaces, and contact constraints rather than copying human joint kinematics. Ego2Robot pairs GPT 6.3 Astra object programs with selective MuJoCo simulation strictly for active interacting bodies, while keeping static clutter in a camera-registered photographic layer (retaining 64.77% of observed pixels across 53 tabletop runs). Planned motions generalize across fixed arms, dual manipulators, and a 16-DoF Allegro hand under automated 960 Hz physics verification and source-frame synchronization. Across 64 manipulation trajectories from public human videos, replay cuts median object center error from 11.11% to 4.98% of the image diagonal across 3,005 visible pairs. On two arms fitted with an Allegro hand, opposition-frame fitting lifts motion passes from 13 to 45 of 128 and preload control achieves 10/10 strict free-object grasps. Recentering from initial displacement recovers strict passes from 71 to 130 of 145 paired perturbations (+40.69 pp), at a median 31.13 s local runtime and USD 13.97 total API cost.

</details>

---

### [[20_Research/Papers/具身智能/ST-ICL_Spatiotemporal_In-Context_Learning_from_Demonstrations_for_Robotic_Manipulation|ST-ICL: Spatiotemporal In-Context Learning from Demonstrations for Robotic Manipulation]]

![[assets/2612.28200_figure.png|800]]

- **arXiv**: [2612.28200](https://arxiv.org/abs/2612.28200)
- **PDF**: https://arxiv.org/pdf/2612.28200
- **详细分析**: [[20_Research/Papers/具身智能/ST-ICL_Spatiotemporal_In-Context_Learning_from_Demonstrations_for_Robotic_Manipulation|ST-ICL: Spatiotemporal In-Context Learning from Demonstrations for Robotic Manipulation]]
- **作者**: Yiding Tian, Yixiang Chen, Shixiong Xu, Changyuan Wen, Hongyuan Yu, Yan Huang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《ST-ICL: Spatiotemporal In-Context Learning from Demonstrations for Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OpenVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Adapting robotic manipulation policies to new tasks often requires additional data collection and training. In-context learning allows robots to adapt to new tasks from a single demonstration without task-specific training. However, extracting task-relevant information requires understanding both the temporal structure and spatial content of the demonstration. To address this challenge, we propose ST-ICL, a spatiotemporal in-context learning approach that trains policies to exploit demonstration context during execution. Specifically, Temporal Alignment aligns the current execution stage with relevant demonstration segments, and Motion-Guided Perception highlights motion-relevant regions via optical flow. To evaluate in-context generalization, we introduce RoboCasa-ICL, a benchmark covering novel compositions of seen task components and unseen objects or placement targets. ST-ICL achieves the best performance on both seen and unseen tasks, reaching 28.9% average success on unseen tasks, 7.3 percentage points above the strongest baseline. In real-world Franka Research 3 experiments, it achieves 65.0% success on unseen tasks, outperforming $π_{0.5}$ (42.5%).

</details>

---

### [[20_Research/Papers/具身智能/Gae-WAM_Aligning_Visual_and_Action_Predictions_through_Geometric_Action_Effects|Gae-WAM: Aligning Visual and Action Predictions through Geometric Action Effects]]

![[assets/2612.28177_figure.png|800]]

- **arXiv**: [2612.28177](https://arxiv.org/abs/2612.28177)
- **PDF**: https://arxiv.org/pdf/2612.28177
- **详细分析**: [[20_Research/Papers/具身智能/Gae-WAM_Aligning_Visual_and_Action_Predictions_through_Geometric_Action_Effects|Gae-WAM: Aligning Visual and Action Predictions through Geometric Action Effects]]
- **作者**: Zhirui Sun, Qin Wan, Xulong Bai, Chubin Zhang, Jianan Wang, Yansong Tang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Robotics

#### 研究背景与动机

《Gae-WAM: Aligning Visual and Action Predictions through Geometric Action Effects》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World action models (WAMs) use future visual prediction to support robot action learning. Complete future observations contain object motion, backgrounds, and textures, but not all of this information is directly relevant to action selection. How can action prediction emphasize task-relevant information in visual predictions? We propose Gae-WAM, a WAM architecture that connects visual and action predictions through a shared representation of camera-relative target projection changes and estimated world-frame target displacement. Modeling these changes as geometric action effects brings object-focused information from visual predictions into action-side supervision without substantial additional inference overhead. We find that geometric action effect modeling is effective for robot manipulation. We compare Gae-WAM with other methods on multiple simulation benchmarks and Astribot S1 real-world tasks. Gae-WAM achieves higher aggregate success, with gains under camera-viewpoint and spatial-configuration changes. Shared-representation and training-objective ablations support the contributions of geometric references and cross-branch consistency to manipulation performance.

</details>

---

### [[20_Research/Papers/具身智能/GoWAM_World_Action_Models_with_Subgoal_Imagination|GoWAM: World Action Models with Subgoal Imagination]]

![[assets/2612.28160_figure.png|800]]

- **arXiv**: [2612.28160](https://arxiv.org/abs/2612.28160)
- **PDF**: https://arxiv.org/pdf/2612.28160
- **详细分析**: [[20_Research/Papers/具身智能/GoWAM_World_Action_Models_with_Subgoal_Imagination|GoWAM: World Action Models with Subgoal Imagination]]
- **作者**: Jindi Lv, Junyi Bao, Chenxi Cheng, Peng Li, Guangqiang Wang, Yang Wang, Yun Ye, Xiaofeng Wang, Yuhao Zhou, Hongjie Wu, Chunlin Zhou, Jiancheng Lv...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《GoWAM: World Action Models with Subgoal Imagination》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World Action Models (WAMs) jointly predict future visual dynamics and robot actions, offering a promising paradigm for robotic manipulation. However, predicting how the environment evolves does not necessarily indicate what state the robot should reach to complete its current subtask, limiting progress awareness in long-horizon tasks. We propose GoWAM, a goal-aware World Action Model that introduces subgoal imagination to guide long-horizon action learning. By jointly predicting short-horizon future frames and subtask completion states, GoWAM complements local dynamics prediction with goal-directed visual supervision. We further incorporate subtask-structured historical memory to capture task progress and joint video--action self-distillation to transfer memory-conditioned knowledge to a memory-free student, enabling efficient action prediction without historical memory or video rollout at inference. Experiments on LIBERO-Plus and RoboDojo demonstrate competitive performance without prior robot-data pretraining, including an average score of 10.64 on RoboDojo. Across three real-world manipulation tasks, GoWAM achieves 90% overall success. Notably, on a challenging 20-subtask handbag-packing task involving deformable objects, GoWAM outperforms the robot-data-pretrained $π_{0.5}$ by 50 percentage points in success rate.

</details>

---

### [[20_Research/Papers/具身智能/DAS-Sim2Real_A_Decoupled_Actuator--Spring_Sim2Real_Framework_for_Reinforcement_Learning_with_High-Reduction-Ratio,_Low-Stiffness_Series_Elas|DAS-Sim2Real: A Decoupled Actuator--Spring Sim2Real Framework for Reinforcement Learning with High-Reduction-Ratio, Low-Stiffness Series Elastic Actuators]]

![[assets/2612.28140_figure.png|800]]

- **arXiv**: [2612.28140](https://arxiv.org/abs/2612.28140)
- **PDF**: https://arxiv.org/pdf/2612.28140
- **详细分析**: [[20_Research/Papers/具身智能/DAS-Sim2Real_A_Decoupled_Actuator--Spring_Sim2Real_Framework_for_Reinforcement_Learning_with_High-Reduction-Ratio,_Low-Stiffness_Series_Elas|DAS-Sim2Real: A Decoupled Actuator--Spring Sim2Real Framework for Reinforcement Learning with High-Reduction-Ratio, Low-Stiffness Series Elastic Actuators]]
- **作者**: Manabu Endo, Yuta Koda, Norio Nagatsuka
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 具身智能, 机器人
- **相关性评分**: 1.9（加权：具身智能 0.6，强化学习 0.8，机器人 0.5）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《DAS-Sim2Real: A Decoupled Actuator--Spring Sim2Real Framework for Reinforcement Learning with High-Reduction-Ratio, Low-Stiffness Series Elastic Actuators》归入 强化学习、具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real2Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning has significantly improved the locomotion capability of legged robots, but Sim2Real transfer remains challenging for robots equipped with low-stiffness series elastic actuators (SEAs), where large spring deformation causes substantial discrepancies between actuator- and joint-side motions. In this paper, we propose DAS-Sim2Real, a decoupled actuator--spring Sim2Real framework for low-stiffness SEAs that integrates high-gain actuator-space control, decoupled actuator--spring modeling, and corresponding policy action and observation design. In the decoupled representation, the closed-loop actuator dynamics are modeled as a second-order system with time delay, while the spring torque is computed from spring deflection using Hooke's law. An applicability assessment across all three SEAs showed normalized RMS differences of 0.76--2.63% between the actuator responses under the foot-contact and foot-suspended conditions, and a model identified from a single SEA was reused unchanged across all three identical SEA units. A policy trained entirely in simulation maintained continuous hopping throughout all three 5-s hardware trials on a 3-DoF single-legged robot, with mean flight times of 151, 153, and 156 ms. In contrast, an ideal-actuator ablation that neglected the identified closed-loop actuator dynamics failed to maintain continuous hopping throughout any of the three 5-s hardware trials. These results demonstrate zero-shot Sim2Real transfer with DAS-Sim2Real on the tested low-stiffness SEA platform.

</details>

---

### [[20_Research/Papers/具身智能/Stop_Going_Back_and_Forth_Closed-Loop_Global_Spatial_Memory_for_Lifelong_Object_Navigation|Stop Going Back and Forth: Closed-Loop Global Spatial Memory for Lifelong Object Navigation]]

![[assets/2612.28129_figure.png|800]]

- **arXiv**: [2612.28129](https://arxiv.org/abs/2612.28129)
- **PDF**: https://arxiv.org/pdf/2612.28129
- **详细分析**: [[20_Research/Papers/具身智能/Stop_Going_Back_and_Forth_Closed-Loop_Global_Spatial_Memory_for_Lifelong_Object_Navigation|Stop Going Back and Forth: Closed-Loop Global Spatial Memory for Lifelong Object Navigation]]
- **作者**: Yuanfeng Hu, Zeyi Liu, Zixuan Chen, Jing Zhou, Keke Huang, Chunhua Yang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.3（加权：具身智能 1.8，大模型 0.2，机器人 0.3）
- **关联关键词**: Multimodal, Agent, EmbodiedAI

#### 研究背景与动机

《Stop Going Back and Forth: Closed-Loop Global Spatial Memory for Lifelong Object Navigation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：GOAT-Bench, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Lifelong object navigation requires embodied agents to solve successive tasks in persistent environments while retaining and reusing knowledge acquired from experience. Existing methods build semantic and geometric memories from egocentric observations, then use VLMs to retrieve targets or select unexplored frontiers. Yet these local memories are fragmented and updated without global reconciliation or feedback from prior actions. Consequently, perceptual errors and short-sighted decisions can repeatedly redirect agents to visited regions, causing Decision Oscillation. We propose LoopNav, a closed-loop global spatial memory framework that integrates global spatial context, recent decisions, and environmental evidence within a unified reasoning state. LoopNav filters noisy observations using semantic, visual, and spatial consistency, integrates trusted memories and frontiers into a global top-down map, and uses recent action history to stabilize VLM planning. Across OGN, OVON, and GOAT-Bench benchmarks, LoopNav achieved the highest success rate, outperforming the strongest baselines by up to 13.5 percentage points while reducing the decision-oscillation failure rate to 7.8%. It further completes 63 of 75 real-world trials, demonstrating its potential for lifelong navigation in physical indoor environments.

</details>

---

### [[20_Research/Papers/具身智能/Acoustic-Video_Perception_for_Robot_Manipulation_with_Occluded_Contact_Dynamics|Acoustic-Video Perception for Robot Manipulation with Occluded Contact Dynamics]]

![[assets/2612.28126_figure.jpeg|800]]

- **arXiv**: [2612.28126](https://arxiv.org/abs/2612.28126)
- **PDF**: https://arxiv.org/pdf/2612.28126
- **详细分析**: [[20_Research/Papers/具身智能/Acoustic-Video_Perception_for_Robot_Manipulation_with_Occluded_Contact_Dynamics|Acoustic-Video Perception for Robot Manipulation with Occluded Contact Dynamics]]
- **作者**: Daehwa Kim, Yolanda X. Zhu, Shuangyu Xie, Uksang Yoo, Justin Kerr, Kaiyuan Chen, Ken Goldberg
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《Acoustic-Video Perception for Robot Manipulation with Occluded Contact Dynamics》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ResNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Almost all manipulation tasks involve occluded contact dynamics: it is inherently difficult to visually observe detailed surface contacts as they are created and changed. Consider grasping, assembly, or pushing -- even a planar task like "Push T" hides the contact between object and surface. In some cases, occluded contact generates perceptible vibroacoustic sound through friction and provides useful contact information. In this paper, we explore how a low-cost "acoustic camera" can perceive occluded contact dynamics to enhance robot manipulation. We use microphone array beamforming to localize sound over time onto the 2D image plane of an RGB camera, producing a spatially aligned representation we call Acoustic Video. We present two approaches, AV-Attention and AV-History, for training manipulation policies with Acoustic Video using an encoder-only Action Chunking Transformer. Across five contact-rich manipulation tasks, experiments suggest that acoustic video can improve task success rate by 21.0% and progress by 16.1% on average compared to a vision-only baseline and a conventional mono-channel audio approach. Video figures are available at https://daehwakim.com/av-robot.

</details>

---

### [[20_Research/Papers/机器人/A_Lightweight_Model_with_Structured_Actuation_Memory_for_Full-Centerline_Prediction_of_a_Tendon-Driven_Continuum_Robot|A Lightweight Model with Structured Actuation Memory for Full-Centerline Prediction of a Tendon-Driven Continuum Robot]]

![[assets/2612.27980_figure.png|800]]

- **arXiv**: [2612.27980](https://arxiv.org/abs/2612.27980)
- **PDF**: https://arxiv.org/pdf/2612.27980
- **详细分析**: [[20_Research/Papers/机器人/A_Lightweight_Model_with_Structured_Actuation_Memory_for_Full-Centerline_Prediction_of_a_Tendon-Driven_Continuum_Robot|A Lightweight Model with Structured Actuation Memory for Full-Centerline Prediction of a Tendon-Driven Continuum Robot]]
- **作者**: Merium Fazal Abbasi, Saood Ahmad, Abdalla Swikir, Ke Wu
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《A Lightweight Model with Structured Actuation Memory for Full-Centerline Prediction of a Tendon-Driven Continuum Robot》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reliable whole-body models are needed for collision-aware planning and shape-aware control of continuum robots. In tendon-driven systems, however, friction, slack, and transmission hysteresis cause the same tendon command to produce different shapes depending on the preceding loading path. This paper presents a compact, command-only model for history-dependent full-centerline prediction. The model factorizes temporal and spatial structure. A ten-dimensional causal state combines current actuation, filtered rate, and multiscale vector-stop memory, while eight learned bend modes and fixed-length kinematics represent the robot centerline. A linear readout augmented with Gaussian radial-basis features maps the history state to the bend-mode amplitudes, yielding a finite-dimensional and analytically differentiable state-space model. We evaluate the method on 14 held-out physical trajectories of a tendon-driven continuum robot. The model achieves a mean pointwise centerline error of $16.05\pm0.26$ mm, or $3.62\pm0.06$% of backbone length. In 195 pairs of states reached at nearly identical commands after different loading paths, structured history reduces prediction error by 29.2% relative to a current-command model. The proposed model also outperforms the evaluated GRU, LSTM, and causal-TCN baselines. Compared with the closest baseline, a 69,591-parameter GRU, it reduces error by 9.1% using a 216-coefficient readout and 608 stored values in total. Sequential prediction with an analytic Cartesian Jacobian requires $50.43$ $μ$s median computation time. These results show that structured actuation memory can resolve substantial command-to-shape ambiguity while providing an efficient full-backbone model suitable for future optimization-based planning and control.

</details>

---

### [[20_Research/Papers/大模型/Lessons,_Not_Gradients_Experience-Driven_Learning_for_Robotic_Agents|Lessons, Not Gradients: Experience-Driven Learning for Robotic Agents]]

![[assets/2612.27860_figure.png|800]]

- **arXiv**: [2612.27860](https://arxiv.org/abs/2612.27860)
- **PDF**: https://arxiv.org/pdf/2612.27860
- **详细分析**: [[20_Research/Papers/大模型/Lessons,_Not_Gradients_Experience-Driven_Learning_for_Robotic_Agents|Lessons, Not Gradients: Experience-Driven Learning for Robotic Agents]]
- **作者**: Yuen Fui Lau, Nga Teng Chan, Yichen Luo, Mohamed Sobhy Morsi, Zile Kang, Qifeng Chen
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.2（加权：具身智能 0.3，大模型 0.6，机器人 1.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Lessons, Not Gradients: Experience-Driven Learning for Robotic Agents》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Adapting robotic policies to unfamiliar tasks through fine tuning requires additional training and task-specific robot data collection. Agentic robot policies can avoid task-specific training by using frozen foundation models to generate ac tions or executable control programs at inference time. How ever, adaptation through self-exploration can still require re peated robot-environment interactions. These challenges mo tivate learning mechanisms that reuse past experience to as sist decisions on new tasks. In this work, we introduce an experience-driven learning framework that develops gen eralizable strategies and accumulates reusable knowledge through task-directed self-exploration and self-reflection. Us ing a frozen vision-language model, our framework enables the agent to reflect on past observations, actions, and out comes, extract high-level insights from successes and fail ures and consolidate them to guide future decision-making, action selection and recovery. We further investigate in context learning from video demonstrations to reduce the robot-environment interactions required for adaptation to new tasks. On RoboDojo, our framework improves weighted av erage task score by 5.8 points over PyRUA-Lean. Task per formance improves as experience accumulates through itera tive interaction, with video demonstrations providing an addi tional gain of 10.15 points after five in-context learning iter ations compared with learning from interaction alone, while model parameters remain fixed.

</details>

---

### [[20_Research/Papers/大模型/Reading_the_Up_Axis_in_the_Gripper_Plane_What_Should_a_Vision-Language_Model_Report|Reading the Up Axis in the Gripper Plane: What Should a Vision-Language Model Report?]]

![[assets/2612.27774_figure.png|800]]

- **arXiv**: [2612.27774](https://arxiv.org/abs/2612.27774)
- **PDF**: https://arxiv.org/pdf/2612.27774
- **详细分析**: [[20_Research/Papers/大模型/Reading_the_Up_Axis_in_the_Gripper_Plane_What_Should_a_Vision-Language_Model_Report|Reading the Up Axis in the Gripper Plane: What Should a Vision-Language Model Report?]]
- **作者**: Haizhou Ge, Mengshuo Wang, Chen Wang, Lu Shi, Lei Han, Guyue Zhou, Ruqi Huang
- **cs 子类**: cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型, 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.3，大模型 0.9，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Reading the Up Axis in the Gripper Plane: What Should a Vision-Language Model Report?》归入 大模型、机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ImageNet, ResNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot setting a grasped object down upright needs its up axis. When the object's symmetry plane lies near the plane midway between the finger pads, kinematics locate this gripper plane, and in a view of it the up axis is a line whose angle gives the rotation to upright. We ask how a vision-language model (VLM) should report that line: pointing at its two ends, or stating an angle, an angle against drawn guides, a left or right deviation, or the letter of one of several drawn candidate lines. Across seven untuned open VLMs, pointing reads the axis within 15 degrees a median of 21 to 31 points more often than any other format. After fine-tuning Qwen3.8-27B in three formats, pointing and stating the angle differ inconclusively and both lead the lettered lines by 14 to 17 points. Fine-tuned to point, this model reads 80 to 83% of nearly 800 simulated grasp states in eight shape classes, and, told which end is up, places 93 to 94% of the six upright classes' states that the true axis places upright, after a second, corrective reading. Mask geometry comes close only with each object's shape priors, two small models trained on the same data read at least 12 points fewer, and a reconstruction reader, its axis projected onto the plane, places 8.5 to 13.3 points fewer after the second reading.

</details>

---

### [[20_Research/Papers/机器人/Joint_Path_Planning_of_Truck_and_Drone_Delivery_System_Under_Wind_Disturbances|Joint Path Planning of Truck and Drone Delivery System Under Wind Disturbances]]

![[assets/2612.27608_figure.png|800]]

- **arXiv**: [2612.27608](https://arxiv.org/abs/2612.27608)
- **PDF**: https://arxiv.org/pdf/2612.27608
- **详细分析**: [[20_Research/Papers/机器人/Joint_Path_Planning_of_Truck_and_Drone_Delivery_System_Under_Wind_Disturbances|Joint Path Planning of Truck and Drone Delivery System Under Wind Disturbances]]
- **作者**: Sai Siddhartha Vivek Dhir Rangoju, Mohit Jangid, Dhruv Devatha, Kuldip Gami, Krish Santoki
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.2（加权：具身智能 0.3，机器人 1.9）
- **关联关键词**: Agent, Systems

#### 研究背景与动机

《Joint Path Planning of Truck and Drone Delivery System Under Wind Disturbances》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；引入智能体式建模或搜索；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

With the recent progress in autonomous drone delivery systems, we explore the problem of collaborative delivery with truck and drone, where a single package is delivered to a target location through their coordination. Unlike existing approaches, that treat routing and control as separate problems, we consider the effect of wind on drone flight, which significantly impacts delivery time and energy use. In this project, we address the joint problem of launch timing, wind-aware path planning, and trajectory tracking for a drone delivering a package from a moving truck. Additionally, we propose a wind-biased RRT planner that nudges sampled points along the wind direction to find more efficient routes, and pair it with a QP-based linear MPC controller to handle real-time wind disturbances during flight. We compare our approach against standard RRT and A* across five map configurations, evaluating airtime, energy consumption, and planning time.

</details>

---

### [[20_Research/Papers/强化学习/Benchmarking_Deep_Reinforcement_Learning_With_Runtime_Safety_Monitoring_for_Cartesian_Path_Tracking_of_Free-Floating_Space_Robot_Manipulator|Benchmarking Deep Reinforcement Learning With Runtime Safety Monitoring for Cartesian Path Tracking of Free-Floating Space Robot Manipulators]]

![[assets/2612.27559_figure.png|800]]

- **arXiv**: [2612.27559](https://arxiv.org/abs/2612.27559)
- **PDF**: https://arxiv.org/pdf/2612.27559
- **详细分析**: [[20_Research/Papers/强化学习/Benchmarking_Deep_Reinforcement_Learning_With_Runtime_Safety_Monitoring_for_Cartesian_Path_Tracking_of_Free-Floating_Space_Robot_Manipulator|Benchmarking Deep Reinforcement Learning With Runtime Safety Monitoring for Cartesian Path Tracking of Free-Floating Space Robot Manipulators]]
- **作者**: Patrick S. Ermisch, Eric Guiffo Kaigom
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 机器人, 具身智能, 大模型
- **相关性评分**: 2.9（加权：具身智能 0.3，大模型 0.1，强化学习 1.6，机器人 0.9）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Benchmarking Deep Reinforcement Learning With Runtime Safety Monitoring for Cartesian Path Tracking of Free-Floating Space Robot Manipulators》归入 强化学习、机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The base reaction of free-floating space robots (FFSRs) complicates Cartesian path tracking of their end-effector. On-orbit data are scarce, making simulation-based control policy training through interaction and task-specific rewards attractive. This work benchmarks six deep reinforcement learning algorithms (TRPO, TD3, SAC, PPO, PG, and DDPG) for planar Cartesian path tracking of an FFSR in a physics-based Simulink/Simscape environment with runtime safety monitoring. Each configuration is trained with ten seeds. Success rate and performance of successful runs are evaluated separately with unified metrics. With default hyperparameters, only TRPO completes all ten runs without a safety abort caused by a monitored collision or joint-limit violation, whereas other agents terminate 40% to 80% of their evaluation episodes. Even in their successful runs, SAC, DDPG, and TD3 track the path with a significantly larger error than TRPO. A tuned PPO configuration also completes all runs and reaches the lowest mean squared tracking error (0.0041 compared with 0.0145 for TRPO) in less training time, but this difference is not statistically significant. On a piecewise-linear path, its tracking error is again lower than that of TRPO, but not significantly after a multiple-comparison correction. Both agents complete all runs under observation noise, reduced torque limits, an external joint torque, and masses, inertias, and joint damping uniformly increased by 50%. All results are simulation-based under controlled assumptions and do not establish operational readiness. The safety component comprises runtime monitors for selected properties and a formal check of torque saturation, but is not a formal proof of closed-loop safety.

</details>

---

### [[20_Research/Papers/机器人/Scaling_Unattended_Evolution_of_Robot-Use_Agents_in_the_Real_World|Scaling Unattended Evolution of Robot-Use Agents in the Real World]]

![[assets/2612.27471_figure.png|800]]

- **arXiv**: [2612.27471](https://arxiv.org/abs/2612.27471)
- **PDF**: https://arxiv.org/pdf/2612.27471
- **详细分析**: [[20_Research/Papers/机器人/Scaling_Unattended_Evolution_of_Robot-Use_Agents_in_the_Real_World|Scaling Unattended Evolution of Robot-Use Agents in the Real World]]
- **作者**: Ting Mao, Bin Qiu, Kai Cheng, Hao Shi, Yiming Meng, Yanming Shao, Yao Mu, Ping Luo
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.9（加权：具身智能 0.3，大模型 0.5，机器人 1.1）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《Scaling Unattended Evolution of Robot-Use Agents in the Real World》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot-use agents (RUAs) control robots by building and refining programmatic tools and distilling skills from experience, offering a path to continual self-improvement without retraining. In the real world, however, self-evolution faces four bottlenecks: manual scene resets, a single agent overloaded with planning and execution, inference latency that stalls the robot, and synchronous reflection that pauses execution while relying on the acting agent's limited memory. We present COHERE, where an Executor and a Resetter, each with a dedicated planner as System 2, issue anonymized subgoals to a shared System 1 agent on a pipelined, low-latency runtime. Operating through the same System 1, the Resetter arranges scenes, removing human resets while turning restoration into practice. Additionally, COHERE separates reflection from manipulation through an asynchronous Writer-Reviewer loop in the background. By analyzing full episode traces beyond what any acting agent retains in memory, these dedicated agents systematically identify recurring failure modes and inefficiencies to produce targeted, validated skills and composite tools. By separating manipulation strategies from embodiment-specific control, COHERE allows robots with different arm designs to share and build on one another's experience. COHERE operated five robots for over 200 robot-hours and 311 episodes with zero human intervention. Agents on other embodiments consulted 44 of the 51 evolved skills and executed 29 of the 33 evolved tools. With the evolved library, fresh agents completed demanding tasks approaching the hardware limits of bimanual parallel-jaw grippers. Demonstrations are availale at https://hydrofoooil.github.io/COHERE/

</details>

---

### [[20_Research/Papers/具身智能/COOK-E_Beyond_Solo_Tasks,_Towards_Human-Robot_Collaboration_in_Long-Horizon_Kitchen_Tasks|COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks]]

![[assets/2612.27404_figure.png|800]]

- **arXiv**: [2612.27404](https://arxiv.org/abs/2612.27404)
- **PDF**: https://arxiv.org/pdf/2612.27404
- **详细分析**: [[20_Research/Papers/具身智能/COOK-E_Beyond_Solo_Tasks,_Towards_Human-Robot_Collaboration_in_Long-Horizon_Kitchen_Tasks|COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks]]
- **作者**: Jin Hyeon Kim, Seonghu Jeon, Hyunkoo Lee, Tongmin Kim, Junsu Kim, MinSeo Kim, Jiwon Kang, Junhyeok Choi, Suhwan Choi, Jaeyoon Jung, Woojin Cheong, Jaeeun Lee...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.0（加权：具身智能 1.5，大模型 0.4，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：HRIBench, HandoverSim, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Are current embodied policies ready to collaborate with real humans? While reliable human-robot collaboration (HRC) requires the joint evaluation of robot manipulation, planning, communication, and latency, existing benchmarks typically evaluate these capabilities in human-free environments, with scripted partners, or in simplified setups, and they neglect inference latency. Consequently, the ability of current embodied policies to collaborate with humans in practice remains unclear. We introduce COOK-E (COllaborative Open Kitchen-Evaluation), an HRC benchmark comprising five long-horizon kitchen tasks designed to capture the diverse challenges of real-world collaboration, including sequential and parallel collaboration, fine-grained manipulation, time-dependent constraints, and shared-resource constraints. We develop an adaptive human partner that integrates a vision-language model (VLM) with a custom-built state engine to facilitate dynamic collaboration. Evaluations of frontier generalist embodied agents, including GPT-6 Astra, Gemini 4 Argon, Claude Opus 5.5, and Claude Fable 5.2, as well as vision-language-action (VLA) models, show that, on average, human-robot teams perform worse than humans working alone in both simulation and the real world. These robot failures do not arise from a single capability bottleneck but rather from the compounding effects of imprecise manipulation, insufficient planning, and high inference latency, which collectively obstruct shared workspaces and require human recovery. Our metrics capture episode completion, team efficiency, human burden, human delayed time, robot contribution, and robot response, providing a comprehensive assessment of collaborative performance.

</details>

---
