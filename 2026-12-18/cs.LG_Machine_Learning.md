# cs.LG | Machine Learning | 2026-12-18

#arxiv #ComputerScience

**论文数**: 12

### [[20_Research/Papers/强化学习/MA-BPTT_Scaling_Multi-Agent_Reinforcement_Learning_with_Differentiable_World_Models|MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models]]

![[assets/2612.29267_figure.png|800]]

- **arXiv**: [2612.29267](https://arxiv.org/abs/2612.29267)
- **PDF**: https://arxiv.org/pdf/2612.29267
- **详细分析**: [[20_Research/Papers/强化学习/MA-BPTT_Scaling_Multi-Agent_Reinforcement_Learning_with_Differentiable_World_Models|MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models]]
- **作者**: Chuye Hong, Qiayuan Liao, Koushil Sreenath
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 具身智能, 大模型, 机器人
- **相关性评分**: 4.12（加权：具身智能 0.6，大模型 0.5，强化学习 1.36，世界模型 1.16，机器人 0.5）
- **关联关键词**: Agent, RL, WorldModel

#### 研究背景与动机

《MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models》归入 强化学习、世界模型、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation costly. Simulation slows down with more agents and with contact between them. Moreover, under team reward, each agent's gradient estimate drowns in its teammates' exploration noise. We present MA-BPTT, which learns a differentiable world model of one agent and composes copies of it into a model of the team. MA-BPTT then trains the team's policies by backpropagation through time (BPTT) through the model's autoregressive rollouts instead of through simulation. Imagination supplies data faster than simulation, and differentiation assigns credit: each agent receives the gradient of the team return with respect to its own action, free of its teammates' exploration noise at any team size. We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions through one narrow opening, in full-body contact; in Football, 13 defenders with separate policies divide the work by position without being told any roles. With the same team reward and less training time, MA-BPTT outperforms MAPPO on all three tasks: 93% vs. 1% of the text covered in Formation, 73% vs. 0% of test worlds with all 60 through within 45 s in Counterflow, and 2.68 vs. 8.19 m conceded per play in Football. In all three tasks, cooperation emerges from the team reward alone, suggesting that differentiable world models offer a new route to emergent cooperation in MARL.

</details>

---

### [[20_Research/Papers/具身智能/DirectAct_Action_Experts_Can_Just_Predict_the_Action_Chunk_without_Denoising|DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising]]

![[assets/2612.29037_figure.png|800]]

- **arXiv**: [2612.29037](https://arxiv.org/abs/2612.29037)
- **PDF**: https://arxiv.org/pdf/2612.29037
- **详细分析**: [[20_Research/Papers/具身智能/DirectAct_Action_Experts_Can_Just_Predict_the_Action_Chunk_without_Denoising|DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising]]
- **作者**: Yuanhao Guo, Junhao Tan, Hejun Zhang, Boxuan Dong, Bin Xiao, Junyi Hu, Zhenxiong Tan, Weihao Yu
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.4（加权：具身智能 0.9，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising》归入 具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Flow-matching action experts in world action models (WAMs) and vision-language-action models (VLAs) typically generate action chunks through iterative denoising. Can direct prediction reduce computation while preserving control performance? We introduce DirectAct, a deterministic approach that preserves the architecture of both the conditioning backbone and the action expert. We set the projected action content embeddings to zero and directly supervise the full action chunk using robot demonstrations. DirectAct requires a single forward pass, with no noise sampling, velocity integration, or teacher distillation. We compare action generation methods in two Mixture-of-Transformers (MoT) models, Fast-WAM and a $π$-style VLA based on $π_{0.5}$. We match training data and budgets within each setting and retain the video prediction objective in Fast-WAM. On Fast-WAM/RoboTwin, both one-step integration of conventional flow matching and MeanFlow trail the ten-step baseline by over 12 percentage points in mean success rate, whereas DirectAct falls short by less than 0.25 points. On $π$-style VLA/LIBERO, DirectAct trails the best method by just 0.5 percentage points. With Fast-WAM, DirectAct and ten-step flow matching achieve similar mean success rates across four real-world Franka tasks. On RoboTwin, DirectAct also reaches high closed-loop success rates earlier in training than the ten-step baseline. In controlled multi-route tests, DirectAct achieves comparable or higher closed-loop success than ten-step flow matching when each scene has one demonstrated route. Relative to ten-step flow matching, DirectAct speeds up the action expert by $7.74$ to $9.47\times$ and the full policy by $1.19$ to $1.98\times$ at a similar cost per training update. In both architectures, direct prediction combines strong control performance with efficient learning and inference without iterative denoising.

</details>

---

### [[20_Research/Papers/强化学习/When_Do_Pathwise_Policy_Gradients_Beat_REINFORCE_Smoothing_and_Support_in_World_Models_and_Simulators|When Do Pathwise Policy Gradients Beat REINFORCE? Smoothing and Support in World Models and Simulators]]

![[assets/2612.28750_first_page.png|800]]

- **arXiv**: [2612.28750](https://arxiv.org/abs/2612.28750)
- **PDF**: https://arxiv.org/pdf/2612.28750
- **详细分析**: [[20_Research/Papers/强化学习/When_Do_Pathwise_Policy_Gradients_Beat_REINFORCE_Smoothing_and_Support_in_World_Models_and_Simulators|When Do Pathwise Policy Gradients Beat REINFORCE? Smoothing and Support in World Models and Simulators]]
- **作者**: Jie Zhang
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.52（加权：强化学习 0.36，世界模型 1.16）
- **关联关键词**: RL, WorldModel

#### 研究背景与动机

《When Do Pathwise Policy Gradients Beat REINFORCE? Smoothing and Support in World Models and Simulators》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：JSRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A policy gradient inside a model -- an exact simulator or a learned world model -- can be computed pathwise, by differentiating returns through the model (first order, FO), or from sampled returns via a score-function estimator such as REINFORCE or PPO (zeroth order, ZO). Practice has switched between the two without a mechanistic account: Dreamer moved from pathwise gradients (V1, and V2 on continuous control) to REINFORCE (V3), while imitation trackers require different reference mechanisms by estimator (PPO needs resets to reference states; differentiable physics needs demonstration replay). We argue that the estimator matters less than two problem properties: how the objective is smoothed, and where the optimizer has support. We establish three results. (1) An imperfect reference creates a spurious local maximum beyond a scale-free threshold; sufficient exploration noise removes it, and since noisy FO and ZO have identical expected gradients at every noise level, noise -- not the estimator -- decides escape, while a mass rule decides which peak wins. (2) A regression world model also smooths the dynamics, but only within its data coverage, and this limit binds both estimators. (3) ZO needs start states near the solution at a cost exponential in task length, whereas FO needs short rollouts anchored near the reference. Pre-registered tests on a 22-parameter pendulum and a 1D contact wall confirm these predictions, and ablations on low-dimensional sparse-reward control tasks agree with them.

</details>

---

### [[20_Research/Papers/具身智能/Steer,_Refine,_and_Select_Adapting_Generative_Policies_for_Robot_Manipulation_via_Online_RL|Steer, Refine, and Select: Adapting Generative Policies for Robot Manipulation via Online RL]]

![[assets/2612.28005_figure.png|800]]

- **arXiv**: [2612.28005](https://arxiv.org/abs/2612.28005)
- **PDF**: https://arxiv.org/pdf/2612.28005
- **详细分析**: [[20_Research/Papers/具身智能/Steer,_Refine,_and_Select_Adapting_Generative_Policies_for_Robot_Manipulation_via_Online_RL|Steer, Refine, and Select: Adapting Generative Policies for Robot Manipulation via Online RL]]
- **作者**: Yongjae Shin, Seongmin Kim, Jongseong Chae, Jongeui Park, Jeongwoo Park, Youngchul Sung
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 2.82（加权：具身智能 1.2，强化学习 0.36，世界模型 0.16，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Steer, Refine, and Select: Adapting Generative Policies for Robot Manipulation via Online RL》归入 具身智能、机器人、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DSRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Pretrained robot policies typically acquire their competence from demonstrations, so adapting such policies to specific tasks by supervised fine-tuning remains bounded in performance by demonstration data, which is expensive to collect. Reinforcement learning (RL) from task rewards removes such dependence on demonstrations, but training robot policies with RL is computationally expensive and unstable, particularly for those based on generative models. Recent approaches circumvent this difficulty by keeping a given policy frozen and training a separate module with RL. However, the current methods are restricted to the distribution the base policy has learned, yielding limited performance improvement. In this paper, we propose Steer, Refine, and Select (SRS), a new online RL framework for robot policies, which leaves the base policy intact and improves it with supporting modules. SRS adopts not only steering, as in previous methods, but also refinement and selection to further enhance performance, where refinement generates an action beyond those that the base policy can produce, and selection chooses the more suitable action from two candidate actions: the action the base policy proposes and a refined action built from it. We demonstrate that SRS consistently outperforms prior RL methods for improving a pretrained policy across standard simulation benchmarks and real-world manipulation tasks.

</details>

---

### [[20_Research/Papers/具身智能/Multiple_Shooting_for_Gradient-Based_Planning_with_World_Models|Multiple Shooting for Gradient-Based Planning with World Models]]

![[assets/2612.27954_figure.png|800]]

- **arXiv**: [2612.27954](https://arxiv.org/abs/2612.27954)
- **PDF**: https://arxiv.org/pdf/2612.27954
- **详细分析**: [[20_Research/Papers/具身智能/Multiple_Shooting_for_Gradient-Based_Planning_with_World_Models|Multiple Shooting for Gradient-Based Planning with World Models]]
- **作者**: Oumayma Bounou, Yann LeCun
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.52（加权：强化学习 0.16，世界模型 1.36）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Multiple Shooting for Gradient-Based Planning with World Models》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：PlaNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Planning with world models is typically framed as a trajectory optimization problem where the goal is to find an action sequence that drives a system from an initial to a target state. Since world models are trained purely for prediction, the task-specific objective is specified only at inference, making the planner a key determinant of success. Standard approaches formulate this as a single shooting problem, where actions are the only optimization variables and the objective is evaluated by unrolling a learned latent dynamics model. However, optimizing through these rollouts compounds model errors, exposes the optimizer to many local minima, and is inherently sequential. Multiple shooting formulations sidestep these issues by treating states as additional optimization variables but traditionally rely on second-order methods that scale poorly to high-dimensional latent spaces. We propose PALM, a first-order multiple shooting planner for learned latent spaces. PALM treats latent states as explicit optimization variables and enforces dynamics consistency through an augmented Lagrangian. By relaxing dynamics constraints during optimization, PALM can move through infeasible regions and find better solutions on tasks where single shooting methods stall. We evaluate PALM on navigation (Wall, PointMaze) and manipulation (PushT) tasks. On Wall and PointMaze, PALM outperforms gradient-based baselines on average and degrades more slowly as the goal gets further: on the longest Wall crossing tasks, it succeeds on $82\%$ of tasks, against at most $31\%$ for other gradient-based planners. CEM achieves higher final success, but PALM reaches competitive success in less wall-clock time. On PushT, all planners reach similar success rates.

</details>

---

### [[20_Research/Papers/强化学习/SuperDose_Sample-Efficient_Treatment_Learning_Inside_a_Neural_World_Model_for_Mechanistic_Physiological_Models|SuperDose: Sample-Efficient Treatment Learning Inside a Neural World Model for Mechanistic Physiological Models]]

![[assets/2612.27897_figure.png|800]]

- **arXiv**: [2612.27897](https://arxiv.org/abs/2612.27897)
- **PDF**: https://arxiv.org/pdf/2612.27897
- **详细分析**: [[20_Research/Papers/强化学习/SuperDose_Sample-Efficient_Treatment_Learning_Inside_a_Neural_World_Model_for_Mechanistic_Physiological_Models|SuperDose: Sample-Efficient Treatment Learning Inside a Neural World Model for Mechanistic Physiological Models]]
- **作者**: Bing Hu, Helen Chen, Anita T. Layton
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.52（加权：强化学习 0.36，世界模型 1.16）
- **关联关键词**: RL, WorldModel

#### 研究背景与动机

《SuperDose: Sample-Efficient Treatment Learning Inside a Neural World Model for Mechanistic Physiological Models》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Mechanistic models of physiology can serve as virtual patients for learning treatment policies, but model-free reinforcement learning may require tens of millions of simulated steps. We examined whether fitting a neural world model to simulator transitions could reduce this computational cost, including when the simulator provides no usable gradient. SuperDose fits a world model to predict physiological state one control step ahead and trains a dosing policy by backpropagating the treatment objective through 32-step rollouts of the learned model. We evaluated SuperDose using a published potassium homeostasis model and the UVA/Padova type 1 diabetes simulator with insulin-pump rules. World-model training matched the treatment score achieved by direct training through the mechanistic model while requiring up to 8.9-fold fewer simulations. With insulin-pump rules, for which the exact gradient is zero almost everywhere, it matched training through a manually relaxed simulator. Learned policies maintained normal-range potassium as long as a tuned dosing rule and kept glucose in range 83.5% of the time, compared with 77.5% for a tuned proportional-integral-derivative controller. A world model fitted once to one million designed simulations also reproduced published experiments within 0.04 mmol/L and supported additional applications without further mechanistic simulation, although rollouts diverged for some held-out virtual adults with diabetes. Neural world models can substantially reduce the mechanistic-model simulations required to learn treatment policies, including when the simulator provides no usable gradient. Their reliability, however, depends on adequate coverage of the relevant states and interventions in the training data. These findings apply to simulated physiological systems and do not establish clinical treatment performance.

</details>

---

### [[20_Research/Papers/大模型/Touch_to_Trust_Checking_Vision-Language_Claims_by_Touch_Before_Acting_in_Glovebox_Waste_Sorting|Touch to Trust: Checking Vision-Language Claims by Touch Before Acting in Glovebox Waste Sorting]]

![[assets/2612.27750_figure.png|800]]

- **arXiv**: [2612.27750](https://arxiv.org/abs/2612.27750)
- **PDF**: https://arxiv.org/pdf/2612.27750
- **详细分析**: [[20_Research/Papers/大模型/Touch_to_Trust_Checking_Vision-Language_Claims_by_Touch_Before_Acting_in_Glovebox_Waste_Sorting|Touch to Trust: Checking Vision-Language Claims by Touch Before Acting in Glovebox Waste Sorting]]
- **作者**: Prathap Selvakumar
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.1（加权：具身智能 0.3，大模型 0.3，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Touch to Trust: Checking Vision-Language Claims by Touch Before Acting in Glovebox Waste Sorting》归入 机器人、大模型、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：TacVLA, Tactile-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A vision-language model (VLM) can name a container from a photo. It cannot see how heavy the container is, and behind an opaque or metal wall it cannot see what is inside. In a nuclear glovebox, a wrong guess can send free liquid to a solid-waste drum or crush a fragile container. We built a robot that treats each VLM statement as a claim to check. It tests the claim with cheap physical probes and hands the container to a human operator when it is still unsure. One particle belief over container type, contents, fill and mass takes in four kinds of evidence: the VLM, a capacitive fingertip that senses contents through the wall, a 3 cm lift that weighs the container, and a sideways shake that makes free liquid slosh. Placement uses an asymmetric Bayes rule with a reject option. Seventeen robots, each one component apart from another, run in MuJoCo on the same 400 held-out scenes, with claims from a real VLM (Qwen3-VL-8B) on rendered images, and are compared with exact paired tests. Most of the safety comes from a strict limit on the solid drum: a robot forced to act on every container drops from 16.5% to 2.0% unsafe endings. Checking the VLM is safer than believing it (1.25% vs 3.5% unsafe, p = 0.004), but it costs autonomy: 77.25% of containers are handed over, nearly all of them metal. The shake works through any wall and lifts the share sorted without help from 21% to 53.5%, including 88 of 200 metal containers. A tabular credit-assignment learner, Visual Causal-chain Bookmarking (VCBM), learns when to probe and where to place from a final score alone. It matches the hand-written rule with fewer tests, and it can learn what quantised raw sensor readings mean without a physics model (44.5% sorted). The sensors are simulated with the same measurement equations the estimator uses, so these accuracies are an upper bound.

</details>

---

### [[20_Research/Papers/大模型/IsoExec_Eliminating_Training-Inference_Mismatch_in_LLM_Reinforcement_Learning_Systems|IsoExec: Eliminating Training-Inference Mismatch in LLM Reinforcement Learning Systems]]

![[assets/2612.27534_first_page.png|800]]

- **arXiv**: [2612.27534](https://arxiv.org/abs/2612.27534)
- **PDF**: https://arxiv.org/pdf/2612.27534
- **详细分析**: [[20_Research/Papers/大模型/IsoExec_Eliminating_Training-Inference_Mismatch_in_LLM_Reinforcement_Learning_Systems|IsoExec: Eliminating Training-Inference Mismatch in LLM Reinforcement Learning Systems]]
- **作者**: Alexander Jiang, Han-Ju Chen, Jia-Wei Jiang, Charlie Ruan, Shushi Hong, Sumanth Hegde, Eric Tang, Philipp Moritz, Lingxiao Ma, Tianqi Chen, Ion Stoica
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.42（加权：大模型 0.3，强化学习 0.96，世界模型 0.16）
- **关联关键词**: LLM, RL, Systems

#### 研究背景与动机

《IsoExec: Eliminating Training-Inference Mismatch in LLM Reinforcement Learning Systems》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DeltaNet, SkyRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In reinforcement learning (RL) systems for large language models, the trainer and inference engine can compute different token log-probabilities despite identical weights, prefixes, and scoring settings. Prior work shows that eliminating this training-inference mismatch can improve training stability and model quality. We present IsoExec, a deterministic execution system that produces bitwise-identical model outputs across training and inference runtimes, even with different execution configurations. The key idea is to explicitly express a model's numerical requirements as scheduling constraints. IsoExec partitions the model into regions. Each region contains contracts that specify its data types and require its outputs to be bitwise invariant to execution choices such as batching and sharding. Any compute schedule that meets these contracts preserves every output bit across executions. IsoExec selects an efficient schedule for the target hardware and workload, leaving numerics-neutral choices such as placement and pipelining free to each runtime. We implement IsoExec as a model library that enforces each region's contracts through a verified schedule shared by training and inference. We integrate IsoExec into the RL frameworks SkyRL, veRL, and Slime. On Qwen3.5, Qwen3.8, DeepSeek-V4.1-Flash, and GLM-5.3-Flash, IsoExec achieves zero mismatch with end-to-end throughput comparable to that of native implementations. With a shared numerical schedule, IsoExec also produces bitwise-identical log-probabilities for BF16 models across NVIDIA Hopper and Blackwell GPUs.

</details>

---

### [[20_Research/Papers/具身智能/End-to-End_Test-Time_Training_for_Object_Navigation|End-to-End Test-Time Training for Object Navigation]]

![[assets/2612.27496_figure.png|800]]

- **arXiv**: [2612.27496](https://arxiv.org/abs/2612.27496)
- **PDF**: https://arxiv.org/pdf/2612.27496
- **详细分析**: [[20_Research/Papers/具身智能/End-to-End_Test-Time_Training_for_Object_Navigation|End-to-End Test-Time Training for Object Navigation]]
- **作者**: Xinhao Li, Hanrong Ye, Yukang Chen, Pavlo Molchanov, Jan Kautz, Sifei Liu
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.8，大模型 0.1，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《End-to-End Test-Time Training for Object Navigation》归入 具身智能、机器人、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We study object navigation from the perspective of continual learning at test time, where a robot operates in a single unseen environment revealed upon deployment and receives tasks sequentially in an online stream. DAgger, an interactive imitation learning method, has become an important means of providing corrective learning signals, with recent general-purpose agents further showing promise for its automation. However, the scarcity of DAgger corrections available at test time remains a key challenge. To investigate continual learning under such sparse supervision, we assume only minimal correction upon a failed task, perform Test-Time Training (TTT) via online DAgger fine-tuning, and aim to generalize to unseen future tasks. To improve effectively from sparse corrective signals, we formulate an End-to-End Test-Time Training (TTT-E2E) framework for object navigation, which optimizes the initialization of the policy for learning at test time by meta-learning over simulated task streams at training time. Extensive experiments on standard object navigation benchmarks demonstrate the effectiveness of our method: using corrective labels on no more than 5% of actions, it significantly outperforms carefully tuned online fine-tuning baselines and performs competitively against prior methods that use larger models, more training data, or additional sensor inputs while keeping policy weights frozen at test time. These results provide a proof of concept for continual learning with TTT in embodied visual navigation.

</details>

---

### [[20_Research/Papers/强化学习/On_Target_Update_Schedules_in_Q-learning_Under_Independent_and_Markovian_Sampling|On Target Update Schedules in Q-learning Under Independent and Markovian Sampling]]

![[assets/2612.27450_figure.png|800]]

- **arXiv**: [2612.27450](https://arxiv.org/abs/2612.27450)
- **PDF**: https://arxiv.org/pdf/2612.27450
- **详细分析**: [[20_Research/Papers/强化学习/On_Target_Update_Schedules_in_Q-learning_Under_Independent_and_Markovian_Sampling|On Target Update Schedules in Q-learning Under Independent and Markovian Sampling]]
- **作者**: Benedikt Wille, Simon Weissmann, Tilman Aach, Sebastian Kassing, Leif Döring
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《On Target Update Schedules in Q-learning Under Independent and Markovian Sampling》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：GridWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The target network update frequency (TUF) is a central stabilization mechanism in (deep) Q-learning. However, its selection remains poorly understood and it is often treated as a tunable hyperparameter rather than a principled design decision. This work provides a theoretical analysis of target fixing in tabular Q-learning through the lens of approximate dynamic programming. We view periodic Q-learning as a nested optimization scheme in which each outer iteration applies an inexact Bellman optimality operator, approximated by a generic inner loop optimizer. Specializing to stochastic gradient descent, we establish finite-time convergence bounds for exogenous asynchronous sampling with uniformly lower bounded probabilities and for Markov trajectories under uniform reachability, without stationary initialization or mixing-time burn-in. State-action dependent stepsizes retain the error rate without MDP-dependent coefficient calibration. Lower-bound examples establish that key dependencies of the inner loop bounds are unavoidable. Our results explicitly characterize the bias-variance trade-off induced by the target update period and provide a principled schedule for this hyperparameter. Optimizing the resulting inner-outer error bound yields geometrically decreasing TUFs and removes the additional logarithmic accuracy dependence in the corresponding fixed-period sample-complexity bound. This allocation is quasi-optimal for the derived bound.

</details>

---

### [[20_Research/Papers/强化学习/From_Explainability_to_Operational_Verification_using_Symbolic_AI_for_Deep_Reinforcement_Learning_in_Mobile_Networks|From Explainability to Operational Verification using Symbolic AI for Deep Reinforcement Learning in Mobile Networks]]

![[assets/2612.27424_figure.png|800]]

- **arXiv**: [2612.27424](https://arxiv.org/abs/2612.27424)
- **PDF**: https://arxiv.org/pdf/2612.27424
- **详细分析**: [[20_Research/Papers/强化学习/From_Explainability_to_Operational_Verification_using_Symbolic_AI_for_Deep_Reinforcement_Learning_in_Mobile_Networks|From Explainability to Operational Verification using Symbolic AI for Deep Reinforcement Learning in Mobile Networks]]
- **作者**: Abhishek Duttagupta, MohammadErfan Jabbari, Claudio Fiandrino, Marco Fiore, Joerg Widmer
- **cs 子类**: cs.LG, cs.NI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 2.12（加权：大模型 0.2，强化学习 1.76，世界模型 0.16）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《From Explainability to Operational Verification using Symbolic AI for Deep Reinforcement Learning in Mobile Networks》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：DRL, RAINet, SYMBXRL, SymbXRL, XRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The operational success of future 6th-generation (6G) mobile networks will depend on the effective deployment of Deep Reinforcement Learning (DRL) agents that optimize network decisions in real-time. However, their closed-box nature hinders adoption, as they lack both explainability and inherent methods for operational verification. In this paper, we present SYMBXRL, a comprehensive framework that addresses this challenge by creating a complete explain, verify, and control loop for DRL agents using symbolic AI. First, SYMBXRL generates human-interpretable explanations of the agent's learned policy. Second, it uses this symbolic model to power a novel Operational Verification Engine (OVE) that provides statistical runtime diagnosis by comparing observed symbolic trajectories and reward outcomes against trusted behavioral baselines. Finally, it closes the loop by enabling Intent-based Action Steering (IAS) to correct and guide agent behavior. We validate SYMBXRL across three diverse use cases, including Network slicing, Massive MIMO scheduling and Adaptive Bitrate streaming (ABR). We demonstrate that our OVE provides a filter for identifying low confidence trajectories suffering from knowledge gaps. Our root-cause analysis confirms these trajectories are dominated by suboptimal decisions patterns, and previously unseen transitions, and our IAS can rectify them and in ABR streaming reduce rebuffering time by over 30%. Further, reward maximizing IAS for Massive MIMO agent improves median cumulative reward by 12% over a pure DRL baseline.

</details>

---

### [[20_Research/Papers/强化学习/Heterogeneous_Graph_Reinforcement_Learning_with_Edge_Pruning_and_Rollout_Enhancement_for_Dual-Resource_Constrained_Lithography_Scheduling|Heterogeneous Graph Reinforcement Learning with Edge Pruning and Rollout Enhancement for Dual-Resource Constrained Lithography Scheduling]]

![[assets/2612.27419_figure.png|800]]

- **arXiv**: [2612.27419](https://arxiv.org/abs/2612.27419)
- **PDF**: https://arxiv.org/pdf/2612.27419
- **详细分析**: [[20_Research/Papers/强化学习/Heterogeneous_Graph_Reinforcement_Learning_with_Edge_Pruning_and_Rollout_Enhancement_for_Dual-Resource_Constrained_Lithography_Scheduling|Heterogeneous Graph Reinforcement Learning with Edge Pruning and Rollout Enhancement for Dual-Resource Constrained Lithography Scheduling]]
- **作者**: Jaejin Lee, Woosang Cho, Kabsoo Jang, George Runger
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《Heterogeneous Graph Reinforcement Learning with Edge Pruning and Rollout Enhancement for Dual-Resource Constrained Lithography Scheduling》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Graph-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Lithography scheduling in semiconductor manufacturing requires efficiently pairing machines and reticles to minimize makespan under dual-resource constraints (DRC), where sequence-dependent transfer and setup penalties further complicate the problem. Exact methods such as mixed integer programming and constraint programming perform well on small and medium instances but fail to scale within realistic time spans for industrial-size problems. We propose a graph reinforcement learning framework that learns a dispatching policy delivering high-quality makespan solutions within a realistic time frame. A heterogeneous Graph Attention Network over job, machine, and reticle nodes is trained via Heuristic-Anchored parallel episodic rollout, which generates diverse trajectories by anchoring each episode's initial dispatch to different heuristic rules. A reticle-edge pruning strategy restricts reticle-reticle edges to only those relevant to pending decisions, enabling scalability to hundreds of reticles. Experiments show competitive solution quality on small and medium instances with significantly faster inference, and superior quality and efficiency on industrial-size instances. Rollout with beam search under the same time budget widens the performance gap further.

</details>

---
