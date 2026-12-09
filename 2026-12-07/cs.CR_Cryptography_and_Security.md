# cs.CR | Cryptography and Security | 2026-12-07

#arxiv #ComputerScience

**论文数**: 2

### [[20_Research/Papers/大模型/The_Secret_Is_in_the_Sauce_Partitioning_Agent_Skills_to_Protect_Core_Logic|"The Secret Is in the Sauce": Partitioning Agent Skills to Protect Core Logic]]

![[assets/2612.07652_figure.png|800]]

- **arXiv**: [2612.07652](https://arxiv.org/abs/2612.07652)
- **PDF**: https://arxiv.org/pdf/2612.07652
- **详细分析**: [[20_Research/Papers/大模型/The_Secret_Is_in_the_Sauce_Partitioning_Agent_Skills_to_Protect_Core_Logic|"The Secret Is in the Sauce": Partitioning Agent Skills to Protect Core Logic]]
- **作者**: Qianli Wang, Huayong Wan, Yufei Ning, Junchao Wu, Boyang Ma, Lei Zhang, Biwei Yan, Yue Zhang
- **cs 子类**: cs.CR, cs.SE
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.8（加权：大模型 0.8）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《"The Secret Is in the Sauce": Partitioning Agent Skills to Protect Core Logic》归入 大模型 方向。该论文围绕 Cryptography and Security 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：SkillsBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Agent Skills enable large language model (LLM) agents to reuse domain expertise, but distributing Skills exposes proprietary logic, while hosting entire Skills remotely increases seller-side computational costs. Our key insight is that a Skill's core functionalities directly realize its advertised capabilities and can be separated from auxiliary operations. We present SkillSplit, a framework that automatically partitions existing Agent Skills to protect core functionalities while preserving local execution. SkillSplit identifies core functionalities across natural-language instructions and executable scripts, derives service interfaces, and rewrites Skills to invoke protected operations on demand. Across eight task categories, two agent-model combinations, and four deployment settings, disabling core access eliminates all observed full-task completion gains and reduces aggregate subgoal scores by 39.6%. With core access enabled, SkillSplit retains 98.5% of the complete Skills' aggregate subgoal score while reducing seller-side CPU consumption in all evaluated comparisons.

</details>

---

### [[20_Research/Papers/大模型/Should_LLM_Agents_Override_a_Strong_Intrusion_Detector_Measuring_Corrections_and_Harms|Should LLM Agents Override a Strong Intrusion Detector? Measuring Corrections and Harms]]

![[assets/2612.06885_first_page.png|800]]

- **arXiv**: [2612.06885](https://arxiv.org/abs/2612.06885)
- **PDF**: https://arxiv.org/pdf/2612.06885
- **详细分析**: [[20_Research/Papers/大模型/Should_LLM_Agents_Override_a_Strong_Intrusion_Detector_Measuring_Corrections_and_Harms|Should LLM Agents Override a Strong Intrusion Detector? Measuring Corrections and Harms]]
- **作者**: Mohammad Shafayet Jamil Hossain, A. B. M. Kamrul Islam Riad, Mohammad Ishtiaque Khan, Md Minhaz Chowdhury, Sharaban Tahora, Sharmin Yeasmin, Hossain Shahriar, Alfredo Cuzzocrea
- **cs 子类**: cs.CR
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.0（加权：大模型 1）
- **关联关键词**: LLM, Agent, ComputerVision

#### 研究背景与动机

《Should LLM Agents Override a Strong Intrusion Detector? Measuring Corrections and Harms》归入 大模型 方向。该论文围绕 Cryptography and Security 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Cryptography and Security 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language model (LLM) agents are increasingly used in cybersecurity, but their ability to improve intrusion detection remains unclear. This study evaluates five machine learning models using the CICIDS2017 dataset containing 2,830,743 network flows. XGBoost achieved the highest accuracy of 99.9341% on 424,612 test flows compared to other models. We then compared XGBoost with a standard LLM and a tool-assisted Agentic AI, both using Qwen3-4B. Among 97 confidence-stratified test cases, the standard LLM reproduced all XGBoost decisions, while the Agentic AI changed 18 decisions, correcting 2 errors but introducing 16 new ones. As a result, accuracy decreased from 82.47% to 68.04%, and false positives increased from 4 to 18. These findings suggest that access to additional tools and explanations does not necessarily improve intrusion detection. This study also introduces an evaluation framework that measures both the benefits and harms of AI-based decision review.

</details>

---
