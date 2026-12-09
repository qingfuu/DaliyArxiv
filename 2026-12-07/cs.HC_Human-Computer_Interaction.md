# cs.HC | Human-Computer Interaction | 2026-12-07

#arxiv #ComputerScience

**论文数**: 2

### [[20_Research/Papers/具身智能/Expected_Comfort_in_Embodied_Learning_A_Framework_of_Design_Considerations_and_a_Validated_Measurement_Scale|Expected Comfort in Embodied Learning: A Framework of Design Considerations and a Validated Measurement Scale]]

![[assets/2612.07801_figure.png|800]]

- **arXiv**: [2612.07801](https://arxiv.org/abs/2612.07801)
- **PDF**: https://arxiv.org/pdf/2612.07801
- **详细分析**: [[20_Research/Papers/具身智能/Expected_Comfort_in_Embodied_Learning_A_Framework_of_Design_Considerations_and_a_Validated_Measurement_Scale|Expected Comfort in Embodied Learning: A Framework of Design Considerations and a Validated Measurement Scale]]
- **作者**: Xiaoxuan Li, Manu Kapur, Julia Chatain
- **cs 子类**: cs.HC
- **归属领域**: 具身智能
- **相关领域**: 具身智能
- **相关性评分**: 1.2（加权：具身智能 1.2）
- **关联关键词**: EmbodiedAI

#### 研究背景与动机

《Expected Comfort in Embodied Learning: A Framework of Design Considerations and a Validated Measurement Scale》归入 具身智能 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied learning activities vary widely in the types of movements, technologies, and social contexts they involve. After being introduced to an embodied learning activity, learners form expectations about what participating will feel like, even before their first move. These pre-participation expectations may influence their willingness to participate and, subsequently, their engagement and learning outcomes. We conceptualize these expectations as Expected Comfort: learners' expected physical, emotional, and social comfort before participation, extending existing evaluations that primarily assess experienced comfort after interaction. To translate this conceptualization into design practice, we first synthesize the literature to develop a framework identifying interaction design characteristics that may shape expected comfort. We then develop and psychometrically validate the Scale of Expected Comfort in Embodied Learning (SECEL). Together, the framework and scale enable designers to anticipate, assess, and design for learners' comfort before participation, positioning expected comfort as a key consideration in embodied learning design.

</details>

---

### [[20_Research/Papers/具身智能/Belief-Based_Geometric_Policy_Composition_for_Shared_Autonomy|Belief-Based Geometric Policy Composition for Shared Autonomy]]

![[assets/2612.07790_figure.png|800]]

- **arXiv**: [2612.07790](https://arxiv.org/abs/2612.07790)
- **PDF**: https://arxiv.org/pdf/2612.07790
- **详细分析**: [[20_Research/Papers/具身智能/Belief-Based_Geometric_Policy_Composition_for_Shared_Autonomy|Belief-Based Geometric Policy Composition for Shared Autonomy]]
- **作者**: Kay Pompetzki, Cristiana de Farias, Joao Carvalho, Yaonan Zhu, Yasuhisa Hasegawa, Georgia Chalvatzaki, Jan Peters
- **cs 子类**: cs.HC, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 0.8（加权：具身智能 0.3，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Belief-Based Geometric Policy Composition for Shared Autonomy》归入 机器人、具身智能 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Shared autonomy requires inferring operator intent while balancing autonomous assistance with direct operator control. Many shared-autonomy approaches rely on goal estimates to select assisting policies or determine control authority, which can lead to conflicting assistance when the operator needs to deviate from the predicted motion. We propose BAGEL, a shared-autonomy framework that combines Bayesian goal inference with belief-weighted geometric policy composition using Riemannian Motion Policies. Operator input serves both as evidence for goal inference and as a direct control policy, allowing the operator to redirect the robot when autonomous guidance is insufficient. A separate belief adjusts the relative influence of operator input and autonomous assistance on the robot's motion. We analyze the resulting composition as a virtual mechanical system, establishing passivity under fixed policy weights and bounding the storage changes induced by belief updates. Experiments in planar navigation and SE(3) manipulation demonstrate high task success across increasingly complex settings. In a real-robot study with 18 participants, our method achieves objective performance comparable to fixed arbitration but is significantly preferred over it and receives higher assistance-specific ratings. Our results show that adapting control authority can improve the operator experience even when task performance is similar.

</details>

---
