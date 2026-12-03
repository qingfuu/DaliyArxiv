# cs.CL | Computation and Language | 2026-12-01

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/具身智能/Rethinking_Task_Success_for_Embodied_LLM_Agents|Rethinking Task Success for Embodied LLM Agents]]

![[assets/2611.38531_first_page.png|800]]

- **arXiv**: [2611.38531](https://arxiv.org/abs/2611.38531)
- **PDF**: https://arxiv.org/pdf/2611.38531
- **详细分析**: [[20_Research/Papers/具身智能/Rethinking_Task_Success_for_Embodied_LLM_Agents|Rethinking Task Success for Embodied LLM Agents]]
- **作者**: Zhimei Chen, Mu Chen
- **cs 子类**: cs.CL
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 2.15（加权：具身智能 1.2，大模型 0.95）
- **关联关键词**: LLM, Agent, EmbodiedAI

#### 研究背景与动机

《Rethinking Task Success for Embodied LLM Agents》归入 具身智能、大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Computation and Language 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ALFWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Trained language agents complete about 90% of the household tasks in ALFWorld, a benchmark of embodied text games. Top-leading solutions attribute these gains to better trajectory data and credit assignment, and read the success rate as evidence that the agent acts on what it observes. However, we find that ALFWorld can be solved with almost no observation: a script that visits receptacles in an order fixed by training-set frequencies and checks one fact per stop, whether the target is present, solves all unseen games. More importantly, even this fact need not be observed, since the list of admissible actions that trained agents receive at every step contains it. Success rate thus cannot distinguish an agent that perceives from one that follows a routine. We introduce Lookout, an evaluation protocol that measures what an agent reads by editing the observation and the action list separately and by perturbing episodes in ways a routine cannot absorb. Specifically, applied to six open models, it shows that the strongest still solves 75% of unseen games with every observation emptied, almost never retries an action that the environment reports as failed, and loses 27 points of success when told a false location.

</details>

---
