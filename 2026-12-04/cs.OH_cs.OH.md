# cs.OH | cs.OH | 2026-12-04

#arxiv #ComputerScience

**论文数**: 1

### [[20_Research/Papers/具身智能/Delay-Robust_Tracking_Control_of_Quadruped_Robots_via_Adaptive_Error_Bounds|Delay-Robust Tracking Control of Quadruped Robots via Adaptive Error Bounds]]

![[assets/2612.04944_first_page.png|800]]

- **arXiv**: [2612.04944](https://arxiv.org/abs/2612.04944)
- **PDF**: https://arxiv.org/pdf/2612.04944
- **详细分析**: [[20_Research/Papers/具身智能/Delay-Robust_Tracking_Control_of_Quadruped_Robots_via_Adaptive_Error_Bounds|Delay-Robust Tracking Control of Quadruped Robots via Adaptive Error Bounds]]
- **作者**: Gerardo Flores
- **cs 子类**: 
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.5（加权：具身智能 1.5，机器人 1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Delay-Robust Tracking Control of Quadruped Robots via Adaptive Error Bounds》归入 具身智能、机器人 方向。该论文围绕 cs.OH 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Commercial quadruped robots such as the Unitree Go2 provide a body-velocity interface that simplifies trajectory tracking but leaves the underlying locomotion dynamics largely unknown. To address gait-induced delays, input limitations, and disturbances, we develop a barrier Lyapunov function (BLF) controller combined with an extended high-gain observer for disturbance estimation. The key idea is to adapt the tracking error bound rather than allow the barrier gain to grow excessively. We establish prescribed-bound tracking in the delay-free case and show that adapting the bound keeps the feedback gain bounded, yielding an explicit delay margin. Simulations in MuJoCo with a learned locomotion policy reveal how gait-induced delays limit the observer bandwidth, while a robot emulator reproducing the measured locomotion response and communication latency demonstrates the limitations of fixed-bound BLF control. Experiments on a Unitree Go2 PRO commanded over WebRTC demonstrate centimeter-level tracking accuracy at speeds up to 0.9 m/s. Under command pulses and physical disturbances, the proposed controller exhibits delay robustness comparable to proportional feedback while reducing tracking deviations and avoiding the oscillations observed with conventional fixed-bound BLF control.

</details>

---
