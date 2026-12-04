# cs.LG | Machine Learning | 2026-12-03

#arxiv #ComputerScience

**论文数**: 13

### [[20_Research/Papers/世界模型/Compressing_a_Learned_Quadruped_Simulator_Accuracy_over_Long_Rollouts_and_Cost_on_a_CPU|Compressing a Learned Quadruped Simulator: Accuracy over Long Rollouts and Cost on a CPU]]

![[assets/2612.04208_first_page.png|800]]

- **arXiv**: [2612.04208](https://arxiv.org/abs/2612.04208)
- **PDF**: https://arxiv.org/pdf/2612.04208
- **详细分析**: [[20_Research/Papers/世界模型/Compressing_a_Learned_Quadruped_Simulator_Accuracy_over_Long_Rollouts_and_Cost_on_a_CPU|Compressing a Learned Quadruped Simulator: Accuracy over Long Rollouts and Cost on a CPU]]
- **作者**: Joyjeet Singh
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 强化学习
- **相关性评分**: 3.32（加权：具身智能 1.5，强化学习 0.16，世界模型 0.36，机器人 1.3）
- **关联关键词**: Robotics, WorldModel, Systems

#### 研究背景与动机

《Compressing a Learned Quadruped Simulator: Accuracy over Long Rollouts and Cost on a CPU》归入 具身智能、机器人、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用 Transformer/基础模型结构；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots can learn controllers inside a learned simulator, a network run forward on its own predictions (a rollout). Compressing it for a robot is usually judged one step ahead, yet a rollout feeds every error back. We compress a recurrent quadruped dynamics model and score each variant, at horizons up to 368 steps, by the share it keeps of the model's advantage over predicting no change. Pre-registered tests show that 8-bit dynamic quantization keeps at least 90% of that advantage; whether its damage grows with the horizon is not settled. Removing recurrent units and fine-tuning keeps most of the advantage of an equally fine-tuned full-width model at width 192, on the first seed and on two more (a pre-registered replication), and is not settled at width 128. Against scratch-trained narrow models it is not settled at width 192; at width 128 the first seed found scratch better and the replication did not settle it. On a 2017 laptop CPU (exploratory), the runtime decides whether 8-bit pays: a full-width one-robot step compiled with TorchScript takes 0.75 times as long as in 32-bit; in eager PyTorch it is slower. Timing followed an idle check, with the processor cooled before each block.

</details>

---

### [[20_Research/Papers/大模型/DexScale_A_Disaggregated,_Live-Editable_Framework_for_Continual_Robot_Learning_at_Scale|DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale]]

![[assets/2612.04162_figure.png|800]]

- **arXiv**: [2612.04162](https://arxiv.org/abs/2612.04162)
- **PDF**: https://arxiv.org/pdf/2612.04162
- **详细分析**: [[20_Research/Papers/大模型/DexScale_A_Disaggregated,_Live-Editable_Framework_for_Continual_Robot_Learning_at_Scale|DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale]]
- **作者**: Sam Mady, Mohak Bhardwaj, Asif Rana, Nicholas Blauch, Jessica Yin, Jayjun Lee, Patrick Yin, Karl Van Wyk, Ankur Handa, Nathan Ratliff
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 大模型, 具身智能, 世界模型
- **相关性评分**: 2.32（加权：具身智能 0.3，大模型 0.4，强化学习 0.56，世界模型 0.16，机器人 0.9）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale》归入 机器人、强化学习、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DexRL, DynaRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Training a single high-frequency motor control policy that captures many skills with reinforcement learning (RL) increasingly requires many GPUs working together. Yet today's pipelines run simulation, data storage, and policy optimization as one tightly coupled job, making training at this scale both fragile and rigid: a single failed GPU or process brings down the entire job; every environment must be designed and tuned in advance; curricula are fixed before training starts; and correcting an environment error means restarting the entire job from its last checkpoint. We present DexScale, a framework that turns RL training from a fixed job into a persistent, live-editable process directed by researchers and large language model (LLM) agents. DexScale splits training into separate components (simulators that produce training data, a shared GPU buffer that stores it, and learners that update the policy) so that any of them can be updated, replaced, or scaled without stopping the job. Each edit specifies which parts of the running job it preserves and which it resets. LLM agents monitor the job continuously and revise its tasks, objectives, data sources, and compute on the fly, turning each observed behavior into the next experiment without a restart. This enables elastic co-training, in which one policy learns from a changing mix of tasks and data sources while the compute behind it grows or shrinks. We open-source the framework at [https://dex-scale-framework.github.io/](https://dex-scale-framework.github.io/), alongside reusable instructions that guide LLM agents in diagnosing failures, tuning rewards, and warm-starting new training stages from earlier policies. We hope DexScale not only enables practical scaling for continuous-control RL, but also ushers in a new paradigm of agentic orchestration for long-running autoresearch and continual learning.

</details>

---

### [[20_Research/Papers/世界模型/Plan_Where_You_Land_Closed-Loop_Adaptation_for_Hierarchical_World_Models|Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models]]

![[assets/2612.04158_figure.png|800]]

- **arXiv**: [2612.04158](https://arxiv.org/abs/2612.04158)
- **PDF**: https://arxiv.org/pdf/2612.04158
- **详细分析**: [[20_Research/Papers/世界模型/Plan_Where_You_Land_Closed-Loop_Adaptation_for_Hierarchical_World_Models|Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models]]
- **作者**: Jinhao Li, Xinche Zhang, Shanghong Xie, Annan Wang, Zirong Ma, Zhiyuan Ma, Yixuan Liu, Zhongye Xia, Tianlin Huo, Sen Song, Xueqiao Han
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习, 大模型
- **相关性评分**: 1.22（加权：大模型 0.1，强化学习 0.16，世界模型 0.96）
- **关联关键词**: Agent

#### 研究背景与动机

《Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models》归入 世界模型、强化学习、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OGBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Hierarchical latent world models plan long-horizon behaviour by letting a high level propose subgoals that a low-level planner pursues. Because the high level is trained offline, it learns where the demonstrator goes, not where the agent's own low-level planner lands. We call this mismatch the competence gap, prove that offline data cannot identify it once the agent leaves the demonstrations' support, and find it in both HWM-style hierarchies and H-JEPA, where subgoals miss the agent's actual landing by 2-210x the high level's error on held-out demonstrations. We introduce Landing-Aware Planning and Adaptation (LAPA), which closes the gap with the agent in the loop: a landing model of "world plus my own controller", learned from a few hundred practice episodes, lets the high level plan by where the agent will actually land, and failure attribution, computed from the low-level planner's own prediction, decides which level learns from the practice. A minimal model predicts, and the planners' logs agree, that correcting the high level's model of the agent beats penalising unreachable subgoals or relabelling the high level. Across two families of hierarchical world models with two or three levels, sampling- and gradient-based planners and seven domains, LAPA improves on the offline hierarchy in seventeen hierarchy-task combinations, by 6 to 52 points within two rounds and including released H-JEPA and HWM checkpoints; the same landing model trained on 100k demonstrator transitions does not help. On two domains held out until every setting was fixed, attribution chose opposite levels to update before any update was evaluated, in both the chosen update helped more than the other, and success on the held-out maze rose from 9% to 61%.

</details>

---

### [[20_Research/Papers/强化学习/Reinforcement_Learning_of_Active_Weights_for_Portfolio_Optimization|Reinforcement Learning of Active Weights for Portfolio Optimization]]

![[assets/2612.04137_first_page.png|800]]

- **arXiv**: [2612.04137](https://arxiv.org/abs/2612.04137)
- **PDF**: https://arxiv.org/pdf/2612.04137
- **详细分析**: [[20_Research/Papers/强化学习/Reinforcement_Learning_of_Active_Weights_for_Portfolio_Optimization|Reinforcement Learning of Active Weights for Portfolio Optimization]]
- **作者**: Joshua Rosaler, Keiko Kimura, Hanyi Chen, Guanchao Feng, Dan Mbanga
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.22（加权：大模型 0.1，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Reinforcement Learning of Active Weights for Portfolio Optimization》归入 强化学习、世界模型、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

While most work on reinforcement learning for portfolio optimization assumes an action space of next-timestep portfolio weights, this study explores a novel approach in which the action space consists of recommended active weights with respect to a given benchmark. By asking the RL agent to learn only tilts with respect to a given set of benchmark weights rather than full portfolio weights, this approach reduces the burden placed on the RL agent in its goal to surpass the benchmark. Focusing on information ratio as the central measure of out-of-sample performance, we introduce the differential information ratio - a straightforward generalization to the context of active management of (Moody &amp; Saffell, 1998)'s differential Sharpe ratio - as our reward function. Like (Sood et al, 2026), who use the differential Sharpe ratio for their RL reward, we compare our RL approach to strategies based on traditional mean-variance-optimization (MVO) methods, but within the context of an active management approach, where the RL agent learns active weights with respect to a given benchmark and the reward is defined specifically with respect to the benchmark. As a proof of concept, we implement our study on a universe of 11 SPY GICs sector ETFs for both a cap-weighted benchmark (SPY), and an equal-weighted benchmark, showing that our active RL-based methodology surpasses both benchmarks and the corresponding active MVO-based strategies.

</details>

---

### [[20_Research/Papers/强化学习/Dynamic_Subsidy_Allocation_with_Budget-Feasible_Stochastic_Policies_and_Reliable_Reinforcement_Learning|Dynamic Subsidy Allocation with Budget-Feasible Stochastic Policies and Reliable Reinforcement Learning]]

![[assets/2612.03654_figure.png|800]]

- **arXiv**: [2612.03654](https://arxiv.org/abs/2612.03654)
- **PDF**: https://arxiv.org/pdf/2612.03654
- **详细分析**: [[20_Research/Papers/强化学习/Dynamic_Subsidy_Allocation_with_Budget-Feasible_Stochastic_Policies_and_Reliable_Reinforcement_Learning|Dynamic Subsidy Allocation with Budget-Feasible Stochastic Policies and Reliable Reinforcement Learning]]
- **作者**: Qianglin Wen, Xiangkun Wu, Ting Li, Niansheng Tang, Chengchun Shi, Yingying Zhang, Hongtu Zhu
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《Dynamic Subsidy Allocation with Budget-Feasible Stochastic Policies and Reliable Reinforcement Learning》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Online marketplaces increasingly rely on subsidy allocation as a key mechanism to regulate marketplace dynamics, stimulate participation, and improve service efficiency. In ride-hailing platforms, allocating a shared subsidy budget across heterogeneous cities and time periods requires sequential decisions, where current incentives affect both immediate marketplace outcomes and future resource availability. Such decisions are challenging because large-scale online experimentation is costly and existing reinforcement learning methods may require additional constraint handling or exploit inaccurate simulator predictions. We propose SAC-SA, a reliable reinforcement learning framework for dynamic subsidy allocation under shared budget constraints. SAC-SA introduces a reserve-gated Beta-Dirichlet actor that decomposes each subsidy decision into how much budget to spend and where to allocate it, generating feasible actions by construction without post-hoc projection. To improve policy reliability under limited feedback, SAC-SA learns an uncertainty-aware simulator from historical interaction logs, performs pessimistic policy optimization, and iteratively refines the simulator and policy with limited target-environment interactions. Across the fully synthetic benchmark, the real-data-calibrated semi-synthetic benchmark, and the public-grid-calibrated city-panel benchmark, SAC-SA achieves the highest mean episode net return in most settings when evaluated against operational heuristics, decision-focused optimization, and constrained RL baselines.

</details>

---

### [[20_Research/Papers/具身智能/Mid-JEPA_Learning_Representations_and_Control_through_Multiscale_Goal_Decomposition|Mid-JEPA: Learning Representations and Control through Multiscale Goal Decomposition]]

![[assets/2612.03235_figure.png|800]]

- **arXiv**: [2612.03235](https://arxiv.org/abs/2612.03235)
- **PDF**: https://arxiv.org/pdf/2612.03235
- **详细分析**: [[20_Research/Papers/具身智能/Mid-JEPA_Learning_Representations_and_Control_through_Multiscale_Goal_Decomposition|Mid-JEPA: Learning Representations and Control through Multiscale Goal Decomposition]]
- **作者**: Jiazhe Hu, Donghai Hong, Jingqi Wang, Chenlong Song, Yaodong Yang, Juntao Dai, Jiaming Ji, Boyuan Chen
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.4（加权：具身智能 0.9，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Mid-JEPA: Learning Representations and Control through Multiscale Goal Decomposition》归入 具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Machine Learning 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Visual goal-conditioned control is a fundamental problem in embodied intelligence, bridging visual perception and goal-directed control. Prior work has used planning and goal decomposition to improve control, and dynamics modeling to learn visual representations; we explore whether goal decomposition and dynamics modeling can jointly shape representations for control. We introduce the Midpoint Joint-Embedding Predictive Architecture (Mid-JEPA), a method that jointly learns visual representations and control from offline trajectories through multiscale goal decomposition in latent space. The model recursively decomposes a start-to-goal trajectory by predicting latent representations at temporal midpoints as subgoals, with action prediction across temporal scales providing supervision. We evaluate Mid-JEPA across a range of navigation and robotic manipulation tasks. The learned representations improve average control success rates by 13.1 percentage points, while using learned goal decomposition for coarse-to-fine planning and control at deployment yields an average improvement of 11.7 percentage points. These results highlight the potential of combining representation learning with goal decomposition to learn both control representations and planning capabilities.

</details>

---

### [[20_Research/Papers/具身智能/Language-Guided_Vision-Token_Selection_for_Communication-Efficient_Split_Inference_of_Vision-Language-Action_Models|Language-Guided Vision-Token Selection for Communication-Efficient Split Inference of Vision-Language-Action Models]]

![[assets/2612.03186_figure.png|800]]

- **arXiv**: [2612.03186](https://arxiv.org/abs/2612.03186)
- **PDF**: https://arxiv.org/pdf/2612.03186
- **详细分析**: [[20_Research/Papers/具身智能/Language-Guided_Vision-Token_Selection_for_Communication-Efficient_Split_Inference_of_Vision-Language-Action_Models|Language-Guided Vision-Token Selection for Communication-Efficient Split Inference of Vision-Language-Action Models]]
- **作者**: Takumi Majima, Takayuki Nishio
- **cs 子类**: cs.LG, cs.NI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.6（加权：具身智能 1.8，大模型 0.3，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Language-Guided Vision-Token Selection for Communication-Efficient Split Inference of Vision-Language-Action Models》归入 具身智能、机器人、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：ComVLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models are too large to run continuously on a mobile robot, which makes split inference attractive: the robot keeps the vision encoder and offloads the large language model (LLM) and action head to an edge server. In this split, the vision tokens produced on the robot must be transmitted at every inference, and this traffic hinders split inference. This paper addresses this problem by selecting, before transmission, only the vision tokens relevant to the language instruction the robot already holds, without additional training of the policy. The instruction names the object to manipulate and the target location, so the vision tokens needed for action generation are mainly those of the corresponding regions. We therefore propose a relevance score defined as the cosine similarity between each vision token and the language tokens in the query/key projection space of the first LLM layer, where the LLM relates the instruction to the vision tokens. To reduce the computational overhead of this scoring, only the first-layer head whose scores correlate most strongly with the language-to-vision attention is used, which reduces the robot-side projection cost to that of a single head. On the four LIBERO suites with OpenVLA-OFT, the method retains an average success rate of 79.9\% at 90\% token removal, where random selection succeeds in at most 0.4\% of the episodes. Combined with per-token PCA compression, it reduces the feature payload on LIBERO-Object by more than two orders of magnitude while keeping the success rate close to that without reduction.

</details>

---

### [[20_Research/Papers/大模型/CONMAN_Steering_LLM_Agent_Actions_via_Contrastive_World_Model_Manipulation|CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation]]

![[assets/2612.03051_figure.png|800]]

- **arXiv**: [2612.03051](https://arxiv.org/abs/2612.03051)
- **PDF**: https://arxiv.org/pdf/2612.03051
- **详细分析**: [[20_Research/Papers/大模型/CONMAN_Steering_LLM_Agent_Actions_via_Contrastive_World_Model_Manipulation|CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation]]
- **作者**: Haoyu He, Fengqing Jiang, Radha Poovendran, Zhen Xiang
- **cs 子类**: cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 世界模型, 强化学习
- **相关性评分**: 2.22（加权：大模型 1.1，强化学习 0.16，世界模型 0.96）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation》归入 大模型、世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：ALFWorld, ScienceWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action selection. However, this emerging paradigm introduces a new attack surface when WM training is outsourced to potentially adversarial third parties due to limited computational resources or domain expertise. In this paper, we investigate whether an attacker can poison a WM so that a downstream agent is more likely to select an attacker-specified target action at a prescribed trigger state, without accessing or modifying the agent's inputs, action proposer, or state evaluator. We address this challenge through contrastive manipulation (CONMAN) of the WM's training data. Rather than manipulating the next-state labels for the target action alone, CONMAN contrastively reshapes the predicted next states of both target and competing actions: target-action promotion assigns the target action next-state labels that appear favorable to the evaluator by indicating progress toward task completion, while competing-action demotion assigns selected competing actions unfavorable next-state labels indicating obstruction. These labels are automatically generated and selected to polarize evaluator scores while remaining plausible next states. We evaluate CONMAN across ALFWorld, ScienceWorld, and WebShop with four domain-specific target actions. CONMAN reaches 43.6-70.0% end-to-end attack success rate, and 70.0-88.2% success rate among episodes in which the target action is proposed, outperforming a promotion-only baseline with the same poisoning budget. Meanwhile, on separate utility evaluation sets containing tasks unrelated to the target action, CONMAN preserves native-task utility, without degrading the task success rate for any target.

</details>

---

### [[20_Research/Papers/强化学习/Hybrid_Quantum--Classical_Proximal_Policy_Optimization_with_Variational_Quantum_Circuits|Hybrid Quantum--Classical Proximal Policy Optimization with Variational Quantum Circuits]]

![[assets/2612.02991_figure.png|800]]

- **arXiv**: [2612.02991](https://arxiv.org/abs/2612.02991)
- **PDF**: https://arxiv.org/pdf/2612.02991
- **详细分析**: [[20_Research/Papers/强化学习/Hybrid_Quantum--Classical_Proximal_Policy_Optimization_with_Variational_Quantum_Circuits|Hybrid Quantum--Classical Proximal Policy Optimization with Variational Quantum Circuits]]
- **作者**: Sheng-Chieh Tseng, Samuel Yen-Chi Chen, Ying-Jer Kao
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.42（加权：大模型 0.1，强化学习 1.16，世界模型 0.16）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《Hybrid Quantum--Classical Proximal Policy Optimization with Variational Quantum Circuits》归入 强化学习、世界模型、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DRL, QRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Variational quantum algorithms (VQAs) provide a promising route for leveraging noisy intermediate-scale quantum (NISQ) devices and quantum simulators in machine learning. In this work, we propose an end-to-end hybrid quantum--classical reinforcement learning (RL) architecture in which a variational quantum circuit (VQC) replaces the conventional deep neural network feature extractor. Using amplitude embedding, we encode a structured partial observation vector (151 features, zero-padded to 256 dimensions) into an 8-qubit quantum state and integrate the resulting quantum representation into the Proximal Policy Optimization (PPO) framework for stable policy updates. Experiments on MiniGrid demonstrate that the proposed hybrid PPO agent trains faster and more stably than hybrid baselines built on Advantage Actor--Critic (A2C) and Double Deep Q-Network (DDQN) under a shared 50{,}000-episode budget. On MiniGrid 5 by 5 Empty, PPO reaches the theoretical optimal-return level at approximately 20{,}000 episodes and surpasses the best performance of A2C and DDQN within fewer than 10{,}000 episodes, whereas A2C remains below the optimal level at 50{,}000 episodes and DDQN fails to reach the optimum and exhibits late-stage performance degradation within the same 50{,}000-episode budget. We further observe favorable trainable-parameter efficiency in noiseless simulation: the VQC-based agent, with 303 total trainable parameters (80 quantum; 223 classical), achieves performance comparable to classical baselines requiring on the order of 1000 parameters.

</details>

---

### [[20_Research/Papers/大模型/PolicyPolish_LLM-Guided_Weight_Editing_of_Reinforcement_Learning_Policies_for_Dynamic_RMSA_in_Elastic_Optical_Networks|PolicyPolish: LLM-Guided Weight Editing of Reinforcement Learning Policies for Dynamic RMSA in Elastic Optical Networks]]

![[assets/2612.02938_first_page.png|800]]

- **arXiv**: [2612.02938](https://arxiv.org/abs/2612.02938)
- **PDF**: https://arxiv.org/pdf/2612.02938
- **详细分析**: [[20_Research/Papers/大模型/PolicyPolish_LLM-Guided_Weight_Editing_of_Reinforcement_Learning_Policies_for_Dynamic_RMSA_in_Elastic_Optical_Networks|PolicyPolish: LLM-Guided Weight Editing of Reinforcement Learning Policies for Dynamic RMSA in Elastic Optical Networks]]
- **作者**: Masayuki Shimoda
- **cs 子类**: cs.LG, cs.NI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.32（加权：大模型 0.4，强化学习 0.76，世界模型 0.16）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《PolicyPolish: LLM-Guided Weight Editing of Reinforcement Learning Policies for Dynamic RMSA in Elastic Optical Networks》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We propose PolicyPolish, in which an LLM improves a trained reinforcement-learning RMSA policy by editing its weights, guided by a few simulation runs. On NSFNET and JPN48, it reduces the blocking probability of Graph Transformer policies by up to 43% without retraining.

</details>

---

### [[20_Research/Papers/具身智能/CHORD_Rollout-Free_Off-Policy_Replay_of_the_Denoising_Chain_for_Sample-Efficient_Diffusion-Policy_Reinforcement_Learning|CHORD: Rollout-Free Off-Policy Replay of the Denoising Chain for Sample-Efficient Diffusion-Policy Reinforcement Learning]]

![[assets/2612.02746_figure.png|800]]

- **arXiv**: [2612.02746](https://arxiv.org/abs/2612.02746)
- **PDF**: https://arxiv.org/pdf/2612.02746
- **详细分析**: [[20_Research/Papers/具身智能/CHORD_Rollout-Free_Off-Policy_Replay_of_the_Denoising_Chain_for_Sample-Efficient_Diffusion-Policy_Reinforcement_Learning|CHORD: Rollout-Free Off-Policy Replay of the Denoising Chain for Sample-Efficient Diffusion-Policy Reinforcement Learning]]
- **作者**: Kuanyen Liu, Ren-jyun Huang, Chong-Yan Chen, Ning-Han Liu
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 具身智能, 机器人, 世界模型
- **相关性评分**: 2.22（加权：具身智能 0.6，强化学习 1.16，世界模型 0.16，机器人 0.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《CHORD: Rollout-Free Off-Policy Replay of the Denoising Chain for Sample-Efficient Diffusion-Policy Reinforcement Learning》归入 强化学习、具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DSRL, FlowRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Diffusion Policy Policy Optimization (DPPO) treats the denoising chain as an inner MDP, but its on-policy updates discard every chain after one iteration. This is costly when environment interaction is scarce: on robomimic TRANSPORT with 10 parallel environments, DPPO collapses to 0.05 success. We introduce CHORD (Chain-Held Off-policy Replay for DPPO), which retains the last $H$ iterations of denoising-chain transitions, uses stored per-step log-probabilities as the behavior policy, re-baselines their advantages with the current critic, and stops updates at a KL threshold. CHORD adds no environment interaction or denoising-rollout value estimation. With one fixed configuration across four domains, it reaches 0.52 success on TRANSPORT, improves both scarce SQUARE cells, and raises mean Kitchen-COMPLETE performance at the scarcest budget from 2.02 to 4.00 of 4 subtasks; all three scarce robomimic cells replicate on pre-registered fresh seeds. The remaining completed comparisons show no statistically resolved difference, including dense locomotion. For an ideal importance-weighted estimator, the MSE bound has a roughly $1/H$ variance term and an $(H-1)^2$ squared-staleness term; its large-$H$ stationary approximation gives $H^\star \propto (Nδ)^{-1/3}$ in batch size $N$ and policy drift $δ$. This ordering is qualitatively supported by depth ablations and diagnostics. CHORD costs $1.24\times$ DPPO wall-clock on TRANSPORT while using identical environment data.

</details>

---

### [[20_Research/Papers/强化学习/Hyperparameter_Transfer_For_Reinforcement_Learning_Post-Training|Hyperparameter Transfer For Reinforcement Learning Post-Training]]

![[assets/2612.02728_figure.png|800]]

- **arXiv**: [2612.02728](https://arxiv.org/abs/2612.02728)
- **PDF**: https://arxiv.org/pdf/2612.02728
- **详细分析**: [[20_Research/Papers/强化学习/Hyperparameter_Transfer_For_Reinforcement_Learning_Post-Training|Hyperparameter Transfer For Reinforcement Learning Post-Training]]
- **作者**: Yihe Dong, Gage DeZoort, Mufan Li
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《Hyperparameter Transfer For Reinforcement Learning Post-Training》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) post-training of language models can be unstable and sensitive to hyperparameter choices, requiring extensive tuning that is particularly costly for larger models. We investigate whether hyperparameters selected on a smaller model can transfer to wider and deeper models during RL post-training, with a focus on learning rates transfer. We show the Group Relative Policy Optimization (GRPO) objective is compatible with the CompleteP feature-learning scaling prescription. Across diverse verifiable-reward tasks and models with up to 3.6 billion parameters, the scaled parameterization supports more reliable learning rate transfer than the standard parameterization, with a wider shared range of high performing rates across widths. These results support tuning on smaller models as a practical approach to reducing the hyperparameter search cost of RL post-training.

</details>

---

### [[20_Research/Papers/强化学习/Auditing_a_Learned_Simulator_for_Legged_Robots_The_Robotic_World_Model_on_ANYmal_D|Auditing a Learned Simulator for Legged Robots: The Robotic World Model on ANYmal D]]

![[assets/2611.23118_figure.png|800]]

- **arXiv**: [2611.23118](https://arxiv.org/abs/2611.23118)
- **PDF**: https://arxiv.org/pdf/2611.23118
- **详细分析**: [[20_Research/Papers/强化学习/Auditing_a_Learned_Simulator_for_Legged_Robots_The_Robotic_World_Model_on_ANYmal_D|Auditing a Learned Simulator for Legged Robots: The Robotic World Model on ANYmal D]]
- **作者**: Joyjeet Singh
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 世界模型, 具身智能, 强化学习
- **相关性评分**: 3.42（加权：具身智能 0.6，强化学习 0.16，世界模型 1.16，机器人 1.5）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《Auditing a Learned Simulator for Legged Robots: The Robotic World Model on ANYmal D》归入 机器人、世界模型、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、世界模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A legged robot can learn to walk inside a learned simulator: a neural network that predicts the robot's next state and is run forward on its own predictions. They are usually trained and checked one step ahead, although a policy uses them for a hundred steps or more. We audit one published system end to end, without a GPU: the dynamics model of the Robotic World Model (RWM) for the ANYmal D quadruped, and the uncertainty estimate of its follow-up, RWM-U. We rebuilt the model to match the released code's outputs, losses and gradients exactly, measured 101 trained simulators, 200 compressed copies and 38 simulators of three other architectures, and trained policies inside simulators that we tested in a hand-built MuJoCo model of the robot. Training on the model's own rollouts beat one-step training at 368 steps on all ten held-out episodes (registered), although one-step training was better one step ahead. One-step checks therefore misjudge design choices: pruning 30% of the weights kept 90% of the model's skill one step ahead and 39% at 2 s. Ensemble disagreement ranked rollout error well (Spearman +0.90 at 100 steps), yet covered 4.6% of outcomes at one sigma, against 68% for a calibrated estimate, as each network's own variance collapses under the implemented loss. Two checks that need no recorded future ranked some pools of simulators well, but neither was shown better than 8-step error in a primary test. At the robot level, accuracy has not predicted walking: all 18 fine-tuned copies we tested predicted better than the released model one and eight steps ahead, yet 13 gave failing policies, and registered tests of whether any check ranks simulators by their policies were not settled. In a secondary test, running the authors' policy inside each simulator ranked them well. We also report nine of our own claims that we withdrew. Scope: one robot, one gait, simulated data, no hardware.

</details>

---
