# cs.CR | Cryptography and Security | 2026-12-17

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/具身智能/Triptych_Benchmarking_LLM_Agents_on_RTL_Bugs_with_Linked_Root_Causes,_Assertions,_and_Stimuli|Triptych: Benchmarking LLM Agents on RTL Bugs with Linked Root Causes, Assertions, and Stimuli]]

![[assets/2612.26821_first_page.png|800]]

- **arXiv**: [2612.26821](https://arxiv.org/abs/2612.26821)
- **PDF**: https://arxiv.org/pdf/2612.26821
- **详细分析**: [[20_Research/Papers/具身智能/Triptych_Benchmarking_LLM_Agents_on_RTL_Bugs_with_Linked_Root_Causes,_Assertions,_and_Stimuli|Triptych: Benchmarking LLM Agents on RTL Bugs with Linked Root Causes, Assertions, and Stimuli]]
- **作者**: Yinshuai Li, Jinyan Xu, Liangwei Qiu, Wei Peng, Yinqian Zhang
- **cs 子类**: cs.CR, cs.SE
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.9（加权：大模型 0.9）
- **关联关键词**: LLM, Agent, EmbodiedAI

#### 研究背景与动机

《Triptych: Benchmarking LLM Agents on RTL Bugs with Linked Root Causes, Assertions, and Stimuli》归入 大模型 方向。该论文围绕 Cryptography and Security 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AssertionBench, HWE-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Deploying LLM agents for RTL debugging and verification requires diagnosing which reasoning steps succeed and which fail. However, existing benchmarks typically evaluate a single end-to-end outcome per bug, such as patch pass rate, obscuring whether failures stem from fault localization, invariant specification, or test generation. We introduce Triptych, a repository-level benchmark that annotates each of 130 RTL bugs with three linked references, namely its root-cause statements, a violation-detecting assertion, and positive/negative stimuli. The three references validate one another in co-simulation, and each of them scores a separate task on the bug. In these tasks, the agent must localize the bug, write an assertion that detects it, and generate a stimulus that triggers it. In addition, design-comprehension probes on the six processor and SoC designs that contain the bugs show how well agents comprehend the RTL. In total, Triptych comprises 1,300 task instances over 122,888 lines of RTL. Seven LLM agents with repository-navigation tools localize the buggy module with 83.0% F1 on average but the buggy statements with 54.0%. They reach 61.4% on assertion generation and 46.5% on stimulus generation. Per-bug scores of the three tasks correlate weakly, with mean Spearman coefficients between 0.11 and 0.21. Therefore, for each bug, the score of one task is a weak proxy for the others, and Triptych reports all three.

</details>

---
