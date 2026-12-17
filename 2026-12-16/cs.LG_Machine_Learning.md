# cs.LG | Machine Learning | 2026-12-16

#arxiv #ComputerScience

**论文数**: 7

### [[20_Research/Papers/强化学习/Weight-Space_In-Context_Reinforcement_Learning|Weight-Space In-Context Reinforcement Learning]]

![[assets/2612.24990_first_page.png|800]]

- **arXiv**: [2612.24990](https://arxiv.org/abs/2612.24990)
- **PDF**: https://arxiv.org/pdf/2612.24990
- **详细分析**: [[20_Research/Papers/强化学习/Weight-Space_In-Context_Reinforcement_Learning|Weight-Space In-Context Reinforcement Learning]]
- **作者**: Dan Qiao
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.22（加权：大模型 0.1，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Weight-Space In-Context Reinforcement Learning》归入 强化学习、世界模型、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ICRL, Meta-RL, Meta-World, RL-ICRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Supervised in-context reinforcement learning (ICRL) agents--such as Algorithm Distillation (AD), Decision-Pretrained Transformers (DPT), and Recurrent Algorithm Distillation (RAD)--invoke a sequence model at every control step, even when consecutive actions rely on the same task information. We ask what happens when a context model trained purely on offline action trajectories produces an executable policy in weight space rather than a single action, and how long that policy can act independently between refreshes. In Weight-Space In-Context Reinforcement Learning, a frozen experience encoder maps raw interaction history (s,a,r) into the parameters of a lightweight native MLP policy--unifying Folded Concat, Foldable FiLM, and Residual Full-Weight Linear Hypernetworks without critics or saved teacher weights. Across 135 sealed unseen tasks in three continuous-control suites (5 meta-seeds), Periodic FiLM outperforms matched Action-DPT while achieving 47x-60x faster serial control (24x-44x including simulation), and also exceeds Streaming DPT, RAD (32x-38x faster serial control), Action-AD, and multi-task BC; on Meta-World ML1 reach-v3 (50 unseen goals), Frozen FiLM reaches 53.0% success versus 37.7% for RAD and 32.3% for DPT. We further uncover two surprising empirical phenomena: (i) optimal refresh frequency reverses across regimes--a single update suffices on stationary HalfCheetah-Dynamics, whereas frequent updates are vital for sparse-reward exploration; and (ii) Offline Likelihood-Control Misalignment, whereby standard validation-NLL checkpoint selection reverses the ranking between a full-weight generator and Action-DPT on HalfCheetah-Velocity. Finally, generated native policies initialize unmodified online PPO directly with zero extra distillation, beating post-hoc DPT distillation on all four continuation suites.

</details>

---

### [[20_Research/Papers/世界模型/Resolving_Rotational_Ambiguity_in_JEPA_World_Models_with_Anisotropic_Predictors|Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors]]

![[assets/2612.24874_first_page.png|800]]

- **arXiv**: [2612.24874](https://arxiv.org/abs/2612.24874)
- **PDF**: https://arxiv.org/pdf/2612.24874
- **详细分析**: [[20_Research/Papers/世界模型/Resolving_Rotational_Ambiguity_in_JEPA_World_Models_with_Anisotropic_Predictors|Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors]]
- **作者**: Carmen Wang, Xin Gao
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: Agent, WorldModel, ComputerVision

#### 研究背景与动机

《Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Machine Learning 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Joint-Embedding Predictive Architectures (JEPAs) learn latent world models, yet dense predictors and isotropic regularizers absorb arbitrary rotations, leaving physical factors entangled. Recovering one factor per coordinate therefore requires both the right subspace and basis. To fix the basis without adding parameters or raising linear predictive risk, we introduce a closed-form anisotropic predictor (AP-JEPA). Its loss provably splits into a rotation-invariant dense-predictor term that selects the subspace and a cross-talk term that aligns coordinates with factors of distinct timescales. However, nonlinear encoders can still fill this subspace with spurious features, such as squares of slow factors. We characterize when whitening and SIGReg prevent this and propose PairSIGReg to jointly regularize consecutive embeddings, recovering the factor subspace for any distinct timescale spectrum. Across six dynamical and image benchmarks, AP-JEPA with PairSIGReg raises average mean correlation coefficient (MCC) from $.636$ to $.778$ while achieving the highest linear readout ($R^2=.902$). Because cross-talk decouples from the subspace, minimizing it in closed form on frozen I-JEPA and V-JEPA preserves linear readout and lifts single-coordinate $R^2$ from~$.10$ to~$.81$. Finally, adding these terms to the LeWM world model improves both its native MCC and its goal-image planning success.

</details>

---

### [[20_Research/Papers/世界模型/CoFa-Plan_Compact_Factorized_World_Models_for_Generative_Visual_Planning|CoFa-Plan: Compact Factorized World Models for Generative Visual Planning]]

![[assets/2612.24422_figure.jpg|800]]

- **arXiv**: [2612.24422](https://arxiv.org/abs/2612.24422)
- **PDF**: https://arxiv.org/pdf/2612.24422
- **详细分析**: [[20_Research/Papers/世界模型/CoFa-Plan_Compact_Factorized_World_Models_for_Generative_Visual_Planning|CoFa-Plan: Compact Factorized World Models for Generative Visual Planning]]
- **作者**: Yilun Wu, Yunjian Zhang, Aobo Li, Mu-Jiang-Shan Wang, Mikael Gidlund, Hong-Yu An
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.12（加权：强化学习 0.16，世界模型 0.96）
- **关联关键词**: Agent, WorldModel, ComputerVision

#### 研究背景与动机

《CoFa-Plan: Compact Factorized World Models for Generative Visual Planning》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PhyDNet, PlaNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Visual goal-conditioned planning depends on the state used for subsequent prediction and action construction. We present CoFa-Plan, a factorized world model and generative planner that carries physical corrections and predicted action consequences into subsequent computation. Training uses physical labels for configuration, dynamics, and relations. At deployment,the planner uses RGB observations, a goal image, and executed actions. Correction writeback retains jointly adjusted configuration, relations, and dynamics offsets in the recurrent state. Predicted-state decoding constructs each action chunk from the preceding chunk's predicted arrival state toward the next generated waypoint. We derive a weighted error decomposition for physical projection and test writeback under both training and rollout interventions. On shared Reacher paths, decoding each action chunk from its predicted arrival state raised selected-candidate success from 70% to 96% across two additional planner initializations. The compact system achieves 98.43% mean success across four environments and three independent training runs with approximately 6.6 million deployed parameters. On 250 long-horizon Cube-double tasks, the Large configuration achieves 81.2% success with a 53.22ms median end-to-end latency of a warmed first planning call.

</details>

---

### [[20_Research/Papers/强化学习/Online_reinforcement_learning_of_a_flow-matching_prior_for_generative_aerodynamic_design_of_an_eVTOL|Online reinforcement learning of a flow-matching prior for generative aerodynamic design of an eVTOL]]

![[assets/2612.23778_figure.png|800]]

- **arXiv**: [2612.23778](https://arxiv.org/abs/2612.23778)
- **PDF**: https://arxiv.org/pdf/2612.23778
- **详细分析**: [[20_Research/Papers/强化学习/Online_reinforcement_learning_of_a_flow-matching_prior_for_generative_aerodynamic_design_of_an_eVTOL|Online reinforcement learning of a flow-matching prior for generative aerodynamic design of an eVTOL]]
- **作者**: Xike Zhang, Yi Chen, Menghua Duan, Lei Chen, Kecheng Xu, Hao Li, Jun Yang
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.22（加权：大模型 0.1，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Online reinforcement learning of a flow-matching prior for generative aerodynamic design of an eVTOL》归入 强化学习、世界模型、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The aerodynamic design of electric vertical take-off and landing (eVTOL) aircraft is characterized by a high-dimensional design space and costly numerical analysis. Pure reinforcement learning must explore this space from an uninformative initial policy, whereas an offline generative model cannot acquire new aerodynamic information beyond its training data. This work combines the two paradigms by pretraining a flow-matching model on feasible airframe designs and subsequently fine-tuning its design distribution through online reinforcement learning. Online learning treats a complete airframe as a single-step action, with the multiple reference frame quasi-steady vortex lattice method (MRF-VLM) in VSPAERO returning a reward signal. To handle tight black-box evaluation budgets and heavy-tailed reward outliers without fitting a value function, this study proposes a bounded advantage-weighted flow-matching update (Bounded-AWR) that retains deterministic flow-matching sampling while preventing weight collapse onto isolated outliers. Under an equal online evaluation budget, time-accurate unsteady vortex lattice method (UVLM) evaluations show that Bounded-AWR raises the mean unsteady lift-to-drag ratio of generated airframes from 22.76 for the pretrained prior to 65.25, surpassing five competing online update methods. Across a common set of candidate configurations, MRF-VLM and UVLM reach 84.3% pairwise rank agreement with a top-quartile selection-induced performance loss of 1.33, confirming that low-fidelity feedback reliably guides global distribution shift. Within high-performing subsets, however, declining rank agreement and rising selection loss identify the local reliability boundary of low-fidelity training.

</details>

---

### [[20_Research/Papers/强化学习/A_lag-variance_criterion_for_target_network_shaping_From_linear_critic-target_dynamics_to_deep_reinforcement_learning|A lag-variance criterion for target network shaping: From linear critic-target dynamics to deep reinforcement learning]]

![[assets/2612.23064_first_page.png|800]]

- **arXiv**: [2612.23064](https://arxiv.org/abs/2612.23064)
- **PDF**: https://arxiv.org/pdf/2612.23064
- **详细分析**: [[20_Research/Papers/强化学习/A_lag-variance_criterion_for_target_network_shaping_From_linear_critic-target_dynamics_to_deep_reinforcement_learning|A lag-variance criterion for target network shaping: From linear critic-target dynamics to deep reinforcement learning]]
- **作者**: Hai-Feng Tang, Bin Zhou, Zhao-Yan Li
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.92（加权：强化学习 1.76，世界模型 0.16）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《A lag-variance criterion for target network shaping: From linear critic-target dynamics to deep reinforcement learning》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Target networks stabilize bootstrapped reinforcement learning, but standard exponential moving average (EMA) updates use a single rate to control both tracking lag and disturbance transmission. We study a filtered lead-lag (FLL) family with an explicit lead gain and formulate a lag-variance criterion combining drift tracking error with disturbance transmission. For sinusoidal drift, the objective is strictly convex under nondegenerate conditions. For fixed spectral shapes with power away from DC, we derive an analytical gain law with three regimes: maximum admissible lead under weak disturbance, an interior gain at intermediate levels, and the base EMA when disturbance dominates. We also derive explicit coefficients for white disturbances. Then we evaluate these predictions using coupled linear analysis, detached replay without learning feedback, and calibrated twin delayed deep deterministic policy gradient (TD3) interventions. An oracle gain sweep reduced the coupled spectral radius in 99.6% of 1500 synthetic systems. Return comparisons showed no consistent advantage for safeguarded FLL over EMA matched in nominal DC delay. These results provide a spectral framework for analyzing and selecting target network updates.

</details>

---

### [[20_Research/Papers/强化学习/Deep_Reinforcement_Learning_Based_Coordinated_TDMA_for_IEEE_802.11bn_(Wi-Fi_8)|Deep Reinforcement Learning Based Coordinated TDMA for IEEE 802.11bn (Wi-Fi 8)]]

![[assets/2612.23046_figure.png|800]]

- **arXiv**: [2612.23046](https://arxiv.org/abs/2612.23046)
- **PDF**: https://arxiv.org/pdf/2612.23046
- **详细分析**: [[20_Research/Papers/强化学习/Deep_Reinforcement_Learning_Based_Coordinated_TDMA_for_IEEE_802.11bn_(Wi-Fi_8)|Deep Reinforcement Learning Based Coordinated TDMA for IEEE 802.11bn (Wi-Fi 8)]]
- **作者**: Seungmin Lee, Changmin Lee, Si-Chan Noh, Joonsoo Lee
- **cs 子类**: cs.LG, cs.NI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.52（加权：强化学习 1.36，世界模型 0.16）
- **关联关键词**: RL, ComputerVision

#### 研究背景与动机

《Deep Reinforcement Learning Based Coordinated TDMA for IEEE 802.11bn (Wi-Fi 8)》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

IEEE 802.11bn proposes multi-access point coordination (MAPC) techniques to efficiently support next-generation applications requiring ultra high-reliability. Among these techniques, coordinated TDMA (Co-TDMA) has attracted attention for its simplicity and its effectiveness in reducing worst-case latency. However, the performance depends on how transmissions are scheduled within a transmission opportunity (TXOP). We propose an on-device online learning framework for Co-TDMA scheduling based on a memory- and compute-efficient DRL algorithm, combined with a reward design that regulates the latency-throughput trade-off. We demonstrate that the proposed approach reduces the worst-case latency of voice (VO) traffic in networks congested with video (VI) traffic, and analyze its impact on overlapping legacy networks.

</details>

---

### [[20_Research/Papers/强化学习/Stochastic_Entropy-Regularized_Deep_Reinforcement_Learning_for_TCP_Congestion_Control|Stochastic Entropy-Regularized Deep Reinforcement Learning for TCP Congestion Control]]

![[assets/2612.23002_figure.png|800]]

- **arXiv**: [2612.23002](https://arxiv.org/abs/2612.23002)
- **PDF**: https://arxiv.org/pdf/2612.23002
- **详细分析**: [[20_Research/Papers/强化学习/Stochastic_Entropy-Regularized_Deep_Reinforcement_Learning_for_TCP_Congestion_Control|Stochastic Entropy-Regularized Deep Reinforcement Learning for TCP Congestion Control]]
- **作者**: Mohammad Mosafer
- **cs 子类**: cs.LG, cs.NI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.92（加权：强化学习 1.76，世界模型 0.16）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《Stochastic Entropy-Regularized Deep Reinforcement Learning for TCP Congestion Control》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ASCRL, DRL, OpenGym。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Transmission Control Protocol (TCP) congestion control governs the allocation of shared network capacity among competing flows. Heuristic controllers such as New Reno, CUBIC, and BBR use fixed rules that can adapt suboptimally to dynamic network conditions. Existing deep reinforcement learning (DRL) controllers are adaptive but typically bootstrap value estimates with the deterministic Bellman backup, treating noisy future-value estimates as exact quantities. This paper proposes SER-DQN, a stochastic entropy-regularized deep Q-network with a multiplicative soft-diffusion bootstrap target. A Double-DQN action value provides a multiplicative gain on an entropy-softened state value, while a Brownian diffusion term is scaled by the value itself. This models value evolution as geometric Brownian motion, reflecting proportional rather than additive fluctuations in goodput and delay. We analytically characterize the resulting operator: its deterministic tabular form is a quadratic bootstrap with a stable fixed-point basin |Q| &lt; 1/(2 gamma) and an explicit divergence boundary. A slow soft-updated target network (tau = 0.005, every 20 episodes) further stabilizes the iteration. SER-DQN is implemented in ns-3 through OpenGym on a three-flow dumbbell topology and evaluated under a saturated-offer protocol against New Reno and CUBIC. The trained controller matches both baselines at 1.36 Mbps goodput, or 90.8% of the 1.5 Mbps bottleneck, with zero steady-state packet loss, while reducing mean round-trip time by 9.7% and the 95th percentile by 3.5% relative to CUBIC. Under bottleneck-capacity changes with equalized 10 Mbps offers, SER-DQN is the only tested controller to exploit an enlarged 4 Mbps bottleneck, re-converging within 6 s with zero losses.

</details>

---
