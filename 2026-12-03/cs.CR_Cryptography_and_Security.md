# cs.CR | Cryptography and Security | 2026-12-03

#arxiv #ComputerScience

**论文数**: 2

### [[20_Research/Papers/具身智能/Behavioral_Hijacking_of_World_Models|Behavioral Hijacking of World Models]]

![[assets/2612.04135_first_page.png|800]]

- **arXiv**: [2612.04135](https://arxiv.org/abs/2612.04135)
- **PDF**: https://arxiv.org/pdf/2612.04135
- **详细分析**: [[20_Research/Papers/具身智能/Behavioral_Hijacking_of_World_Models|Behavioral Hijacking of World Models]]
- **作者**: Shaoyang Zhang, Haoran Dai, Zhixin Liu, Boming Zhang, Binghui Wang, Nuno Vasconcelos, Haozheng Luo, Xingyi Yang, Yijiang Li
- **cs 子类**: cs.CR, cs.CV, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 具身智能, 机器人, 强化学习
- **相关性评分**: 1.82（加权：具身智能 0.3，强化学习 0.16，世界模型 1.16，机器人 0.2）
- **关联关键词**: Robotics, WorldModel, ComputerVision

#### 研究背景与动机

《Behavioral Hijacking of World Models》归入 世界模型、具身智能、机器人 方向。该论文围绕 Cryptography and Security 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Cryptography and Security 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：BHBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Video-generative world models have demonstrated remarkable capabilities in synthesizing realistic and physically plausible videos. Yet they can generate visually coherent futures that deviate from the conditioning instructions or control actions. We study targeted behavioral hijacking, in which an attacker exploits this vulnerability by altering only the initial observation with an imperceptible perturbation to induce an attacker-specified behavior, while the model weights and the original instruction or action sequence remain unchanged. We propose SPiCA (Semantic-Pixel Cascaded Attack), a two-stage framework that aligns semantic responses and denoiser predictions with the target behavior, followed by adversarial input synthesis. We also introduce BHBench, a benchmark of 78 paired source-target behaviors spanning language-conditioned robotic manipulation and action-conditioned gaming. SPiCA achieves targeted success rates of 76.9% on ViDAR and 89.7% on ForgeWM, and 71.8% on ViDAR when generated videos are executed in simulation through a frozen inverse-dynamics model. On ViDAR, it exceeds the strongest baseline, VPH, by 41.0 percentage points while reducing input mean squared error by 99.4%, despite imposing no norm constraint. The attacks transfer weakly to a further-trained derivative model, and input resizing suppresses them, although resizing-aware optimization partially restores their attack effectiveness. These results identify the initial observation as a security-critical interface of world models, even when model weights and task conditions are protected.

</details>

---

### [[20_Research/Papers/具身智能/You_Better_Be_Sure_Evaluating_Corrective_Input_Text_on_Driving-Based_VLA_Models|You Better Be Sure: Evaluating Corrective Input Text on Driving-Based VLA Models]]

![[assets/2612.02825_figure.png|800]]

- **arXiv**: [2612.02825](https://arxiv.org/abs/2612.02825)
- **PDF**: https://arxiv.org/pdf/2612.02825
- **详细分析**: [[20_Research/Papers/具身智能/You_Better_Be_Sure_Evaluating_Corrective_Input_Text_on_Driving-Based_VLA_Models|You Better Be Sure: Evaluating Corrective Input Text on Driving-Based VLA Models]]
- **作者**: Christopher Salas, Alkim Domeke, Arpan Bansal, Cigdem Kokenoz, Bing Li, Mert D. Pesé, Long Cheng
- **cs 子类**: cs.CR
- **归属领域**: 具身智能
- **相关领域**: 具身智能
- **相关性评分**: 1.5（加权：具身智能 1.5）
- **关联关键词**: Multimodal, EmbodiedAI

#### 研究背景与动机

《You Better Be Sure: Evaluating Corrective Input Text on Driving-Based VLA Models》归入 具身智能 方向。该论文围绕 Cryptography and Security 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AutoVLA, Driving-VLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Driving Vision-Language-Action (VLA) models predict trajectories or actions from visuals and navigation instructions. However, users may state wrong commands and correct them. We study whether driving VLAs discard superseded commands or exhibit residual trajectory shifts toward withdrawn maneuvers. Using fixed-observation open-loop protocols, we evaluate Alpamayo1.5, Alpamayo2, AutoVLA, and LMDrive on 200 turn-approaching scenes across 23 navigation-text conditions covering directional repairs, timing and distance corrections, and wording controls. First, explicit corrections fail to eliminate motion toward withdrawn turns: predicted motion toward withdrawn directions rises above clean-instruction baselines across Alpamayo1.5, Alpamayo2, and AutoVLA, and significantly exceeds no-text controls in Alpamayo1.5 and AutoVLA. Second, corrective wording frequently erases the benefit of language guidance altogether. Third, low perturbation sensitivity can mask weak instruction following rather than genuine repair resolution. These findings motivate accounting for speech self-repair when designing and testing language-guided driving systems so withdrawn commands no longer influence planned maneuvers.

</details>

---
