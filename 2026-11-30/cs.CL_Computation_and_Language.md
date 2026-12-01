# cs.CL | Computation and Language | 2026-11-30

#arxiv #ComputerScience

**论文数**: 2

### [[20_Research/Papers/大模型/PocketRL_Training_a_7B_Language_Model_with_Reinforcement_Learning_on_One_RTX_5090|PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090]]

![[assets/2611.37942_first_page.png|800]]

- **arXiv**: [2611.37942](https://arxiv.org/abs/2611.37942)
- **PDF**: https://arxiv.org/pdf/2611.37942
- **详细分析**: [[20_Research/Papers/大模型/PocketRL_Training_a_7B_Language_Model_with_Reinforcement_Learning_on_One_RTX_5090|PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090]]
- **作者**: Stephen Chung, Wenyu Du
- **cs 子类**: cs.CL, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.57（加权：大模型 0.45，强化学习 0.96，世界模型 0.16）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090》归入 强化学习、大模型、世界模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PocketRL, SimpleRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

It is now common to post-train large language models with reinforcement learning with verifiable rewards (RLVR), but its heavy memory use, and hence high cost, is an important bottleneck for RLVR research and a major expense in training frontier models. We introduce PocketRL, a low-cost, memory-efficient RLVR code base that trains a 7B model on a single RTX 5090 and a 27B model on only four, without CPU offloading. PocketRL combines two ideas. First, we project each layer's gradient and optimizer state onto a small basis fitted to the layer's input activations by a QR factorisation, which we call ActGRA, and show that such a basis retains far more of the gradient than the random projections used in prior work. Second, we propose training on 16-bit weights with half an extra byte per weight that carries the rounding error, which prevents small updates from being lost. The same 16-bit weights are used for inference, which saves further memory. Together, these methods reduce memory use for training a 7B model by 84%. This enables us to train a competitive 7B model in less than 8 hours on a single RTX 5090 for just $4.71, less than 9% of the cost of training comparable models. PocketRL also reduces the cost of a 27B training step by more than 77% compared with similar code bases. We open-source our PocketRL code base.

</details>

---

### [[20_Research/Papers/具身智能/How_Much_Weight_Can_Your_LLM_Bench_Benchmarking_Weight-Space_Programming_on_Open_Language_Models|How Much Weight Can Your LLM Bench? Benchmarking Weight-Space Programming on Open Language Models]]

![[assets/2611.36676_first_page.png|800]]

- **arXiv**: [2611.36676](https://arxiv.org/abs/2611.36676)
- **PDF**: https://arxiv.org/pdf/2611.36676
- **详细分析**: [[20_Research/Papers/具身智能/How_Much_Weight_Can_Your_LLM_Bench_Benchmarking_Weight-Space_Programming_on_Open_Language_Models|How Much Weight Can Your LLM Bench? Benchmarking Weight-Space Programming on Open Language Models]]
- **作者**: Pedro Moreira, Leonida Lumburovska
- **cs 子类**: cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 世界模型, 具身智能, 强化学习
- **相关性评分**: 1.67（加权：具身智能 0.3，大模型 0.85，强化学习 0.16，世界模型 0.36）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《How Much Weight Can Your LLM Bench? Benchmarking Weight-Space Programming on Open Language Models》归入 大模型、世界模型、具身智能 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、世界模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：IWIBench, WSPBench, WeightBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language models (LLMs) are improving rapidly and now solve increasingly complex tasks. However, much of this progress is concentrated in domains that models are explicitly trained for and tested on, such as mathematics and programming in Python and other widely used languages. On less explored tasks, such as rare programming languages, niche formats, and problems rarely seen in benchmarks, general-purpose LLMs are noticeably weaker. Weight-space programming (WSP) suggests a different route: an LLM reads and writes a neural network's weights directly, leveraging only forward passes, to achieve a desired behaviour. We introduce OpenWSP, a benchmark of 152 tasks that measures how well LLMs program weights (with an upcoming evaluation-only version of 500 tasks that will be kept private to prevent benchmaxing). In each task, an agent gets the weights of a small open language model (360M-1.7B parameters) in a Python kernel and, without gradients, must work out how the model was trained or modified, change a specific behaviour, or make it better at a skill scored on hidden held-out prompts. We evaluate ten frontier and open LLMs as WSP agents, one of them with and without thinking. On a 0-100 improvement index, the best agent tested, GPT-6.1 Sol, scores 51.0, and the best open-weights agent, Qwen3.8-27B, scores 7.5. Skill tasks are the hardest family for most agents. Still, on some tasks WSP manages to substantially improve the small models: when teaching a model new facts, six of the eleven agents close more than half of the gap between the unedited model and a perfect score, and when teaching answer set programming, a language rarely seen in training, two agents close more than 90% of it. As future work, we propose extending the benchmark to other architectures and modalities, from world models and vision-language-action models to audio and image flow-matching models.

</details>

---
