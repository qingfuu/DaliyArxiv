# cs.DC | Distributed, Parallel, and Cluster Computing | 2026-12-03

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/具身智能/Feed_the_Hungriest_Robot_First,_but_Not_All_at_Once_De-synchronising_Uploads_for_Robot_Fleets_Sharing_Wi-Fi_and_an_Edge_GPU|Feed the Hungriest Robot First, but Not All at Once: De-synchronising Uploads for Robot Fleets Sharing Wi-Fi and an Edge GPU]]

![[assets/2612.03963_figure.png|800]]

- **arXiv**: [2612.03963](https://arxiv.org/abs/2612.03963)
- **PDF**: https://arxiv.org/pdf/2612.03963
- **详细分析**: [[20_Research/Papers/具身智能/Feed_the_Hungriest_Robot_First,_but_Not_All_at_Once_De-synchronising_Uploads_for_Robot_Fleets_Sharing_Wi-Fi_and_an_Edge_GPU|Feed the Hungriest Robot First, but Not All at Once: De-synchronising Uploads for Robot Fleets Sharing Wi-Fi and an Edge GPU]]
- **作者**: Yichiet Aun, Fan Li, Shengbang Zhou, Soung-Yue Liew
- **cs 子类**: cs.DC, cs.NI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, Systems

#### 研究背景与动机

《Feed the Hungriest Robot First, but Not All at Once: De-synchronising Uploads for Robot Fleets Sharing Wi-Fi and an Edge GPU》归入 机器人、具身智能 方向。该论文围绕 Distributed, Parallel, and Cluster Computing 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot fleets that share an edge GPU must coordinate observation uploads with batched inference and buffered action execution. GPU batching can align the depletion times of robot action buffers, causing the next observations to be uploaded together. On a shared Wi-Fi channel, these bursts create correlated transfer delays that a fixed per-robot network model does not capture. We investigate this interaction in an event-driven 802.11ax and TCP simulation parameterised by published L40S inference latencies and the observation payloads of open VLA serving software. With uncompressed observations, a just-in-time scheduler that assumes a fixed transfer delay has 57-98% of its upload intervals overlapping another robot's and a p99 upload delay of about 57 ms for eight GR00T robots, while the channel is busy only 21% of the time. Its starvation for eight GR00T robots is 28.8%, against 0.0% for the same scheduler on an ideal network; it remains 19.8% when the fixed estimate is replaced by the measured isolated transfer time, and 14.7% when TCP restart after idle is disabled. We develop a channel-aware scheduler that combines slack-based robot selection, staggered observation uploads and model-dependent batch sizing. Over held-out seeds, it limits upload overlap to 0-13%, records no starvation for eight GR00T robots, and delivers the chunk for 90% of control steps within 133 ms of observation capture, against 0% for earliest-deadline-first and Lookahead scheduling with one upload per chunk. A comparison on an ideal network separates the gains due to channel-aware upload timing from those due to GPU-side scheduling, and the results identify configurations in which payload size or GPU capacity limits the benefit.

</details>

---
