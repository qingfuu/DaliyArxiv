# cs.OH | cs.OH | 2026-12-17

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/强化学习/Privacy-Preserving_Multi-Agent_Reinforcement_Learning_for_Fair_Peer-to-Peer_Energy_Trading_in_Community_Microgrids|Privacy-Preserving Multi-Agent Reinforcement Learning for Fair Peer-to-Peer Energy Trading in Community Microgrids]]

![[assets/2612.25925_first_page.png|800]]

- **arXiv**: [2612.25925](https://arxiv.org/abs/2612.25925)
- **PDF**: https://arxiv.org/pdf/2612.25925
- **详细分析**: [[20_Research/Papers/强化学习/Privacy-Preserving_Multi-Agent_Reinforcement_Learning_for_Fair_Peer-to-Peer_Energy_Trading_in_Community_Microgrids|Privacy-Preserving Multi-Agent Reinforcement Learning for Fair Peer-to-Peer Energy Trading in Community Microgrids]]
- **作者**: Moslem Uddin, Huadong Mo, Daoyi Dong
- **cs 子类**: 
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.1（加权：大模型 0.5，强化学习 0.6）
- **关联关键词**: Agent, RL, Security

#### 研究背景与动机

《Privacy-Preserving Multi-Agent Reinforcement Learning for Fair Peer-to-Peer Energy Trading in Community Microgrids》归入 强化学习、大模型 方向。该论文围绕 cs.OH 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The objective of this study is to train peer-to-peer (P2P) trading agents for a community microgrid with a formal privacy guarantee for household data and a fairness term in the reward. The proposed method, DPF-MAPPO, pretrains a shared multi-agent policy on public household data. It then fine-tunes the policy on the participants' data with clipped, noised and securely aggregated updates, a Kolm--Pollak fairness reward and a KL anchor to the pretrained policy. A Rényi accountant gives an $(\varepsilon,δ)$ guarantee for each household-day, and a proof shows that a reward based on Jain's index pays above-average savers to save less. Tests used Ausgrid household data, 2026--27 New South Wales tariffs and two IEEE European low-voltage feeders. For 20 participants over a test year, DPF-MAPPO at $\varepsilon=4$ cut bills by $16.1\pm1.0\%$, against $12.4\%$ for multi-agent proximal policy optimisation and $14.8\%$ for its independent variant ($p\le0.02$). No household paid more than without trading. Utility was unchanged for $\varepsilon$ from 1 to 8, and a membership-inference attack stayed at chance level. Savings rose to $20.5\%$ at 100 participants without voltage violations. Public pretraining carried most of the benefit, and private fine-tuning kept it at no measurable cost.

</details>

---
