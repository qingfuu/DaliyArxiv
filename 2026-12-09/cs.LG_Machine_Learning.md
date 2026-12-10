# cs.LG | Machine Learning | 2026-12-09

#arxiv #ComputerScience

**论文数**: 9

### [[20_Research/Papers/具身智能/Adaptive_Behavioral_Foundation_Models_Continual_Training_from_Reward-Free_Experience|Adaptive Behavioral Foundation Models: Continual Training from Reward-Free Experience]]

![[assets/2612.13513_figure.png|800]]

- **arXiv**: [2612.13513](https://arxiv.org/abs/2612.13513)
- **PDF**: https://arxiv.org/pdf/2612.13513
- **详细分析**: [[20_Research/Papers/具身智能/Adaptive_Behavioral_Foundation_Models_Continual_Training_from_Reward-Free_Experience|Adaptive Behavioral Foundation Models: Continual Training from Reward-Free Experience]]
- **作者**: Akash Karthikeyan, Tianwei Ni, Pierre-Luc Bacon
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.9，大模型 0.1，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Adaptive Behavioral Foundation Models: Continual Training from Reward-Free Experience》归入 具身智能、机器人、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MBRL, Meta-RL, ODRL, OGBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Behavioral foundation models (BFMs) learn general-purpose policies and successor features from reward-free offline data, enabling agents to retrieve a policy for a given reward function without additional learning or planning. However, this policy can fail when test-time dynamics differ from those seen during pretraining. Memory-based approaches address this mismatch through in-context learning without updating model parameters. We study reward-free continual training for adaptation to unseen dynamics within a limited online interaction budget. We introduce AdaBFM, which frames pretraining as learning an adaptive prior distribution over test-time dynamics. At test time, it adapts this prior through continual fine-tuning on reward-free online experience. The zero-shot policy is conditioned on causal memory and a belief over successor ensemble members, allowing it to adapt as evidence accumulates, while predicted reductions in successor-belief entropy guide the collection of task-compatible experience for continual training. We evaluate AdaBFM across 38 navigation, locomotion, and manipulation configurations under unseen dynamics, including humanoid motion tracking and continually changing PointMaze dynamics. AdaBFM or its variant without explicit context learning achieves the highest mean performance in 28/38 configurations in the zero-shot setting and 30/38 after reward-free continual training.

</details>

---

### [[20_Research/Papers/具身智能/Execution-Constrained_Action-Chunk_Learning_for_Few-Episode_Quadruped_Locomotion_Adaptation|Execution-Constrained Action-Chunk Learning for Few-Episode Quadruped Locomotion Adaptation]]

![[assets/2612.13137_first_page.png|800]]

- **arXiv**: [2612.13137](https://arxiv.org/abs/2612.13137)
- **PDF**: https://arxiv.org/pdf/2612.13137
- **详细分析**: [[20_Research/Papers/具身智能/Execution-Constrained_Action-Chunk_Learning_for_Few-Episode_Quadruped_Locomotion_Adaptation|Execution-Constrained Action-Chunk Learning for Few-Episode Quadruped Locomotion Adaptation]]
- **作者**: Yumu Wang
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 4.32（加权：具身智能 2.7，强化学习 0.36，世界模型 0.16，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Execution-Constrained Action-Chunk Learning for Few-Episode Quadruped Locomotion Adaptation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Frozen quadruped locomotion stacks fail at localized contact phases under unmodeled terrain or payload mismatch. Adapting them on-site within 4-12 episodes via flat residual reinforcement learning (RL) perturbs Generation-0 behavior, triggers actuator slew limits, and breaks execution-attribution consistency and auditability under runtime safety filtering. We separate this problem into two layers. The shared EC-Chunk interface provides controller-specific event-aligned action topologies, semi-Markov elapsed-time discounting, zero-residual Generation-0 equivalence, physical-box and causal slew/safety projection, and a five-stage controller-consumption witness chain. Atop it, EC-SCAC is a structured off-policy learner, compared as complete learning packages against flat TD3 and an on-policy proximal learner (Online-Chunk-PPO). On a simulated Unitree AS2 in Isaac Sim, EC-SCAC adapts a neural policy across physics solvers and a 5.5 kg load (+120.58 return gain) and lowers paired training trunk slew clipping from 18.9% to 0.08% on non-uniform stairs. Across 1,801 newly captured MPC-MR blind-stair and compound-campaign episodes, holdout trunk slew clipping is 0.0% versus 32.2%-42.0% for flat TD3. Online-Chunk-PPO leads on a [6, 5] stair, whereas EC-SCAC leads on a [6, 1] stair and, under an unmodeled 2.0 kg load, maintains observed mean progress ($Δ_{\mathrm{int}}=0.00$) where fixed calibrations fail.

</details>

---

### [[20_Research/Papers/具身智能/RAEM_Retrieval-Aware_Episodic_Memory_with_Hindsight_Credit_Assignment_for_Long-Horizon_Robotic_Manipulation|RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation]]

![[assets/2612.12668_figure.png|800]]

- **arXiv**: [2612.12668](https://arxiv.org/abs/2612.12668)
- **PDF**: https://arxiv.org/pdf/2612.12668
- **详细分析**: [[20_Research/Papers/具身智能/RAEM_Retrieval-Aware_Episodic_Memory_with_Hindsight_Credit_Assignment_for_Long-Horizon_Robotic_Manipulation|RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation]]
- **作者**: Deshu Chen, Yuchen Liu, Xigui Li, Chao Qu, Yuan Qi
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 2.92（加权：具身智能 1.5，强化学习 0.36，世界模型 0.16，机器人 0.9）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-horizon manipulation requires acting on information that is no longer visible in the current observation. We study episodic memory for hierarchical vision-language-action policies, in which a high-level model retains keyframes and retrieves them for later decisions. Prior systems organize memory as a flat buffer and use task-agnostic heuristics to decide what to store, without considering whether a frame will later be useful. We present RAEM (Retrieval-Aware Episodic Memory), built on two ideas. First, keyframe images remain the primary episodic evidence, while policy-generated labels and fixed text and visual representations form a lightweight semantic index that consolidates frames by meaning rather than temporal proximity and retrieves relevant images on demand; capacity-based eviction bounds the bank. Second, we formulate keyframe write and release decisions as reinforcement learning actions. An RL hindsight reward retroactively credits a write when its stored frame is retrieved in a successful later segment, while a storage cost encourages selective retention. We evaluate RAEM on two benchmarks with complementary long-horizon memory demands: RoboMemArena contains 26 tasks across four memory-dependent categories, while RoboMME standardizes 16 tasks spanning temporal, spatial, object, and procedural memory. The complete system improves over the strongest benchmark baselines: it achieves 50.0% TSR / 63.1% CSR versus 38.5% / 55.2% on RoboMemArena, and 41.63% versus 29.00% under SimpleSG and 60.00% versus 42.38% under GroundedSG on RoboMME. On RoboCerebra, it further raises average success from 16.55% to 25.43%. Under matched comparison settings, our method outperforms symbolic and context-integrated perceptual-memory baselines.

</details>

---

### [[20_Research/Papers/强化学习/Beyond_Pooled_Corruption_Scores_A_Frozen-Support_Audit_for_Offline_Reinforcement_Learning|Beyond Pooled Corruption Scores: A Frozen-Support Audit for Offline Reinforcement Learning]]

![[assets/2612.12125_first_page.png|800]]

- **arXiv**: [2612.12125](https://arxiv.org/abs/2612.12125)
- **PDF**: https://arxiv.org/pdf/2612.12125
- **详细分析**: [[20_Research/Papers/强化学习/Beyond_Pooled_Corruption_Scores_A_Frozen-Support_Audit_for_Offline_Reinforcement_Learning|Beyond Pooled Corruption Scores: A Frozen-Support Audit for Offline Reinforcement Learning]]
- **作者**: Yi Liu
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《Beyond Pooled Corruption Scores: A Frozen-Support Audit for Offline Reinforcement Learning》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：D4RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Corruption-robust offline reinforcement learning is commonly evaluated by policy return or pooled corruption ranking. These summaries do not reveal where a method intervenes relative to behavior support. This matters because rare clean transitions provide state-action coverage, while corruption in dense regions can be easy to fit and receive little suppression. We introduce frozen-support auditing, a controlled protocol that estimates behavior support before corruption, holds the perturbation multiset fixed, and measures rare-clean false intervention, dense-corrupt recall, and support-matched ranking. Across three datasets from the Datasets for Deep Data-Driven Reinforcement Learning (D4RL) benchmark, moving reward corruption toward dense support increases pooled area under the receiver operating characteristic curve (AUC) in all nine paired task--corruption units while decreasing dense-corrupt recall in all nine. With scores calibrated separately in each placement arm, recall falls by 5.0 percentage points at a fixed 10\% rare-clean false-intervention rate. The dense-corrupt miss persists across intervention budgets, a cross-fitted behavior-likelihood support estimator, and support-preserving action corruption. Huber attenuation in robust implicit Q-learning (RIQL) and reward Gaussian attenuation in Robust Decision Transformer (RDT) exhibit the same allocation imbalance. A calibration decomposition isolates an additional rare-clean cost from arm-specific normalization, while Bellman probes connect rare-clean removal to coverage loss and dense-corrupt retention to bias. Frozen-support auditing turns corruption evaluation from a pooled ranking test into a coverage-aware operating-point analysis.

</details>

---

### [[20_Research/Papers/强化学习/Kinodynamic_Motion_Diffusion_via_Temporal-Difference_Learning|Kinodynamic Motion Diffusion via Temporal-Difference Learning]]

![[assets/2612.12040_first_page.png|800]]

- **arXiv**: [2612.12040](https://arxiv.org/abs/2612.12040)
- **PDF**: https://arxiv.org/pdf/2612.12040
- **详细分析**: [[20_Research/Papers/强化学习/Kinodynamic_Motion_Diffusion_via_Temporal-Difference_Learning|Kinodynamic Motion Diffusion via Temporal-Difference Learning]]
- **作者**: Firas Al-Hafez, Matteo Pirotta, Jan Peters, Alessandro Lazaric
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型, 强化学习
- **相关性评分**: 2.02（加权：具身智能 0.6，强化学习 0.16，世界模型 0.56，机器人 0.7）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Kinodynamic Motion Diffusion via Temporal-Difference Learning》归入 机器人、具身智能、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：GCRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autoregressive motion diffusion models act as kinematic world models, typically controlled through in-distribution conditioning such as a future pose of the same recorded trajectory. Such models must generalise to compose motions that do not appear together in one demonstration, and their plans ignore what a robot can execute. We introduce Temporal-Difference Motion Diffusion (TD-MD), which treats the world model as the transition of a goal-conditioned decision problem. Recorded motion provides reward only for goals that a clip itself reaches, and TD learning propagates this reward to the rest of the state space. The resulting value function steers the world model towards goals far beyond its prediction window, through its conditioning and through Rolling Value Guidance, a value-gradient step on its noisy frames. Since the value function carries the horizon, the world model can be small. Our kinematic world model, F$^2$OMO, has a fifth of the parameters of the state-of-the-art planner Ardy and 20 times lower latency, at comparable motion quality. Placing a whole-body tracker and the robot's physics inside the transition makes planning kinodynamic, since the value function is then learned on what the robot executes rather than on the generated plan. With start and goal drawn independently from BONES, a simulated Unitree G1 humanoid reaches 94.6% of the goals on flat ground within 10 cm and $10^\circ$ and 85.7% within 5 cm and $5^\circ$, against 85.0% and 54.6% for closed-loop Ardy with the same tracker. The gain holds across three trackers of different quality, and the method also learns to avoid obstacles in two furnished rooms and transfers to the real robot.

</details>

---

### [[20_Research/Papers/强化学习/Plausible_Biomolecular_Structure_Prediction_via_Physics-informed_Reinforcement_Learning|Plausible Biomolecular Structure Prediction via Physics-informed Reinforcement Learning]]

![[assets/2612.11813_figure.png|800]]

- **arXiv**: [2612.11813](https://arxiv.org/abs/2612.11813)
- **PDF**: https://arxiv.org/pdf/2612.11813
- **详细分析**: [[20_Research/Papers/强化学习/Plausible_Biomolecular_Structure_Prediction_via_Physics-informed_Reinforcement_Learning|Plausible Biomolecular Structure Prediction via Physics-informed Reinforcement Learning]]
- **作者**: Tai Dang, Hieu Tran, Long-Hung Pham, Sang T. Truong, Edward A Pham, Jeffrey S. Glenn, Thang Luong
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《Plausible Biomolecular Structure Prediction via Physics-informed Reinforcement Learning》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：FoldBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The latest advances of diffusion models in biomolecular structure prediction are still based on distance-based supervised training without adequately accounting for physically plausible interactions needed for real-world drug discovery. We introduce $\mathit{\boldsymbolπ\text{-Fold}}$, a novel physics-informed policy-based folding approach that augments reinforcement learning with physics-aware scoring functions for training biomolecular diffusion models. Specifically, we fine-tune co-folding models using Group Relative Policy Optimization and explicit physics-based rewards such as Rosetta all-atom energy, AutoDock Vina binding affinity, and ligand strain energy. Crucially, we demonstrate that these physics-based priors translate to enhanced performance on critical downstream prediction tasks. $\mathit{\boldsymbolπ\text{-Fold}}$ achieves state-of-the-art results on SKEMPI for protein--protein mutation effects, CASP16 and OpenFE for protein--ligand binding affinities, Run-N-Poses for ligand geometric validity and interface quality across diverse structural fidelity metrics. On FoldBench, $\mathit{\boldsymbolπ\text{-Fold}}$ achieves the best overall MolProbity score of 1.34, halving steric clashes and nearly eliminating rotamer outliers. Human evaluation further confirms that $\mathit{\boldsymbolπ\text{-Fold}}$ generates structures that are meaningful for downstream drug discovery applications.

</details>

---

### [[20_Research/Papers/世界模型/Scaling_Quadruped_World_Models_A_120-Million-Parameter_Predictive_Model_of_the_Unitree_Go2|Scaling Quadruped World Models: A 120-Million-Parameter Predictive Model of the Unitree Go2]]

![[assets/2612.11790_figure.png|800]]

- **arXiv**: [2612.11790](https://arxiv.org/abs/2612.11790)
- **PDF**: https://arxiv.org/pdf/2612.11790
- **详细分析**: [[20_Research/Papers/世界模型/Scaling_Quadruped_World_Models_A_120-Million-Parameter_Predictive_Model_of_the_Unitree_Go2|Scaling Quadruped World Models: A 120-Million-Parameter Predictive Model of the Unitree Go2]]
- **作者**: Ramakrishna Kompella
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 强化学习
- **相关性评分**: 3.72（加权：具身智能 1.5，强化学习 0.16，世界模型 0.96，机器人 1.1）
- **关联关键词**: WorldModel

#### 研究背景与动机

《Scaling Quadruped World Models: A 120-Million-Parameter Predictive Model of the Unitree Go2》归入 具身智能、机器人、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

How do model size and training exposure affect a quadruped world model's ability to forecast motion from joint commands? We train five recurrent predictors of the Unitree Go2, spanning 8--120 million per-step parameters and four budgets of 0.36--2.88 billion sampled transitions. All 20 checkpoints forecast 30 proprioceptive channels on the same 24,576 held-out simulation windows, given the recorded commands and terrain scans. With size $n$ in units of 30M parameters and exposure $d$ in billions of transitions, three-second normalized error follows $0.202 + 0.00775 n^{-0.863} + 0.229 d^{-0.246}$ over this grid. Withholding the final exposure doubling gives a mean relative prediction discrepancy of 2.9%, compared with 7.4% for carrying forward the preceding scores. The final doubling reduces error at 120M from 0.401 to 0.364. Removing the scan yields a 119.7M-parameter model that can forecast from proprioception and commands alone. Updating its input projection improves one-second error on held-out flat ground from 0.831 to 0.613. At three seconds the corresponding errors are 0.948 and 1.009. We then replay the joint targets recorded on one physical Go2. Across nine stock-controller traces, the 8M and 120M adapted models achieve joint-angle errors of 0.057 and 0.064 rad, respectively, compared with 0.059 rad for MuJoCo with recorded gains. On the four 0.5 m/s trials the ordering changes to 0.051, 0.046 and 0.073 rad. The sweep quantifies scaling under recorded terrain information; the physical trials measure how sensor-only forecasts transfer under specific controller commands.

</details>

---

### [[20_Research/Papers/强化学习/OpenCDA-MARL_A_Unified_Benchmarking_Framework_for_Cooperative_Autonomous_Intersection_Management_with_Multi-Agent_Reinforcement_Learning|OpenCDA-MARL: A Unified Benchmarking Framework for Cooperative Autonomous Intersection Management with Multi-Agent Reinforcement Learning]]

![[assets/2612.11749_figure.png|800]]

- **arXiv**: [2612.11749](https://arxiv.org/abs/2612.11749)
- **PDF**: https://arxiv.org/pdf/2612.11749
- **详细分析**: [[20_Research/Papers/强化学习/OpenCDA-MARL_A_Unified_Benchmarking_Framework_for_Cooperative_Autonomous_Intersection_Management_with_Multi-Agent_Reinforcement_Learning|OpenCDA-MARL: A Unified Benchmarking Framework for Cooperative Autonomous Intersection Management with Multi-Agent Reinforcement Learning]]
- **作者**: Lihao Guo, Louis Liu, Jiahao Tang, Bo Liu, Siyang Cao
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.62（加权：大模型 0.5，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《OpenCDA-MARL: A Unified Benchmarking Framework for Cooperative Autonomous Intersection Management with Multi-Agent Reinforcement Learning》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：DRL, MARL, Non-MARL, OpenCDA-MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Single-vehicle autonomy remains constrained by perception errors and uncoordinated maneuvers, resulting in avoidable collisions and throughput losses at intersections. Cooperative Driving Automation (CDA) offers substantial gains, yet fragmented toolchains hinder progress: industry develops closed systems, while academic studies rely on simplified simulators that lack realistic dynamics. We introduce OpenCDA-MARL, an open-source extension of OpenCDA that transforms the high-fidelity CARLA simulator into a unified benchmarking platform for autonomous intersection management (AIM). The framework provides a modular multi-agent reinforcement learning (MARL) API enabling reproducible training and comparison of cooperative policies under identical physical conditions. Key innovations include: (1) a 43-dimensional TTC-augmented observation model providing proactive collision awareness via physics-based trajectory prediction; (2) a cooperative yielding reward that incentivizes speed reduction when neighboring vehicles face collision risk; and (3) an LSTM-based multi-agent context encoder that captures spatiotemporal traffic interactions using distance-sorted agent sequences. OpenCDA-MARL includes rule-based, behavior, and vanilla agents, along with MARL baselines (MATD3, MADQN, MAPPO, MASAC) implemented under centralized training with decentralized execution. Evaluations using standardized metrics show that MASAC achieves perfect success at light traffic and maintains strong performance under heavy congestion (300 vph), substantially outperforming rule-based baselines. OpenCDA-MARL provides datasets, training scripts, and evaluation protocols to accelerate reproducible research toward safe and scalable CDA systems. Code is available at https://github.com/radar-lab/OpenCDA-MARL.

</details>

---

### [[20_Research/Papers/世界模型/Continual_World_Models_with_Historical_Distribution_Regularization|Continual World Models with Historical Distribution Regularization]]

![[assets/2612.11736_figure.png|800]]

- **arXiv**: [2612.11736](https://arxiv.org/abs/2612.11736)
- **PDF**: https://arxiv.org/pdf/2612.11736
- **详细分析**: [[20_Research/Papers/世界模型/Continual_World_Models_with_Historical_Distribution_Regularization|Continual World Models with Historical Distribution Regularization]]
- **作者**: Weizhi Nie, Weijie Wang, Hui Wang, Yuting Su
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: WorldModel

#### 研究背景与动机

《Continual World Models with Historical Distribution Regularization》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A world model trained once may need to absorb later observations without access to its original training records. Doing so can alter its latent dynamics and observation model, and with them its earlier predictions. We study this setting using a shared neural state-space model that generates observations, evolves latent states, and predicts outcomes. Continual parameter integration (CPI) maintains a distribution over the global parameters and constrains each update by the preceding distribution. Feature-wise likelihoods admit changing sets of measured variables; record-specific latent states are temporary. We evaluate four learning stages on longitudinal MIMIC-IV records and static Nomao records, alongside a known-state simulator. Across five seeds, final MIMIC-IV mortality AUROC rises from 0.5704 with sequential fine-tuning to 0.5898 with CPI. Under a Nomao schema with no field common to every batch, completion RMSE falls from 0.8774 to 0.8488. The gains do not extend to every task: specialist predictors lead on several comparisons, clinical forecasting does not improve over fine-tuning, and some historical state probes worsen. Tests at each checkpoint separate final accuracy, retention, and positive backward transfer.

</details>

---
