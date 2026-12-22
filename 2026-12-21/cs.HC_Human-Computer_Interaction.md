# cs.HC | Human-Computer Interaction | 2026-12-21

#arxiv #ComputerScience

**论文数**: 4

### [[20_Research/Papers/具身智能/PolicyProbe_Using_Robot_Policies_to_Prioritize_and_Evaluate_Explanations_of_Embodied_Skill|PolicyProbe: Using Robot Policies to Prioritize and Evaluate Explanations of Embodied Skill]]

![[assets/2612.30529_figure.png|800]]

- **arXiv**: [2612.30529](https://arxiv.org/abs/2612.30529)
- **PDF**: https://arxiv.org/pdf/2612.30529
- **详细分析**: [[20_Research/Papers/具身智能/PolicyProbe_Using_Robot_Policies_to_Prioritize_and_Evaluate_Explanations_of_Embodied_Skill|PolicyProbe: Using Robot Policies to Prioritize and Evaluate Explanations of Embodied Skill]]
- **作者**: Hyunyoung Han, Jieyeon Woo, Mingyu Han, Ammar Al-Taie, John H Williamson, Roderick Murray-Smith, Ian Oakley
- **cs 子类**: cs.HC, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.2（加权：具身智能 1.8，大模型 0.1，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《PolicyProbe: Using Robot Policies to Prioritize and Evaluate Explanations of Embodied Skill》归入 具身智能、机器人、大模型 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied skills often rely on control relations that performers enact but cannot readily articulate, making them hard to teach. Video demonstrations show skilled performance but not which of many cues are critical. We investigate how learned robot policies can support the identification of candidate control relations. In paddle-ball bouncing, six competent humanoid policies serve as instrumented probes: a common outcome-loading score ranks eight candidates alongside complementary control diagnostics. We examine 256 human-observer explanations and 192 VLM explanations crossing three information sources with structured and unstructured elicitation. Structured elicitation yields more complete explanations, whereas policy-derived information yields more observationally aligned VLM explanations in our fixed model panel, without increasing completeness. Some complete and aligned explanations also receive model-conditioned support under counterfactual intervention. Calibration and sensitivity analyses characterize the physical model's uncertainty. Our work treats embodied-skill explanation as a two-stage process: identifying and validating candidate relations, then determining how to communicate them.

</details>

---

### [[20_Research/Papers/机器人/Failure_Has_a_Footprint_Rethinking_Sidewalk_Robot_Failure_in_Public_Space|Failure Has a Footprint: Rethinking Sidewalk Robot Failure in Public Space]]

![[assets/2612.29962_figure.png|800]]

- **arXiv**: [2612.29962](https://arxiv.org/abs/2612.29962)
- **PDF**: https://arxiv.org/pdf/2612.29962
- **详细分析**: [[20_Research/Papers/机器人/Failure_Has_a_Footprint_Rethinking_Sidewalk_Robot_Failure_in_Public_Space|Failure Has a Footprint: Rethinking Sidewalk Robot Failure in Public Space]]
- **作者**: Kaizhen Tan, Tim Guangyu Wu, Diyu Zheng, ChengHe Guan
- **cs 子类**: cs.HC, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics, Systems

#### 研究背景与动机

《Failure Has a Footprint: Rethinking Sidewalk Robot Failure in Public Space》归入 机器人、具身智能 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

As service robots enter public streets, their failures raise challenges for the management of shared public space. A stopped sidewalk robot can obstruct pedestrian access and disproportionately affect disabled pedestrians who depend on continuous accessible routes. Prior HRI research has examined how robots communicate failure, seek help, and recover, yet the stopping positions of failed robots, their impacts on pedestrian accessibility, and the restoration of pedestrian access have received less attention. We present a multi-scale analytical framework for public robot failure based on three capacities: robotic residual mobility, urban spatial affordance, and institutional restoration capability. We examine these capacities through robot-level simulation, a spatial audit of sidewalk networks, and analysis of robot regulations and municipal obstruction records. Simulation results show that limited residual mobility can improve pedestrian clearance. With a 2 m repositioning budget, maximizing clear width leaves similar pedestrian clearance to access-aware repositioning but obstructs accessibility features in 16.8% of stops, compared with 0.6%. The benefits of residual mobility are constrained by urban spatial affordance: 28.0% of New York's sidewalk length lies on segments with no width-compliant stopping position, with the nearest qualifying segments often beyond the reach of local repositioning. Recent city rules impose 30-minute limits on robot idling or malfunction response, while municipal records of other sidewalk obstructions show days-scale administrative closure and rarely establish when access was restored. These findings show that safe failure handling depends on the broader robot--city--institution system, requiring coordination across onboard fallback strategies, urban deployment conditions, and institutional processes for restoring pedestrian access.

</details>

---

### [[20_Research/Papers/机器人/Robomorphic_by_Design_Measuring_and_Decomposing_Robot-like_Design_from_Rankings_Across_201_Robots|Robomorphic by Design: Measuring and Decomposing Robot-like Design from Rankings Across 201 Robots]]

![[assets/2612.29766_figure.png|800]]

- **arXiv**: [2612.29766](https://arxiv.org/abs/2612.29766)
- **PDF**: https://arxiv.org/pdf/2612.29766
- **详细分析**: [[20_Research/Papers/机器人/Robomorphic_by_Design_Measuring_and_Decomposing_Robot-like_Design_from_Rankings_Across_201_Robots|Robomorphic by Design: Measuring and Decomposing Robot-like Design from Rankings Across 201 Robots]]
- **作者**: Nathaniel Dennler, Andreea Bobu, Filipa Correia
- **cs 子类**: cs.HC, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Robomorphic by Design: Measuring and Decomposing Robot-like Design from Rankings Across 201 Robots》归入 机器人、具身智能 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot morphology shapes how people perceive, relate to, and interact with robots, yet most systematic research on design-driven perception has focused on human-likeness. This paper presents the first systematic investigation of robot-likeness in robot design. We conducted an online user study (N=248) in which participants evaluated 201 robots along four perceptual axes (i.e., robot-likeness, human-likeness, animal-likeness, and machine-likeness), and computed rank-based scores for each robot on each axis to establish a measure of robot-likeness alongside the other three. We show that these rank-derived scores are valid and reliable, and that robot-likeness is a distinct construct from human-, animal-, and machine-likeness. It is the strongest predictor of perceived competence and is positively associated with likeability. We further link robot-likeness to concrete design features, such as hard or plastic exteriors and articulated bodies, and release these results as the RObot-like MOrphology (ROMO) dataset, a public resource to further study robot-likeness. This work aims to define and measure robot-likeness as a new dimension of robot morphology. The ROMO dataset, code, and an interactive data explorer are available at https://ndennler.github.io/ROMO-Dataset/

</details>

---

### [[20_Research/Papers/具身智能/EpiGate_Epistemic_Signal_Gating_via_Mutual_Cross-Reasoning_Graphs_for_Noisy_Embodied_Audio-Visual_Question_Answering|EpiGate: Epistemic Signal Gating via Mutual Cross-Reasoning Graphs for Noisy Embodied Audio-Visual Question Answering]]

![[assets/2612.29480_figure.png|800]]

- **arXiv**: [2612.29480](https://arxiv.org/abs/2612.29480)
- **PDF**: https://arxiv.org/pdf/2612.29480
- **详细分析**: [[20_Research/Papers/具身智能/EpiGate_Epistemic_Signal_Gating_via_Mutual_Cross-Reasoning_Graphs_for_Noisy_Embodied_Audio-Visual_Question_Answering|EpiGate: Epistemic Signal Gating via Mutual Cross-Reasoning Graphs for Noisy Embodied Audio-Visual Question Answering]]
- **作者**: Xiangyu Kong, Yajing Zhou
- **cs 子类**: cs.HC
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.3（加权：具身智能 1.2，大模型 0.1）
- **关联关键词**: Multimodal, EmbodiedAI

#### 研究背景与动机

《EpiGate: Epistemic Signal Gating via Mutual Cross-Reasoning Graphs for Noisy Embodied Audio-Visual Question Answering》归入 具身智能、大模型 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AVQA, SAVVY-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied Audio-Visual Question Answering (AVQA) requires agentic systems to integrate spatial audio and visual perception for target localization. While state-of-the-art reasoning pipeline like SAVVY enables multimodal large language models (MLLMs) achieve high accuracy under pristine conditions, real-world environmental noise and sensory interference cause severe performance drops-with directional localization accuracy greatly. To achieve robust spatial reasoning against such interference, we draw inspiration from human sensory processing: humans resolve environmental ambiguity by cross-referencing uncertain cues against a coarse internal mental map and performing epistemic verification to filter out corrupted inputs. Translating this cognitive scheme into a computational framework, we present EpiGate, an embodied reasoning framework powered by Mutual Cross-Reasoning (MCR) Graphs. EpiGate first constructs a rough spatial topology graph to anchor multimodal observations, then executes a reciprocal verification loop A&lt;-&gt;B between visual observations and acoustic cues to perform epistemic signal gating. This mutual reasoning mechanism dynamically evaluates signal reliability, resolves cross-modal conflicts, and acts as an explicit decision frontier to separate in-view from out-of-view targets. Extensive experiments demonstrate that EpiGate effectively restores spatial reasoning capabilities under severe noise, boosting directional accuracy via nearly recovering performance level on clean data.

</details>

---
