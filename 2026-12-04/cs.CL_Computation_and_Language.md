# cs.CL | Computation and Language | 2026-12-04

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/具身智能/PAT_A_Local_Physical_Agent_That_Teaches_Its_Own_VLA|PAT: A Local Physical Agent That Teaches Its Own VLA]]

![[assets/2612.04896_figure.png|800]]

- **arXiv**: [2612.04896](https://arxiv.org/abs/2612.04896)
- **PDF**: https://arxiv.org/pdf/2612.04896
- **详细分析**: [[20_Research/Papers/具身智能/PAT_A_Local_Physical_Agent_That_Teaches_Its_Own_VLA|PAT: A Local Physical Agent That Teaches Its Own VLA]]
- **作者**: Juyi Lin, Siyuan Ma, Yu Qi, Jingwu Luo, Xiaomeng Yang, Chence Yang, Sen Fang, Geng Yuan, Yanzhi Wang
- **cs 子类**: cs.CL, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.85（加权：具身智能 1.8，大模型 0.75，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《PAT: A Local Physical Agent That Teaches Its Own VLA》归入 具身智能、大模型、机器人 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, X-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models follow language commands across many scenes, yet struggle with vague or knowledge-intensive instructions, multi-step tasks and recovery. A vision-language orchestrator that hands a VLA one subgoal at a time can follow such instructions, but the VLA is trained without it, and naively fine-tuning the VLA often lowers overall system success. We present PAT, a local physical agent that trains its VLA inside this hierarchy. Specifically, executor self-bootstrapping teaches the VLA to carry out the orchestrator's subgoals, and orchestrator distillation trains a local vision-language model to serve as the orchestrator so that the agent needs no cloud API. Across eight benchmarks in three simulators, PAT significantly outperforms the VLA alone by up to 21.5 pp. With the same distilled orchestrator, self-bootstrapping significantly lifts the agent over its frozen VLA by 8.0-13.1 pp on newly generated tasks, and by 7.8 pp without simulator success signals. A hierarchical agent can thus improve its VLA from its own successes without new expert demonstrations. Webiste: https://lukelin-web.github.io/pat-website/

</details>

---
