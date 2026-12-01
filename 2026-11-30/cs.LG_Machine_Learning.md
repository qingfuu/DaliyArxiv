# cs.LG | Machine Learning | 2026-11-30

#arxiv #ComputerScience

**论文数**: 8

### [[20_Research/Papers/具身智能/Reinforcement_Learning_for_VLAs_Requires_Updating_Only_a_Single_Layer|Reinforcement Learning for VLAs Requires Updating Only a Single Layer]]

![[assets/2611.37735_first_page.png|800]]

- **arXiv**: [2611.37735](https://arxiv.org/abs/2611.37735)
- **PDF**: https://arxiv.org/pdf/2611.37735
- **详细分析**: [[20_Research/Papers/具身智能/Reinforcement_Learning_for_VLAs_Requires_Updating_Only_a_Single_Layer|Reinforcement Learning for VLAs Requires Updating Only a Single Layer]]
- **作者**: Yueru Jia, Perry Dong, Dorsa Sadigh, Chelsea Finn, Shanghang Zhang
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 具身智能, 机器人, 世界模型
- **相关性评分**: 2.32（加权：具身智能 0.9，强化学习 0.96，世界模型 0.16，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Reinforcement Learning for VLAs Requires Updating Only a Single Layer》归入 强化学习、具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Machine Learning 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Online reinforcement learning (RL) has shown promise for improving vision-language-action (VLA) models and unlocking new manipulation capabilities. While selective VLA fine-tuning has been studied under supervised learning, the trainable capacity required during online RL remains less understood. Unlike behavior cloning on fixed demonstrations, the action distribution used to train the VLA continually evolves through environment interaction. This raises the question: How much of a pretrained VLA must remain trainable during online RL? To investigate this question, we conduct a systematic layer-wise study in an online RL framework, where the VLA is fine-tuned alongside an edit policy and critic. Across five LIBERO tasks, updating a single action expert layer of $π_{0.5}$ at higher relative depth achieves performance comparable to full VLA transformer-block fine-tuning, with several layers exhibiting competitive results. Further analyses show that individual components within a single layer can support online adaptation, while localized updates induce attention redistribution across downstream frozen layers, revealing changes in network computation beyond the updated layer. We observe similar trends across two additional VLA architectures, MolmoAct2 and GR00T-N1.6. On three real-world precision manipulation tasks, single-layer adaptation achieves 30/30 successful trials per task, matching full VLA fine-tuning under the same online RL framework.

</details>

---

### [[20_Research/Papers/大模型/Beyond_Link_Quality_Congestion-Aware_Sequential_Offloading_of_Robot_VLM_Inference_over_Private_5G|Beyond Link Quality: Congestion-Aware Sequential Offloading of Robot VLM Inference over Private 5G]]

![[assets/2611.37337_figure.png|800]]

- **arXiv**: [2611.37337](https://arxiv.org/abs/2611.37337)
- **PDF**: https://arxiv.org/pdf/2611.37337
- **详细分析**: [[20_Research/Papers/大模型/Beyond_Link_Quality_Congestion-Aware_Sequential_Offloading_of_Robot_VLM_Inference_over_Private_5G|Beyond Link Quality: Congestion-Aware Sequential Offloading of Robot VLM Inference over Private 5G]]
- **作者**: Hyeju Shin, Jusung Kang, Gicheol Wang, Ryangsoo Kim, Jaein Kim, Hark Yoo
- **cs 子类**: cs.LG, cs.NI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 强化学习, 具身智能, 世界模型
- **相关性评分**: 2.22（加权：具身智能 0.3，大模型 0.5，强化学习 0.36，世界模型 0.16，机器人 0.9）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Beyond Link Quality: Congestion-Aware Sequential Offloading of Robot VLM Inference over Private 5G》归入 机器人、大模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DRL, HRNet, VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots need vision-language models (VLMs) to describe and evaluate their surroundings. However, VLM inference on embedded devices is slow and energy-intensive, which motivates offloading to private 5G multi-access edge computing (MEC) servers and micro data centers (MDCs). Existing policies weigh energy, latency, and the link for a single task, so they miss that model compute decides whether link degradation or server load matters, and that each choice changes the modem's radio resource control (RRC) state and later costs. Measurements of object detection, pose estimation, and tiny and small VLMs in three power modes on a real 5G standalone (SA) MEC testbed show that, without server load, requests fall into local-favored, state-dependent, and offload-favored regimes. Link degradation changes decisions only in the state-dependent regime, whereas server load does so even for the small VLM. We formulate a constrained Markov decision process (MDP) in which the fixed violation penalty acts as a Lagrange multiplier. We then show that a myopic policy without exploration can become trapped in local execution under RRC power-saving. Our PPO-based congestion-aware sequential offloading policy observes the link metrics, task compute, power mode, RRC state, and server load. Its reward combines board energy, per-type latency violations, and LLM-judged answer quality. In simulated replays of field drives, it cuts the violation rate under server load from 40.4% (SW-UCB) to 23.6%. On the real device in MAXN, where the local model meets the constraints, it cuts the violation rate from 47.1% to 1.4% (mean over four seeds) at slightly lower long-question quality. Offloading VLMs to shared edge servers therefore requires observing the model compute, power mode, and server load together with the link and the modem state.

</details>

---

### [[20_Research/Papers/强化学习/AeroGLIDER_Hierarchical_Graph_Reinforcement_Learning_for_Joint_Task_Offloading_and_Resource_Allocation_in_HAPS-UAV-IoT_Networks|AeroGLIDER: Hierarchical Graph Reinforcement Learning for Joint Task Offloading and Resource Allocation in HAPS-UAV-IoT Networks]]

![[assets/2611.36975_first_page.png|800]]

- **arXiv**: [2611.36975](https://arxiv.org/abs/2611.36975)
- **PDF**: https://arxiv.org/pdf/2611.36975
- **详细分析**: [[20_Research/Papers/强化学习/AeroGLIDER_Hierarchical_Graph_Reinforcement_Learning_for_Joint_Task_Offloading_and_Resource_Allocation_in_HAPS-UAV-IoT_Networks|AeroGLIDER: Hierarchical Graph Reinforcement Learning for Joint Task Offloading and Resource Allocation in HAPS-UAV-IoT Networks]]
- **作者**: Xuli Cai, Poonam Lohan, Burak Kantarci
- **cs 子类**: cs.LG, cs.NI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 机器人, 世界模型
- **相关性评分**: 2.12（加权：强化学习 1.16，世界模型 0.16，机器人 0.8）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《AeroGLIDER: Hierarchical Graph Reinforcement Learning for Joint Task Offloading and Resource Allocation in HAPS-UAV-IoT Networks》归入 强化学习、机器人、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DRL, GNN-DRL, H-MADRL, MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

High-altitude platform station (HAPS)-assisted edge computing enables Internet of Things (IoT) tasks to be processed across three tiers: local IoT devices, low-altitude uncrewed aerial vehicles (UAVs), and the HAPS. This paper studies joint task offloading and resource allocation in such HAPS-UAV-IoT systems, aiming to maximize the fraction of tasks completed within their deadlines under an explicit energy budget. Many existing deep reinforcement learning (DRL) approaches rely on fixed-length state and action representations, which makes them difficult to apply when the number of active tasks or devices changes over time. We propose AeroGLIDER, a hierarchical graph reinforcement learning framework that represents the system as a heterogeneous task-resource graph and makes decisions at two timescales: a slow manager makes offloading decisions, while a fast worker allocates communication and computation resources to each task. The worker generates actions on task-resource graph edges rather than as a fixed-size vector, so the action space grows or shrinks with the workload, and a single trained policy operates under varying task arrivals and network sizes without retraining. Congestion-aware features (e.g., queue depth, backlog) and a relational critic improve decisions under heavy traffic. Simulations across multiple task arrival rates and deployment configurations show that AeroGLIDER achieves the highest task success rate at every arrival rate, with a margin over the strongest baseline that widens from 1.2 to 13.9 percentage points as congestion increases. AeroGLIDER also generalizes zero-shot to arrival rates up to 50% beyond training and to network sizes from half to twice the training scale.

</details>

---

### [[20_Research/Papers/大模型/Gated_Recursive_Self-Improvement_for_Robot_Policies_From_Self-Practice_to_Program_Adaptation|Gated Recursive Self-Improvement for Robot Policies: From Self-Practice to Program Adaptation]]

![[assets/2611.36868_figure.png|800]]

- **arXiv**: [2611.36868](https://arxiv.org/abs/2611.36868)
- **PDF**: https://arxiv.org/pdf/2611.36868
- **详细分析**: [[20_Research/Papers/大模型/Gated_Recursive_Self-Improvement_for_Robot_Policies_From_Self-Practice_to_Program_Adaptation|Gated Recursive Self-Improvement for Robot Policies: From Self-Practice to Program Adaptation]]
- **作者**: Zeyu Wang, Xian Wang, Yuxuan Li, Pengbin Feng, Yuhang Yao, Shangding Gu, Hongshan Lin, Dangen She, Junjie Wu, Donghan Li, Yuyi Zhi, He Dong...
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: LLM, Robotics, RL

#### 研究背景与动机

《Gated Recursive Self-Improvement for Robot Policies: From Self-Practice to Program Adaptation》归入 机器人、具身智能、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, RL4VLA, SimpleVLA-RL, VLA-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We study how a robot policy can keep improving over many rounds of practice with simulator success feedback, without costly new demonstrations. Existing self-training methods can improve policies from such feedback, but repeated practice alone does not guarantee continued progress. Each retained policy generates the next round's experience, while the training program determines how that experience is used; poor updates and ineffective programs can therefore hinder subsequent learning. We present a gated recursive self-improvement (RSI) framework for robot policies, in which a language model adapts the training program from the records of past rounds and a gate retains a candidate policy with its program only if it matches or beats its parent on the same validation placements, redrawn each round. We apply RSI to a 7B OpenVLA-OFT policy on LIBERO-Goal and LIBERO-Spatial, measuring success on 1,000 newly sampled placements per suite that training and selection never use. With a working GRPO program kept fixed, RSI raises success over twelve rounds and ends 7.3 to 8.6 points above the same loop with data from the frozen initial policy. With a behaviour-cloning program that degrades the policy when every update is accepted, the gate keeps success 8.4 to 15.5 points above the ungated loop after six rounds, and program adaptation raises success further. Starting from the same program, RSI also exceeds a tuned GRPO baseline on LIBERO-Goal by 2.2 points after six rounds, using about half the GPU-hours spent tuning and training that baseline. These results suggest judging self-training both by the policy it retains and by whether its training program can still produce useful updates.

</details>

---

### [[20_Research/Papers/大模型/Unilateral_Adoption_of_LLM-Written_Policy_Weights_in_a_Multi-UAV_Aerial_Base_Station_Game|Unilateral Adoption of LLM-Written Policy Weights in a Multi-UAV Aerial Base Station Game]]

![[assets/2611.36330_first_page.png|800]]

- **arXiv**: [2611.36330](https://arxiv.org/abs/2611.36330)
- **PDF**: https://arxiv.org/pdf/2611.36330
- **详细分析**: [[20_Research/Papers/大模型/Unilateral_Adoption_of_LLM-Written_Policy_Weights_in_a_Multi-UAV_Aerial_Base_Station_Game|Unilateral Adoption of LLM-Written Policy Weights in a Multi-UAV Aerial Base Station Game]]
- **作者**: Yu-Chen Hsu, Li-Hsing Yen
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 强化学习, 具身智能, 世界模型
- **相关性评分**: 2.62（加权：具身智能 0.3，大模型 0.7，强化学习 0.36，世界模型 0.16，机器人 1.1）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《Unilateral Adoption of LLM-Written Policy Weights in a Multi-UAV Aerial Base Station Game》归入 机器人、大模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Unmanned aerial vehicles (UAVs) serving as aerial base stations share users, channels and charging stations, so one UAV's gain can be another's loss. We study a noncooperative game in which UAVs of different operators change policies only for their own benefit. Each UAV earns a per-step reward that mainly counts the signal-to-interference-plus-noise ratio of its users. A crash incurs a penalty and ends future rewards. A UAV's score is the episode mean. In each attempt, a large language model (LLM) that can read but not run the simulator writes a program setting every weight of one UAV's policy network. This UAV adopts the LLM-written policy weights only if its own score rises by at least 1% while the others keep theirs, a rule we call unilateral adoption. An attempt costs one LLM answer and 10 simulated episodes, and adopted weights run without LLM calls. In a 5-UAV run with static users, unilateral adoption stopped after 70 attempts and raised the fleet-mean score by 25%, from 84.7 to 105.9, although one UAV ended below its starting score. A 30-UAV run imposing each adopted weight set on all UAVs cycled below its starting fleet mean. Both runs started from one shared LLM-written weight set. Without an energy guard that forces low-battery UAVs to charge, these weights kept all 30 UAVs alive on two training maps and a held-out map. Five multi-agent reinforcement learning baselines lost 22.6 to 30 of 30 UAVs per episode on the training maps. We ran each configuration once.

</details>

---

### [[20_Research/Papers/具身智能/Grasping_in_the_Dark_with_In-Hand_Proximity_Integrating_and_Verifying_a_New_Modality_in_VLAs|Grasping in the Dark with In-Hand Proximity: Integrating and Verifying a New Modality in VLAs]]

![[assets/2611.36143_figure.png|800]]

- **arXiv**: [2611.36143](https://arxiv.org/abs/2611.36143)
- **PDF**: https://arxiv.org/pdf/2611.36143
- **详细分析**: [[20_Research/Papers/具身智能/Grasping_in_the_Dark_with_In-Hand_Proximity_Integrating_and_Verifying_a_New_Modality_in_VLAs|Grasping in the Dark with In-Hand Proximity: Integrating and Verifying a New Modality in VLAs]]
- **作者**: Simon Won-Jin Kim, Hyung-Soon Park
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Grasping in the Dark with In-Hand Proximity: Integrating and Verifying a New Modality in VLAs》归入 具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：E-VLA, Event-VLA, OmniVLA, TAP-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models rely on cameras, so they need another sensing modality when the camera images carry no useful information. For example, a camera-only VLA cannot locate an object in complete darkness. In-hand time-of-flight (ToF) proximity sensors, which measure distance by timing how long infrared light takes to bounce off the target object and return, could fill this gap. To our knowledge, however, no VLA has yet used in-hand ToF proximity sensing together with vision. We integrate ToF proximity sensing into the $π_{0.5}$ VLA model and call the result the vision-proximity-language-action (VPLA) policy. We test the VPLA policy on taking a Pringles can out of a curtained shelf in complete darkness (0.0 lux), where the camera images carry no information about the Pringles can's location. In an offline exchange test, which replaces only the ToF input with the reading of another demonstration, the VPLA policy ignored the ToF input under standard fine-tuning with the robot's joint angles in its prompt and a ToF encoder trained from scratch. Removing the joint angles from the prompt, pre-training and freezing the ToF encoder, and collecting more demonstrations at the edges and corners of the workspace together made the VPLA policy rely on the ToF input. In blinded robot trials at 16 Pringles can positions not seen in the demonstrations, the VPLA policy approached, grasped and pulled out the Pringles can in all 16 trials. Two controls, a policy whose ToF readings were all marked invalid and a camera-only VLA, approached in 1 and 3 trials (3 expected by chance) and never grasped. In 16 further trials on the following night, in which the operator knew which policy was running, the VPLA policy under standard fine-tuning approached in none.

</details>

---

### [[20_Research/Papers/具身智能/What_Transfers_in_Robot_Learning_Taxonomy_and_Evidence_from_Domain_Randomization_to_VLA_Models|What Transfers in Robot Learning? Taxonomy and Evidence from Domain Randomization to VLA Models]]

![[assets/2611.35605_first_page.png|800]]

- **arXiv**: [2611.35605](https://arxiv.org/abs/2611.35605)
- **PDF**: https://arxiv.org/pdf/2611.35605
- **详细分析**: [[20_Research/Papers/具身智能/What_Transfers_in_Robot_Learning_Taxonomy_and_Evidence_from_Domain_Randomization_to_VLA_Models|What Transfers in Robot Learning? Taxonomy and Evidence from Domain Randomization to VLA Models]]
- **作者**: Yuanzhi He, Jiayu Xu
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 强化学习
- **相关性评分**: 2.82（加权：具身智能 1.2，强化学习 0.16，世界模型 0.36，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《What Transfers in Robot Learning? Taxonomy and Evidence from Domain Randomization to VLA Models》归入 具身智能、机器人、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Transfer learning allows robots to reuse experience when target-specific data are expensive. This survey organizes a curated corpus of 232 works through November 2026 along two axes: five source-to-target gaps (simulation to reality, task to task, embodiment to embodiment, human to robot, and web to robot) and five forms of transferred knowledge (data, representations, parameters and policies, models and simulators, and task conditioning). Each gap is reviewed through its mechanisms, representative evidence, and failure modes. A classical domain-adaptation bound provides a diagnostic vocabulary, with explicit limits for closed-loop control. We grade one focal transfer claim from each of 185 papers on an E0-E4 comparison-control scale and provide the complete coding. Within the coded subset, 145 claims (78.4%) isolate the transferred artifact, while 15 (8.1%) additionally report dispersion; no independent replication meeting the stated definition was identified in the corpus. These findings concern reported comparisons rather than field-wide evidence quality. The modern pretrain, fine-tune, and post-train pipeline recombines classical transfer mechanisms while retaining their problems of source mismatch, negative transfer, and retention. Cross-gap synthesis links practical source selection to target-relevant coverage, compatible observation-action interfaces, matched adaptation budgets, and retention testing. Open problems include transferability prediction, harmful-mixture detection, physical validation of world models, and evaluation across laboratories.

</details>

---

### [[20_Research/Papers/强化学习/Pessimistic-Behavior_Greedy-Target_Q-Learning_against_Adversarial_State_Perturbations|Pessimistic-Behavior / Greedy-Target Q-Learning against Adversarial State Perturbations]]

![[assets/2611.35520_first_page.png|800]]

- **arXiv**: [2611.35520](https://arxiv.org/abs/2611.35520)
- **PDF**: https://arxiv.org/pdf/2611.35520
- **详细分析**: [[20_Research/Papers/强化学习/Pessimistic-Behavior_Greedy-Target_Q-Learning_against_Adversarial_State_Perturbations|Pessimistic-Behavior / Greedy-Target Q-Learning against Adversarial State Perturbations]]
- **作者**: Adithya Venkatesh, Xiaolin Sun, Zizhan Zheng
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.52（加权：大模型 0.2，强化学习 1.16，世界模型 0.16）
- **关联关键词**: Agent, RL, Security

#### 研究背景与动机

《Pessimistic-Behavior / Greedy-Target Q-Learning against Adversarial State Perturbations》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：GridWorld, WocaR-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning agents can fail when an attacker perturbs their observations, even if the environment itself is unchanged. Belief-enriched pessimistic Q-learning defends against such attacks by tracking the set of states consistent with the agent's history and choosing the action whose worst-case value over that set is highest. It applies this worst-case reasoning in two places: in the Bellman target used to learn the Q-function, and in the rule used to choose actions at test time. Because both change at once, it is unclear which one provides the robustness, and the test-time search adds computation to every decision. We separate the two. We introduce PB-GT (pessimistic-behavior, greedy-target) Q-learning, which collects data with the pessimistic rule but learns and acts greedily, and we evaluate each learned Q-function under both test rules. On a tabular GridWorld, a continuous GridWorld, and CartPole, most of the robustness comes from the worst-case rule at test time. The pessimistic Bellman target adds a smaller gain on the tabular GridWorld, and training on adversarial data with a greedy target performs about like standard Q-learning. We also find that the worst-case rule can be overly cautious when no attacker is present, and we discuss when its extra computation is worth paying.

</details>

---
