# cs.AI | Artificial Intelligence | 2026-12-01

#arxiv #ComputerScience

**论文数**: 30

### [[20_Research/Papers/强化学习/RoboPSer_Reliable_and_Diverse_Robotic_Pen_Spinning_via_Guided_Model-to-Policy_Refinement|RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement]]

![[assets/2611.41908_figure.png|800]]

- **arXiv**: [2611.41908](https://arxiv.org/abs/2611.41908)
- **PDF**: https://arxiv.org/pdf/2611.41908
- **详细分析**: [[20_Research/Papers/强化学习/RoboPSer_Reliable_and_Diverse_Robotic_Pen_Spinning_via_Guided_Model-to-Policy_Refinement|RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement]]
- **作者**: Xueyi Liu, Haozhe Cui, Xizhe Feng, He Wang, Li Yi
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 强化学习
- **相关性评分**: 2.0（加权：具身智能 0.9，强化学习 0.2，机器人 0.9）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement》归入 机器人、具身智能、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：NeuralSim, URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrically constrained finger gaiting. The framework uses real-world experience to improve both the training simulator and the deployed controller. Offline human guidance and coarse-physics-guided analysis identify targeted corrections, which we optimize through physical trials to establish initial success. The resulting trajectories support learning a hybrid simulator with shared per-contact neural compensation, reducing contact-model mismatch and enabling policy refinement in simulation. The refined controller provides a stronger high-frequency feedback base, while its rollouts define a structured action representation for learning coordinated residual sequences through real-world reinforcement learning. This enables direct real-world optimization without further dynamics-model refinement. Across six dynamic and four slower tasks on two hand embodiments, mean success rises from 0% to 98% over 50 trials per task (all $\geq 90\%$, nine $\geq 96\%$, six 100%). Sustained rotation exceeds 20 minutes on selected tasks and 30 minutes ($268\pi$ radians) beyond pen spinning. Selected policies partially generalize zero-shot to new objects; 250-500 additional real-world rollouts yield 96-100% success on seven variants and 16+ minutes of continuous rotation on an eighth. These results suggest a practical sim-to-real path from zero success under direct transfer to reliable real-world execution of challenging, dynamic, contact-sensitive dexterous skills. Website: this https URL

</details>

---

### [[20_Research/Papers/具身智能/Navigation_Code_World_Model_Decoupling_Semantic_Path_Planning_from_Visual_Rendering|Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering]]

![[assets/2611.41729_figure.png|800]]

- **arXiv**: [2611.41729](https://arxiv.org/abs/2611.41729)
- **PDF**: https://arxiv.org/pdf/2611.41729
- **详细分析**: [[20_Research/Papers/具身智能/Navigation_Code_World_Model_Decoupling_Semantic_Path_Planning_from_Visual_Rendering|Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering]]
- **作者**: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Zhibo Chen
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 世界模型, 具身智能
- **相关性评分**: 2.7（加权：具身智能 0.6，世界模型 1，机器人 1.1）
- **关联关键词**: Agent, EmbodiedAI, WorldModel

#### 研究背景与动机

《Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering》归入 机器人、世界模型、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、世界模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World, Target-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning. Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges. We introduce Navigation Code World Model (NavCWM), a training-free framework that decouples semantic path planning from visual rendering through executable 3D scene code. Given historical egocentric observations and a language instruction, its code front end synthesizes and visually refines a scene program against observed views before planning a collision-free path toward the instructed target. This code front end drives two interchangeable back ends: frozen video generators guided by structural proxies and 3D Gaussian Splatting for direct novel-view synthesis. In benchmark evaluation on Target-Bench, NavCWM lifts a frozen video renderer from 0.277 to 0.503 in weighted overall score, achieving state-of-the-art training-free performance and surpassing the fine-tuned reference. The same scene code and proxies also transfer zero-shot to two additional frozen video renderers with comparable results. Proxy ablations trace these gains to complete untextured 3D geometry rather than sparse landmarks, single-plane motion, or colored meshes. In real-world indoor and outdoor scenes, pairing executable spatial memory with Gaussian splatting outperforms episodic memory in long-horizon planning and enables instruction-driven data generation. To our knowledge, NavCWM is the first code world model for navigation, pointing toward interpretable, verifiable, and renderer-agnostic world representations for mobile robots.

</details>

---

### [[20_Research/Papers/具身智能/Adapting_Vision-Language-Action_Policies_to_Moving_Objects_with_Kinematic_Residuals|Adapting Vision-Language-Action Policies to Moving Objects with Kinematic Residuals]]

![[assets/2611.41679_figure.png|800]]

- **arXiv**: [2611.41679](https://arxiv.org/abs/2611.41679)
- **PDF**: https://arxiv.org/pdf/2611.41679
- **详细分析**: [[20_Research/Papers/具身智能/Adapting_Vision-Language-Action_Policies_to_Moving_Objects_with_Kinematic_Residuals|Adapting Vision-Language-Action Policies to Moving Objects with Kinematic Residuals]]
- **作者**: Aditya Parameshwaran, Nianyi Li, Yue Wang
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Adapting Vision-Language-Action Policies to Moving Objects with Kinematic Residuals》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DynamicVLA, OpenVLA, SmolVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies are developed mostly in quasi-static scenes and degrade sharply once the target object moves. The action chunks that realize the same grasp differ for every object velocity, and standard fine-tuning leaves the policy to learn this dependence from limited motion diversity. We propose Kinematic Residual Adaptation (KRA), which removes the predictable part of this dependence from the learning problem. KRA integrates a planning-time constant-acceleration forecast into object displacement over the action horizon and subtracts it from the translational targets of each demonstrated chunk. It then fine-tunes a pretrained flow-based VLA on the residual chunks and restores the same displacement after sampling. Training and generation are linked by an exact, invertible change of action coordinates that keeps the backbone's flow-matching objective and sampler. During execution, bounded velocity innovation adds a displacement-error correction without re-querying the policy. With simulator-state velocity, KRA raises the average success of a velocity-conditioned DynamicVLA on a low-clutter variant of the Dynamic Object Manipulation benchmark from 25.9\% to 30.8\%, improves three other VLA backbones, and increases moving-target tracking coverage at training and held-out speeds.

</details>

---

### [[20_Research/Papers/具身智能/Says_Left,_Reaches_Right_Language_and_Action_Diverge_in_a_Hybrid_VLA|Says Left, Reaches Right: Language and Action Diverge in a Hybrid VLA]]

![[assets/2611.41640_figure.png|800]]

- **arXiv**: [2611.41640](https://arxiv.org/abs/2611.41640)
- **PDF**: https://arxiv.org/pdf/2611.41640
- **详细分析**: [[20_Research/Papers/具身智能/Says_Left,_Reaches_Right_Language_and_Action_Diverge_in_a_Hybrid_VLA|Says Left, Reaches Right: Language and Action Diverge in a Hybrid VLA]]
- **作者**: Aadi Palnitkar, Dmytro Kurdydyk
- **cs 子类**: cs.AI, cs.CL, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Says Left, Reaches Right: Language and Action Diverge in a Hybrid VLA》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：GatedDeltaNet, Open-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Interpretability methods can now read what a model will say before it says it. The Jacobian lens (J-lens) reads representations that its authors argue constitute a global workspace in LLMs. However, whether this workspace extends to physical action remains unclear. If a robot policy shares a workspace for words and actions, reading and editing its verbal representations should let us predict and steer its behavior. We test this in Galaxea G0.5, a vision-language-action model (VLA) that writes a plan, an arm token and discrete action tokens with shared weights in one decoding stream. Despite this architectural unification, editing what the lens reads changes the plan's stated side in 88% of plans naming one, yet redirects none of 35 reaches. By contrast, the recurrent memory of a prompt naming the other hand redirects 60% once the plan and arm tokens are forced to that side. Activation patching reveals that the plan's words depend primarily on attention, while action tokens depend on recurrent GatedDeltaNet (GDN) blocks. Notably, this verbal-motor dissociation is absent in G0.5's base model on a text task. Together, these findings challenge the assumption that reading what a robot policy would say reveals what it will do.

</details>

---

### [[20_Research/Papers/具身智能/FlowStride_Few-Step_Flow_Matching_Policies_for_Distilling_Multi-Gait_Humanoid_Locomotion|FlowStride: Few-Step Flow Matching Policies for Distilling Multi-Gait Humanoid Locomotion]]

![[assets/2611.41600_first_page.png|800]]

- **arXiv**: [2611.41600](https://arxiv.org/abs/2611.41600)
- **PDF**: https://arxiv.org/pdf/2611.41600
- **详细分析**: [[20_Research/Papers/具身智能/FlowStride_Few-Step_Flow_Matching_Policies_for_Distilling_Multi-Gait_Humanoid_Locomotion|FlowStride: Few-Step Flow Matching Policies for Distilling Multi-Gait Humanoid Locomotion]]
- **作者**: Savio Williams, Siddhanth Ramesh, Daan Visser
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.9（加权：具身智能 2.7，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《FlowStride: Few-Step Flow Matching Policies for Distilling Multi-Gait Humanoid Locomotion》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MPC-Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid robots often come with several locomotion controllers, and distilling them offline into a single policy is attractive. The pooled data are multimodal, however, because different experts respond to the same observation with different gaits. Diffusion policies can represent this multimodality, but they need tens of sequential network evaluations per control step, and their stochastic sampling can switch gaits from one step to the next. We present FlowStride, a conditional flow-matching policy for bipedal locomotion that maps a proprioceptive history to short chunks of joint-position targets with a few Euler steps of a deterministic ODE. Its velocity field is parameterised through a denoiser, and a warm-started receding-horizon variant reuses the shifted previous chunk. We prove three properties. A single cold-start Euler step collapses to behaviour cloning. With fixed noise the policy is a Lipschitz feedback law, whereas fresh-noise samplers have an action-jitter floor. The distributional error of warm-starting is bounded in Wasserstein distance. We evaluate on a multi-gait distillation task on the Unitree G1 in MuJoCo, in which a fast and a slow gait expert are pooled into 500,000 offline samples without the signal that distinguishes them. With four network evaluations(14.6x fewer floating-point operations than a 60-step DDPM policy), FlowStride walks in all flat-ground episodes, including at held-out and extrapolated speeds. It tracks velocity best among the learned policies, reproduces both gaits, and switches gait 3.1x less often within an episode than DDPM. Behaviour cloning falls in 18% of the episodes and collapses mostly onto one gait. Under severe unseen perturbations, all distilled policies fail where the experts partially succeed, a limitation we analyse.

</details>

---

### [[20_Research/Papers/具身智能/RoboNoid_Scaling_Humanoid_Intelligence_through_Agentic_Composition_and_Adaptation|RoboNoid: Scaling Humanoid Intelligence through Agentic Composition and Adaptation]]

![[assets/2611.41507_figure.png|800]]

- **arXiv**: [2611.41507](https://arxiv.org/abs/2611.41507)
- **PDF**: https://arxiv.org/pdf/2611.41507
- **详细分析**: [[20_Research/Papers/具身智能/RoboNoid_Scaling_Humanoid_Intelligence_through_Agentic_Composition_and_Adaptation|RoboNoid: Scaling Humanoid Intelligence through Agentic Composition and Adaptation]]
- **作者**: Yu Bai, Ziyi Bai, Ming-Ming Yu, Chaojie Li, Chaoyi Xu, Jintao Li, Siqi Li, Boyu Li, Xinrun Xu, Shuyi Lin, Heng Wang, Zhiwei Yu...
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.3（加权：具身智能 1.8，大模型 0.2，机器人 1.3）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《RoboNoid: Scaling Humanoid Intelligence through Agentic Composition and Adaptation》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Despite considerable advances in robotics and foundation models, there is still limited understanding of what data, representations, and architectures are necessary for general-purpose humanoid intelligence. Addressing this challenge requires studying humanoids as autonomous systems operating in realistic settings, rather than merely as collections of individually learned tasks. RoboNoid investigates scalable humanoid intelligence that meets the demands of dynamic real-world environments. Our approach is grounded in two complementary principles: reducing the constraints on data acquisition and reducing the reliance on precision and predictability during execution. The former motivates an RGB-centric approach to learning, making use of visual data that can be acquired at scale across diverse sources and embodiments. The latter calls for agents capable of adapting not only to unfamiliar environments and tasks, but also to noisy observations, imperfect execution, and their own mistakes. Situated experience is essential both to improving individual capabilities and to understanding how they should work together. To this end, we propose a composable agent architecture that allows capabilities to be independently developed, jointly evaluated, and progressively co-evolved. Realistic end-to-end scenarios bringing together locomotion, manipulation, physical reasoning, and human interaction expose challenges that are difficult to anticipate through isolated, task-specific experiments. This report presents the resulting architecture, empirical findings from complementary investigations, and open challenges that inform its evolution.

</details>

---

### [[20_Research/Papers/强化学习/GeoSCope_Grounded,_Stable_and_Controllable_Driving_World_Models|GeoSCope: Grounded, Stable and Controllable Driving World Models]]

![[assets/2611.41463_figure.png|800]]

- **arXiv**: [2611.41463](https://arxiv.org/abs/2611.41463)
- **PDF**: https://arxiv.org/pdf/2611.41463
- **详细分析**: [[20_Research/Papers/强化学习/GeoSCope_Grounded,_Stable_and_Controllable_Driving_World_Models|GeoSCope: Grounded, Stable and Controllable Driving World Models]]
- **作者**: Marius Kästingschäfer, Sudhanshu Mittal, Sebastian Bernhard, Thomas Brox
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能, 强化学习
- **相关性评分**: 2.12（加权：具身智能 0.3，强化学习 0.16，世界模型 1.16，机器人 0.5）
- **关联关键词**: RL, WorldModel, ComputerVision

#### 研究背景与动机

《GeoSCope: Grounded, Stable and Controllable Driving World Models》归入 世界模型、机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Ann-Arbor-City-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generative driving world models produce realistic video but lack grounding in a real location. Conditioned on their own predictions, they modify road layout and surrounding structures, causing long-horizon rollouts to diverge from the recorded scene. A policy evaluated in such rollouts is effectively tested on a different scene than the one recorded. We propose GeoSCope, a method that grounds driving world models in the geometry of a real route using only a single monocular recording. A dynamics-aware SLAM pipeline reconstructs a static 3D map of the route, which is rendered at the camera pose of each frame prior to its generation and used to condition a generative world model. Although the rendered signal is sparse and imperfect, the model learns to exploit it selectively. Experiments with three world models on four datasets show that this anchoring substantially reduces long-horizon drift and preserves scene structure without suppressing dynamic objects. Since the map can be rendered along arbitrary trajectories for conditioning, the same model supports counterfactual rollouts, turning existing video-based world models into grounded, stable, and controllable neural simulators. With geometric conditioning trained only on nuPlan, the approach transfers zero-shot to Waymo, MARS and nuScenes, and sets a new state of the art on the Ann-Arbor-City-Bench multi-traversal benchmark. Code and weights will be released soon.

</details>

---

### [[20_Research/Papers/具身智能/Zetta-RSR_Scaling_VLA_Post-Training_with_Interface-Guided_Real-Sim-Real_Data_Collection|Zetta-RSR: Scaling VLA Post-Training with Interface-Guided Real-Sim-Real Data Collection]]

![[assets/2611.41455_figure.png|800]]

- **arXiv**: [2611.41455](https://arxiv.org/abs/2611.41455)
- **PDF**: https://arxiv.org/pdf/2611.41455
- **详细分析**: [[20_Research/Papers/具身智能/Zetta-RSR_Scaling_VLA_Post-Training_with_Interface-Guided_Real-Sim-Real_Data_Collection|Zetta-RSR: Scaling VLA Post-Training with Interface-Guided Real-Sim-Real Data Collection]]
- **作者**: Yikai Zheng, Fu Chen, Xin Ding, Kejun Gao, Xuanyi Xie, Xiangyu Li, Bingjia Huang, Kun Li, Hao Wu, Yunxin Liu, Ting Cao
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.8，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Zetta-RSR: Scaling VLA Post-Training with Interface-Guided Real-Sim-Real Data Collection》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Agent-VLA, Real--Sim, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Continual post-training of vision-language-action (VLA) models is constrained by the cost of human data collection. We propose Zetta-RSR, which bootstraps multiple rounds of autonomous data collection and training through Real--Sim--Real from a small set of human demonstrations. In simulation, the agent explicitly explores the VLA's capability boundary and constructs skill interfaces grounded in states observable across domains to guide skill handoff and failure recovery on the real robot. Verified real-world corrective trajectories are used to post-train the VLA, and its updated capability boundary guides exploration in the next round, progressively transforming the agent's external assistance into the policy's autonomous action capabilities. In evaluations on an ARX Lift robot with pi0.5 and GR00T, Zetta-RSR uses 6 hours of additional human effort to collect valid trajectories equivalent to 48 hours of human data collection, and improves OOD success rate by 51.6 percentage points while reducing agent takeover rate by 24.3 percentage points through multiple iterations.

</details>

---

### [[20_Research/Papers/具身智能/Act_on_the_Low_Frequencies_Prefix_Execution_of_Vision-Language-Action_Chunks|Act on the Low Frequencies: Prefix Execution of Vision-Language-Action Chunks]]

![[assets/2611.41170_figure.png|800]]

- **arXiv**: [2611.41170](https://arxiv.org/abs/2611.41170)
- **PDF**: https://arxiv.org/pdf/2611.41170
- **详细分析**: [[20_Research/Papers/具身智能/Act_on_the_Low_Frequencies_Prefix_Execution_of_Vision-Language-Action_Chunks|Act on the Low Frequencies: Prefix Execution of Vision-Language-Action Chunks]]
- **作者**: Ziming Wang, Jingmin Zhu, Chutian Wang, Wenhao Zhang, Xiuyu Li
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Act on the Low Frequencies: Prefix Execution of Vision-Language-Action Chunks》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：LaRA-VLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies control a robot by predicting short sequences of future actions, called action chunks. When the policy runs on a remote server, every chunk travels to the robot as a message. Existing ways to shorten this message compress the chunk so that it can be reconstructed closely, or execute fewer of its steps per call, and how much of a chunk the robot needs to complete its task has rarely been measured. We propose frequency-prefix execution (FPE), a training-free method that sends only the low-frequency part of each chunk, which carries its overall motion. The robot rebuilds and executes the whole chunk, and the policy and its call schedule stay unchanged. Before quantization, the error of the rebuilt chunk equals the energy of the frequencies left out, and under a stable control loop these errors bound how far the robot drifts over an episode. Because the part of a chunk a robot needs varies with the state, we also propose PairGap, a certificate computed before deployment from simulator runs at saved states, which bounds how much task success the robot can lose at one state by executing the partial chunk in place of a full one. On the LIBERO benchmark with the OpenVLA-OFT and $\pi_{0.5}$ policies, in episodes paired with the full chunk and under a non-inferiority test, the two lowest frequencies keep task success on the Spatial and Object suites and four keep it on the long-horizon LIBERO-10 suite. With OpenVLA-OFT, executing half of each chunk per call about doubles the policy calls and lowers success on LIBERO-10, and under FAST+ the two-frequency coefficient stream is 29% smaller than the full chunk's.

</details>

---

### [[20_Research/Papers/具身智能/VLA$^3$_Towards_Native_Spatial_Super-Sensing_in_Vision_Language_Action_Model|VLA$^3$: Towards Native Spatial Super-Sensing in Vision Language Action Model]]

![[assets/2611.40705_first_page.png|800]]

- **arXiv**: [2611.40705](https://arxiv.org/abs/2611.40705)
- **PDF**: https://arxiv.org/pdf/2611.40705
- **详细分析**: [[20_Research/Papers/具身智能/VLA$^3$_Towards_Native_Spatial_Super-Sensing_in_Vision_Language_Action_Model|VLA$^3$: Towards Native Spatial Super-Sensing in Vision Language Action Model]]
- **作者**: Ziyang Liu, Jamie Tang, Yongyao Jiang, Tian Lan, Hongbin Xu, Yanzhao Yu, Sheng Chen, Peiyu He, Xue Xu, Yuanfei Luo, Xueqian Wang, Yangang Zhang...
- **cs 子类**: cs.AI, cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.8（加权：具身智能 2.1，大模型 0.3，机器人 0.4）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《VLA$^3$: Towards Native Spatial Super-Sensing in Vision Language Action Model》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Built upon remarkable advances in large language models (LLM) and vision-language models (VLM), vision-language-action (VLA) models have emerged as a central research paradigm, inheriting extensive visual-language knowledge to enhance robotic generalization. However, their reliance on pure 2D data inherently constrains spatial reasoning for the 3D physical world, leading to insufficient spatial understanding that hinders dexterous fine-grained manipulation in complex environments. Existing solutions (using raw 3D data, auxiliary geometric models, or text-based 3D reasoning data) remain constrained by data scarcity, architectural and feature misalignment, or limited transfer to real-world interaction. In this work, we present VLA$^3$, a minimally invasive VLA model that achieves native spatial supersensing. Departing from intricate architectural engineering with dedicated designs, we unlock the inherent geometric potential of a standard mixture-of-transformer VLA backbone via lightweight extensions: an understanding expert for unified multimodal perception and geometric reasoning, and an action expert for continuous robot manipulation. The model is jointly optimized under a unified single-stage multi-task paradigm with three complementary objectives: multimodal semantic understanding, metric-space dense geometric reconstruction, and continuous robotic action generation. Comprehensive experiments across three core dimensions validate the effectiveness of VLA$^3$: it obtains competitive dense reconstruction results compared to specialized geometric models, and delivers notable improvements in real-robot manipulation success rates over VLA baselines, while retaining strong general multimodal reasoning capabilities.

</details>

---

### [[20_Research/Papers/具身智能/Toward_Robust,_Contact-aware,_and_Autonomous_Humanoid_Loco-manipulation|Toward Robust, Contact-aware, and Autonomous Humanoid Loco-manipulation]]

![[assets/2611.40646_figure.png|800]]

- **arXiv**: [2611.40646](https://arxiv.org/abs/2611.40646)
- **PDF**: https://arxiv.org/pdf/2611.40646
- **详细分析**: [[20_Research/Papers/具身智能/Toward_Robust,_Contact-aware,_and_Autonomous_Humanoid_Loco-manipulation|Toward Robust, Contact-aware, and Autonomous Humanoid Loco-manipulation]]
- **作者**: Zhaoyuan Gu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 3.3（加权：具身智能 1.8，强化学习 0.2，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Toward Robust, Contact-aware, and Autonomous Humanoid Loco-manipulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid robotics is advancing at an unprecedented pace, raising public expectations that robots may soon operate in human-centered environments and relieve people from dull, dirty, and dangerous tasks. Yet this promise remains limited by a persistent gap between the laboratory demonstrations and the reliability required for real-world deployment. To operate beyond controlled settings, humanoid robots must withstand unexpected disturbances and reason through uncertain contact. These challenges also reveal a central opportunity: robustness to disturbances provides the foundation for deploying humanoid robots at scale, while versatile and autonomous manipulation delivers their practical real-world value. This dissertation advances humanoid robots along these two complementary dimensions: strengthening robust locomotion as a foundation for reliability and enhancing versatile manipulation as a source of practical value. The core strategy of pursuing reliable humanoid autonomy is to unify locomotion and manipulation capabilities, but divide the framework into a planner-controller hierarchy. Guided by this strategy, this dissertation advances humanoid capability along three thrusts: robust locomotion, tactile-based whole-body manipulation, and autonomous loco-manipulation. The first thrust quantifies and enhances locomotion robustness through formal methods. The second thrust extends traditional table-top finger-tip manipulation to force-aware whole-body manipulation through large-area tactile sensing. The third thrust enhances unified loco-manipulation through reinforcement learning fine-tuning. Together, these contributions strengthen locomotion robustness, enable learning of contact-rich manipulation from human demonstrations, and improve autonomous loco-manipulation, advancing humanoid robots that move reliably and interact with the world through rich physical contact.

</details>

---

### [[20_Research/Papers/具身智能/Gravis_Embodied-Native_Pretraining_for_Generalizable_World_Action_Models|Gravis: Embodied-Native Pretraining for Generalizable World Action Models]]

![[assets/2611.40617_figure.png|800]]

- **arXiv**: [2611.40617](https://arxiv.org/abs/2611.40617)
- **PDF**: https://arxiv.org/pdf/2611.40617
- **详细分析**: [[20_Research/Papers/具身智能/Gravis_Embodied-Native_Pretraining_for_Generalizable_World_Action_Models|Gravis: Embodied-Native Pretraining for Generalizable World Action Models]]
- **作者**: Shuhe Huang, Hengkai Tan, Gang Yue, Chendong Xiang, Zeyuan Wang, Xiaolong Liu, Rongxu Cui, Xiao Liu, Jiangfeng Liu, Zihao Sun, Chengwen Zhang, Ruowen Zhao...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《Gravis: Embodied-Native Pretraining for Generalizable World Action Models》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：EBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Building embodied-native foundation models requires learning both physical dynamics and executable behavior. However, general-purpose video pretraining prioritizes content generation over embodied interaction, while heterogeneous embodiments, action spaces, and camera configurations complicate joint embodied learning. To address these challenges, we introduce Gravis, a two-stage embodied-native pretraining framework that learns visual interaction priors from curated real-world videos and grounds them in executable actions through unified learning from aligned heterogeneous embodied experience. First, we train Gravis-Video from scratch on real-world videos curated for physical continuity and enriched with robot manipulation and egocentric human interactions. We then construct Gravis-WAM and align heterogeneous human and robot data through native multi-view modeling, unified action representations, and explicit embodiment conditioning, retaining the spatial and embodiment-specific context needed for embodied understanding and behavior learning. Gravis-Video achieves the highest mean embodiment consistency on our benchmark and outperforms the evaluated open-weight generators in physical and embodiment consistency, supporting the acquisition of strong embodied priors through embodied-native pretraining. Gravis-WAM demonstrates strong simulated control, direct real-world deployment, and effective real-world multi-task adaptation. Together, these results support learning embodied visual priors and aligning heterogeneous experience as complementary foundations for generalizable robot behavior.

</details>

---

### [[20_Research/Papers/强化学习/X-Box_Hierarchical_Cross-Embodiment_Boxing_for_Humanoid_Robots|X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots]]

![[assets/2611.40488_figure.png|800]]

- **arXiv**: [2611.40488](https://arxiv.org/abs/2611.40488)
- **PDF**: https://arxiv.org/pdf/2611.40488
- **详细分析**: [[20_Research/Papers/强化学习/X-Box_Hierarchical_Cross-Embodiment_Boxing_for_Humanoid_Robots|X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots]]
- **作者**: Kaige Liu, Wentao Dong, Kangning Yin, Yiming Sun, Yang Tang, Yang Li, Ming Zhou, Weinan Zhang
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, RL, Security

#### 研究背景与动机

《X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

High-dynamic robot-to-robot interaction, exemplified by boxing, remains a major challenge for fully autonomous humanoid operation. Existing adversarial policies are typically learned via self-play on a single humanoid embodiment. Although this paradigm has made significant progress, extending such capabilities to cross-embodiment scenarios remains an open challenge due to the diverse morphologies and dynamic constraints of different humanoid embodiments. To bridge this gap, we present X-Box, a hierarchical framework that decouples cross-embodiment motion tracking from adversarial strategy learning while sharing a single parameter set across all participating embodiments. The framework features a low-level morphology-aware whole-body tracker that injects skeletal topology via a graph neural network to generalize dynamic skills across diverse humanoid embodiments, and leverages a high-level policy-space response oracle (PSRO) module to learn distinct, transferable counter-strategies. Extensive experiments across four humanoid embodiments show that our method substantially improves cross-embodiment skill transfer and achieves a 97.6\% win rate against the state-of-the-art method. Furthermore, real-world deployments on physical A3 and G1 robots confirm the framework's robustness, achieving stable, zero-fall autonomous combat despite real-world sensing occlusions. Project page: this https URL .

</details>

---

### [[20_Research/Papers/具身智能/RoboMATCH_Monitoring-Augmented_Task_and_Control_Hierarchy_for_Adaptive_Multi-Timescale_Coordination_in_Generalist_Robot_Manipulation|RoboMATCH: Monitoring-Augmented Task and Control Hierarchy for Adaptive Multi-Timescale Coordination in Generalist Robot Manipulation]]

![[assets/2611.40428_figure.png|800]]

- **arXiv**: [2611.40428](https://arxiv.org/abs/2611.40428)
- **PDF**: https://arxiv.org/pdf/2611.40428
- **详细分析**: [[20_Research/Papers/具身智能/RoboMATCH_Monitoring-Augmented_Task_and_Control_Hierarchy_for_Adaptive_Multi-Timescale_Coordination_in_Generalist_Robot_Manipulation|RoboMATCH: Monitoring-Augmented Task and Control Hierarchy for Adaptive Multi-Timescale Coordination in Generalist Robot Manipulation]]
- **作者**: Zihan Yang, Zhangzheng Tu, Weiye Hu, Baijun Chen, Zanxin Chen, Xiangwei Jiang, Xiaokang Yang, Yao Mu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.2，机器人 1.1）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《RoboMATCH: Monitoring-Augmented Task and Control Hierarchy for Adaptive Multi-Timescale Coordination in Generalist Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

While general-purpose large models increasingly demonstrate the ability to directly generate robot actions, their high inference latency creates a fundamental timescale dilemma in continuous physical execution: short execution horizons incur prohibitive decision overhead, whereas fixed long horizons suffer from open-loop blindness during fine-grained contact or unexpected anomalies. To resolve this conflict, we propose MATCH (Monitoring-Augmented Task and Control Hierarchy), a closed-loop multi-timescale framework for direct end-effector control that dynamically adapts high-level decision frequency to low-level physical states. Within MATCH, a single generalist model jointly synthesizes reusable subtask plans, multi-granularity action batches, and executable task-conditioned monitoring criteria. During execution, a lightweight local monitor evaluates physical conditions at control-step resolution, sustaining long-horizon execution in stable free-space phases while triggering immediate mid-batch interruption and feedback-driven replanning upon anomalies or fine-alignment needs. Evaluated across six RoboDojo manipulation tasks, MATCH boosts the average task score from 0.338 to 0.683 while reducing action decision batches by 24.6%, outperforming direct model control even with lower reasoning effort. Ablations confirm that these gains stem from the tight closed-loop coupling of planning, adaptive horizons, and runtime monitoring rather than merely reducing query frequency.

</details>

---

### [[20_Research/Papers/具身智能/PhysiOmniDuplex-Bench_A_Benchmark_for_Embodied_Interactive_Agents_in_Real-World_Physical_Environments|PhysiOmniDuplex-Bench: A Benchmark for Embodied Interactive Agents in Real-World Physical Environments]]

![[assets/2611.40424_figure.png|800]]

- **arXiv**: [2611.40424](https://arxiv.org/abs/2611.40424)
- **PDF**: https://arxiv.org/pdf/2611.40424
- **详细分析**: [[20_Research/Papers/具身智能/PhysiOmniDuplex-Bench_A_Benchmark_for_Embodied_Interactive_Agents_in_Real-World_Physical_Environments|PhysiOmniDuplex-Bench: A Benchmark for Embodied Interactive Agents in Real-World Physical Environments]]
- **作者**: Kang Feng, Yi Wang, Jian Wang, Lin Shen, Dong Liu, Weijie Wang, Mingcai Yuan, Chang Xu, Shaobo Wang, Huijun Zhang, Shaolei Yang, Xiaoye Qu...
- **cs 子类**: cs.AI, cs.HC
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.2，大模型 0.6，机器人 0.2）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《PhysiOmniDuplex-Bench: A Benchmark for Embodied Interactive Agents in Real-World Physical Environments》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DuplexAct-Bench, DuplexWorld, Full-Duplex-Bench, HumDial-FDBench, MMBench, Omni-DuplexEval。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

As embodied agents take on customer-facing roles in retail, food service, and reception, evaluating how reliably they interact in shared physical environments becomes a practical requirement for real-world applications. The evidence needed to interpret a request is distributed across people, speech, objects, and actions, and changes as the interaction unfolds. The agent's own actions shape how people respond, while local rules and social boundaries constrain how it can achieve a goal. Evaluating these systems therefore requires evidence about both how an interaction unfolds and what it accomplishes. We introduce PhysiOmniDuplex-Bench, a benchmark built around interaction challenges observed in current applications or anticipated in future service scenarios, organized into four task categories: omnimodal perception, proactive service, full-duplex interaction, and task-oriented interaction. The final evaluation dataset comprises 1,507 interaction sessions, drawn from robot sessions collected with full participant consent, de-identified robot deployment recordings, recordings derived from a public dataset, actor-enacted recordings based on actual user requests, and model-generated audiovisual material. We compare five real-time multimodal services using controlled audiovisual replay and task-specific protocols, scoring their observable responses. A responsive closed-loop protocol is also specified for settings in which people and task state change after the system acts. Scoring additionally assesses whether an agent can adapt the requested means and still achieve a permissible goal under contextual constraints. The evaluation reveals complementary strengths in perception, turn timing, and task follow-through, but across the evaluated capabilities, no tested configuration performed consistently well throughout complex service interactions.

</details>

---

### [[20_Research/Papers/具身智能/Eq.Bot_Model-Agnostic_Canonicalization_for_Equivariant_Robotic_Manipulation|Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation]]

![[assets/2611.40348_figure.png|800]]

- **arXiv**: [2611.40348](https://arxiv.org/abs/2611.40348)
- **PDF**: https://arxiv.org/pdf/2611.40348
- **详细分析**: [[20_Research/Papers/具身智能/Eq.Bot_Model-Agnostic_Canonicalization_for_Equivariant_Robotic_Manipulation|Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation]]
- **作者**: Jian Deng, Yuandong Wang, Yangfu Zhu, Tao Feng, Tianyu Wo, Zhenzhou Shao
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.2（加权：具身智能 2.1，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DirNet, EquiVLA, GS-VLA, OpenVLA, OptNet, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic manipulation is shifting from task-specific learning towards general-purpose vision-language-action (VLA) models. Despite their strong semantic generalization, these models remain sensitive to geometric transformations such as rotations. Existing approaches introduce equivariance through specialized architectures or symmetrization, often requiring network modifications or repeated policy evaluations. Meanwhile, heterogeneous action representations across VLA architectures further complicate maintaining geometric consistency. Inspired by human spatial reasoning, we propose EqBot, a model-agnostic canonicalization framework grounded in group equivariance for geometrically consistent robotic manipulation. EqBot aligns observations to a learned canonical frame, evaluates the base policy once, and recovers actions in the original coordinates through representation-specific mappings, preserving the policy's internal architecture. Experiments across four simulation benchmarks and three real-world tasks demonstrate improved manipulation performance across CNN- and Transformer-based policies of different scales while introducing modest inference overhead. The project website is available at: this https URL .

</details>

---

### [[20_Research/Papers/强化学习/Holosoma-Tracker_Open,_Reproducible,_and_Deployable_Humanoid_Whole-body_Tracking|Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking]]

![[assets/2611.40248_figure.png|800]]

- **arXiv**: [2611.40248](https://arxiv.org/abs/2611.40248)
- **PDF**: https://arxiv.org/pdf/2611.40248
- **详细分析**: [[20_Research/Papers/强化学习/Holosoma-Tracker_Open,_Reproducible,_and_Deployable_Humanoid_Whole-body_Tracking|Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking]]
- **作者**: Jinkun Cao, Shibo Zhao, Adam Setapen, Guanya Shi, Karen Liu, Pieter Abbeel, Rocky Duan, Carmelo Sferrazza
- **cs 子类**: cs.AI, cs.GR, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：HumanoidBench, IsaacSim, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Whole-body motion trackers turn human motion into commands for humanoid robots, and have become a core tool for teleoperation and data collection. In this work, we present Holosoma-Tracker, an open, reproducible, and deployable whole-body tracker for the Unitree G1. Holosoma-Tracker is open, as it is trained exclusively on public motion data, about 850 hours from five datasets, and the tracker is released with its code, checkpoints, and evaluation protocol. It is reproducible, as a single fixed protocol evaluates our trackers and nine released baselines under the same conditions. It is deployable, as we evaluate it on the real robot, both under motion capture and in a teleoperation study across operators and tasks. Its local version, Holosoma-Local, supports high-throughput teleoperation with a high success rate on the tasks that we test. Its global version, Holosoma-Global, additionally observes the world pose of the robot, and, on hardware, reduces the root drift of the local trackers about tenfold with motion capture and fivefold with lidar-inertial odometry. Finally, the recipe is general, as it trains a tracker not only with PPO, but also with the off-policy FastSAC and with the world-model-based SuperMimic.

</details>

---

### [[20_Research/Papers/具身智能/Self-Improving_Embodied_Agents_Making_the_Leap_from_Virtual_to_Real_Worlds|Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds]]

![[assets/2611.39809_figure.png|800]]

- **arXiv**: [2611.39809](https://arxiv.org/abs/2611.39809)
- **PDF**: https://arxiv.org/pdf/2611.39809
- **详细分析**: [[20_Research/Papers/具身智能/Self-Improving_Embodied_Agents_Making_the_Leap_from_Virtual_to_Real_Worlds|Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds]]
- **作者**: Chang Dong, Jiatong Xia, Wenxuan Song, Lishan Yang, Jiajun Liu, King Hang Wong, Fuhao Li, Yikai Qin, Wenze Wang, Mingjian Liang, Junlin Hao, Yue Chen...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.5（加权：具身智能 1.5，大模型 0.5，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Ctrl-World, EmbodiedBench, GenSim, IRASim, Real-World, Real2Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied intelligence has long posed a formidable challenge and has often been regarded as distinct from the intelligence exhibited by language models. Yet frontier models' growing competence as virtual agents and their emerging ability to interact with physical environments suggest a closer connection between these forms of intelligence. We introduce Embodied Virtual-to-Real Agents (EVA), a conceptual framework for a progressive transition from virtual agency to physical intelligence. Environments and embodied agents are the basic elements of EVA, and recursive self-improvement is the route by which it would be realised: an embodied agent first improves through repeated interaction in an initial environment; the environment is then made more complex and closer to reality, and the agent continues to improve within it. This cycle repeats until the agent is capable enough to enter the real world, where the same process continues. As EVA is an early-stage concept, we gather recent research across language models, agents, and robotics into possible technical solutions for each step of this pathway, examining which components and connections existing approaches establish and which remain unsolved. The survey outlines a potential pathway toward general-purpose physical intelligence and identifies open challenges in sustaining self-improvement across simulated and real environments.

</details>

---

### [[20_Research/Papers/具身智能/Where_to_Look_and_at_What_Precision_Action-Conditioned_Visual_Allocation_for_Robot_Manipulation|Where to Look and at What Precision: Action-Conditioned Visual Allocation for Robot Manipulation]]

![[assets/2611.39803_figure.png|800]]

- **arXiv**: [2611.39803](https://arxiv.org/abs/2611.39803)
- **PDF**: https://arxiv.org/pdf/2611.39803
- **详细分析**: [[20_Research/Papers/具身智能/Where_to_Look_and_at_What_Precision_Action-Conditioned_Visual_Allocation_for_Robot_Manipulation|Where to Look and at What Precision: Action-Conditioned Visual Allocation for Robot Manipulation]]
- **作者**: Zhenglong Qian, Zixi Jia, Tianyi Zhang
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.2，机器人 0.9）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《Where to Look and at What Precision: Action-Conditioned Visual Allocation for Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AVA-VLA, ActiveVLA, AtVLA, Compressor-VLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Identifying a task-relevant region does not determine the visual precision or additional capacity it requires. We recast the global resolution trade-off as local visual configuration beyond a fixed base observation. With the same local input size, denser sampling preserves finer details but reduces spatial coverage. Maintaining coverage requires more observations. We hold the Base policy and candidate precision levels fixed to examine how visual supplementation and additional capacity affect control. Among the tested configurations, control gains do not increase monotonically with the number of observations, and the preferred capacity varies across tasks. Supplementary value must be evaluated through action outcomes, but encoding all candidates before selection incurs the full processing cost. The number of candidates varies across precision levels, yet all candidates must be compared under a shared budget. We propose action-visual precision matching, which uses the base policy's action and visual context to score candidates before additional encoding. We train this allocation by comparing action errors between supplementary sets. After cardinality correction, location-precision candidates compete in a global Top-K. Only selected local observations are encoded, and Base-aligned visual residuals correct the actions. We combine action predictions from different prefixes of the same ranking through learned multi-capacity fusion, and evaluate the complete system against Base policies with different input resolutions and training budgets on LIBERO and RLBench10.

</details>

---

### [[20_Research/Papers/强化学习/$_nabla$PO_Ultra-Efficient_Policy_Optimization_Through_Environment_Gradients|$\nabla$PO: Ultra-Efficient Policy Optimization Through Environment Gradients]]

![[assets/2611.39503_figure.jpg|800]]

- **arXiv**: [2611.39503](https://arxiv.org/abs/2611.39503)
- **PDF**: https://arxiv.org/pdf/2611.39503
- **详细分析**: [[20_Research/Papers/强化学习/$_nabla$PO_Ultra-Efficient_Policy_Optimization_Through_Environment_Gradients|$\nabla$PO: Ultra-Efficient Policy Optimization Through Environment Gradients]]
- **作者**: Weyl Lu, Gao Zhu, Weijie Lai, Zaishuo Xia, Yubei Chen
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 机器人, 具身智能
- **相关性评分**: 2.3（加权：具身智能 0.6，强化学习 1，机器人 0.7）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《$\nabla$PO: Ultra-Efficient Policy Optimization Through Environment Gradients》归入 强化学习、机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MoSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Zeroth-order reinforcement learning methods such as PPO treat the simulator as a black box and require hours to days of compute for whole-body robot control, while existing first-order methods fail on contact-rich dynamics due to exploding gradients and slow differentiable simulators. We introduce NablaPO ($\nabla$PO), a first-order policy optimization framework built on three pillars: per-sample gradient clipping relative to the batch median, multi-step action-target regression that forms an automatic action-space trust region, and ultrafast exact adjoints in NablaEngine, our GPU physics engine that computes exact MuJoCo contact adjoints 8-12x faster and forward dynamics 5x faster than MuJoCo Warp on current GPUs. Training a single policy across all 40 LAFAN1 humanoid motion clips on one GPU, NablaPO matches the plateau return of a 6-hour PPO run in 1.5 minutes (200x faster), SuperMimic's reported 3-hour score in 5.3 minutes (34x faster), and InstantTrack's 2.6-hour plateau in 17 minutes (9x faster), while achieving a higher asymptotic return (0.929 vs. 0.890) with zero falls and 2.1-7.6x lower root drift over 200 s horizons; the tracker deploys directly from simulation to a physical Unitree G1 without real-world fine-tuning. Across 16 DeepMind Control and Brax benchmarks, NablaPO reaches 80% of peak return faster than PPO on 14 of 16 tasks, achieves the highest final return on 13 of 16, and exceeds the final return of prior first-order methods on every task they were run on (SHAC: 16, AHAC: 15). The same learner acquires humanoid velocity tracking in 3 minutes, 2 kg box lifting in 10 minutes, joint joystick-and-motion control in 11 minutes, and 10-terrain traversal in 20 minutes. By collapsing multi-hour training into minutes on a single GPU, NablaPO removes the compute bottleneck in whole-body robot learning and makes systematic scaling studies practical.

</details>

---

### [[20_Research/Papers/具身智能/GenVLA_Execution-Conditioned_Parameter_Generation_for_Vision-Language-Action_Policies|GenVLA: Execution-Conditioned Parameter Generation for Vision-Language-Action Policies]]

![[assets/2611.39395_figure.png|800]]

- **arXiv**: [2611.39395](https://arxiv.org/abs/2611.39395)
- **PDF**: https://arxiv.org/pdf/2611.39395
- **详细分析**: [[20_Research/Papers/具身智能/GenVLA_Execution-Conditioned_Parameter_Generation_for_Vision-Language-Action_Policies|GenVLA: Execution-Conditioned Parameter Generation for Vision-Language-Action Policies]]
- **作者**: Zhaofeng Hu, Leyao Wang, Minghui Wu, Tianyu Fu, Chenxu Zhao, Qinbo Zhang, Haoyu Chen, Kai Wang, Sifan Zhou, Xiaobo Wang, Ci-Jyun Liang, Shuo Wang
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 2.4，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《GenVLA: Execution-Conditioned Parameter Generation for Vision-Language-Action Policies》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：BehaviorVLA, GenVLA, Hyper-GoalNet, HyperVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Pretrained Vision-Language-Action (VLA) models provide a powerful foundation for robot manipulation, yet adapting them to heterogeneous control demands remains challenging. Such heterogeneity arises not only across tasks but also within individual executions, where manipulation transitions through approach, grasping, transport, and placement, each requiring distinct control behaviors. Conventional low-rank adaptation (LoRA) relies on static parameter updates, while temporally adaptive variants remain constrained by predefined conditioning structures. We introduce GenVLA, an execution-conditioned parameter generation framework that dynamically synthesizes low-rank updates for a VLA's vision-language backbone and action expert from current visual-language features and short-term execution history. By generating distinct updates throughout closed-loop execution, GenVLA constructs an expressive parameter family from individually low-rank adaptations. Importantly, these generated updates exhibit structured variations associated with evolving manipulation stages, without requiring explicit phase supervision or online optimization. Experiments on LIBERO, RoboTwin 2.0, and real-world manipulation demonstrate strong performance, achieving 93.0% average success rate on LIBERO with rank-4 updates. Further ablations and parameter-space analyses validate the benefits of dynamic generation and reveal execution-dependent adaptation patterns. Code will be available soon.

</details>

---

### [[20_Research/Papers/具身智能/Lifted_Bellman_Linear_Programming_over_Action_Chunks_for_Steering_VLA_Policies|Lifted Bellman Linear Programming over Action Chunks for Steering VLA Policies]]

![[assets/2611.39337_figure.png|800]]

- **arXiv**: [2611.39337](https://arxiv.org/abs/2611.39337)
- **PDF**: https://arxiv.org/pdf/2611.39337
- **详细分析**: [[20_Research/Papers/具身智能/Lifted_Bellman_Linear_Programming_over_Action_Chunks_for_Steering_VLA_Policies|Lifted Bellman Linear Programming over Action Chunks for Steering VLA Policies]]
- **作者**: Jongchan Park
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 世界模型
- **相关性评分**: 2.02（加权：具身智能 1.5，强化学习 0.36，世界模型 0.16）
- **关联关键词**: Multimodal, RL, Systems

#### 研究背景与动机

《Lifted Bellman Linear Programming over Action Chunks for Steering VLA Policies》归入 具身智能、强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：PA-RL, SimpleVLA-RL, VLA-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models are trained by imitation learning, so they are limited by the quality of their demonstrations and cannot use the experience that they gather after deployment. A critic learned from this experience can score the action chunks that a frozen VLA samples at test time, but existing critics are trained by temporal-difference (TD) learning and rely on target networks and ensembles to keep it stable. We instead obtain the critic from a linear program. We formulate the Lifted Bellman Linear Program (LBLP) on the macro MDP whose actions are $h$-step action chunks, prove that its unique solution is the optimal $Q$ and $V$ over the chunks in the data, and solve it with the method of multipliers (CAL-LBLP): a single $Q$ and $V$ on one vision-language backbone, with no target network, no $Q$ ensemble, and no call to any policy during training. Since a critic tends to overestimate chunks that it did not see in training, we use fence selection, which removes the candidates above the upper Tukey fence of their values before taking the maximum. On the 18 Atomic-Seen tasks of RoboCasa365, one critic trained on $\pi_{0.5}$ rollouts raises the success rate of $\pi_{0.5}$ from 49.7% to 59.2%, against 50.8% for the TD critic DEAS with the same architecture, data, and selection. Because the critic is not tied to a policy, it also scores the pooled chunks of $\pi_{0.5}$ and GR00T N1.5, a policy ensemble with a single $Q$, which reaches 75.8%, against 71.1% for the better policy alone.

</details>

---

### [[20_Research/Papers/具身智能/STRING_A_Schema-Thinking_Robot_Agent_That_Learns_from_Embodied_Experience_in_a_Multiphysics_World|STRING: A Schema-Thinking Robot Agent That Learns from Embodied Experience in a Multiphysics World]]

![[assets/2611.39251_figure.png|800]]

- **arXiv**: [2611.39251](https://arxiv.org/abs/2611.39251)
- **PDF**: https://arxiv.org/pdf/2611.39251
- **详细分析**: [[20_Research/Papers/具身智能/STRING_A_Schema-Thinking_Robot_Agent_That_Learns_from_Embodied_Experience_in_a_Multiphysics_World|STRING: A Schema-Thinking Robot Agent That Learns from Embodied Experience in a Multiphysics World]]
- **作者**: Zhi Cao, Zesen Zhao, Zixuan Lu, Yining Hong, Peihao Li, Yin Yang, Zhuoqing Mao, Chenfanfu Jiang, Li Fei-Fei, Jiajun Wu, Huang Huang
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.4（加权：具身智能 1.8，大模型 0.5，机器人 1.1）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《STRING: A Schema-Thinking Robot Agent That Learns from Embodied Experience in a Multiphysics World》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Dexterous robots usually learn deformable, contact-rich tasks from teleoperated demonstrations, and the resulting policy works only where the data reached. Robot agents built on large language models need no such data, but they accumulate skills that overfit to the task they were found on. We argue that an agent is all you need for dexterous manipulation if it learns as people do, by abstracting physical schemas from embodied experience instead of collecting skills. We present STRING, a system in which a schema-based robot agent gains this experience in STRING World, a multiphysics engine we built from scratch. STRING World gives each class of material its own solver, from elastic solids and thin shells to fracturing, granular and liquid matter, strings with audio, and air, and simulates them together with the robot in one scene, covering more kinds of matter than simulators such as MuJoCo and Isaac Sim. It returns the physical quantities it computes, such as contact reactions and solver state, to the agent as observables. From one human demonstration, the agent rehearses the task in STRING World and abstracts physical schemas, whose roles, relations, phases and force ranges are predicates over the observables. The schemas and their subgoals carry from simulation to reality, where the robot reproduces the task from a real-time 3D reconstruction of the scene, with no teleoperation data or policy network. On a bimanual dexterous robot, STRING reaches 50.0% average success over ten tasks, from knotting a rope to flying a paper plane with a hair dryer, against 2.5% for the best general-purpose agent given the same demonstration and STRING World. On the four hardest tasks it reaches 43.8%, against 27.5% for the best fine-tuned policy.

</details>

---

### [[20_Research/Papers/大模型/Grounded_Deliberations_Help_Multi-Robot_Teams_Collaborate_on_High-Stakes_Tasks|Grounded Deliberations Help Multi-Robot Teams Collaborate on High-Stakes Tasks]]

![[assets/2611.39127_figure.png|800]]

- **arXiv**: [2611.39127](https://arxiv.org/abs/2611.39127)
- **PDF**: https://arxiv.org/pdf/2611.39127
- **详细分析**: [[20_Research/Papers/大模型/Grounded_Deliberations_Help_Multi-Robot_Teams_Collaborate_on_High-Stakes_Tasks|Grounded Deliberations Help Multi-Robot Teams Collaborate on High-Stakes Tasks]]
- **作者**: Mohammadreza Teymoorianfard, Saaduddin Mahmud, Jean-Philippe Monteuuis, Jonathan Petit, Shlomo Zilberstein, Amir Houmansadr, Eugene Bagdasarian
- **cs 子类**: cs.AI, cs.CL, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.05（加权：具身智能 0.3，大模型 0.45，机器人 1.3）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Grounded Deliberations Help Multi-Robot Teams Collaborate on High-Stakes Tasks》归入 机器人、大模型、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：HiddenBench, IS-Bench, SafeAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humans have developed communication skills to disambiguate and coordinate during high-stakes collaborative tasks. Whether teams of robotic systems can do the same remains unclear, especially when no single robot has full access to the information necessary to make the correct decision. With recent developments in Vision-Language Model (VLM)-powered generalist robotic systems, such scenarios are becoming prevalent and have raised serious safety concerns. First, we introduce a benchmark across four environments modeled as Dec-POMDPs with communication, in which a team of robots having access to separate pieces of key evidence must jointly decide whether to proceed with an action. We find that VLMs from diverse model families struggle under unstructured communication, and in some cases team accuracy drops to near chance. While large frontier models are able to solve simpler cases, they still struggle with more complex environments while bringing higher costs and latency. Second, we introduce HUDDLE, a structured deliberation protocol where robots share their local context, ground visual claims in their observations, and assess the collected information before voting. HUDDLE substantially improves decision accuracy by up to 42 percentage points. Lastly, we discuss next steps to address communication as a key bottleneck in multi-robot decision-making and inform safe and collaborative systems.

</details>

---

### [[20_Research/Papers/强化学习/Closed-form_Action_Projection_for_Constrained_World_Model_Planning_in_Robotics|Closed-form Action Projection for Constrained World Model Planning in Robotics]]

![[assets/2611.38921_figure.png|800]]

- **arXiv**: [2611.38921](https://arxiv.org/abs/2611.38921)
- **PDF**: https://arxiv.org/pdf/2611.38921
- **详细分析**: [[20_Research/Papers/强化学习/Closed-form_Action_Projection_for_Constrained_World_Model_Planning_in_Robotics|Closed-form Action Projection for Constrained World Model Planning in Robotics]]
- **作者**: Hasan Taha Bagci, Jieyi Bi, Fatma Elif Yalcindag, Xiang Zhou, Emre Koyuncu, Zhiguang Cao
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 强化学习, 具身智能
- **相关性评分**: 2.52（加权：具身智能 0.3，强化学习 0.36，世界模型 0.96，机器人 0.9）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Closed-form Action Projection for Constrained World Model Planning in Robotics》归入 世界模型、机器人、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：SHaRe-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Physical control systems face hard constraints at every manipulation step, such as strict bounds on contact force and velocity. However, existing reward-driven reinforcement learning struggles to enforce these limits. This challenge is compounded in practice because constraint satisfaction depends not only on the high-level predicted action, but also on the low-level controller's live state during execution. To bridge this gap, we introduce CAP (Closed-form Action Projection), a modular layer that imposes hard, state-dependent action constraints on learned policies and world-model planners. At each control step, CAP derives an admissible action set in closed form from the live controller state and projects the proposed action onto it without any online optimization or a learned constraint model, provably guaranteeing constraint satisfaction. To resolve the geometric ambiguity inherent in pure proprioception, we integrate a world model that processes environmental observations, such as wrist depth, during impedance control. Evaluations on three representative contact-rich manufacturing tasks, peg insertion, gear meshing and nut threading, demonstrate that CAP strictly prevents force limit violations at every step while maintaining high task success rates, achieving significant improvement against the state-of-the-art neural baselines.

</details>

---

### [[20_Research/Papers/具身智能/Robo3D-VLM_Grounding_Embodied_Reasoning_in_3D_for_Robotic_Manipulation|Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation]]

![[assets/2611.38702_figure.png|800]]

- **arXiv**: [2611.38702](https://arxiv.org/abs/2611.38702)
- **PDF**: https://arxiv.org/pdf/2611.38702
- **详细分析**: [[20_Research/Papers/具身智能/Robo3D-VLM_Grounding_Embodied_Reasoning_in_3D_for_Robotic_Manipulation|Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation]]
- **作者**: Mingchao Qi, Zihao Liu, Yuanjin Li, Jie Li, Yuebo Meng, Xing Liu, Zhengxiong Liu, Panfeng Huang
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 4.4（加权：具身智能 2.7，大模型 0.4，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Robo3D-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalizable robotic manipulation requires embodied reasoning: understanding the scene, identifying what to manipulate, where to make contact, where to place it, and how it should move. However, existing vision-language models (VLMs) either reason in the image plane or address only isolated 3D capabilities, leaving a pixel-to-space gap between reasoning and physical execution. We propose Robo3D-VLM, a 7B VLM that grounds the full chain of embodied reasoning in 3D. It perceives metric geometry by fusing pixel-aligned point maps into its visual tokens and expresses every step as 3D points. Robo3D-VLM first acquires 3D spatial understanding via supervised fine-tuning (SFT), then extends it to the full chain via reinforcement fine-tuning (RFT) with rewards computed in 3D. To support training and evaluation, we construct Robo3D-3M, a large-scale dataset for 3D embodied reasoning, and Robo3D-Bench, a benchmark verifying it directly in 3D. Robo3D-VLM achieves the best overall performance across six spatial reasoning benchmarks and on Robo3D-Bench, and reaches 88.4% and 78.2% success rates on SimplerEnv WidowX and Google Robot and 88.0% across five real-world Franka tasks without any robot-specific action training, a 38.0-point improvement over the strongest baseline. It further handles long-horizon and contact-rich tasks with high-level planners and low-level controllers.

</details>

---

### [[20_Research/Papers/具身智能/Success_Rates_Are_Not_Model_Properties_Controlled_Diagnostics_for_VLA_Evaluation|Success Rates Are Not Model Properties: Controlled Diagnostics for VLA Evaluation]]

![[assets/2611.38676_figure.png|800]]

- **arXiv**: [2611.38676](https://arxiv.org/abs/2611.38676)
- **PDF**: https://arxiv.org/pdf/2611.38676
- **详细分析**: [[20_Research/Papers/具身智能/Success_Rates_Are_Not_Model_Properties_Controlled_Diagnostics_for_VLA_Evaluation|Success Rates Are Not Model Properties: Controlled Diagnostics for VLA Evaluation]]
- **作者**: Kohsuke Ide, Hiroki Nishizawa, Ryousuke Yamada, Yue Qiu, Yoshihiro Fukuhara, Hirokatsu Kataoka, Yutaka Satoh
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO, cs.SE
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, Systems

#### 研究背景与动机

《Success Rates Are Not Model Properties: Controlled Diagnostics for VLA Evaluation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：SmolVLA, X-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Success rates on standard manipulation benchmarks are the primary evidence for comparing vision-language-action (VLA) models. But a success rate is not a model property: it is measured under conditions fixed by the benchmark or by the configuration distributed with the model. We show that three of these conditions, changed with the model fixed, move success by amounts that are large for some models and small for others. The three are (1) which initial states are tested, (2) what instruction the model receives, and (3) how many predicted actions it executes between observations (the execution horizon). (1) For initial states, X-VLA and $\pi_{0.5}$ both succeed on about 98% of LIBERO-Object's standard initial states at the same execution horizon, but on 22.1% and 89.5% of placements outside these states on which a separate VLA model succeeds at a high rate. After task-specific fine-tuning of $\pi_{0.5}$, success on the same placements falls by more than the standard score changes, for every recipe we tested. (2) For the instruction, removing the parameters that LIBERO-Plus appends to most instructions raises the success of the two SmolVLA models by up to 51.7 percentage points and changes that of the other eight models by at most 8.2 points. For these two models, the delivered text, not just the scene, drives success. (3) For execution, a horizon of ten instead of each model's default raises the standard score of five of the six models on LIBERO, while in SimplerEnv each tested configuration performs worst at its shortest horizon. Because models respond differently, these conditions move the margins between models and sometimes reverse which model scores higher, so a comparison made under one setting does not necessarily hold under another. We give an evaluation procedure that reports each model's response to these conditions and states when a comparison holds.

</details>

---

### [[20_Research/Papers/具身智能/ReflexMem_Fast,_Verified_Memory_for_Agentic_Vision-Language-Action_Policies|ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies]]

![[assets/2611.38435_figure.png|800]]

- **arXiv**: [2611.38435](https://arxiv.org/abs/2611.38435)
- **PDF**: https://arxiv.org/pdf/2611.38435
- **详细分析**: [[20_Research/Papers/具身智能/ReflexMem_Fast,_Verified_Memory_for_Agentic_Vision-Language-Action_Policies|ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies]]
- **作者**: Jike Zhong, Yuxiang Lai, Ke Wang, Ming Li, Qianzhong Chen, Xi Xiao, Ethan Y. Don, Arpita Chowdhury, Shao-Yuan Lo, Konstantinos Psounis, Zheda Mai
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 1.8，大模型 0.4，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：RMBench, ResNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies act on the current observation, yet many manipulation tasks hinge on facts that are no longer visible: how many times a lamp blinked, which bin holds an object, whether the last placement succeeded. Existing memory-augmented VLAs either compress visual history into tokens that the policy must learn to decode, or let a vision-language model (VLM) write the memory once per decision, which can miss brief events between calls and may record what was commanded rather than what happened. Our key insight is that writing a memory and reading it have different requirements: writing must be fast and verified, while reading needs reasoning only when the memory changes. To this end, we propose ReflexMem, a memory layer for agentic VLA systems, in which a language-level planner steers a VLA policy. Lightweight perception programs process the observation stream on a CPU and detect candidate events; a verifier confirms events caused by the robot before they are written to an explicit, human-readable task state; and a subgoal writer is invoked when this state changes rather than at every decision, passing a short instruction for the next step to a VLA policy whose architecture is unchanged. With $\pi_{0.5}$ as the policy, ReflexMem completes 60 of 60 trials on two real-robot tasks, twice the strongest baseline on bean scooping, and achieves 92.9% on RoboMME with agent-written motion routines, within about three points of ground-truth memory, and 88.0% on the single-fact tasks of RMBench. The write path costs as little as 0.16 ms per camera frame, orders of magnitude below a VLM call.

</details>

---

### [[20_Research/Papers/具身智能/SafeCasa_A_Benchmark_Dataset_for_Physical_Safety_in_Household_Robotic_Manipulation|SafeCasa: A Benchmark Dataset for Physical Safety in Household Robotic Manipulation]]

![[assets/2611.38430_figure.png|800]]

- **arXiv**: [2611.38430](https://arxiv.org/abs/2611.38430)
- **PDF**: https://arxiv.org/pdf/2611.38430
- **详细分析**: [[20_Research/Papers/具身智能/SafeCasa_A_Benchmark_Dataset_for_Physical_Safety_in_Household_Robotic_Manipulation|SafeCasa: A Benchmark Dataset for Physical Safety in Household Robotic Manipulation]]
- **作者**: Yunsu Kim, Harim Lee, Sehoon Park, Doyoung Kim, Alexander W. Olson, Tanmana Sadhu, Ali Pesaranghader
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《SafeCasa: A Benchmark Dataset for Physical Safety in Household Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot manipulation policies are commonly evaluated by task success, yet successful task completion does not necessarily imply safe execution. A robot may complete the assigned task while still exhibiting physically unsafe behaviors, such as drops or unintended collisions. To address this gap, we introduce SafeCasa, a benchmark dataset for visual safety reasoning in household robot manipulation. SafeCasa explicitly disentangles task outcomes from physical safety through four trajectory categories: safe-success, safe-failure, unsafe-success, and unsafe-failure. The dataset covers drop- and collision-related hazards and provides fine-grained annotations. Using SafeCasa, we evaluate pretrained vision-language models and fine-tune them to predict safety outcomes and localize unsafe onset events from multi-view trajectory observations. Experiments show that fine-tuning with SafeCasa improves unsafe behavior detection and onset localization compared with zero-shot inference. However, the remaining gap on the Policy-Rollout test set shows that physical safety reasoning remains challenging, positioning SafeCasa as a useful benchmark for evaluating safety-aware embodied foundation models.

</details>

---

### [[20_Research/Papers/大模型/Robot_Operator_Social_Robot_Based_on_Large_Language_Model_and_Machine_Learning_for_Real-time_Phone_Fraud_Prevention|Robot Operator: Social Robot Based on Large Language Model and Machine Learning for Real-time Phone Fraud Prevention]]

![[assets/2611.37973_first_page.png|800]]

- **arXiv**: [2611.37973](https://arxiv.org/abs/2611.37973)
- **PDF**: https://arxiv.org/pdf/2611.37973
- **详细分析**: [[20_Research/Papers/大模型/Robot_Operator_Social_Robot_Based_on_Large_Language_Model_and_Machine_Learning_for_Real-time_Phone_Fraud_Prevention|Robot Operator: Social Robot Based on Large Language Model and Machine Learning for Real-time Phone Fraud Prevention]]
- **作者**: Chen-jun Liu, Bo-wei Hsu, Yi-cheng Liu, Guan-ru Lai, An-Te Tsai, Lyn Chao-ling Chen
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.8（加权：具身智能 0.6，大模型 0.9，机器人 1.3）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Robot Operator: Social Robot Based on Large Language Model and Machine Learning for Real-time Phone Fraud Prevention》归入 机器人、大模型、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In the work, the real-time fraud prevention was considered in the study, and the humanoid robot acts as an operator to answer the VoIP phone call in home scenario. In the training phase, the K-Means machine learning method was adopted to classify 1 safe stage and 3 fraud stages of phone fraud using the real dataset. GPT-4o large language model was adopted for the phone agent, and a web server was built to transfer the VoIP data between the phone agent and the social robot. Once a VoIP phone call is coming, the phone agent answers the phone call automatically, and guide the caller to clam the calling purpose. In the time period of Speech-to-Text conversion, the phone agent triggers a voice message via the robot when the semantic analysis results match the fraud stages; otherwise, the phone agent send a safe message showing on the screen of the robot to notify the users a safe phone call in real-time. The contribution of the work that integrates the artificial intelligence technologies and the socially assistive robot for real-time phone fraud prevention, and the robust of the system that can be applied in real scenario.

</details>

---
