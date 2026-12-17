# cs.AI | Artificial Intelligence | 2026-12-16

#arxiv #ComputerScience

**论文数**: 26

### [[20_Research/Papers/具身智能/RoboRSIBench_Benchmarking_Recursive_Self-Improvement_in_Embodied_Agents|RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents]]

![[assets/2612.25122_figure.png|800]]

- **arXiv**: [2612.25122](https://arxiv.org/abs/2612.25122)
- **PDF**: https://arxiv.org/pdf/2612.25122
- **详细分析**: [[20_Research/Papers/具身智能/RoboRSIBench_Benchmarking_Recursive_Self-Improvement_in_Embodied_Agents|RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents]]
- **作者**: Weiye Hu, Baijun Chen, Zhangzheng Tu, Chen Jing, Zeming Yang, Zihuan Peng, Zanxin Chen, Yuhao Wang, Shengfang Zhai, Zihan Yang, Jiaheng Zhang, Mingyu Ding...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.2（加权：具身智能 1.5，大模型 0.4，机器人 0.3）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：CaP-Bench, EmbodiedCLBench, RUABench, RUIBench, RoboRSIBench, RobotAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -- a capability known as recursive self-improvement (RSI). However, rising success rates on a repeatedly practiced task can reflect narrow trajectory memorization rather than generalizable competence. To separate transferable capability growth from single-task overfitting, we introduce RoboRSIBench, a benchmark and evaluation framework for embodied RSI. Built on continuous simulation environments, RoboRSIBench comprises 30 dynamic, time-critical, and mobile manipulation tasks across kitchen, biological laboratory, and supermarket domains, organized into a three-tier skill-dependency directed acyclic graph (DAG) with fine-grained physical verification. Under a two-stage Playground-Exam protocol, agents allocate a 6,000-control-step practice budget with graded reset feedback, freeze updated experience as versioned snapshots, and undergo isolated single-attempt evaluation. By contrasting Zero-Shot, Direct Practice, and DAG Transfer across two representative RSI agents -- EmbodiedEvo and RPent -- RoboRSIBench reveals when autonomous practice produces reusable skills versus brittle specialization. Project page: https://scalelab-evolve.github.io/roborsibench.github.io.

</details>

---

### [[20_Research/Papers/机器人/FIWARE-Based_Internet_of_Robotic_Things_(IoRT)_Platform_for_Secure,_Scalable,_and_Remote_Clinical_Monitoring_of_Neurodegenerative_Patients|FIWARE-Based Internet of Robotic Things (IoRT) Platform for Secure, Scalable, and Remote Clinical Monitoring of Neurodegenerative Patients]]

![[assets/2612.24852_first_page.png|800]]

- **arXiv**: [2612.24852](https://arxiv.org/abs/2612.24852)
- **PDF**: https://arxiv.org/pdf/2612.24852
- **详细分析**: [[20_Research/Papers/机器人/FIWARE-Based_Internet_of_Robotic_Things_(IoRT)_Platform_for_Secure,_Scalable,_and_Remote_Clinical_Monitoring_of_Neurodegenerative_Patients|FIWARE-Based Internet of Robotic Things (IoRT) Platform for Secure, Scalable, and Remote Clinical Monitoring of Neurodegenerative Patients]]
- **作者**: Ivana Ragusa, Pasquale Vitale, Lorenzo Rettori, Laura Fiorini, Antonio Ferritto, Stefania D'Agostini, Manuele Bonaccorsi, Erika Rovini, Filippo Cavallo
- **cs 子类**: cs.AI, cs.RO, cs.SE
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics, Security, Systems

#### 研究背景与动机

《FIWARE-Based Internet of Robotic Things (IoRT) Platform for Secure, Scalable, and Remote Clinical Monitoring of Neurodegenerative Patients》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The increasing prevalence of neurodegenerative diseases and the aging population demand innovative solutions for continuous patient monitoring and remote healthcare. This paper presents a FIWARE-based Internet of Robotic Things (IoRT) platform designed to enhance real-time patient monitoring, system interoperability, and data security. The proposed architecture integrates wearable sensors, telepresence robotics, and gesture recognition technologies within a modular, scalable, and privacy-preserving framework. The system leverages edge computing and event-driven communication to minimize latency, optimize bandwidth usage, and ensure efficient data exchange across heterogeneous medical devices. A series of virtual simulations replicating real-world healthcare scenarios were conducted to evaluate system performance, measuring key indicators such as latency, data retrieval efficiency, and scalability under stress conditions. Results demonstrate the platform's ability to support real-time monitoring with low latency and high reliability; however, performance degradation was observed under extreme workloads, indicating the need for further optimization. Future work will focus on enhancing scalability, integrating AI-driven predictive analytics, and deploying the platform in assisted living environments to validate its long-term usability and clinical impact. Keywords-FIWARE, Internet of Robotic Things (IoRT), remote monitoring, real-time systems, telemedicine, neurodegenerative diseases.

</details>

---

### [[20_Research/Papers/大模型/HROD_Hazard-Relevant_Out-of-Distribution_Detection_via_Semantic_Variable_Selection|HROD: Hazard-Relevant Out-of-Distribution Detection via Semantic Variable Selection]]

![[assets/2612.24829_figure.png|800]]

- **arXiv**: [2612.24829](https://arxiv.org/abs/2612.24829)
- **PDF**: https://arxiv.org/pdf/2612.24829
- **详细分析**: [[20_Research/Papers/大模型/HROD_Hazard-Relevant_Out-of-Distribution_Detection_via_Semantic_Variable_Selection|HROD: Hazard-Relevant Out-of-Distribution Detection via Semantic Variable Selection]]
- **作者**: Ryota Ozaki, Shreyas Kousik
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.1（加权：具身智能 0.3，大模型 0.3，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《HROD: Hazard-Relevant Out-of-Distribution Detection via Semantic Variable Selection》归入 机器人、大模型、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Out-of-distribution (OOD) detection based on safe expert data offers a way to identify potentially unsafe robot states without collecting hazardous demonstrations. However, conventional OOD detectors may respond to any detectable deviation from the expert-data distribution, including deviations unrelated to physical safety, thereby triggering unnecessary interventions. We propose a framework for preferentially detecting hazard-relevant OOD by using a vision-language model (VLM) to identify task-specific hazards and select the small subsets of observation variables needed to monitor them. For each identified hazard, the framework constructs a k-nearest-neighbor OOD detector from safe expert trajectories in the selected observation subspace and calibrates its threshold using conformal prediction. The VLM is used only offline, which avoids online inference latency, while the data-calibrated thresholds come with a statistical guarantee that limits false alarms when the robot operates as in the expert data. We evaluate the framework on simulated bulldozer bulk-pushing, excavator loading, and wheel loader load-carrying tasks. The proposed detectors preferentially detected OOD associated with physical hazards while reducing alarms on OOD confined to hazard-irrelevant variables. Website: https://hazard-relevant-ood-detection.github.io/.

</details>

---

### [[20_Research/Papers/具身智能/Plann3r_Predicting_Planning_Costs_Grounded_in_3D|Plann3r: Predicting Planning Costs Grounded in 3D]]

![[assets/2612.24826_figure.png|800]]

- **arXiv**: [2612.24826](https://arxiv.org/abs/2612.24826)
- **PDF**: https://arxiv.org/pdf/2612.24826
- **详细分析**: [[20_Research/Papers/具身智能/Plann3r_Predicting_Planning_Costs_Grounded_in_3D|Plann3r: Predicting Planning Costs Grounded in 3D]]
- **作者**: Aditya Vadali, Krish Pandya, Vansh Garg, Nishant Chandna, Dustin Craggs, Feras Dayoub, Madhava Krishna, Sourav Garg
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.4（加权：具身智能 0.9，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Plann3r: Predicting Planning Costs Grounded in 3D》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Planning paths or trajectories for robot navigation requires understanding scene geometry and traversability. Classic approaches rely on accurate 3D maps to define occupancy based planning costs. Learning-based alternatives predict planning costs either in terms of distance to goal or temporal distance between images. However, the former overfits to the scene layout and the latter lacks geometric understanding. Moreover, most of these methods estimate image-level scalar costs, which are not sufficiently informative to effectively guide the robot. In this paper, we propose Plann3r as a 3D grounded method to predict pixel-level planning costs in terms of geodesic distances for any given set of images with an arbitrary subgoal pixel. We integrate Plann3r within a navigation pipeline, dubbed VGGT-Nav, in two unique ways: the offline mapping cum global planning phase iteratively uses Plann3r to generate subgoals and reference image global costmaps; and in the execution phase Plann3r simultaneously performs localization and planning to generate local costmaps that directly condition a learnt control policy. We show that the proposed Plann3r and VGGT-Nav largely outperform baselines respectively on the planning and navigation tasks on an existing prior-traversal navigation benchmark. We further show real world demonstrations that highlight sim-to-real deployment. The code, models, and demos are publicly available at https://plann3r.github.io/.

</details>

---

### [[20_Research/Papers/具身智能/Smoke_Before_Fire_Sequential_VLA_Failure_Detection_for_Timely_Robot-Use_Agent_Intervention|Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention]]

![[assets/2612.24820_figure.png|800]]

- **arXiv**: [2612.24820](https://arxiv.org/abs/2612.24820)
- **PDF**: https://arxiv.org/pdf/2612.24820
- **详细分析**: [[20_Research/Papers/具身智能/Smoke_Before_Fire_Sequential_VLA_Failure_Detection_for_Timely_Robot-Use_Agent_Intervention|Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention]]
- **作者**: Guiyi Wu, Zhuzi Cheng, Siyuan Xu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.3（加权：具身智能 1.8，大模型 0.4，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：VLABench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Early failure detection for frozen vision-language-action (VLA) policies remains a key challenge for enabling timely intervention by upper-level robot-use agents (RUAs), as existing monitors rely on monotonic accumulation or time-varying conformal bands that drift or destabilize across unseen tasks. In contrast, sequential change-point detection naturally accumulates sustained anomalies while resetting after transient false scares. Motivated by this, we propose ReSET (Resetting Sequential Evidence Testing), a lightweight causal monitor that tracks ordered action-chunk evolution using only binary episode-level supervision. ReSET trains a three-branch relative sequence model with a length-normalized terminal objective and supermartingale regularization, and deploys the self-resetting Shiryaev-Roberts recursion with a constant threshold from inner leave-one-task-out calibration. Experiments across seven cohorts spanning three VLAs and three benchmarks show that one ReSET model per fold outperforms strong monitoring baselines in timeliness and stability, while triggering timely RUA takeover that substantially improves closed-loop recovery on alarmed episodes.

</details>

---

### [[20_Research/Papers/大模型/Breaking_the_Orchestration_Monoculture_Training_Generalizable_LLM_Agents_via_Multi-Orchestration_RL|Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL]]

![[assets/2612.24687_figure.png|800]]

- **arXiv**: [2612.24687](https://arxiv.org/abs/2612.24687)
- **PDF**: https://arxiv.org/pdf/2612.24687
- **详细分析**: [[20_Research/Papers/大模型/Breaking_the_Orchestration_Monoculture_Training_Generalizable_LLM_Agents_via_Multi-Orchestration_RL|Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL]]
- **作者**: Zijing Zhang, Xufang Luo, Zhiyuan He, Dongsheng Li, Yuqing Yang
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 世界模型
- **相关性评分**: 1.32（加权：大模型 0.8，强化学习 0.36，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL》归入 大模型、强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ALFWorld, AgentMORL, D-MORL, HotpotQA, MORL, PopQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) has become the dominant paradigm for training LLM-based agents on tool-use tasks, yet most existing work trains under a single fixed orchestration such as ReAct throughout the RL process. Orchestrations are not neutral wrappers: they encode distinct inductive biases in problem decomposition and tool use, yielding complementary task type specific strengths. This orchestration monoculture therefore prevents agents from learning jointly from diverse reasoning strategies and limits generalization across tasks. We therefore introduce Multi-Orchestration Reinforcement Learning (MORL), which jointly trains a shared policy over a fixed pool of structurally diverse orchestrations through independent per-orchestration GRPO groups. We further observe that the training value of an orchestration drifts as the policy's capability grows, so early winners may cap the long-run ceiling or even collapse, while complex orchestrations only pay off once the policy can exploit them. We further propose D-MORL, which uses Discounted-UCB (D-UCB) to efficiently select a subset of orchestrations. D-MORL reallocates rollout budget toward currently valuable orchestrations while keeping temporarily degraded or initially disadvantaged orchestrations recoverable through exploration. On seven Search QA benchmarks, MORL outperforms a rollout-matched single-orchestration baseline by 5.3 EM points on average, with notable gains on OOD multi-hop sets (+7.8 on Bamboogle, +5.7 on MuSiQue). It also achieves consistent improvements on ALFWorld and WebShop, demonstrating strong task generalizability and robust orchestration adaptability across model sizes and domains.

</details>

---

### [[20_Research/Papers/具身智能/Done_or_Gone_Wrong,_at_a_Glance_An_Online_Judge_for_Closed-Loop_Embodied_Agents|Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents]]

![[assets/2612.24607_figure.png|800]]

- **arXiv**: [2612.24607](https://arxiv.org/abs/2612.24607)
- **PDF**: https://arxiv.org/pdf/2612.24607
- **详细分析**: [[20_Research/Papers/具身智能/Done_or_Gone_Wrong,_at_a_Glance_An_Online_Judge_for_Closed-Loop_Embodied_Agents|Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents]]
- **作者**: Xudong Li, Wenqi Guo, Yingxiang Xu, Xueyuan Wei, Kaiwen Song, Xijie Yang, Junting Dong, Haoyu Guo, Chunhua Shen, Mulin Yu, Tao Lu
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 1.9（加权：具身智能 1.2，大模型 0.5，机器人 0.2）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：SuccessVQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Closed-loop embodied agents that pair a large VLM brain with low-level skills must continuously answer two online questions during execution: is the current subtask complete, and has something gone wrong? Invoking a frontier VLM brain for every check takes seconds or even minutes, failing in dynamic scenes requiring rapid responses. We present Glancer, a fast, policy-agnostic 4B online judge that unifies both checks under a single probabilistic interface, running at 29.0 ms per check (34.5 FPS) on one GPU via streaming inference acceleration. To overcome the scarcity of execution-monitoring data and enable cross-embodiment transfer, we curate a training corpus combining 2.8M subtask-completion queries across 11 robot and egocentric sources with over 50K temporally labeled failure events (more than 30x the scale of prior time-annotated failure datasets) and matched successful rollouts, alongside spatial, causal, and text-only judgment data. Across offline benchmarks, Glancer substantially outperforms frontier decision APIs, large open VLMs, and specialized robot reward models on both in-distribution and unseen robots and tasks without degrading general reasoning on average, and transfers zero-shot to real-robot rollouts with far fewer false alarms. In closed-loop deployment, it bridges slow high-level reasoning and rapid online reaction, delivering substantial gains in Code-as-Policy failure recovery and real-time dynamic manipulation where slow periodic checking fails, showing that fast, high-frequency visual monitoring is essential for reliable closed-loop embodied agents. We will release the model weights, failure dataset, evaluation suite, and accelerated inference code.

</details>

---

### [[20_Research/Papers/大模型/Guiding_Social_Norm_Formation_among_LLM_Agents_through_Agent-Based_Modeling|Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling]]

![[assets/2612.24593_figure.png|800]]

- **arXiv**: [2612.24593](https://arxiv.org/abs/2612.24593)
- **PDF**: https://arxiv.org/pdf/2612.24593
- **详细分析**: [[20_Research/Papers/大模型/Guiding_Social_Norm_Formation_among_LLM_Agents_through_Agent-Based_Modeling|Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling]]
- **作者**: Qiankun Zhong, Hiromu Yakura, Prateek Gupta, Thomas Eisenmann, Iyad Rahwan
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.2（加权：大模型 1.2）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

As artificial intelligence agents become embedded in social and organisational infrastructure, understanding how their collective behaviour emerges and whether cooperation can be sustained amid complex interactions becomes increasingly important. Human societies develop cooperative norms and behaviours through social learning, sanctioning, and communication. Building on that, we develop a theory-driven pipeline that combines an agent-based model (ABM) grounded in cultural evolutionary theory and organisational studies and LLM simulations to test how these mechanisms shape collective outcomes among artificial agents. In a common-pool resource game, ABMs identify ecological conditions that favor cooperation, while LLM simulations show that social learning and collective norm formation can support cooperation, providing mechanistic explanations for agents' normative beliefs and group behaviours beyond default behavioural tendencies of different models. We then apply the pipeline to a job-market signaling game, asking how social learning shapes technological competition. We find that LLM agents adapt their market-dependent strategies, and social learning facilitates this adaptation, although its effects diverge from ABMs in some LLMs. These experiments demonstrate how theory-driven ABMs can guide experimental design and interpretation of emergent LLM behaviours. Our findings also suggest social learning and norm formation as mechanisms for cooperative artificial societies.

</details>

---

### [[20_Research/Papers/大模型/MobiWeaver_A_Multi-Agent_Framework_for_Human_Mobility_Generation_with_Action-Level_Credit_Assignment|MobiWeaver: A Multi-Agent Framework for Human Mobility Generation with Action-Level Credit Assignment]]

![[assets/2612.24434_figure.png|800]]

- **arXiv**: [2612.24434](https://arxiv.org/abs/2612.24434)
- **PDF**: https://arxiv.org/pdf/2612.24434
- **详细分析**: [[20_Research/Papers/大模型/MobiWeaver_A_Multi-Agent_Framework_for_Human_Mobility_Generation_with_Action-Level_Credit_Assignment|MobiWeaver: A Multi-Agent Framework for Human Mobility Generation with Action-Level Credit Assignment]]
- **作者**: Yongyao Wang, Ziqi Miao, Xie Yu, Jingyuan Wang, Chao Li, Lijun Li
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习
- **相关性评分**: 1.1（加权：大模型 0.7，强化学习 0.4）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《MobiWeaver: A Multi-Agent Framework for Human Mobility Generation with Action-Level Credit Assignment》归入 大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Human mobility generation aims to synthesize realistic point-of-interest (POI) trajectories for individual users, which requires a model to capture both transferable mobility regularities and fine-grained POI decision processes. Existing Large Language Model (LLM) approaches typically use a single policy to jointly optimize these two objectives, potentially causing gradient conflicts. Meanwhile, standard rollout-level reinforcement learning overlooks the heterogeneity of POI decisions, thereby introducing noisy credit signals. To address this challenge, we propose MobiWeaver, a hierarchical multi-agent framework for human mobility generation. MobiWeaver decomposes generation into a city-agnostic planner that predicts coarse itineraries and a tool-augmented searcher that grounds these itineraries to concrete trajectories. To stabilize training, we further introduce Tool-Anchored Credit Policy Optimization (TACPO). TACPO localizes POI-related action tokens and converts rollout-level advantage into action-level credit signals using effectiveness-aware and position-aware advantage rescaling. TACPO protects valuable search actions from downstream failures and emphasizes early decisions that anchor subsequent mobility generation. Experiments on three held-out cities show that MobiWeaver achieves the best performance across five JSD metrics and reduces the average JSD by 16.59% relative to the second-best baseline for each city-metric pair.

</details>

---

### [[20_Research/Papers/强化学习/The_Fidelity-Resolution_Principle_When_Fine-Grained_Credit_Helps_or_Hurts_Reinforcement_Learning|The Fidelity-Resolution Principle: When Fine-Grained Credit Helps or Hurts Reinforcement Learning]]

![[assets/2612.24328_figure.png|800]]

- **arXiv**: [2612.24328](https://arxiv.org/abs/2612.24328)
- **PDF**: https://arxiv.org/pdf/2612.24328
- **详细分析**: [[20_Research/Papers/强化学习/The_Fidelity-Resolution_Principle_When_Fine-Grained_Credit_Helps_or_Hurts_Reinforcement_Learning|The Fidelity-Resolution Principle: When Fine-Grained Credit Helps or Hurts Reinforcement Learning]]
- **作者**: Giuseppe Ettorre, Cosimo Galeone, Anna Ettorre, Minsu Park, Daniele Ligorio
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.37（加权：大模型 0.25，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《The Fidelity-Resolution Principle: When Fine-Grained Credit Helps or Hurts Reinforcement Learning》归入 强化学习、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning for reasoning models and agents increasingly assigns credit at fine temporal resolutions, assuming denser feedback accelerates learning. We show that this advantage depends on the fidelity of the value estimator at the resolution of credit assignment, and that no universal accuracy threshold determines when finer credit helps: errors with identical correlations to true transition values can have different structures, and the structure decides whether it helps. In controlled MDPs, the advantage of localized credit reverses as transition-value fidelity $ρ_{ΔV}$ decreases; at $ρ_{ΔV}=0.05$ it is significantly worse than critic-free outcome-level training in all eight environments. Two properties of the error, not captured by correlation, govern this reversal. Persistence: errors fixed throughout training do not average away and can bias the gradient. Structure: errors shared across states the estimator treats alike nearly double the fidelity fine-grained credit needs to pay off ($ρ_{ΔV}\approx0.39$ to $0.77$). Using the GAE parameter $λ$ as the resolution dial, the optimal $λ$ shifts toward coarser credit as fidelity decreases in all eight environments; below the crossover, even coarse credit fails to beat critic-free training. On mathematical reasoning, a learned critic with state-value correlation 0.52 reaches a transition-value correlation of only 0.106 (95% CI [-0.004, 0.213]), a point estimate below the crossover range. Broad Monte Carlo branching needs 3.2-29.7 times as many interactions as critic-free training to reach the same performance in stochastic tabular worlds. Credit resolution should not exceed the fidelity the estimator can support at that resolution. The admissible resolution depends not on accuracy alone, but on the structure and persistence of the error and on the method it is compared against.

</details>

---

### [[20_Research/Papers/具身智能/Orderbench_A_Unified_Benchmark_for_Temporal_and_Causal_Reasoning_Across_Multimodal,_World-Model,_and_Embodied_AI_Systems|Orderbench: A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI Systems]]

![[assets/2612.24283_figure.png|800]]

- **arXiv**: [2612.24283](https://arxiv.org/abs/2612.24283)
- **PDF**: https://arxiv.org/pdf/2612.24283
- **详细分析**: [[20_Research/Papers/具身智能/Orderbench_A_Unified_Benchmark_for_Temporal_and_Causal_Reasoning_Across_Multimodal,_World-Model,_and_Embodied_AI_Systems|Orderbench: A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI Systems]]
- **作者**: Wanfang Yang, Zechen Bai, Weiming Han, Zijian Zhang, Rui Yan, Fuwei Zhang, Min Li, Alex Jinpeng Wang
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人, 世界模型
- **相关性评分**: 3.7（加权：具身智能 2.7，大模型 0.4，世界模型 0.2，机器人 0.4）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Orderbench: A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI Systems》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：M4Bench, MANTIS-Eval, MMBench, MVBench, MuirBench, MultiNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Intelligent systems that operate in the real world, whether generating future predictions, executing embodied instructions, or interpreting complex visual scenes, share a common prerequisite: the ability to reason about when and why events occur. Despite this shared dependency, multimodal large language models (MLLMs), world models, and vision-language-action systems (VLAs) have historically been evaluated in isolation, with no unified framework for exposing their common limitations in temporal reasoning and event progression understanding. We introduce Orderbench, which identifies temporal ordering as a natural intersection across these model families and enables task-aligned evaluation under a shared event-centric data foundation. Orderbench adapts this foundation to each model family's strengths: frame ranking for MLLMs, task progress estimation for VLAs, and future-frame prediction for world models. The resulting benchmark contains 4,000 event sequences spanning the Daily Life and Robot domains. Extensive experiments show that even advanced models struggle substantially: in the two ordering-based protocols, the best performance remains below 40% accuracy, with gaps of approximately 10-20 percentage points between daily and robotic scenarios. We further investigate training-free contextual and reasoning strategies, together with supervised fine-tuning. The results show that structured context and explicit relational reasoning yield modest gains, while supervised adaptation more clearly improves complete-sequence recovery. We believe Orderbench will support future research on temporally robust and causally aware world models and embodied AI systems.

</details>

---

### [[20_Research/Papers/具身智能/Internalizing_Sensorimotor_Foresight_Without_Goal_Images_Brain-Inspired_Goal-Free_Predictive_JEPA_Approaches_Calibrated_Visual_Subgoal_Ceili|Internalizing Sensorimotor Foresight Without Goal Images: Brain-Inspired Goal-Free Predictive JEPA Approaches Calibrated Visual Subgoal Ceilings]]

![[assets/2612.24257_figure.png|800]]

- **arXiv**: [2612.24257](https://arxiv.org/abs/2612.24257)
- **PDF**: https://arxiv.org/pdf/2612.24257
- **详细分析**: [[20_Research/Papers/具身智能/Internalizing_Sensorimotor_Foresight_Without_Goal_Images_Brain-Inspired_Goal-Free_Predictive_JEPA_Approaches_Calibrated_Visual_Subgoal_Ceili|Internalizing Sensorimotor Foresight Without Goal Images: Brain-Inspired Goal-Free Predictive JEPA Approaches Calibrated Visual Subgoal Ceilings]]
- **作者**: Tim Yu, Lin Xuhan, Senhua Zhu, Siyuan Nong, Pengcheng Yu
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.2（加权：具身智能 0.9，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《Internalizing Sensorimotor Foresight Without Goal Images: Brain-Inspired Goal-Free Predictive JEPA Approaches Calibrated Visual Subgoal Ceilings》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Explicit visual subgoal conditioning improves multi-stage vision-language-action (VLA) manipulation over global language alone, yet retrieving or generating goal images at deployment adds latency, causes stage-switch encoding spikes, and degrades under layout drift. Inspired by biological sensorimotor control, we pair top-down prefrontal stage framing with internalized predictive coding so skilled action proceeds without online goal templates. Across 24 simulated RoboMemArena tasks (seed 42, paired evaluation), we test how closely goal-free internalized foresight approaches calibrated visual-subgoal ceilings on $π_{0.5}$. From global-only $π_{0.5}$ (Pure, 18.75% on the 480-case subset; 19.25% historical baseline), zero-parameter stage prompt structuring (Stage-Text) lifts goal-free execution to 34.12% ($N=2,400$). Keeping the PaliGemma prefix strictly goal-free ($B=[V,T]$), we append 16 block-causal prospective queries ($B\to F\to A$, Foresight-JEPA) trained only to forecast offline $t+10$ frozen V-JEPA 2-AC latents via a decoder discarded at rollout. Over 2,400 matched starts, goal-free Foresight-JEPA reaches 39.29% terminal success (63.96% stage completion), beating Stage-Text by +5.17 pp ([+3.25, +7.08], 17/2/5 tasks; +7.71 pp on 1,440 same-device starts) and static-image foresight (Foresight-SigLIP, 34.96%) by +4.33 pp ([+2.46, +6.17]), at 54.44 ms (18.37 Hz) with zero query overhead. Auditing four oracle-goal controls (RGB, RGB-L2, Pooled, Full) exposes a ~190x token-norm confound (197.92 vs. 1.06): per-token $\ell_2$ divisive normalization (RGB-L2) alone captures +9.58 pp to reach 41.83%, while pooling (42.04%) and visible-goal autoencoding (Full, 42.88%, +1.04 pp) add no reliable gain. Against RGB-L2, Foresight-JEPA retains 93.9% of terminal success (-2.54 pp overall; -2.15 pp same-device), runs 10.9% faster, and eliminates the 73.57 ms stage-change spike.

</details>

---

### [[20_Research/Papers/机器人/ARISE_Rehearsing_Robot_Actions_with_a_Self-Evolving_Stage-Structured_Skill_Tree|ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree]]

![[assets/2612.24235_figure.png|800]]

- **arXiv**: [2612.24235](https://arxiv.org/abs/2612.24235)
- **PDF**: https://arxiv.org/pdf/2612.24235
- **详细分析**: [[20_Research/Papers/机器人/ARISE_Rehearsing_Robot_Actions_with_a_Self-Evolving_Stage-Structured_Skill_Tree|ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree]]
- **作者**: Mu Huang, Yubin Hu, Liangjun Xing, Kerui Ren, Tao Lu, Bo Dai, Yinghao Xu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent agentic manipulation systems pair pretrained robot policies with vision-language models (VLMs) for high-level planning and failure recovery. However, even with accurate planning, execution remains bottlenecked by imprecise action proposals causing irreversible failures beyond post-hoc intervention. In this work, we propose ARISE (Action Rehearsal with Iterative Stage-wise Evolution), in which a VLM inspects each proposed tool-center-point (TCP) trajectory before execution. Using images and on-demand 3D point queries, the VLM assesses the trajectory's expected physical consequences and decides whether to execute it unchanged or revise it. To guide rehearsal, we organize natural-language instructions into a stage-structured skill tree that shares physical stage modules across tasks, specifying what to check, how to revise proposed motions, and when each stage is complete. ARISE automatically builds and evolves this tree from logged rollouts via offline recursive self-improvement (RSI), attributing failures to their causal stages, consolidating recurring corrections into shared modules, and selectively validating revisions before retaining them. After three RSI rounds, ARISE improves frozen $π_{0.5}$ on RoboTwin 2.0 Hard to 94.2% (+17.4 pp) and InternW0-$Δ$ on RoboDojo to 58.1% (+34.1 pp), while maintaining a skill tree with only 42% of the words in equivalent flat per-task prompts. The evolved skill tree also transfers zero-shot to unseen action sources, lifting LingBot-VLA2 to 96.0% on RoboTwin and even a frontier VLM (GPT-6.2) from 3/10 under direct control to 10/10 when rehearsing its own action proposals on a physical Franka FR3.

</details>

---

### [[20_Research/Papers/具身智能/Towards_Continually_Adaptable_and_Physically_Grounded_Motion_Agents_for_Extended_Reality|Towards Continually Adaptable and Physically Grounded Motion Agents for Extended Reality]]

![[assets/2612.24210_figure.png|800]]

- **arXiv**: [2612.24210](https://arxiv.org/abs/2612.24210)
- **PDF**: https://arxiv.org/pdf/2612.24210
- **详细分析**: [[20_Research/Papers/具身智能/Towards_Continually_Adaptable_and_Physically_Grounded_Motion_Agents_for_Extended_Reality|Towards Continually Adaptable and Physically Grounded Motion Agents for Extended Reality]]
- **作者**: Gabriele Bleser-Taetz, Florian Simroth, Janki Dodiya, Armin Grasnick, Bertram Taetz
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.2（加权：具身智能 0.9，大模型 0.8，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Towards Continually Adaptable and Physically Grounded Motion Agents for Extended Reality》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：QuestEnvSim, QuestSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied agents in extended reality (XR) should be able to understand and generate movement, respond to complex requests, and acquire new skills from demonstrations. We propose (1) a modular target architecture connecting multimodal capture, an XR application with a reasoning-enabled motion-language AI core, and embodied output, and (2) a demonstration-based personalization workflow for extending the AI core with new motion skills. Building on Motion-Agent, the AI core combines a reasoning model with a motion-language model for motion-to-text and text-to-motion. An initial offline implementation connects kinematic capture and text input to a HumanML3D-pretrained Motion-Agent and a Unity application through the SMPL-X model, supporting general motion classes represented in the training data. Applying the personalization workflow to six recorded Pilates exercises (released as a dataset) exposed a bottleneck before expert training: Motion-Agent's discrete motion representation failed to preserve exercise-specific kinematic details. Exploratory retargeting and physics-based execution tests with recorded demonstrations on a simulated humanoid provide a first step toward physical embodiment, also relevant for humanoid robots. Previous benchmark results support the continual-learning component separately, while end-to-end skill acquisition remains open. These findings motivate investigating continuous motion representations and completing the demonstration-to-deployment learning loop.

</details>

---

### [[20_Research/Papers/大模型/Coordinated_Participatory_Sensing_in_Cities_through_Large_Language_Model_Agents|Coordinated Participatory Sensing in Cities through Large Language Model Agents]]

![[assets/2612.23952_figure.png|800]]

- **arXiv**: [2612.23952](https://arxiv.org/abs/2612.23952)
- **PDF**: https://arxiv.org/pdf/2612.23952
- **详细分析**: [[20_Research/Papers/大模型/Coordinated_Participatory_Sensing_in_Cities_through_Large_Language_Model_Agents|Coordinated Participatory Sensing in Cities through Large Language Model Agents]]
- **作者**: Xusen Guo, Mingxing Peng, Hai Yang, Fan Zhang, Flora Salim, Jun Ma, Yuxuan Liang
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.4（加权：大模型 1.4）
- **关联关键词**: LLM, Agent, Systems

#### 研究背景与动机

《Coordinated Participatory Sensing in Cities through Large Language Model Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Participatory sensing can extend urban observation beyond fixed monitoring infrastructure, but coordinating sensing needs with distributed participant mobility under changing urban conditions remains challenging. We present CoSense, a framework for participatory sensing in cities, using role-specific large language model (LLM) agents to coordinate route generation, participant recruitment, and plan adaptation under explicit mobility and environmental constraints. We evaluate CoSense in mobility-grounded simulations using vehicle and bicycle-sharing data from five cities. Across three task scales, the framework improves coverage utility by 6.8--16.9% over comparison methods, with clearer gains in medium and large settings. Cross-city analyses indicate spatial coverage gains depend on available mobility opportunities, while repeated-task experiments reveal differences between recruitment balance and participant travel burden. CoSense also adapts feasible sensing plans to changing participant availability, route constraints and sensing priorities. These results suggest that LLM-agent coordination can support responsive participatory sensing by aligning system-level objectives with heterogeneous participant mobility.

</details>

---

### [[20_Research/Papers/强化学习/INVAR_Randomization-Invariant_Visual_Representations_for_Zero-Shot_Sim-to-Real|INVAR: Randomization-Invariant Visual Representations for Zero-Shot Sim-to-Real]]

![[assets/2612.23888_figure.png|800]]

- **arXiv**: [2612.23888](https://arxiv.org/abs/2612.23888)
- **PDF**: https://arxiv.org/pdf/2612.23888
- **详细分析**: [[20_Research/Papers/强化学习/INVAR_Randomization-Invariant_Visual_Representations_for_Zero-Shot_Sim-to-Real|INVAR: Randomization-Invariant Visual Representations for Zero-Shot Sim-to-Real]]
- **作者**: Sunshine Jiang, Shuo Cheng, Francois Robert Hogan, Matthew Chang, Tingfan Wu, Jitendra Malik, Karen Liu, Nur Muhammad Mahi Shafiullah, Akash Sharma
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《INVAR: Randomization-Invariant Visual Representations for Zero-Shot Sim-to-Real》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humans know to act consistently across real and simulated environments because they can abstract away visual appearance to what matters for the task. Can robots achieve similar visual invariance? We present INVAR, a visual representation for zero-shot sim-to-real transfer. While classic sim-to-real methods rely on task-specific domain randomization (DR) to train visual encoders and action policies, INVAR distills diverse simulation randomizations into an invariant visual encoder that is self-supervised and scalable. It leverages self-distillation over an unlabeled corpus of simulated play data and robot rollouts without requiring real-world images during representation learning. A policy trained purely on nominal simulation data with a frozen INVAR encoder transfers zero-shot to the real world. INVAR nearly doubles the success rate of identical policies built on state-of-the-art pretrained encoders trained with standard DR, across both dexterous manipulation (0.61 vs. 0.30 mean success) and parallel-gripper manipulation (0.65 vs. 0.32). These results demonstrate that decoupling visual invariance into a task-agnostic encoder unlocks scalable, zero-shot sim-to-real transfer, similar to humans. Our website is available at https://xinyunsunshine.github.io/INVAR/.

</details>

---

### [[20_Research/Papers/大模型/TraceGym_Failure-Driven_Environment_Synthesis_for_Training_Terminal_Agents|TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents]]

![[assets/2612.23755_first_page.png|800]]

- **arXiv**: [2612.23755](https://arxiv.org/abs/2612.23755)
- **PDF**: https://arxiv.org/pdf/2612.23755
- **详细分析**: [[20_Research/Papers/大模型/TraceGym_Failure-Driven_Environment_Synthesis_for_Training_Terminal_Agents|TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents]]
- **作者**: Dingjie Song, Yutong Dai, Kai Mei, Lichao Sun, Zeyuan Chen, Ran Xu
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 世界模型
- **相关性评分**: 1.27（加权：大模型 0.75，强化学习 0.36，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents》归入 大模型、强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：CodeGym, SkillRL, Terminal-Bench, TerminalWorld, TraceGym, WebRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

LLM agents are increasingly used to solve tasks in terminal environments, yet they still make frequent mistakes. These failures are a valuable learning signal, because the same kinds of errors, such as declaring success without checking the output, recur across otherwise unrelated tasks. Prior work uses such failures as feedback at inference time, fine-tunes on corrected trajectories, or synthesizes new tasks around the capability that failed. However, none of them makes the agent revisit the situation in which it erred and learn to act correctly there. We introduce TraceGym, a fully automated pipeline that turns an agent's failures into executable training environments, each placing the agent back in a situation where it made a wrong decision so that it can learn the right one. It has three stages. Failure diagnosis distills the agent's errors into failure contracts, reusable specifications of a wrong decision and its correct alternative. Environment synthesis recreates each contract in tasks drawn from a separate training pool, through a minimal change that leaves the task's objective and verifier intact. Training then uses this existing verifier as the only reward, so no new reward design is needed. From failures of Qwen3.6-27B on Terminal-Bench 2.1 and a task pool disjoint from the benchmark, TraceGym produces 225 training environments. Training the same model on these environments, without teacher demonstrations, raises its Terminal-Bench 2.1 success from 48.8% to 56.2%, above the 50.3% of reinforcement learning on the same pool evaluated under the same protocol. On TerminalWorld-Verified, an out-of-distribution benchmark, success rises from 44.5% to 50.0%, and Qwen3.5-4B, a model whose failures were not used, also improves on both benchmarks.

</details>

---

### [[20_Research/Papers/具身智能/Lumo-2-PT_Post-Training_Lumo-2_for_Fine-Grained_Language_Control|Lumo-2-PT: Post-Training Lumo-2 for Fine-Grained Language Control]]

![[assets/2612.23741_figure.png|800]]

- **arXiv**: [2612.23741](https://arxiv.org/abs/2612.23741)
- **PDF**: https://arxiv.org/pdf/2612.23741
- **详细分析**: [[20_Research/Papers/具身智能/Lumo-2-PT_Post-Training_Lumo-2_for_Fine-Grained_Language_Control|Lumo-2-PT: Post-Training Lumo-2 for Fine-Grained Language Control]]
- **作者**: Yongxin Zhang, Xiaodong Ma, Shuai Song, Yipeng Liu, Zihao Zhan, Songyan Guo, Yongji Fu, Yuhao Wang, Cai Liang, Jie Lai, Peng Sun
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.7（加权：具身智能 0.9，大模型 0.3，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Lumo-2-PT: Post-Training Lumo-2 for Fine-Grained Language Control》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：FluxVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We present Lumo-2-PT (PT stands for post-training), a vision-language-action (VLA) policy that follows fine-grained manipulation instructions one movement at a time. A human can specify the gripper, object and destination for the next movement in fine-grained natural language, e.g., "Use the left gripper to place the held black can on the right side of the middle layer of the black storage rack." Moreover, a large language model (LLM) planner can use the same interface to direct the robot over a longer task. Post-training a VLA to follow such instructions reliably is challenging. Fine-tuning on pooled demonstrations can improve one skill while a previously learned grasp gets forgotten. To address these difficulties, we use verbs and verb phrases as action-type labels for individual movements in 356 hours of teleoperated demonstrations on the Astribot S1. A bandit adjusts the sampling probability of each of 15 action-types based on its validation loss. Compared with fixed sampling, the bandit lowers validation loss both on average and for most individual action-types. We apply this post-training recipe to Lumo-2 and $π_{0.5}$ on the same dataset to obtain Lumo-2-PT and $π_{0.5}$-SFT, respectively. Both on the physical Astribot S1 and in simulation, Lumo-2-PT achieves a higher overall success rate than pretrained Lumo-2 in following fine-grained instructions. On the physical robot, Lumo-2-PT also outperforms $π_{0.5}$-SFT on both individual commands and human-written command sequences. We further demonstrate that Lumo-2-PT can serve as the execution policy for an LLM planner on a long-horizon shelving task. Given a high-level goal, GPT-6.1 Sol plans a sequence of object transfers, and Lumo-2-PT executes the fine-grained instructions for each transfer.

</details>

---

### [[20_Research/Papers/大模型/ReScope-H_Breakpoint-Driven_Minimal-Disruption_Plan_Repair_for_Heterogeneous_Multi-Robot_Collaboration|ReScope-H: Breakpoint-Driven Minimal-Disruption Plan Repair for Heterogeneous Multi-Robot Collaboration]]

![[assets/2612.23704_figure.png|800]]

- **arXiv**: [2612.23704](https://arxiv.org/abs/2612.23704)
- **PDF**: https://arxiv.org/pdf/2612.23704
- **详细分析**: [[20_Research/Papers/大模型/ReScope-H_Breakpoint-Driven_Minimal-Disruption_Plan_Repair_for_Heterogeneous_Multi-Robot_Collaboration|ReScope-H: Breakpoint-Driven Minimal-Disruption Plan Repair for Heterogeneous Multi-Robot Collaboration]]
- **作者**: Qinglin Li, Xianqiang Zhu, Xueqin Huang, Yuechao Zang, Cheng Zhu, Sheng Zhang, Qiangzhen Zhang
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: LLM, Robotics

#### 研究背景与动机

《ReScope-H: Breakpoint-Driven Minimal-Disruption Plan Repair for Heterogeneous Multi-Robot Collaboration》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Heterogeneous multi-robot teams frequently fail during long-horizon execution when local physical disturbances, such as partially closed doors, blocked single-lane corridors, or posture-dependent clearance violations, break nominal plan preconditions. Static symbolic planners ignore how doorway geometry and arm posture jointly govern traversability, whereas unconstrained LLM planners lack explicit impact boundaries and often resort to costly global replanning or prolonged trial-and-error after minor faults. We present ReScope-H, a breakpoint-driven plan repair framework that separates deterministic impact bounding from bounded LLM patch generation. ReScope-H couples symbolic preconditions with posture-dependent geometric feasibility and distinguishes confirmed failures from unverified states through bounded active observation. Once a breakpoint is confirmed, it uses the plan dependency graph to bound the causal side effects of both the failure and candidate patches, escalating from local recovery to global replanning under an independent verifier that enforces symbolic soundness, geometric feasibility, and preservation of unaffected commitments. Evaluated across 3 buildings, 4 heterogeneous robots, and 82 long-horizon tasks spanning 902 closed-loop physics episodes, ReScope-H reaches 67.2% success on single-breakpoint tasks and achieves the highest overall success at 57.3%, significantly outperforming classical STRIPS replanning, global-replanning, and open-loop baselines while matching or exceeding reactive LLM baselines with 2.9 to 6.0 times fewer LLM calls and a 3.3-fold reduction in step-normalized physical violations.

</details>

---

### [[20_Research/Papers/强化学习/CrossDICE_Cross-Domain_Offline_Reinforcement_Learning_via_Stationary_Distribution_Correction_Estimation|CrossDICE: Cross-Domain Offline Reinforcement Learning via Stationary Distribution Correction Estimation]]

![[assets/2612.23656_first_page.png|800]]

- **arXiv**: [2612.23656](https://arxiv.org/abs/2612.23656)
- **PDF**: https://arxiv.org/pdf/2612.23656
- **详细分析**: [[20_Research/Papers/强化学习/CrossDICE_Cross-Domain_Offline_Reinforcement_Learning_via_Stationary_Distribution_Correction_Estimation|CrossDICE: Cross-Domain Offline Reinforcement Learning via Stationary Distribution Correction Estimation]]
- **作者**: Quang Anh Pham, Tien Anh Mai, Akshat Kumar
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《CrossDICE: Cross-Domain Offline Reinforcement Learning via Stationary Distribution Correction Estimation》归入 强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ODRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Cross-domain offline reinforcement learning (RL) improves policy learning in a data-limited target domain by leveraging offline data from a source domain with different transition dynamics. However, directly combining data from the two domains can introduce biased Bellman updates and lead to negative transfer. Existing methods typically address this through reward modification, and source-data filtering, but these correction mechanisms are often designed separately from the underlying offline RL objective. In contrast, we propose CrossDICE, a principled formulation that derives reward, data corrections directly from the target-domain offline RL objective. We first formulate CrossDICE as an optimization over stateaction visitation distributions under Bellman flow constraints, then derive an equivalent dual formulation. This reformulation has several benefits (a) it allows in-sample value-learning objective over source and target datasets; (b) it introduces closed-form reward corrections for source-target visitation mismatch, and transition-density-ratio weights that correct source-domain Bellman backups toward their target-domain counterpart. Thus, CrossDICE derives soft corrections directly aligned with the target-domain objective, rather than decoupled penalties or hard filtering. Extensive experiments across a broad range of cross-domain benchmarks demonstrate that CrossDICE outperforms state-of-the-art methods.

</details>

---

### [[20_Research/Papers/大模型/Collaborative_Autonomy_under_Limited_Communication_Planning,_Reasoning,_and_Multi-Agent_Coordination|Collaborative Autonomy under Limited Communication: Planning, Reasoning, and Multi-Agent Coordination]]

![[assets/2612.23458_figure.png|800]]

- **arXiv**: [2612.23458](https://arxiv.org/abs/2612.23458)
- **PDF**: https://arxiv.org/pdf/2612.23458
- **详细分析**: [[20_Research/Papers/大模型/Collaborative_Autonomy_under_Limited_Communication_Planning,_Reasoning,_and_Multi-Agent_Coordination|Collaborative Autonomy under Limited Communication: Planning, Reasoning, and Multi-Agent Coordination]]
- **作者**: Liangqi Yuan, Jonah McFadden, Stanislav Ponomarev, Christopher G. Brinton
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型, 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，大模型 0.6，机器人 0.5）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Collaborative Autonomy under Limited Communication: Planning, Reasoning, and Multi-Agent Coordination》归入 大模型、机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Teams of unmanned aerial vehicles (UAVs), ground robots, and autonomous vehicles increasingly undertake missions that no single agent can complete. Such teams traditionally follow plans built within expert-defined constraints and rely on communication to stay coordinated. In remote or disaster-stricken areas, however, link outages are common, and because the mission cannot wait, each agent must act without knowledge of the current tasks and findings of its teammates. Large language models (LLMs) can reason about much of this missing information, yet physical actions (e.g., a UAV entering restricted airspace) are irreversible and must satisfy the constraints before execution. This paper examines collaborative autonomy under limited communication through three capabilities: (i) planning within the constraints, (ii) reasoning about missing information, and (iii) coordination across link outages. We propose SPARTAN (Shared Planning And Reasoning for Teams Across Networks), in which an LLM reasons about teammates' tasks and the environment to fill in the missing information, while a hierarchical task planner keeps every action within the constraints. Agents coordinate through task-level messages of only a few tens of bits, and LLM reasoning takes their place during link outages, making communication and reasoning interchangeable sources of knowledge for each agent. In a multi-UAV search-and-rescue case study, SPARTAN is 2.7$\times$ faster than a task planner without links and sends 30.1$\times$ less data than an LLM agent. Finally, we outline future research directions in adapting beyond expert knowledge and scaling collaborative autonomy across space and time.

</details>

---

### [[20_Research/Papers/大模型/Scalable_Runtime_Safety_Enforcement_for_Tool-Using_LLM_Agents_via_Learned_Safety_Games|Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games]]

![[assets/2612.23339_figure.png|800]]

- **arXiv**: [2612.23339](https://arxiv.org/abs/2612.23339)
- **PDF**: https://arxiv.org/pdf/2612.23339
- **详细分析**: [[20_Research/Papers/大模型/Scalable_Runtime_Safety_Enforcement_for_Tool-Using_LLM_Agents_via_Learned_Safety_Games|Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games]]
- **作者**: Ruiyang Xu, Shimeng Dai, Xinyu Qiu, Chuhong Xu, Bo Su, Ziyao Chen
- **cs 子类**: cs.AI, cs.CR, cs.LG, cs.SE
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 世界模型
- **相关性评分**: 1.62（加权：大模型 1.1，强化学习 0.36，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games》归入 大模型、强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact model checking face state-space explosion. We propose a scalable runtime shielding framework that formulates tool-call enforcement as a two-player safety game and learns intervention strategies through self-play and policy/value-guided Monte Carlo tree search. On AgentDojo with a live open-weight LLM agent, our shield reduces in-distribution attack success from 24.2% to 0.0%, with protection comparable to a probabilistic-monitoring baseline and more stable results than model-free reinforcement learning in the tested seeds. In controlled scaling experiments, exact graph analysis exceeds a preset 60-second budget beyond six million reachable states; learned-shield inference remains around 230 us per decision, excluding training and other deployment overhead. We further show that specification-free safety policies generalize to unseen attacks, with domain-dependent trade-offs between protection and benign task utility. These results demonstrate a practical approach to scalable runtime monitoring and enforcement for autonomous, tool-using software systems.

</details>

---

### [[20_Research/Papers/具身智能/CapabilityBench_A_Persistent-Life_Benchmark_for_Embodied_Agent_Capabilities|CapabilityBench: A Persistent-Life Benchmark for Embodied Agent Capabilities]]

![[assets/2612.23203_figure.png|800]]

- **arXiv**: [2612.23203](https://arxiv.org/abs/2612.23203)
- **PDF**: https://arxiv.org/pdf/2612.23203
- **详细分析**: [[20_Research/Papers/具身智能/CapabilityBench_A_Persistent-Life_Benchmark_for_Embodied_Agent_Capabilities|CapabilityBench: A Persistent-Life Benchmark for Embodied Agent Capabilities]]
- **作者**: Anatoly Onishchenko, Alexander Borodin, Aleksandr I. Panov, Alexey K. Kovalev
- **cs 子类**: cs.AI, cs.CL, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.65（加权：具身智能 1.5，大模型 0.65，机器人 0.5）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《CapabilityBench: A Persistent-Life Benchmark for Embodied Agent Capabilities》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：CapabilityBench, EvoEmpirBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Deploying LLM-driven embodied agents in real homes requires more than following one-shot instructions in a clean-slate simulation: a useful household robot has to remember what happened earlier, react to a world that keeps changing around it, and act at the right moment in continuous time. Existing embodied benchmarks rarely stress these aspects, situating agents in static environments where each task is solvable in isolation, independent of any prior interaction. To close this gap, we introduce LivingGrid, a grid-based days-long household simulator in which the world evolves through autonomous dynamics and the daily routines of human agents, running before, during, and after any robot task. On top of LivingGrid we build CapabilityBench, a lifelong benchmark of 23 scenarios spanning four capability clusters essential for real deployment: Foundational short and long-horizon manipulation, Memory across temporal gaps, Dynamic online adaptation to a changing world, and Temporal time- and event-conditioned action. We assess how well strong existing methods such as SayPlan, LookPlanGraph, AutoGPT+P, and ReAct with memory mechanisms meet these demands. Code and data are publicly available at https://github.com/CognitiveAISystems/CapabilityBench

</details>

---

### [[20_Research/Papers/具身智能/FleetAlign_Aligning_Embodied_Multi-Agent_Systems_against_Compounding_Gray_Failure|FleetAlign: Aligning Embodied Multi-Agent Systems against Compounding Gray Failure]]

![[assets/2612.23083_first_page.png|800]]

- **arXiv**: [2612.23083](https://arxiv.org/abs/2612.23083)
- **PDF**: https://arxiv.org/pdf/2612.23083
- **详细分析**: [[20_Research/Papers/具身智能/FleetAlign_Aligning_Embodied_Multi-Agent_Systems_against_Compounding_Gray_Failure|FleetAlign: Aligning Embodied Multi-Agent Systems against Compounding Gray Failure]]
- **作者**: Wonyong Jeong, Sowon Kim, Gunhee Kim
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 世界模型
- **相关性评分**: 2.1（加权：具身智能 1.2，大模型 0.5，世界模型 0.4）
- **关联关键词**: Multimodal, Agent, EmbodiedAI

#### 研究背景与动机

《FleetAlign: Aligning Embodied Multi-Agent Systems against Compounding Gray Failure》归入 具身智能、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：CGF-Bench, CheckVLA, SuccessVQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-Agent Systems (MAS), widely studied with language-model agents, are increasingly extending to embodied agents that collaborate toward a shared goal. In these systems, agents hand off physical work, and each agent builds on the state left by its predecessors. Small errors in the resulting physical states can persist across handovers and compound through subsequent work, jeopardizing the shared goal. We term this error propagation across successive handovers Compounding Gray Failure (CGF), as errors can remain undetected even when an agent considers its own work complete. Preventing CGF is particularly challenging in real-world online scenarios, where unknown future inputs make downstream feasibility difficult to assess using geometric algorithms or predefined geometric checks alone. Existing approaches use vision-language models and world models to assess completed work, monitor execution, or predict immediate action outcomes; these checks can detect local errors yet overlook how seemingly acceptable outputs compromise downstream work. Moreover, practical deployments may combine agents from different vendors accessible only as black boxes, limiting approaches that require inspecting or modifying the agents' internal models. We therefore introduce FleetAlign, a method that aligns black-box agents' decisions with the shared goal by planning across handovers under uncertainty about future inputs. It estimates whether choices keep the acting role's remaining work attainable and, when needed, compares rollouts over sampled future inputs using a world model predicting next states and violation probabilities. We also introduce CGF-Bench, a benchmark for evaluating error propagation across online physical handovers among embodied agents, and demonstrate that FleetAlign achieves lower mean CGF and task failure degree than all evaluated baselines at larger handover scales.

</details>

---

### [[20_Research/Papers/机器人/Autonomous_Intracardiac_Echocardiography_View_Acquisition_by_Closed-loop_Robotic_Control_from_Catheter-tip_Ultrasound|Autonomous Intracardiac Echocardiography View Acquisition by Closed-loop Robotic Control from Catheter-tip Ultrasound]]

![[assets/2612.23042_figure.jpg|800]]

- **arXiv**: [2612.23042](https://arxiv.org/abs/2612.23042)
- **PDF**: https://arxiv.org/pdf/2612.23042
- **详细分析**: [[20_Research/Papers/机器人/Autonomous_Intracardiac_Echocardiography_View_Acquisition_by_Closed-loop_Robotic_Control_from_Catheter-tip_Ultrasound|Autonomous Intracardiac Echocardiography View Acquisition by Closed-loop Robotic Control from Catheter-tip Ultrasound]]
- **作者**: Jaeyoung Huh, Young-Ho Kim, Ankur Kapoor, Puneet Sharma, Dorin Comaniciu
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics, ComputerVision, Systems

#### 研究背景与动机

《Autonomous Intracardiac Echocardiography View Acquisition by Closed-loop Robotic Control from Catheter-tip Ultrasound》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Intracardiac echocardiography (ICE) guides many cardiac interventions, yet acquiring and re-acquiring diagnostic views remains technically demanding and operator dependent because the imaging sensor is embedded in a flexible catheter moving within the beating heart. Here we present a closed-loop image-to-action robotic system for autonomous acquisition of clinically defined ICE views from catheter-tip ultrasound. Sequential ultrasound observations and a clinician-specified target view are used to estimate the current-to-target imaging relationship and generate catheter control updates. A modular perception-to-actuation architecture separates target-view inference from catheter actuation mapping, enabling operation across disposable catheter instances without external tracking during deployment, while a reliability estimate governs replanning and stopping. We evaluated the system using ICE images and reconstructed cardiac meshes from 858 clinical cases, benchtop catheter studies, a flow-driven cardiac phantom, and two in vivo porcine experiments. In retrospective clinical evaluation, predicted imaging fans localized target anatomies with mean center-to-fan distances of 6.5-11.3 mm across six target classes. In phantom experiments, the robot acquired target views within 1-3 closed-loop replanning iterations, and in vivo experiments reproduced target-view appearances under physiological imaging conditions. These results demonstrate the feasibility of closed-loop ultrasound-driven robotic control for automated ICE view acquisition and recovery.

</details>

---

### [[20_Research/Papers/大模型/An_Evidence-Constrained_Multi-Agent_Framework_Driven_by_LLM_for_Auditable_Mechanical_Design_with_Closed-Loop_Design-Analysis_Verification|An Evidence-Constrained Multi-Agent Framework Driven by LLM for Auditable Mechanical Design with Closed-Loop Design-Analysis Verification]]

![[assets/2612.22966_first_page.png|800]]

- **arXiv**: [2612.22966](https://arxiv.org/abs/2612.22966)
- **PDF**: https://arxiv.org/pdf/2612.22966
- **详细分析**: [[20_Research/Papers/大模型/An_Evidence-Constrained_Multi-Agent_Framework_Driven_by_LLM_for_Auditable_Mechanical_Design_with_Closed-Loop_Design-Analysis_Verification|An Evidence-Constrained Multi-Agent Framework Driven by LLM for Auditable Mechanical Design with Closed-Loop Design-Analysis Verification]]
- **作者**: Haoxuan Liu, Mingjiu Yang, Yaxuan Bo, Xuesong Shen, Liyuan Jiang, Ming Kong
- **cs 子类**: cs.AI
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.4（加权：大模型 1.4）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《An Evidence-Constrained Multi-Agent Framework Driven by LLM for Auditable Mechanical Design with Closed-Loop Design-Analysis Verification》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

To address issues in applying large language model (LLM) agents to long-cycle mechanical design, such as knowledge retrieved via retrieval-augmented generation (RAG) not being enforced as computational prerequisites, unreliable representation of engineering states through dialogue history, outdated results propagating due to lack of dependency-aware failure mechanisms for parameter changes, and process standards relying on fragile prompting rather than code-level enforcement, this paper proposes an evidence-constrained multi-agent framework based on LLMs to support auditable mechanical design. The framework introduces a constructive auditability paradigm comprising three interrelated mechanisms: evidence admission rules, which require every parameter to carry source, justification, rationale, and lifecycle status before downstream propagation; a dependency-aware recursive failure mechanism that recursively flags affected computations and geometric data as expired upon input changes; and a hard-coded gating mechanism at the code level that rejects invalid or incomplete operations at the tool layer. A master design agent coordinates CAD modeling and CAE analysis agents, driving Autodesk Inventor and ANSYS Workbench through an MCP bridge. Frozen parameters are compiled into modeling contracts, structurally preventing geometry generation from invalid data. The effectiveness of this approach is validated through four institutional experiments and two engineering case studies. The recursive failure mechanism reduces downstream leakage of stale values by 86.9% without any false positives. The code-level gating mechanism lowers the success rate of incorrect tool execution sequences from 9.2% to 2.6%. Both cases achieve closed-loop integration between Inventor and ANSYS with full parameter traceability.

</details>

---
