# cs.HC | Human-Computer Interaction | 2026-12-09

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/大模型/Sync_or_Sink_Conversational_Pace_Matching_for_Human-Robot_Collaboration|Sync or Sink: Conversational Pace Matching for Human-Robot Collaboration]]

![[assets/2612.12466_figure.png|800]]

- **arXiv**: [2612.12466](https://arxiv.org/abs/2612.12466)
- **PDF**: https://arxiv.org/pdf/2612.12466
- **详细分析**: [[20_Research/Papers/大模型/Sync_or_Sink_Conversational_Pace_Matching_for_Human-Robot_Collaboration|Sync or Sink: Conversational Pace Matching for Human-Robot Collaboration]]
- **作者**: Yifan Yin, Binze Li, Shiye Cao, Katherine Guerrerio, Seokhyun Baek, Tianmin Shu, Chien-Ming Huang
- **cs 子类**: cs.HC, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: LLM, Robotics, RL

#### 研究背景与动机

《Sync or Sink: Conversational Pace Matching for Human-Robot Collaboration》归入 机器人、具身智能、大模型 方向。该论文围绕 Human-Computer Interaction 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Conversations are intrinsically dynamic: emotions, topics, task needs, and interpersonal relationships continuously change as an interaction unfolds. These changes create shifting communication demands, requiring people to continually adjust how they exchange information. Humans are known to be inherently good at managing conversation. To better understand how people adapt to changing conversational dynamics, we analyze two corpora of collaborative dialogue and characterize conversational pace along three measurable dimensions: speech rate, utterance length, and lexical density. We find that conversational pace varies substantially within conversations and that conversational partners adjust their paces to match each other over the course of the conversation. Inspired by this, we developed an adaptive conversational pace matching policy for an LLM-powered social robot, enabling it to continuously adjust its conversational pace to its partner. We then evaluate the robot in a human-robot teaming task. Our results show that pace matching made the robot's pace better suited to the moment, reduced how often participants interrupted it, and led them to perceive it as a better teammate. We discuss our findings and their implications for designing socially aware adaptive conversational robots.

</details>

---
