# cs.RO | Robotics | 2026-12-04

#arxiv #ComputerScience

**论文数**: 47

### [[20_Research/Papers/大模型/Agentic_Policies_A_Tutorial|Agentic Policies: A Tutorial]]

![[assets/2612.06301_first_page.png|800]]

- **arXiv**: [2612.06301](https://arxiv.org/abs/2612.06301)
- **PDF**: https://arxiv.org/pdf/2612.06301
- **详细分析**: [[20_Research/Papers/大模型/Agentic_Policies_A_Tutorial|Agentic Policies: A Tutorial]]
- **作者**: Benjamin A. Christie, Simon Stepputtis, Dylan P. Losey
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.2（加权：具身智能 0.3，大模型 0.2，机器人 0.7）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Agentic Policies: A Tutorial》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

General-purpose policies are a goal of modern robotics. One route is to train ever-larger robot foundation models on as much robot data as possible, as internet-scale data did for language models. But robot data is scarcer and more expensive than language and vision data. Agentic policies take a different route: they pair an off-the-shelf language or vision-language model with a harness that the designer builds to connect the model to the robot. The model is never trained on the robot or task. Instead, it uses its common-sense reasoning in a closed loop: it decides what to sense or how to move, observes the result, and decides again. This tutorial guides designers who want to build their own agentic policies. We first formalize an agentic policy and the loop it runs. We then identify what the designer must provide: the model, and a harness made of the tools, the prompt, and the runtime. Each component comes with step-by-step code for a minimal implementation on a simulated Push-T task, listed in the manuscript and provided online in interactive form, so readers can build and test their own agentic policy. We then outline three central challenges for more complex agentic policies: (1) grounding the model in the physical world, (2) learning over time without retraining the model, and (3) improving the safety of these black-box systems. For each challenge we show where the agentic policy falls short, extend our Push-T code, and lay out the design decisions and the tensions that remain unresolved. We conclude with next steps for designers, including an interactive website where they can apply agentic policies to simulated robot arms. The accompanying website is available at https://agenticpolicies.org.

</details>

---

### [[20_Research/Papers/具身智能/Gait_Synthesis_for_Bioinspired_Soft_Slender_Robotic_Locomotion|Gait Synthesis for Bioinspired Soft Slender Robotic Locomotion]]

![[assets/2612.06272_figure.png|800]]

- **arXiv**: [2612.06272](https://arxiv.org/abs/2612.06272)
- **PDF**: https://arxiv.org/pdf/2612.06272
- **详细分析**: [[20_Research/Papers/具身智能/Gait_Synthesis_for_Bioinspired_Soft_Slender_Robotic_Locomotion|Gait Synthesis for Bioinspired Soft Slender Robotic Locomotion]]
- **作者**: Vaughn Gzenda, Robin Chhabra
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.4（加权：具身智能 1.5，机器人 0.9）
- **关联关键词**: Robotics, Systems

#### 研究背景与动机

《Gait Synthesis for Bioinspired Soft Slender Robotic Locomotion》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Soft slender mobile robots locomote through distributed body deformation and interaction with environment, yet conventional rod formulations do not explicitly relate these deformations to the resulting whole-body rigid motion. We develop a planar Lagrange--Poincare--Cosserat (LPC) formulation that separates locked rigid motion from internal deformation and reconstructs a locomotion-oriented pose on SE(2). Using this representation, we formulate constrained gait synthesis over periodic tendon-tension inputs and employ a novel Cross-Entropy Method (CEM) with persistent feasible memory. Forward and turning gaits are demonstrated on a four-section tendon-driven rod, and the optimization method is evaluated against standard, feasibility-first CEM, and Covariance Matrix Adaptation.

</details>

---

### [[20_Research/Papers/具身智能/Agentic_Data_Curation_Coding_Agents_Can_Train_Policies_to_Privileged-Code_Success_Rates|Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates]]

![[assets/2612.06252_figure.png|800]]

- **arXiv**: [2612.06252](https://arxiv.org/abs/2612.06252)
- **PDF**: https://arxiv.org/pdf/2612.06252
- **详细分析**: [[20_Research/Papers/具身智能/Agentic_Data_Curation_Coding_Agents_Can_Train_Policies_to_Privileged-Code_Success_Rates|Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates]]
- **作者**: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen, Uksang Yoo, Yuke Zhu, Linxi Fan, Spencer Huang, Ken Goldberg
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.7（加权：具身智能 0.6，大模型 0.4，机器人 0.7）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：SmolVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the policies trained on its data the teacher-student performance gap. To address this gap, we introduce Agentic Data Curation, a novel, fully autonomous Agentic Robotics paradigm that uses coding agents to iteratively write code that generates demonstrations, trains policies, evaluates and analyzes their failures and refines the code to maximize policy success. We find that agents can autonomously discover and fix subtle data flaws such as long pauses, ambiguous strategies and error-prone motions. Across 25 tasks on nine benchmarks, with policies from state-based BC-RNN to the vision-language-action models SmolVLA and $π_{0.5}$, average robot policy success on the eleven single tasks rises from 34.5% with the benchmarks' published data and training recipes to 98.0% with Agentic Data Curation, and some policies trained in simulation can transfer to real robots zero-shot.

</details>

---

### [[20_Research/Papers/强化学习/Toccata_Scaling_Dexterous_Hand-Object_Tracking_with_Physics_Simulation_Gradients|Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients]]

![[assets/2612.06199_figure.jpg|800]]

- **arXiv**: [2612.06199](https://arxiv.org/abs/2612.06199)
- **PDF**: https://arxiv.org/pdf/2612.06199
- **详细分析**: [[20_Research/Papers/强化学习/Toccata_Scaling_Dexterous_Hand-Object_Tracking_with_Physics_Simulation_Gradients|Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients]]
- **作者**: Tianhao Zang, Pengfei Zhou, Hanyu Zhou, Haidong Huang, Shixuan Chen, Wei Zhang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 2.4（加权：具身智能 1.5，强化学习 0.2，世界模型 0.2，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：QuasiSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning robot dexterity from human hand-object interaction remains a central challenge. Physics-based tracking makes human demonstrations executable, yet most trackers rely on reinforcement learning, whose compute grows with data, while exact simulator gradients vanish or explode at contact. We introduce Toccata, a generalist dexterous hand-object tracking policy learned through world-model gradients. Learning through contact needs informative gradients before and during contact; a learned world model provides them by smoothing contact. Toccata realizes this insight with an object-conditioned world model that moves objects only through predicted contact wrenches, plus signed-distance guidance before contact. We further introduce a phase-resolved gradient diagnostic and a randomized-dynamics evaluation on 1,944 trajectories. Experiments show model gradients aligned with the simulator in every contact phase, higher success than PPO with up to 28x less compute, 72x faster fine-tuning, and the potential for zero-shot generalization, which improves with more data. Finally, swapping these gradients for PPO on the same world model loses 19 percentage points.

</details>

---

### [[20_Research/Papers/强化学习/RoboMo_Bridging_Humanoid_Motion_Generation_and_Whole-Body_Dynamics_via_a_Motion-Tracker-Guided_Differentiable_World_Model|RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model]]

![[assets/2612.06159_figure.jpeg|800]]

- **arXiv**: [2612.06159](https://arxiv.org/abs/2612.06159)
- **PDF**: https://arxiv.org/pdf/2612.06159
- **详细分析**: [[20_Research/Papers/强化学习/RoboMo_Bridging_Humanoid_Motion_Generation_and_Whole-Body_Dynamics_via_a_Motion-Tracker-Guided_Differentiable_World_Model|RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model]]
- **作者**: Chenhui Dong, Zhipeng Wang, Haozhe Xu, Wenhao Feng, Yifei Zhao, Yanmin Zhou, Bin He
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 3.6（加权：具身智能 1.5，世界模型 0.8，机器人 1.3）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid robots have made significant progress in motion control and whole-body motion tracking. However, existing systems predominantly rely on preplanned trajectories or teleoperation. Enabling autonomous and stable whole-body motion control from high-level task instructions remains a key challenge. This paper presents RoboMo, a condition-driven framework for whole-body motion generation and control. RoboMo employs modality-specific representations to extract semantic information from text and hierarchical temporal features from music. These representations guide a latent-space conditional diffusion model to denoise Gaussian noise and generate latent motion sequences. To support long-horizon generation, a motion masking mechanism unifies conditional motion generation and motion prediction. Building on this mechanism, semantic decomposition breaks long textual instructions into local semantic segments and generates corresponding motion segments, while context-conditioned motion prediction generates smooth transitions between consecutive segments. However, kinematic plausibility alone does not guarantee stable physical execution. To address this issue, we construct a differentiable robot world model guided by a motion tracking policy to perform dynamical rollouts of generated motions. The resulting tracking errors are backpropagated through the differentiable model to guide the generated motion distribution toward dynamically feasible regions. Extensive experiments on text-driven motion generation and music-driven dance generation demonstrate that RoboMo generates diverse, long-horizon whole-body motions. Simulation and real-world results further show that the proposed motion-tracking-policy-guided physical feedback optimization improves the physical executability of generated motions. Project website:https://Robo-Mo.github.io.

</details>

---

### [[20_Research/Papers/强化学习/LoopEngine_Recursive_Self-Improvement_of_Generalist_Robot_Policies_from_Deployment_Rollouts|LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts]]

![[assets/2612.06147_figure.png|800]]

- **arXiv**: [2612.06147](https://arxiv.org/abs/2612.06147)
- **PDF**: https://arxiv.org/pdf/2612.06147
- **详细分析**: [[20_Research/Papers/强化学习/LoopEngine_Recursive_Self-Improvement_of_Generalist_Robot_Policies_from_Deployment_Rollouts|LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts]]
- **作者**: Bofang Jia, Runxu He, Xinyang Song, Fengyin Ke, Jingbo Gao, Qi Zhang, Wei Xiao, Zhenyu Wu, Haichao Liu, Haoqian Wang, Shizhe Zhang, Jingsong Liang...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：HIL-SERL, RIPT-VLA, Real-World, SimpleVLA-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A deployed generalist robot policy continually produces rollouts that can be used to improve its performance. The key question is how to train on these rollouts when they mix successes and failures. Imitating only the successful rollouts gives limited gain because they reflect behavior the policy already performs, whereas failed rollouts reveal where the policy still needs to improve. Existing post-training methods typically use the failures through learned value models or quality scores, yet these estimates are noisy and judge each rollout in isolation. We introduce LoopEngine, a recursive post-training framework that efficiently improves a generalist policy from both its successful and failed rollouts using only binary task results. LoopEngine first imitates successful rollouts and then learns from failed rollouts by comparing each task result with those of the other rollouts in its group. This comparison also includes the previous round, so it can still give feedback when all current results are identical. The updated policy is redeployed to collect the next round. We evaluate LoopEngine across simulation benchmarks and real-world settings, where it consistently improves policy performance and enables effective post-training across both single-task and multitask manipulation settings.

</details>

---

### [[20_Research/Papers/具身智能/SageVLA-A2_Zero-Shot_Instruction_Following_with_Unified_Autoregressive_Reasoning|SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning]]

![[assets/2612.06090_figure.png|800]]

- **arXiv**: [2612.06090](https://arxiv.org/abs/2612.06090)
- **PDF**: https://arxiv.org/pdf/2612.06090
- **详细分析**: [[20_Research/Papers/具身智能/SageVLA-A2_Zero-Shot_Instruction_Following_with_Unified_Autoregressive_Reasoning|SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning]]
- **作者**: Haoxiang Ma, Jiahao Jiang, Liqun He, Xiaoxu Xu, Yuxiang Zhou, Ziyan He, Jiafei Cao, Jiaqi Peng, Hangxu Liu, Guosheng Li, Zhaxizhuoma, Hongtao Zhang...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.9，大模型 0.2，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：InternVLA, Real-World, SageVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

How training data are organized shapes what a model learns. We introduce SageVLA-A2, an embodied foundation model centered on unified any-to-any autoregressive reasoning. Within one autoregressive vision-language backbone, \ours models long visual history, multimodal embodied reasoning, and discrete actions in a shared token space, paired with a lightweight flow-matching decoder for low-latency continuous control. Conditioned on historical frames, the backbone generates structured text reasoning over completed steps, scene state, and immediate subtasks, while modeling future images and actions in both forward and inverse orders to internalize physical dynamics and goal-directed planning. Trained on roughly 18,000 hours of robot demonstrations and three million multimodal question-answer pairs, a single checkpoint executes completely new manipulation tasks zero-shot on its pre-training robots, ARX-ACONE and ARX-LIFT2, across mostly unseen objects and randomized placements without task-specific post-training, and uses visual history to recover from failed grasps. It also adapts via fine-tuning to dexterous embodiments and video demonstrations, and performs well on X2Real, RoboDojo, and WET-OP Bench. We open-source the pretrained model and code.

</details>

---

### [[20_Research/Papers/具身智能/Exploration_through_Splicing|Exploration through Splicing]]

![[assets/2612.06076_figure.png|800]]

- **arXiv**: [2612.06076](https://arxiv.org/abs/2612.06076)
- **PDF**: https://arxiv.org/pdf/2612.06076
- **详细分析**: [[20_Research/Papers/具身智能/Exploration_through_Splicing|Exploration through Splicing]]
- **作者**: Itay Hazan, Lior Wolf
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Exploration through Splicing》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OGBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generative robot policies and planners are fit to demonstrations, so sampling them mostly returns paths close to the ones they were shown, even when other valid paths would serve the task better. We propose splicing, a training-free operator that cuts several sampled paths where they meet and joins the pieces into new paths that the model never sampled. Splicing comes with a small algebra that keeps every joined path executable (matching poses, velocities and gripper states, and closing the residual gap at the seam), exact graph searches that select the fewest-step or the most-progress recombination, and a smoothing operator for the abrupt speed changes that seams introduce. We apply the same operator to a vision-language-action model, a world-model planner and two diffusion planners. On $π_{0.5}$ RoboCasa, the time-optimal splice with smoothing raises success by 5.6 percentage points (95\% CI $\pm$3.7) and shortens successful episodes by 31\%. On the giant PointMaze of OGBench, splicing the diffusion planner's own segments under its own score raises success by 11.3 points (95\% CI $\pm$5.5), and the gain persists when four times as many candidates are sampled. On arm motion planning among unseen obstacles, splicing 100 diffusion samples solves 13.3 points more problems than the best of the same samples (95\% CI $\pm$5.8) and loses none. Because splicing acts on the path, it composes with methods that act on the timing of a path, such as training-free speed-up: splicing before a speed-up raises success by up to 8.5 points (95\% CI $\pm$3.8), against 5.9 for the speed-up alone, and shortens successful episodes by a further 15\% to 20\%. Where the candidates differ little, as among the final elites of a world-model planner, the gains are smaller (up to 2.3 points, 95\% CI $\pm$2.2).

</details>

---

### [[20_Research/Papers/机器人/Skip_the_Calibration_Dance_Targetless_Multi-Eye_Hand-Eye_Calibration_from_Routine_Robot_Motion|Skip the Calibration Dance: Targetless Multi-Eye Hand-Eye Calibration from Routine Robot Motion]]

![[assets/2612.06050_figure.png|800]]

- **arXiv**: [2612.06050](https://arxiv.org/abs/2612.06050)
- **PDF**: https://arxiv.org/pdf/2612.06050
- **详细分析**: [[20_Research/Papers/机器人/Skip_the_Calibration_Dance_Targetless_Multi-Eye_Hand-Eye_Calibration_from_Routine_Robot_Motion|Skip the Calibration Dance: Targetless Multi-Eye Hand-Eye Calibration from Routine Robot Motion]]
- **作者**: Baoshan Song, Yuxuan Zhou, Kiran Singh, Li-Ta Hsu, Matthew Giamou
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Skip the Calibration Dance: Targetless Multi-Eye Hand-Eye Calibration from Routine Robot Motion》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Feed-forward reconstruction models turn ordinary robot images into camera poses and dense geometry, which puts targetless calibration from routine motion within reach. Robots still need camera extrinsics to express these reconstructions in their metric frame, and routine motion yields short segments with independent unknown scales that are often insufficient for calibration on their own. Multi-eye multi-scale hand-eye calibration (MEMS-HEC) pools them in a relative-pose graph. We estimate rotations with a semidefinite relaxation, then translations and scales with an exact convex program, and check optimality at each stage. A rank and null-space test shows which parameters the pooled data determine, and every remaining ambiguity is a rigid shift or an enlargement about a point that the robot motion keeps fixed. Relative to the better single-scale baseline for each dataset and metric, MEMS-HEC reduces mean rotation error by 73% to 78% and mean translation error by 98% in Gazebo, 72% on EuRoC, and 9% on AUTOLab 01. On AUTOLab 01, the rotation SDP certified the global optimum to numerical tolerance. Three of 100 random starts of the local solver converged to strict suboptimal minima of the same objective.

</details>

---

### [[20_Research/Papers/具身智能/DemoPrior_Learning_a_One-Shot_Demo-to-Action_Policy_for_Unseen_Robot_Tasks|DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks]]

![[assets/2612.06043_figure.png|800]]

- **arXiv**: [2612.06043](https://arxiv.org/abs/2612.06043)
- **PDF**: https://arxiv.org/pdf/2612.06043
- **详细分析**: [[20_Research/Papers/具身智能/DemoPrior_Learning_a_One-Shot_Demo-to-Action_Policy_for_Unseen_Robot_Tasks|DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks]]
- **作者**: Minghao Liu, Xueyi Zhang, Hrishika Bista, Kai Wang, Tianyi Wang, Jielong Cheng, Lei Li, Xun Zhao
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.9，机器人 0.9）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OpenVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We propose DemoPrior, a one-shot video-to-action approach that learns a vision-language-action (VLA) policy to imitate unseen manipulation tasks from a single demonstration video. Existing approaches either learn adaptation mechanisms whose generalization remains tied to the tasks and variations covered during training, or use a test-time demonstration mainly as a weak conditioning signal or trajectory initialization. We instead learn a transferable demo-to-action policy that generalizes to unseen tasks from a single demonstration. Our key insight is that a demonstration provides two complementary forms of task information: semantic structure specifying what entities and interactions matter, and task-relative spatial structure specifying how the behavior should unfold in space. DemoPrior extracts these semantic and spatial cues from the video, transfers them to the current scene, and maps them into an action-space prior. A flow-based VLA is trained to refine this prior using closed-loop observations, learning to imitate the demonstrated behavior rather than generating actions from scratch for an unseen task. At test time, a single demonstration can therefore guide an unseen manipulation task without any task-specific policy update. Across our unseen-task evaluations, DemoPrior substantially improves demonstration-based task execution. In real-world experiments, DemoPrior achieves at least 40% average success on unseen tasks using demonstration videos from real robots, humans, AI generation, and simulation.

</details>

---

### [[20_Research/Papers/机器人/Autonomous_Archery_with_a_Humanoid_Robot|Autonomous Archery with a Humanoid Robot]]

![[assets/2612.06032_figure.jpg|800]]

- **arXiv**: [2612.06032](https://arxiv.org/abs/2612.06032)
- **PDF**: https://arxiv.org/pdf/2612.06032
- **详细分析**: [[20_Research/Papers/机器人/Autonomous_Archery_with_a_Humanoid_Robot|Autonomous Archery with a Humanoid Robot]]
- **作者**: Brooke Zita Vrbanic, MengCheng Lau
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 3.6（加权：具身智能 1.5，机器人 2.1）
- **关联关键词**: Robotics, Systems

#### 研究背景与动机

《Autonomous Archery with a Humanoid Robot》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This paper presents the development and evaluation of an autonomous archery system for humanoid robots. The purpose of the project was to evaluate how effectively a humanoid robot can perform a precision sports task that requires coordinated biomechanics, reliable perception, and consistent autonomous decision-making. Archery was selected because it integrates key components of humanoid robotics, such as kinematics, balance, vision, and timing, within a single repeatable activity. The robot operated in ROS1 using Dynamixel actuators and a custom bow and arrow setup. A YOLOv9 vision system was implemented to detect the target in real time and provide accurate positions. The logic combined perception, planned alignment, predefined joint motion sequences, and time-based synchronisation for arrow release. All experiments were carried out physically in a controlled indoor environment. The robot, Polaris, was tested multiple times at varying target rotation speeds, and performance was evaluated through accuracy, repeatability, latency, and overall stability of the system. The results showed that Polaris could consistently hit the target at moderate rotation speeds, with performance decreasing as the target speed increased. The system demonstrated reliable integration of perception and motion control, with successful hits achieved. Key limitations included occasional actuator torque issues, vision latency after extended operation, and sensitivity to battery voltage during movement. Despite these constraints, the project achieved its primary objective of demonstrating that a humanoid robot can autonomously perform archery with measurable accuracy using lightweight control methods and real-time visual feedback.

</details>

---

### [[20_Research/Papers/具身智能/Fast-RUA_Post-Training_a_Real-Time_Robot-Use_Agent|Fast-RUA: Post-Training a Real-Time Robot-Use Agent]]

![[assets/2612.06021_figure.png|800]]

- **arXiv**: [2612.06021](https://arxiv.org/abs/2612.06021)
- **PDF**: https://arxiv.org/pdf/2612.06021
- **详细分析**: [[20_Research/Papers/具身智能/Fast-RUA_Post-Training_a_Real-Time_Robot-Use_Agent|Fast-RUA: Post-Training a Real-Time Robot-Use Agent]]
- **作者**: Yanjiang Guo, Haodong Yan, Zhide Zhong, Tun Ban, Xiang Ji, Chenxin Liu, Yichen Liu, Qingzhou Lu, Yibo Ma, Chengming Shi, Qingyuan Yang, Puzhen Yuan...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型, 强化学习
- **相关性评分**: 2.6（加权：具身智能 0.6，大模型 0.5，强化学习 0.2，机器人 1.3）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Fast-RUA: Post-Training a Real-Time Robot-Use Agent》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：DigiRL, OSWorld, RURL, Real-World, VQA, WebRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot-use agents (RUAs) have demonstrated strong capabilities in robotic manipulation, yet two major barriers hinder their practical deployment: strong performance often relies on frontier proprietary models, and high inference latency can stretch the completion time of a single task to tens of minutes. As an initial effort toward locally deployable, real-time robot-use agents, we introduce Fast-RUA, an agent based on an open-source model. Our approach makes two key design choices. First, we observe that frontier models often perform extensive spatial reasoning and computation, including calculations involving camera intrinsics, extrinsics, and geometric relationships. We enable the model to directly invoke dedicated 3D perception tools to reduce this burden. Second, while reasoning is critical for strong performance, lengthy reasoning traces introduce substantial latency. We train a Qwen model to reason concisely through supervised fine-tuning (SFT) on expert traces with concise reasoning, followed by reinforcement learning (RL) in simulated environments. Together, the tool harness and concise expert traces shorten rollouts, accelerating RL training, and enable the agent to make tool calls in less than one second. On LIBERO, the Fast-RUA learning curve reaches 88.76\% after 30 RL updates in about 10 hours, above GPT-6 Astra's 80.6\% reference. On the held-out RoboLab benchmark, the base model achieves 20.0\%, and LIBERO RL improves paired zero-shot success from 42.1\% after SFT to 50.8\%. Fast-RUA also operates zero-shot in real time on long-horizon, real-world tasks.

</details>

---

### [[20_Research/Papers/具身智能/Quantity-Aware_Planning_and_Grasping_for_Efficient_Multi-Food_Packing|Quantity-Aware Planning and Grasping for Efficient Multi-Food Packing]]

![[assets/2612.05857_figure.png|800]]

- **arXiv**: [2612.05857](https://arxiv.org/abs/2612.05857)
- **PDF**: https://arxiv.org/pdf/2612.05857
- **详细分析**: [[20_Research/Papers/具身智能/Quantity-Aware_Planning_and_Grasping_for_Efficient_Multi-Food_Packing|Quantity-Aware Planning and Grasping for Efficient Multi-Food Packing]]
- **作者**: Prashant Kumar, Weiwei Wan, Kensuke Harada
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Quantity-Aware Planning and Grasping for Efficient Multi-Food Packing》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic food packaging requires efficient handling of multiple soft and irregular food items while satisfying quantity constraints imposed by packaging tasks. Existing approaches primarily focus on single-object manipulation or multi-object grasping strategies that maximize retrieval efficiency without explicitly con- sidering target quantities, task-level optimization, or execution uncertainty. This paper presents a quantity-aware multi-object picking framework for food packaging applications. The proposed method first segments individual food items and generates candidate multi-object clusters. An execution-aware cluster ranking strategy combines cluster's geometric evaluation and graspability assessment to identify reliable picking candidates. Building upon these scores, a partition-based planning algorithm performs global reasoning over alternative cluster combinations and selects an efficient sequence of actions that satisfies a desired target quantity while minimizing the number of picks. To improve robustness and tackle perception and manipulation uncertainty, a correction-aware replanning mechanism is introduced. Following each placement action, the system estimates the packing state and dynamically updates the remaining target quantity, enabling adaptive execution and early task termination when the desired count has been achieved. The proposed framework is validated on a real robotic food packaging system performing quantity-constrained packing of cluttered karaage pieces. The proposed method achieves 90-100% success rates within a tolerance of +/-1 piece while reducing picking actions by up to 47% and task completion time by 58% compared with conventional single-object picking. Ablation studies further demonstrate the effectiveness of each module of our proposed approach.

</details>

---

### [[20_Research/Papers/强化学习/Efficient_Online_Robotic_Reinforcement_Learning_with_Explicit_Manifold_Alignment|Efficient Online Robotic Reinforcement Learning with Explicit Manifold Alignment]]

![[assets/2612.05844_figure.png|800]]

- **arXiv**: [2612.05844](https://arxiv.org/abs/2612.05844)
- **PDF**: https://arxiv.org/pdf/2612.05844
- **详细分析**: [[20_Research/Papers/强化学习/Efficient_Online_Robotic_Reinforcement_Learning_with_Explicit_Manifold_Alignment|Efficient Online Robotic Reinforcement Learning with Explicit Manifold Alignment]]
- **作者**: Wenkai Guo, Peizhi Tang, Yukun Bai, Ziming Yan, Haoyuan Deng, Guanxing Lu, Shijie Li, Ziwei Wang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能
- **相关性评分**: 2.2（加权：具身智能 0.3，强化学习 0.8，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Efficient Online Robotic Reinforcement Learning with Explicit Manifold Alignment》归入 机器人、强化学习、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Online reinforcement learning (RL) enables robots to continuously improve through real-world interaction, yet achieving high success rates in contact-rich manipulation remains challenging due to sparse binary rewards. Conventional reward-shaping methods rely on hand-designed goal-proximity heuristics and seldom differentiate informative near-success failures from uninformative divergent trials, leading to inefficient exploration and potential reward hacking. By contrast, we propose Reinforcement Learning with Explicit Manifold Alignment (REMA) to refine credit assignment by penalizing uninformative deviations while preserving informative trials. Specifically, given a small set of successful demonstrations, we formulate that trajectory informativeness can be quantified based on the deviation from the manifold of successful behaviors, where exploring off-manifold state space introduces task-irrelevant noise into value estimates. We first construct a reference manifold via spectral compression of successful trajectories, where low-frequency components encode task-relevant motion patterns and serve as a proxy for informativeness. During online learning, the informativeness of failed trajectories is assessed via normalized spectral distance to the manifold, with distant trajectories receiving penalties to suppress their influence on value learning. Experiments show that REMA outperforms the evaluated baselines on the studied simulation and real-world tasks. In human-in-the-loop real-robot RL, it lowers intervention from 60.8% to 29.9% and improves autonomous success from 62.5% to 80.6%. Project website: https://wkguo.github.io/REMA/.

</details>

---

### [[20_Research/Papers/大模型/ADLIB_Agentic_Motion_Adaptation_on_Demand_for_Humanoid_Loco-Manipulation_with_Improvised_Behaviors|ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors]]

![[assets/2612.05833_figure.png|800]]

- **arXiv**: [2612.05833](https://arxiv.org/abs/2612.05833)
- **PDF**: https://arxiv.org/pdf/2612.05833
- **详细分析**: [[20_Research/Papers/大模型/ADLIB_Agentic_Motion_Adaptation_on_Demand_for_Humanoid_Loco-Manipulation_with_Improvised_Behaviors|ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors]]
- **作者**: Wontaek Kim, Daesol Cho, Jeongeun Park, Minjung Kim, Chan Lee, Jennifer G. Kim, Sehoon Ha
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.1（加权：具身智能 1.5，大模型 0.3，机器人 1.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：RARRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A humanoid working among people must adjust its motion as the scene changes and reconsider what to do only when adjustment fails. Language models reason slowly, so agentic robot policies either follow a program written in advance or consult the model at every step. Neither decides when to reason: whether a change requires a new decision or only an adjustment of the running motion. We present ADLIB, a humanoid loco-manipulation system with on-demand reasoning. A language agent (LA) decides what by choosing a motion from a library. A fast decision model (DM), a non-generative vision-language model, decides how and when: it edits the motion to fit the scene, silently re-edits it as the scene changes, and asks the LA to rethink only when no fit remains. ADLIB needs only onboard RGB-D perception and no task-specific training. On 15 simulated tasks with moving targets, multi-step strategies, and fast dynamics, ADLIB succeeds in 80.7% of the episodes, whereas two recent agentic policies reach at most 36.7%. Ablations show that silent re-editing accounts for most of this advantage and that rethinking is still required when no edit suffices. On a real humanoid, ADLIB snatches a banana off a swinging string, crawls under a table to fetch a toy, and sets a bottle on a plate that a person holds out.

</details>

---

### [[20_Research/Papers/具身智能/DexTacHIL-RL_Task-Constrained_Human_Intervention_for_Visuo-Tactile_Dexterous_Reinforcement_Learning|DexTacHIL-RL: Task-Constrained Human Intervention for Visuo-Tactile Dexterous Reinforcement Learning]]

![[assets/2612.05756_figure.png|800]]

- **arXiv**: [2612.05756](https://arxiv.org/abs/2612.05756)
- **PDF**: https://arxiv.org/pdf/2612.05756
- **详细分析**: [[20_Research/Papers/具身智能/DexTacHIL-RL_Task-Constrained_Human_Intervention_for_Visuo-Tactile_Dexterous_Reinforcement_Learning|DexTacHIL-RL: Task-Constrained Human Intervention for Visuo-Tactile Dexterous Reinforcement Learning]]
- **作者**: Ruiqiang Wang, Fucai Zhu, Yanhou Lai, Koichi Hashimoto
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，强化学习 0.8，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《DexTacHIL-RL: Task-Constrained Human Intervention for Visuo-Tactile Dexterous Reinforcement Learning》归入 具身智能、强化学习、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：DexTacHIL-RL, HIL-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Human-in-the-loop (HIL) reinforcement learning is promising for robotic manipulation, but applying it to dexterous hands remains difficult due to high-dimensional hand control and limited contact-state observability. We propose DexTacHIL-RL, a real-world visuo-tactile HIL-RL framework that represents task-relevant dexterity as progress along a task-specific path of semantic 16-DoF hand configurations. The path is constructed from a small set of key hand states collected through hand-over-hand teaching, allowing both the human operator and the policy to control dexterous motion through a shared one-dimensional progress coordinate. Fingertip tactile sensing provides direct contact information to complement vision and improve learning reliability in contact-rich tasks. Across four real-world contact-rich tasks, DexTacHIL-RL outperforms offline and interactive imitation-learning baselines. Tactile feedback increases average success from 43% to 90% and reduces training time by 26% versus vision only. A controlled user study further shows higher task completion and improved usability, targeting, and fine adjustment with lower physical workload than direct dexterous teleoperation.

</details>

---

### [[20_Research/Papers/大模型/A_Scoping_Review_of_State-of-the-Art_Industrial_Use_Cases,_Hardware_Platforms,_and_Reproducibility_of_Quadruped_Robots|A Scoping Review of State-of-the-Art Industrial Use Cases, Hardware Platforms, and Reproducibility of Quadruped Robots]]

![[assets/2612.05736_first_page.png|800]]

- **arXiv**: [2612.05736](https://arxiv.org/abs/2612.05736)
- **PDF**: https://arxiv.org/pdf/2612.05736
- **详细分析**: [[20_Research/Papers/大模型/A_Scoping_Review_of_State-of-the-Art_Industrial_Use_Cases,_Hardware_Platforms,_and_Reproducibility_of_Quadruped_Robots|A Scoping Review of State-of-the-Art Industrial Use Cases, Hardware Platforms, and Reproducibility of Quadruped Robots]]
- **作者**: Panna Zsoldos, Zsombor Zrubka, Péter Galambos
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 1.5，大模型 0.1，机器人 1.1）
- **关联关键词**: LLM, ComputerVision

#### 研究背景与动机

《A Scoping Review of State-of-the-Art Industrial Use Cases, Hardware Platforms, and Reproducibility of Quadruped Robots》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-World, TRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Quadruped robots are rapidly transitioning from research prototypes to deployable autonomous platforms in complex industrial environments. However, their technological maturity and operational bottlenecks remain fragmented across the literature. This paper presents a systematic scoping review, following the PRISMA-ScR guidelines, to evaluate 88 recent publications, screened and charted through an LLM-assisted pipeline under human verification. The final search was conducted on 4 June 2026. Our synthesis maps the primary deployment domains (predominantly Energy &amp; Power, General Industrial, and Construction &amp; AEC, followed by Mining) and identifies visual/thermal inspection and exploration as the dominant application tasks, followed by 3D mapping and safety monitoring. The hardware analysis reveals a heavy reliance on commercial platforms (e.g., Unitree, ANYmal, Spot). Through a cross-tabulation of real-world deployments, we demonstrate that within the included peer-reviewed literature, while the reported end-to-end validation is exceptionally high (81 of 88 studies, 92.0%), the reproducibility of the applied research is severely hindered by a critical lack of open-source availability (3 of 88 studies, 3.4%). This review provides a comprehensive baseline of the current industrial quadruped ecosystem and highlights necessary directions for future transparent developments.

</details>

---

### [[20_Research/Papers/具身智能/Act_with_Sight,_Verify_by_Touch_Adapting_VLAs_to_Object_Insertion_via_Tactile_Memory_Retrieval|Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval]]

![[assets/2612.05625_figure.png|800]]

- **arXiv**: [2612.05625](https://arxiv.org/abs/2612.05625)
- **PDF**: https://arxiv.org/pdf/2612.05625
- **详细分析**: [[20_Research/Papers/具身智能/Act_with_Sight,_Verify_by_Touch_Adapting_VLAs_to_Object_Insertion_via_Tactile_Memory_Retrieval|Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval]]
- **作者**: Takuma Tsukakoshi, Yang-Sen Lin, Toshihiko Fukushima, Masashi Hamaya, Mai Nishimura
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.4（加权：具身智能 0.9，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ForceVLA, TAP-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models remain brittle on contact-rich manipulation. Object insertion requires force and tactile feedback, which is absent from the image-action corpora that pretrain VLA models. We ask how to supply force and tactile modality to a pretrained VLA from tens of demonstrations. Fine-tuning the VLA alone is not sufficient: vision and language priors come from web-scale corpora, while each tactile sample requires a physical contact event on real hardware, so tens of demonstrations fall orders of magnitude short of what would shift the pretrained action distribution. The corrective motions within insertion settle in the tail of that distribution. To address this, we propose TACMI (TACtile Memory for Inspecting VLA Actions), a test-time verifier that supplies force and tactile feedback from outside the policy. TACMI stores tactile primitives from past demonstrations as force-tactile embeddings in a non-parametric memory, and re-ranks the candidate actions a policy generates by nearest-neighbor distance to the stored primitives under the current contact state. The policy never reads touch. On real-robot peg-in-hole insertion, we compare the fine-tuned VLA with and without the verifier. TACMI raises success from 65.6% to 84.4% on a demonstrated peg shape and from 18.8% to 75.0% on a shape absent from the memory. We believe that TACMI, a test-time verifier, is a promising route to equipping pretrained policies with modalities their pretraining never supplied.

</details>

---

### [[20_Research/Papers/强化学习/Agentic_Hill_Climbing_Test-Time_Policy_Optimization_for_Robot_Learning|Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning]]

![[assets/2612.05579_figure.png|800]]

- **arXiv**: [2612.05579](https://arxiv.org/abs/2612.05579)
- **PDF**: https://arxiv.org/pdf/2612.05579
- **详细分析**: [[20_Research/Papers/强化学习/Agentic_Hill_Climbing_Test-Time_Policy_Optimization_for_Robot_Learning|Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning]]
- **作者**: Wenxuan Yuan, Haoyu Wang, Yiming Yang, Xiaohang Tang, Zhuo Sun, Xiaoyuan Cheng
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能, 大模型
- **相关性评分**: 2.3（加权：具身智能 0.3，大模型 0.1，强化学习 0.8，机器人 1.1）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning》归入 机器人、强化学习、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-World, SERL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Must a robot reason at every step to benefit from a general-purpose agent's capabilities? We investigate a different paradigm: using agent computation to improve a robot policy rather than requiring the agent to control the robot at deployment. The central question is how external knowledge can become behavior that a foundation policy can execute on its own. We introduce Agentic Test-Time Policy Optimization for robot learning, which does policy improvement via a cycle of experience, imagination, and learning. The foundation policy provides a behavioral prior; an agent constructs a simulator through an agentic harness and searches for local corrections to policy failures; and a shared agentic rubric guides behavioral evaluation and policy refinement. Test-time compute scales through search depth: each iteration uses execution feedback to revise corrections and evaluate how the policy continues after intervention. This separates the computation used to discover better behavior from the computation required to execute it. Across multiple models, environments, benchmarks, and on a real robot, we study how deeper agent-guided search improves task execution and how subsequent learning improves policy performance. The results support a paradigm in which external agent capabilities contribute to policy improvement while deployment retains real-time control without online agent intervention.

</details>

---

### [[20_Research/Papers/具身智能/World_as_Interface_Unlocking_Frontier_Agents_for_Embodied_Navigation_through_Interactive_3D_Worlds|World as Interface: Unlocking Frontier Agents for Embodied Navigation through Interactive 3D Worlds]]

![[assets/2612.05553_figure.png|800]]

- **arXiv**: [2612.05553](https://arxiv.org/abs/2612.05553)
- **PDF**: https://arxiv.org/pdf/2612.05553
- **详细分析**: [[20_Research/Papers/具身智能/World_as_Interface_Unlocking_Frontier_Agents_for_Embodied_Navigation_through_Interactive_3D_Worlds|World as Interface: Unlocking Frontier Agents for Embodied Navigation through Interactive 3D Worlds]]
- **作者**: Haifei Liu, Peiyao Zhao, Shuhan Guo, Yaqing Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.5，大模型 0.5，机器人 0.3）
- **关联关键词**: Agent, EmbodiedAI, ComputerVision

#### 研究背景与动机

《World as Interface: Unlocking Frontier Agents for Embodied Navigation through Interactive 3D Worlds》归入 具身智能、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：E3VS-Bench, GOAT-Bench, HM-EQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

What if an embodied agent could inspect the world it has explored, rather than reconstructing its layout mentally from scattered observations? We investigate this possibility through World as Interface: exposing a persistent, reconstructed 3D world as a space that pretrained frontier agents can actively inspect and act upon. This shifts part of the burden of integrating observations across viewpoints to an external world representation, while allowing the agent to decide what to examine and where to move. We introduce 3DWorld-Nav, a training-free navigation system that lets agents control virtual viewpoints and select physical destinations by pointing in rendered views. Without navigation-specific model training, the same interface achieves strong results across language-guided navigation, object-goal navigation, sequential multi-goal navigation, and embodied question answering. Ablations show that reconstructed 3D views improve navigation over camera-only observations, with further gains from agent-controlled viewpoint inspection. Our results suggest that how an agent interacts with accumulated spatial information can be as consequential as how that information is represented.

</details>

---

### [[20_Research/Papers/具身智能/FSC-PPO_Multi-Agent_Reinforcement_Learning_on_ORCA_Feasible_Velocity_Sets_for_Safe_Navigation|FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation]]

![[assets/2612.05478_figure.png|800]]

- **arXiv**: [2612.05478](https://arxiv.org/abs/2612.05478)
- **PDF**: https://arxiv.org/pdf/2612.05478
- **详细分析**: [[20_Research/Papers/具身智能/FSC-PPO_Multi-Agent_Reinforcement_Learning_on_ORCA_Feasible_Velocity_Sets_for_Safe_Navigation|FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation]]
- **作者**: Jialin Ying, Guohua Wu, Yihuan Liao
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 机器人, 具身智能
- **相关性评分**: 2.3（加权：具身智能 0.3，大模型 0.5，强化学习 1，机器人 0.5）
- **关联关键词**: Agent, EmbodiedAI, RL

#### 研究背景与动机

《FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation》归入 强化学习、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：CADRL, DRL, Feasible-Set, GA3C-CADRL, InforMARL, SRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In multi-agent systems such as warehouse mobile robots, drone swarms, and autonomous vehicle fleets, agents must avoid collisions and reach their goals cooperatively using only local sensing. However, existing safe reinforcement learning methods either rely on heuristic reward shaping, expected cost constraints, or learned barrier functions whose safety is difficult to verify rigorously, or apply post-hoc projection to policy outputs, introducing gradient aliasing and entropy regularization distortion. To address these limitations, we propose Feasible-Set-Coordinate Proximal Policy Optimization (FSC-PPO). Each agent constructs its feasible velocity set online, uses a gauge map to establish a bijection between a fixed latent sampling space and the interior of the feasible velocity set, and invokes a fallback mechanism when the set is degenerate or empty. This enables the policy to sample and train directly within the feasible velocity set, so that safety is governed structurally by the set construction. Theoretical analysis establishes problem equivalence before and after the mapping, derives online-checkable safety criteria, and bounds the suboptimality gap of the restricted policy class. Experiments demonstrate that FSC-PPO achieves high safety alongside superior sample efficiency and task completion, and generalizes zero-shot to substantially larger teams.

</details>

---

### [[20_Research/Papers/大模型/UC-SLAM_A_Multimodal_SLAM_Framework_Integrating_4-D_Millimeter-Wave_Radar_and_LiDAR_for_Adverse_Weather_and_Complex_Road_Conditions|UC-SLAM: A Multimodal SLAM Framework Integrating 4-D Millimeter-Wave Radar and LiDAR for Adverse Weather and Complex Road Conditions]]

![[assets/2612.05393_figure.png|800]]

- **arXiv**: [2612.05393](https://arxiv.org/abs/2612.05393)
- **PDF**: https://arxiv.org/pdf/2612.05393
- **详细分析**: [[20_Research/Papers/大模型/UC-SLAM_A_Multimodal_SLAM_Framework_Integrating_4-D_Millimeter-Wave_Radar_and_LiDAR_for_Adverse_Weather_and_Complex_Road_Conditions|UC-SLAM: A Multimodal SLAM Framework Integrating 4-D Millimeter-Wave Radar and LiDAR for Adverse Weather and Complex Road Conditions]]
- **作者**: Weisheng Gong, Chen He, Z. Jane Wang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.3，大模型 0.6，机器人 1.1）
- **关联关键词**: LLM, Multimodal, RL

#### 研究背景与动机

《UC-SLAM: A Multimodal SLAM Framework Integrating 4-D Millimeter-Wave Radar and LiDAR for Adverse Weather and Complex Road Conditions》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Compound adverse weather, low illumination, and road impacts jointly degrade geometric, visual, and inertial measurements. This paper presents UC-SLAM, an environment-adaptive multisensor SLAM system built around three coordinated radar--LiDAR reliability mechanisms. The unified snow-rejection policy (USP) gives range-consistent static radar support first-priority veto authority over Doppler-motion and free-space/isolation rejection, then applies frame-level guards to regulate the resulting point set. Residual-Only Radar Plane Refinement (RAPR) blends radar-supported and LiDAR plane normals for pose-residual evaluation while retaining LiDAR-derived plane parameters in the persistent map. Weather-Adaptive Radar Weighting (WARW) scales radar residuals by a self-quality factor derived from the static-return ratio, reducing radar influence to its numerical floor when static support is insufficient. A vision-language model (VLM) selects scene-dependent sensor settings from RGB imagery. We evaluate localization and mapping on 14 selected DIDLM sequences and six regular-scene NTU4DRadLM sequences. Across DIDLM, UC-SLAM achieves a mean translational ATE RMSE of 7.86~m, compared with 9.32~m for Fast-LiVO2, while producing clearer rainy-scene maps.

</details>

---

### [[20_Research/Papers/机器人/A_Map-Aware_Hybrid_Backtracking_Strategy_for_Random-Tree-Based_Robotic_Exploration|A Map-Aware Hybrid Backtracking Strategy for Random-Tree-Based Robotic Exploration]]

![[assets/2612.05378_figure.png|800]]

- **arXiv**: [2612.05378](https://arxiv.org/abs/2612.05378)
- **PDF**: https://arxiv.org/pdf/2612.05378
- **详细分析**: [[20_Research/Papers/机器人/A_Map-Aware_Hybrid_Backtracking_Strategy_for_Random-Tree-Based_Robotic_Exploration|A Map-Aware Hybrid Backtracking Strategy for Random-Tree-Based Robotic Exploration]]
- **作者**: Haitham El-Hussieny
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《A Map-Aware Hybrid Backtracking Strategy for Random-Tree-Based Robotic Exploration》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕论文提出的建模、算法或系统设计进行实验验证。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Sensor-based Random Tree (SRT) exploration builds a tree of visited configurations and, when no new configuration can be reached, backtracks through its parents. An earlier enhancement (E-SRT) replaced this walk with a shortest path to the first ancestor whose estimated information gain exceeds a threshold, and reported time savings of up to 30 %. We re-implement both methods for a TurtleBot3 Burger with its 360-degree LDS-01 lidar and identify why E-SRT's savings partly come from stopping early: rooms that the robot observes through a doorway fall inside the safe regions of corridor nodes, so the SRT validity rule leaves no admissible candidate and the robot returns home with whole rooms unexplored. A first remedy, global utility-based node selection, appeared faster only because it also stopped earlier and was slower at equal completeness. We therefore propose H-SRT, a hybrid that keeps E-SRT's local ancestor search, falls back to the nearest informative node anywhere in the tree, scores nodes with a cached, occlusion-aware lookahead gain on the occupancy map, and admits candidates inside other safe regions when the map predicts unseen space. In a pre-registered test on four unseen environments, three sensor ranges and 20 paired seeds (1440 runs), H-SRT covered more than E-SRT in 11 of 12 conditions and reached 90 % coverage sooner in 12 of 12 (mean coverage 95.2 % vs. 67.5 %). It was faster than basic SRT at non-inferior coverage in only 4 of 12, and a frontier planner remains more complete at 1.9x the time. We also show that the single exploration metric proposed with E-SRT is invariant to its weights.

</details>

---

### [[20_Research/Papers/机器人/STAR_Sensing_Transport_Across_Regions_for_Robotic_Gas_Source_Localization|STAR: Sensing Transport Across Regions for Robotic Gas Source Localization]]

![[assets/2612.05331_first_page.png|800]]

- **arXiv**: [2612.05331](https://arxiv.org/abs/2612.05331)
- **PDF**: https://arxiv.org/pdf/2612.05331
- **详细分析**: [[20_Research/Papers/机器人/STAR_Sensing_Transport_Across_Regions_for_Robotic_Gas_Source_Localization|STAR: Sensing Transport Across Regions for Robotic Gas Source Localization]]
- **作者**: Mengsheng Wang, Quanqi Zheng, Lei Chen
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《STAR: Sensing Transport Across Regions for Robotic Gas Source Localization》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Locating gas leaks is important for industrial safety and emergency response. Recirculating airflow around obstacles can carry gas away from a leak, so robots may repeatedly encounter high concentrations as they move farther from the source. We present Sensing Transport Across Regions (STAR), a hierarchical multi-robot method that uses paired gas concentration and wind measurements to evaluate gas transport rather than concentration alone. STAR proposes candidate regions from an initial survey, compares gas inflow and outflow across their boundaries to identify a source-containing region, and localizes the source within it. We evaluate STAR in simulations with different obstacle layouts and gas dispersion models. In the baseline comparison, STAR achieves a lower mean localization error than PMFS. In real-world experiments, a team of physical robots consistently selects a region containing the carbon dioxide source and estimates its position using onboard measurements. These experiments demonstrate the practical effectiveness of STAR for gas source localization.

</details>

---

### [[20_Research/Papers/强化学习/Taming_First-Order_Gradients_in_Differentiable_World_Models_for_Agile_Humanoid_Control|Taming First-Order Gradients in Differentiable World Models for Agile Humanoid Control]]

![[assets/2612.05318_figure.png|800]]

- **arXiv**: [2612.05318](https://arxiv.org/abs/2612.05318)
- **PDF**: https://arxiv.org/pdf/2612.05318
- **详细分析**: [[20_Research/Papers/强化学习/Taming_First-Order_Gradients_in_Differentiable_World_Models_for_Agile_Humanoid_Control|Taming First-Order Gradients in Differentiable World Models for Agile Humanoid Control]]
- **作者**: Han Yu, Yubiao Ma
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 强化学习
- **相关性评分**: 3.4（加权：具身智能 1.5，强化学习 0.2，世界模型 0.6，机器人 1.1）
- **关联关键词**: RL

#### 研究背景与动机

《Taming First-Order Gradients in Differentiable World Models for Agile Humanoid Control》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Unlike model-free reinforcement learning, which relies on scalar returns, differentiable world-model control learns exclusively via first-order pathwise gradients through imagined dynamics. While systems such as SuperMimic enable fast whole-body humanoid tracking, scaling to agile skills exposes three coupled sources of gradient distortion: pathwise rollout gradients truncated by short horizons and corrupted by contact spikes; terminal value derivatives left unconstrained by scalar regression, confounded across survival and tracking timescales, and biased away from rigid-body physics; and gradient support misaligned with hard transitions and model errors. We present a unified gradient-fidelity algorithm addressing all three factors jointly via median-capped long-horizon backpropagation with cosine annealing, a factored survival-tracking critic grounded in real trajectories with single-pass Sobolev derivative alignment, and error-aware prioritized rollouts bootstrapped by a vanishing residual inverse-dynamics prior. Across three seeds on a 29-DoF Unitree G1 (440 motions), our method matches SuperMimic's converged accuracy in 2.7$\times$ and 3.1$\times$ fewer GPU-hours under generalized and maximal coordinates without retuning, lowers final kinematic errors by 23-34%, surpasses SuperMimic's converged agile accuracy within 30% of training updates, preserves 15-25% lower errors under unseen friction, payload, and push perturbations, and is validated by 3-seed leave-one-out ablations.

</details>

---

### [[20_Research/Papers/机器人/Zero-Tracker_Enabling_Zero-Shot_Cross-Embodiment_Whole-Body_Tracking_via_Dual-Space_Jacobian_Transformers|Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Whole-Body Tracking via Dual-Space Jacobian Transformers]]

![[assets/2612.05294_figure.png|800]]

- **arXiv**: [2612.05294](https://arxiv.org/abs/2612.05294)
- **PDF**: https://arxiv.org/pdf/2612.05294
- **详细分析**: [[20_Research/Papers/机器人/Zero-Tracker_Enabling_Zero-Shot_Cross-Embodiment_Whole-Body_Tracking_via_Dual-Space_Jacobian_Transformers|Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Whole-Body Tracking via Dual-Space Jacobian Transformers]]
- **作者**: Yifei Huang, Yazhao Yang, Zhihui Cai, Xiaolong Wu, Weijia Li, Tianle Shi, Ji Jin, Zihao Liu, Jianzhuang Zhao, Songlin Dong, Xinyuan Chang, Yihong Gong...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Robotics

#### 研究背景与动机

《Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Whole-Body Tracking via Dual-Space Jacobian Transformers》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：DynNet, KinNet, NerveNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Prevailing cross-embodiment humanoid trackers directly predict black-box joint-position setpoints, entangling motion intent with robot-specific joint layouts and servo inertias. On unseen morphologies, chasing unreachable targets, ignoring posture-dependent lever-arm coupling, and relying on unadapted joint setpoints trigger torque chatter or impact collapse across mass scales. Inspired by shadow puppetry, we propose Zero-Tracker, a holistic paradigm and architecture that upgrades cross-embodiment tracking from black-box joint-setpoint prediction to motion-wrench dual-space impedance admittance control. Embedding analytical differential kinematics directly into a 100% shared Transformer--where cross-space interactions obey Jacobian pushforward-pullback duality and kinematic-Gramian preconditioning--learns transferable coordination over nine anatomical anchors with zero target-embodiment rollouts, gradient updates, or per-robot PD retuning. Coupling feasible kinematic projection with puppet-string task wrench-impedance actuation and a dissipative damping structure yields low-chatter, impact-compliant control on standard position-controlled motors across unseen inertias. Across 33 simulated commercial humanoids spanning 16 brands and 27 zero-exposure platforms, Zero-Tracker reaches 76.2% zero-shot SEED-200 success--lifting agile LAFAN-60 success nearly threefold from 10.7% to 30.4% over joint-setpoint baselines and by 22% to 38% relative over same-protocol unstructured or masked Transformers while halving MPJPE. Project page: https://zero-tracker.github.io/.

</details>

---

### [[20_Research/Papers/具身智能/CrossWAM_Imagine,_Execute,_Refine_for_Zero-Shot_Cross-Embodiment_Manipulation|CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation]]

![[assets/2612.05268_figure.png|800]]

- **arXiv**: [2612.05268](https://arxiv.org/abs/2612.05268)
- **PDF**: https://arxiv.org/pdf/2612.05268
- **详细分析**: [[20_Research/Papers/具身智能/CrossWAM_Imagine,_Execute,_Refine_for_Zero-Shot_Cross-Embodiment_Manipulation|CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation]]
- **作者**: Qiwei Li, Jun Guo, Xicheng Gong, Nan Sun, Peiyan Li, Xinghang Li, Tao Kong, Yadong Mu, Jiahuan Zhou
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.4（加权：具身智能 0.9，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AnyCamVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalist robot policies, including vision-language-action (VLA) models and world-action models (WAMs), are typically pre-trained on data from many embodiments and then fine-tuned for one fixed robot, camera, and control interface. This coupling makes a trained policy difficult to reuse once the robot morphology or the camera configuration changes, even when the task and the underlying object dynamics are unchanged. We therefore study zero-shot cross-embodiment transfer, in which a policy trained on a single source embodiment must control robots never seen during training, under camera configurations never seen either, without collecting any target demonstration. Our starting point is that, how a task should unfold (how objects move and how contacts form) is largely independent of the robot that executes it, whereas the source robot's appearance is tightly bound to one particular arm and camera. Building on this observation, CrossWAM comprises three components. First, we make the imagined future of a world-action model embodiment-agnostic, removing the source arm by video inpainting and re-expressing its motion as an abstract gripper trace. Second, because a viewpoint change reprojects the same world state onto different pixels and thereby biases the predicted actions, we close the loop with an \textit{imagination--observation refiner} that compares the imagined future against what actually happened after execution and corrects the actions not yet executed. Third, an asynchronous denoising schedule assigns fewer denoising steps to near-future frames, reducing first-video latency by $48.5\%$. On the bimanual RoboTwin~2.0 benchmark, which jointly varies embodiment and camera pose, CrossWAM improves success rate by up to $22.1\%$ over the strongest prior method, and real-robot experiments on two platforms confirm that it transfers under simultaneous embodiment and viewpoint shift.

</details>

---

### [[20_Research/Papers/具身智能/StriPE_A_Phase-Aware_Two-Stage_Training_Framework_for_Effective_and_Efficient_Robotic_Manipulation|StriPE: A Phase-Aware Two-Stage Training Framework for Effective and Efficient Robotic Manipulation]]

![[assets/2612.05221_figure.png|800]]

- **arXiv**: [2612.05221](https://arxiv.org/abs/2612.05221)
- **PDF**: https://arxiv.org/pdf/2612.05221
- **详细分析**: [[20_Research/Papers/具身智能/StriPE_A_Phase-Aware_Two-Stage_Training_Framework_for_Effective_and_Efficient_Robotic_Manipulation|StriPE: A Phase-Aware Two-Stage Training Framework for Effective and Efficient Robotic Manipulation]]
- **作者**: Mingtong Dai, Lingbo Liu, Zhouxia Wang, Guanqi Peng, Yongjie Bai, Zejia Liu, Feng Yan, Heng Yang, Chunjie Chen, Xinyu Wu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 3.6（加权：具身智能 2.1，强化学习 0.2，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《StriPE: A Phase-Aware Two-Stage Training Framework for Effective and Efficient Robotic Manipulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Fast-VLA, Realtime-VLA, StarVLA, TempoVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models enable generalist robotic manipulation, yet every action carries a dual cost: invoking a multi-billion-parameter backbone per policy call and consuming physical time per control step. VLAs are commonly adapted via supervised fine-tuning (SFT) followed by reinforcement learning (RL) post-training, yet existing methods fail to couple both stages around trajectory phases: prior phase-aware acceleration is confined to offline SFT, whereas two-stage pipelines imitate demonstrations conservatively and perturb all actions in an action chunk uniformly during RL. To address this, we propose StriPE (Stride Resampling and Phase-Guided Exploration), a phase-aware two-stage training framework that couples SFT and RL through a shared trajectory decomposition into free-space transit and contact-rich interaction phases. First, during SFT, phase-aware stride resampling trains the policy to dynamically skip across transit phases while densely refining actions in interaction phases. Next, leveraging intermediate representations of the frozen VLA backbone, we train a lightweight phase head to predict step-wise interaction probabilities across each action chunk. Finally, guided by these predictions during PPO, StriPE reallocates a fixed exploration budget toward contact-critical steps to improve exploration efficiency without deployment overhead. Extensive simulation and real-robot experiments show that StriPE achieves the highest success rates after SFT with up to 40% fewer control steps and 39% fewer policy calls, and on challenging tasks RL post-training substantially boosts reliability, matching or surpassing strong RL baselines with markedly higher execution efficiency.

</details>

---

### [[20_Research/Papers/具身智能/Dual-Channel_Human_Intervention_Learning_and_Variable_Residual_Authority_for_Frozen-VLA_Residual_RL|Dual-Channel Human Intervention Learning and Variable Residual Authority for Frozen-VLA Residual RL]]

![[assets/2612.05206_figure.jpg|800]]

- **arXiv**: [2612.05206](https://arxiv.org/abs/2612.05206)
- **PDF**: https://arxiv.org/pdf/2612.05206
- **详细分析**: [[20_Research/Papers/具身智能/Dual-Channel_Human_Intervention_Learning_and_Variable_Residual_Authority_for_Frozen-VLA_Residual_RL|Dual-Channel Human Intervention Learning and Variable Residual Authority for Frozen-VLA Residual RL]]
- **作者**: Shohei Kamiguchi, Fabio Cuccaro, Cristian C. Beltran Hernandez, Masashi Hamaya
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 2.3（加权：具身智能 1.8，强化学习 0.2，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Dual-Channel Human Intervention Learning and Variable Residual Authority for Frozen-VLA Residual RL》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Frozen-VLA, HIL-SERL, HiL-ResRL, OHP-RL, SC-VLA, ZPRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Pretrained vision-language-action (VLA) models can be adapted to a target environment with online reinforcement learning, but updating the large model during training is costly. Where inference and learning share a single GPU, a practical alternative is to finetune the VLA once, freeze it, and leave the remaining adaptation to two small learned components: a residual policy that proposes bounded edits to the frozen model's actions, and a critic that ranks the resulting candidates. Human interventions collected during that adaptation can enter the update at three structurally different places: the residual actor that proposes corrections, the critic that ranks them, and the bound on how far a correction may depart from the proposal it edits. This paper presents a framework that uses interventions at all three. Dual-Channel Human Intervention Learning (DC-HIL) supervises the residual with the operator's correction, expressed relative to the base proposal it replaced and projected into the currently admissible range, and separately lowers the value of the autonomous actions that preceded a takeover. Variable Residual Authority (VRA) learns the bound itself from how often the operator's corrections exceed it, with the entropy target adjusted so that the temperature does not chase the bound as it moves. On three real manipulation tasks DC-HIL + VRA outperforms an otherwise identical baseline that also collects human interventions but replays them as ordinary training data. The advantage persists when that baseline is run at the same, larger correction bound the learned authority reaches, indicating that the gain comes from how the interventions are used rather than from a wider bound alone.

</details>

---

### [[20_Research/Papers/具身智能/PalmEV_Edge_AI_for_Confined-Space_Navigation_on_a_Palm-Sized_Drone_Using_Monocular_Embedded_Event-Based_Vision|PalmEV: Edge AI for Confined-Space Navigation on a Palm-Sized Drone Using Monocular Embedded Event-Based Vision]]

![[assets/2612.05193_figure.jpg|800]]

- **arXiv**: [2612.05193](https://arxiv.org/abs/2612.05193)
- **PDF**: https://arxiv.org/pdf/2612.05193
- **详细分析**: [[20_Research/Papers/具身智能/PalmEV_Edge_AI_for_Confined-Space_Navigation_on_a_Palm-Sized_Drone_Using_Monocular_Embedded_Event-Based_Vision|PalmEV: Edge AI for Confined-Space Navigation on a Palm-Sized Drone Using Monocular Embedded Event-Based Vision]]
- **作者**: Zhitao Yu, Ebrahim Aleem, Aiqi Hu, Varun Iyer, Shouei Tong, Xin Zhou, Sriram Kodey, Sawyer Fuller
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: EmbodiedAI, Systems

#### 研究背景与动机

《PalmEV: Edge AI for Confined-Space Navigation on a Palm-Sized Drone Using Monocular Embedded Event-Based Vision》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：U-Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autonomous navigation for insect-scale aerial robots requires visual perception and control under extreme size, speed, weight, and power (SSWaP) constraints. Motivated by these requirements, we present an event-based visual navigation system operating fully autonomously on a palm-sized quadrotor drone. The system combines a monocular event camera (Prophesee GENX320) with a microcontroller board equipped with a neural processing unit (OpenMV Cam N6). We trained an encoder-decoder network to estimate depth from ternary event masks; a simple steering controller aims in the direction of greater depth, relying on the quadrotor's onboard flight controller to maintain stable forward flight. Hardware-oriented architecture modifications and optimized event preprocessing enable operation at approximately 10 Hz fully onboard. In corridor navigation tasks with checkerboard-patterned walls, we obtained 100% success in turns of both directions ranging from 45 to 135 degrees, with initial heading offsets of up to 60 degrees. Architectural comparisons characterize the trade-off between depth accuracy and inference latency. The complete palm-sized event vision (PalmEV) system weighs 56.9 g, more than an order of magnitude less than any previous drone equipped with an event camera. The resource-constrained visual navigation demonstrated here is a step toward even more limited implementations at insect scale.

</details>

---

### [[20_Research/Papers/具身智能/What_Should_an_Embodied_Policy_Model_Remember_Learning_Policy-Sufficient_Memory_for_Non-Markovian_Robotic_Control|What Should an Embodied Policy Model Remember? Learning Policy-Sufficient Memory for Non-Markovian Robotic Control]]

![[assets/2612.05151_figure.png|800]]

- **arXiv**: [2612.05151](https://arxiv.org/abs/2612.05151)
- **PDF**: https://arxiv.org/pdf/2612.05151
- **详细分析**: [[20_Research/Papers/具身智能/What_Should_an_Embodied_Policy_Model_Remember_Learning_Policy-Sufficient_Memory_for_Non-Markovian_Robotic_Control|What Should an Embodied Policy Model Remember? Learning Policy-Sufficient Memory for Non-Markovian Robotic Control]]
- **作者**: Junyang Shu, Yongtao Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.9（加权：具身智能 1.5，大模型 0.1，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《What Should an Embodied Policy Model Remember? Learning Policy-Sufficient Memory for Non-Markovian Robotic Control》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MemoryVLA, OpenVLA, RMBench, Real-World, TrackVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic manipulation often requires acting on information no longer visible in the current observation, such as object-state changes, failed attempts, or completed subtasks. Existing policies approximate this dependence with short histories, fixed action chunks, or retrieved episodes, but do not directly learn a fixed-capacity online state optimized for action prediction. We propose Policy-Sufficient Memory (PSM), a jointly trainable module that treats memory as a compact policy-conditioning state rather than a full-history cache. PSM uses learnable event queries to extract event tokens from multimodal encoder features, matches them to fixed-size memory slots, and updates each slot with a learned mixture of keep, write, accumulate, and forget operators anchored by a learnable empty-memory state. The key advantage is that PSM lets the policy learn what to remember and how to update memory from the standard robot-learning objective itself, while maintaining a fixed inference-time memory footprint, avoiding external episode banks, and requiring no task-specific memory labels. On RMBench, PSM raises the total average success rate of Diffusion Policy from 5.8% to 26.6% and that of Mem-0 from 39.2% to 48.2%. Mem-0+PSM achieves the highest total average among the evaluated methods and the best result on six of nine tasks. In real-world evaluation, PSM improves the average success rate from 19.2% to 27.5%. These results demonstrate the potential of learned policy-sufficient memory to support effective decision-making in memory-dependent manipulation. The project repository is at https://github.com/VDIGPKU/PSM.

</details>

---

### [[20_Research/Papers/具身智能/CARE-VLA_Context-Aware_Retrieval_of_Execution_Experience_for_Agentic_VLA_Planning|CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning]]

![[assets/2612.05148_figure.png|800]]

- **arXiv**: [2612.05148](https://arxiv.org/abs/2612.05148)
- **PDF**: https://arxiv.org/pdf/2612.05148
- **详细分析**: [[20_Research/Papers/具身智能/CARE-VLA_Context-Aware_Retrieval_of_Execution_Experience_for_Agentic_VLA_Planning|CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning]]
- **作者**: Wei Wang, Lei Jia, Yang Luo, Jingyu Sun, Wentao Bu, EreJin, Guang Dai, Jingdong Wang, Mengmeng Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.2（加权：具身智能 1.8，大模型 0.1，机器人 0.3）
- **关联关键词**: Multimodal, Agent

#### 研究背景与动机

《CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CARE-VLA, MAP-VLA, MemoryVLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Agentic vision-language-action (VLA) systems use external planners and execution memories to support frozen control policies. However, task- or episode-level memories do not directly align with local planning decisions, and irrelevant or redundant experience can distract the planner. We propose CARE-VLA, a training-free framework for context-aware retrieval of step-level execution experience. Its read-only multimodal bank links each primitive execution to its preceding context, outcome, and before-after observations, allowing local evidence to be retrieved across tasks and episodes. At each decision boundary, CARE-VLA filters records by execution-context compatibility, fuses task-and-context and visual rankings, and selects evidence with diverse next primitives and distinct source episodes. A compact Memory Card supplements the planner's original context without updating planner or VLA parameters. On LIBERO-Pro and RoboTwin C2R, CARE-VLA achieves success rates of 80.3% and 61.6%, exceeding the published Harness VLA results with the corresponding Codex planners by 8.1 and 3.6 percentage points. On LIBERO-Pro episodes successfully completed by both methods, it reduces average primitive executions by 8.9%. These results support step-level experience retrieval for improving frozen agentic VLA planning.

</details>

---

### [[20_Research/Papers/具身智能/RoboIntervene_A_Dataset_for_Learning_When_to_Step_In_and_How_to_Recover_Robot_Policy_Execution|RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution]]

![[assets/2612.05133_figure.png|800]]

- **arXiv**: [2612.05133](https://arxiv.org/abs/2612.05133)
- **PDF**: https://arxiv.org/pdf/2612.05133
- **详细分析**: [[20_Research/Papers/具身智能/RoboIntervene_A_Dataset_for_Learning_When_to_Step_In_and_How_to_Recover_Robot_Policy_Execution|RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution]]
- **作者**: Cixiao Zhang, Jingwei Xu, Mufan Liu, Runhao Li, Yanhao Liu, Xiangyu Xu, Yehan Zhao, Zhenbo Yu, Yin Xu
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CheckVLA, CycleVLA, VLA-FixBench, X-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot policies such as vision--language--action (VLA) and world-action models (WAMs) can deviate from task goals without recognizing it. Effective intervention requires deciding when to step in and how to recover from the resulting state. Existing failure and recovery datasets offer limited data from multiple policies pairing intervention points with successful correction trajectories. We introduce \textsc{RoboIntervene}, a dataset that pairs task-dependent intervention annotations from multiple VLA and WAM policies with successful tool-call correction trajectories. We collect naturally occurring errors in VLA and WAM rollouts across three simulation platforms and annotate intervention points combining task-dependent rules with human review. The correction subset retains high-quality tool-call trajectories that satisfy local recovery conditions, each linked to its source intervention point. \textsc{RoboIntervene} contains 12,230 curated successful correction trajectories. Using this supervision, we train \textsc{RoboIntervene-Base} for intervention judgment and executable correction generation. In closed-loop evaluation, our intervention procedure yields relative improvements of 18.94\%, 13.42\%, and 21.50\% in $π_{0.5}$ task success on LIBERO-PRO, RoboTwin 2.0, and RoboDojo, respectively. \textsc{RoboIntervene} will be publicly released.

</details>

---

### [[20_Research/Papers/强化学习/Behavior-aware_Hybrid_Planning_and_Control_Method_for_Space_Robot-Structure_Systems_with_Vibration_Suppression|Behavior-aware Hybrid Planning and Control Method for Space Robot-Structure Systems with Vibration Suppression]]

![[assets/2612.05098_figure.png|800]]

- **arXiv**: [2612.05098](https://arxiv.org/abs/2612.05098)
- **PDF**: https://arxiv.org/pdf/2612.05098
- **详细分析**: [[20_Research/Papers/强化学习/Behavior-aware_Hybrid_Planning_and_Control_Method_for_Space_Robot-Structure_Systems_with_Vibration_Suppression|Behavior-aware Hybrid Planning and Control Method for Space Robot-Structure Systems with Vibration Suppression]]
- **作者**: Le Zhang, Junhui Liu, Hanlin Dong, Zhiqiang Ma, Panfeng Huang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能, 大模型
- **相关性评分**: 1.9（加权：具身智能 0.3，大模型 0.1，强化学习 0.4，机器人 1.1）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Behavior-aware Hybrid Planning and Control Method for Space Robot-Structure Systems with Vibration Suppression》归入 机器人、强化学习、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；结果验证了方案可行性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large-scale on-orbit assembly tasks present significant challenges for space robot-structure systems (SRSS) due to the inherent strong coupling between rigid manipulator motion and flexible structural dynamics. Conventional decoupled strategies often struggle to reconcile the conflict between agile maneuvering and vibration suppression. To address this, this paper proposes a unified behavior-aware hybrid framework that seamlessly integrates intelligent planning with robust control. The architecture synergizes a deep reinforcement learning (DRL)-based planner with an adaptive feedback optimal controller (AFOC). Acting as a global decision-maker, the DRL agent proactively synthesizes trajectories that exploit the robot-structure coupling effects, simultaneously satisfying obstacle avoidance constraints and suppressing oscillations at the source. At the execution stage, the AFOC functions as a physically constrained ``active damper''. By formulating online gain tuning as a convex optimization problem with one-step dynamics prediction, it guarantees rigorous stability and robustly dissipates energy from unmodeled disturbances. Numerical simulations validate that the proposed framework achieves a drastic reduction in residual vibration energy while maintaining precise trajectory tracking under model uncertainties.

</details>

---

### [[20_Research/Papers/机器人/A_Simulation_Framework_for_Evaluating_Deep-Sea_Nodule_Collection_Using_Digital_Asset_Decoupling_and_Robot-Centric_Streaming|A Simulation Framework for Evaluating Deep-Sea Nodule Collection Using Digital Asset Decoupling and Robot-Centric Streaming]]

![[assets/2612.05073_figure.png|800]]

- **arXiv**: [2612.05073](https://arxiv.org/abs/2612.05073)
- **PDF**: https://arxiv.org/pdf/2612.05073
- **详细分析**: [[20_Research/Papers/机器人/A_Simulation_Framework_for_Evaluating_Deep-Sea_Nodule_Collection_Using_Digital_Asset_Decoupling_and_Robot-Centric_Streaming|A Simulation Framework for Evaluating Deep-Sea Nodule Collection Using Digital Asset Decoupling and Robot-Centric Streaming]]
- **作者**: Shimin Yu, Can Xue, Changhong He, Kesuan Gong, Ziyi Sun, Bingchen Liang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, ComputerVision, Systems

#### 研究背景与动机

《A Simulation Framework for Evaluating Deep-Sea Nodule Collection Using Digital Asset Decoupling and Robot-Centric Streaming》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：MarineGym, OceanSim, UNav-Sim, UWSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Deep-sea polymetallic nodules are a potential source of critical metals, and their collection requires sustained operation over wide seabed areas. Costly, poorly repeatable offshore trials make simulation important for comparing collection concepts. Scene construction requires accurate geometry and kinematics for contact-critical robot components, but equally detailed reconstruction of numerous environmental objects demands substantial effort. We therefore propose digital asset decoupling: CAD models represent critical robot components, while AI-assisted 3D generation supplies environmental objects for mesh simplification and scaling. Full-field loading also consumes substantial memory, whereas local loading risks losing nodule identities and collection states during unloading and revisits. Robot-centric streaming activates nearby objects while retaining global nodule records. Under an idealized moving-collection rule, streaming reproduced full-scene capture histories and reduced peak process memory by up to 77.8%. A conventional tracked collector's MuJoCo results were comparable in magnitude to engineering references, supporting model credibility. The framework then estimated performance for a proposed distributed fleet of four autonomous underwater vehicles (AUVs). The fleet had lower field recovery under normal operation but smaller relative reductions in collected mass under identical single-unit pause schedules scaled to respective normal mission durations. Together, these methods support repeatable assessment of collection concepts and operational continuity over wide seabed areas.

</details>

---

### [[20_Research/Papers/具身智能/HuGEM_A_Humanoid_Manipulation_Dataset_with_Paired_Goal-_and_Execution-Level_Instructions|HuGEM: A Humanoid Manipulation Dataset with Paired Goal- and Execution-Level Instructions]]

![[assets/2612.05026_figure.png|800]]

- **arXiv**: [2612.05026](https://arxiv.org/abs/2612.05026)
- **PDF**: https://arxiv.org/pdf/2612.05026
- **详细分析**: [[20_Research/Papers/具身智能/HuGEM_A_Humanoid_Manipulation_Dataset_with_Paired_Goal-_and_Execution-Level_Instructions|HuGEM: A Humanoid Manipulation Dataset with Paired Goal- and Execution-Level Instructions]]
- **作者**: Yeongjae Choi, Woo-han Yun, Jaeho Shin, Jaehong Kim, ByungOk Han
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《HuGEM: A Humanoid Manipulation Dataset with Paired Goal- and Execution-Level Instructions》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ActionNet, FineVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Natural-language instructions for robot manipulation can vary in behavioral specificity, from specifying only a task goal to additionally describing execution details such as hand choice or handover. This raises two questions: how well does a policy transfer across instruction granularities, and how reliably does it follow specified execution details? We introduce HuGEM, a real-world humanoid manipulation dataset containing 33,365 demonstrations across four task families. Each demonstrated behavior is paired with a goal-level instruction and a more specific execution-level instruction, allowing instruction granularity to vary without changing the underlying behavior. Using HuGEM, we construct a controlled real-robot benchmark that evaluates both changes in instruction granularity between training and evaluation and the ability to follow different execution details while keeping the task goal fixed. Our experiments show that task success can change substantially when the instruction granularity differs between training and evaluation. More importantly, policies trained with both granularities remain highly successful across instruction types, yet are less reliable at following specified execution details, highlighting an important distinction between task completion and instruction following. HuGEM will be publicly available at https://scholarchoi-yjchoi.github.io/HuGEM/.

</details>

---

### [[20_Research/Papers/强化学习/Diagnosis-Guided_Recovery_from_Curriculum_Stalls_in_Agentic_Robot_Reinforcement_Learning|Diagnosis-Guided Recovery from Curriculum Stalls in Agentic Robot Reinforcement Learning]]

![[assets/2612.05022_figure.png|800]]

- **arXiv**: [2612.05022](https://arxiv.org/abs/2612.05022)
- **PDF**: https://arxiv.org/pdf/2612.05022
- **详细分析**: [[20_Research/Papers/强化学习/Diagnosis-Guided_Recovery_from_Curriculum_Stalls_in_Agentic_Robot_Reinforcement_Learning|Diagnosis-Guided Recovery from Curriculum Stalls in Agentic Robot Reinforcement Learning]]
- **作者**: Hui Yang, Wei Sun, Licheng Zhong, Gim Hee Lee
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能
- **相关性评分**: 2.2（加权：具身智能 0.3，强化学习 0.8，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Diagnosis-Guided Recovery from Curriculum Stalls in Agentic Robot Reinforcement Learning》归入 机器人、强化学习、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic reinforcement learning often stalls at transitions between intermediate skills, but low task success alone reveals neither where progress breaks down nor how to restore it. This limited feedback makes reward repair difficult to target and assess since higher reward does not necessarily reflect progress toward the intended behavior. We introduce CADRE, an agentic framework that addresses this ambiguity through a curriculum of verifiable physical milestones. Each stage pairs a fixed behavioral target with an editable reward potential to separate what the policy must achieve from the learning signal used to guide it. This separation allows CADRE to use rollout and reward evidence to localize blocked physical transitions and revise the affected stage reward without changing the criterion for success. Candidate repairs start from a shared learner state and are evaluated against the unchanged milestone to compare their effects on physical progress. The selected repair supports continued training from previously learned behavior. The curriculum thus provides a common structure for locating failures and testing targeted interventions that restore progress toward the original task. The project page is available at https://huiyang0613.github.io/CADRE-page/.

</details>

---

### [[20_Research/Papers/具身智能/Lower_Cost,_Better_Actions_ManipISA_for_Open-Weight_Robot_Agents|Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents]]

![[assets/2612.05002_figure.png|800]]

- **arXiv**: [2612.05002](https://arxiv.org/abs/2612.05002)
- **PDF**: https://arxiv.org/pdf/2612.05002
- **详细分析**: [[20_Research/Papers/具身智能/Lower_Cost,_Better_Actions_ManipISA_for_Open-Weight_Robot_Agents|Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents]]
- **作者**: Lei Ye, Xin Li, Annan Wang, Zunhan Wang, Lei Yang, Ziying Song, Jingyang Hu, Xiaotian Chen, Kehua Yang, Chau Yuen, Jie Xiong, Hongbo Jiang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.3（加权：具身智能 1.5，大模型 0.5，机器人 1.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot-use agents (RUAs) built on large language models (LLMs) now compete with vision-language-action (VLA) models and world action models (WAMs) on robot manipulation leaderboards. We ask how far agents can go when their advances depend entirely on frontier proprietary models, where it stops, and whether the token costs of repeated LLM calls are acceptable for practical deployment. Our system, ManipISA, provides agents with an interactive code-execution framework that enables competitive robotic manipulation with low-cost LLMs. Inspired by the layered abstraction of instruction set architectures (ISAs) in computer systems, ManipISA connects the LLM and the execution layer through explicit action semantics. The LLM handles high-level planning and target generation, while the execution layer computes robot motions, monitors execution, and verifies target attainment. Post-action visual and state feedback supports closed-loop replanning. Without privileged inputs, out-of-the-box ManipISA with DeepSeek Flash/high achieves a Score of 39.18 and a success rate of 32.65% on RoboDojo, surpassing the published GPT-6 Astra direct-control baseline (28.97/22.48%) and DeepSeek Flash baseline (2.99/1.92%), as well as several vision-language-action (VLA) and world action model (WAM) baselines. Under the evaluated configuration, it achieves a token API cost per success (CPS) of $0.4592. We also evaluate ManipISA with GPT-6 Astra as its planner, achieving a success rate of 57.14% and a Score of 61.31 across the full RoboDojo task suite. Code is available at https://github.com/Harbara-Ai/ManipISA.

</details>

---

### [[20_Research/Papers/机器人/FINEST_A_Benchmark_for_Submillimeter_Robotic_Insertion_with_Exploratory_Demonstrations_and_Force_Feedback|FINEST: A Benchmark for Submillimeter Robotic Insertion with Exploratory Demonstrations and Force Feedback]]

![[assets/2612.04960_figure.png|800]]

- **arXiv**: [2612.04960](https://arxiv.org/abs/2612.04960)
- **PDF**: https://arxiv.org/pdf/2612.04960
- **详细分析**: [[20_Research/Papers/机器人/FINEST_A_Benchmark_for_Submillimeter_Robotic_Insertion_with_Exploratory_Demonstrations_and_Force_Feedback|FINEST: A Benchmark for Submillimeter Robotic Insertion with Exploratory Demonstrations and Force Feedback]]
- **作者**: Pengwei Zhang, Weigang Xue, Shangxuan Zhang, Kailin Lyu, Mengyang Li, Yongwei Zhang, Yongen Zhao, Yiman Li, Jiazhe Wei, Xinpan Meng, Zhenghua Ma, Fang Deng...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《FINEST: A Benchmark for Submillimeter Robotic Insertion with Exploratory Demonstrations and Force Feedback》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reliable precision insertion becomes increasingly difficult as assembly clearances shrink. Small alignment errors can prevent direct insertion, requiring the robot to explore through contact and refine its alignment. Exploratory demonstrations provide examples of this behavior during training, while force feedback supplies contact information during execution. Yet existing benchmarks do not provide a controlled setting for evaluating their effects. We introduce FINEST, a simulation benchmark that uses a controllable pipeline for generating exploratory demonstrations and a unified force-torque interface to enable this evaluation across diverse insertion tasks and controlled clearances. Experiments show that policies trained on direct-insertion demonstrations degrade sharply at submillimeter clearances. Exploratory demonstrations consistently improve performance across policies, tasks, and clearances, while force feedback provides additional gains and reduces contact loads. Their combination performs best, and the same complementary effect persists in real-robot experiments. These findings show that exploratory demonstrations and force feedback provide distinct and complementary benefits for reliable precision insertion.

</details>

---

### [[20_Research/Papers/机器人/FERN_Fourier_Evidential_Regression_Network_for_Robotic_Information_Gathering|FERN: Fourier Evidential Regression Network for Robotic Information Gathering]]

![[assets/2612.04879_figure.png|800]]

- **arXiv**: [2612.04879](https://arxiv.org/abs/2612.04879)
- **PDF**: https://arxiv.org/pdf/2612.04879
- **详细分析**: [[20_Research/Papers/机器人/FERN_Fourier_Evidential_Regression_Network_for_Robotic_Information_Gathering|FERN: Fourier Evidential Regression Network for Robotic Information Gathering]]
- **作者**: Sourav Raxit, Abdullah Al Redwan Newaz
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《FERN: Fourier Evidential Regression Network for Robotic Information Gathering》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic Information Gathering (RIG) relies on the uncertainty quantification of an inference model to identify critical regions of a spatial field for efficient data collection. Gaussian processes (GPs) with stationary and nonstationary kernels have been widely adopted for spatial modeling. However, existing RIG algorithms struggle to capture prediction uncertainty accurately in real-world spatial data, where variability differs across locations, leading to poor map construction. We propose a Fourier Evidential Regression Network (FERN) that provides calibrated uncertainty estimates and disentangles aleatoric uncertainty from observation noise and epistemic uncertainty from observed data. Learning uncertainty in this form enables RIG systems to generate high-fidelity maps. Building on this, we propose an importance sampling-based information-theoretic planning algorithm that exploits FERN's superior uncertainty quantification to collect more informative data around high-error regions, further improving prediction accuracy. We evaluate FERN on elevation mapping tasks, where it delivers better accuracy and uncertainty quantification than commonly used GP-based probabilistic models with popular nonstationary kernels. Field experiments demonstrate that the proposed method guides an Autonomous Aerial Vehicle (AAV) in collecting aerial imagery over a coastal marshland site. Videos of real-world and simulated experiments, and high-resolution versions of the figures are available at https://fern-rig.github.io/.

</details>

---

### [[20_Research/Papers/具身智能/QLIMB_End-to-End_Whole-Body_Control_for_Quadruped_Loco-Manipulation_and_Balance_on_Complex_Terrains|QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains]]

![[assets/2612.04860_figure.png|800]]

- **arXiv**: [2612.04860](https://arxiv.org/abs/2612.04860)
- **PDF**: https://arxiv.org/pdf/2612.04860
- **详细分析**: [[20_Research/Papers/具身智能/QLIMB_End-to-End_Whole-Body_Control_for_Quadruped_Loco-Manipulation_and_Balance_on_Complex_Terrains|QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains]]
- **作者**: Quancheng Qian, Peng Zhai, Zonghao Zhang, Long Yang, Yujie Xiong, Yuqi Li, Yueqi Zhang, Kangmai Hu, Mingyu Liu, Lihua Zhang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Equipping quadruped robots with manipulators significantly expands their operational workspace. However, for small-scale systems constrained by limited joint torques, achieving robust whole-body control on unstructured terrains remains a substantial challenge. Existing learning-based methods often face an inherent trade-off between locomotion stability and manipulation dexterity: traversing terrains introduces continuous base perturbations that constantly disturb state observations, significantly disrupting precise manipulation learning, whereas training exclusively on flat ground fails to yield robust locomotion skills for unstructured environments. To address these challenges, we propose QLIMB, a novel end-to-end whole-body control framework tailored for small-scale quadruped manipulators. We introduce a latent belief mixing mechanism that adaptively fuses mode-specific state representations to decouple state estimation for agile locomotion and stable manipulation within a unified policy, enabling seamless transitions between mobility and interaction modes. Furthermore, the policy exhibits emergent leg-arm coordination, ensuring smooth postural adaptations and intrinsic self-balancing during manipulation. Extensive real-world experiments demonstrate that QLIMB enables small-scale quadruped manipulators to achieve robust locomotion and stable manipulation on challenging terrains.

</details>

---

### [[20_Research/Papers/机器人/CoKIO_Command-Conditioned_Kinematic-Inertial_Odometry_with_Visual_Fusion_for_Quadruped_Robots|CoKIO: Command-Conditioned Kinematic-Inertial Odometry with Visual Fusion for Quadruped Robots]]

![[assets/2612.04854_first_page.png|800]]

- **arXiv**: [2612.04854](https://arxiv.org/abs/2612.04854)
- **PDF**: https://arxiv.org/pdf/2612.04854
- **详细分析**: [[20_Research/Papers/机器人/CoKIO_Command-Conditioned_Kinematic-Inertial_Odometry_with_Visual_Fusion_for_Quadruped_Robots|CoKIO: Command-Conditioned Kinematic-Inertial Odometry with Visual Fusion for Quadruped Robots]]
- **作者**: Yang Ren, Nianjin Ye, Haipeng Li, Bo Yang, Hai Jiang, Menglong Yang, Wei Li, Lanpeng Jia, Ping Tan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, Systems

#### 研究背景与动机

《CoKIO: Command-Conditioned Kinematic-Inertial Odometry with Visual Fusion for Quadruped Robots》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reliable odometry for quadruped robots remains challenging under unreliable contact and degraded visual observations. Motion commands provide useful priors, while the actual motion of the robot would differ from its intended motion. The key challenge is to exploit these priors while accounting for execution-dependent deviations through proprioceptive feedback. We propose CoKIO, a command-conditioned kinematic-inertial odometry (KIO) framework that explicitly combines nominal motion with learned residual corrections. Command integration supplies a metric translation prior, while gyroscope integration provides a rotation prior. A recurrent network conditions its corrections on joint observations and recent motion history, recursively composing full 6-DoF trajectories. Beyond standalone odometry, CoKIO formulates its relative translation and rotation estimates as motion factors in visual bundle adjustment. These factors anchor monocular metric scale and provide complementary constraints for reducing drift in visual odometry (VO) and visual-inertial odometry (VIO). Experiments on GrandTour and Go2 demonstrate state-of-the-art KIO performance and integrating CoKIO with VO and VIO backends further yields substantial improvements in trajectory accuracy. Code will be released.

</details>

---

### [[20_Research/Papers/具身智能/Learning_Visual_Navigation_Policies_through_Differentiable_Motion_Prediction|Learning Visual Navigation Policies through Differentiable Motion Prediction]]

![[assets/2612.04842_figure.png|800]]

- **arXiv**: [2612.04842](https://arxiv.org/abs/2612.04842)
- **PDF**: https://arxiv.org/pdf/2612.04842
- **详细分析**: [[20_Research/Papers/具身智能/Learning_Visual_Navigation_Policies_through_Differentiable_Motion_Prediction|Learning Visual Navigation Policies through Differentiable Motion Prediction]]
- **作者**: Longrui Yang, Nianjin Ye, Zhenyu Hou, Bo Yang, Bingling Huang, Yang Ren, Lei Hao, Lanpeng Jia
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.6（加权：具身智能 0.9，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Learning Visual Navigation Policies through Differentiable Motion Prediction》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Quadruped navigation requires velocity commands that account for the execution response of the robot and its locomotion controller. We learn compact visual navigation policies through a differentiable motion predictor trained on recorded execution. The predictor maps measured states and candidate commands to future planar poses and body velocities. During offline imitation learning, it remains frozen while trajectory, footprint-aware safety, and reference endpoint losses update the policy through predicted motion. The policy combines depth, a local goal, recent commands, and causal motion history to generate forward-velocity and yaw-rate sequences. Evaluations on simulated trajectories and held-out Unitree Go2 recordings show improved prediction over analytic SE(2) integration. Closed-loop evaluation on 1,500 matched simulation episodes compares our framework with analytic-integration training and navigation baselines. On Cluttered-Hard, training through the learned predictor improves the in-goal rate from 92.93\% to 95.20\%. The deployed navigation model contains 5.39 million parameters and averages 12.00 ms per complete inference call on a Jetson Orin NX. We further deploy the policy on a physical Unitree Go2 through its existing locomotion controller.

</details>

---

### [[20_Research/Papers/具身智能/Flow_Once,_Act_Many_Towards_Zero-Step_Flow_Policies_for_Robot_Manipulation|Flow Once, Act Many: Towards Zero-Step Flow Policies for Robot Manipulation]]

![[assets/2612.04832_figure.png|800]]

- **arXiv**: [2612.04832](https://arxiv.org/abs/2612.04832)
- **PDF**: https://arxiv.org/pdf/2612.04832
- **详细分析**: [[20_Research/Papers/具身智能/Flow_Once,_Act_Many_Towards_Zero-Step_Flow_Policies_for_Robot_Manipulation|Flow Once, Act Many: Towards Zero-Step Flow Policies for Robot Manipulation]]
- **作者**: Yuxuan Hu, Jindou Jia, Jiaxiao Shi, Xiangyu Chen, Chuhao Zhou, Jiaqi Bai, Yue Yang, Zirui Li, Jianfei Yang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《Flow Once, Act Many: Towards Zero-Step Flow Policies for Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：FlashVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generative policies have become a leading approach to robot manipulation, but larger models increase inference costs on compute-limited platforms. One-step flow policies reduce sampling cost but still repeat visual encoding and flow prediction at every policy query. In this paper, we ask whether the flow vector must be recomputed for every action chunk. We propose 0-step Flow policy (0-Flow), which computes the flow once and reuses it for several subsequent chunks. Our key insight is that, during temporally coherent motion, the latent displacement from recent motion to future actions may remain similar across consecutive queries. In a one-step flow from the robot's history, this displacement is exactly the flow vector, whose prediction dominates inference cost. 0-Flow caches this flow vector and adds it to a starting point encoded from the latest robot states, generating new action chunks with zero flow-network evaluations on reuse queries. A reused vector alone does not guarantee accurate actions, so 0-Flow is trained to predict current actions using earlier flow vectors from the same demonstration. An adaptive reuse gate decides when to recompute. Compared with recomputing at every query, 0-Flow saves 55.4% of inference time on 15 LIBERO tasks and 54.6% on five real-robot tasks, with similar success rates. The adaptive reuse gate trades some time savings for more reliable execution, particularly on long-horizon tasks.

</details>

---

### [[20_Research/Papers/具身智能/UA-WMP_Uncertainty-Aware_World_Models_toward_Robust_Perceptive_Legged_Locomotion_over_Challenging_Terrains|UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains]]

![[assets/2612.04822_figure.jpg|800]]

- **arXiv**: [2612.04822](https://arxiv.org/abs/2612.04822)
- **PDF**: https://arxiv.org/pdf/2612.04822
- **详细分析**: [[20_Research/Papers/具身智能/UA-WMP_Uncertainty-Aware_World_Models_toward_Robust_Perceptive_Legged_Locomotion_over_Challenging_Terrains|UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains]]
- **作者**: Jimin Song, Yongsik Jin, Sang Jun Lee
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人, 强化学习
- **相关性评分**: 3.2（加权：具身智能 1.5，强化学习 0.2，世界模型 1，机器人 0.5）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains》归入 具身智能、世界模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-to-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging terrains. Recent end-to-end perceptive locomotion approaches leverage world models to encode high-dimensional visual observations into compact latent representations. However, these latent representations are incorporated into the policy input without an explicit estimate of perceptual reliability, which may degrade locomotion performance under ambiguous or temporally inconsistent depth observations. In this work, we propose Uncertainty-Aware World Model-based Perception (UA-WMP), which incorporates perceptual reliability into world-model representation and temporal aggregation. A spatial depth uncertainty representation and posterior--prior latent disagreement are incorporated into the policy features, while historical recurrent states are aggregated through confidence-dependent weighting to reduce the influence of unreliable temporal information. We further use the estimated uncertainty to compute a risk score, which is incorporated into a speed-dependent penalty during policy optimization. Simulation experiments with a quadrupedal robot show improved performance across diverse terrains, with particularly large reductions in velocity tracking error on the challenging Tilt and Crawl terrains. Evaluation in simulation environments reconstructed from real-world scenes using 3D Gaussian Splatting further shows higher average locomotion performance than the state-of-the-art baseline. Further analysis of the relationships among estimated uncertainty, depth prediction error, and velocity tracking error indicates that the uncertainty estimate reflects perceptual reliability relevant to locomotion performance.

</details>

---

### [[20_Research/Papers/具身智能/Repair2Skill_A_Vision-Language-Action_Framework_for_Robotic_Furniture_Repair|Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair]]

![[assets/2612.04796_figure.png|800]]

- **arXiv**: [2612.04796](https://arxiv.org/abs/2612.04796)
- **PDF**: https://arxiv.org/pdf/2612.04796
- **详细分析**: [[20_Research/Papers/具身智能/Repair2Skill_A_Vision-Language-Action_Framework_for_Robotic_Furniture_Repair|Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair]]
- **作者**: Mukesh Mani Tripathi, Huang Xin, Qingqing Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.8（加权：具身智能 1.5，大模型 0.2，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MobileNet, Real-World, ResNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Repair tasks differ fundamentally from robotic assembly, requiring fault localization, reverse dependency reasoning, and safe interaction with structurally degraded objects. While recent vision-language models have shown promise for high-level task reasoning, applying them to repair scenarios demands careful integration with perception, dependency modeling, and execution constraints. This paper presents Repair2Skill, a vision-language-action framework for robotic furniture repair that focuses on repair planning and simulation-based execution validation. The system detects damaged furniture components using a lightweight SSDLite-MobileNetV3 detector trained on procedurally generated synthetic damage data, constructs repair-oriented dependency graphs, and generates structured repair plans using a constrained large language model. Repair plans are restricted to a fixed action vocabulary and strict JSON schema to ensure deterministic parsing and feasibility. Generated plans are validated and visualized in a PyBullet simulation environment using kinematic action primitives, enabling interpretable verification of action ordering and dependency resolution without contact-rich physical manipulation. Experimental results demonstrate reliable part-damage association, achieving 76.8% mAP on real images, 100% valid repair plan generation under strict constraints, and stable simulation-based validation across diverse repair scenarios. These results suggest that lightweight, constrained vision-language pipelines can support autonomous repair planning in bounded domains and provide a foundation for future work on physically grounded robotic repair.

</details>

---

### [[20_Research/Papers/机器人/Learning_from_kinodynamic_demonstrations_for_robotic_selective_fruit_harvesting|Learning from kinodynamic demonstrations for robotic selective fruit harvesting]]

![[assets/2612.04687_figure.png|800]]

- **arXiv**: [2612.04687](https://arxiv.org/abs/2612.04687)
- **PDF**: https://arxiv.org/pdf/2612.04687
- **详细分析**: [[20_Research/Papers/机器人/Learning_from_kinodynamic_demonstrations_for_robotic_selective_fruit_harvesting|Learning from kinodynamic demonstrations for robotic selective fruit harvesting]]
- **作者**: Alejandro Velasquez, Cindy Grimm, Joseph R. Davidson
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Learning from kinodynamic demonstrations for robotic selective fruit harvesting》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Selective fruit harvesting is a multi-phase task that involves complex perception and motion. The picking process consists of three distinct stages, with different perception modalities for each. During approach the primary modality is visual, while establishing the grasp and the actual picking motion are driven by tactile/force feedback. We propose using learning from demonstration to teach a robot to pick apples with a gripper custom-designed for the task. Because the touch sensing modalities for the robot are different than human ones (air pressure and wrist force-torque) we use a puppeteering approach for collecting demonstrations. We collected over 374 kinesthetic demonstrations using a physical apple proxy that has similar physical characteristics to a real apple pick. We then train three Long Short Term Memory (LSTM) models to predict the End Effector (EEF) twist, one for each phase. The approach phase uses visual (in-hand camera plus time of flight) data, while the grasp and pick phase primarily use force-torque measured at the wrist. We trained the LSTM models on a subset of data, and evaluated the models on the remaining subset. The trained models were then tested by performing novel end-to-end pick sequences. In in-lab trials, we achieved success rates of 95%, 88%, and 97% for the approach, contact, and pick phases, respectively, and 83% for the full harvest cycle

</details>

---
