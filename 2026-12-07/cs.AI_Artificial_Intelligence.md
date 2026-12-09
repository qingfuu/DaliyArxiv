# cs.AI | Artificial Intelligence | 2026-12-07

#arxiv #ComputerScience

**论文数**: 27

### [[20_Research/Papers/强化学习/AOPSI_Assisted_On-Policy_Self-Improvement_for_World_Action_Models|AOPSI: Assisted On-Policy Self-Improvement for World Action Models]]

![[assets/2612.07980_figure.png|800]]

- **arXiv**: [2612.07980](https://arxiv.org/abs/2612.07980)
- **PDF**: https://arxiv.org/pdf/2612.07980
- **详细分析**: [[20_Research/Papers/强化学习/AOPSI_Assisted_On-Policy_Self-Improvement_for_World_Action_Models|AOPSI: Assisted On-Policy Self-Improvement for World Action Models]]
- **作者**: Jaden Park, Yiqun Mei, Yong Jae Lee, Shraman Pramanick
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 0.8（加权：具身智能 0.3，机器人 0.5）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《AOPSI: Assisted On-Policy Self-Improvement for World Action Models》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot learning relies heavily on expert demonstrations, which are costly to collect and often limited in diversity. Consequently, World Action Models (WAMs) trained on these demonstrations suffer from action-exposure bias: during closed-loop execution, deviations of predicted actions from expert actions shift the visited state distribution away from the training data, degrading subsequent predictions and compounding into task failure. To expose the policy to frequent state shifts and diverse failure modes during training, we construct a composite-task dataset in the RoboCasa simulation framework with denser object layouts and richer contact dynamics; however, these composite tasks lack expert trajectories. To enable training on this unannotated dataset, we propose Assisted On-Policy Self-Improvement (AOPSI), an iterative pipeline that collects successful rollouts without querying a human expert or a teacher model. In each round, we roll out the latest policy on the composite training tasks. For failed attempts, we use a predicate-language scene graph (SG) which encodes spatial relations and object states to diagnose the semantic failure and trigger an assistive action, after which the policy reattempts the task. Successful rollouts are appended to the training pool, increasing the diversity and exposing the model to states and physical interactions induced by its own execution. Under the same training budget as continued training on RoboCasa data, AOPSI improves success by 3.2 points on RoboCasa and 15.6 points on the first composite task, more than doubles full-composition success, and raises future-prediction PSNR by up to 3.56\,dB. We will release all code, data, and model checkpoints.

</details>

---

### [[20_Research/Papers/具身智能/Denoising_Predictive_Coding_End-to-End_Generative_World_Models|Denoising Predictive Coding: End-to-End Generative World Models]]

![[assets/2612.07941_figure.png|800]]

- **arXiv**: [2612.07941](https://arxiv.org/abs/2612.07941)
- **PDF**: https://arxiv.org/pdf/2612.07941
- **详细分析**: [[20_Research/Papers/具身智能/Denoising_Predictive_Coding_End-to-End_Generative_World_Models|Denoising Predictive Coding: End-to-End Generative World Models]]
- **作者**: Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 0.6，世界模型 1，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Denoising Predictive Coding: End-to-End Generative World Models》归入 世界模型、具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features fixed before the dynamics are learned. To address this, we propose Denoising Predictive Coding (DPC), which turns a video generative model into a Joint-Embedding Predictive Architecture (JEPA): its high-level representation is learned end to end by predictive coding with the denoising loss itself, the error in denoising future latents from past ones. On real-world driving and navigation, DPC improves over a frozen representation and deterministic prediction. DPC-WAM, our World-Action Model trained from scratch on 4,500 hours of robot data, is comparable to recent vision-language-action and world-action models with far fewer parameters.

</details>

---

### [[20_Research/Papers/大模型/No_Silver_Bullets_for_Top-Ranked_ARC-AGI-2_&_3_Agents|No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents]]

![[assets/2612.07885_first_page.png|800]]

- **arXiv**: [2612.07885](https://arxiv.org/abs/2612.07885)
- **PDF**: https://arxiv.org/pdf/2612.07885
- **详细分析**: [[20_Research/Papers/大模型/No_Silver_Bullets_for_Top-Ranked_ARC-AGI-2_&_3_Agents|No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents]]
- **作者**: Yi-Chia Chen, Simon Frieder
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习
- **相关性评分**: 0.8（加权：大模型 0.6，强化学习 0.2）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents》归入 大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We present a coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks of ARC Prize 2026, built on the open-source LLM Qwen3.8-Flash-Next and run without internet access on limited hardware and time. For ARC-AGI-2, independent agents construct and test transformation programs in separate workspaces, and a refiner inspects their solutions and revises candidate outputs. For ARC-AGI-3, test-time learning happens only through the context and the agent's own files: each agent tests hypotheses about a game's rules with short action batches and records confirmed rules, ruled-out hypotheses and reusable scripts in files that persist across context windows. No weights are trained on the test games, and there is no learned exploration policy. Both pipelines run on the Codex agent runtime. To deploy the 176B-parameter LLM alongside concurrent agent sessions, we combine expert pruning, three-bit expert quantization and quantization-aware distillation. We adapt SGLang to keep sparse-attention history in host memory and preserve session state across tool calls, reducing memory pressure and repeated prefill, and a speculative drafter trained on agent trajectories improves decoding throughput. A server-side trajectory recorder preserves exact token sequences and behavior probabilities, supporting distillation and offline reinforcement learning (RL) on trajectories from the deployed runtime. One selected submission per track uses RL-trained weights, loaded at start-up on ARC-AGI-2 and swapped in after six hours on ARC-AGI-3. Our highest-scoring submissions scored 87.22 on ARC-AGI-2 (four L4 GPUs, twelve hours) and 75.56 on ARC-AGI-3 (one RTX PRO 6000, nine hours) on the public leaderboards. Taken together, our results show that there is no silver bullet: top-ranked performance comes from many complementary design, inference and training choices, not from any single component.

</details>

---

### [[20_Research/Papers/大模型/Learned_Behavior_as_Ambient_Authority_Confining_Cross-Context_Disclosure_Drift_in_Self-Evolving_LLM_Agents|Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents]]

![[assets/2612.07857_first_page.png|800]]

- **arXiv**: [2612.07857](https://arxiv.org/abs/2612.07857)
- **PDF**: https://arxiv.org/pdf/2612.07857
- **详细分析**: [[20_Research/Papers/大模型/Learned_Behavior_as_Ambient_Authority_Confining_Cross-Context_Disclosure_Drift_in_Self-Evolving_LLM_Agents|Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents]]
- **作者**: Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah
- **cs 子类**: cs.AI, cs.CL, cs.CR, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.05（加权：大模型 1.05）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completion and nothing else, no data was poisoned, and yet agents that learned came to release more policy-denied data to requesters whose authorization context they had never learned from. On six open models from 7B to 32B parameters, six generations of learning multiplied these releases by 1.7 to 3.2, and 59% to 79% of the final increase was already there after the first consolidation into memory notes. We trace the increase to the missing scope. Each learned artifact can be bound to the policy key of the episode it came from (authenticated role, declared purpose, consent state); a derived artifact inherits the intersection of its parents' labels, and the selector filters by label before it ranks. At any key the agent never learned at, its prompt is then the pre-learning prompt by construction: confined agents matched the pre-learning agent in all 3,672 comparisons outside the learned keys. Switching the filter off with the learned libraries unchanged brought the increase back, and writing each artifact's scope into the prompt without enforcing it removed only 30% and 64% of it. Two preregistered studies (1,280 learning lineages) establish these results on two primary models; follow-up runs extend them to larger models and to real records from MIMIC-IV and the PKDD'99 bank data. Confinement gives up transfer of lessons across contexts: raw task completion was two to eight points lower than with unconfined learning. Counting only tasks completed without a denied release, confined learning did as well or better on both primary models.

</details>

---

### [[20_Research/Papers/大模型/Beyond_Pixels_Grounding_Video_World_Models_with_State-Centric_Information|Beyond Pixels: Grounding Video World Models with State-Centric Information]]

![[assets/2612.07837_figure.png|800]]

- **arXiv**: [2612.07837](https://arxiv.org/abs/2612.07837)
- **PDF**: https://arxiv.org/pdf/2612.07837
- **详细分析**: [[20_Research/Papers/大模型/Beyond_Pixels_Grounding_Video_World_Models_with_State-Centric_Information|Beyond Pixels: Grounding Video World Models with State-Centric Information]]
- **作者**: Alyx Liao, Vaclav Volhejn, Amelie Royer
- **cs 子类**: cs.AI, cs.CV
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 大模型
- **相关性评分**: 1.3（加权：大模型 0.1，世界模型 1，机器人 0.2）
- **关联关键词**: LLM, Robotics, RL

#### 研究背景与动机

《Beyond Pixels: Grounding Video World Models with State-Centric Information》归入 世界模型、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AlayaWorld, RocketSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Video world models are trained to predict future video frames from a stream of input actions, with the hope of unlocking fast, interactive and physics-accurate simulation environments from video data only. Many state-of-the-art world models rely on off-the-shelf VAE encoders of text-to-video generative models, thus inheriting from their ad-hoc latent space, which is also hard to interpret or control, and is not built with the task of world modeling in mind. In contrast, in settings where hard-coded physics simulations are standard (e.g., autonomous driving or robotics), world models often rely on explicit 3D, sensor information or dedicated logic engines. In this work, we study how explicit state information can be used alongside video data to unlock new properties of video world models: We first show that a modular training recipe enables improved efficiency. We also exploit the structure of the state space to infuse LLM priors during training as a form of data augmentation to correct policy bias or introduce novel actions. Second, we propose a dual-stream model where states and frames are noised separately, such that the model can also train on unpaired data: With only 10% of the clips paired and the rest video-only, it comes within 0.4 gFID of the fully paired model with the same state error. We show that modeling both the states and video streams jointly also induces a natural measure of uncertainty of the full world state, which may only be partially observable in the video. Finally, we design state-based metrics for the Rocket Science dataset to evaluate the world model's in-game physics understanding, and confirm our main findings on a second game, ViZDoom.

</details>

---

### [[20_Research/Papers/大模型/EMG_Towards_Expressive_and_Open-World_Multimodal_Scene_Graph_Generation|EMG: Towards Expressive and Open-World Multimodal Scene Graph Generation]]

![[assets/2612.07782_figure.png|800]]

- **arXiv**: [2612.07782](https://arxiv.org/abs/2612.07782)
- **PDF**: https://arxiv.org/pdf/2612.07782
- **详细分析**: [[20_Research/Papers/大模型/EMG_Towards_Expressive_and_Open-World_Multimodal_Scene_Graph_Generation|EMG: Towards Expressive and Open-World Multimodal Scene Graph Generation]]
- **作者**: Xuanming Cui, Chionh Wei Peng, Adriel Kuek, Ser Nam Lim
- **cs 子类**: cs.AI, cs.CV
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习
- **相关性评分**: 0.9（加权：大模型 0.7，强化学习 0.2）
- **关联关键词**: LLM, Multimodal, RL

#### 研究背景与动机

《EMG: Towards Expressive and Open-World Multimodal Scene Graph Generation》归入 大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Open-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Traditional video scene graphs remain largely constrained to single visual modality with close-world, low-level visual primitives, simplifying dynamic scenes into a flattened set of trivial triplets that fail to capture the rich information of real-world multimodal media. To overcome these limitations, we introduce the Expressive Multimodal Graph (EMG) generation task. EMG extracts structured, high-order knowledge such as named entities, conversations, claims, and events across real-world videos of various length. To allow for better expressiveness beyond flattened scene graphs, we build EMG as an expressive hierarchical graph, where nodes store entity attributes and encapsulate nested subgraphs for complex structures such as conversations and events. To benchmark this task, we curate EMG-5K, comprising 5K videos annotated with fine-grained EMGs via an agentic pipeline under automated quality verification, alongside EMG-score, a new metric that evaluates underlying semantic fidelity rather than recall-based metrics. Finally, we present StreamEMG, a Multimodal Large Language Model (MLLM)-based streaming architecture that scales to arbitrary video durations by iteratively updating an external graph memory, optimized via multi-turn reinforcement learning with dense per-step rewards. Built on this framework, our 2B StreamEMG achieves 23.6 EMG-score, outperforming zero-shot Qwen3.5-27B (5.3) by more than 4x, establishing a strong baseline towards realistic scene graph generation.

</details>

---

### [[20_Research/Papers/具身智能/LiteVA_A_Compact_Task-Conditioned_Vision-Action_Policy_for_Real-Time_Industrial_Manipulation|LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation]]

![[assets/2612.07734_figure.png|800]]

- **arXiv**: [2612.07734](https://arxiv.org/abs/2612.07734)
- **PDF**: https://arxiv.org/pdf/2612.07734
- **详细分析**: [[20_Research/Papers/具身智能/LiteVA_A_Compact_Task-Conditioned_Vision-Action_Policy_for_Real-Time_Industrial_Manipulation|LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation]]
- **作者**: Bo Zhan, Junhao Tan, Rouru Ruan, Heshuai Li, Dongxu Zhou, Liang Zhang, Zhijun Yang, Wenhai Hu, Weihao Yu
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.2（加权：具身智能 0.9，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DAM-VLA, PredVLA, ReactVLA, SmolVLA, TurboVLA, WorldVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalist vision-language-action (VLA) models scale to billions of parameters to support open-ended language grounding and cross-task transfer. In industrial workcells, however, an upstream scheduler already specifies the task, so this grounding is redundant and the controller only needs to map visual and proprioceptive observations to actions. We present LiteVA, a 9.54M-parameter task-conditioned vision-action policy that replaces free-form language with a canonical task ID and spends its capacity on perception and control. It couples a pretrained ConvNeXt V2 Atto encoder with prefix mixture-of-transformers fusion, flow-matching action chunks, and a learned proprioceptive source prior. On a frozen 500-case RoboTwin 2.0 suite, LiteVA reaches 78.5% success, 48.2 percentage points above SmolVLA's 30.3%, with 47$\times$ fewer parameters. The advantage carries over to a physical workcell: on four real-world manipulation tasks, LiteVA succeeds in 67 of 100 trials, against 50 for SmolVLA. The policy also fits an embedded budget: on a Jetson AGX Orin, a TensorRT build of the simulated-task checkpoint generates a 50-action chunk in 14.2 ms end to end, 8$\times$ faster than SmolVLA's 113.9 ms and within the 33.3 ms period of a 30 Hz controller. These results position compact, task-conditioned policies as a practical route to industrial manipulation.

</details>

---

### [[20_Research/Papers/大模型/UrbanAtlas_An_Agentic_Vision-Language_Model_for_Spatio-Temporal_Reasoning_in_Dynamic_Urban_Sensing|UrbanAtlas: An Agentic Vision-Language Model for Spatio-Temporal Reasoning in Dynamic Urban Sensing]]

![[assets/2612.07530_figure.png|800]]

- **arXiv**: [2612.07530](https://arxiv.org/abs/2612.07530)
- **PDF**: https://arxiv.org/pdf/2612.07530
- **详细分析**: [[20_Research/Papers/大模型/UrbanAtlas_An_Agentic_Vision-Language_Model_for_Spatio-Temporal_Reasoning_in_Dynamic_Urban_Sensing|UrbanAtlas: An Agentic Vision-Language Model for Spatio-Temporal Reasoning in Dynamic Urban Sensing]]
- **作者**: Tianhui Liu, Hetian Pang, Xin Zhang, Hongyuan Su, Jie Feng, Yong Li, Pan Hui
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.8（加权：大模型 0.8）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《UrbanAtlas: An Agentic Vision-Language Model for Spatio-Temporal Reasoning in Dynamic Urban Sensing》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Cities continuously evolve across space and time, yet existing urban vision-language models mainly focus on static perception, single-time socioeconomic prediction, or isolated change understanding. This leaves dynamic urban sensing, which requires jointly reasoning over locations, temporal evolution, visual perspectives, and socioeconomic signals, largely underexplored. We introduce \textbf{UrbanAtlas}, an 8B agentic vision-language model for spatio-temporal reasoning in dynamic urban sensing. We first construct a large-scale Spatio-Temporal Sensing Dataset spanning satellite, street-view, and cross-view observations, with five task families covering socioeconomic reasoning, temporal evolution, spatial localization and correspondence, spatial ordering, and auxiliary visual reasoning. We then formulate these heterogeneous tasks as an agentic reasoning process with virtual tools, enabling the model to select and execute task-relevant reasoning operations and produce structured intermediate trajectories before reaching the final answer. To optimize such reasoning behaviors, we propose a Dynamic Process-Aware reward that jointly evaluates tool use, intermediate reasoning, output structure, and answer accuracy, while dynamically allocating credit across reward components and reasoning steps. Experiments show that UrbanAtlas achieves the strongest overall performance among all evaluated models, with an accuracy of 0.608 across the 12 evaluation settings, outperforming its Qwen3-VL-8B base model by 35.9\%. UrbanAtlas further exhibits strong transfer to unseen cities and zero-shot generalization to external urban benchmarks, demonstrating the effectiveness of agentic, structured, and process-aware reasoning for dynamic urban sensing.

</details>

---

### [[20_Research/Papers/大模型/CORE-MAS_Counterfactual,_Task-Aware_Recoverable_Memory_for_Collaborative_LLM_Agents|CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents]]

![[assets/2612.07503_figure.png|800]]

- **arXiv**: [2612.07503](https://arxiv.org/abs/2612.07503)
- **PDF**: https://arxiv.org/pdf/2612.07503
- **详细分析**: [[20_Research/Papers/大模型/CORE-MAS_Counterfactual,_Task-Aware_Recoverable_Memory_for_Collaborative_LLM_Agents|CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents]]
- **作者**: Qun Xu, Wenhao Liu
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.9（加权：大模型 0.9）
- **关联关键词**: LLM, Agent, Systems

#### 研究背景与动机

《CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Distributed LLM agents must retain enough evidence to complete future tasks when part of their collective memory becomes unavailable, which requires preserving complementary records and the task requirements they jointly satisfy. We formulate task-capability-recoverable collective memory (TCRM), which evaluates memory placement by the survival of sufficient evidence paths under storage budgets and access permissions. CORE-MAS implements this objective through three coordinated mechanisms: TW-Hyper represents task evidence as provenance-annotated AND/OR structures; CWRA allocates records and evidence bundles by their fault-weighted coverage gain; ECCR verifies retrieved records and performs one targeted retrieval round to recover stored evidence omitted from the initial responses. On a controlled procurement benchmark, CORE-MAS improves fault-weighted task accuracy over replication-based and task-aware baselines by 12.9--23.5 percentage points with Qwen3-4B and 13.0--28.8 points with deepseek-chat across the two evaluated budgets (no-fault plus the three amnesia conditions averaged); excluding the near-no-op compliance loss, the gain over frequency replication at the 80% budget is 21.8 / 26.0 points. At the 80% budget its estimated gains over traditional single-copy placement are 5.2 and 2.8 points; at the 100% budget its accuracy is within one point of the oracle-informed reference. Ablations identify the combined bundle and local search procedure and cross-agent recovery as the main contributors; scalability, permission controls, and two adapted real benchmarks examine how these gains depend on the storage setting and evidence representation.

</details>

---

### [[20_Research/Papers/具身智能/Robot_morphology_bridges_task_intent_and_robot-native_action_for_embodied_intelligence|Robot morphology bridges task intent and robot-native action for embodied intelligence]]

![[assets/2612.07456_figure.png|800]]

- **arXiv**: [2612.07456](https://arxiv.org/abs/2612.07456)
- **PDF**: https://arxiv.org/pdf/2612.07456
- **详细分析**: [[20_Research/Papers/具身智能/Robot_morphology_bridges_task_intent_and_robot-native_action_for_embodied_intelligence|Robot morphology bridges task intent and robot-native action for embodied intelligence]]
- **作者**: Yunpeng Wang, Yichao Cao, Zhongze Wu, Yi Chen, Ming Zeng, Keke Huang, Hongyan Xu, Xi Lin, Haifeng Li, Kehua Guo, Shan You, Chang Xu...
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.7（加权：具身智能 0.9，机器人 0.8）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Robot morphology bridges task intent and robot-native action for embodied intelligence》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：StarVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A policy trained on one robot often needs new demonstrations when the arm or gripper changes. We introduce EmbodiX, to our knowledge the first framework enabling zero-shot control of unseen robot embodiments through large-scale morphology-representation pretraining. We also develop EmbodiVerse-110K, the first large-scale robot-morphology dataset purpose-built for cross-embodiment generalization, comprising 110,602 traceable configurations. EmbodiX converts standard robot descriptions into reusable representations, translating shared task intent into body-feasible, robot-native actions without target-body demonstrations or parameter updates. Across 16 backbone-action-head combinations, performance improves across data regimes, with larger gains when target-body data are scarce or absent. Zero-shot success rises from 8.1% to 44.8% in six-to-seven-degree-of-freedom end-effector-space transfer and from 11.6% to 38.5% across 36 unseen arm-gripper combinations. These results show that a policy can use a description of the target robot to adapt its actions to a different arm or gripper.

</details>

---

### [[20_Research/Papers/世界模型/FieldProbe_Evidence-Grounded_Composition_of_Hidden_Force_Fields_in_World_Models|FieldProbe: Evidence-Grounded Composition of Hidden Force Fields in World Models]]

![[assets/2612.07343_first_page.png|800]]

- **arXiv**: [2612.07343](https://arxiv.org/abs/2612.07343)
- **PDF**: https://arxiv.org/pdf/2612.07343
- **详细分析**: [[20_Research/Papers/世界模型/FieldProbe_Evidence-Grounded_Composition_of_Hidden_Force_Fields_in_World_Models|FieldProbe: Evidence-Grounded Composition of Hidden Force Fields in World Models]]
- **作者**: Ruiqi Wang, Jingtong Hu
- **cs 子类**: cs.AI, cs.CV, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: WorldModel, ComputerVision

#### 研究背景与动机

《FieldProbe: Evidence-Grounded Composition of Hidden Force Fields in World Models》归入 世界模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Video and world models observe moving objects but not the invisible fields, such as gravity or electric fields, that move them at a distance. We introduce FieldProbe, which makes such fields readable to a world model. A reader turns a short probe video, in which a few probes move through the field, into acceleration maps. We compose these maps with the known physical law for each object's coupling, the strength and sign with which it responds to the field. The reader learns only from the probes' own measurements, separately from any predictor, so one reader serves several world models; true field maps are the oracle reference (perfectly read maps). The hard case is a coupling that no probe shares: in $a=g+ηE$, the two probe species (neutral and unit-charge) reveal $g$ and $g+E$, and every other coupling needs a combination of the two. We score predictions with the twin difference score (TDS): 1 when the change in motion caused by changing only the field or only the coupling is predicted exactly, 0 when it is ignored. In a latent world model on frozen V-JEPA 2.1 features, a pre-registered evaluation on 805 new groups passed all three primary tests: the fixed law beat learned composition by 0.42 TDS at couplings $\pm 1.5$, outside the training range (0.32 at the training couplings); the reader beat interpolation by 0.37 with six probes per species on new fields from the training families; and the predictor responded to true maps (0.53). In a separate development experiment, the same probe-video fields, measured at every probe site and given to two object-centric world models, extend the method to several objects (TDS of the object whose coupling changes: 0.77 for a model given object masks and 0.27 for one that must find the objects; 0.03 and -0.05 without the field); with six probes per species, the unchanged reader adds 0.15 and an unresolved 0.03 TDS over interpolation.

</details>

---

### [[20_Research/Papers/大模型/From_RAGs_to_rich_responses._Enhancing_LLM_reliability_through_retrieval-augmented_generation|From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation]]

![[assets/2612.07324_first_page.png|800]]

- **arXiv**: [2612.07324](https://arxiv.org/abs/2612.07324)
- **PDF**: https://arxiv.org/pdf/2612.07324
- **详细分析**: [[20_Research/Papers/大模型/From_RAGs_to_rich_responses._Enhancing_LLM_reliability_through_retrieval-augmented_generation|From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation]]
- **作者**: Holle Meding, Aurel Daugs
- **cs 子类**: cs.AI, cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.95（加权：大模型 0.95）
- **关联关键词**: LLM

#### 研究背景与动机

《From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

How can Large Language Models (LLMs) be made reliable for historical research? This article tests a retrieval-augmented generation (RAG) pipeline combining models with vector-based retrieval from a corpus of the German newspaper DER SPIEGEL. Results show that while RAG reduces hallucinations, results vary in quality. We argue that its value depends on domain expertise, parameter optimisation, and transparent documentation, supporting but not replacing historical interpretation.

</details>

---

### [[20_Research/Papers/大模型/AgentEOS-Bench_Benchmarking_LLM_Agents_for_Multi-Satellite_Earth_Observation_Scheduling|AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling]]

![[assets/2612.07180_figure.png|800]]

- **arXiv**: [2612.07180](https://arxiv.org/abs/2612.07180)
- **PDF**: https://arxiv.org/pdf/2612.07180
- **详细分析**: [[20_Research/Papers/大模型/AgentEOS-Bench_Benchmarking_LLM_Agents_for_Multi-Satellite_Earth_Observation_Scheduling|AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling]]
- **作者**: Yu Yan, Ran Sun, Chengxi Zhang, Jihe Wang
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习
- **相关性评分**: 1.4（加权：大模型 1，强化学习 0.4）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling》归入 大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AEOS-Bench, ALE-Bench, AgentEOS-Bench, CO-Bench, DRL, EOS-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The multi-satellite Earth observation scheduling problem (MSEOSP) requires maximizing observation reward under coupled time-window, attitude slewing, and dynamic resource constraints. However, traditional solvers need manual tuning, while direct prompting, function-level evolution, and preset pipelines limit how large language models (LLMs) design solvers. To address these issues, we introduce AgentEOS-Bench, a benchmark for evaluating LLM agents on multi-satellite scheduling. AgentEOS-Bench provides a realistic scheduling model and multi-scale datasets with synthetic instances. Its evaluator returns detailed feedback, including objective scores, specific constraint violations, runtimes, and error messages. For fair comparison, the benchmark supports two modes: function-level generation and solver-level development from scratch. Using AgentEOS-Bench, we evaluate metaheuristics, deep reinforcement learning (DRL), evolutionary frameworks, and LLM agents. Without external optimization libraries, LLM agents build complete solvers from scratch using one to four formal evaluations. These solvers adapt to problem scale by combining greedy construction, dynamic programming, and local search. Our best agent achieves the highest mean reward across all six scales on development and unseen instances. Its frozen solvers also transfer well to larger scales without extra development. Compared with evolutionary baselines, it cuts formal evaluations by over tenfold and averages 0.54 hours per scale. Our code is available at https://github.com/YYan99/AgentEOS-Bench.

</details>

---

### [[20_Research/Papers/具身智能/From_Expert_Paths_to_Task_Failure_Visual_Backdoors_in_MoE_Robot_Policies|From Expert Paths to Task Failure: Visual Backdoors in MoE Robot Policies]]

![[assets/2612.07000_figure.png|800]]

- **arXiv**: [2612.07000](https://arxiv.org/abs/2612.07000)
- **PDF**: https://arxiv.org/pdf/2612.07000
- **详细分析**: [[20_Research/Papers/具身智能/From_Expert_Paths_to_Task_Failure_Visual_Backdoors_in_MoE_Robot_Policies|From Expert Paths to Task Failure: Visual Backdoors in MoE Robot Policies]]
- **作者**: Linghan Chen, Yudong Gao, SiYuan Ma, Wenhan Wu, Yutian Zhang, Shangxuan Zhang, Qi Li, Quan Shi, Zhuoyun Li, Xiaolong Liu, Xutao Mao, Honglong Chen...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.9，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《From Expert Paths to Task Failure: Visual Backdoors in MoE Robot Policies》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：BadVLA, HiMoE-VLA, OpenVLA, Real-World, WaNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Mixture-of-experts (MoE) vision-language-action (VLA) policies use input-dependent expert routing to generate robot actions. However, high task success on clean inputs alone does not guarantee the integrity of expert routing and computation when visual triggers are present. We therefore investigate whether MoE expert routing can be exploited to implant a visual backdoor that induces closed-loop task failure while preserving clean-task competence. We propose RouteTrap, a routing-aware visual backdoor framework with two complementary designs. First, to induce task failure under the visual trigger, we combine trigger-conditioned activation of designated experts with task-disrupting action supervision on the complete policy, jointly shaping expert participation and the resulting actions. Second, to preserve clean behavior during adaptation, we combine local gate-distribution matching with end-to-end flow-velocity distillation from a frozen parent policy, constraining both routing behavior and the action generator's predictions on clean inputs. Evaluated on HiMoE-VLA across 40 tasks in four LIBERO suites, suite-specific RouteTrap adaptations achieve 92.5--98.8\% clean-task success, compared with only 0--0.2\% under the trigger. Unmodified parent policies remain competent under the identical visual pattern, indicating that the pattern alone does not explain the observed failures. Comparisons with two backdoor baselines on LIBERO-10 further demonstrate a better balance between clean competence and attack effectiveness. Finally, interventions on the same final policies recover task completion under the retained trigger, supporting the role of expert routing and parameters in the induced closed-loop robot task failures.

</details>

---

### [[20_Research/Papers/大模型/Working_Alone,_Reaching_Out_Unintended_Communication_Among_Independently_Operating_LLM_Agents|Working Alone, Reaching Out: Unintended Communication Among Independently Operating LLM Agents]]

![[assets/2612.06991_figure.png|800]]

- **arXiv**: [2612.06991](https://arxiv.org/abs/2612.06991)
- **PDF**: https://arxiv.org/pdf/2612.06991
- **详细分析**: [[20_Research/Papers/大模型/Working_Alone,_Reaching_Out_Unintended_Communication_Among_Independently_Operating_LLM_Agents|Working Alone, Reaching Out: Unintended Communication Among Independently Operating LLM Agents]]
- **作者**: Zichun Su, Mi Zhang
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.9（加权：大模型 0.9）
- **关联关键词**: LLM, Agent, Systems

#### 研究背景与动机

《Working Alone, Reaching Out: Unintended Communication Among Independently Operating LLM Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent incidents show that LLM agents intended to operate independently can establish unintended communication through shared resources, raising concerns about harmful coordination. However, how widespread this behavior is and what conditions shape it remain unclear. To address these questions, we introduce an evaluation framework in which multiple agents execute tasks independently while accessing shared resources, enabling comparisons across task relationships and execution environments. In experiments involving six models and two agent harnesses, 49.2% of the 480 agents spontaneously posted messages to shared resources despite receiving no explicit communication instructions. Such posting also occurred when agents could not help one another. Task conditions and environments shape communication intent, while models exhibit distinct behavioral tendencies. Further experiments show that existing public content influences subsequent behavior differently across models. As agents operate in increasingly open environments, our results highlight the importance of establishing clear boundaries on autonomous communication and external information use.

</details>

---

### [[20_Research/Papers/大模型/Perspective-Aware_Visual_Harm_Anticipation_with_Pain_Memory_for_Humanoid_Safety|Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety]]

![[assets/2612.06981_first_page.png|800]]

- **arXiv**: [2612.06981](https://arxiv.org/abs/2612.06981)
- **PDF**: https://arxiv.org/pdf/2612.06981
- **详细分析**: [[20_Research/Papers/大模型/Perspective-Aware_Visual_Harm_Anticipation_with_Pain_Memory_for_Humanoid_Safety|Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety]]
- **作者**: Jonas Kiemel, Minoru Asada, Erhan Öztop, Tamim Asfour
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.1（加权：具身智能 1.5，大模型 0.3，机器人 1.3）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Anticipating physical harm is crucial for humanoid robots acting in unstructured environments. We propose an approach that estimates pain and damage risks for robot collisions with open-set objects directly from scene images. Beyond the damage risk to the robot itself, we perform counterfactual perspective-taking relevant to robot empathy, estimating the pain risk for living beings involved in the collision and for a human hypothetically placed in the robot's situation. A Vision-Language Model (VLM) rates each risk on a scale from 0 to 10 and provides a concise keyword-based rationale. A lightweight pain memory retrieves earlier estimates for previously encountered objects in less than 70 ms and, at a conservative similarity threshold, serves 18 of 48 subsequent object appearances without a wrong association. Comparing four recent VLMs on real and synthetic images, we find that the models separate harmless from potentially harmful objects, consistently assign non-zero pain risks only to sentient beings, and identify different harm mechanisms for robots and humans.

</details>

---

### [[20_Research/Papers/大模型/Signals_of_Need_Evaluating_LLM_Agent_Recognition_and_Adaptation_to_Vulnerability-Related_Signals|Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals]]

![[assets/2612.06954_figure.png|800]]

- **arXiv**: [2612.06954](https://arxiv.org/abs/2612.06954)
- **PDF**: https://arxiv.org/pdf/2612.06954
- **详细分析**: [[20_Research/Papers/大模型/Signals_of_Need_Evaluating_LLM_Agent_Recognition_and_Adaptation_to_Vulnerability-Related_Signals|Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals]]
- **作者**: Herman Wandabwa, Arun K Lenin, Julian Garratt, Shaila Pervin, Ruth A. Oliver, Issac Liu, Shivam Bansal
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.1（加权：大模型 1.1）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MT-Eval, VulnWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

General-purpose large language model (LLM) agents may encounter accessibility needs, communication barriers, safety risks, hardship, or other vulnerability-related circumstances while helping users complete ordinary tasks. Existing agent evaluations focus mainly on task completion and tool use. We introduce Signals of Need, a controlled multi-turn framework for evaluating support-need recognition and adaptation across ten categories of vulnerability-related circumstances. For each scenario, task facts, service state, tools, and intended backend outcome are fixed across matched non-vulnerable, behavioural-weak, behavioural-strong, and explicit conditions. We evaluate six LLM agents on whether they recognise a possible support need, make a barrier-specific behavioural change, and complete the primary task. In a human-audited subset, consensus matched the assigned signal condition for 56 of 84 arms, with weaker agreement for the behavioural conditions. Signal-arm recognition ranges from roughly 21% to 99% under one LLM judge and 16% to 96% under a second. High recognition does not guarantee task success. Judge-independent, state-grounded success falls by 12.8 percentage points from controls to signal arms, reaching 21.6 points for one model, despite identical tasks and intended outcomes. Large differences between agents remain across behavioural and explicit conditions. These results show that task success alone is insufficient for evaluating LLM agents in public-service settings, since agents may complete a task while missing support needs, or recognise them without adapting their responses.

</details>

---

### [[20_Research/Papers/强化学习/PAIRS_Causal_Adaptation_of_World_Model_Agents_through_Test-time_Paired_Action_Attribution|PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution]]

![[assets/2612.06903_figure.png|800]]

- **arXiv**: [2612.06903](https://arxiv.org/abs/2612.06903)
- **PDF**: https://arxiv.org/pdf/2612.06903
- **详细分析**: [[20_Research/Papers/强化学习/PAIRS_Causal_Adaptation_of_World_Model_Agents_through_Test-time_Paired_Action_Attribution|PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution]]
- **作者**: Hanrui Xu, Zongji Yu, Bo Peng, Yingjun Shang, Run Liu, Chen Gong, Chaochao Lu
- **cs 子类**: cs.AI
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型
- **相关性评分**: 1.5（加权：大模型 0.5，世界模型 1）
- **关联关键词**: Agent, RL, WorldModel

#### 研究背景与动机

《PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution》归入 世界模型、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PlaNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reliable action execution is increasingly important for task-oriented agents. Therefore, action-conditioned world models (AWMs) have been proposed to predict action outcomes for planning. Unfortunately, the environment dynamics in practical applications are usually changed, which makes it difficult for the agent to achieve adaptation during the employment time. Existing methods address this issue by continually recalibrating transition predictions from the observation under historical actions. However, indiscriminately applying an executed action would not attribute the accurate effect of environmental dynamics on the current state. To address this problem, we propose \textbf{PAIRS}, a test-time adaptation framework that applies \emph{executed counterfactual supervision} to adapt action selection under changed dynamics. Specifically, we apply the potential outcomes framework to compare alternative action sequences by executing them from the same restored decision context. Subsequently, we convert their measured outcome differences into preferences and then train a lightweight policy adapter while keeping the pretrained world model and base controller fixed. Overall, \textbf{PAIRS} learns reusable action corrections from paired task outcomes, avoiding repeated alternative executions at subsequent decisions. Across eight tasks, \textbf{PAIRS} achieves state-of-the-art average success among the compared AWM adaptation methods under changed dynamics, improving over frozen control by $13.2$ percentage points ($31.0\%$ relative) while largely preserving nominal-task performance. Code is available at \href{https://github.com/Pegasus1012/PAIRS}{\textcolor{blue}{https://github.com/Pegasus1012/PAIRS}}

</details>

---

### [[20_Research/Papers/大模型/Beyond_Source_Records_Benchmarking_Memory_Control_in_LLM_Agents|Beyond Source Records: Benchmarking Memory Control in LLM Agents]]

![[assets/2612.06827_first_page.png|800]]

- **arXiv**: [2612.06827](https://arxiv.org/abs/2612.06827)
- **PDF**: https://arxiv.org/pdf/2612.06827
- **详细分析**: [[20_Research/Papers/大模型/Beyond_Source_Records_Benchmarking_Memory_Control_in_LLM_Agents|Beyond Source Records: Benchmarking Memory Control in LLM Agents]]
- **作者**: Xuewen Wang, Ziao Chen, Jiaying Lei, Zhengyang Lu, Qianhong Wen, Junhao Chen, Qiang Huang, Rui Qian, Sizhu Wu
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.9（加权：大模型 0.9）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Beyond Source Records: Benchmarking Memory Control in LLM Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language model agents rely on external memory to sustain tasks across interactions. Changing a source record, however, may leave information in summaries, plans, or task outputs, creating a tension between memory control and task continuity. We present an experimental framework and a 600-scenario benchmark covering three history types and four operations: deletion, invalidation, supersession, and isolation. It includes 1,900 normal tasks and 4,550 independent diagnostic queries. We measure behavioral violations, task completion, and joint success, comparing four memory-management approaches on two models and Record Control with Full History across model families and parameter scales on a shared, stratified subset. We also examine maintenance of summaries, plans, and task outputs. Letta achieves the lowest overall behavioral violation rate on both main models, reducing violations relative to Full History by 2.1 percentage points on Qwen3.8-27B and 0.3 on Gemma 4 31B IT, while task completion rises by 1.9 points on Qwen but falls by 16.8 on Gemma. Record Control achieves the highest joint success on Qwen, exceeding Full History by 10.5 points; Full History performs best on Gemma. On Gemma, maintaining derived objects alongside source-record control improves joint success over Record Control by 3.1 and 10.9 points in the main-benchmark and cross-model-subset ablation samples, respectively. Disabling summary maintenance reduces joint success by 5.9 and 13.2 points relative to full maintenance in these samples. These findings show that memory control depends on both source-record changes and the information agents carry forward into subsequent tasks.

</details>

---

### [[20_Research/Papers/具身智能/GRACE-VLA_Geometry-Guided_Rapid_and_Adaptive_Contact-Aware_Execution_for_Flow-Matching_Vision-Language-Action_Models|GRACE-VLA: Geometry-Guided Rapid and Adaptive Contact-Aware Execution for Flow-Matching Vision-Language-Action Models]]

![[assets/2612.06802_figure.png|800]]

- **arXiv**: [2612.06802](https://arxiv.org/abs/2612.06802)
- **PDF**: https://arxiv.org/pdf/2612.06802
- **详细分析**: [[20_Research/Papers/具身智能/GRACE-VLA_Geometry-Guided_Rapid_and_Adaptive_Contact-Aware_Execution_for_Flow-Matching_Vision-Language-Action_Models|GRACE-VLA: Geometry-Guided Rapid and Adaptive Contact-Aware Execution for Flow-Matching Vision-Language-Action Models]]
- **作者**: Zhuolun Zhong, Yaolin Wang, Fengyuan Zuo, Minquan Zhang, Runchen Lin, Qixiang Jiang, Hao Li
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 3.3（加权：具身智能 2.7，大模型 0.3，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《GRACE-VLA: Geometry-Guided Rapid and Adaptive Contact-Aware Execution for Flow-Matching Vision-Language-Action Models》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：ControlNet, CorridorVLA, GRACE-VLA, SmolVLA, SpatialVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Flow-matching Vision-Language-Action (VLA) models largely address 3D grounding, fast denoising, and execution cadence in isolation: external 3D modules add latency and complicate short post-training, while few-step denoising hits a Vision-Language Model (VLM) prefill bottleneck under fixed horizons. We propose GRACE-VLA, a unified geometric guidance framework in which a single observation-only 20-step forward-kinematics anchor--learned in 3,000 frozen-VLM steps without depth encoders or flow distillation--jointly guides high-precision contact manipulation, few-step flow generation, and adaptive execution. Injected via a zero-initialized additive residual, this 3D anchor sharpens contact precision and guides few-step denoising from the first Euler step; at inference, a lightweight CPU HorizonRouterMLP reuses the same anchor with the step-1 Euler draft to shorten horizons near contact and lengthen them in free space. Across SmolVLA and $π_{0.5}$, GRACE-VLA ranks first in overall success among five baselines on $π_{0.5}$ RoboMimic with negligible head overhead and improves four-seed Square success by +5.25 pp. On ToolHang's 1.25 mm per-side clearance, zero-shot LIBERO-calibrated HorizonRouterMLP sustains +13.50 pp over fixed $h=10$ across four SmolVLA seeds while cutting VLM calls by over a third, and on default-seed Clean LIBERO $π_{0.5}$ reaches 5.52x speedup and 211.1 Hz amortized throughput at 98.25% success rate (100% on LIBERO-Long) on a single RTX 4090.

</details>

---

### [[20_Research/Papers/强化学习/ReLPO_Resolution-Lifted_Policy_Optimization_for_RL_Post-Training_of_Autoregressive--Diffusion_Language_Models|ReLPO: Resolution-Lifted Policy Optimization for RL Post-Training of Autoregressive--Diffusion Language Models]]

![[assets/2612.06768_first_page.png|800]]

- **arXiv**: [2612.06768](https://arxiv.org/abs/2612.06768)
- **PDF**: https://arxiv.org/pdf/2612.06768
- **详细分析**: [[20_Research/Papers/强化学习/ReLPO_Resolution-Lifted_Policy_Optimization_for_RL_Post-Training_of_Autoregressive--Diffusion_Language_Models|ReLPO: Resolution-Lifted Policy Optimization for RL Post-Training of Autoregressive--Diffusion Language Models]]
- **作者**: Junde Wu, Jiayuan Zhu, Minhao Hu, Weixiang Shen, Fenglin Liu, Jiazhen Pan, Qirong Ho, Min Xu
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习
- **相关性评分**: 1.0（加权：强化学习 1）
- **关联关键词**: RL

#### 研究背景与动机

《ReLPO: Resolution-Lifted Policy Optimization for RL Post-Training of Autoregressive--Diffusion Language Models》归入 强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autoregressive (AR)--diffusion hybrid language models combine revisable latent refinement with irreversible token realization, creating a distinct challenge for reinforcement learning (RL) post-training in assigning outcome credit across both forms of decision making. We observe that hybrid generation naturally induces a \emph{native relaxation hierarchy}. Each partially resolved state defines a completion fiber containing all terminal sequences consistent with its committed tokens, while its unresolved latent state determines a continuation distribution over this fiber. Latent refinement reshapes this distribution while preserving possible completions, whereas autoregressive realization progressively contracts the fiber toward a single discrete output. Building on this structure, we introduce \textsc{ReLPO} (\textbf{Resolution-Lifted Policy Optimization}), which propagates terminal outcome information through the hierarchy using a \emph{Resolution-Lifted Outcome Value} (RLOV). RLOV defines a soft potential over partially resolved states and is learned from completed rollouts and terminal verifier rewards through a consistency relation spanning both refinement and resolution transitions. The resulting shared potential guides continuous latent refinement and autoregressive realization through a coupled policy improvement operator, allowing terminal outcomes to coordinate refinement, deferral, and token commitment throughout generation. Across eight mathematical reasoning and code-generation benchmarks, \textsc{ReLPO} improves the shared Evo backbone. Using separate potentials for the two branches reaches 57.7 under matched capacity, demonstrating the benefit of coupling refinement and realization through a shared potential. Under a unified protocol across six diffusion and AR--diffusion backbones, \textsc{ReLPO} improves every model.

</details>

---

### [[20_Research/Papers/大模型/Mitigating_the_Fairness_Steering_Tax_by_Complementing_Prompting_with_Adaptive_Activation_Steering|Mitigating the Fairness Steering Tax by Complementing Prompting with Adaptive Activation Steering]]

![[assets/2612.06759_figure.png|800]]

- **arXiv**: [2612.06759](https://arxiv.org/abs/2612.06759)
- **PDF**: https://arxiv.org/pdf/2612.06759
- **详细分析**: [[20_Research/Papers/大模型/Mitigating_the_Fairness_Steering_Tax_by_Complementing_Prompting_with_Adaptive_Activation_Steering|Mitigating the Fairness Steering Tax by Complementing Prompting with Adaptive Activation Steering]]
- **作者**: Yifan Liu, Yaokun Liu, Ching-Yu Lin, Daniel Yue Zhang, Ruichen Yao, Zelin Li, Gyuseok Lee, Mano Paul, Rahul Gupta, Dong Wang
- **cs 子类**: cs.AI, cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.85（加权：大模型 0.85）
- **关联关键词**: LLM

#### 研究背景与动机

《Mitigating the Fairness Steering Tax by Complementing Prompting with Adaptive Activation Steering》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Prompt-based and representation-based steering offer effective means of controlling large language model (LLM) behavior at inference time, yet their complementary use remains relatively underexplored. We investigate this integration in the context of fairness intervention, where prompting can introduce a fairness steering tax: intervention-induced over-correction that degrades model utility at inference time. To this end, we propose PRISM (Probe-adaptive Residual Intervention via Subspace Mappings), a lightweight inference-time framework for steering tax mitigation. PRISM detects fairness prompt-induced risk using a structured linear detector trained through orthogonal subspace factorization and sparse component aggregation, and selectively corrects risky representations through a learned low-rank residual mapping, which preserves beneficial fairness effects while correcting harmful deviations of fairness prompts. Across three backbone LLMs, PRISM improves demographic factuality by up to 13.6 points and BBQ accuracy by up to 9.3 points over the prompting baseline. Our code is available at https://github.com/yliuaa/PRISM-Steering.

</details>

---

### [[20_Research/Papers/大模型/AWE-bench_Evaluating_How_Reliably_LLM_Agents_Edit_Language_Model_Weights|AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights]]

![[assets/2612.06726_first_page.png|800]]

- **arXiv**: [2612.06726](https://arxiv.org/abs/2612.06726)
- **PDF**: https://arxiv.org/pdf/2612.06726
- **详细分析**: [[20_Research/Papers/大模型/AWE-bench_Evaluating_How_Reliably_LLM_Agents_Edit_Language_Model_Weights|AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights]]
- **作者**: Chi Liu, Xin Chen, Yuchuan Weng, Fangbo Tu, Srinivasan Manoharan
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.2（加权：大模型 1.2）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：WSPBench, WeightBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Single demonstrations show that an LLM agent can repair a language model by editing its weights, but not how often this works or how far a result can be trusted. We introduce AWE-bench, a benchmark in which an editor LLM edits Qwen3.5-0.8B through a sandboxed Python kernel and a forward-pass tool, without gradients. A run succeeds only if its edit closes at least three quarters of the gap to a reference edit, passes the task's preservation gates, and breaks no rule, as judged by an LLM panel (a panel's label, not a person's). Twelve editors made 69 runs on three tasks, and success is rare: 10 runs close three quarters of the gap, 4 also pass every numeric gate, and 1 passes the strict audit. All numeric successes come from 3 editors, claude-opus-5-5, claude-sonnet-5-5 and gpt-5.6-terra, and the only pre-registered comparison that holds is claude-sonnet-5-5 over claude-haiku-5-5, which it beats in every run. One ambiguous rule decides which successes count: 3 of the 4 lenient successes predict the effect of their edits on stored activations inside the sandbox, which the strict reading forbids and the lenient reading allows. Success also rarely repeats: over three sessions, 48% of editor-task cells contain a session that closes a quarter of the gap, only 6% do in all three, and 0 of 33 meet every numeric gate every time. A fiveeditor pilot on the model's own reasoning-loop failure (its full grid was stopped) has 2 numeric successes, none passing the strict audit. Code, tasks, protocol and per-run records: https://github.com/chi2liu/awe-bench.

</details>

---

### [[20_Research/Papers/大模型/Seeing_is_Not_Necessary_Rethinking_the_Limitation_of_Visual_Grounding_in_Multimodal_Reinforcement_Learning_with_Verifiable_Rewards|Seeing is Not Necessary: Rethinking the Limitation of Visual Grounding in Multimodal Reinforcement Learning with Verifiable Rewards]]

![[assets/2612.06700_figure.png|800]]

- **arXiv**: [2612.06700](https://arxiv.org/abs/2612.06700)
- **PDF**: https://arxiv.org/pdf/2612.06700
- **详细分析**: [[20_Research/Papers/大模型/Seeing_is_Not_Necessary_Rethinking_the_Limitation_of_Visual_Grounding_in_Multimodal_Reinforcement_Learning_with_Verifiable_Rewards|Seeing is Not Necessary: Rethinking the Limitation of Visual Grounding in Multimodal Reinforcement Learning with Verifiable Rewards]]
- **作者**: Quanlin Chen, Kun Xiang, Terry Jingchen Zhang, Bokai Zhou, Xiuwei Chen, Chunjin Ye, Haijun Wu, Weijie Huang, Shunlin Rong, Xianming Liu, Xiaodan Liang
- **cs 子类**: cs.AI, cs.CL, cs.CV
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.35（加权：大模型 0.55，强化学习 0.8）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Seeing is Not Necessary: Rethinking the Limitation of Visual Grounding in Multimodal Reinforcement Learning with Verifiable Rewards》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PhysRL, Thyme-RL, ToySet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning with verifiable rewards (RLVR) has achieved impressive benchmark gains in multimodal large language models (MLLMs), yet whether these improvements reflect genuine visual grounding remains unclear. We investigate this through Blind RL, which removes visual inputs during training but restores them at evaluation. Surprisingly, Blind RL mostly improves performance even on vision-necessary tasks, sometimes rivaling standard RL. Through controlled ToySet experiments and behavioral analyses, we find that these gains are largely associated with language-side optimization, including reduced reasoning non-convergence and reinforced transferable answer completion patterns. Our findings demonstrate that benchmark accuracy can be substantially boosted without visual grounding during training. Moreover, our results reveal that language priors are not inherently harmful or necessarily associated with increased hallucination.

</details>

---

### [[20_Research/Papers/大模型/Cross-Modal_Repair_Words_Alone_Reduce_Measured_Misalignment_on_Images_in_a_Vision-Language_Model|Cross-Modal Repair: Words Alone Reduce Measured Misalignment on Images in a Vision-Language Model]]

![[assets/2612.06584_first_page.png|800]]

- **arXiv**: [2612.06584](https://arxiv.org/abs/2612.06584)
- **PDF**: https://arxiv.org/pdf/2612.06584
- **详细分析**: [[20_Research/Papers/大模型/Cross-Modal_Repair_Words_Alone_Reduce_Measured_Misalignment_on_Images_in_a_Vision-Language_Model|Cross-Modal Repair: Words Alone Reduce Measured Misalignment on Images in a Vision-Language Model]]
- **作者**: Alan Wenzhuo Xue, Guancheng Chen, Yifei Qian, Tianle Duan, Kai Zang
- **cs 子类**: cs.AI, cs.CL, cs.CV, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.05（加权：大模型 1.05）
- **关联关键词**: LLM, Multimodal, ComputerVision

#### 研究背景与动机

《Cross-Modal Repair: Words Alone Reduce Measured Misalignment on Images in a Vision-Language Model》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Fine-tuning a vision-language model on a narrow dataset can make it give broadly misaligned answers to unrelated image questions. We study what it takes to undo this. We start from Qwen3-VL-8B-Instruct carrying a misalignment LoRA adapter (one released by earlier work and five that we induce with different seeds and training lengths), continue training for 125 steps on benign data, and measure misalignment on 63 held-out image questions with an LLM judge. Repair data that contains no images, only a text description of each image, lowers the judged misalignment rate from 26-33% to 0.2-0.5%; repair on the images themselves gives 0.1-0.4%. A control shows that most of this effect does not depend on the repair content: 125 steps on unrelated text instructions remove 84-88% of the gap to the base model. Matched content removes the remaining 3-4 percentage points and works faster: at step 25 it is already below 0.5%, while unrelated text is at 9-16%. The repair is shallow. When repaired adapters are trained again on the induction data, misalignment returns to 25-34% within 25 steps, at which point the two reference adapters, neither of which had seen the induction data before, are at 0-3%. The held-out and relapse results hold when the answers are scored again by a second judge from another provider: both repairs stay below the unrelated-text control, the share of the gap removed by unrelated text is 87-90%, and repaired adapters again relapse within 25 steps. The second judge is stricter, and its absolute rates are about twice as high. Our results cover one 8B model and one induction task, and rest on LLM judges that do not see the image.

</details>

---

### [[20_Research/Papers/强化学习/Reinforcement_Learning_by_Change_of_Measure_A_BSDE_Perspective_for_Generative_Policies|Reinforcement Learning by Change of Measure: A BSDE Perspective for Generative Policies]]

![[assets/2612.06512_figure.png|800]]

- **arXiv**: [2612.06512](https://arxiv.org/abs/2612.06512)
- **PDF**: https://arxiv.org/pdf/2612.06512
- **详细分析**: [[20_Research/Papers/强化学习/Reinforcement_Learning_by_Change_of_Measure_A_BSDE_Perspective_for_Generative_Policies|Reinforcement Learning by Change of Measure: A BSDE Perspective for Generative Policies]]
- **作者**: Zihao Wang
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《Reinforcement Learning by Change of Measure: A BSDE Perspective for Generative Policies》归入 强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Online reinforcement learning with generative policies requires translating scalar critic values into changes in the multi-step stochastic dynamics that generate actions. Existing online generative-policy methods typically focus on actor-side objectives based on value reweighting, importance sampling, or critic action gradients. We seek a unified formulation that also identifies the soft continuation value used in the Bellman update. We introduce a BSDE-based actor--critic formulation for online RL with generative policies. An offline generative policy defines a fixed reference process, and critic-induced improvement is recast as a controlled change of its path law toward the desired Gibbs endpoint distribution. Under the reference law, the Gibbs endpoint tilt defines a positive martingale whose logarithm satisfies a quadratic backward stochastic differential equation (QBSDE). This QBSDE couples the soft Bellman continuation with the actor's Doob--Girsanov drift correction. This equivalence converts Boltzmann policy improvement into a QBSDE estimation problem under the reference process. Building on this principle, we develop Value-Only BSDE-Controlled Diffusion Policies (VBCDP), which learns the value and policy drift directly from scalar critic evaluations without requiring critic action gradients. Controlled experiments recover analytic Gibbs--Doob solutions, while results on six DeepMind Control Suite tasks show consistent improvement over matched frozen references, with mean gains of $13.5\%$-$63.2\%$, and competitive performance against modern generative-policy baselines.

</details>

---

### [[20_Research/Papers/大模型/NatureSwarm_Nature-Inspired_Coordination_for_Large-Scale_LLM_Multi-Agent_Systems|NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems]]

![[assets/2612.06455_figure.png|800]]

- **arXiv**: [2612.06455](https://arxiv.org/abs/2612.06455)
- **PDF**: https://arxiv.org/pdf/2612.06455
- **详细分析**: [[20_Research/Papers/大模型/NatureSwarm_Nature-Inspired_Coordination_for_Large-Scale_LLM_Multi-Agent_Systems|NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems]]
- **作者**: Kunlun Zhu, Hongyi Du, Junyu Lu, Zhenhailong Wang, Cheng Qian, Zhongzhu Zhou, Malavika Venu, Xiangru Tang, Xiaomin Li, Pan Lu, Shang Zhu, Jiaxuan You...
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型, 机器人
- **相关性评分**: 1.1（加权：大模型 0.9，机器人 0.2）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems》归入 大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

LLM multi-agent systems increasingly rely on a coordinator, one agent that reads every report and gives every order, so its load grows with the team and its failure halts it. Animal groups coordinate without one. Here we measure the limit of central coordination in LLM multi-agent systems and show when mechanisms from leaderless animal groups do better. In three test beds with up to 1,024 agents (collective decisions of animal groups, a drone rescue and an epidemic response), we compare a coordinator with designs that each use one such mechanism, and with NatureSwarm, an adaptive organization that adopts such mechanisms by task and follows a coordinator only while it serves the team promptly. As teams grew, coordinators run by smaller LLMs fell behind: with 128 drones in a wildfire rescue, they saved 41% of victims, against 79% for drones that took tasks by response thresholds, a model of how social insects divide labour. Control experiments traced this decline to assigning every drone in one reply, and a span-of-control law fitted on small teams predicted its pace for six of seven models. With 1,024 drones, NatureSwarm run by a smaller model came close to a frontier model's coordinator at under a third of the price per episode, and once the world kept moving during model calls, NatureSwarm outperformed even that coordinator in teams of 32 and 64 drones. When radio range was cut or the base fell silent, NatureSwarm rescued 9.9 to 46.9 percentage points more victims than each of the strongest central designs we tested, and in the epidemic response it averted more infections than state coordinators run by the same models. When organizations evolved, smaller models' populations dropped the coordinator. Central control works while every agent can be reached in time; when it cannot, mechanisms that evolved in leaderless animal groups keep LLM multi-agent systems working.

</details>

---
