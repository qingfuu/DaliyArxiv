# cs.HC | Human-Computer Interaction | 2026-11-30

#arxiv #ComputerScience

**论文数**: 2

### [[20_Research/Papers/机器人/When_Hospital_Robots_Ask_Staff_for_Help_Forecasting_Human_Support_in_Robot_Dispatch|When Hospital Robots Ask Staff for Help: Forecasting Human Support in Robot Dispatch]]

![[assets/2611.37626_first_page.png|800]]

- **arXiv**: [2611.37626](https://arxiv.org/abs/2611.37626)
- **PDF**: https://arxiv.org/pdf/2611.37626
- **详细分析**: [[20_Research/Papers/机器人/When_Hospital_Robots_Ask_Staff_for_Help_Forecasting_Human_Support_in_Robot_Dispatch|When Hospital Robots Ask Staff for Help: Forecasting Human Support in Robot Dispatch]]
- **作者**: Krzysztof Siwek, Aleksandra Świetlicka
- **cs 子类**: cs.HC, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《When Hospital Robots Ask Staff for Help: Forecasting Human Support in Robot Dispatch》归入 机器人、具身智能 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Hospital delivery robots still need people to load, receive, and clean them, so every robot mission is also a request for help addressed to the staff it is meant to relieve. We ask whether a dispatcher that forecasts this support chooses better robot missions or merely fewer of them, and what its choices ask of staff. A discrete event simulation replays 33,079 recorded requests of a university hospital, with robot missions supported by mobile transporters, by stationary local workers, or by both. Forecasting support lowers weighted tardiness by 0.163 weighted minutes per request relative to the same rollout with omitted support. Against random admission at matched coverage this benefit is almost entirely a volume effect, but at the same coverage the rule with omitted support is 0.090 weighted minutes per request worse than the support-aware rule, because it sends urgent requests to robots while the transporters needed for their handovers are busy; this comparison is unchanged when urgent requests make up 20 instead of 40% of demand. Seen from the staff side, a tardiness objective addresses most robot calls to busy people: 46% of the missions of the support-aware rule start when no transporter is idle, against 18\% under random admission, and released staff time overstates the relief of transporters, whose other duties are displaced as much as under human transport. A gate that admits a robot only when idle workers can serve it halves the calls to staff and lowers tardiness by a further 0.086 weighted minutes per request, mostly by admitting fewer robots. A CP-SAT scheduler adds no selection value beyond the rollout, and human transport keeps the lowest mean tardiness. Dispatch rules for hospital robots should therefore be judged by what they ask of staff as well as by the service they deliver.

</details>

---

### [[20_Research/Papers/机器人/Can_Robot_Narrative_Complexity_Influence_Human_Production_and_Engagement_in_Collaborative_Storytelling|Can Robot Narrative Complexity Influence Human Production and Engagement in Collaborative Storytelling?]]

![[assets/2611.36299_figure.png|800]]

- **arXiv**: [2611.36299](https://arxiv.org/abs/2611.36299)
- **PDF**: https://arxiv.org/pdf/2611.36299
- **详细分析**: [[20_Research/Papers/机器人/Can_Robot_Narrative_Complexity_Influence_Human_Production_and_Engagement_in_Collaborative_Storytelling|Can Robot Narrative Complexity Influence Human Production and Engagement in Collaborative Storytelling?]]
- **作者**: Carmela Calabrese, Maria Lombardi, Caterina Foglino, Marco Nasato, Federico Conti, Agnieska Wykowska, Lorenzo Natale
- **cs 子类**: cs.HC, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.9（加权：具身智能 0.6，机器人 1.3）
- **关联关键词**: Robotics

#### 研究背景与动机

《Can Robot Narrative Complexity Influence Human Production and Engagement in Collaborative Storytelling?》归入 机器人、具身智能 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language models have enabled robots to engage in adaptive storytelling interactions, opening new possibilities for their use in cognitive rehabilitation. However, limited attention has been devoted to understanding how the narrative behavior of a robot influences the contribution of the human partner. This work investigates whether controlling the narrative complexity of a humanoid modulates human narrative production during collaborative storytelling. We extend a previously developed architecture by introducing an automatic narrative-complexity analyzer based on the Monitoring Indicators of Scholarly Language (MISL) framework and by tuning the generation pipeline to produce two different narrative behaviours. Experiments in a within-subject study show that participants produced significantly more words and stories with higher microstructure scores in the complex condition, aligning to robot's narrative strategy. Participants also rated stories in the Complex condition as more likable and coherent and expressed preference for this interaction mode. The results suggest that the strategy adopted by a storytelling partner can influence human narrative behavior and attunement to the robot. These findings provide a first step toward adaptive narrative human--robot interaction paradigms for cognitive stimulation and, in the longer term, assessment and rehabilitation.

</details>

---
