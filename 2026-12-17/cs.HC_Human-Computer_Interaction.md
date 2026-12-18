# cs.HC | Human-Computer Interaction | 2026-12-17

#arxiv #ComputerScience

**论文数**: 2

### [[20_Research/Papers/大模型/DecOne_Fine-Tuning_a_Small_Multimodal_Decision_Model_for_Legal-Action_Robot_Choices_and_Calibrated_Escalation|DecOne: Fine-Tuning a Small Multimodal Decision Model for Legal-Action Robot Choices and Calibrated Escalation]]

![[assets/2612.26237_figure.png|800]]

- **arXiv**: [2612.26237](https://arxiv.org/abs/2612.26237)
- **PDF**: https://arxiv.org/pdf/2612.26237
- **详细分析**: [[20_Research/Papers/大模型/DecOne_Fine-Tuning_a_Small_Multimodal_Decision_Model_for_Legal-Action_Robot_Choices_and_Calibrated_Escalation|DecOne: Fine-Tuning a Small Multimodal Decision Model for Legal-Action Robot Choices and Calibrated Escalation]]
- **作者**: Ashish Bhardwaj, Mithun Mukherjee, Pranav M. Pawar
- **cs 子类**: cs.HC
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型
- **相关性评分**: 1.2（加权：大模型 0.4，机器人 0.8）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《DecOne: Fine-Tuning a Small Multimodal Decision Model for Legal-Action Robot Choices and Calibrated Escalation》归入 机器人、大模型 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, SmolVLA, TinyVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot's tactical layer repeatedly faces the same small question: given one camera frame, a short state summary, and a closed set of legal actions, which action should run next, and should it run at all? Existing small multimodal decision models answer typed questions about a picture, but none scores a caller-supplied legal action set and turns that score into an execute-or-refuse decision checked against what actually happened when the action ran. We present decone, a rank-8 LoRA adapter and trainable candidate scorer on top of the frozen 0.8B dohnuts model, which wraps a frozen qwen backbone. In two forward passes, decone answers four questions about one legal set: which action to take, the probability it succeeds, the probability it is unsafe, and whether to execute, ask a larger model, ask a human, or abort. Temperatures and policy thresholds are fit once on a calibration split disjoint from evaluation data. Labels come from 8{,}319 keyframes drawn from proprioception alone across all 1,693 LIBERO episodes, split by episode. On 1{,}364 held-out test events, scored once, decone reaches action accuracy 0.852 (zero-shot base 0.015, majority 0.308), escalate accuracy 0.912 (always-act 0.831), and $p_{\mathrm{success}}$ accuracy 0.946 (always-true 0.880). Per-head temperature scaling cuts expected calibration error on these heads from 0.061--0.077 to about 0.021. Under a fixed cost table, mean decision regret falls from 1.461 (zero-shot) to 0.407. The unsafe head has no positive label in this LIBERO release, so its accuracy of 1.000 is an artifact of a one-class label set, not evidence of danger detection. Code: https://github.com/ashish-fg/DecOne

</details>

---

### [[20_Research/Papers/机器人/Correct_Me_(Not)_Effect_of_Robot_Motion_Predictability_on_Human_Corrections|Correct Me (Not): Effect of Robot Motion Predictability on Human Corrections]]

![[assets/2612.26165_figure.png|800]]

- **arXiv**: [2612.26165](https://arxiv.org/abs/2612.26165)
- **PDF**: https://arxiv.org/pdf/2612.26165
- **详细分析**: [[20_Research/Papers/机器人/Correct_Me_(Not)_Effect_of_Robot_Motion_Predictability_on_Human_Corrections|Correct Me (Not): Effect of Robot Motion Predictability on Human Corrections]]
- **作者**: Yijun Zhou, Kim Baraka
- **cs 子类**: cs.HC, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Correct Me (Not): Effect of Robot Motion Predictability on Human Corrections》归入 机器人、具身智能 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：HIRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In Human-Interactive Robot Learning (HIRL), a person supervises a robot and provides feedback it uses to improve. Learning from Correction (LfC) is one such setting, where a common modelling choice treats corrections as feedback on task state and task error. People correct a robot while watching it move, yet how it moves is left unmodeled: if motion affects how a person corrects it, the robot partly determines the supervision it learns from. We study how motion predictability affects corrections, while holding task and goal constant. In a within-subjects user study (N = 32), participants supervise 16 trials across two pick-and-place tasks under high-predictability (HP) and low-predictability (LP) motion, with all trajectories reaching the goal. We find that LP motion leads to more frequent and earlier corrections in both tasks. A thematic analysis of 206 free-text reasons shows that corrections under LP target the robot's motion itself, whereas those under HP reflect positional adjustment or user preference. We find no detectable difference in correction magnitude or duration across conditions, although corrections under LP begin at a larger task error. Motion predictability therefore changes what a correction means, even when the corrective input appears similar: the robot participates in the loop that produces its own supervision. Predictability is only one motion property, and correction one form of feedback. The same loop opens a broader opportunity for interactive learning systems where humans provide supervision.

</details>

---
