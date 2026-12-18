# cs.CL | Computation and Language | 2026-12-17

#arxiv #ComputerScience

**论文数**: 4

### [[20_Research/Papers/强化学习/STIR_State-Guided_Trajectory_Intervention_and_Repair_for_Agentic_Reinforcement_Learning|STIR: State-Guided Trajectory Intervention and Repair for Agentic Reinforcement Learning]]

![[assets/2612.26329_first_page.png|800]]

- **arXiv**: [2612.26329](https://arxiv.org/abs/2612.26329)
- **PDF**: https://arxiv.org/pdf/2612.26329
- **详细分析**: [[20_Research/Papers/强化学习/STIR_State-Guided_Trajectory_Intervention_and_Repair_for_Agentic_Reinforcement_Learning|STIR: State-Guided Trajectory Intervention and Repair for Agentic Reinforcement Learning]]
- **作者**: Anxin Tian, Xing Li, Yiming Li, Jiannan Wu, Ruiyuan Gao, Lewei Yao, Lanqing Hong, Weizhe Lin, Mingxuan Yuan, Yaoyuan Wang
- **cs 子类**: cs.CL, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.37（加权：大模型 0.25，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《STIR: State-Guided Trajectory Intervention and Repair for Agentic Reinforcement Learning》归入 强化学习、大模型、世界模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Awesome-Hint-Based-RL, PivoARL, R2E-Gym, SWE-Gym, SWE-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Training coding agents with Group Relative Policy Optimization (GRPO) requires costly tool-using rollouts, yet all-failure groups provide no binary reward contrast and sparse-success groups offer few positive examples. We introduce State-Guided Trajectory Intervention and Repair (STIR). Structured execution evidence supports teacher diagnosis, checked sandbox reentry, and student-generated correction. Its text interface supports black-box and white-box teachers without their logits or gradients. The sparse-only variant (\STIRs{}) replaces failed slots in sparse-success groups. STIR also adds shared-hint groups for all-zero groups. Both preserve the context of corrected actions. With Qwen3-14B, STIR achieves 20.4\% on SWE-bench Verified, versus 9.8\% for the base model and 17.0\% for GRPO, also exceeding contemporary QwQ-32B (18.8\%) and Gemma3-27B (10.2\%) references. Local validation reaches 23.13\%, 4.38 percentage points above the final GRPO checkpoint; it reaches GRPO's observed validation peak in 17.5\% less recorded training-step time. Fixed-policy probes identify structured evidence and actionable guidance as useful ingredients of recovery. Offline SFT trained on verified repairs for three epochs reaches 17.34\% local success, versus 21.56\% for \STIRs{} and 23.13\% for STIR. Together with controlled seed continuations, these results support integrating state-guided correction into relative RL to improve \mbox{independent student performance}.

</details>

---

### [[20_Research/Papers/世界模型/Quorum_A_Multi-Reference_Benchmark_for_Egocentric_Video_Captioning|Quorum: A Multi-Reference Benchmark for Egocentric Video Captioning]]

![[assets/2612.25726_figure.png|800]]

- **arXiv**: [2612.25726](https://arxiv.org/abs/2612.25726)
- **PDF**: https://arxiv.org/pdf/2612.25726
- **详细分析**: [[20_Research/Papers/世界模型/Quorum_A_Multi-Reference_Benchmark_for_Egocentric_Video_Captioning|Quorum: A Multi-Reference Benchmark for Egocentric Video Captioning]]
- **作者**: Daniel Zhao, Jennifer Chen, Ziyu Li, Karim El-Refai, Sunho Kevin Chung, Maggie Tan, Bai Yang, William Elloway, Qianzhong Chen, Kangxin Yuan, Philipp Wu, Daniel Li
- **cs 子类**: cs.CL, cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型
- **相关性评分**: 1.0（加权：具身智能 0.3，世界模型 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《Quorum: A Multi-Reference Benchmark for Egocentric Video Captioning》归入 机器人、具身智能、世界模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OmniCapBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Captioned egocentric video has become a major source of training data for robot policies and world models. These captions are now produced by models at scale, so measuring their quality is essential. There is no single correct way to segment or caption a video since event boundaries can be ambiguous, and descriptions can vary in detail. Existing benchmarks typically score against one reference annotation, treating legitimate variation as error. We introduce Quorum, 25 hours of in-the-wild egocentric video from 19 different environments. Ten annotators independently segment and caption each clip from scratch, at two levels of granularity: higher-order goals over all 25 hours, and the hand-object actions that achieve them, over a 10-hour subset. In total, we provide 250 and 100 respective hours of reference annotation from about 7,700 hours of annotation effort. While annotators vary widely over how finely to segment, where to segment, and what content to mention, an audit against the video finds their captions wrong far less often than they differ, so most of this diversity is due to legitimate annotator choice. We introduce segmentation and caption metrics that credit each boundary and each described event by how many annotators agree with it. With a single reference, the choice of annotator changes which of two captions scores higher in a third of cases under our metric. The best models segment goals as well as annotators but fall short in what they describe, misidentifying the action or object two to three times as often. Different models also tend to miss the same events, so scoring models against model-drafted references would likely hide these omissions. To let models be scored against a wide range of human annotation rather than a single or model-drafted reference, we release the multi-reference egocentric video annotations, the evaluation metric, and a leaderboard.

</details>

---

### [[20_Research/Papers/大模型/Sentence_Filtering_for_Adaptive_Retrieval-Augmented_Generation_in_Multi-Hop_Question_Answering|Sentence Filtering for Adaptive Retrieval-Augmented Generation in Multi-Hop Question Answering]]

![[assets/2612.25581_first_page.png|800]]

- **arXiv**: [2612.25581](https://arxiv.org/abs/2612.25581)
- **PDF**: https://arxiv.org/pdf/2612.25581
- **详细分析**: [[20_Research/Papers/大模型/Sentence_Filtering_for_Adaptive_Retrieval-Augmented_Generation_in_Multi-Hop_Question_Answering|Sentence Filtering for Adaptive Retrieval-Augmented Generation in Multi-Hop Question Answering]]
- **作者**: Omala Koralage, Damiano Spina
- **cs 子类**: cs.CL, cs.IR
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.95（加权：大模型 0.95）
- **关联关键词**: LLM

#### 研究背景与动机

《Sentence Filtering for Adaptive Retrieval-Augmented Generation in Multi-Hop Question Answering》归入 大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：HotpotQA, TriviaQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Adaptive Retrieval-Augmented Generation (RAG) systems such as Self-aware Knowledge Retrieval (SeaKR) typically retrieve passages iteratively based on the Large Language Model (LLM)'s internal uncertainty, but use the full retrieved passages as external context without filtering irrelevant content which can reduce answer generation quality. In this work, we examine how sentence-level filtering methods applied to retrieved passages affect answer generation in uncertainty-based adaptive RAG for multi-hop question answering. We compare two filtering approaches: within-passage sentence filtering (WPSF), which filters sentences within each retrieved passage independently and passes all filtered passages to the LLM, and cross-passage sentence filtering (CPSF), which selects the most relevant sentences globally across all retrieved passages and passes a single fused passage to the LLM. Preliminary results on the HotpotQA and 2WikiMultiHopQA multi-hop question answering datasets show that WPSF is significantly more effective than CPSF, yet neither differs significantly from the unfiltered baseline (SeaKR). A qualitative analysis indicates that the results depend largely on how filtering is integrated into SeaKR: the filtered text is not kept for later reasoning steps, which leads to repeated searches and early stops, and CPSF, by selecting a fixed number of sentences across all passages, can leave out the sentence needed for the answer.

</details>

---

### [[20_Research/Papers/大模型/Hindsight_Process_Reward_Modeling_for_Reinforcement_Learning_of_Multi-turn_LLM_Agents|Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents]]

![[assets/2612.25436_figure.png|800]]

- **arXiv**: [2612.25436](https://arxiv.org/abs/2612.25436)
- **PDF**: https://arxiv.org/pdf/2612.25436
- **详细分析**: [[20_Research/Papers/大模型/Hindsight_Process_Reward_Modeling_for_Reinforcement_Learning_of_Multi-turn_LLM_Agents|Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents]]
- **作者**: Woogyeol Jin, Juyong Lee, Zhiyuan He, Yuqing Yang, Kimin Lee
- **cs 子类**: cs.CL, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 2.27（加权：大模型 0.95，强化学习 1.16，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents》归入 强化学习、大模型、世界模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ALFWorld, ScienceWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Process reward models (PRMs) are commonly employed to provide step-level rewards for training multi-turn LLM agents with reinforcement learning (RL). In this work, we show that process rewards are more effective for RL when labeled in hindsight by observing the full trajectory, including how it unfolds after the current step. However, prior PRM approaches observe only part of the trajectory or read it in the reverse direction, creating a mismatch between how the trajectory is observed when assigning labels and how the PRM reads it, which makes it hard to leverage such labels effectively. To address this, we propose the Hindsight Process Reward Model (HPRM), which resolves this mismatch efficiently by letting the scoring token at each step read the entire trajectory as the labeler does within a single forward pass via a modified attention mask. Across various agentic domains and model backbones, HPRM improves label prediction over other PRM approaches, provides a more effective reward signal for RL, and is more robust to reward overoptimization.

</details>

---
