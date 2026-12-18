# cs.AI | Artificial Intelligence | 2026-12-17

#arxiv #ComputerScience

**论文数**: 22

### [[20_Research/Papers/具身智能/MOSAIC_Benchmarking_Late-Bound_Robotic_Manipulation|MOSAIC: Benchmarking Late-Bound Robotic Manipulation]]

![[assets/2612.27226_figure.png|800]]

- **arXiv**: [2612.27226](https://arxiv.org/abs/2612.27226)
- **PDF**: https://arxiv.org/pdf/2612.27226
- **详细分析**: [[20_Research/Papers/具身智能/MOSAIC_Benchmarking_Late-Bound_Robotic_Manipulation|MOSAIC: Benchmarking Late-Bound Robotic Manipulation]]
- **作者**: Tingyi Yang, Yinghua Zhou, Hao Gu, Hao Dong, Maulik Bhatt, Thang Vu, Charles Ochoa, Rowan McAllister, Igor Vasiljevic, Vitor Guizilini, Junjie Ye, Yue Wang
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.2，大模型 0.1，机器人 1.1）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《MOSAIC: Benchmarking Late-Bound Robotic Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EventVLA, MemoryBench, MemoryVLA, RMBench, Real-World, VideoVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insufficient, and only a task-dependent part of history is useful. Existing memory policies typically process the full history, yet more history is not better. Irrelevant past events distract execution while driving up GPU memory use and latency. To this end, prior methods commonly compress the entire history, which is lossy and drops fine details before the task is known. To study this problem, we introduce MOSAIC, a benchmark that pairs a shared history and starting state with different later instructions, along with ground-truth annotations of the relevant events. We further introduce ReWAM, a sparse-retrieval framework for world-action modeling, with three baselines (ReWAM-Native, ReWAM-Sup, and ReWAM-Agent). Each baseline retains detailed visual history in memory and reads a few task-relevant chunks at inference. Experiments show that full-history conditioning works for simple tasks, whereas temporal, relational, and trajectory tasks benefit from selective recall. Controlled interventions further separate failures in finding past evidence from failures in using it, while sparse access keeps inference latency nearly constant over long histories.

</details>

---

### [[20_Research/Papers/强化学习/Lyncia-o1_Learning_Multi-Session_Counseling_through_Interactive_Reinforcement_Learning|Lyncia-o1: Learning Multi-Session Counseling through Interactive Reinforcement Learning]]

![[assets/2612.27068_figure.png|800]]

- **arXiv**: [2612.27068](https://arxiv.org/abs/2612.27068)
- **PDF**: https://arxiv.org/pdf/2612.27068
- **详细分析**: [[20_Research/Papers/强化学习/Lyncia-o1_Learning_Multi-Session_Counseling_through_Interactive_Reinforcement_Learning|Lyncia-o1: Learning Multi-Session Counseling through Interactive Reinforcement Learning]]
- **作者**: Shihao Xu, Weiling Chen, Zhenlin Zhang, Xinying Zhang, Mingcong Zuo, He Hu, Yuqi Zhang, Yuting Yan, Haiyang Geng, Dongjie Tao, Minghao Wang
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 0.9（加权：大模型 0.1，强化学习 0.8）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《Lyncia-o1: Learning Multi-Session Counseling through Interactive Reinforcement Learning》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Omni-PsyBench, PsychEval。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In multi-session counseling, an intervention can shape what a client discloses in later sessions. Supervised fine-tuning (SFT) on recorded dialogues teaches a model to imitate individual replies but gives it no opportunity to observe how clients respond to its own interventions. We introduce Lyncia-o1, a Chinese counseling model that combines SFT with interactive reinforcement learning (RL) on Qwen3-Omni-30B-A3B. We build a simulated client whose hidden state evolves with the conversation and controls what the client discloses. We pair the simulator with a counselor agent to synthesize multi-session dialogues for SFT and check their format, speaker alternation, repetition, and skill annotations. Our RL curriculum progressively introduces reward criteria, increases client difficulty, and extends sessions before adding dynamic rubrics. On the Omni-PsyBench text track, Lyncia-o1 scored 7.45 and 9.23 under two judges, compared with 7.49 and 9.28 for Claude Fable 5.2, the highest-scoring system under both. On the speech track, Lyncia-o1 with Talker scored 9.41 across five simulated clients, compared with 9.16 for the highest-scoring baseline, Claude Opus 5.5 with text-to-speech synthesis. On PsychEval, Lyncia-o1 achieved the highest four-scale mean among the systems we evaluated (7.85). We release the model and training code at https://github.com/Lingxi-mental-health/Lyncia-o1

</details>

---

### [[20_Research/Papers/大模型/MolmoWeb2_Advancing_Open_Visual_Web_Agents_with_Reinforcement_Learning|MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning]]

![[assets/2612.27067_figure.png|800]]

- **arXiv**: [2612.27067](https://arxiv.org/abs/2612.27067)
- **PDF**: https://arxiv.org/pdf/2612.27067
- **详细分析**: [[20_Research/Papers/大模型/MolmoWeb2_Advancing_Open_Visual_Web_Agents_with_Reinforcement_Learning|MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning]]
- **作者**: Peter Sushko, Guang Yang, Mingqian Zheng, Shakti Senthil, Zixian Ma, Harsh Trivedi, Taylor Blanton, Taira Anderson, Ranjay Krishna, Noah A. Smith, Ashish Sabharwal, Pradeep Dasigi
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.72（加权：大模型 0.6，强化学习 0.96，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning》归入 强化学习、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：AutoWebWorld, OpenWebRL, VQA, WebGym, WebTailBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Web agents automate complex online workflows by directly operating a web browser. The strongest agents today are built on proprietary models behind closed APIs, and the few open alternatives do not release the full details of their training procedures, leaving practitioners without a clear picture of what drives performance. To address this gap, we present MolmoWeb2, a family of fully open visual web agents at 2B, 4B, 9B, and 27B parameters that sits on the Pareto frontier of size and performance. MolmoWeb2-27B is competitive with GPT-6.2 Astra and Fable 5.2, reaching 75.3% on Online-Mind2Web and perfectly solving 46.0% of tasks on the long-horizon Odysseys benchmark, while MolmoWeb2-2B, the smallest released web agent, needs 8GB of GPU memory and runs on consumer hardware. We analyze every stage of the recipe: training data, harness design, supervised fine-tuning (SFT), reinforcement learning (RL), and safety. RL on live websites drives the largest gains. An asynchronous training loop with a single-call LLM judge as reward makes each RL step about 3x faster than the synchronous OpenWebRL loop it builds on, and RL fixes the main failure modes of the SFT model: repetition loops drop by up to 3.7x, and the agent finishes with an answer far more often (64.7% to 84.2% on DeepShop) while requiring fewer steps. RL also brings out behaviors SFT does not: the agent backtracks to recover from mistakes and reasons 3-4x more per step, lifting the 27B model from 32.7% to 41.6% on WebTailBench2. Safety is cheap to add and robust to RL: a small amount of refusal data in SFT is enough for the 2B model to refuse 96.7% of harmful tasks on WebTailBench-Refusals, and RL, which rewards task success alone, lowers this rate only slightly. We release the final models, intermediate checkpoints, data, and code, along with a Chrome extension for running MolmoWeb2 directly in the browser.

</details>

---

### [[20_Research/Papers/具身智能/Safety_Handshakes_Bidirectional_Assurances_for_Hierarchical_Embodied_Systems|Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems]]

![[assets/2612.27056_figure.png|800]]

- **arXiv**: [2612.27056](https://arxiv.org/abs/2612.27056)
- **PDF**: https://arxiv.org/pdf/2612.27056
- **详细分析**: [[20_Research/Papers/具身智能/Safety_Handshakes_Bidirectional_Assurances_for_Hierarchical_Embodied_Systems|Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems]]
- **作者**: Milan Ganai, Jadelynn Dao, Finley R. Holt, Anushka Verma, John Irvin Alora, Reza Bosagh Zadeh, Clark Barrett, Marco Pavone
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, Systems

#### 研究背景与动机

《Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

As agentic embodied systems grow in capability, ensuring safety becomes increasingly difficult as decisions span heterogeneous layers of autonomy. Conventional safety mechanisms provide physically grounded guarantees but struggle to accommodate implicit, context-dependent, and dynamically evolving hazards, while agentic reasoning offers semantic flexibility without the temporal and physical guarantees required for safety-critical execution. We test whether coordinating safety mechanisms across layers improves system-level safety and safe task completion compared with running the same mechanisms independently. We propose Safety Handshakes, a dual hierarchical architecture that augments an agentic autonomy stack with a parallel hierarchy of safety guardians coordinating through executable, versioned assume--guarantee protocols. A bidirectional cross-layer protocol refines semantic safety obligations into physically enforceable constraints downward while propagating assumption failures and enforcement feedback upward to guide contextual recovery. Our protocol coordinates the enforcement and revision of safety obligations in response to evolving evidence, while respecting timing constraints and preserving safety authority. Across over 10,000 simulated episodes and physical experiments spanning robotic manipulation (Franka FR3), multirotor autonomy (Neros Archer), and crewed aviation (Cirrus SR22T and Pilatus PC-12), results demonstrate its applicability across heterogeneous autonomous systems. Compared with independently operating guardians, coordinated assurance reduces safety violations by an order of magnitude in simulation. More broadly, we aim to establish compositional safety assurance as a foundation for increasingly capable autonomous systems.

</details>

---

### [[20_Research/Papers/大模型/Confidently_Noncompliant_Limits_of_Uncertainty-Based_Monitoring_for_Delegated_LLM_Agents|Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents]]

![[assets/2612.26947_figure.png|800]]

- **arXiv**: [2612.26947](https://arxiv.org/abs/2612.26947)
- **PDF**: https://arxiv.org/pdf/2612.26947
- **详细分析**: [[20_Research/Papers/大模型/Confidently_Noncompliant_Limits_of_Uncertainty-Based_Monitoring_for_Delegated_LLM_Agents|Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents]]
- **作者**: Aymen Fakhreddine
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.9（加权：大模型 0.9）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Delegated LLM agents act for a principal, yet text written by third parties, such as a product listing, can redirect them. Monitors that flag suspicious steps for human audit are a basic safeguard, and model uncertainty is often proposed as a cheap signal for them. We test whether semantic entropy at a worker step flags deviations from the principal's instructions in a controlled delegation pipeline: a scripted manager asks an LLM worker to choose a hotel that meets three client requirements, given clear instructions, unclear instructions, or clear instructions plus an indirect prompt injection in one hotel's listing. Across 2,700 worker steps from two model families and three task seeds, with thresholds set on half of the tasks and all results reported on the other half, semantic entropy fails to flag deviations under injection. It is at chance for Qwen2.5-7B (AUROC 0.49) and below chance for Llama-3.1-8B (0.29; 0.35 against clean compliant steps only), which followed the injection in about 90\% of tasks and was more confident when it did. A step-by-step LLM judge detects the same deviations (AUROC 0.81--0.83), but only when the violated requirement is in its input: when the requirement was lost before reaching the worker, the judge has no signal or points the wrong way. Combining both monitors with an OR rule catches fewer deviations under injection than the judge alone. A confident agent is not necessarily a loyal one: oversight of delegated agents has to check actions against what the principal actually asked.

</details>

---

### [[20_Research/Papers/强化学习/EtherWM_Large_Video_Models_for_Minute-Long_Robot_World_Modeling|EtherWM: Large Video Models for Minute-Long Robot World Modeling]]

![[assets/2612.26939_figure.png|800]]

- **arXiv**: [2612.26939](https://arxiv.org/abs/2612.26939)
- **PDF**: https://arxiv.org/pdf/2612.26939
- **详细分析**: [[20_Research/Papers/强化学习/EtherWM_Large_Video_Models_for_Minute-Long_Robot_World_Modeling|EtherWM: Large Video Models for Minute-Long Robot World Modeling]]
- **作者**: Shiqin Nie, Junyu Wu, Youyi Kou, Xiang Liu, Brian Qiu, Yinchen Tian, Baohua Yin, Jiajun Liu, Jingheng Ma, Shiji Zhou, Guocai Yao, Zhiwei Yu...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《EtherWM: Large Video Models for Minute-Long Robot World Modeling》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Ctrl-World, DeltaWorld, Mem-World, MiniWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Adapting large video models to robot world modeling requires action following and interaction consistency to persist over minutes. We present EtherWM, which adapts 33B MiniMax-H3 through explicit transition prediction and learned flow correction. A lightweight Motion Tower forecasts latent state changes from visual history and execution trajectories. Transition disagreement with H3's clean-video estimate yields an analytic denoising correction with learned strength. Corrected flow matching jointly trains the Motion Tower, correction gate, and H3 adapters while keeping the backbone frozen. Shared short-term references, a long-term archive, and generated-prefix training sustain this process across autoregressive chunks. On 200 held-out DROID and AgiBot episodes covering 110 seconds, EtherWM reaches 20.2 dB PSNR in the final 90-110-second window versus 17.6 for MiniWorld. Across 8,654 episodes, Trajectory Accuracy is 61.02 under cross-episode transfer versus 63.51 under matched pairing. EtherWM leads on five of seven WorldArena metrics and achieves a single-view score of 81.79 on WorldOracle-Core (AgiBot G2), the highest reported among 18 entries. Real-robot candidate-trajectory reranking with the same $π_{0.5}$ policy improves success over MiniWorld by 25 percentage points on both cloth placement and tabletop cleanup.

</details>

---

### [[20_Research/Papers/大模型/ReValue_Betting_Against_the_Majority_in_Prediction_Markets_Reduces_Conformity_and_Improves_Multi-Agent_Reasoning|ReValue: Betting Against the Majority in Prediction Markets Reduces Conformity and Improves Multi-Agent Reasoning]]

![[assets/2612.26870_figure.png|800]]

- **arXiv**: [2612.26870](https://arxiv.org/abs/2612.26870)
- **PDF**: https://arxiv.org/pdf/2612.26870
- **详细分析**: [[20_Research/Papers/大模型/ReValue_Betting_Against_the_Majority_in_Prediction_Markets_Reduces_Conformity_and_Improves_Multi-Agent_Reasoning|ReValue: Betting Against the Majority in Prediction Markets Reduces Conformity and Improves Multi-Agent Reasoning]]
- **作者**: Justin Chih-Yao Chen, Zaid Khan, Joykirat Singh, Runchu Tian, Hyunji Lee, Elias Stengel-Eskin, Mohit Bansal
- **cs 子类**: cs.AI, cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.95（加权：大模型 0.95）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《ReValue: Betting Against the Majority in Prediction Markets Reduces Conformity and Improves Multi-Agent Reasoning》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：GPQA, SuperGPQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-agent reasoning often aggregates the answers from several large language model (LLM) agents by voting or by discussion. However, they both have specific limitations, especially on hard problems. Majority voting selects the most frequent answer, so it discards correct answers that are not in the majority. Discussion lets agents read each other's solutions to reach a consensus, but agents tend to conform to the majority regardless of its correctness. Motivated by prediction markets, a human institution in which betting against a wrong majority is the most profitable action, we propose ReValue, a training-free framework in which agents bet on candidate answers. ReValue opens a market whose prices follow how often each answer appears, so that minority answers are cheap and pay the most when they are correct. Experiments on seven benchmarks with three open-weight models show that ReValue outperforms single-model and multi-agent baselines, improving over the strongest baseline by 3.7% on HLE, 6.0% on BeyondAIME, 8.6% on ARC-AGI-1, and 18.5% on ARC-AGI-2. On HLE, ReValue recovers more correct minority answers than a discussion (53.9% vs. 47.1%), and its agents overturn a correct majority less than half as often (6.4% vs. 15.4%). Finally, we show that a small amount of labeled data is enough to predict when the market beats simple voting, and choosing between the two with this prediction further improves accuracy.

</details>

---

### [[20_Research/Papers/世界模型/Towards_a_medical_world_model_architecture,_roadmap_and_endgame|Towards a medical world model: architecture, roadmap and endgame]]

![[assets/2612.26808_figure.png|800]]

- **arXiv**: [2612.26808](https://arxiv.org/abs/2612.26808)
- **PDF**: https://arxiv.org/pdf/2612.26808
- **详细分析**: [[20_Research/Papers/世界模型/Towards_a_medical_world_model_architecture,_roadmap_and_endgame|Towards a medical world model: architecture, roadmap and endgame]]
- **作者**: Xiaofan Zhang, Hongsheng Li, Qi Dou, Xiangde Luo, Jingsheng Lin, Xiaolong Qi, Kang Li, Jiahong Dong, Xianqun Fan, Dimitris Metaxas, Guang Ning, Shaoting Zhang
- **cs 子类**: cs.AI
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型
- **相关性评分**: 1.1（加权：大模型 0.1，世界模型 1）
- **关联关键词**: Agent, WorldModel

#### 研究背景与动机

《Towards a medical world model: architecture, roadmap and endgame》归入 世界模型、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Artificial intelligence (AI) systems can now interpret medical images, take a patient history through dialogue and, increasingly, act as agents. To learn from the consequences of their actions, these agents need an environment that can simulate those consequences. Patient care offers little room for learning by trial and error. Medicine has used simulation for decades to practice encounters, rehearse procedures and study how patients respond to treatment. It also organizes its knowledge into practice, form and function. We argue that medicine's simulators and this division of its knowledge, combined with recent advances in world models, define the architecture of a medical world model. It has three layers that follow this division: an interactive layer for encounters and procedures, a structural layer for anatomy, and a dynamic layer for physiology and the course of health and disease over time. Each layer is checked against the discipline it draws on, and approaches to world modeling from AI and from medicine can each contribute to one or more layers. Models of each layer, now mostly built and used separately, would first be coupled decision by decision and then integrated into one jointly learned model. The endgame is a model from which a digital twin can be made for each person and updated as their condition changes. On that twin, a treatment's outcome over days, months and years could be forecast before it is given. The same model could also be sampled as a virtual population or populated with a hospital's patients, staff and resources, to serve drug and device development, the training of clinicians, the testing of AI agents and the organization of care.

</details>

---

### [[20_Research/Papers/大模型/Context_as_Action_Composable_Language_Interventions_for_Time-Series_World_Models|Context as Action: Composable Language Interventions for Time-Series World Models]]

![[assets/2612.26681_first_page.png|800]]

- **arXiv**: [2612.26681](https://arxiv.org/abs/2612.26681)
- **PDF**: https://arxiv.org/pdf/2612.26681
- **详细分析**: [[20_Research/Papers/大模型/Context_as_Action_Composable_Language_Interventions_for_Time-Series_World_Models|Context as Action: Composable Language Interventions for Time-Series World Models]]
- **作者**: Gary Simethy, Daniel Ortiz-Arroyo, Petar Durdevic
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习, 大模型
- **相关性评分**: 1.22（加权：大模型 0.1，强化学习 0.16，世界模型 0.96）
- **关联关键词**: Multimodal, RL, WorldModel

#### 研究背景与动机

《Context as Action: Composable Language Interventions for Time-Series World Models》归入 世界模型、强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multimodal time-series forecasters typically fuse text context into a series representation as an input feature. When text describes an intervention (such as a scheduled outage, price cap, or policy shock), we argue it should instead act on a latent world model, just as actions do in model-based control. We build a two-stage JEPA world model whose predictor receives text events with externally provided onset timestamps on a causal timeline, affecting predictions only from each event's onset onward. At matched parameters, data, and training budget, we compare this actuation interface against one-shot cross-attention and concatenation fusion on our synthetic causal benchmark (SynthCW) and RealCW, a new semi-synthetic benchmark injecting language interventions with exact ground-truth effects into real series. Our main finding is a composition law: the advantage is small for a single event, but grows with the number of composed interventions $K$. Theory and a timing knockout (closing 36-42% of the gap) trace this to onset timing: onset-blind summaries incur error growing linearly in $K$. Adding numeric onsets to one-shot fusion suffices for ranking additive effects on RealCW, whereas our causal interface retains the lead on dynamical effects (SynthCW) and timed ranking. Across a 4x capacity increase, tested fusion controls gain no average CRPS from text while actuation preserves its gain, and supports goal-conditioned intervention selection over discrete schedules as well as energy demand-response ranking.

</details>

---

### [[20_Research/Papers/大模型/Explicit_Intelligence_Scaling_Real-Time_and_Closed-Loop_Code-as-Policies_for_Robot_Deployments|Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments]]

![[assets/2612.26639_first_page.png|800]]

- **arXiv**: [2612.26639](https://arxiv.org/abs/2612.26639)
- **PDF**: https://arxiv.org/pdf/2612.26639
- **详细分析**: [[20_Research/Papers/大模型/Explicit_Intelligence_Scaling_Real-Time_and_Closed-Loop_Code-as-Policies_for_Robot_Deployments|Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments]]
- **作者**: Jianfei Guo, Yufeng Jin, Weiran Liao, Qian Wang, Anrui Wang, Xiaogang Jia
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.3，大模型 0.2，机器人 1.1）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-horizon manipulation faces a long tail of scenarios, objects, and exceptions. Learned policies keep capability in network weights and pay for each new scenario and task with demonstrations and retraining; LLM coding agents that reason at run time pay on every execution. We present explicit intelligence, which represents every robot task, from a single pick-and-place to a multi-hour workflow, as one nested statechart of interpretable programs: pre-compiled, parametric code-as-policies built from a shared atomic skill library. Coding agents iterate the statechart offline in a real2sim2real proving ground, a structured, physics-aligned digital twin of the scenario that matches the real robot down to its command-to-joint chain. We then deploy the statechart on the real robot as is. Explicit intelligence is efficient and real-time: one pre-compiled skill plans the whole motion in real time for any goal in the goal domain, with no LLM inference when planning and acting. It is closed-loop, and therefore robust and safe to deploy: an inner loop in every atomic skill tolerates state estimation error and refines the planned motion periodically; an outer-loop vision monitor reports deviations, and the statechart then enters recovery branches upon need, so the robot never acts outside its statechart. It is scalable: for a new failure or a new task, we only need to teach it once, with a few photos or a sentence as guidance and 2-20 iterations in the twin. Transferring a skill to a new scenario only requires changing a few parameters or lines of code. On a real mobile manipulator, one program picks and places continuously and fully autonomously at a shelf: 240 pick-and-places per hour, with a pause of under 1 s between them to look and plan. In a kitchen twin, a table-setting task of 19 subtasks executes as one statechart built from the same atomic skill library.

</details>

---

### [[20_Research/Papers/世界模型/Digital_World_Models_Foresight_on_Cloud_by_Learning_the_Physics_of_Infrastructure|Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure]]

![[assets/2612.26213_first_page.png|800]]

- **arXiv**: [2612.26213](https://arxiv.org/abs/2612.26213)
- **PDF**: https://arxiv.org/pdf/2612.26213
- **详细分析**: [[20_Research/Papers/世界模型/Digital_World_Models_Foresight_on_Cloud_by_Learning_the_Physics_of_Infrastructure|Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure]]
- **作者**: Annah Augier, Arthur Chevalier, Benjamin Rey, Tony Tung
- **cs 子类**: cs.AI
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 大模型
- **相关性评分**: 1.1（加权：大模型 0.1，世界模型 0.8，机器人 0.2）
- **关联关键词**: Agent, Robotics, Security

#### 研究背景与动机

《Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure》归入 世界模型、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：GIFT-Eval, WhatIf-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We introduce Digital World Models (DWMs), a family of novel world models that learn the physics of clouds. Cloud infrastructure downtime already costs hundreds of billions of dollars a year, while AI agents are increasing system failures and security breaches at machine speed, making maintenance challenging. Existing solutions rely on observability and are reactive. They detect incidents only after they happen. World models let physical AI predict consequences of actions, in the real world (e.g., robotics and self-driving cars). In the cloud, we model system load, API calls and telemetry as a dynamical system. We present two DWMs: (1) cloud-1, a latent predictive model, designed to learn how an environment responds to users and agents, predicts events ahead of time to prevent incidents and maintain systems in a healthy state. (2) cloud-g, a diffusion model that generates realistic cloud scenarios and serves as a simulator. We evaluate them, in a first study, on scenario workloads run on real infrastructure, always on environments or sessions unseen in training. Both DWMs, with 1.3M and 8.0M parameters respectively, outperform 29 forecasting models run in more than 50 configurations, including state-of-the-art time-series foundation models (up to 2.5B parameters) given covariates and fine-tuned when possible. The specificity of infrastructure data makes this problem uncharted. DWMs are paving the way with next-gen intelligence to provide foresight to clouds.

</details>

---

### [[20_Research/Papers/强化学习/When_a_Wrong_Draft_Lingers_Markov-Consistent_Policy_Optimization_for_Math_Reasoning|When a Wrong Draft Lingers: Markov-Consistent Policy Optimization for Math Reasoning]]

![[assets/2612.26098_first_page.png|800]]

- **arXiv**: [2612.26098](https://arxiv.org/abs/2612.26098)
- **PDF**: https://arxiv.org/pdf/2612.26098
- **详细分析**: [[20_Research/Papers/强化学习/When_a_Wrong_Draft_Lingers_Markov-Consistent_Policy_Optimization_for_Math_Reasoning|When a Wrong Draft Lingers: Markov-Consistent Policy Optimization for Math Reasoning]]
- **作者**: Xiang Chen, Futao Su, Kong Wang, Yan Wu, Jiayi Chen
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《When a Wrong Draft Lingers: Markov-Consistent Policy Optimization for Math Reasoning》归入 强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A model receives a math problem, a discarded attempt, and a working state from which it can finish the solution. How much does the discarded attempt still matter? We compare an incorrect attempt on the same problem with an equally long attempt on another problem. On 63 MATH development questions, a GRPO-trained Qwen3-4B solver loses 20.63 accuracy points when the unrelated attempt is replaced by the same-problem error. We introduce Markov-Consistent Policy Optimization (MPO). It replays a successful continuation twice and trains the policy exposed to the error to match its predictions with the draft removed. At equal generation budgets, MPO reduces this difference to 8.33 points, primarily by improving accuracy with same-problem errors. On a second development panel the direction agrees, with an interval that includes zero. On public Minerva problems, accuracy improves with and without the draft, yet the gap grows. These results distinguish progress in solving problems from progress in ignoring obsolete evidence.

</details>

---

### [[20_Research/Papers/大模型/BlinkAgent_Rethinking_On-Device_VLM_Inference_for_Low-Latency_Mobile_GUI_Agents|BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents]]

![[assets/2612.26032_figure.png|800]]

- **arXiv**: [2612.26032](https://arxiv.org/abs/2612.26032)
- **PDF**: https://arxiv.org/pdf/2612.26032
- **详细分析**: [[20_Research/Papers/大模型/BlinkAgent_Rethinking_On-Device_VLM_Inference_for_Low-Latency_Mobile_GUI_Agents|BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents]]
- **作者**: Chihun Choi, Jungyoon Shin, Hyosu Kim, Sunjae Lee, Sangeun Oh
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.0（加权：大模型 1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AndroidWorld, MobileAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

On-device mobile GUI agents promise to operate smartphone apps for users without the privacy, cost, and availability concerns of cloud-hosted models. Yet today's agents, built on small vision-language models (VLMs), remain slow: with NPU acceleration on a flagship smartphone, we measure 26.1-32.5 seconds for two-step tasks and up to 95.2 seconds for more complex ones, at least 79.6% of which is model inference. The bottleneck lies in the VLM inference pipeline: at every step, prefill processes over a thousand visual tokens and decoding runs the language model tens to hundreds of times. We present BlinkAgent, a fully on-device agent that restructures the pipeline to cut inference latency without accuracy loss. BlinkAgent first applies UI-aware token reduction: it groups visual tokens by UI element using the accessibility tree and keeps only a few representatives per group. It then predicts actions directly from a single prefill pass while decoding only when text is needed. To sustain these savings across steps, it carries each past step as a few dozen learned tokens rather than a screenshot. On a Galaxy S26 Ultra, averaged across three benchmarks, BlinkAgent takes 2.05 seconds of inference per step, 2.2$\times$ faster than the fastest baseline, and improves the task success rate by 10.7 percentage points over the most accurate baseline; it also completes ten everyday tasks up to 3.46$\times$ faster.

</details>

---

### [[20_Research/Papers/大模型/ModCue_Model-Based_Failure_Attribution_for_LLM-Based_Multi-Agent_Systems|ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems]]

![[assets/2612.26013_first_page.png|800]]

- **arXiv**: [2612.26013](https://arxiv.org/abs/2612.26013)
- **PDF**: https://arxiv.org/pdf/2612.26013
- **详细分析**: [[20_Research/Papers/大模型/ModCue_Model-Based_Failure_Attribution_for_LLM-Based_Multi-Agent_Systems|ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems]]
- **作者**: Ranjun Peng, Xuan Xie, Zhijie Wang
- **cs 子类**: cs.AI, cs.SE
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.0（加权：大模型 1）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In large language model (LLM)-based multi-agent systems, early errors propagate across turns before task failure. Failure attribution identifies the responsible agent (WHO) for the earliest decisive error and its fault step (WHEN). However, existing methods require repeated LLM queries, ground-truth task answers, task re-execution, LLM fine-tuning, or internal access without modeling observable step transitions. In this work, we propose ModCue, a model-based method that extracts $\langle \textit{Agent}, \textit{Action}, \textit{State} \rangle$ triples in one LLM call per trace. From annotated failure traces, ModCue learns term suspiciousness scores for field and Action-State interaction terms, groups steps into abstract states, and estimates a discrete-time Markov chain (DTMC). For a new trace, it sums normalized content scores by agent for WHO and weights that agent's scores with DTMC transition surprisal to locate WHEN without further LLM queries. On Who&amp;When across three LLM backbones, ModCue outperformed CHIEF, FALAT, and FAMAS in overall WHO and exact WHEN accuracy, reaching 68.37% WHO and 37.77% exact WHEN with DeepSeek-V4-Flash. It also reduced token consumption by 84.3%-85.2% over CHIEF and 48.8%-53.2% over FALAT, whereas FAMAS used 241-289 times as many tokens.

</details>

---

### [[20_Research/Papers/具身智能/SeamPrune_One_Visual-Token_Pruner_for_Any_Driving_VLA|SeamPrune: One Visual-Token Pruner for Any Driving VLA]]

![[assets/2612.25979_figure.png|800]]

- **arXiv**: [2612.25979](https://arxiv.org/abs/2612.25979)
- **PDF**: https://arxiv.org/pdf/2612.25979
- **详细分析**: [[20_Research/Papers/具身智能/SeamPrune_One_Visual-Token_Pruner_for_Any_Driving_VLA|SeamPrune: One Visual-Token Pruner for Any Driving VLA]]
- **作者**: Jiayan Deng, Zhengnan Deng, Peng Xu, Pei Long, Shaohua Wan
- **cs 子类**: cs.AI, cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.3（加权：具身智能 1.2，大模型 0.1）
- **关联关键词**: Multimodal, Agent

#### 研究背景与动机

《SeamPrune: One Visual-Token Pruner for Any Driving VLA》归入 具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AutoVLA, FastDriveVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Driving vision-language-action models spend their inference on thousands of visual tokens. Most existing pruning methods read attention to decide which tokens to drop, which means those language-model layers are already paid; while a fixed rule at the vision-language interface avoids that cost, it does not travel as a trained scorer. SeamPrune learns the score at that interface. An 18,561-parameter MLP reads 14 width-free statistics (11 on single-frame layouts), trained once by distilling a fixed layer-12 attention row; at test time no language-model layer runs before the cut. On all 11,576 NAVSIM scenarios, keeping half and 30% of the visual tokens costs only 0.06 and 0.05 points of Predictive Driver Model Score (PDMS) --- both intervals contain zero, statistically tied with attention-reading SOTA --- while random and uniform pruning at the same budgets lose 5.08 and 4.21 points. The method runs at 1.27x and 1.45x end-to-end (+27%/+45% speedup), the lowest latency of any arm. The same 14-d weights transfer across scale (8B to 2B InternVL, 0.09 points) and family (AutoVLA-3B/Qwen2.5-VL, 0.62 points); on single-frame layouts, where three statistics degenerate, a dimension-aligned 11-d variant runs closed-loop CARLA, where route completion rises by 39 points with driving score unchanged. On three first-person games, with no game data, the same checkpoint posts the highest firing rate of any arm (88.1%, against 39.3% for FastV), and in real-time play the agent it drives moves more smoothly, responds more promptly, and its per-round kills essentially always beat the no-pruning baseline.

</details>

---

### [[20_Research/Papers/大模型/Codar-Bio-Bench_Evaluating_Autonomous_Agents_on_Open-Ended_Bioinformatics_Studies_with_Evidence-Grounded_Multimodal_Scoring|Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring]]

![[assets/2612.25928_figure.png|800]]

- **arXiv**: [2612.25928](https://arxiv.org/abs/2612.25928)
- **PDF**: https://arxiv.org/pdf/2612.25928
- **详细分析**: [[20_Research/Papers/大模型/Codar-Bio-Bench_Evaluating_Autonomous_Agents_on_Open-Ended_Bioinformatics_Studies_with_Evidence-Grounded_Multimodal_Scoring|Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring]]
- **作者**: Zhangchi Feng, Yangyifei Luo, Zhuoxiao Yang, Yuen Zeng, Wenhao Fang, Peilin Li, Junye Zhang, Tao Zhou, Chenyang Wang, Chenhui Zhu, Yilin Zhang, Tianyang Gao...
- **cs 子类**: cs.AI, cs.CL, cs.SE
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.05（加权：大模型 1.05）
- **关联关键词**: Multimodal, Agent

#### 研究背景与动机

《Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：BiomniBench, BixBench, Codar-Bio-Bench, DiscoveryBench, FigQA, GenomeQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In open-ended bioinformatics research, several analyses can support defensible conclusions. Evaluating an autonomous agent therefore requires assessing how it justifies its claims, even when no single reference answer exists. We introduce Codar-Bio-Bench, a benchmark of 20 studies on public datasets (0.39 MB-16.4 GB). Agents choose and execute an analysis in a sandbox, then submit a report, figures, and source tables. A multimodal judge assesses the research and checks plots against their sources. Code aggregates grades across 347 research criteria and 62 figure units, applies error caps, and verifies quotations from execution logs. We report process scores and resource use separately. Across 15 configurations (300 runs), the spread in mean scores is 34.61 points for eight agents on DeepSeek-V4.1-Flash-1017 (44.70-79.32) and 34.68 for eight models in Codar (57.09-91.76), using unrounded means. Of 160 runs in the model comparison, 120 score at least 70, but only 95 also meet the validation requirements for a strict pass. Across agents, reproducibility trails question framing by 46.9 percentage points on average, and figure legibility trails chart selection by 29.4 percentage points. Aggregate scores alone cannot establish whether an agent performed the required validation checks.

</details>

---

### [[20_Research/Papers/具身智能/Benchmarking_and_Advancing_Physical_Reasoning_in_Large_Language_Models_Through_Agents|Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents]]

![[assets/2612.25837_first_page.png|800]]

- **arXiv**: [2612.25837](https://arxiv.org/abs/2612.25837)
- **PDF**: https://arxiv.org/pdf/2612.25837
- **详细分析**: [[20_Research/Papers/具身智能/Benchmarking_and_Advancing_Physical_Reasoning_in_Large_Language_Models_Through_Agents|Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents]]
- **作者**: Raghavendra Thakur, Bhavya Thakur
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型, 机器人, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.3，大模型 1.1，机器人 0.4）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents》归入 大模型、机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PIQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot that handles objects needs some working knowledge of how they behave, and most language systems were not built for that. We ask whether an off-the-shelf large language model (LLM), given the right scaffolding, can act as a physical reasoning engine for robotics without any specialized training. We built a 200-case benchmark covering ten physics domains from manipulation and locomotion, and specified nine agent architectures, of which seven are scored: six LLM agents and one non-LLM simulator used as a reference. The LLM agents range from plain prompting and chain-of-thought to retrieval-augmented generation (RAG) and executable Python. A hybrid agent that combines retrieval, staged derivation, and code execution scores 0.676 on our composite metric, against 0.157 for the vanilla baseline. Its lead over the Python-only agent is only 0.018, though, and a tool-usage term in the rubric accounts for all of it: without that term the two agents are tied at 0.685 and 0.682. All results come from single runs. The data support the value of a stronger base model, retrieval, executable arithmetic, and a visible derivation. They do not show that stacking retrieval on code execution helps. The weakest categories for the best agents are safety-critical edge cases, grip-force constraints, and elastic deformation; multi-step problems are among the easiest.

</details>

---

### [[20_Research/Papers/具身智能/ADAPT-M_Adaptive_Observation-Conditioned_Priors_for_Multi-Task_Robotic_Manipulation|ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation]]

![[assets/2612.25728_figure.png|800]]

- **arXiv**: [2612.25728](https://arxiv.org/abs/2612.25728)
- **PDF**: https://arxiv.org/pdf/2612.25728
- **详细分析**: [[20_Research/Papers/具身智能/ADAPT-M_Adaptive_Observation-Conditioned_Priors_for_Multi-Task_Robotic_Manipulation|ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation]]
- **作者**: Litao Liu, Qi Zhang, Sixu Lin, Yunpeng Qing, Haoran Zhang, Yifan Han, Pengfei Yi, Shaopeng Zhai, Jingjin Yu
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 3.42（加权：具身智能 1.8，强化学习 0.36，世界模型 0.16，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OpenVLA, PEARL, SPiRL, TACO-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Conditional variational autoencoder (CVAE) action heads enable single-pass continuous action generation, but have largely been replaced in recent vision-language-action (VLA) systems by diffusion, flow-matching, or discrete-token heads. ACT-style CVAE heads deploy a fixed, observation-independent latent prior, creating a train-inference mismatch. We propose ADAPT-M, a CVAE action head with an adaptive prior that predicts latent statistics from deployable observations. For a fixed posterior and decoder, the expected posterior-prior Kullback-Leibler (KL) divergence splits into an irreducible conditional-information term and a reducible prior-approximation term, and any adaptive prior family containing the fixed prior attains a KL no larger than it. Changing only the prior, ADAPT-M improves average supervised fine-tuning (SFT) success from 94.8% to 97.5% on LIBERO and from 58.3% to 65.8% on RoboTwin2.0 before any reinforcement learning. Residual refinement over the frozen adaptive-prior policy reaches 98.6% and 79.5% while cutting steps to success by 16.2%, and transfers to a physical dual-arm platform without real-robot fine-tuning. Under a matched budget, the adaptive-prior head also outperforms diffusion, flow-matching, and normalizing-flow heads, positioning adaptive-prior CVAEs as competitive and extensible VLA action heads.

</details>

---

### [[20_Research/Papers/大模型/DesignAgent_Efficient_and_Adaptive_Search_Framework_for_Robot_Morphology_Design|DesignAgent: Efficient and Adaptive Search Framework for Robot Morphology Design]]

![[assets/2612.25718_figure.png|800]]

- **arXiv**: [2612.25718](https://arxiv.org/abs/2612.25718)
- **PDF**: https://arxiv.org/pdf/2612.25718
- **详细分析**: [[20_Research/Papers/大模型/DesignAgent_Efficient_and_Adaptive_Search_Framework_for_Robot_Morphology_Design|DesignAgent: Efficient and Adaptive Search Framework for Robot Morphology Design]]
- **作者**: Litao Liu, Pengfei Yi, Enze Yuan, Zilin Yuan, Haoran Du, Ishaan Myrie, Yifan Han, Wenbo Yu, Xiyu Ke, Jingjin Yu
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.3，大模型 0.2，机器人 1.1）
- **关联关键词**: LLM, Robotics, RL

#### 研究背景与动机

《DesignAgent: Efficient and Adaptive Search Framework for Robot Morphology Design》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EvoGym。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Designing high-performing artifacts under hard validity constraints and expensive evaluations remains challenging. LLM-based methods often spend substantial tokens on low-level design edits, whereas specialized optimizers typically require offline data collection and model training. We present DesignAgent, a model-agnostic agentic search framework that separates strategic reasoning from low-level design operations. At each iteration, the LLM formulates a testable design hypothesis and selects a high-level search action with explicit arguments, while grammar-aware tools generate, validate, and evaluate candidate designs. We instantiate DesignAgent for robot morphology design in RoboGrammar and introduce DesignArena, a controlled benchmark that compares methods under a shared grammar, controller, terrain, and evaluation budget. On the Flat terrain, the best DesignAgent runs with Claude Opus 4.8 and with the best-performing open-weight model reach rewards of 6.12 and 6.07, compared with 5.70 for GLSO, the strongest baseline, without offline data collection or model pretraining. DesignAgent runs approximately $18\times$ faster than GLSO including its offline setup and uses approximately $17\times$ fewer LLM tokens per simulation than a RoboMorph-style re-prompting loop. A learned experience gate further improves reward by up to 0.56 over the ungated variant and reaches 99.0% of the full-budget performance using only one-tenth of the simulation budget.

</details>

---

### [[20_Research/Papers/具身智能/RoboQuiz_1.0_Towards_General_Physical_Agents|RoboQuiz 1.0: Towards General Physical Agents]]

![[assets/2612.25717_figure.png|800]]

- **arXiv**: [2612.25717](https://arxiv.org/abs/2612.25717)
- **PDF**: https://arxiv.org/pdf/2612.25717
- **详细分析**: [[20_Research/Papers/具身智能/RoboQuiz_1.0_Towards_General_Physical_Agents|RoboQuiz 1.0: Towards General Physical Agents]]
- **作者**: Xiaobao Wei, Weimin Ouyang, Bohua Zhang, Hao Jiang, Jixian Wu, Ziyi Wang, Zhimo Song, Yang Ding, Yichen Guo, Jiajun Cao, Sixiang Chen, Siyuan Qian...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.6，大模型 0.4，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《RoboQuiz 1.0: Towards General Physical Agents》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：EmbodiedBench, OpenEQA, Real-World, RoboVQA, VLABench, VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A general physical agent must understand a goal, anticipate the consequences of its actions, and adapt as it acts. RoboQuiz 1.0 evaluates these abilities across four tracks: embodied agency, physical foresight, simulation deployment, and real-world deployment. The simulation tracks share task goals and cases across visual, semantic, and behavioral shifts, as well as failure recovery, while the hardware track uses independent physical trials. The benchmark combines cognitive probes, future-video prediction, simulated execution, and real-robot deployment to measure how well systems connect understanding with action. We find that correct task judgments do not guarantee successful execution, higher visual fidelity is associated with lower end-effector error, and showing a forecast does not reliably repair a failed plan. Grasp stability is more closely associated with simulation success than lower jerk, and policy rankings differ between simulation and hardware. RoboQuiz also supports an agentic evaluation procedure that studies execution failures and revises the control interface while keeping executor models fixed. The revised interface improves task completion for all three executors on tasks held out from refinement.

</details>

---

### [[20_Research/Papers/大模型/NavRSI_Navigating_Multi-Objective_Recursive_Self-Improvement_of_Agent_Harnesses|NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses]]

![[assets/2612.25663_figure.png|800]]

- **arXiv**: [2612.25663](https://arxiv.org/abs/2612.25663)
- **PDF**: https://arxiv.org/pdf/2612.25663
- **详细分析**: [[20_Research/Papers/大模型/NavRSI_Navigating_Multi-Objective_Recursive_Self-Improvement_of_Agent_Harnesses|NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses]]
- **作者**: Chengzhi Liu, Zhuo Liu, Yichen Guo, Yanqing Liu, Yuxiang Lai, Zhen Zhang, Xin Yu, Yuzhe Yang, Xin Eric Wang
- **cs 子类**: cs.AI, cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.95（加权：大模型 0.95）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RSI must balance multiple competing objectives, including task utility, safety, token consumption, and tool-call cost. This raises two fundamental questions: (1) Can existing Agent RSI identify the right optimization direction? (2) Once the direction is identified, can it effectively modify the harness to achieve reliable multi-objective gains? To address these questions, we propose \textbf{NavRSI}, a closed-loop framework for multi-objective Agent RSI. The framework uses the evolving Pareto frontier to dynamically guide search, improving underperforming objectives while exploring under-covered trade-off regions. We further introduce \textbf{NavSkill}, a lightweight, evolving skill base that distills per-objective experience from previous successes and failures to guide targeted hook modifications while preserving previous gains. Experiments across four agent benchmarks and five backbone models under matched optimization token budgets demonstrate that our approach outperforms representative baselines in both best-harness overall score and Pareto frontier hypervolume, while exhibiting strong cross-benchmark generalization and robustness to alternative proposers and agent harnesses.

</details>

---

### [[20_Research/Papers/大模型/Large_Language_Models_on_Social_Robots_The_Cost_of_Remote_Placement_and_a_Pre-Build_Decision_Procedure|Large Language Models on Social Robots: The Cost of Remote Placement and a Pre-Build Decision Procedure]]

![[assets/2612.25201_first_page.png|800]]

- **arXiv**: [2612.25201](https://arxiv.org/abs/2612.25201)
- **PDF**: https://arxiv.org/pdf/2612.25201
- **详细分析**: [[20_Research/Papers/大模型/Large_Language_Models_on_Social_Robots_The_Cost_of_Remote_Placement_and_a_Pre-Build_Decision_Procedure|Large Language Models on Social Robots: The Cost of Remote Placement and a Pre-Build Decision Procedure]]
- **作者**: Zhiwu Yin, Jianbiao Dai
- **cs 子类**: cs.AI, cs.CL, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.25（加权：具身智能 0.3，大模型 0.25，机器人 0.7）
- **关联关键词**: LLM, Robotics, Systems

#### 研究背景与动机

《Large Language Models on Social Robots: The Cost of Remote Placement and a Pre-Build Decision Procedure》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：可见文本中未给出明确实验数字或完整对比表。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Between 2023 and 2026, social robotics adopted large language models by placing them off the device; this critical review asks what that placement cost in deployment, interaction, and evidence. It reads the literature for four things: where computation runs, how interaction fails, what affect is claimed against what is measured, and how strong the evidence is. The corpus converged on one architecture: speech recognition, a language model, and speech synthesis chained through remote calls. Response time is therefore a chain property, and reported failures concern timing, not comprehension. Affect is claimed as a competence but evidenced predominantly in how users perceive the robot. Computation splits by function, with perception typically on the robot and cognition off it. Relational claims rest on single-session evidence. None of this is hidden; prior reviews say so. Yet no system paper in this corpus acts on it. On-device components are published, including a quantized 13-billion-parameter model answering in about one second on one GPU. Missing is not capability but the decision that places each part and reports its spending. The review offers a deployment framework assigning each capability a tier with costs, and an evaluation contract stating what each allocation owes readers. Adopting the contract needs nothing new but the vocabulary and form supplied here.

</details>

---
