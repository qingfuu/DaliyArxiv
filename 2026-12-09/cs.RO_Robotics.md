# cs.RO | Robotics | 2026-12-09

#arxiv #ComputerScience

**论文数**: 42

### [[20_Research/Papers/具身智能/VLA-HIL_Hardware-Aware_Closed-Loop_Evaluation_of_VLA_Policies_on_Embedded_Platforms|VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms]]

![[assets/2612.13613_figure.png|800]]

- **arXiv**: [2612.13613](https://arxiv.org/abs/2612.13613)
- **PDF**: https://arxiv.org/pdf/2612.13613
- **详细分析**: [[20_Research/Papers/具身智能/VLA-HIL_Hardware-Aware_Closed-Loop_Evaluation_of_VLA_Policies_on_Embedded_Platforms|VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms]]
- **作者**: Chen Wu, Amirhossein Nourian, Yubai Wei, Hashem Haghbayan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 2.4，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：EfficientVLA, OpenVLA, SafeVLA, SmolVLA, TinyVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models provide a unified interface for translating visual observations and natural-language instructions into robot manipulation. However, deploying VLA models on resource-constrained embedded platforms introduces computational and timing constraints that can affect closed-loop task performance. Evaluating inference efficiency alone is therefore insufficient to characterize their behavior during robotic execution. We propose VLA-HIL, a closed-loop Hardware-in-the-Loop (HIL) framework that integrates physical embedded computing hardware with physics-based robotic simulation. The framework enables joint evaluation of inference latency, energy consumption, task success, motion smoothness, and collision occurrence under realistic hardware constraints. We implement VLA-HIL using NVIDIA Isaac Sim and evaluate SmolVLA on grasping and pushing tasks with an NVIDIA Jetson Orin NX, including different CPU-GPU frequency configurations and a high-performance hardware baseline. Experimental results demonstrate the importance of jointly evaluating computational efficiency, hardware constraints, and robotic task outcomes when deploying VLA policies on embedded platforms. The source code is available at https://anonymous.4open.science/r/VLA_HIL-4886/

</details>

---

### [[20_Research/Papers/具身智能/FlashRUA_Fast_and_Safe_Robot-Use_Agents_via_Action--Stop_Decoupling|FlashRUA: Fast and Safe Robot-Use Agents via Action--Stop Decoupling]]

![[assets/2612.13580_figure.jpg|800]]

- **arXiv**: [2612.13580](https://arxiv.org/abs/2612.13580)
- **PDF**: https://arxiv.org/pdf/2612.13580
- **详细分析**: [[20_Research/Papers/具身智能/FlashRUA_Fast_and_Safe_Robot-Use_Agents_via_Action--Stop_Decoupling|FlashRUA: Fast and Safe Robot-Use Agents via Action--Stop Decoupling]]
- **作者**: Lin Yao
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.4（加权：具身智能 0.9，大模型 0.4，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《FlashRUA: Fast and Safe Robot-Use Agents via Action--Stop Decoupling》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：RoboHarness-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot-Use Agents (RUAs) enable coding Large Language Models (LLMs) to control robots without end-to-end Vision-Language-Action (VLA) or World-Action Model (WAM) training, yet face a horizon-latency dilemma: generating fresh control code at every short step is prohibitively slow, whereas packing many steps into one script risks blind overruns when execution deviates midway. We introduce FlashRUA, a three-role asynchronous Function-Call architecture that decouples motion execution from visual stopping. While the robot glides along a minimal 3-10 line micro-action, a fast binary Quick Spotter monitors the live RGB stream solely to issue a 1-token stop() interruption. Externalizing termination keeps micro-actions compact and reusable: the Slow Planner selects existing primitives from a dynamically grown harness toolset, invoking code generation with Abstract Syntax Tree (AST) Parameter Lifting only when no candidate matches. On all 10 libero_spatial tasks under strictly non-privileged RGB and proprioception using the retained three-primitive library built from an empty vocabulary, FlashRUA with a local RoboBrain2.0-7B Spotter achieves 60.0% (6/10) success (3.0x Step-Wise RUA) at 3.15x lower wall time (427.0 s vs. 1343.6 s) and zero logged monitor errors.

</details>

---

### [[20_Research/Papers/机器人/Is_the_Source_Code_There,_and_Does_It_Run_Availability_and_Reproducibility_in_Robotics|Is the Source Code There, and Does It Run? Availability and Reproducibility in Robotics]]

![[assets/2612.13548_first_page.png|800]]

- **arXiv**: [2612.13548](https://arxiv.org/abs/2612.13548)
- **PDF**: https://arxiv.org/pdf/2612.13548
- **详细分析**: [[20_Research/Papers/机器人/Is_the_Source_Code_There,_and_Does_It_Run_Availability_and_Reproducibility_in_Robotics|Is the Source Code There, and Does It Run? Availability and Reproducibility in Robotics]]
- **作者**: Enric Cervera
- **cs 子类**: cs.RO, cs.SE
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics

#### 研究背景与动机

《Is the Source Code There, and Does It Run? Availability and Reproducibility in Robotics》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotics papers increasingly say that their source code is available, but how many actually point to it, what that code needs in order to run, and whether it still runs, have not been measured at the scale of a whole field. We screened the IEEE Xplore records of all 44,478 papers published in the two flagship robotics conferences, ICRA and IROS, and three IEEE journals, RA-L, T-RO and the Robotics &amp; Automation Magazine, from 2015 to 2026. A keyword pipeline with hand review of every borderline case found 3,471 papers (7.8%) whose abstract says code is, or will be, available. The share grew from about 1% in 2015 to about 20% of ICRA and IROS papers in 2025, while the journals stayed far lower. Looking for each repository in the abstract, on the project website, in the paper's PDF or its arXiv version, and by searching GitHub, we found a link for 92% of the 2,993 papers that say their code is available now, 84% from the authors themselves. We cloned the repositories and inspected them: about one in ten gives Docker instructions, 14-32% require ROS depending on the venue, and ROS 2 reaches half of the ROS repositories only in 2025. Of the code promised for the future, 22% of the repositories that exist still hold no code. Finally, we rebuilt the code of 395 papers without deep-learning training in Docker and ran a headless demo: 188 (48%) ran with the expected output and 154 (39%) built but could be verified only in part, and almost nine in ten of those that built needed at least one fix. All data, scripts, copies of the repositories and replication logs are public.

</details>

---

### [[20_Research/Papers/具身智能/CoEvoDAgger_A_Self-Improving_Agentic_DAgger_Framework_for_Robot_Manipulation|CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation]]

![[assets/2612.13474_figure.png|800]]

- **arXiv**: [2612.13474](https://arxiv.org/abs/2612.13474)
- **PDF**: https://arxiv.org/pdf/2612.13474
- **详细分析**: [[20_Research/Papers/具身智能/CoEvoDAgger_A_Self-Improving_Agentic_DAgger_Framework_for_Robot_Manipulation|CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation]]
- **作者**: Hangtian Hu, Zhekai Wang, Hongcheng Wang, Yan Shen, Shutian Zheng, Jiafeng Xu, Xiaoqi Li, Nuowei Han, Shui Jie, Ruihai Wu, Hao Dong
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.7（加权：具身智能 1.8，机器人 0.9）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Pretrained vision-language-action (VLA) policies often fail to recover once compounding errors push them into out-of-distribution states. DAgger addresses this distribution shift through expert interventions, but online human takeover is hard to scale. Replacing humans with agentic teachers in simulation raises two challenges. Unlike a human expert, an imperfect teacher makes mistakes during recovery and struggles to adapt across failures with static knowledge. Meanwhile, when the teacher takes over the rest of the episode, its programmatic trajectories diverge from the student's pretrained distribution, and fine-tuning on them degrades prior skills. We introduce CoEvoDAgger, an agentic DAgger framework that addresses both challenges in a single loop, co-evolving the teacher and a standalone student without online human supervision. Because recovery involves trial and error, CoEvoDAgger builds a reversible exploration tree where the teacher tries repairs, fails, and backtracks. Contrasting successful and failed branches from the same simulator snapshot turns these errors into reusable skills and code. To minimize intervention and distribution mismatch, the same tree alternates takeover with reversible handback, returning control to the student once a local failure is fixed and stepping in again only at new failures. Successfully recovered trajectories then update the student through agentic, retention-aware fine-tuning. On RoboCasa365, continual teacher evolution achieves higher correction success on transfer tasks at lower API cost than a static teacher, and the standalone pi0.5 student improves out-of-distribution success on eight target tasks while preserving retention-task performance. In real-world drawer and bowl-stacking tasks trained through digital twins, the CoEvoDAgger policy improves end-to-end drawer success and grasp success over a co-trained policy without DAgger.

</details>

---

### [[20_Research/Papers/机器人/Lifelong_Geometric_Optimization_of_Roadmap_Networks_Accounting_for_Multi-Robot_Motion_Interference_and_Varying_OD_Demand|Lifelong Geometric Optimization of Roadmap Networks Accounting for Multi-Robot Motion Interference and Varying OD Demand]]

![[assets/2612.13398_figure.png|800]]

- **arXiv**: [2612.13398](https://arxiv.org/abs/2612.13398)
- **PDF**: https://arxiv.org/pdf/2612.13398
- **详细分析**: [[20_Research/Papers/机器人/Lifelong_Geometric_Optimization_of_Roadmap_Networks_Accounting_for_Multi-Robot_Motion_Interference_and_Varying_OD_Demand|Lifelong Geometric Optimization of Roadmap Networks Accounting for Multi-Robot Motion Interference and Varying OD Demand]]
- **作者**: Zhe Liu, Bo Cao, Hesheng Wang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《Lifelong Geometric Optimization of Roadmap Networks Accounting for Multi-Robot Motion Interference and Varying OD Demand》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MARL, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-robot systems are widely deployed across real-world automation applications, where efficient fleet coordination relies on predefined graph-structured roadmap networks. However, existing roadmap design methods largely depend on expert heuristics or graph-theoretic connectivity, with limited consideration of inter-robot motion interactions that induce congestion and constrain planning performance. Moreover, in lifelong fleet operation, neglecting spatiotemporally varying origin--destination (OD) demand misaligns static road capacity with shifting traffic flows, intensifying bottlenecks in busy regions. To address these challenges, we formulate a geometric optimization framework that models potential motion conflicts over motion primitives via an interference graph and embeds OD demand to prioritize high-load corridors. Under strict topology and kinematic constraints, we develop two complementary solvers that refine route geometry iteratively, targeting computational efficiency and solution quality, respectively. Industrial warehouse deployments confirm substantial reductions in motion conflicts and significant gains in system throughput.

</details>

---

### [[20_Research/Papers/具身智能/Beyond_the_Executed_Prefix_Risk-Aware_Full-Chunk_Optimization_for_Robotic_Manipulation|Beyond the Executed Prefix: Risk-Aware Full-Chunk Optimization for Robotic Manipulation]]

![[assets/2612.13380_figure.png|800]]

- **arXiv**: [2612.13380](https://arxiv.org/abs/2612.13380)
- **PDF**: https://arxiv.org/pdf/2612.13380
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_the_Executed_Prefix_Risk-Aware_Full-Chunk_Optimization_for_Robotic_Manipulation|Beyond the Executed Prefix: Risk-Aware Full-Chunk Optimization for Robotic Manipulation]]
- **作者**: Junjie Ding, Zeyi Liu, Songqiao Hu, Wei Xiao, Rui Wu, Xiao He
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.2，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Beyond the Executed Prefix: Risk-Aware Full-Chunk Optimization for Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ABNet, BarrierNet, CheckVLA, SafeLIBERO。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

For robots manipulating near obstacles, a correction that satisfies safety constraints may obstruct later task motion. Many learned policies output action chunks, but only a short prefix is executed before the next query replaces the suffix. We present Chunk-wide Risk-aware Intervention via Suffix Preview (CRISP), which uses the suffix to guide current safety decisions. Controller-conditioned motion predictions over the complete remaining chunk are aligned with obstacle forecasts to jointly optimize the chunk against predicted risk. A control barrier function (CBF) safety filter processes the first corrected command, leaving the policy unchanged. With frozen FastWAM in simulation, task completion without robot-obstacle contact reaches 33.8% on static SafeLIBERO and 71.0% on our dynamic set, versus 13.4% and 37.7% without filtering and 19.7% and 51.7% with CBF alone. Prediction analyses show that the policy-generated suffix carries information about later motion. In matched ablations, its content and risk optimization both benefit safe completion. Real-robot demonstrations illustrate how suffix information guides current interventions during successful task completion.

</details>

---

### [[20_Research/Papers/机器人/WholeDex_Hand_Pose_as_an_Interface_for_Whole-Body_Dexterous_Interaction_Generation_from_Human_Videos|WholeDex: Hand Pose as an Interface for Whole-Body Dexterous Interaction Generation from Human Videos]]

![[assets/2612.13359_figure.png|800]]

- **arXiv**: [2612.13359](https://arxiv.org/abs/2612.13359)
- **PDF**: https://arxiv.org/pdf/2612.13359
- **详细分析**: [[20_Research/Papers/机器人/WholeDex_Hand_Pose_as_an_Interface_for_Whole-Body_Dexterous_Interaction_Generation_from_Human_Videos|WholeDex: Hand Pose as an Interface for Whole-Body Dexterous Interaction Generation from Human Videos]]
- **作者**: Hok Wai Tsui, Yinhuai Wang, Ping Tan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《WholeDex: Hand Pose as an Interface for Whole-Body Dexterous Interaction Generation from Human Videos》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Monocular human videos capture diverse whole-body dexterous manipulation behaviors, yet recovering finger articulation and hand-object geometry remains challenging due to occlusion and depth ambiguity, while embodiment differences further complicate interaction retargeting. We present WholeDex, a framework that constructs whole-body dexterous manipulation references from monocular videos without reconstructing object trajectories or human finger articulation. Our key insight is to exploit grasp geometry as a bidirectional interface between robot and object motion. We formalize this relationship as Hand-Pose-as-Interface, where robot hand poses induce object motion, while object configurations and grasp constraints guide whole-body motion adaptation. By composing independently acquired motion and grasp priors in the target robot embodiment, WholeDex preserves demonstrated whole-body coordination while enabling a single demonstration to be reused across compatible objects and grasps for compositional manipulation data generation. Preliminary simulation results on Unitree G1 show that, relative to GRAIL, WholeDex reduces reference penetration by 76.8% and 97.7%, and object-position tracking errors by 96.4% and 35.8%, in single-hand and bimanual manipulation, respectively.

</details>

---

### [[20_Research/Papers/具身智能/Scale2Act_Exploring_Efficient_Embodied_Pretraining_Recipe_with_Egocentric_and_Robot_Experience|Scale2Act: Exploring Efficient Embodied Pretraining Recipe with Egocentric and Robot Experience]]

![[assets/2612.13357_figure.png|800]]

- **arXiv**: [2612.13357](https://arxiv.org/abs/2612.13357)
- **PDF**: https://arxiv.org/pdf/2612.13357
- **详细分析**: [[20_Research/Papers/具身智能/Scale2Act_Exploring_Efficient_Embodied_Pretraining_Recipe_with_Egocentric_and_Robot_Experience|Scale2Act: Exploring Efficient Embodied Pretraining Recipe with Egocentric and Robot Experience]]
- **作者**: Tinghao Wang, Yang Ding, Xiaobao Wei
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《Scale2Act: Exploring Efficient Embodied Pretraining Recipe with Egocentric and Robot Experience》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Egocentric human data offers a scalable source of manipulation experience for robot learning, yet how to integrate human experience with robot demonstrations for scalable embodied pretraining remains insufficiently explored. In Scale2Act, we conduct a series of experiments, collectively termed Scale2Act-Study, to systematically investigate data characteristics, the use of human experience, and pretraining strategies for efficient and scalable embodied learning. Building on these findings, we develop Scale2Act-Forge, a unified data curation pipeline that transforms human and robot experience into high-quality, diverse, and finely annotated datasets. With our pipeline, we transform publicly available egocentric human and robot demonstrations into Scale2Act-Atlas, a family of curated datasets ranging from \red{[A]} to \red{[B]} hours, covering diverse manipulation tasks with temporally aligned event annotations. Following the pretraining recipe established by Scale2Act-Study, we train Scale2Act-$Σ$ on \red{[N]} hours of data from Scale2Act-Atlas, achieving \red{[downstream performance results]} with \red{[data or training efficiency gains]}. We will release our code, model checkpoints, and curated datasets to support future research, hoping that these efforts will guide the efficient and scalable integration of human experience into embodied pretraining.

</details>

---

### [[20_Research/Papers/具身智能/Knowing_Where_It_Matters_Branching_Off_Demonstrations_for_On-Policy_and_Corrective_Preferences_in_VLA_Post-Training|Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training]]

![[assets/2612.13296_figure.png|800]]

- **arXiv**: [2612.13296](https://arxiv.org/abs/2612.13296)
- **PDF**: https://arxiv.org/pdf/2612.13296
- **详细分析**: [[20_Research/Papers/具身智能/Knowing_Where_It_Matters_Branching_Off_Demonstrations_for_On-Policy_and_Corrective_Preferences_in_VLA_Post-Training|Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training]]
- **作者**: Sibo Tian, Chang Liu, Minghui Zheng, Xiao Liang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) policies trained by imitation learning often exhibit brittle behavior at deployment. Failures during task execution can originate from subtle deviations in seemingly reasonable earlier actions, driving the policy beyond the coverage of its training demonstrations and into unfamiliar states. Existing post-training methods typically rely on trajectory-level correction, treating all actions in failed rollouts as negative and potentially penalizing valid actions without distinguishing them from the decisions responsible for failure. We introduce ADAPT (Action-level Demonstration-Anchored Preference Tree), a framework that provides fine-grained action-level preference supervision without human intervention. ADAPT uses a successful demonstration as the trunk of a tree, branching at decision points along the demonstration and at selected states reached when the policy deviates from it. At each branch state, the policy samples alternative actions to form sibling branches. For each sampled action, ADAPT also generates a corrective branch by interpolating the action toward the reference action at the corresponding trunk state, or the nearest demonstration state when the policy has deviated from the trunk. This provides a path back toward the validated demonstration. Each candidate is evaluated using policy rollouts initialized from the same state, with the observed success rate serving as a clear reward for action-level preference comparisons. When no candidate achieves sufficient success, ADAPT constructs a short bridge back to the nearest demonstration state and uses it as a correction signal only if the policy can reliably complete the remaining task from that state. Experiments on benchmarks demonstrate that ADAPT outperforms state-of-the-art post-training baselines, while real-world e-waste disassembly experiments further validate its effectiveness.

</details>

---

### [[20_Research/Papers/大模型/Task-conditioned_Generative_Design_of_Robotic_Hands_with_Simulation_in_the_Loop|Task-conditioned Generative Design of Robotic Hands with Simulation in the Loop]]

![[assets/2612.13247_figure.png|800]]

- **arXiv**: [2612.13247](https://arxiv.org/abs/2612.13247)
- **PDF**: https://arxiv.org/pdf/2612.13247
- **详细分析**: [[20_Research/Papers/大模型/Task-conditioned_Generative_Design_of_Robotic_Hands_with_Simulation_in_the_Loop|Task-conditioned Generative Design of Robotic Hands with Simulation in the Loop]]
- **作者**: Yanyuan Qiao, Valentin Yuryev, Kieran Gilday, Andrew Wilhelm, Yutong Xie, Josie Hughes
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型, 强化学习
- **相关性评分**: 1.8（加权：具身智能 0.3，大模型 0.2，强化学习 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Task-conditioned Generative Design of Robotic Hands with Simulation in the Loop》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Translating a task description into a robotic manipulator design remains challenging, because it requires both extracting the task's physical requirements and mapping them to design choices. Here we investigate how multimodal large language models (MLLMs) can translate task requirements into a hand design, and how pairing this with simulation, which grounds the generative capabilities of the MLLM, can guide the refinement and optimization process. We develop a design method that uses MLLM reasoning to generate varied, task-conditioned hands, which are then refined and optimized using feedback from simulation, where controllers are trained using reinforcement learning. We show that by using not only the reward function from simulation, but also visual and video feedback to provide semantic information about the performance of a manipulator and its controllers, we can identify high-performing manipulators within a few iterations (fewer than five), and that this process is robust to poor starting designs. Our design space and methods also allow the hands to be rapidly fabricated and deployed in the real world. This work demonstrates how generative AI and multimodal interaction feedback can support the structured design and iterative refinement of robotic manipulators.

</details>

---

### [[20_Research/Papers/具身智能/PhysGuide_Steering_Robotic_Actions_through_Active_Physical_Perception|PhysGuide: Steering Robotic Actions through Active Physical Perception]]

![[assets/2612.13239_figure.png|800]]

- **arXiv**: [2612.13239](https://arxiv.org/abs/2612.13239)
- **PDF**: https://arxiv.org/pdf/2612.13239
- **详细分析**: [[20_Research/Papers/具身智能/PhysGuide_Steering_Robotic_Actions_through_Active_Physical_Perception|PhysGuide: Steering Robotic Actions through Active Physical Perception]]
- **作者**: Xiyu Zhu, Yunfan Lou, Boxian Yao, Weile Li, Zinuo Jin, Xuan Han, Zhibo Pang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.5（加权：具身智能 0.9，大模型 0.5，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《PhysGuide: Steering Robotic Actions through Active Physical Perception》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PhysVarBench, Real-World, ResNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models and world-action models (WAMs) enable versatile manipulation, yet tasks sensitive to physical properties require quantitative information that visual and tactile observations do not directly specify. Large language model (LLM) agents possess physical priors and reasoning capabilities, but need task-relevant property estimates to apply them effectively. Inspired by human exploratory actions, we develop an active physical perception approach that couples controlled visuo-tactile interactions with a shared global Transformer estimator, achieving 98.00% tolerance-based validation accuracy. We present PhysGuide, an agent framework whose harness connects an LLM agent, active perception tools, this estimator, and a shared robot executor. The agent invokes active perception tools, uses the resulting property estimates to select actions, and updates its decisions from execution feedback. We also introduce PhysVarBench to assess different policy paradigms on manipulation tasks with individual and coupled physical dependencies. Its eight simulation tasks support training and evaluation of agent, VLA, and WAM policies, with property-labeled interaction data and synchronized manipulation demonstrations. PhysGuide achieves 68.00% average success on PhysVarBench, outperforming the strongest VLA/WAM baseline by 47.63 percentage points, and achieves 51.25% average success across four real-world tasks, exceeding the strongest baseline by 38.75 percentage points.

</details>

---

### [[20_Research/Papers/机器人/Robota-RSI_Toward_Unified_Harness_Pre-Training,_Consolidation,_and_Post-Training_for_Robot-Use_Agents|Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents]]

![[assets/2612.13193_figure.png|800]]

- **arXiv**: [2612.13193](https://arxiv.org/abs/2612.13193)
- **PDF**: https://arxiv.org/pdf/2612.13193
- **详细分析**: [[20_Research/Papers/机器人/Robota-RSI_Toward_Unified_Harness_Pre-Training,_Consolidation,_and_Post-Training_for_Robot-Use_Agents|Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents]]
- **作者**: Yunze Liu, Jing Wang, Jin Cao, Haonan Ge, Wenkun He, Zhuoyang Zhang, Dantong Niu, Yunong Liu, Boyi Li, Zhen Dong, Yuke Zhu, Linxi "Jim" Fan...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.3，大模型 0.4，机器人 1.1）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robota-RSI automates recursive self-improvement of robot-use harnesses. Coding agents revise harness instructions and executable tools using execution feedback while model weights remain fixed. Pre-training learns one shared strategy and executable library across source tasks. Consolidation packages tool compositions, checks, and recovery into skills exposed as native tools, producing Robota-Harness. Post-training adapts the strategy of a separate copy to each target task, retaining the inherited skills. On 34 RoboDojo configurations, Robota-Harness raises Opus 5.5 success from 9.1% to 49.4%. On jointly successful layouts, it runs 1.49 times faster and reduces model cost by 45.5% relative to the pretrained harness. The Opus-pretrained and consolidated harnesses transfer unchanged to PEAR and GPT-6.2 Astra. Direct reuse of Robota-Harness yields 24.4% and 65.3% success, respectively. With a platform adapter, the same strategy and tools also transfer to LIBERO-Long, raising Opus 5.5 success from 56% to 80% on unseen initial states. On ten RoboWild tasks, post-training from Robota-Harness reaches mean final task progress of 0.488 versus 0.293 from scratch after 30 updates per task. Post-training in a real-to-sim reconstruction of a dual-arm YAM cell transfers to the real robot for Mahjong Kong and Logo Assembly.

</details>

---

### [[20_Research/Papers/具身智能/vla-hip_Real-Time_Vision-Language-Action_Inference_on_an_AMD_APU_with_HIP_Kernels_and_Reference-Gated_Numerics|vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics]]

![[assets/2612.13120_figure.jpg|800]]

- **arXiv**: [2612.13120](https://arxiv.org/abs/2612.13120)
- **PDF**: https://arxiv.org/pdf/2612.13120
- **详细分析**: [[20_Research/Papers/具身智能/vla-hip_Real-Time_Vision-Language-Action_Inference_on_an_AMD_APU_with_HIP_Kernels_and_Reference-Gated_Numerics|vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics]]
- **作者**: Alex He, Andy Luo
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.4（加权：具身智能 2.7，机器人 0.7）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：HuggingFaceVLA, LingBot-VLA, OpenVLA, SmolVLA, TurboVLA, VLA-HWBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies are deployed on small computers next to the robot, where their inference latency sets the control rate. Optimized VLA inference exists for NVIDIA GPUs and for CPUs, but on AMD hardware only generic compilation is available, and a recent benchmark on an AMD Ryzen AI Max+ 395 finds no fused kernels or low-bit paths for VLAs there. We present vla-hip, a single HIP inference engine that runs eleven open policies on the Radeon 8060S integrated GPU of that chip (gfx1151): SmolVLA, pi0.5, GR00T N1.7, VLA-JEPA, TurboVLA, VLA-Adapter, Xiaomi-Robotics-0 and -1, LingBot-VLA-V2, X-VLA, and the world-action model LingBot-VA. Every model is gated numerically against an independent CPU reference (action cosine at least 0.9999 for the models with a C++ reference), every release is checked bit for bit against the previous one, and every model runs in a simulated closed loop, where its task success matches the reference engine's. vla-hip is 7.9 to 22.7 times faster than the CPU reference engines, 2.4 to 8.1 times faster than vla.cpp's own ROCm backend, 1.7 to 3.7 times faster than the best PyTorch configuration on the same GPU, and uses 3 to 13 times less energy per inference than vla.cpp's engines. In a GEAR-SONIC whole-body stack on a simulated Unitree G1, the same GR00T N1.7 checkpoint runs at half the observation-to-action latency of a PyTorch ROCm path on this chip (approximately 65 ms against 123 ms at 5 Hz), holds that margin for thirty minutes, and leaves the 1 kHz bus and 50 Hz decoder their own cores. An ablation shows that the gain comes from GEMM and attention kernels shaped for the few-row matrices of a VLA call, not from launch overhead: graph capture changes latency by at most 2%. The code, the gates and every measurement script are open source.

</details>

---

### [[20_Research/Papers/具身智能/LOD-Grasp_Language-Aligned_Diffusion_with_Part-Orientation_Conditioning_for_Task-Oriented_Grasping|LOD-Grasp: Language-Aligned Diffusion with Part-Orientation Conditioning for Task-Oriented Grasping]]

![[assets/2612.13117_figure.png|800]]

- **arXiv**: [2612.13117](https://arxiv.org/abs/2612.13117)
- **PDF**: https://arxiv.org/pdf/2612.13117
- **详细分析**: [[20_Research/Papers/具身智能/LOD-Grasp_Language-Aligned_Diffusion_with_Part-Orientation_Conditioning_for_Task-Oriented_Grasping|LOD-Grasp: Language-Aligned Diffusion with Part-Orientation Conditioning for Task-Oriented Grasping]]
- **作者**: Yupeng Zhou, Deyun Qin, Hanqian Luo, Zezhi Liu, Shuaijie Li, Yongchun Fang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.8，大模型 0.1，机器人 0.5）
- **关联关键词**: LLM, Robotics, EmbodiedAI

#### 研究背景与动机

《LOD-Grasp: Language-Aligned Diffusion with Part-Orientation Conditioning for Task-Oriented Grasping》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Contact-GraspNet, Dex-Net, GraspNet, POAGraspNet, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Task-oriented grasping requires more than physical stability: for many tools, contacting the wrong functional part or adopting an incompatible orientation can render a stable grasp unusable. However, existing language-guided methods mainly infer grasp regions, while task-relevant orientations are obtained from demonstrations, retrieval, or post-hoc filtering, limiting explicit language control. We formulate this problem as language-guided 6-DoF grasp generation jointly conditioned on the target functional part and task-relevant orientation. In this paper, we propose LOD-Grasp (Language-Aligned Part-Orientation-Conditioned Diffusion for Grasping), a two-stage framework that first learns a controllable grasp prior from structured part-orientation descriptions through conditional diffusion with explicit direction guidance. It then uses a LoRA-adapted LLM to map free-form task instructions into the learned condition space. We also introduce POAGraspNet, a dataset containing 205 object instances and 140K 6-DoF grasps generated in simulation, with annotations linking manipulation tasks to functional parts and compatible orientations. Across simulation and real-world robot experiments, LOD-Grasp achieves orientation success rates of 91.96% and 92.50%, respectively, outperforming all compared baselines and demonstrating strong sim-to-real generalization.

</details>

---

### [[20_Research/Papers/具身智能/Structured_Experience_Distillation_for_VLA_Self-Improvement|Structured Experience Distillation for VLA Self-Improvement]]

![[assets/2612.12927_figure.png|800]]

- **arXiv**: [2612.12927](https://arxiv.org/abs/2612.12927)
- **PDF**: https://arxiv.org/pdf/2612.12927
- **详细分析**: [[20_Research/Papers/具身智能/Structured_Experience_Distillation_for_VLA_Self-Improvement|Structured Experience Distillation for VLA Self-Improvement]]
- **作者**: Yuchen Yang, Yue Wu, Shilin Zhang, Wenhao Wu, Xinyi Xie, Rui Wang, Pichao Wang, Junyan Wang, Zhenhong Sun, Zhi Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Structured Experience Distillation for VLA Self-Improvement》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EB-Habitat, EmbodiedBench, NJU-RL, RIPT-VLA, SimpleVLA-RL, VLA-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recursive self-improvement (RSI) of vision-language-action (VLA) models requires turning limited interactions into effective supervision. Homogeneous collection and uniform imitation underuse the structure of successful experience, restricting behavioral coverage across trajectories and overlooking action-value differences among alternatives from the same state. Our diagnostic study shows that broader behavioral coverage and evaluation-guided supervision both promote subsequent policy improvement. Building on this observation, we propose StED (Structured Experience Distillation), which converts search experience into structured supervision, capturing diverse successful behaviors and their relative action values to support recursive VLA self-improvement. StED uses Monte Carlo tree search with enhanced branch exploration to efficiently acquire diverse successful behaviors and record the outcomes of alternative actions from shared states. It distills this experience through the policy's native supervised objective, using empirical action values backed up during search to give higher-value actions greater influence while retaining multiple successful alternatives. The updated policy proposes actions for the next round, while a Q-evaluator trained on search outcomes guides further search. StED improves direct-policy success by 8.1 points on RoboTwin 2.0 and 27.2 points on EB-Habitat. After three rounds, Qwen3.5-4B surpasses Qwen3.5-27B by 6.7 points on EB-Habitat. On an AgileX PiPER-X dual-arm robot, StED raises success from 38.3% to 57.8% (+19.5 points) across six real-world manipulation tasks.

</details>

---

### [[20_Research/Papers/具身智能/PreFlight_Agent_Review_and_Inference-Time_Guidance_for_Frozen_Vision-Language-Action_Policies|PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies]]

![[assets/2612.12919_figure.png|800]]

- **arXiv**: [2612.12919](https://arxiv.org/abs/2612.12919)
- **PDF**: https://arxiv.org/pdf/2612.12919
- **详细分析**: [[20_Research/Papers/具身智能/PreFlight_Agent_Review_and_Inference-Time_Guidance_for_Frozen_Vision-Language-Action_Policies|PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies]]
- **作者**: Dongting Li, Zipeng Ye, Yuchen Xie
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.5（加权：具身智能 1.8，大模型 0.4，机器人 0.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies》归入 具身智能、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies provide reusable motor skills, yet local spatial choices---specifically where to initiate an approach and when to terminate corrective motions---often govern manipulation success. We introduce PreFlight, a training-free interface that couples an agent's tool-grounded spatial reasoning with frozen VLA action sampling. PreFlight encodes target identity, task phase, and action indices into a structured reference, which a policy-specific adapter translates into spatial cost functions or waypoint constraints prior to executing a short action prefix. This architecture yields auditable execution traces that explicitly link high-level spatial selections to low-level environment commands. Evaluated across three manipulation benchmarks under a 10-pair-per-task protocol, PreFlight (instantiated with GPT-Astra-Medium) achieves 472/500 (94.4\%) on RoboTwin, 283/540 (52.4\%) on RoboDojo, and 240/320 (75.0\%) on RoboCasa365, performing competitively against standard benchmark baselines while exhibiting distinct, complementary task-level failure profiles. In paired comparisons against native VLA rollouts, repeated evaluations on RoboCasa365 confirm that single-round aggregate differences remain within baseline stochasticity. Crucially, a diagnostic evaluation on 16 native-failure states reveals that resampling the frozen policy six times recovers successful trajectories in 10 states (a 62.5\% hindsight best-of-six oracle rate, rather than an online score). Together, our interface, execution traces, and oracle diagnostic demonstrate how explicit spatial priors can steer a frozen controller without retraining, while pinpointing inference-time intervention selection as the primary bottleneck for future test-time scaling.

</details>

---

### [[20_Research/Papers/具身智能/Integrating_Symbolic_and_World_Model_Planning_via_Learned_Abstraction_and_Concretization|Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization]]

![[assets/2612.12812_figure.png|800]]

- **arXiv**: [2612.12812](https://arxiv.org/abs/2612.12812)
- **PDF**: https://arxiv.org/pdf/2612.12812
- **详细分析**: [[20_Research/Papers/具身智能/Integrating_Symbolic_and_World_Model_Planning_via_Learned_Abstraction_and_Concretization|Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization]]
- **作者**: Sungjin Park, Woojin Lee, Junho Lee, Changjoo Nam
- **cs 子类**: cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 0.6，世界模型 1，机器人 0.5）
- **关联关键词**: Agent, Robotics, WorldModel

#### 研究背景与动机

《Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization》归入 世界模型、具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OGBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We propose a planning framework for multi-stage robotic manipulation using latent world models. We consider tasks in which some operations must be performed before others can succeed. Solving such tasks requires both task planning (i.e., which operations to perform and in what order) and continuous action planning (i.e., how to execute each operation). Existing world model planners either plan directly toward the goal observation or decompose tasks into shorter-horizon or object-centric subproblems. In both cases, the planner does not explicitly consider what each operation requires and achieves. Symbolic planning represents these as the preconditions and effects of operations and orders operations accordingly. However, symbolic planning alone cannot determine continuous actions and requires symbolic states that are not directly available from observations. Our framework SLING connects symbolic planning with a frozen latent world model through two learned mappings. Abstraction maps latent representations of observations to symbolic states for task planning. Concretization maps each planned operation to a latent subgoal for continuous action planning. During execution, SLING updates the symbolic state from observations to monitor each operation and replan when necessary. On OGBench Scene and Cube-Triple, compared with using the frozen latent world model alone, SLING raises the success rates from 3.7% to 57.8% and from 3.3% to 65.2%, respectively. SLING also outperforms other world model planners by more than 20 percentage points in overall success rate on both benchmarks.

</details>

---

### [[20_Research/Papers/强化学习/Motion2Force_Motion-Conditioned_Interaction-Force_Augmentation_for_Humanoid_Whole-Body_Control|Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control]]

![[assets/2612.12764_figure.png|800]]

- **arXiv**: [2612.12764](https://arxiv.org/abs/2612.12764)
- **PDF**: https://arxiv.org/pdf/2612.12764
- **详细分析**: [[20_Research/Papers/强化学习/Motion2Force_Motion-Conditioned_Interaction-Force_Augmentation_for_Humanoid_Whole-Body_Control|Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control]]
- **作者**: Dixuan Jiang, Weitao Zhang, Gangyang Li, Xueyang Feng, Yunsong Zhang, Yuanyuan Li, Yu Wang, Zhongyuan Wang, Shiwu Zhang, Wei Gao, Shaqi Luo
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid robots can imitate complex whole-body motions from kinematic demonstrations, but these demonstrations typically lack interaction-force information, making it difficult to construct diverse training loads compatible with a given motion. Random-force augmentation may introduce loads inconsistent with motion dynamics, whereas explicit-object training typically requires task-specific scene models. We propose a motion-conditioned load-augmentation method that provides interaction forces for existing motion demonstrations without explicitly modeling manipulated objects. The method combines centroidal linear and angular momentum balance, foot-support constraints, and arm interaction-torque budgets to construct phase-dependent feasible sets of bimanual hand forces for both static and dynamic motions. Temporally coupled sampling generates diverse force trajectories with bounded changes between successive time steps, which are paired with reference motions by phase for imitation training. To assess the utility of the generated data, we compare force distributions with those from object-contact simulations and evaluate policies trained within an existing motion-imitation framework through sim-to-sim tests and zero-shot hardware deployment. In simulation, each task policy succeeds in all 20 trials at every tested load while tracking reference motions, whereas motion-only and random-force baselines fail under several tested conditions. On a 35-kg Unitree G1 humanoid robot, a single policy per task supports pushing loads of 57-130 kg, pulling loads of 73-168 kg, carrying a 4 kg box bimanually, and holding loads up to 10 kg with both hands, while maintaining walking and reference-motion tracking.

</details>

---

### [[20_Research/Papers/具身智能/ViTacDex_Visuo-Tactile_Policy_Learning_for_Dexterous_In-hand_Object_Reorientation|ViTacDex: Visuo-Tactile Policy Learning for Dexterous In-hand Object Reorientation]]

![[assets/2612.12760_figure.png|800]]

- **arXiv**: [2612.12760](https://arxiv.org/abs/2612.12760)
- **PDF**: https://arxiv.org/pdf/2612.12760
- **详细分析**: [[20_Research/Papers/具身智能/ViTacDex_Visuo-Tactile_Policy_Learning_for_Dexterous_In-hand_Object_Reorientation|ViTacDex: Visuo-Tactile Policy Learning for Dexterous In-hand Object Reorientation]]
- **作者**: Max Yang, Wenhao He, Chenghua Lu, Yijiong Lin, David A. W. Barton, Nathan F. Lepora
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《ViTacDex: Visuo-Tactile Policy Learning for Dexterous In-hand Object Reorientation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In-hand object reorientation is a fundamental yet challenging capability for dexterous robot manipulation. Both vision and tactile sensing can provide complementary information necessary for robust control under uncertainty that generalizes across diverse objects and sensing conditions. In this work, we present ViTacDex, a visuo-tactile policy learning framework for general in-hand object reorientation. Our approach formulates reorientation as a goal-conditioned axis-angle rotation task and adopts a two-stage teacher-student training paradigm to distill a policy for the real-world sensing modalities of vision, tactile sensing, and proprioception. We introduce a visuo-tactile representation that combines partial point cloud observations, partially observable object pose, and dense tactile features, together with domain randomization to model realistic sensing uncertainties such as occlusion and noise. We further integrate an occlusion-aware pose tracking pipeline and learned tactile perception models for real-world deployment. Simulation experiments demonstrate that the proposed visuo-tactile policy outperforms unimodal baselines and remains robust under severe visual degradation. Real-world experiments on a tactile-enabled Allegro hand demonstrate zero-shot transfer across diverse unseen objects and challenging conditions, highlighting the complementary roles of vision and touch to enable precise control under inherently unstable grasp configurations and severe partial observability. Overall, this shows a new level of human-like dexterity with robot hands and points towards more complex manipulations such as dexterous tool use. Project website: https://he-relier.github.io/ViTacDex/.

</details>

---

### [[20_Research/Papers/具身智能/A_Portable_Data_Collection_System_with_Human_Gaze_toward_Coarse-to-Fine_Imitation_Learning|A Portable Data Collection System with Human Gaze toward Coarse-to-Fine Imitation Learning]]

![[assets/2612.12717_figure.png|800]]

- **arXiv**: [2612.12717](https://arxiv.org/abs/2612.12717)
- **PDF**: https://arxiv.org/pdf/2612.12717
- **详细分析**: [[20_Research/Papers/具身智能/A_Portable_Data_Collection_System_with_Human_Gaze_toward_Coarse-to-Fine_Imitation_Learning|A Portable Data Collection System with Human Gaze toward Coarse-to-Fine Imitation Learning]]
- **作者**: Joonwoo Hur, Linan Deng, Jiung Yang, Nayoung Oh, Kyunggeune Oh, Daehyung Park
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.2（加权：具身智能 0.6，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《A Portable Data Collection System with Human Gaze toward Coarse-to-Fine Imitation Learning》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We address the problem of collecting multi-granularity demonstrations for coarse-to-fine imitation learning in robotic manipulation. Such demonstrations require global scene context for coarse-level decision-making and local visual cues for fine-grained manipulation, where human gaze provides direct attention to task-relevant regions. However, current portable interfaces struggle to jointly capture visual observations, human gaze, and accurate gripper actions without relying on external tracking hardware. To overcome these limitations, we introduce a portable data-collection system comprising a handheld gripper with onboard localization and gaze-tracking glasses. We further design a controller mount to minimize mechanical play between the tracking controller and gripper, along with an adaptive fingertip to improve grasp stability during demonstrations. The system synchronously records the griper's 6-degree-of-freedom (DoF) pose and 1-DoF opening angle, the operator's 6-DoF head pose and gaze direction, and RGB video streams from wrist- and head-mounted cameras at approximately \qty{30}{\hertz}. We demonstrate that the system captures synchronized multimodal demonstrations across manipulation phases, from coarse object transport to fine-grained execution, enabling multi-granularity supervision for coarse-to-fine imitation learning.

</details>

---

### [[20_Research/Papers/具身智能/DuoWAM_Dual-Level_Predictive_Representation_Learning_for_Robot_Manipulation|DuoWAM: Dual-Level Predictive Representation Learning for Robot Manipulation]]

![[assets/2612.12636_figure.png|800]]

- **arXiv**: [2612.12636](https://arxiv.org/abs/2612.12636)
- **PDF**: https://arxiv.org/pdf/2612.12636
- **详细分析**: [[20_Research/Papers/具身智能/DuoWAM_Dual-Level_Predictive_Representation_Learning_for_Robot_Manipulation|DuoWAM: Dual-Level Predictive Representation Learning for Robot Manipulation]]
- **作者**: Zihang Wang, Xuanhan Wang, Huaxin Pei, Kun Ren, Hao Huang, Mengkai Shi, Jianming Hu, Shuo Feng
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 2.8（加权：具身智能 1.5，世界模型 0.2，机器人 1.1）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《DuoWAM: Dual-Level Predictive Representation Learning for Robot Manipulation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, ResVLA, StarVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Future prediction provides a way to learn scene changes for robot manipulation, yet how to use future information in demonstrations to learn representations that better support control remains an open question. We propose DuoWAM, which learns predictive representations at two levels: encoding changes within samples and organizing relations across samples. Within samples, we learn dense latent dynamics indexed by camera view, spatial location, and future time from current and future observations, allowing future observations to provide both prediction targets and structured conditions describing scene changes. Across samples, we construct behavioral relations from current robot states and future action sequences and use them to supervise representation similarities within a batch, thereby organizing the representation space. DuoWAM achieves an overall success rate of 85.2% across seven perturbation categories on LIBERO-Plus, improving upon the base predictive policy by 5.3 percentage points under the same policy-training configuration. It also achieves an average success rate of 52.5% across 24 kitchen manipulation tasks on RoboCasa.

</details>

---

### [[20_Research/Papers/世界模型/MimicPhys_Execution-Aware_Video_Motion_Capture_for_Humanoids_with_a_Differentiable_World_Model|MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model]]

![[assets/2612.12622_figure.png|800]]

- **arXiv**: [2612.12622](https://arxiv.org/abs/2612.12622)
- **PDF**: https://arxiv.org/pdf/2612.12622
- **详细分析**: [[20_Research/Papers/世界模型/MimicPhys_Execution-Aware_Video_Motion_Capture_for_Humanoids_with_a_Differentiable_World_Model|MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model]]
- **作者**: Zejian Kang, Mingyu Ma, Zekai Chen, Boyang Shen, Jianjie Zhang, Fan Zhou, Yeqiang Wang, Wentao Yang, Chentao Shen, Xiangbo Wang, Jinxiang Chai, Xiangru Huang
- **cs 子类**: cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能
- **相关性评分**: 2.1（加权：具身智能 0.6，世界模型 0.8，机器人 0.7）
- **关联关键词**: Robotics, WorldModel, ComputerVision

#### 研究背景与动机

《MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model》归入 世界模型、机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CoRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots can imitate. The robot's controller tracks a reference motion, a sequence of target poses inferred from the video. Even when the targets match the person in the video, the robot can miss a gesture or fall. Each action changes the state from which the controller tracks the next pose, so a later error can originate in an earlier target. MimicPhys uses a differentiable world model to predict the motion produced by a fixed controller. We compare predicted poses with synchronized motion capture and propagate pose and balance losses through the controller and world model to the video generator's output layer. The same losses train RefHead, a plug-and-play adapter for each external generator's exported G1 motion. In MuJoCo Warp tests on 451 held-out dance clips from AIST++, MimicPhys achieves 8.438,cm pelvis-local link error, 6.1% below the best baseline, and ties for the fewest falls. RefHead reduces executed joint-angle and local link-position errors for all eight external generators.

</details>

---

### [[20_Research/Papers/具身智能/HU2NUT_Human-Aware_Humanoid_Navigation_Over_Uneven_Terrain_via_Hierarchical_Deep_Reinforcement_Learning|HU2NUT: Human-Aware Humanoid Navigation Over Uneven Terrain via Hierarchical Deep Reinforcement Learning]]

![[assets/2612.12609_figure.png|800]]

- **arXiv**: [2612.12609](https://arxiv.org/abs/2612.12609)
- **PDF**: https://arxiv.org/pdf/2612.12609
- **详细分析**: [[20_Research/Papers/具身智能/HU2NUT_Human-Aware_Humanoid_Navigation_Over_Uneven_Terrain_via_Hierarchical_Deep_Reinforcement_Learning|HU2NUT: Human-Aware Humanoid Navigation Over Uneven Terrain via Hierarchical Deep Reinforcement Learning]]
- **作者**: Wei Zhu, Zhongkai Gu, Irfan Tito Kurniawan, Mitsuhiro Hayashibe
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 机器人
- **相关性评分**: 5.0（加权：具身智能 2.1，强化学习 1.6，机器人 1.3）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《HU2NUT: Human-Aware Humanoid Navigation Over Uneven Terrain via Hierarchical Deep Reinforcement Learning》归入 具身智能、强化学习、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：CADRL, DRL, H-DRL, Real-World, SARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This article introduces HU2NUT, a hierarchical deep reinforcement learning (H-DRL) framework for HUman-aware HUmanoid Navigation over Uneven Terrain. Conventional humanoid navigation frameworks plan motions on simplified robot models, neglecting the low-level whole-body dynamics and the roughness of the terrain, while locomotion controllers trained with pure DRL tend to produce unnatural gaits. We propose a two-stage training framework comprising four learning pipelines. In the first stage, a low-level locomotion teacher policy is trained with imitation-based DRL, in which privileged terrain information and human motion primitives (MPs) guide the locomotion, and a student policy that uses only proprioceptive observation is distilled from it for real-world deployment; in parallel, a high-level navigation policy is trained directly on sequential LiDAR scans, which improves both its navigation performance and its sim-to-real transferability thanks to the simplified perception in the real world. In the second stage, we extend the navigation policy with the states of the student policy and train it on the full-body humanoid model in uneven, human-populated environments. Extensive benchmarks demonstrate the effectiveness of each policy, and hardware experiments on a Unitree G1 humanoid confirm the sim-to-real transferability.

</details>

---

### [[20_Research/Papers/具身智能/Bridging_the_Near-Field_Blind_Spot_Phase-Selective_Geometric_Guidance_for_Dexterous_VLAs|Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs]]

![[assets/2612.12606_figure.png|800]]

- **arXiv**: [2612.12606](https://arxiv.org/abs/2612.12606)
- **PDF**: https://arxiv.org/pdf/2612.12606
- **详细分析**: [[20_Research/Papers/具身智能/Bridging_the_Near-Field_Blind_Spot_Phase-Selective_Geometric_Guidance_for_Dexterous_VLAs|Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs]]
- **作者**: Bihui Yin, Jiayun Li, Kai Miao, Yilin Mo
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 3.0（加权：具身智能 2.4，大模型 0.3，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs》归入 具身智能、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：U-Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Fine-grained dexterous manipulation with Vision-Language-Action (VLA) policies requires precise near-field perception, but wrist RGB is scale-ambiguous and suffers end-effector occlusion. We hypothesize that wrist-mounted direct Time-of-Flight (dToF) sensing can bridge this near-field geometric gap via metric depth, and that its control utility is not uniform but phase-dependent, contributing more during close-range interactions than free-space motion. Accordingly, we build a wrist-dToF VLA framework around a self-occlusion-aware Geometric Utility Gate for phase-selective geometric guidance, coordinating both online depth fusion and training-time future supervision. For fusion, we inject depth into the Action Expert via a gated, zero-initialized cross-attention residual, preserving the pretrained Vision-Language Model (VLM) interface. For supervision, a training-only Generation Expert predicts depth after the executed action prefix under a gate-weighted loss, grounding actions in their geometric consequences. We learn the gate in two steps: offline self-masked pretraining initializes a proximity prior, while joint policy training refines it toward phase-dependent geometric utility. In preliminary real-world three-block stacking, our method raises success from 25.0% (RGB-only $π_{0.5}$) to 80.0%, outperforming current-only fusion (55.0%) and uniform future supervision (65.0%). Trajectory analysis reveals higher gate activation during grasping and placement than idle and transport, consistent with our hypothesis. Stage 2 will add ungated ablations, evaluate slot insertion and container opening-retrieval, and test generalization to unseen object sizes and table heights.

</details>

---

### [[20_Research/Papers/具身智能/RoboRAS_A_Unified_Calibration_and_Domain_Randomization_System_for_Zero-Shot_Sim-to-Real|RoboRAS: A Unified Calibration and Domain Randomization System for Zero-Shot Sim-to-Real]]

![[assets/2612.12589_figure.png|800]]

- **arXiv**: [2612.12589](https://arxiv.org/abs/2612.12589)
- **PDF**: https://arxiv.org/pdf/2612.12589
- **详细分析**: [[20_Research/Papers/具身智能/RoboRAS_A_Unified_Calibration_and_Domain_Randomization_System_for_Zero-Shot_Sim-to-Real|RoboRAS: A Unified Calibration and Domain Randomization System for Zero-Shot Sim-to-Real]]
- **作者**: Zengxiang Huang, Zhexiong Wang, Zhengyi Fang, Yuchen Bian, Hanbing Zhang, Qimai Yan, Guangxin Yang, Shengze Xu, Jianjie Chen, Haoyang Luo, Mingzhe Liu, Haifeng Zhang...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.0（加权：具身智能 2.1，机器人 0.9）
- **关联关键词**: Robotics, ComputerVision, Systems

#### 研究背景与动机

《RoboRAS: A Unified Calibration and Domain Randomization System for Zero-Shot Sim-to-Real》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：Real-to-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Collecting real-world interaction data is expensive, limiting the scalability of robotic manipulation policies; synthesizing data at scale in simulation for zero-shot real-world transfer is a key path to overcoming this bottleneck. However, real robots and simulators suffer from simultaneous kinematic, sensing, and control mismatches, and existing work lacks an end-to-end Real-to-Sim-to-Real (R2S2R) pipeline connecting calibration with domain randomization (DR). To address this gap, we present RoboRAS (Robot Reality-Alignment System), a unified cross-embodiment R2S2R calibration and posterior-driven DR system requiring no external metrology -- relying solely on onboard sensors and low-cost calibration boards. In calibration, RoboRAS performs robust MAP estimation on a product manifold with second-moment covariance calibration to eliminate posterior collapse. In transfer, we introduce Sim-Admissible Equivalent Projection (SAEP) to optimally map the high-dimensional calibrated posterior onto simulator-tunable parameters, yielding a tuning-free joint DR distribution and theoretical bounds linking calibration error to real-world transfer success. Across dual-arm, wheeled-arm, and humanoid platforms, RoboRAS cuts reprojection error by up to 84% over open-source tools, reduces closed-loop 3D tracking error by nearly an order of magnitude, and restores 90% confidence coverage from &lt;2% to 93.3% overall. The resulting DR achieves 88% zero-shot manipulation success, outperforming hand-tuned DR and other baselines.

</details>

---

### [[20_Research/Papers/具身智能/Task-Level_Compute_Energy_of_Asynchronous_VLA_Execution_A_Preregistered_Real-Robot_Study|Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study]]

![[assets/2612.12567_figure.png|800]]

- **arXiv**: [2612.12567](https://arxiv.org/abs/2612.12567)
- **PDF**: https://arxiv.org/pdf/2612.12567
- **详细分析**: [[20_Research/Papers/具身智能/Task-Level_Compute_Energy_of_Asynchronous_VLA_Execution_A_Preregistered_Real-Robot_Study|Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study]]
- **作者**: Ruiyang Zhang, Tinghua Zhang, Wu Yuan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：SkipVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Asynchronous execution lets a vision-language-action (VLA) policy compute its next action chunk while the robot keeps moving, removing the waits of blocking execution. Whether this lowers compute energy on a real robot, with failed attempts counted, is an open question. We compare blocking with fixed-grid asynchronous execution of a fine-tuned $π_{0.5}$ policy on a Jetson Thor driving an SO101 arm in a pick-and-place task at a 50 ms action period, measuring compute-platform input energy over whole attempts. In a preregistered study with automatic completion detection and 246 paired blocks, the Hodges-Lehmann paired difference was -144 J per attempt (95% interval -174 to -112), and mean energy was 20% lower where both attempts completed on the first pass. The total-energy ratio was 0.92 (0.82 to 1.04, including one). Timeouts made up 17% of attempts under each contract but accounted for about half the energy. A descriptive model attributes most of the first-pass saving to the removed wait and the higher cost of asynchronous timeouts to additional requests. At the measured costs, mean energy breaks even if asynchronous execution times out 3.9 percentage points more often.

</details>

---

### [[20_Research/Papers/强化学习/HanToken_Compact_Visuomotor_Policies_for_Bimanual_Dexterous_Imitation|HanToken: Compact Visuomotor Policies for Bimanual Dexterous Imitation]]

![[assets/2612.12561_first_page.png|800]]

- **arXiv**: [2612.12561](https://arxiv.org/abs/2612.12561)
- **PDF**: https://arxiv.org/pdf/2612.12561
- **详细分析**: [[20_Research/Papers/强化学习/HanToken_Compact_Visuomotor_Policies_for_Bimanual_Dexterous_Imitation|HanToken: Compact Visuomotor Policies for Bimanual Dexterous Imitation]]
- **作者**: Yanan Zhou, Zhaoyan Qian, Zihao Li, Weiming Zhi
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《HanToken: Compact Visuomotor Policies for Bimanual Dexterous Imitation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：XL-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In bimanual dexterous imitation, a policy must coordinate dozens of arm and hand joints from limited demonstrations. Pretraining offers additional experience from large real or simulated datasets. We hypothesize that joint motions recurring across fingers, hands, and time can provide shared supervision. We introduce HanToken, a compact visuomotor policy that jointly predicts arm and hand actions. After mirror alignment, one readout predicts target angles for each hand joint over short time blocks. Finger identity and kinematic depth align joints across designs. With its action decoder trained from scratch, HanToken exceeds the mean success reported for pretrained policies on DexJoCo and Bench2Dex. With demonstrations held fixed, short joint trajectories and cross-hand sharing each improve task success on DexJoCo, while encoding joint correspondence helps a single policy control different hand designs on DexJoCo-X. On a real robot, HanToken outperforms the baselines on every task, with the largest gains on bimanual tool use. Project web is https://aus.bot/research/hantoken/

</details>

---

### [[20_Research/Papers/机器人/MARCO_Mission-Aware_Runtime_Conflict_Resolution_for_Task-Dependent_Multi-Robot_Systems|MARCO: Mission-Aware Runtime Conflict Resolution for Task-Dependent Multi-Robot Systems]]

![[assets/2612.12560_figure.png|800]]

- **arXiv**: [2612.12560](https://arxiv.org/abs/2612.12560)
- **PDF**: https://arxiv.org/pdf/2612.12560
- **详细分析**: [[20_Research/Papers/机器人/MARCO_Mission-Aware_Runtime_Conflict_Resolution_for_Task-Dependent_Multi-Robot_Systems|MARCO: Mission-Aware Runtime Conflict Resolution for Task-Dependent Multi-Robot Systems]]
- **作者**: Thang Tran Viet, Thanh Nguyen Canh, Duc Manh Do, Phuc Dinh Van, Xiem HoangVan, Nak Young Chong
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《MARCO: Mission-Aware Runtime Conflict Resolution for Task-Dependent Multi-Robot Systems》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-robot systems executing task-dependent missions in constrained environments frequently encounter motion conflicts at shared resources such as aisles, intersections, and doorways. While existing online conflict-resolution methods rely on local priorities or path-level costs, they often overlook the mission-level impact of delays propagated through task dependencies. Conversely, online task-motion replanning is computationally expensive. This article presents MARCO, a mission-aware conflict-resolution framework that evaluates alternative resolutions according to their effect on the remaining mission makespan. MARCO combines an offline chain-based branch-and-bound assignment (Chain-BnB) with an online conflict-resolution method, Multi-branch Disjunctive Graph Search (MDGS). MDGS models candidate actions, including waiting, rerouting, and coordinated multi-robot clearance maneuvers, as branches of an execution graph that captures both robot motion and remaining task dependencies. It then selects the action with the smallest predicted makespan. Under an event-triggered execution scheme, committed decisions remain free of collisions and circular waits despite execution delays. Simulation results show that MARCO consistently completes all tested missions and reduces makespan by up to 11.0% compared with representative local decision rules. Experiments in AI2-THOR and on physical robots further demonstrate the practicality of the proposed framework. Mission-aware conflict resolution thus can substantially improve mission efficiency without the computational cost of repeated task-motion replanning.

</details>

---

### [[20_Research/Papers/具身智能/ProxyPilot_Render-Aware_Physical_Adversarial_Patches_for_Robot_Policies|ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies]]

![[assets/2612.12375_figure.png|800]]

- **arXiv**: [2612.12375](https://arxiv.org/abs/2612.12375)
- **PDF**: https://arxiv.org/pdf/2612.12375
- **详细分析**: [[20_Research/Papers/具身智能/ProxyPilot_Render-Aware_Physical_Adversarial_Patches_for_Robot_Policies|ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies]]
- **作者**: Chence Yang, Yuhao Lei, Xiaomeng Yang, Jingwu Luo, Yi Gao, Ci Zhang, Juyi Lin, Weiwei Chen, Yanzhi Wang, Geng Yuan
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.6（加权：具身智能 1.2，大模型 0.1，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：LingBot-VLA, OpenVLA, Real-World, WorldVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective projection, spatial-frequency attenuation from image resampling, and dynamic occlusions in uncalibrated environments. We present ProxyPilot, a render-aware physical patch approach against vision-language-action (VLA) models and world action models (WAMs). Its central design is to optimize a shared texture through a scene-conditioned differentiable observation model, accounting for projection, resampling, photometric variation, and visibility before policy preprocessing. An agent coordinates specialized tools to construct this proxy from multi-view observations, while a known-length reference determines physical printing dimensions. Expectation over transformations exposes the patch to appearance variations during optimization. To jointly attack heterogeneous policies, we introduce Balanced Patch Optimization, which normalizes attack progress using historical single-source references and prioritizes the currently lagging source. Matched simulation experiments show that render-aware training recovers attack effectiveness lost under native rendering. Closed-loop evaluations on $π_{0.5}$ and FastWAM demonstrate single-source and joint attack effectiveness in simulation, while printed-patch trials on a Unitree G1 humanoid robot provide evidence of real-world physical task disruption.

</details>

---

### [[20_Research/Papers/具身智能/Never_Stop_Learning_Test-Time_Reinforcement_Learning_for_Vision-Language-Action_Models|Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models]]

![[assets/2612.12304_figure.png|800]]

- **arXiv**: [2612.12304](https://arxiv.org/abs/2612.12304)
- **PDF**: https://arxiv.org/pdf/2612.12304
- **详细分析**: [[20_Research/Papers/具身智能/Never_Stop_Learning_Test-Time_Reinforcement_Learning_for_Vision-Language-Action_Models|Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models]]
- **作者**: Xinying Yi, Jingjing Jiang, Chao Ma
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，强化学习 1，机器人 0.3）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models》归入 具身智能、强化学习、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：EVOLVE-VLA, TT-VLA, UniVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Test-time compute scaling offers a promising path for improving foundation models beyond training-time data and parameters. For Vision-Language-Action (VLA) models, however, applying this paradigm through online reinforcement learning remains challenging due to two coupled limitations. Candidate chunks are often biased toward the pretrained policy's high-likelihood regions, while sparse outcome-level feedback lacks process grounding, making reward signals weakly discriminative and exploration insufficiently guided. To address these challenges, we propose EXPLORE, a simulator-based test-time reinforcement learning framework that coordinates exploitation and exploration for action-chunk generation and drives policy optimization with physics-grounded process rewards. Through this joint design, EXPLORE broadens the effective action space while preserving the pretrained prior and derives faithful process rewards from dense physical interaction feedback to guide online policy improvement. Experiments on SimplerEnv-WidowX, DexMG, and RoboCasa validate the effectiveness of EXPLORE, with consistent improvements across autoregressive and diffusion-based VLA backbones.

</details>

---

### [[20_Research/Papers/具身智能/ParticleNavigation_Sampling-based_Active_Inference_for_Range-based_Mobile_Robot_Navigation_on_a_Prior_Map|ParticleNavigation: Sampling-based Active Inference for Range-based Mobile Robot Navigation on a Prior Map]]

![[assets/2612.12269_figure.png|800]]

- **arXiv**: [2612.12269](https://arxiv.org/abs/2612.12269)
- **PDF**: https://arxiv.org/pdf/2612.12269
- **详细分析**: [[20_Research/Papers/具身智能/ParticleNavigation_Sampling-based_Active_Inference_for_Range-based_Mobile_Robot_Navigation_on_a_Prior_Map|ParticleNavigation: Sampling-based Active Inference for Range-based Mobile Robot Navigation on a Prior Map]]
- **作者**: Takumi Nakao, Kenji Koide, Mizuho Aoki, Aoki Takanose, Shuji Oishi, Masashi Yokozuka, Hisashi Date
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 1.5，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《ParticleNavigation: Sampling-based Active Inference for Range-based Mobile Robot Navigation on a Prior Map》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This work presents a novel navigation framework that integrates active inference with large-scale sampling-based probabilistic inference for range-based robot navigation on a prior map. To the best of our knowledge, this is the first navigation framework to perform planning and control directly over a complex, multimodal posterior distribution of the robot pose represented by a large number of particles, rather than relying on a single pose estimate as in conventional navigation stacks. By accounting for the full pose uncertainty, the proposed framework enables robust navigation by simultaneously pursuing the navigation goal and information gathering actions that reduce pose uncertainty. Experimental results demonstrated the robustness of the proposed framework even in highly ambiguous conditions in real-world experiments, where no initial pose is given.

</details>

---

### [[20_Research/Papers/大模型/SuperDynamics_Learning_Implicit_Policies_as_Continuous-Time_Action_Functions|SuperDynamics: Learning Implicit Policies as Continuous-Time Action Functions]]

![[assets/2612.12251_figure.png|800]]

- **arXiv**: [2612.12251](https://arxiv.org/abs/2612.12251)
- **PDF**: https://arxiv.org/pdf/2612.12251
- **详细分析**: [[20_Research/Papers/大模型/SuperDynamics_Learning_Implicit_Policies_as_Continuous-Time_Action_Functions|SuperDynamics: Learning Implicit Policies as Continuous-Time Action Functions]]
- **作者**: Youchao Zhang, Wenqun Wang, Bingye Chen, Xinyi Xie, Xiuxiu Zhang, Zechen Wang, Hongfei Niu, Yiyu Ren, Houlong Xiong, Youzhang He, Ziyang Liu, Fanghao Wang...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.2（加权：具身智能 0.3，大模型 0.4，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《SuperDynamics: Learning Implicit Policies as Continuous-Time Action Functions》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：HyperVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Implicit policies encode structure in a learned function rather than prescribe each action separately. Yet a single representation must accommodate motions with different geometry and timing across tasks. We introduce SuperDynamics, which trains a vision-language model (VLM) to construct a local implicit policy at each replan. A hypernetwork maps the current observation to the weights of a time network that directly represents the solution of a continuous-time command ordinary differential equation (ODE). Trajectory errors backpropagate through this differentiable solution and the hypernetwork into the VLM, training the command dynamics and their generator together without controller-weight labels or gradients through the robot. In deployment, feedback closes the loop at replans; between them, the servo samples the same law on its own grid. This slow-fast architecture lets one VLM pass supply a batch of commands at the robot's usable control rate, without a fixed policy grid. On 927 held-out segments, SuperDynamics yields lower arm mean absolute error after three epochs than single-sample flow matching after ten. Swapping the generated weights between recordings at matched progress raises that error from 1.92° to 6.64°. Relative to discrete L1 regression, it reduces mean absolute third finite differences of the commands by 82.2% while lowering root mean square error and improving velocity agreement. Its fast path can feed new camera frames to the time network between VLM passes, resolving multimodal demonstrations by observation rather than by noise sampling as in flow matching.

</details>

---

### [[20_Research/Papers/具身智能/Safety-Aware_Diffusion_Policies_via_Denoising-Time_CBF_Filtering_for_Robotic_Manipulation|Safety-Aware Diffusion Policies via Denoising-Time CBF Filtering for Robotic Manipulation]]

![[assets/2612.12245_figure.jpg|800]]

- **arXiv**: [2612.12245](https://arxiv.org/abs/2612.12245)
- **PDF**: https://arxiv.org/pdf/2612.12245
- **详细分析**: [[20_Research/Papers/具身智能/Safety-Aware_Diffusion_Policies_via_Denoising-Time_CBF_Filtering_for_Robotic_Manipulation|Safety-Aware Diffusion Policies via Denoising-Time CBF Filtering for Robotic Manipulation]]
- **作者**: Huayang Cui, Jianing Zhao, Ruijia Liu, Qifeng Yuan, Mingyang Feng, Xiang Yin
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.2，机器人 0.9）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Safety-Aware Diffusion Policies via Denoising-Time CBF Filtering for Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Ensuring collision avoidance while maintaining task progress remains a challenge for diffusion-based manipulation control. Constrained state-space plans remain sensitive to inverse-dynamics and tracking errors during execution, while path-preserving safety filters can stop unsafe motion but cannot redirect a blocked trajectory. To address these limitations, we propose a control barrier function (CBF) safety filter that enforces constraints directly within the action-denoising process of a pretrained diffusion policy. Our method combines trajectory-level projection under discrete-time CBF constraints with task-conditioned denoising to reshape nominal action chunks around obstacles without retraining the policy. At selected denoising steps, intermediate chunks are projected to satisfy CBF constraints and fed back into subsequent denoising steps. The controller executes a short action prefix and replans from updated observations. We evaluate our method on the Can, Square, and Lift tasks from robomimic and on a real UR3 manipulator. Across 300 simulation trials per method, our filter achieves an aggregate joint success-and-safety rate of 42.7%, exceeding the best constrained state-space diffusion baseline by 25.4 percentage points and path-preserving safety filtering by 32.4 percentage points. On Can and Square, denoising-time projection improves joint success and safety by up to 22.5 percentage points over final-output filtering, while adding obstacle-aware CBF constraints yields gains of up to 50.0 percentage points over action bounds alone. UR3 demonstrations further show obstacle-aware passage while the obstacle remains in the workspace. Project page: https://dasf-project.github.io/.

</details>

---

### [[20_Research/Papers/机器人/Efficient_Online_Anomaly_Recovery_from_Memory_for_Robotic_Systems|Efficient Online Anomaly Recovery from Memory for Robotic Systems]]

![[assets/2612.12156_first_page.png|800]]

- **arXiv**: [2612.12156](https://arxiv.org/abs/2612.12156)
- **PDF**: https://arxiv.org/pdf/2612.12156
- **详细分析**: [[20_Research/Papers/机器人/Efficient_Online_Anomaly_Recovery_from_Memory_for_Robotic_Systems|Efficient Online Anomaly Recovery from Memory for Robotic Systems]]
- **作者**: Marla Eisman, Shengfan Cao, Francesco Borrelli
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《Efficient Online Anomaly Recovery from Memory for Robotic Systems》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Model predictive controllers (MPCs) on deployed robots rely on design-time assumptions: the state estimate is current, the reference is feasible, and the response model predicts the robot. Anomalies such as a localization lag, sensor dropout, or a weak motor break these assumptions, and many cannot be anticipated. An MPC has a finite number of tunable parts, so recovery can be written in advance as a library of behaviors, each a predefined edit to a few parameters whose values are fitted online. Recovery then reduces to detecting which assumption broke and inferring which behavior repairs it. We monitor the assumptions of localization, reference, and control with detectors calibrated on nominal operation alone. After detection, we fit the MPC's response model to a short window of data and encode the anomaly as a query: how the model changed. The query retrieves a behavior through keys, the stored queries of past anomalies, and the behavior is fitted, certified in closed-loop rollouts, and tried on the robot. When no key matches, the loop searches the library and remembers what worked as a new key. In simulation, the monitor detects 95% of the runs the baseline MPC fails, with no false alarms. On every failure window where a useful behavior certifies, retrieval ranks one first, so recovery needs a single certificate check. The method recovers 45% of the failed runs, against 13% for refitting the full model, and cuts unsafe runs by 57%. It stops on a quarter of the runs the baseline survives, slow degradations, unless set to continue slowly. Starting with no keys, learning alone recovers up to 43%, nearly matching seed keys. Hardware experiments will follow in the final submission.

</details>

---

### [[20_Research/Papers/大模型/SPECTRE_Skeleton_Priority_Estimation_Conditioned_on_TAMP_Refinement_Evidence|SPECTRE: Skeleton Priority Estimation Conditioned on TAMP Refinement Evidence]]

![[assets/2612.12126_figure.png|800]]

- **arXiv**: [2612.12126](https://arxiv.org/abs/2612.12126)
- **PDF**: https://arxiv.org/pdf/2612.12126
- **详细分析**: [[20_Research/Papers/大模型/SPECTRE_Skeleton_Priority_Estimation_Conditioned_on_TAMP_Refinement_Evidence|SPECTRE: Skeleton Priority Estimation Conditioned on TAMP Refinement Evidence]]
- **作者**: Jiacheng Xu, Yixuan Huang, Tom Silver
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.2（加权：具身智能 0.3，大模型 0.2，机器人 0.7）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《SPECTRE: Skeleton Priority Estimation Conditioned on TAMP Refinement Evidence》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：PIGINet, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Refining abstract plans into executable robot motions is a computational bottleneck in task and motion planning (TAMP). Learned plan rankers aim to reduce failed refinement attempts by predicting which plans will succeed. However, using only the initial scene or refinement success statistics leaves out information computed during failed attempts, such as which objects obstructed an action. We present SPECTRE, a learned plan ranker that uses this evidence to re-rank the remaining candidates after each failed refinement. The ranker learns how structured failure records and derived features should adjust its initial predictions from the scene and goal. We use the same record fields and derived features across all tested domains. We evaluate SPECTRE on three TAMP domains against a classical planner, two learned methods, and a vision-language model planner. SPECTRE reduces mean wall-clock time to the first feasible plan by 17-59% relative to the fastest baseline in each domain. It also requires fewer failed refinement attempts on average than the learned baselines on harder problems excluded from training. Ablations show that using failure feedback reduces the mean number of failed refinement attempts by 57-60% relative to the same ranker without feedback. Our results show that information computed during refinement is useful for learning to guide task and motion planning.

</details>

---

### [[20_Research/Papers/具身智能/WrenchVLA_Learning_Direct_Wrench_Control_from_Motion_Demonstrations|WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations]]

![[assets/2612.12116_figure.png|800]]

- **arXiv**: [2612.12116](https://arxiv.org/abs/2612.12116)
- **PDF**: https://arxiv.org/pdf/2612.12116
- **详细分析**: [[20_Research/Papers/具身智能/WrenchVLA_Learning_Direct_Wrench_Control_from_Motion_Demonstrations|WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations]]
- **作者**: Yannik Blei, Reihaneh Mirjalili, Seongjin Bien, Michael Krawez, Lukas Rosenberger Schmid, Wolfram Burgard
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.4（加权：具身智能 0.9，机器人 0.5）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：CompVLA, ForceVLA, OpenVLA, WrenchVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Many manipulation tasks require precise control of contact forces and torques. Most Vision-Language-Action (VLA) models, however, predict pose trajectories and leave contact forces to the low-level controller rather than directly commanding end-effector wrenches. As a consequence, demonstration data is recorded almost exclusively as pose trajectories, and the wrench-annotated data needed to train policies that directly command contact forces remains scarce. To overcome this gap, we present WrenchVLA, the first multi-task VLA that uses an end-effector wrench as its sole action space, together with a novel scheme to train it using only readily available motion demonstrations, without recorded wrench commands. During training, a differentiable robot model predicts the motion produced by a sequence of wrench commands, accounting for measured or reconstructed interaction wrenches. Our dynamics loss compares the poses and velocities induced by the predicted wrench against the demonstration. In preliminary experiments, we demonstrate that WrenchVLA is capable of accurately reproducing the requested wrench behavior on a pressing task in simulation, succeeds in almost all real-robot gear insertion trials, and still remains competitive in simulation benchmarks that require high positional accuracy despite using direct regression that reduces inference time by up to a factor of four

</details>

---

### [[20_Research/Papers/具身智能/FireNav_A_Physics-Grounded_Benchmark_for_Cooperative_Multi-Agent_Navigation_in_Dynamic_Indoor_Fire_Environments|FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments]]

![[assets/2612.12106_figure.png|800]]

- **arXiv**: [2612.12106](https://arxiv.org/abs/2612.12106)
- **PDF**: https://arxiv.org/pdf/2612.12106
- **详细分析**: [[20_Research/Papers/具身智能/FireNav_A_Physics-Grounded_Benchmark_for_Cooperative_Multi-Agent_Navigation_in_Dynamic_Indoor_Fire_Environments|FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments]]
- **作者**: Shengding Liu, Bangguo Yu, Jie Ma, Ming Cao, Yi Zhu, Qiben Yan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.1（加权：具身智能 0.9，大模型 0.5，机器人 0.7）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Fire-World, FireWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-agent robotic systems offer a promising approach to search and rescue in indoor fires, yet their systematic design and evaluation remain challenging. Real-fire experiments are dangerous, expensive, and difficult to reproduce, while existing embodied navigation benchmarks primarily target single-agent tasks in static, hazard-free environments. To address this gap, we present FireNav, the first physics-grounded benchmark for cooperative multi-agent navigation in dynamic indoor fire environments. Its underlying infrastructure, FireWorld, automatically transforms static 3D scenes into configurable and reproducible fire environments through semantic scenario generation and lightweight physics-inspired hazard propagation, coupling evolving hazards with multimodal sensor observations. Model calibration, physical validation, and decoupled hazard propagation balance physical fidelity and computational efficiency. A category-extensible task construction pipeline enables 1,623 ObjectNav and PersonNav episodes across 36 indoor scenes. FireNav further provides a unified hazard-aware navigation framework integrating multimodal perception, hazard estimation, and risk-aware cooperative planning, with standardized evaluation protocols. Evaluations show that dynamic fire reduces the Success Rate (SR) and Success weighted by Path Length (SPL) of conventional navigation by 39.1% and 31.2%, respectively. Under the same conditions, FireNav improves SR and SPL by 49.5% and 31.6% on average, while reducing Average Hazard Exposure (AHE) and Severe Hazard Exposure Rate (SHER) by 13.2% and 11.2%. Experiments across diverse scenes, fire conditions, and team sizes assess robustness, while deployment on two physical quadruped robots demonstrates the feasibility of cooperative navigation under simulated fire hazards. Dataset, code, and demonstrations are available at https://firenav.github.io/.

</details>

---

### [[20_Research/Papers/具身智能/HSGC-Explore_Incremental_Hierarchical_Scene_Graph_Completion_for_Embodied_Exploration|HSGC-Explore: Incremental Hierarchical Scene Graph Completion for Embodied Exploration]]

![[assets/2612.12086_first_page.png|800]]

- **arXiv**: [2612.12086](https://arxiv.org/abs/2612.12086)
- **PDF**: https://arxiv.org/pdf/2612.12086
- **详细分析**: [[20_Research/Papers/具身智能/HSGC-Explore_Incremental_Hierarchical_Scene_Graph_Completion_for_Embodied_Exploration|HSGC-Explore: Incremental Hierarchical Scene Graph Completion for Embodied Exploration]]
- **作者**: Rohit Menon, Saksham Gautam, Maren Bennewitz
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.1（加权：具身智能 1.5，大模型 0.1，机器人 0.5）
- **关联关键词**: LLM, Robotics, EmbodiedAI

#### 研究背景与动机

《HSGC-Explore: Incremental Hierarchical Scene Graph Completion for Embodied Exploration》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：SSCNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

To explore unseen homes effectively, a service robot must reason beyond its current field of view (FoV). Hierarchical scene graphs (HSGs) compactly represent mapped spaces, yet relying only on already observed structure offers no guidance toward undiscovered rooms. Existing methods struggle in closed-loop exploration: dense semantic completion incurs heavy compute, while graph completion via diffusion or LLM queries introduces high latency, making both unsuitable for incremental online embodied exploration. We present \mbox{HSGC} and \mbox{HSGC-Explore}, an incremental hierarchical scene graph completion model and belief-guided exploration planner. At each step, \mbox{HSGC} updates room and furniture beliefs from single-view FoV graphs capturing visible structure, furniture, small objects and relations. Using the number of rooms as a coarse prior helps the model bound how many rooms remain and anticipate plausible furniture, without requiring floor plans or room layouts. By dropping cross-view graph association our approach avoids error-prone matching across frames, while within-view room groupings preserve local context. Our recurrent memory infers room context first and then predicts plausible room furniture. In evaluation, \mbox{HSGC} runs in 8.36\,ms per step, improves unseen furniture and room discovery over graph-merging baselines without cross-view tracking, and \mbox{HSGC-Explore} raises furniture-coverage AUC over observed-only exploration across 100 unseen apartments.

</details>

---

### [[20_Research/Papers/机器人/Same_Planned_Downtime,_Different_Risk_Communication_Outage_Timing_in_Robot_Swarms|Same Planned Downtime, Different Risk: Communication Outage Timing in Robot Swarms]]

![[assets/2612.12046_figure.png|800]]

- **arXiv**: [2612.12046](https://arxiv.org/abs/2612.12046)
- **PDF**: https://arxiv.org/pdf/2612.12046
- **详细分析**: [[20_Research/Papers/机器人/Same_Planned_Downtime,_Different_Risk_Communication_Outage_Timing_in_Robot_Swarms|Same Planned Downtime, Different Risk: Communication Outage Timing in Robot Swarms]]
- **作者**: Chongwen Dong, Tianyi Ma, Mithun Paul Saint-Germain
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Same Planned Downtime, Different Risk: Communication Outage Timing in Robot Swarms》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots in a swarm use messages from their neighbors to move together. When those messages stop arriving, the swarm can lose coordination even though each robot can still move. We tested how the order of communication outages affects recovery in a simulated swarm of 60 robots. We shuffled outage schedules before and after a disturbance while preserving each robot's planned downtime and how often the same groups lost reception together. In independent trials with frequent outages, failure risk was 12.5 percentage points higher under the original schedules than under the shuffled schedules when robots continued to align using stored neighbor velocities. Suspending that alignment increased failures from 72 to 127 out of 128 trials and left an observed difference of only 1.6 percentage points between schedules. In follow-up tests, collisions occurred earlier under the original schedules even when both schedules ended with the same failure rate. We thus arrive at the conclusion that outage schedules therefore should consider measuring both how often the swarm fails and when collisions occur.

</details>

---

### [[20_Research/Papers/具身智能/HumanoidDojo_A_Comprehensive_Humanoid_Loco-Manipulation_Benchmark_for_Whole-Body_Coordination_and_Long-Horizon_Tasks|HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks]]

![[assets/2612.11989_figure.png|800]]

- **arXiv**: [2612.11989](https://arxiv.org/abs/2612.11989)
- **PDF**: https://arxiv.org/pdf/2612.11989
- **详细分析**: [[20_Research/Papers/具身智能/HumanoidDojo_A_Comprehensive_Humanoid_Loco-Manipulation_Benchmark_for_Whole-Body_Coordination_and_Long-Horizon_Tasks|HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks]]
- **作者**: Erxin Guo, Jiaxu Kang, Yucheng Huang, Jiangbo Pei, Feifan Wen, Senrong Chen, Maosheng Sun, Yujie Wei, Zerong Guan, Kaiyang Li, Xuhua Song, Wenxun Zheng...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.5（加权：具身智能 2.4，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：HumanoidBench, Real-World, WholeBodyVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual skills or their sequential compositions, overlooking the demands of whole-body coordination over long horizons. Hand dexterity and tactile perception, both central to human manipulation, also remain underrepresented. To address this gap, we introduce HumanoidDojo, a comprehensive humanoid loco-manipulation benchmark with tasks designed directly from practical workflows to preserve their inherent dependencies and physical constraints. HumanoidDojo consists of four evaluation settings. HumanoidDojo-Main includes 40 tasks across three difficulty levels in four realistic simulated environments, with diverse challenges in long-horizon execution and whole-body coordination. To broaden the scope of evaluation, HumanoidDojo-Dex introduces four whole-body dexterous manipulation tasks using a 20-DoF hand, while HumanoidDojo-Tac investigates the role of tactile feedback across eight tasks. HumanoidDojo-Real further extends evaluation beyond simulation through four real-world tasks. Beyond overall task success, we provide a fine-grained evaluation protocol with stage-wise assessments of task progress. We systematically benchmark representative VLA, WAM and agentic policies, establishing baselines and characterizing the capabilities and limitations of existing approaches. The datasets and source code are publicly available on the project website.

</details>

---

### [[20_Research/Papers/具身智能/PhysQuant_A_Study_of_Quantitative_Physical_Understanding,_Control,_and_Planning_in_Vision-Language-Action_Models|PhysQuant: A Study of Quantitative Physical Understanding, Control, and Planning in Vision-Language-Action Models]]

![[assets/2612.11964_figure.png|800]]

- **arXiv**: [2612.11964](https://arxiv.org/abs/2612.11964)
- **PDF**: https://arxiv.org/pdf/2612.11964
- **详细分析**: [[20_Research/Papers/具身智能/PhysQuant_A_Study_of_Quantitative_Physical_Understanding,_Control,_and_Planning_in_Vision-Language-Action_Models|PhysQuant: A Study of Quantitative Physical Understanding, Control, and Planning in Vision-Language-Action Models]]
- **作者**: Phu Loc Nguyen, Hao Vo, Cuong Ngo, Duy Minh Ho Nguyen, Anh Nguyen, Khoa Vo, Ngan Le
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.9（加权：具身智能 2.1，大模型 0.1，机器人 0.7）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《PhysQuant: A Study of Quantitative Physical Understanding, Control, and Planning in Vision-Language-Action Models》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：SlotBench, Spa-Bench, VLABench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Quantitative physical understanding refers to a model's ability to perceive and reason about measurable properties of the physical world, such as object dimensions, spatial distances, and geometric relationships, in metric units. This capability is essential for robotic manipulation, where agents must ground numerical instructions in physical environments and translate them into precise actions. However, existing Vision-Language-Action (VLA) benchmarks primarily focus on semantic and relative spatial understanding, leaving quantitative manipulation capabilities largely unexplored. We introduce PhysQuant, a large-scale dataset and benchmark comprising 50K demonstration trajectories across nine task families spanning Spatial Understanding, Spatial Control, and Long-Horizon Planning. Unlike prior benchmarks, PhysQuant employs an autonomous data collection pipeline under expert design with parametric object generation, controlled domain randomization, and collision-aware motion planning, enabling scalable and diverse quantitative manipulation tasks. Evaluating seven representative VLAs reveals substantial limitations, with the strongest model achieving only 3.6% overall success. Further analyses show that environmental diversity significantly degrades performance, while explicit 3D spatial and physical information significantly improves task success. These findings highlight the limitations of current VLAs in quantitative physical grounding and provide a foundation for developing more precise and reliable robotic agents.

</details>

---

### [[20_Research/Papers/机器人/Unified_SE(3)_Whole-Body_Trajectory_Optimization_and_Command-Adjustable_Agile_Motion_Imitation_for_Wheeled-Quadruped_Robots|Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots]]

![[assets/2612.11864_figure.png|800]]

- **arXiv**: [2612.11864](https://arxiv.org/abs/2612.11864)
- **PDF**: https://arxiv.org/pdf/2612.11864
- **详细分析**: [[20_Research/Papers/机器人/Unified_SE(3)_Whole-Body_Trajectory_Optimization_and_Command-Adjustable_Agile_Motion_Imitation_for_Wheeled-Quadruped_Robots|Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots]]
- **作者**: Shichao Zhou, Yulin Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics

#### 研究背景与动机

《Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Agile motion control for wheeled-quadruped robots remains challenging in both trajectory generation and closed-loop tracking. Existing trajectory optimization (TO) methods often rely on simplified single rigid-body dynamics (SRBD) or require per-skill weight retuning, while imitation learning policies mostly replay fixed trajectories or incur high storage or runtime costs for continuous command coverage. We present a framework linking SE(3) whole-body TO with online differentiable world-model imitation learning. For motion generation, SE(3) Lie-group and tangent-space parameterizations are propagated through SRBD warm-starting, full-body dynamics residual correction, and full-body TO, paired with a tri-state contact template and physical quantity normalization to solve diverse motions under one frozen weight set. For motion imitation, we train two policies under the same world-model framework, one for eight continuous command-adjustable skills and one for three fixed long-horizon composite skills, using online motion augmentation that combines analytical pose and velocity scaling with an offline precomputed bipedal inverse kinematics (IK) lookup table and linear interpolation. In MuJoCo simulation on the rigid-body model of our ZW1 robot, all 11 motions meet the feasibility and objective-stability stopping criteria under one weight set in 24.03 s total solve time, reducing solve time by 40.8% (1.69x speedup) over omitting the SRBD warm-start. Over 8,000 iterations, online motion augmentation cuts wall-clock training time from 41.4 to 16.2 min (2.56x end-to-end speedup; 2.90x steady-state throughput from 3.25 to 9.42 it/s) versus real-time GPU online IK, achieving 100% rollout completion across all tested settings with mean errors of 0.69-1.45 cm on translational jumps, 0.61-0.75 deg on yaw jumps, and 0.68 and 0.47 mm on bipedal handstand and wheelstand height control.

</details>

---
