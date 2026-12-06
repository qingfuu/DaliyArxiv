# cs.NI | Networking and Internet Architecture | 2026-12-04

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/强化学习/RISE-DAC_RSSI-Informed_Diffusion_Actor-Critic_for_Persistent_Multi-UAV_Data_Collection|RISE-DAC: RSSI-Informed Diffusion Actor-Critic for Persistent Multi-UAV Data Collection]]

![[assets/2612.05128_figure.png|800]]

- **arXiv**: [2612.05128](https://arxiv.org/abs/2612.05128)
- **PDF**: https://arxiv.org/pdf/2612.05128
- **详细分析**: [[20_Research/Papers/强化学习/RISE-DAC_RSSI-Informed_Diffusion_Actor-Critic_for_Persistent_Multi-UAV_Data_Collection|RISE-DAC: RSSI-Informed Diffusion Actor-Critic for Persistent Multi-UAV Data Collection]]
- **作者**: Liyuan Zhang, A K M Salman Hosain, Jiang, Xie, Ran Zhang
- **cs 子类**: cs.NI
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习
- **相关性评分**: 1.4（加权：强化学习 0.6，机器人 0.8）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《RISE-DAC: RSSI-Informed Diffusion Actor-Critic for Persistent Multi-UAV Data Collection》归入 机器人、强化学习 方向。该论文围绕 Networking and Internet Architecture 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Unmanned aerial vehicle (UAV)-enabled data collection provides a flexible solution for retrieving data from geographically distributed remote sensors. However, persistent multi-UAV trajectory planning becomes challenging with imperfect spatial information of sensors and stochastically evolving data demands. To address this challenge, we propose RISE-DAC, a received signal strength indicator (RSSI)-informed diffusion actor--critic framework, for coordinated continuous UAV control. The objective is to minimize the expected time-averaged maximum sensor backlog. Specifically, UAV-collected RSSI measurements are used to construct probabilistic sensor-location belief maps, from which credible regions are derived to establish conservative data collection conditions for simulation-based policy training. A conditional diffusion actor is trained with twin critics to learn coordinated continuous UAV movements through denoising regularization and action-value guidance. Simulation results across eight different sensor distributions demonstrate that RISE-DAC achieves more stable learning and reduces average maximum sensor backlog by $49.5\%$ compared with the soft actor--critic benchmark. It also exhibits substantially smaller performance degradation under sensor-location uncertainty.

</details>

---
