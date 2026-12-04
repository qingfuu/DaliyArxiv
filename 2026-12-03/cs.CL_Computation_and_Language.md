# cs.CL | Computation and Language | 2026-12-03

#arxiv #ComputerScience

**论文数**: 3

### [[20_Research/Papers/大模型/Multi-Task_Post-Training_of_Small_Language_Models_for_Industrial_Job-Person_Matching_From_SFT_Cold-Start_to_Reinforcement_Learning|Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching: From SFT Cold-Start to Reinforcement Learning]]

![[assets/2612.04106_figure.png|800]]

- **arXiv**: [2612.04106](https://arxiv.org/abs/2612.04106)
- **PDF**: https://arxiv.org/pdf/2612.04106
- **详细分析**: [[20_Research/Papers/大模型/Multi-Task_Post-Training_of_Small_Language_Models_for_Industrial_Job-Person_Matching_From_SFT_Cold-Start_to_Reinforcement_Learning|Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching: From SFT Cold-Start to Reinforcement Learning]]
- **作者**: Fuyuan Zhang, Xiaodong Zhong, Huabi Liang, Ping Lu, Guirong Xu, Hengyuan Cao, Hui Zhang, Haidong Wang, Xiaohua Luo
- **cs 子类**: cs.CL, cs.IR, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.37（加权：大模型 0.25，强化学习 0.96，世界模型 0.16）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching: From SFT Cold-Start to Reinforcement Learning》归入 强化学习、大模型、世界模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Job-person matching is a core component of recruitment platforms. Large language models (LLMs) judge semantics better, yet deploying them here is difficult: online pipelines bound latency and concurrency, API and self-hosted inference costs scale with volume, and long chain-of-thought (CoT) tightens both. We study two scenarios and a low-cost path: resume screening must return a verdict in one minute, replacing a per-call external API with a self-hosted model; ad-invitation ranking must consume all JD-resume pairs in about ten minutes, so any slowdown misses the window. They leave one feasible region: a single small model with no-CoT inference. We build on Qwen3-4B and organize JD dimension extraction, dimension-level matching, and overall matching into a capability ladder, with independent samples and one distillation pipeline for two-stage training: an SFT cold start followed by GSPO-based reinforcement learning (RL). On stratified evaluation sets (4,388/3,587/4,093), SFT (E9) raises the exact-match rate of both structured tasks from 23.0/14.2 to 72.4/59.8, and RL4 further to 88.4/64.1; overall matching stays near 0.64. Dimension extraction exceeds Qwen3.7-Max and DeepSeek-V4-Pro, dimension-level matching trails them by 3.6-7.8 pp yet beats Qwen3.7-Plus and DeepSeek-V4-Flash, and overall matching trades wins and losses with all four. RL gains shrink with reward verifiability: largest on extraction; on noisy semantic judgment, SFT must come first, with RL as conditional refinement. Online experiments yield two re-ranking rules: the LLM re-ranking increment concentrates in a pCVR band, where in-band weighting helps, with limited cross-band gain; after rollout by job family, HR positive feedback rises in soft-semantic families and falls in hard-skill families, canceling out globally. LLM intervention in re-ranking should thus be opened by band and job family, not at full volume.

</details>

---

### [[20_Research/Papers/大模型/RLEF_Reinforcement_Learning_from_Ecosystem_Feedback_for_LLM-Powered_Industrial_Retrieval|RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval]]

![[assets/2612.03359_figure.png|800]]

- **arXiv**: [2612.03359](https://arxiv.org/abs/2612.03359)
- **PDF**: https://arxiv.org/pdf/2612.03359
- **详细分析**: [[20_Research/Papers/大模型/RLEF_Reinforcement_Learning_from_Ecosystem_Feedback_for_LLM-Powered_Industrial_Retrieval|RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval]]
- **作者**: Ziwei Guan, Shivani Modi, Buyun Zhang, Liang Luo, Zhengyu Zhang, Jingjing Zhang, Tongyi Tang, Maksym Omelchenko, Abhinandan Kelgere Ramesh, Hongnan Wang, Wenqian Ye, Junlan Lu...
- **cs 子类**: cs.CL, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.67（加权：大模型 0.55，强化学习 0.96，世界模型 0.16）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval》归入 强化学习、大模型、世界模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Industrial recommendation systems increasingly use LLM-generated content as input, but the generators are still trained primarily with language-level objectives that ignore the retrieval outcomes their content induces. Attributed conversions appear to provide the missing supervision, but each conversion reflects a specific interaction. The resulting signal is sparse and does not generalize across the broader candidate set. We propose Reinforcement Learning from Ecosystem Feedback (RLEF), which combines attributed conversions with qualified off-loop engagement and turns them into a rank-based reward over the serving candidate index. For mobile app advertising on a major platform, we post-train an LLM generator with on-policy rollouts scored by the frozen production encoder and serving-time candidate index, rewarding profiles that rank feedback targets ahead of hard-negative competitors. Across five independent offline runs, RLEF improves recall@200 by 10.6% over a strong reward-filtered distillation baseline. Reward-source controls show that ecosystem feedback supplies most of the gain, while evaluations with nine dense encoders show transfer beyond the training embedding space. We deployed in two stages. A first launch introduced the semantic-profile path with a zero-shot generator and lifted the App Ads topline metric by 2.1% and conversion rate by 1.0%. A follow-up launch of the RLEF-trained generator, with an updated candidate ordering, added a further 2.79% and 0.8%, respectively.

</details>

---

### [[20_Research/Papers/强化学习/DR_Tulu_2_Scaling_Simulated_Environments_for_Deep_Research_Agents|DR Tulu 2: Scaling Simulated Environments for Deep Research Agents]]

![[assets/2612.02821_figure.png|800]]

- **arXiv**: [2612.02821](https://arxiv.org/abs/2612.02821)
- **PDF**: https://arxiv.org/pdf/2612.02821
- **详细分析**: [[20_Research/Papers/强化学习/DR_Tulu_2_Scaling_Simulated_Environments_for_Deep_Research_Agents|DR Tulu 2: Scaling Simulated Environments for Deep Research Agents]]
- **作者**: Zijian Chen, Gonçalo Faria, Jingming Zhuo, Rulin Shao, Shashank Gupta, Dongfu Jiang, Luke Zettlemoyer, Pang Wei Koh, Noah A. Smith, Faeze Brahman, Pradeep Dasigi, Akari Asai
- **cs 子类**: cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 具身智能, 世界模型
- **相关性评分**: 1.47（加权：具身智能 0.3，大模型 0.65，强化学习 0.36，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《DR Tulu 2: Scaling Simulated Environments for Deep Research Agents》归入 大模型、强化学习、具身智能 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environment construction for coding agents, we introduce DR-Anything, a framework that co-designs research tasks and simulated search environments for long-horizon RL. Given a document collection and a small set of seeds, DR-Anything uses a Deep Research agent to synthesize questions and verifiers grounded in the collection, and expands the local search corpus with web pages an agent is likely to issue queries for. We use DR-Anything to construct training environments for general web search, finance, and science. Local retrieval reduces search wait time per rollout 233-fold, enabling substantially higher training throughput without per-query API fees. We observe no sim-to-real gap across the three domains, with agents trained in simulation matching the performance of those trained using live search. Trained entirely in these simulated environments, our model, DR-Tulu2-4B, sets a new state of the art among open Deep Research agents on 9 of 10 diverse benchmarks, outperforming specialized agents nearly 10 times its size and on par with general models nearly 100 times its size.

</details>

---
