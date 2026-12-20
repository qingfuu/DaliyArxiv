# cs.AI | Artificial Intelligence | 2026-12-18

#arxiv #ComputerScience

**论文数**: 36

### [[20_Research/Papers/具身智能/What_Your_Policy_Cannot_See_Robot_Data_Curation_via_Observability_Estimation|What Your Policy Cannot See: Robot Data Curation via Observability Estimation]]

![[assets/2612.29411_figure.png|800]]

- **arXiv**: [2612.29411](https://arxiv.org/abs/2612.29411)
- **PDF**: https://arxiv.org/pdf/2612.29411
- **详细分析**: [[20_Research/Papers/具身智能/What_Your_Policy_Cannot_See_Robot_Data_Curation_via_Observability_Estimation|What Your Policy Cannot See: Robot Data Curation via Observability Estimation]]
- **作者**: Tian Gao, Zhengxu Yan, Anubha Mahajan, Rohan Tan Bhowmik, Joey Hejna, Dorsa Sadigh, Chelsea Finn
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《What Your Policy Cannot See: Robot Data Curation via Observability Estimation》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot imitation learning performance depends critically on the quality of demonstration data. Even successful demonstrations may omit action-relevant information, an aspect of data quality that remains underexplored in robot data curation. We introduce FOCUS, an information-theoretic framework for quantifying observability in offline robot demonstrations, defined as the extent to which policy observations contain the action-relevant information needed to determine an appropriate action. Our key idea is to test whether an auxiliary observation provides information about the demonstration action beyond what is contained in the policy observation. We instantiate this idea using conditional mutual information between the auxiliary observation and actions given policy observations. We use the resulting observability scores to rank demonstrations, filter those with low observability, and train imitation learning policies on the retained data. Empirically, our scores generally rank demonstrations in agreement with human observability judgments across two simulated and four real-robot manipulation tasks. Across six manipulation tasks, FOCUS improves closed-loop policy success by an average of 20.5 percentage points over training on the full dataset while retaining only 60% of the demonstrations.

</details>

---

### [[20_Research/Papers/具身智能/Benchmarking_Embodied_Fluid_Intelligence|Benchmarking Embodied Fluid Intelligence]]

![[assets/2612.29393_figure.png|800]]

- **arXiv**: [2612.29393](https://arxiv.org/abs/2612.29393)
- **PDF**: https://arxiv.org/pdf/2612.29393
- **详细分析**: [[20_Research/Papers/具身智能/Benchmarking_Embodied_Fluid_Intelligence|Benchmarking Embodied Fluid Intelligence]]
- **作者**: Boyang Deng, Carl Vondrick, Raja Giryes, Santhosh Kumar Ramakrishnan, Kevin Chen, Gordon Wetzstein, Philipp Krähenbühl, Vladlen Koltun
- **cs 子类**: cs.AI, cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.3（加权：具身智能 1.2，大模型 0.1）
- **关联关键词**: Agent, EmbodiedAI

#### 研究背景与动机

《Benchmarking Embodied Fluid Intelligence》归入 具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ESI-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The agent must infer the environment's objective from the layout and appearance of the environment itself -- and then achieve the objective by physically manipulating the environment's mechanisms. Our experimental results indicate that embodied fluid intelligence in frontier models has undergone a dramatic transformation. The success rate of frontier models on Flint went from 25.6% for Claude Opus 4.8 (released in late May 2026) to 98.1% for Gemini 4 Neon (released in November 2026) -- a 39x reduction in failure rate in six months. In comparison, human testers solved 92.9% of Flint environments on average. We perform extensive analyses that shed light on this transformation and highlight opportunities for further advancing embodied fluid intelligence.

</details>

---

### [[20_Research/Papers/强化学习/DangerWorld_for_Safer_Policy_Learning_Safety-critical_World_Models_for_Safer_Autonomous_Driving_Policies|DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies]]

![[assets/2612.29367_figure.png|800]]

- **arXiv**: [2612.29367](https://arxiv.org/abs/2612.29367)
- **PDF**: https://arxiv.org/pdf/2612.29367
- **详细分析**: [[20_Research/Papers/强化学习/DangerWorld_for_Safer_Policy_Learning_Safety-critical_World_Models_for_Safer_Autonomous_Driving_Policies|DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies]]
- **作者**: Shuhong Zheng, Sushant Veer, Thomas Tian, Han Qi, Yulong Cao, Chaowei Xiao, Yan Wang, Igor Gilitschenski, Boris Ivanovic, Marco Pavone, Xinshuo Weng
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: RL, WorldModel

#### 研究背景与动机

《DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies》归入 世界模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：DangerWorld, DemonWorld, NominalWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation. However, current world models are predominantly trained on safe driving clips and are therefore biased towards generating nominally safe future rollouts, even when the observed driving history indicates unsafe behavior in safety-critical scenarios. To address this, we present DangerWorld, a controllable safety-critical world model that can generate safe and unsafe driving futures conditioned on visual history, ego meta-action, and a desired safety label. Specifically, we first adapt a pretrained world model to a limited collection of real unsafe videos and use it to generate hazardous continuations from nominal driving histories, expanding the available safety-critical training data. We then combine the simulated unsafe videos with real safe videos to train the final model for controllable generation of safe and unsafe futures. Beyond simulating hazardous scenarios, DangerWorld provides a framework for evaluating and improving the safety of driving policies. Using our generated safety-critical driving videos, we curate an open-loop safety benchmark for evaluating the safety of driving policies, and derive a safety-critical training set with ego vehicle's recovery trajectories for policy fine-tuning. Comprehensive experiments demonstrate that fine-tuning on our curated safety-critical data substantially improves the safety of existing driving policies across both open-loop and closed-loop evaluation benchmarks, including a nearly 80% reduction in unsafe driving behaviors. Our project website is available at https://zsh2000.github.io/dangerworld/.

</details>

---

### [[20_Research/Papers/具身智能/SwiftWAM_Rolling_Multi-Horizon_Latent_World-Action_Models_from_Scratch_for_Real-Time_Manipulation|SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation]]

![[assets/2612.29342_figure.png|800]]

- **arXiv**: [2612.29342](https://arxiv.org/abs/2612.29342)
- **PDF**: https://arxiv.org/pdf/2612.29342
- **详细分析**: [[20_Research/Papers/具身智能/SwiftWAM_Rolling_Multi-Horizon_Latent_World-Action_Models_from_Scratch_for_Real-Time_Manipulation|SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation]]
- **作者**: Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang, Daquan Zhou
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 大模型
- **相关性评分**: 1.4（加权：具身智能 0.6，大模型 0.1，世界模型 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；实时应用对效率提出要求；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：CoBoVLA, GSR-ParaVLA, MIKASA-Robo-VLA, MME-VLA, OpenVLA, RageVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinders high-frequency closed-loop control on consumer GPUs. To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-matching WAM trained from scratch on frozen compact visual features. At each step, SwiftWAM advances dense near-term and sparse far-horizon slots with a single rolling denoising step and passes only the near-term plan to a language-blind inverse dynamics model (IDM), while natively supporting feature canonicalization and full-episode memory. On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-billion pretrained models (including $π_{0.5}$ fine-tuned on the same 3D re-rendered data). Across the LIBERO family, a 0.85B SwiftWAM outperforms all standard-trained pretrained models on natural-language paraphrasing without paraphrase augmentation (80.7%), matches or surpasses the 12.4B Fast-WAM across visual perturbation, relayout, and paraphrase suites, and reaches 97.1% on LIBERO-Para with SwiftWAM-Async. With full-episode history, a 55M-WM SwiftWAM reaches 66.4% on MIKASA-Robo-VLA hidden-cue tasks, outperforming the memory-augmented MME-VLA baseline (21.0%). Deployed on a single RTX 4090, a 0.63B SwiftWAM-Async runs closed-loop at 15-30 Hz, smoothly completing long-horizon manipulation tasks.

</details>

---

### [[20_Research/Papers/大模型/Negotiation-Based_Attacks_on_Language_Model_Agents|Negotiation-Based Attacks on Language Model Agents]]

![[assets/2612.29325_first_page.png|800]]

- **arXiv**: [2612.29325](https://arxiv.org/abs/2612.29325)
- **PDF**: https://arxiv.org/pdf/2612.29325
- **详细分析**: [[20_Research/Papers/大模型/Negotiation-Based_Attacks_on_Language_Model_Agents|Negotiation-Based Attacks on Language Model Agents]]
- **作者**: Abhimanyu Hans, Octavian Suciu, Kassem Fawaz, Tom Goldstein, Eugene Bagdasarian, Adrià Gascón
- **cs 子类**: cs.AI, cs.CL, cs.CR
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习
- **相关性评分**: 1.25（加权：大模型 1.05，强化学习 0.2）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《Negotiation-Based Attacks on Language Model Agents》归入 大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent cannot simply refuse sensitive requests: it must decide during the conversation what the task actually needs. This opens a new threat: a service agent that delivers the requested service while also working to collect information the task does not require. Existing threat models are calibrated for prompt injections and do not capture such a legitimate yet covert adversarial agent. We formalize this interaction as a mixed-motive game in which the two agents share an interest in completing the task but compete over the disclosure of contextually protected information, with incentives ranging from an honest service to a pure data exfiltrator. We introduce CI-Challenge a semi-synthetic benchmark of over 1,600 assistive tasks grounded in real Reddit posts, each labeling which information is contextually required or protected (private). Optimizing service agent strategies via evolutionary prompt search and reinforcement learning (GRPO), we find that longer conversations raise both task utility and attack success. Under a balanced prompt-optimized attacker, extending the interaction from 1 to 16 turns improves task utility while nearly quadrupling attack success, and a utility-leaning agent extracts protected data in a quarter of conversations at a cost of under four percentage points of utility; an RL-trained attacker under a stricter task-gated objective shows the same multi-turn leverage. The winning strategies are negotiation-based attacks: the service agent anchors with bundled data requests, concedes when challenged, and returns for the information once the task is nearly done.

</details>

---

### [[20_Research/Papers/强化学习/ReelBranch_Reinforcement_Learning_for_Long-Horizon_Agentic_Video_Generation|ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation]]

![[assets/2612.29305_figure.png|800]]

- **arXiv**: [2612.29305](https://arxiv.org/abs/2612.29305)
- **PDF**: https://arxiv.org/pdf/2612.29305
- **详细分析**: [[20_Research/Papers/强化学习/ReelBranch_Reinforcement_Learning_for_Long-Horizon_Agentic_Video_Generation|ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation]]
- **作者**: Hao Shi, Yongxin Guo, Xingyuan Bu, Shilong Li, Hao Zhou, Kai Fan, Qiangpeng Yang, Shilei Wen
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL, ComputerVision

#### 研究背景与动机

《ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation》归入 强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：VBench, ViMax-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In long-horizon agentic video generation, terminal rewards provide limited supervision for individual tool calls. Direct evaluation of alternative actions requires rendering and scoring multiple videos. We propose ReelBranch, a reinforcement learning framework that enables local credit assignment and policy updates before the corresponding videos are complete. At each training checkpoint, ReelBranch compares alternative arguments for the same tool using similarity-weighted estimates from a frozen bank of scored continuations. CacheTree clusters semantically similar paths to allocate a fixed branching budget. AsyncFlow overlaps policy updates with background rollouts whose scores inform subsequent comparisons. We derive conditional bounds on reward estimation error and its effect on local advantages. ReelBranch RL ranks first among nine configurations on all three metrics, improving over the base model Qwen3.8-27B by 4.64, 5.28, and 4.08 points on VBench (6D), ViMax-Bench, and VBench-Long (6D), respectively.

</details>

---

### [[20_Research/Papers/机器人/Executable_contracts_and_version_selection_govern_capability_retention_in_artificial_intelligence_agents|Executable contracts and version selection govern capability retention in artificial intelligence agents]]

![[assets/2612.29296_figure.png|800]]

- **arXiv**: [2612.29296](https://arxiv.org/abs/2612.29296)
- **PDF**: https://arxiv.org/pdf/2612.29296
- **详细分析**: [[20_Research/Papers/机器人/Executable_contracts_and_version_selection_govern_capability_retention_in_artificial_intelligence_agents|Executable contracts and version selection govern capability retention in artificial intelligence agents]]
- **作者**: Tianyi Yu, Lilin Wang
- **cs 子类**: cs.AI, cs.RO, cs.SE
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.2（加权：具身智能 0.3，大模型 0.4，机器人 0.5）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《Executable contracts and version selection govern capability retention in artificial intelligence agents》归入 机器人、大模型、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Artificial intelligence agents handing over scientific control software across isolated sessions can archive every revision yet still lose verified physical capability. Built atop OmniForge, we formalize TENET, an executable-contract framework that binds each transferable program to a typed six-tuple record, decouples computational identity from qualification authority via orthogonal cryptographic hashes, and enforces deployment selection and rollback gating. Across 1,753 frozen programs and 1,358,528 simulated robot-arm replays, catalogue filtering alone left only 1 of 1,824 targets uninterrupted across five generations despite 246 passes at both endpoints. Uniform eight-target validation selection on frozen archives narrowed TENET's extended-model lead over a tool graph from 33.07 to 4.69 percentage points, while per-handover continuity gating cut mid-lineage losses from 419 to 7 across 3,770 endpoint-passing tasks. Orthogonalizing operating cues reversed dispatch gains, and three additional engineering workloads verify provenance invalidation and applicability refusal while demarcating formal governance from physical modelling competence.

</details>

---

### [[20_Research/Papers/强化学习/Count_the_constraints,_not_the_tests_verifier_diversity_in_reinforcement_learning_from_execution_feedback|Count the constraints, not the tests: verifier diversity in reinforcement learning from execution feedback]]

![[assets/2612.29096_figure.png|800]]

- **arXiv**: [2612.29096](https://arxiv.org/abs/2612.29096)
- **PDF**: https://arxiv.org/pdf/2612.29096
- **详细分析**: [[20_Research/Papers/强化学习/Count_the_constraints,_not_the_tests_verifier_diversity_in_reinforcement_learning_from_execution_feedback|Count the constraints, not the tests: verifier diversity in reinforcement learning from execution feedback]]
- **作者**: Vicente Barros, Luis Carlos Casanova Afonso, Jorge Miguel Ferreira da Silva, João Rafael Almeida, José Luis Oliveira
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《Count the constraints, not the tests: verifier diversity in reinforcement learning from execution feedback》归入 强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：LiveCodeBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning from verifiable rewards (RLVR) trains a code policy against a test suite, so what it can learn is bounded by the distinctions that suite draws. Practice summarises a suite by the number of tests it holds. If no sampled program separates two tests, they state the same constraint, and a reward computed from twenty of them still takes only two values. We measure the distinctions instead, grouping a suite's tests by the pass and fail column they produce over twenty programs from a fixed checkpoint, and counting the distinct columns, the effective constraint count. The gap is wide in practice: among generations that pass at least one test of a five test suite, three quarters pass all five, a share that barely moves across three different models. We then hold the tasks, the prompt and the test count fixed and vary only which three tests the reward reads, over 9,535 tasks with 1,907 held out, five selection rules and three seeds each. From the same checkpoint, pass@1 rises from 9.5% when the three tests come from one cluster to 11.0% when they come from three while pass@20 moves by 0.4 points, so the gain is in single-attempt reliability. Every diverse seed stands above every seed of the redundant arm, of a redundant arm matched on pass rate and of a random draw. The result is for three tests per task on one benchmark of generated suites, where a generator rule sets the expected value of 46.5% of the held out tests.

</details>

---

### [[20_Research/Papers/具身智能/Teaching_Artificial_Intelligence_through_Physical_Robot_Path_Planning_without_Prior_ROS_Knowledge|Teaching Artificial Intelligence through Physical Robot Path Planning without Prior ROS Knowledge]]

![[assets/2612.28887_figure.png|800]]

- **arXiv**: [2612.28887](https://arxiv.org/abs/2612.28887)
- **PDF**: https://arxiv.org/pdf/2612.28887
- **详细分析**: [[20_Research/Papers/具身智能/Teaching_Artificial_Intelligence_through_Physical_Robot_Path_Planning_without_Prior_ROS_Knowledge|Teaching Artificial Intelligence through Physical Robot Path Planning without Prior ROS Knowledge]]
- **作者**: Fabricio Jailson Barth, Diego Pavan Soler, Rafael Corsi Ferrão
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 3.0（加权：具身智能 0.3，机器人 2.7）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Teaching Artificial Intelligence through Physical Robot Path Planning without Prior ROS Knowledge》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Teaching search algorithms through physical robots can help students connect AI concepts to real-world applications, but introducing robotics middleware such as ROS 2 often shifts the learning focus from AI to software integration. This paper presents and evaluates a path-planning activity for undergraduate Artificial Intelligence courses that enables students to experience realistic robotic navigation while avoiding the complexity of robotics middleware. Students implement an $A^{*}$ based path planner through a single Python interface integrated with an instructor-maintained ROS 2 infrastructure, allowing them to address authentic path-planning challenges, including partial observability, obstacle clearance, replanning, and trajectory smoothing, without interacting directly with ROS 2. We describe the design of the activity and report student perceptions of learning, workload, and the educational value of abstracting the robotics infrastructure, based on a questionnaire completed by 26 of 40 students (65\%) in a single course offering at one institution. Respondents generally perceived the approach as allowing them to focus on AI concepts while still engaging with important constraints of physical robotic systems.

</details>

---

### [[20_Research/Papers/具身智能/Native-RUA_Learning_to_Use_Robots_Beyond_Action_Policies|Native-RUA: Learning to Use Robots Beyond Action Policies]]

![[assets/2612.28879_figure.png|800]]

- **arXiv**: [2612.28879](https://arxiv.org/abs/2612.28879)
- **PDF**: https://arxiv.org/pdf/2612.28879
- **详细分析**: [[20_Research/Papers/具身智能/Native-RUA_Learning_to_Use_Robots_Beyond_Action_Policies|Native-RUA: Learning to Use Robots Beyond Action Policies]]
- **作者**: Zidong Wang, Bolun Wang, Zile Wang, Runjia Qian, Guanjie Chen, Fan Xie, Xiaoyang Tang, Yaokun Li, Yuhan Zhou, Xingyu Lai, Zeyu Lu, Xiangyuan Xue...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型, 强化学习
- **相关性评分**: 2.8（加权：具身智能 1.8，大模型 0.3，强化学习 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Native-RUA: Learning to Use Robots Beyond Action Policies》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot manipulation requires precise motion and the ability to revise a plan when the scene changes or a motion fails. Vision-language-action (VLA) and world-action models (WAMs) learn short-horizon actions. Robot-use agents extend pretrained vision-language models (VLMs) to multi-turn control, often delegating perception and grasping to external modules or producing step-level actions with limited access to calibrated 3D geometry. We present \textbf{Native-RUA}, an open-weight VLM post-trained to write executable Python subgoals from RGB views and robot state. The VLM localizes targets in 2D, and calibrated camera geometry lifts those points to 3D anchors for object-relative motion. Guarded execution returns fresh observations and structured receipts at subgoal completion or motion anomalies. State-versioned memory carries forward usable 3D anchors and marks older observations for refresh after the scene changes. We curate robot trajectories and train the VLM to use general robot primitives through continual pre-training, supervised fine-tuning (SFT), and iterative online reinforcement learning with consolidation SFT. Native-RUA-9B achieves 51.3\% success on RoboDojo, 55.6\% on randomized RoboTwin~2.0 scenes after clean-only training, and 84.4\% mean success across LIBERO, LIBERO-PRO, and LIBERO-Plus. Physical dual-arm demonstrations show the runtime operating on calibrated hardware. Keywords: Robot-use-agent, Agentic embodied intelligence.

</details>

---

### [[20_Research/Papers/大模型/LAM-MathDiag_A_Large_Multimodal_Model_for_Evidence-Grounded_Error_Diagnosis_in_Math_Education|LAM-MathDiag: A Large Multimodal Model for Evidence-Grounded Error Diagnosis in Math Education]]

![[assets/2612.28730_figure.png|800]]

- **arXiv**: [2612.28730](https://arxiv.org/abs/2612.28730)
- **PDF**: https://arxiv.org/pdf/2612.28730
- **详细分析**: [[20_Research/Papers/大模型/LAM-MathDiag_A_Large_Multimodal_Model_for_Evidence-Grounded_Error_Diagnosis_in_Math_Education|LAM-MathDiag: A Large Multimodal Model for Evidence-Grounded Error Diagnosis in Math Education]]
- **作者**: Hao Wu, Zhenhong Zhou, Zherui Li, Tianlong Xu, Haoyang Li, Xing Fan, Qingsong Wen
- **cs 子类**: cs.AI, cs.CL, cs.CV
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.15（加权：大模型 1.15）
- **关联关键词**: Multimodal

#### 研究背景与动机

《LAM-MathDiag: A Large Multimodal Model for Evidence-Grounded Error Diagnosis in Math Education》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multimodal mathematical error diagnosis and instructional feedback remain challenging for frontier large language models: despite strong problem-solving accuracy, existing models struggle to ground error localization in visible handwritten work and diagrams, deliver targeted remediation, and undergo verifiable pedagogical evaluation. To address these gaps, we introduce PRECDU, a six-dimension, 18-criterion evaluation framework with full-score gates; MathTrace, a multimodal benchmark of 1,419 real-world K-12 student submissions; and LAM-MathDiag, a 27B multimodal model specialized for mathematical error diagnosis. LAM-MathDiag combines Evidence-First SFT to establish a fact-anchored five-field diagnostic schema, HG-PRECDU-GRPO to strengthen dual verification and transferable prevention rules via local symbolic and rubric verification without external APIs, and Harness-in-the-Loop Data RSI to mine and repair residual failures offline before distilling them into standalone weights. Across a six-benchmark, 8,718-problem dual-judge suite (GLM-5.3-Flash and DeepSeek-V4.1-Flash, validated by a 1,230-item human audit with over 95% approval for both judges), LAM-MathDiag achieves a 72.8 dual-judge average -- ranking second among 18 models and outperforming the strongest open-source baseline by 22.0 points -- sweeps first place across all four featured views under GLM-5.3-Flash (77.9 overall), and ranks first under both judges on DrawEduMath (63.0, +8.1 over second place) and MathTrace (81.1).

</details>

---

### [[20_Research/Papers/具身智能/RAC-Nav_Benchmarking_and_Improving_Social_Robot_Navigation_in_Dynamic_Human_Environments|RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments]]

![[assets/2612.28726_first_page.png|800]]

- **arXiv**: [2612.28726](https://arxiv.org/abs/2612.28726)
- **PDF**: https://arxiv.org/pdf/2612.28726
- **详细分析**: [[20_Research/Papers/具身智能/RAC-Nav_Benchmarking_and_Improving_Social_Robot_Navigation_in_Dynamic_Human_Environments|RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments]]
- **作者**: Mengyang Li, Shengmin Song, Youquan Liu, Wenhui Wei, Alan Liang, Yu Yang, Runnan Chen, Yuexin Ma
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.4（加权：具身智能 1.8，大模型 0.1，机器人 1.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：可见文本中未给出明确实验数字或完整对比表。 可见文本中出现的评测对象/数据集包括：RAC-NavBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Navigating among people requires reaching goals, avoiding pedestrians, and obeying spatial rules, yet arrival rates capture only the first. We introduce RAC-Nav (Reach, Avoid, Comply), combining a closed-loop benchmark (RAC-NavBench) with a real-time safety harness (RAC-Harness). RAC-NavBench spans 32 indoor, outdoor, and transitional scenes (1,701,012 m$^2$), 269 routes (15.8 km), and 1,614 PointGoal and vision-and-language navigation (VLN) episodes across three nested crowd loads. Evaluating 25 specialized policies, two open-source vision-language models, four frontier large language models (LLMs), and human teleoperation yields three findings on the paired subset. (I) Crowds collapse safe arrivals despite high compliance: with a local planner, frontier LLMs average 78.1% PointGoal and 61.7% VLN arrival in moderate crowds, yet only 21.1% and 12.5% arrive without robot-initiated contact (SafeSR), trailing human VLN (28.1%). (II) Delegation cuts API costs by up to 62% compared with discrete control yet lowers PointGoal SafeSR across all four models, whereas a 10 Hz predictive guard raises SafeSR without LLM calls. (III) Under blocking execution, pooled GPT-6.2 Astra SafeSR falls from 17.2% with simulation paused during inference to 6.3% in real time. Accordingly, RAC-Harness pairs asynchronous buffering with this guard without retraining, raising pooled SafeSR $5.2\times$ to 32.8% in real time (28.1% VLN, matching observed human SafeSR), $2.7\times$ to 46.9% paused, and real-time RAC-SR@80 from 4.7% to 25.0%. On quadruped and humanoid robots, it deploys directly, avoids pedestrians, and keeps moving during cloud calls. Safe social navigation thus requires evaluating arrival, avoidance, and compliance in real time while supervising local motion between decisions.

</details>

---

### [[20_Research/Papers/具身智能/SOFT-VLA_Vision-Language-Action_Policy_for_Proprioception-free_Soft_Robot_Control_and_Continual_Manipulation|SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation]]

![[assets/2612.28667_figure.png|800]]

- **arXiv**: [2612.28667](https://arxiv.org/abs/2612.28667)
- **PDF**: https://arxiv.org/pdf/2612.28667
- **详细分析**: [[20_Research/Papers/具身智能/SOFT-VLA_Vision-Language-Action_Policy_for_Proprioception-free_Soft_Robot_Control_and_Continual_Manipulation|SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation]]
- **作者**: Nilay Kushawaha, Carlo Alessi, Satvik Sharma, Lorenzo Natale, Egidio Falotico, Fares Abu Dakka
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 4.0（加权：具身智能 2.4，大模型 0.1，机器人 1.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ImageNet, OpenVLA, PneuNet, ResNet, SOFT-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Control and manipulation with soft robots remain challenging because their complex deformations are difficult to model, and mechanically transparent proprioceptive sensors are difficult to integrate. To address these challenges, we intro- duce SOFT-VLA, a compact multimodal policy that predicts sequences of pneumatic pressure changes from visual obser- vations, task-specific goals, and previous pressure commands. The framework requires no proprioceptive feedback, physical markers, embedded sensors, or explicit robot model. We train and evaluate SOFT-VLA in MuJoCo using a two-module AM I- Support soft robotic arm with a gripper on two tasks: (i) visual trajectory tracking conditioned on future goal images, and (ii) continual pick-and-place conditioned on natural-language instructions. SOFT-VLA tracks six held-out shapes with a mean error of 1.60 mm and achieves 83.3% accuracy across the three-object pick-and-place task, retaining previously learned skills through demonstration replay. Across both tasks, SOFT- VLA outperforms Diffusion Policy and Robotics Diffusion Transformer, achieving lower tracking error and higher pick- and-place success with substantially less training time.

</details>

---

### [[20_Research/Papers/强化学习/Policy-Guided_Latent_Subgoal_Learning_for_Hierarchical_Offline_Multi-Agent_Goal-Conditioned_Reinforcement_Learning|Policy-Guided Latent Subgoal Learning for Hierarchical Offline Multi-Agent Goal-Conditioned Reinforcement Learning]]

![[assets/2612.28626_figure.png|800]]

- **arXiv**: [2612.28626](https://arxiv.org/abs/2612.28626)
- **PDF**: https://arxiv.org/pdf/2612.28626
- **详细分析**: [[20_Research/Papers/强化学习/Policy-Guided_Latent_Subgoal_Learning_for_Hierarchical_Offline_Multi-Agent_Goal-Conditioned_Reinforcement_Learning|Policy-Guided Latent Subgoal Learning for Hierarchical Offline Multi-Agent Goal-Conditioned Reinforcement Learning]]
- **作者**: Shiyi Yang, Rongpeng Li, Niannian Wu, Kechen Meng, Zhifeng Zhao
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.4（加权：大模型 0.4，强化学习 1）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Policy-Guided Latent Subgoal Learning for Hierarchical Offline Multi-Agent Goal-Conditioned Reinforcement Learning》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：GCRL, ICRL, MangoBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Hierarchical goal-conditioned reinforcement learning (GCRL) methods such as HIQL address long horizons through high-level subgoal selection and low-level action execution. Nevertheless, HIQL-CTDE, a hierarchical extension to offline cooperative multi-agent learning under centralized training with decentralized execution (CTDE), encounters a representation supervision gap: centralized value learning does not supervise the separate local subgoal encoders, whose outputs are detached during hierarchical policy optimization. We propose Policy-Guided Latent Subgoal Learning (PGLS) to connect these components. PGLS combines centralized goal-conditioned advantage-weighted regression with bottom-up low-level policy guidance. During training, a reference policy learned from uncompressed local observation pairs guides the latent-subgoal-conditioned policy to retain action-relevant behavior; execution remains fully decentralized. Experiments across all 45 configurations of the AntMaze and AntSoccer suites in MangoBench show that PGLS substantially improves upon HIQL-CTDE and compares favorably with representative offline multi-agent GCRL baselines.

</details>

---

### [[20_Research/Papers/具身智能/ReSoccer_Learning_Generalized_Humanoid_Soccer_Skills_via_Human-in-the-Loop_Recursive_Improvement|ReSoccer: Learning Generalized Humanoid Soccer Skills via Human-in-the-Loop Recursive Improvement]]

![[assets/2612.28589_figure.png|800]]

- **arXiv**: [2612.28589](https://arxiv.org/abs/2612.28589)
- **PDF**: https://arxiv.org/pdf/2612.28589
- **详细分析**: [[20_Research/Papers/具身智能/ReSoccer_Learning_Generalized_Humanoid_Soccer_Skills_via_Human-in-the-Loop_Recursive_Improvement|ReSoccer: Learning Generalized Humanoid Soccer Skills via Human-in-the-Loop Recursive Improvement]]
- **作者**: Xiefeng Wu, Shu Zhang, Gengyou Liu, Yilan Lv, Qixiang Han, Zhiyang Han, Xinchen Ma, Yisong Ding, Zhenhao Ma, Mingyu Hu
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型, 强化学习
- **相关性评分**: 3.0（加权：具身智能 1.5，大模型 0.3，强化学习 0.2，机器人 1）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《ReSoccer: Learning Generalized Humanoid Soccer Skills via Human-in-the-Loop Recursive Improvement》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid soccer skills are usually learned on top of a motion prior built from human motion capture, or one skill per run and then combined, and widening them to the full range of initial conditions stays manual and costly -- published systems report 158-192 GPU hours for one such skill -- because each redesign needs a mechanism built for the knowledge it reuses. We propose a human-in-the-loop recursive improvement loop built on parallel offline-to-online Q-learning that needs no motion-capture dataset and can converge in a few GPU hours. Each version starts from fresh weights and an offline dataset of rollouts from a locomotion policy, scripted experts and all earlier versions, so every prior enters as data. An LLM coding agent designs each version from the previous score, feedback on its rollouts, and an experience library of what earlier versions taught; on the three K1 chains a human gave feedback on some of the versions. On the Booster K1 the chains reach their full range without a motion dataset, in 5.1, 16.2 and 10.1 GPU hours along their main paths: kicking a ball at +-80 degrees and 0.5-1.5m succeeds in 98.1% of episodes, omnidirectional dribbling in 98.0% (77.3% with a direction change), and stopping a rolling ball in 84.8%. Trained online without the inherited data, the same final designs fail to kick or stop the ball. Given the same prior on a Unitree G1 kick, the solver reaches 90% success with 44-57% fewer GPU hours than PPO. Without any human feedback, agents that read the library need fewer GPU hours on a new robot and on a new skill. On the real K1, our kick takes less than half the time of the manufacturer's default kick; in simulation the two succeed equally often. Project page: https://rsi-humanoid-soccer.github.io/rsi_humanoid_soccer/

</details>

---

### [[20_Research/Papers/世界模型/A$^2$-JEPA_From_Continuation_to_Consequences,_Learning_Action_Dynamics_in_JEPA_World_Models|A$^2$-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models]]

![[assets/2612.28528_figure.png|800]]

- **arXiv**: [2612.28528](https://arxiv.org/abs/2612.28528)
- **PDF**: https://arxiv.org/pdf/2612.28528
- **详细分析**: [[20_Research/Papers/世界模型/A$^2$-JEPA_From_Continuation_to_Consequences,_Learning_Action_Dynamics_in_JEPA_World_Models|A$^2$-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models]]
- **作者**: Jin Li, Yijun Shen, Mingxi Huang, Boyao Yang, Jingheng Ma, Zhiwei Yu, Sen Cui, Changshui Zhang
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.12（加权：强化学习 0.16，世界模型 0.96）
- **关联关键词**: Agent

#### 研究背景与动机

《A$^2$-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models》归入 世界模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Meta-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Joint-embedding predictive architecture (JEPA) world models have proven effective for goal-conditioned planning in latent space. However, they are often trained on expert demonstrations, limiting their ability to generalize to goals beyond expert trajectories. Most existing methods improve the planner or the model, but leave this data limitation unaddressed. We argue that expert-trained models learn continuation rather than consequences, because the expert's action is almost entirely determined by the state. We propose A$^2$-JEPA, a framework that combines action excitation with action inference. Action excitation perturbs the expert's commands during data collection to expose the consequences of different actions, while action inference uses inverse dynamics to predict the executed actions during training, keeping the representation sensitive to them. Across seven Meta-World tasks, A$^2$-JEPA raises success on goals beyond expert trajectories from 23.9% to 71.9%, and its excitation strategy generalizes to other planners and world models.

</details>

---

### [[20_Research/Papers/大模型/FAIR-ALLOC_A_Trajectory-Level_Audit_of_Fairness_in_Feedback-Driven_LLM_Multi-Agent_Allocation_Systems|FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems]]

![[assets/2612.28372_figure.png|800]]

- **arXiv**: [2612.28372](https://arxiv.org/abs/2612.28372)
- **PDF**: https://arxiv.org/pdf/2612.28372
- **详细分析**: [[20_Research/Papers/大模型/FAIR-ALLOC_A_Trajectory-Level_Audit_of_Fairness_in_Feedback-Driven_LLM_Multi-Agent_Allocation_Systems|FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems]]
- **作者**: Mingjie Bi, Haiyan Feng, Yuqiao Du, Huacong Tang, Junjie Liao, Yipeng Kang, Fangwei Zhong, Zhou Ziheng
- **cs 子类**: cs.AI, cs.CL, cs.CY
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.15（加权：大模型 1.15）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AgentBench, M3-Bench, MoralAgentSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language model (LLM)-based multi-agent systems increasingly allocate resources, receive stakeholder feedback, and revise decisions over time. However, endpoint metrics such as final allocations or approval scores cannot reveal whether adaptation changes overall transfer, recipient composition, or the distributive norm being enacted. We introduce FAIR-ALLOC, a trajectory-level audit spanning 5 LLM backbones across 4 agent architectures with different moral profiles in two resource allocation games: Stakeholder-Feedback Negotiation examines allocation revision within episodes, while Fairness Learning traces adaptation over game cycles under feedback, sanctions, reflection, and history. It separately measures allocation plans comparing traditional equality and contribution alignment, as well as acceptance, redistribution, and moral-profile fidelity. We find that feedback does not produce a uniform fairness improvement: acceptance is consistently associated with contribution alignment across backbones, but not with equality. Aggregate outcomes are also insufficient, as recipient composition can change by 4-16 points while total transfer remains nearly constant. Finally, neither agent architecture nor moral profiles provide LLM backbone-invariant fairness guarantees; prompted priorities are not always enacted or retained. These results show that fairness in adaptive LLM-based multi-agent systems is a closed-loop behavioral property that must be audited over full decision trajectory.

</details>

---

### [[20_Research/Papers/世界模型/Nambu_World_Model_with_Volume_Preservation|Nambu World Model with Volume Preservation]]

![[assets/2612.28314_figure.png|800]]

- **arXiv**: [2612.28314](https://arxiv.org/abs/2612.28314)
- **PDF**: https://arxiv.org/pdf/2612.28314
- **详细分析**: [[20_Research/Papers/世界模型/Nambu_World_Model_with_Volume_Preservation|Nambu World Model with Volume Preservation]]
- **作者**: Zhouyang Yu, Xiangteng Zhang, Haimingyue Zhang, Yang Guan, Shengbo Eben Li
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: WorldModel, ComputerVision

#### 研究背景与动机

《Nambu World Model with Volume Preservation》归入 世界模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models learn predictive representations of environmental dynamics, but unconstrained latent transitions can distort state distributions and accumulate errors over long horizons. We propose Nambu World Model (NWM), which explicitly incorporates multiple invariants to better constrain the learning of physical dynamics. The learned Nambu dynamics preserve latent volume, providing a structural constraint against latent volume collapse in long-horizon world-model rollouts. To retain this property under discretization, we adopt a volume-preserving Strang splitting scheme that exactly preserves latent volume at each prediction step. Experiments on an image-only planar-binary task across three seeds show that NWM combines improved long-horizon prediction accuracy, stable latent volume evolution, and robustness to moderate step-size changes.

</details>

---

### [[20_Research/Papers/强化学习/VDRA_Value_Dispersion-Guided_Rollout_Allocation_for_Segment-level_Policy_Optimization|VDRA: Value Dispersion-Guided Rollout Allocation for Segment-level Policy Optimization]]

![[assets/2612.28305_figure.png|800]]

- **arXiv**: [2612.28305](https://arxiv.org/abs/2612.28305)
- **PDF**: https://arxiv.org/pdf/2612.28305
- **详细分析**: [[20_Research/Papers/强化学习/VDRA_Value_Dispersion-Guided_Rollout_Allocation_for_Segment-level_Policy_Optimization|VDRA: Value Dispersion-Guided Rollout Allocation for Segment-level Policy Optimization]]
- **作者**: Van Thanh Pham, Duy Tung Doan, Dzung Nguyen, Dinh Viet Sang, Dung D. Le, Khac Hoai Nam Bui
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《VDRA: Value Dispersion-Guided Rollout Allocation for Segment-level Policy Optimization》归入 强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：TreeRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning with verifiable rewards (RLVR) has emerged as a promising approach for improving the reasoning capabilities of large language models. Trajectory-level methods provide only a single learning signal for an entire response, whereas segment-level training enables finer-grained credit assignment by evaluating intermediate reasoning states. However, existing segment-level approaches often rely on learned process reward models, whose predictions are not directly grounded in verifiable outcomes, or Monte Carlo rollouts, which are typically allocated without regard to how precisely each state's value is already estimated. We propose VDRA, a Value Dispersion-Guided Rollout Allocation framework that improves the efficiency of segment-level RLVR while retaining verifier-grounded Monte Carlo estimation. VDRA redistributes a fixed budget of main rollouts according to prospective child-value dispersion, estimated before expansion with a lightweight short-horizon proxy, and weights each node by how its sampling error propagates to existing advantages through value backup. On mathematical reasoning benchmarks, VDRA improves macro-average accuracy over uniform segment-level allocation at the 1.5B and 7B scales, and on Qwen3-1.7B it reaches the highest accuracy among five RLVR methods after 10 training GPU-hours.

</details>

---

### [[20_Research/Papers/大模型/Keeping_a_Public_Story_Straight_Memory_Interventions_for_LLM_Agents_in_AIWolf|Keeping a Public Story Straight: Memory Interventions for LLM Agents in AIWolf]]

![[assets/2612.28207_first_page.png|800]]

- **arXiv**: [2612.28207](https://arxiv.org/abs/2612.28207)
- **PDF**: https://arxiv.org/pdf/2612.28207
- **详细分析**: [[20_Research/Papers/大模型/Keeping_a_Public_Story_Straight_Memory_Interventions_for_LLM_Agents_in_AIWolf|Keeping a Public Story Straight: Memory Interventions for LLM Agents in AIWolf]]
- **作者**: Seungjae Ryan Lee
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.25（加权：大模型 1.25）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Keeping a Public Story Straight: Memory Interventions for LLM Agents in AIWolf》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MultiAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Agents in multi-agent dialogue must maintain a consistent public account of their own actions and observations to avoid being perceived as unreliable or deceptive. In nine-player AIWolf, a natural-language social-deduction game, we study public-account inconsistency, a later public statement or action incompatible with the same speaker's earlier account without correction. Across 24 games played by the official baseline agent, 20 clear inconsistencies were found, audited by a large language model (LLM) and confirmed by author review. In matched 24-game arms, we deploy a static warning, engine-rendered verbatim self-history, and a private model-written structured scratchpad to all nine players under identical model and runtime controls. The scratchpad has the lowest inconsistency count of 16.

</details>

---

### [[20_Research/Papers/大模型/Identifiable_but_Not_Followed_History-Based_Source_Reliance_in_LLM_Agents|Identifiable but Not Followed: History-Based Source Reliance in LLM Agents]]

![[assets/2612.28206_first_page.png|800]]

- **arXiv**: [2612.28206](https://arxiv.org/abs/2612.28206)
- **PDF**: https://arxiv.org/pdf/2612.28206
- **详细分析**: [[20_Research/Papers/大模型/Identifiable_but_Not_Followed_History-Based_Source_Reliance_in_LLM_Agents|Identifiable but Not Followed: History-Based Source Reliance in LLM Agents]]
- **作者**: Daichi Haraguchi, Kosuke Akimoto, Takuya Tamura, Masafumi Enomoto, Kunihiro Takeoka, Ryoma Obara, Naoya Inoue, Masafumi Oyamada
- **cs 子类**: cs.AI, cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.05（加权：大模型 1.05）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Identifiable but Not Followed: History-Based Source Reliance in LLM Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large Language Model agents using multiple information sources must infer source usefulness from past outcomes and rely on the more useful ones (history-based source reliance). Previous studies indicate that this ability degrades in current models, but at which stage and under what task conditions it fails is still under-explored. To locate the failure, we analyze the model's internal states and ask how the ability changes with task conditions. We use a controlled task in which sources make claims and subsequent observations reveal their correctness, and vary its properties. Besides behavior (whether the model follows the most useful source), we probe internal states for whether that source is identifiable (identification) and how far its decoded usefulness exceeds its strongest competitor's (usefulness margin). The three measures change in distinct patterns: identification does not necessarily track the margin, and behavior falls with the margin. Specifically, more sources or fewer revealed outcomes lower behavior and the margin but not identification, a narrower accuracy gap lowers all three, and a delay barely affects any. Using probes and activation patching, we further analyze why more sources lower behavior. We find a lost-amid-claims effect under a fixed claim order: the correctness of claims in the middle of each step's list is recorded more weakly, and their sources are followed less often. Strengthening these records with an oracle-targeted intervention partly improves behavior in Qwen2.5-7B but not in gemma-4 31B.

</details>

---

### [[20_Research/Papers/强化学习/IT-RAP_Image_Transformation-Robust_Adversarial_Perturbation_for_Deepfake_Defense_Through_Reinforcement_Learning|IT-RAP: Image Transformation-Robust Adversarial Perturbation for Deepfake Defense Through Reinforcement Learning]]

![[assets/2612.28184_figure.png|800]]

- **arXiv**: [2612.28184](https://arxiv.org/abs/2612.28184)
- **PDF**: https://arxiv.org/pdf/2612.28184
- **详细分析**: [[20_Research/Papers/强化学习/IT-RAP_Image_Transformation-Robust_Adversarial_Perturbation_for_Deepfake_Defense_Through_Reinforcement_Learning|IT-RAP: Image Transformation-Robust Adversarial Perturbation for Deepfake Defense Through Reinforcement Learning]]
- **作者**: Kihyun Seol, TaeHyeon Jeong, Gyeongjin Kim, Sunggon Kim
- **cs 子类**: cs.AI, cs.CR, cs.CV
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.1（加权：大模型 0.1，强化学习 1）
- **关联关键词**: Agent, RL, ComputerVision

#### 研究背景与动机

《IT-RAP: Image Transformation-Robust Adversarial Perturbation for Deepfake Defense Through Reinforcement Learning》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Adversarial perturbations that proactively defend against generative AI technologies, such as Deepfakes, often lose their effectiveness when subjected to common image transformations. This is because existing schemes focus on perturbations in the spatial domain (i.e., pixel) while image transformation often targets both the spatial and frequency domains. To overcome this, this paper presents Image Transformation-Robust Adversarial Perturbation (IT-RAP), a framework that learns a robust, multi-domain perturbation policy using Deep Reinforcement Learning (DRL). IT-RAP employs DRL to strategically allocate perturbations across a hybrid action space that includes both spatial and frequency domains. This allows the agent to discover optimal strategies for perturbation and improve robustness against image transformations. Our comprehensive experiments demonstrate that IT-RAP successfully disrupts deepfakes with an average success rate of 64.5% across six conditions, including the no-transformation case.

</details>

---

### [[20_Research/Papers/具身智能/IMA-XR_A_Modular_Architecture_for_Lifelong-Learning_Motion_Agents_in_XR|IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR]]

![[assets/2612.28180_first_page.png|800]]

- **arXiv**: [2612.28180](https://arxiv.org/abs/2612.28180)
- **PDF**: https://arxiv.org/pdf/2612.28180
- **详细分析**: [[20_Research/Papers/具身智能/IMA-XR_A_Modular_Architecture_for_Lifelong-Learning_Motion_Agents_in_XR|IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR]]
- **作者**: Bertram Taetz, Janki Dodiya, Armin Grasnick, Gabriele Bleser-Taetz
- **cs 子类**: cs.AI, cs.HC, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.2（加权：具身智能 0.9，大模型 0.6，机器人 0.7）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Virtual agents in Extended Reality (XR) increasingly need to interpret human movement, respond to language and scene context, and produce embodied actions under real-time and computational constraints. This paper presents IMA-XR, a conceptual architecture and research agenda for interactive motion agents based on Small Foundation Models (SFMs) and continual personalization. Building on an initial XR motion-agent architecture and offline prototype, IMA-XR generalizes the system perspective by integrating multimodal capture, scene-aware reasoning, motion-language processing, hybrid modular memory, and embodied execution in a closed interaction loop. It outlines a continual-learning design that combines retrieval-based in-context adaptation with parameter-efficient in-weight learning, and discusses proactive clarification and contact-aware physical interaction as architectural capabilities. Four application scenarios, sign-language assistance, humanoid robotics and assembly, industrial ergonomics, and healthcare, illustrate the intended scope. Finally, the paper proposes evaluation dimensions for motion-language quality, scene and contact consistency, real-time performance, continual adaptation, and user-centered effectiveness. The contribution is architectural and conceptual: a complete implementation and empirical validation of the integrated framework remain future work.

</details>

---

### [[20_Research/Papers/大模型/Theory_of_Agent_The_Science_of_Internalization_and_Externalization_for_LLM-based_Agents|Theory of Agent: The Science of Internalization and Externalization for LLM-based Agents]]

![[assets/2612.28109_first_page.png|800]]

- **arXiv**: [2612.28109](https://arxiv.org/abs/2612.28109)
- **PDF**: https://arxiv.org/pdf/2612.28109
- **详细分析**: [[20_Research/Papers/大模型/Theory_of_Agent_The_Science_of_Internalization_and_Externalization_for_LLM-based_Agents|Theory of Agent: The Science of Internalization and Externalization for LLM-based Agents]]
- **作者**: Zihao Cheng, Yixia Li, Shengbin Yue, Yuheng Lu, Yuli Qiu, Yanzhi Tian, Haohuinan Zhang, Cheng Qian, Hongru Wang, Guanhua Chen, Zeming Liu, Yuhang Guo...
- **cs 子类**: cs.AI, cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.55（加权：大模型 1.55）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Theory of Agent: The Science of Internalization and Externalization for LLM-based Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：可见文本中未给出明确实验数字或完整对比表。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A large language model (LLM) agent is a model coupled to a harness: parametric weights that hold knowledge and reasoning ability, wrapped in an external apparatus of memory, tools, and orchestration through which the model perceives and acts. Progress has come from stronger models and richer harnesses, but the design decision that governs an agent's behavior is where competence should live: which knowledge, skills, and control to internalize into the model's parameters, and which to externalize onto the surrounding harness. These decisions determine whether an agent is reliable, efficient, and able to keep improving. We study this problem through the Theory of Agent (ToA), which views an LLM agent not as a task executor but as an epistemic decision-maker that, at every step, either reasons over what it already holds or acts on the world to obtain what it does not. These are the run-time faces of internalization and externalization. We review this axis across five chapters. Foundations sets up the decision of answering from internal knowledge versus reaching outside, and what separates a good version of that decision from a wasteful one. Learning examines how training places competence on either side of the boundary. Aligning treats calibration as the connecting thread across cognitive boundaries, efficiency, humans, environments, and other agents. Evolving studies how agents revise both sides of the boundary over time. Evaluation reinterprets metrics and benchmarks by the epistemic effort they expose, arguing for measuring the boundary decision rather than task completion alone. We conclude with the open problems that follow once internalization and externalization are treated as the governing axis of agent design.

</details>

---

### [[20_Research/Papers/具身智能/Dependency-guided_Partitioning_and_Scheduling_for_Accelerating_Vision-Language-Action_Inference|Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference]]

![[assets/2612.28082_figure.png|800]]

- **arXiv**: [2612.28082](https://arxiv.org/abs/2612.28082)
- **PDF**: https://arxiv.org/pdf/2612.28082
- **详细分析**: [[20_Research/Papers/具身智能/Dependency-guided_Partitioning_and_Scheduling_for_Accelerating_Vision-Language-Action_Inference|Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference]]
- **作者**: Whoi Ree Ha, Tackgeun You, Hwasup Lim
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.7（加权：具身智能 1.5，机器人 0.2）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DeeR-VLA, EfficientVLA, MoLe-VLA, SmolVLA, SpecPrune-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Diffusion-based vision-language-action (VLA) models incur substantial computation and data movement during iterative action generation, challenging real-time robot control. Identifying reusable computation across these iterations is difficult because reuse boundaries depend on model-specific attention and conditioning mechanisms. We introduce VLA-DPS, a dependency-guided partitioning and scheduling framework for accelerating VLA inference without approximating the original computation. Starting from annotated inputs, VLA-DPS propagates dependencies through a captured dataflow graph to extract reusable and atomic subgraphs, minimizing redundancy as well as enhancing pipeline flexibility. Its runtime manages boundary tensors and overlaps subgraph execution while preserving the original intermediate and output values. Evaluated on LIBERO and DROID, VLA-DPS achieves average amortized inference speedups of 1.82$\times$, 1.73$\times$, and 1.45$\times$ for GR00T-N1.6, GR00T-N1.7, and $π_{0.5}$, respectively.

</details>

---

### [[20_Research/Papers/具身智能/ATHENA_A_Task-agnostic_Harness_for_Embodied_Navigation_Agents|ATHENA: A Task-agnostic Harness for Embodied Navigation Agents]]

![[assets/2612.27944_figure.png|800]]

- **arXiv**: [2612.27944](https://arxiv.org/abs/2612.27944)
- **PDF**: https://arxiv.org/pdf/2612.27944
- **详细分析**: [[20_Research/Papers/具身智能/ATHENA_A_Task-agnostic_Harness_for_Embodied_Navigation_Agents|ATHENA: A Task-agnostic Harness for Embodied Navigation Agents]]
- **作者**: Zeyuan Yang, Jacob Krantz, Zhiheng Li, Zhenghao Peng, Shibo Zhao, Chuang Gan, Chen Feng, Yunsheng Tian
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 1.5（加权：具身智能 0.9，大模型 0.4，机器人 0.2）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《ATHENA: A Task-agnostic Harness for Embodied Navigation Agents》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：GOAT-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Frontier VLMs are increasingly capable of decision making for robotics, offering a promising foundation for agentic navigation across tasks such as instruction following, object search, and locating a place shown in a photo. However, prior agentic harnesses often rely on fixed workflows or task-specific modules. We present ATHENA, a minimal task-agnostic harness that equips VLMs with only two types of tools, perception and movement, without task-specific design. The agent decides when to perceive, when to move with tools, and when to act directly with primitive actions. Without extra training, ATHENA outperforms prior agentic harnesses with real movement on six benchmarks across four task families with VLMs of varying capability, reaching 86.0% SR on R2R-CE with GPT-6-Astra. We further deploy ATHENA on a Unitree G1 for real-world multi-room exploration. Our analysis reveals that evaluation configurations alone can shift success rates by 12 points, that perception rather than movement is the main bottleneck for object search, and that additional components such as stop verification or backtracking do not yield consistent gains, supporting a minimal design.

</details>

---

### [[20_Research/Papers/大模型/AutoGGO_LLM-Driven_Auto_Discovery_of_Guidance_Graph_for_Lifelong_Multi-Agent_Path_Finding|AutoGGO: LLM-Driven Auto Discovery of Guidance Graph for Lifelong Multi-Agent Path Finding]]

![[assets/2612.27881_figure.png|800]]

- **arXiv**: [2612.27881](https://arxiv.org/abs/2612.27881)
- **PDF**: https://arxiv.org/pdf/2612.27881
- **详细分析**: [[20_Research/Papers/大模型/AutoGGO_LLM-Driven_Auto_Discovery_of_Guidance_Graph_for_Lifelong_Multi-Agent_Path_Finding|AutoGGO: LLM-Driven Auto Discovery of Guidance Graph for Lifelong Multi-Agent Path Finding]]
- **作者**: Yulun Zhang, Yimin Tang, Erdem Bıyık, Sven Koenig, Jiaoyang Li
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型, 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.3，大模型 0.9，机器人 0.5）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《AutoGGO: LLM-Driven Auto Discovery of Guidance Graph for Lifelong Multi-Agent Path Finding》归入 大模型、机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-Agent Path Finding (MAPF) seeks collision-free paths from agents' starts to their goals. Lifelong MAPF (LMAPF) continuously assigns agents new goals upon reaching their current ones. Prior work shows that optimizing a \emph{guidance graph} can mitigate congestion and improve throughput, measured in goals reached per timestep. A guidance graph is a directed weighted graph encoding moves in both directions and waits, with edge weights specifying action costs. Existing Guidance Graph Optimization (GGO) methods use evolutionary algorithms (EAs), treating the multi-robot system as a black box and optimizing edge weights through random mutation to maximize throughput. However, EA struggles in high dimensions, and optimized graphs lack explainability. We investigate large language models (LLMs) for automatically generating guidance graphs and ask three questions. (1) Can LLMs understand GGO and discover novel GGO methods that outperform the state of the art? (2) Can these methods transfer zero-shot to unseen larger graphs with similar topology? (3) Can LLMs discover explainable GGO methods that inform future GGO and LMAPF research? We present AutoGGO, a framework using LLMs to discover and test GGO methods that construct guidance graphs directly or iteratively refine them using LMAPF simulation feedback. The best LLM-discovered guidance graphs improve throughput over the state of the art on five of six maps, by up to 36.5\%. One discovered warehouse method generalizes to larger warehouses with similar layouts, improving throughput by up to 24.0\% over the state of the art. We summarize and discuss the key insights discovered by LLMs while designing these methods.

</details>

---

### [[20_Research/Papers/具身智能/Outcome_or_Process_Rethinking_Supervision_for_Flow-Matching_VLA_Policies|Outcome or Process? Rethinking Supervision for Flow-Matching VLA Policies]]

![[assets/2612.27871_figure.jpg|800]]

- **arXiv**: [2612.27871](https://arxiv.org/abs/2612.27871)
- **PDF**: https://arxiv.org/pdf/2612.27871
- **详细分析**: [[20_Research/Papers/具身智能/Outcome_or_Process_Rethinking_Supervision_for_Flow-Matching_VLA_Policies|Outcome or Process? Rethinking Supervision for Flow-Matching VLA Policies]]
- **作者**: Zesen Wang, Ruixiao Zhu, Wei Chen, Ruihao Xiao, Xinhai Sun
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Outcome or Process? Rethinking Supervision for Flow-Matching VLA Policies》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Meta-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Flow-matching vision-language-action (VLA) policies generate actions through a solver trajectory, repeatedly evaluating a conditional velocity field at its intermediate states. This raises a fundamental question for policy distillation: should a student imitate a sampled teacher action, or the field that generates it? Distilling the teacher's final action chunk yields conditional flow-matching targets, but a single action chunk does not uniquely specify the teacher's local field or its intermediate computation. We study this choice with Path-wise Velocity Distillation (PVD), which regresses the frozen teacher's velocity at detached states along the student's own solver trajectory. Under matched teacher-student checkpoints and training exposure, PVD outperforms DAgger with action-chunk labels by 9.9 and 10.1 percentage points on ManiSkill at four- and eight-step deployment, 12.0 points on Meta-World, and 0.180 subtasks per chain on CALVIN. A one-seed ManiSkill ablation attributes more of the gain to direct teacher-velocity targets than to placing them on the student's solver trajectory. The method fails when trained and deployed at two solver steps. Under this matched setup, velocity labels on the student's own solver states yield better students than action-chunk labels.

</details>

---

### [[20_Research/Papers/具身智能/CircuPlan_Circulation-First_Language-to-Building_Generation_for_Multi-Storey_Public_Architecture|CircuPlan: Circulation-First Language-to-Building Generation for Multi-Storey Public Architecture]]

![[assets/2612.27786_figure.png|800]]

- **arXiv**: [2612.27786](https://arxiv.org/abs/2612.27786)
- **PDF**: https://arxiv.org/pdf/2612.27786
- **详细分析**: [[20_Research/Papers/具身智能/CircuPlan_Circulation-First_Language-to-Building_Generation_for_Multi-Storey_Public_Architecture|CircuPlan: Circulation-First Language-to-Building Generation for Multi-Storey Public Architecture]]
- **作者**: Xuyou Yang, Immanuel Koh
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.2（加权：具身智能 0.6，大模型 0.1，机器人 0.5）
- **关联关键词**: LLM, Robotics, EmbodiedAI

#### 研究背景与动机

《CircuPlan: Circulation-First Language-to-Building Generation for Multi-Storey Public Architecture》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MansionWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Floor-plan generation in architecture has focused largely on single-storey houses and apartments. Language-driven generators built for robot navigation have extended it to multi-storey public buildings, yet a route a robot can traverse is not necessarily one that occupants would accept. Patients may have to pass through a staff restroom to reach a consultation room, and stairwells can be too small for their flights and landings. We present CircuPlan, a language-driven method that plans room access and vertical circulation together when generating multi-storey public buildings. From a text prompt, CircuPlan determines which space each room opens onto and reserves enough shared wall for the entrance. It aligns stair cores across storeys and sizes them according to floor height. As it subdivides each floor, it can revise earlier partitions to keep every room accessible and well proportioned. Across 100 briefs spanning ten building types and two to six storeys, CircuPlan completed 78 buildings with 306 floors. In these plans, none of the 2,865 audited rooms requires passing through an unrelated room, compared with 33\% of rooms (1,035 of 3,120) in buildings generated by the original pipeline for robot navigation. All 84 stair cores meet the minimum size required by their floor height. By designing circulation first and verifying it throughout, CircuPlan turns LLM-generated layouts from plausible pictures into editable, checkable starting points for multi-storey public building design.

</details>

---

### [[20_Research/Papers/大模型/Refit_LLM-Driven_Adaptation_of_MAPF_Algorithms_to_New_Agent_Models|Refit: LLM-Driven Adaptation of MAPF Algorithms to New Agent Models]]

![[assets/2612.27557_first_page.png|800]]

- **arXiv**: [2612.27557](https://arxiv.org/abs/2612.27557)
- **PDF**: https://arxiv.org/pdf/2612.27557
- **详细分析**: [[20_Research/Papers/大模型/Refit_LLM-Driven_Adaptation_of_MAPF_Algorithms_to_New_Agent_Models|Refit: LLM-Driven Adaptation of MAPF Algorithms to New Agent Models]]
- **作者**: Eyal Weiss, Yulun Zhang, Philip Huang, He Jiang, Jiaoyang Li
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.1（加权：大模型 1.1）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Refit: LLM-Driven Adaptation of MAPF Algorithms to New Agent Models》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-agent path finding (MAPF) algorithms assume agents that occupy one cell, whereas warehouse robots differ in size, occupy several cells and sweep cells as they turn. So far, each new agent model has required adapting the algorithms by hand. In this paper, we present Refit, which automates this adaptation: given an implementation of a MAPF algorithm with one decision function left open and code that models the agents, a large language model (LLM) writes that function inside a fixed evolutionary loop. Refit can in principle build on any MAPF algorithm whose decisions are made by such a function and on any agent model and fleet that the code describes, and the functions it writes can exploit properties of the agents, such as their sizes, that the original algorithm ignores. We applied Refit to several MAPF algorithms and warehouse agent models, one of them held out during development. In every setting, the best planner it produced matches or outperforms the strongest planners available for these agents in success rate, published or adapted by hand; only our tuned hand adaptation of MAPF-LNS2 is stronger, on small fleets. An LLM from a second model family achieves similar success rates per run on average, though lower ones after Refit picks among its runs. Still, these planners leave room for progress: Refit's loop is deliberately constrained and costs tens of dollars per adaptation, and a less restricted search with more time, computation and tokens may go further.

</details>

---

### [[20_Research/Papers/具身智能/ToyBlocks_A_Simulation_Framework_for_Scalable,_Controlled_Experiments_in_Robot_Manipulation|ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation]]

![[assets/2612.27334_figure.png|800]]

- **arXiv**: [2612.27334](https://arxiv.org/abs/2612.27334)
- **PDF**: https://arxiv.org/pdf/2612.27334
- **详细分析**: [[20_Research/Papers/具身智能/ToyBlocks_A_Simulation_Framework_for_Scalable,_Controlled_Experiments_in_Robot_Manipulation|ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation]]
- **作者**: Naman Shah, Yejin Kim, Rohun Tripathi, Sumeet Batra, Xinyu Zhang, Tobias Jülg, Jason Lee, Jordi Salvador, Stone Tao, Yichen Wei, Alvaro Herrasti, Harikrishnan Seetharaman...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 3.1（加权：具身智能 1.8，世界模型 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：GemBench, Meta-World, OCBench, RLBench, RoboEval, VIMA-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Evidence on how well robot foundation models generalize, or why they fail, is often inconclusive. Real-world evaluations rarely vary camera viewpoints, object layouts, or task structure independently, and the training data of most large robot models is not available for auditing. Simulation benchmarks are reproducible, but they rarely provide large-scale training data or control over how that data is generated. This paper presents ToyBlocks, a simulation framework for contact-rich and non-prehensile manipulation of semantically annotated blocks, in which one symbolic task specification drives data generation, policy training, and evaluation. ToyBlocks generates verified long-horizon demonstrations without teleoperation by sequencing motion-planned and reinforcement-learned skills with a task and skill planner across hundreds of parallel environments, trains hierarchical and end-to-end policies on the resulting data, and evaluates them with predicate-based measures of success and partial progress. Because the same specification is available at evaluation time, ToyBlocks can withhold parts of the task space by construction and replace either level of a hierarchical policy with an oracle. We use ToyBlocks for five studies. They show that fine-tuned vision-language-action models generalize poorly to withheld workspace regions and stack heights, and that simple changes to the training data recover much of the lost success; that the failures of a hierarchical VLA can be attributed to its planner or to its controller; that a frontier model acting through ToyBlocks skills plans reliably but makes perceptual errors; that video world models predict block interactions better than latent ones; and that policies trained only on ToyBlocks data transfer to a physical robot zero-shot. We release all code, data, models, and training recipes.

</details>

---

### [[20_Research/Papers/世界模型/Miro_Predicted_Covariates_as_an_Internal_Reference_for_Forecast_Revision_in_Time_Series_World_Models|Miro: Predicted Covariates as an Internal Reference for Forecast Revision in Time Series World Models]]

![[assets/2612.27313_first_page.png|800]]

- **arXiv**: [2612.27313](https://arxiv.org/abs/2612.27313)
- **PDF**: https://arxiv.org/pdf/2612.27313
- **详细分析**: [[20_Research/Papers/世界模型/Miro_Predicted_Covariates_as_an_Internal_Reference_for_Forecast_Revision_in_Time_Series_World_Models|Miro: Predicted Covariates as an Internal Reference for Forecast Revision in Time Series World Models]]
- **作者**: Yangyou Liu, Yutong Xia, Yuankai Wu
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.12（加权：强化学习 0.16，世界模型 0.96）
- **关联关键词**: WorldModel

#### 研究背景与动机

《Miro: Predicted Covariates as an Internal Reference for Forecast Revision in Time Series World Models》归入 世界模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：GCGNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Forecasting electricity prices or solar power often relies on external forecasts of future demand or weather, yet existing models treat incoming covariates as static inputs, bypassing internal covariate rollout or discarding it once an external forecast arrives. Even an accurate external forecast, however, carries opposite innovations depending on the model's prior expectation. We introduce Miro, a time series world model that brings horizon-wide state updating to future covariate space: it jointly predicts a coupled prior over future targets and covariates, updates predicted covariates via a Kalman-inspired gain, and revises targets from both updated covariates and their shift. Keeping both preserves the prior expectation even under full trust, while separating local covariate updates from a multi-step target gate lets nearby forecasts inform missing steps. Under a shared frozen prior, reading predicted covariates lowers five-task MSE from 0.271 to 0.255 with external forecasts (no average gain when zeroed); across 12 benchmarks, Miro improves clean accuracy over WorldTS and cuts strong-noise error by 19.8% over noise-trained WorldTS.

</details>

---

### [[20_Research/Papers/具身智能/A_Drosophila_connectome_prior_enables_adaptable_embodied_control|A Drosophila connectome prior enables adaptable embodied control]]

![[assets/2612.27285_figure.png|800]]

- **arXiv**: [2612.27285](https://arxiv.org/abs/2612.27285)
- **PDF**: https://arxiv.org/pdf/2612.27285
- **详细分析**: [[20_Research/Papers/具身智能/A_Drosophila_connectome_prior_enables_adaptable_embodied_control|A Drosophila connectome prior enables adaptable embodied control]]
- **作者**: Siyu Yu, Kanglei Zhou, Hongwei Yan, Xinyi Wang, Sen Song, Bo Hong, Liyuan Wang
- **cs 子类**: cs.AI, cs.NE
- **归属领域**: 具身智能
- **相关领域**: 具身智能
- **相关性评分**: 1.5（加权：具身智能 1.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《A Drosophila connectome prior enables adaptable embodied control》归入 具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied intelligence requires effective control as environments, movement demands and body morphologies change. Biological nervous systems support such adaptability through highly structured connectivity, yet whether evolved neural wiring itself confers a computational advantage remains unclear. Here we use the adult Drosophila brain connectome as a fixed recurrent structural prior for closed-loop embodied control. In a neuromechanical digital fly, connectome-based and multilayer-perceptron controllers perform comparably during nominal locomotion but diverge as control demands change. Across vertical terrain negotiation, lateral direction turning and longitudinal speed modulation, the connectome exhibits a consistent advantage, improving obstacle negotiation and speed tracking while supporting smoother directional reconfiguration. Mechanistic analyses reveal spontaneous recruitment of behaviourally relevant sensorimotor pathways and distinct local policy geometry associated with robust adaptation. The same connectome prior improves locomotion after transfer to a quadrupedal body and outperforms representative artificial controllers in maze navigation, with its advantage widening as maze complexity increases, while remaining effective across two-, three-, four- and six-legged embodiments. These results identify adaptability as a functional advantage of connectome structure and establish evolved neural wiring as a transferable prior for adaptive embodied control.

</details>

---

### [[20_Research/Papers/大模型/Reflect_and_Retrieve_Multimodal_Agentic_Retrieval_with_Reflection_and_Query_Agents_for_Document_Search|Reflect and Retrieve: Multimodal Agentic Retrieval with Reflection and Query Agents for Document Search]]

![[assets/2612.27276_figure.png|800]]

- **arXiv**: [2612.27276](https://arxiv.org/abs/2612.27276)
- **PDF**: https://arxiv.org/pdf/2612.27276
- **详细分析**: [[20_Research/Papers/大模型/Reflect_and_Retrieve_Multimodal_Agentic_Retrieval_with_Reflection_and_Query_Agents_for_Document_Search|Reflect and Retrieve: Multimodal Agentic Retrieval with Reflection and Query Agents for Document Search]]
- **作者**: Tryambak Gangopadhyay, Md Sirajus Salekin, Yiyue Qian, Nkechinyere Agu, Shinan Zhang, Rinne Han
- **cs 子类**: cs.AI, cs.IR
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.1（加权：大模型 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Reflect and Retrieve: Multimodal Agentic Retrieval with Reflection and Query Agents for Document Search》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Retrieving relevant pages from visually rich documents, with evidence in charts, tables, and figures rather than body text, remains difficult: a single-pass query against a fixed index misses content in visual elements, and reordering the same candidates cannot recover a page never retrieved. We propose Reflect and Retrieve, an agentic retrieval approach centered on a Reflection Agent. After an initial page-level retrieval, the agent uses a multimodal large language model to visually reason over the retrieved page images, judge whether the evidence is sufficient, and, when gaps remain, an orchestrator issues targeted follow-up retrievals to recover the missing pages. Evaluating on two benchmarks, MMDocIR and ViDoRe V3, the Reflection Agent delivers the dominant agentic gain: it is the only configuration to beat single-step retrieval for every reasoning model on both, improving Recall@N from 0.628 to 0.663 on MMDocIR and 0.566 to 0.644 on ViDoRe V3. The improvement comes from recovering relevant pages absent in initial retrieval. Our approach indicates a clear design order: selecting an optimal embedding approach for the retrieval tool is the first step, after which the Reflection Agent contributes more value than a query decomposition agent, positioning visual reflection as the key component for document search.

</details>

---

### [[20_Research/Papers/大模型/From_Perception_to_Function_The_Proximity_of_Robotic_Social_Emotion_Expressions_to_Humans|From Perception to Function: The Proximity of Robotic Social Emotion Expressions to Humans]]

![[assets/2612.27274_figure.png|800]]

- **arXiv**: [2612.27274](https://arxiv.org/abs/2612.27274)
- **PDF**: https://arxiv.org/pdf/2612.27274
- **详细分析**: [[20_Research/Papers/大模型/From_Perception_to_Function_The_Proximity_of_Robotic_Social_Emotion_Expressions_to_Humans|From Perception to Function: The Proximity of Robotic Social Emotion Expressions to Humans]]
- **作者**: Xiang Ma, Enmeng Lu, Wenzhao Sun, Ruida Zhu, Feifei Zhao, Ruolei Gu, Yi Zeng, Chao Liu
- **cs 子类**: cs.AI, cs.HC
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型
- **相关性评分**: 1.2（加权：大模型 0.2，机器人 1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《From Perception to Function: The Proximity of Robotic Social Emotion Expressions to Humans》归入 机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic social emotion expressions are essential for fostering meaningful human-robot interaction, yet their generation and evaluation remain challenging. Previous research has primarily relied on facial modalities and surface resemblance to human affect, overlooking the role of bodily dynamics and the need to assess social functionality. Across three studies, we combined facial and bodily movements to create a novel video database of robotic and human social emotion expressions and systematically examined their perceptual recognizability and functional effects. The results showed that robotic social emotions were perceptually identifiable at levels comparable to human expressions and, crucially, could elicit human-like behavioral responses in a trust-based interaction task. However, participants reported lower explicit trust toward robots, suggesting residual social cognitive biases despite functional equivalence. Together, these findings advance a dual perspective on robotic social emotion expressions - highlighting the importance of multimodal generation for naturalistic expressiveness and social functionality as a critical evaluative criterion. By integrating perceptual and functional criteria, this work may help bridge the emotional gap between humans and artificial agents, paving the way for more socially cohesive human-AI relationships.

</details>

---

### [[20_Research/Papers/强化学习/Offline_Abstract_World_Model_for_Autonomous_Racing_from_LiDAR|Offline Abstract World Model for Autonomous Racing from LiDAR]]

![[assets/2612.27239_figure.jpg|800]]

- **arXiv**: [2612.27239](https://arxiv.org/abs/2612.27239)
- **PDF**: https://arxiv.org/pdf/2612.27239
- **详细分析**: [[20_Research/Papers/强化学习/Offline_Abstract_World_Model_for_Autonomous_Racing_from_LiDAR|Offline Abstract World Model for Autonomous Racing from LiDAR]]
- **作者**: Aimen Boukhari
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 强化学习, 具身智能
- **相关性评分**: 2.2（加权：具身智能 0.3，强化学习 0.4，世界模型 1，机器人 0.5）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Offline Abstract World Model for Autonomous Racing from LiDAR》归入 世界模型、机器人、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：SPiRL, TinyLidarNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autonomous racing remains challenging due to the difficulty of generalizing learned driving policies to unseen tracks. Conventional approaches often rely on explicit state estimation, which can introduce computational overhead and sensitivity to estimation errors. Although deep reinforcement learning (RL) has shown promising results in autonomous racing, particularly in F1TENTH, online training requires extensive environment interactions and can lead to collisions and vehicle damage. Offline learning offers an alternative by reducing the need for online experimentation. Recent advances in world models have demonstrated their potential for model-based planning and control in robotics. Inspired by recent developments in offline world modeling, this work investigates the application of Online Planning with Offline Skill Models (OPOSM) to autonomous racing. The OPOSM framework is adapted to F1TENTH by modifying its planning procedure and relying exclusively on LiDAR observations, without requiring explicit state estimates. During inference, the learned world model is used to evaluate candidate skill sequences, while the Cross-Entropy Method (CEM) iteratively optimizes them to maximize the predicted driving reward, enabling planning without further online training. Experimental results show that the proposed approach achieves an 82% lap-completion rate on unseen tracks, compared with 67% for the offline baseline IQL and 42% for the online baseline PPO-LSTM.

</details>

---
