# cs.AI | Artificial Intelligence | 2026-12-09

#arxiv #ComputerScience

**论文数**: 32

### [[20_Research/Papers/大模型/OSCP_Ordered_State-Change_Prediction_for_Reinforcement_Learning_of_Agents|OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents]]

![[assets/2612.13675_first_page.png|800]]

- **arXiv**: [2612.13675](https://arxiv.org/abs/2612.13675)
- **PDF**: https://arxiv.org/pdf/2612.13675
- **详细分析**: [[20_Research/Papers/大模型/OSCP_Ordered_State-Change_Prediction_for_Reinforcement_Learning_of_Agents|OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents]]
- **作者**: Yaoyin Zhang, Chongjun Tu, Zhibo Wang, Wei Cheng, Shuang Li, Difan Zou, Gang Yu
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.6（加权：大模型 0.6，强化学习 0.8，世界模型 0.2）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents》归入 强化学习、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：ALFWorld, AgentGym, DreamGym, EnvRL, ScienceWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

As agents built on foundation models take on complex interactive tasks, getting more supervision out of a limited number of environment interactions has become important for reinforcement learning (RL) of such agents. Auxiliary environment-prediction methods often train the agent to reconstruct the next textual observation, so their targets carry redundant feedback and cover only one transition of a long-horizon task. We propose OSCP (Ordered State-Change Prediction), an auxiliary prediction method for RL of foundation model agents. In each policy update iteration, OSCP reuses the rollouts collected by the current policy, extracts task-relevant state changes from successful trajectories, and orders them in time to form auxiliary prediction targets. At multiple interaction steps, the interaction history and a prediction instruction form an auxiliary query, and the ordered state changes from that step until successful task termination serve as its target. The shared policy model learns to predict these targets with an autoregressive cross-entropy loss that is optimized jointly with the RL objective, so action learning also receives supervision from multi-step state evolution. With Qwen2.5-7B-Instruct, OSCP reaches average task success rates of 84.6% on ALFWorld and 73.9% on WebShop, outperforming GRPO by 9.5 and 5.8 percentage points and PaW by 6.5 and 3.4 percentage points, respectively. On ScienceWorld, it needs 40.6% fewer collected rollouts than GRPO to reach a 40% training success rate. OSCP requires no additional environment interaction or separate world model, and it adds no inference-time cost.

</details>

---

### [[20_Research/Papers/具身智能/Controlling_Robot_Behavior_at_Inference_Time_Weights-based_SAE_Steering_in_Vision_Language_Action_Models|Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models]]

![[assets/2612.13645_figure.png|800]]

- **arXiv**: [2612.13645](https://arxiv.org/abs/2612.13645)
- **PDF**: https://arxiv.org/pdf/2612.13645
- **详细分析**: [[20_Research/Papers/具身智能/Controlling_Robot_Behavior_at_Inference_Time_Weights-based_SAE_Steering_in_Vision_Language_Action_Models|Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models]]
- **作者**: Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli, Likhit Bhogadi, Ronit Jalihal, Hemang Jain, Ponnurangam Kumaraguru
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.0（加权：具身智能 0.6，大模型 0.1，机器人 1.3）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains conventional interpretability methods. We address both challenges via inference-time steering. We apply a Sparse Autoencoder (SAE) based steering method that operates directly on weight vectors rather than activations, disentangling polysemantic features to precisely amplify target concepts without additional training data. Using OpenVLA-Libero10 on long-horizon tasks, we first benchmark prompt based and prior weight space steering baselines. Our proposed SAE based steering reduces execution time by 0.5-1.42 seconds and improves task success at certain steering strengths on LIBERO-10 for the concept "fast". Our work establishes the effectiveness of SAE-based weight-space steering framework for VLA models and surfaces fundamental asymmetries in concept controllability, offering key insights for safe, interpretable robot deployment. Code: https://github.com/sweta-98/RSAI_VLA_interp

</details>

---

### [[20_Research/Papers/具身智能/PrototypeBench_Real-World_Robot_Evaluation_with_Reproducible_Scenes,_Automated_Scene_Switching,_and_Process_Understanding|PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding]]

![[assets/2612.13404_figure.png|800]]

- **arXiv**: [2612.13404](https://arxiv.org/abs/2612.13404)
- **PDF**: https://arxiv.org/pdf/2612.13404
- **详细分析**: [[20_Research/Papers/具身智能/PrototypeBench_Real-World_Robot_Evaluation_with_Reproducible_Scenes,_Automated_Scene_Switching,_and_Process_Understanding|PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding]]
- **作者**: Guoyang Xia, Kun Peng, Zeyu Liao, Chenbo Lü, Haofu Yu, Shuwen Zhang, Yueyan Li, Haibo Wang, Dapeng Li, Zundi Ke, Mengke Cui, Guanlin Li...
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.1（加权：具身智能 0.9，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AutoEval, FurnitureBench, PBench, PBench-Sim, PBench-VLA, PBench-VLA-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reliable real-world benchmarking of vision-language-action (VLA) policies requires not only standardized task scenes, but also reproducible physical transitions and validated process assessment. We present PrototypeBench (PBench), a manipulation benchmarking platform integrating modular 3D-printed task fixtures, an automated tray-based scene-switching mechanism verified at 100% reliability over 180 consecutive exchanges, and rule-grounded process assessment of execution videos. PBench-VLA spans nine tasks across four scene families, scoring weighted partial credit, procedural rule compliance, and multi-stage prerequisites. Evaluating five VLA policies over 135 real-world trials reveals pronounced task-dependent variation, with normalized credit ranging from 19.91% to 64.44%, alongside recurring violations of non-target constraints and subtask boundaries. Across 675 multi-seed trials in corresponding MuJoCo scenes, simulation scores correlate positively with physical performance at r = 0.81 and preserve coarse capability tiers, yet exhibit fine-grained rank inversions, underscoring the necessity of physical testing. PBench-VLM evaluates whether vision-language models (VLMs) can reliably judge robot execution across supplied clips, endpoint prerequisites, and unsegmented videos. On fixed-evidence benchmarks, one-shot Qwen3.8-27B achieves 72.68% joint action-attribute accuracy and 77.34% prerequisite accuracy, whereas full-video retrieval across 215 episodes yields only 25.09% localization recall and 17.31% joint recall at temporal IoU 0.5, with zero dangerous-event recovery. Together, these findings underscore current gaps in policy compliance and automated video judging, and offer a practical, reproducible testbed for advancing real-world robot evaluation.

</details>

---

### [[20_Research/Papers/世界模型/A_Non-Visual,_Ego-Centric_Predictive_World_Model_for_RoboCup_Soccer_Games|A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games]]

![[assets/2612.13376_figure.png|800]]

- **arXiv**: [2612.13376](https://arxiv.org/abs/2612.13376)
- **PDF**: https://arxiv.org/pdf/2612.13376
- **详细分析**: [[20_Research/Papers/世界模型/A_Non-Visual,_Ego-Centric_Predictive_World_Model_for_RoboCup_Soccer_Games|A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games]]
- **作者**: Francesco Petri, Charlotte Primiceri, Emanuele Musumeci, Vincenzo Suriani, Aldo Gangemi
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能
- **相关性评分**: 2.1（加权：具身智能 0.6，世界模型 0.8，机器人 0.7）
- **关联关键词**: Robotics, WorldModel

#### 研究背景与动机

《A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games》归入 世界模型、机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots in the real world need to make decisions in a chaotic environment, sometimes so quickly that they cannot afford the processing time of a large or remote reasoner. In this work, we present a small predictive world model that works on Cartesian coordinates rather than raw images, which significantly lowers its requirements for running locally on robot hardware. We apply this model to the domain of RoboCup Humanoid Soccer games, generating a varied dataset by integrating data from game footage and robot logs and converting it to the robot's subjective reference frame. We perform some preliminary experiments, reporting a mean prediction error of less than 1 meter.

</details>

---

### [[20_Research/Papers/具身智能/WorldAA_A_Unified_Framework_for_World_Model_Evaluation_and_Capability_Analysis|WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis]]

![[assets/2612.13258_figure.png|800]]

- **arXiv**: [2612.13258](https://arxiv.org/abs/2612.13258)
- **PDF**: https://arxiv.org/pdf/2612.13258
- **详细分析**: [[20_Research/Papers/具身智能/WorldAA_A_Unified_Framework_for_World_Model_Evaluation_and_Capability_Analysis|WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis]]
- **作者**: Junshu Pan, Zhixiang Zhou, Xingyu Hu, Wenhan Wang, Kejia Bian, Xiaoyang Yuan, Ji Zhao, Yuanshi Wang, Zongkai Liu, Ningxin Hu, Tiancheng Yu, Tiancheng Han...
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 具身智能, 机器人
- **相关性评分**: 1.7（加权：具身智能 0.6，世界模型 0.8，机器人 0.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis》归入 世界模型、具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CV-Bench, HunyuanWorld, LingBot-World, PhysBench, Real-World, STEVO-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World modeling is increasingly pursued across diverse model paradigms, including general world models, world action models, vision-language-action policies, video generation models, and foundation models. However, heterogeneity in evaluation protocols, model interfaces, and execution environments hinders systematic comparison across these paradigms. To address this challenge, we introduce World Artificial Analysis (WorldAA), a unified evaluation framework that characterizes world modeling capabilities across four task categories and eight capability dimensions. WorldAA is implemented through WorldAAKit, a modular and extensible toolkit that automates model-benchmark matching while preserving native evaluation protocols and result traceability. We evaluate 20 models across 24 benchmarks and propose the WorldAA Index to disentangle performance on supported tasks from coverage-aware overall performance. Our results reveal growing overlap in task capabilities across model paradigms, yet their relative strengths remain task-dependent. Foundation models rival specialized policies on selected manipulation tasks, while strong world understanding and planning do not necessarily translate into reliable physical execution. Similarly, high visual generation quality and strong single-task performance do not imply accurate physical dynamics or robust long-horizon execution. These findings highlight the importance of evaluating both world modeling capabilities and their utility for interaction and downstream task execution.

</details>

---

### [[20_Research/Papers/具身智能/GraphGit_A_Robotic_Manipulation_System_with_Scene-Graph_Memory_and_Checkable_World_Modeling|GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling]]

![[assets/2612.13192_figure.png|800]]

- **arXiv**: [2612.13192](https://arxiv.org/abs/2612.13192)
- **PDF**: https://arxiv.org/pdf/2612.13192
- **详细分析**: [[20_Research/Papers/具身智能/GraphGit_A_Robotic_Manipulation_System_with_Scene-Graph_Memory_and_Checkable_World_Modeling|GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling]]
- **作者**: Xin Long, Yue Cao, Ziyue Zhang, Guanqiu Guo, Chuan Yan, Haojia Gao, Zhuo Zou, Xueqian Wang, Bokui Chen
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 大模型
- **相关性评分**: 2.9（加权：具身智能 1.5，大模型 0.1，世界模型 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling》归入 具身智能、机器人、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Many manipulation tasks depend on things the robot can no longer see, such as how many blocks are already inside an opaque bin, which cube was highlighted a moment ago, or whether an object was moved by the robot or by a person. Vision-language-action policies act on what is currently in view and fail once the view no longer tells the whole story, and existing memories kept as text, keyframes, or predicted images make it hard to tell whether the next step has actually been completed. We present GraphGit, a manipulation system that remembers the scene as a versioned scene graph, in which every change is recorded as a typed commit together with the agent that caused it. A world model reads this history and predicts the next change the task requires. The prediction is turned into a grounded subgoal for a vision-language-action executor, and because it is written in the same form as the graph's own records, the system confirms its completion by comparing it with later observations instead of training a separate verifier. In simulation on the memory tasks of the RoboMME benchmark and on a real Piper X arm, GraphGit clearly outperforms a memoryless pi_0.5 policy in counting, object permanence, and telling the robot's own actions from a person's, and the full history of changes proves far more useful than a snapshot of the current graph. These results suggest that recording what has changed, rather than only what currently is, gives robots a memory that is both useful for planning and directly checkable.

</details>

---

### [[20_Research/Papers/具身智能/ActRefiner_Spatially_Grounded_Action_Conditioning_for_Precise_Action_Following_in_World_Models|ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models]]

![[assets/2612.13170_figure.png|800]]

- **arXiv**: [2612.13170](https://arxiv.org/abs/2612.13170)
- **PDF**: https://arxiv.org/pdf/2612.13170
- **详细分析**: [[20_Research/Papers/具身智能/ActRefiner_Spatially_Grounded_Action_Conditioning_for_Precise_Action_Following_in_World_Models|ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models]]
- **作者**: Changhao Ju, Donghai Hong, Yangbo Bian, Yaodong Yang, Juntao Dai, Jiaming Ji, Boyuan Chen
- **cs 子类**: cs.AI, cs.CV
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.3，大模型 0.1，世界模型 0.8，机器人 0.4）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models》归入 世界模型、机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ActBench, UniSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models learn real-world causal dynamics from action-conditioned videos. Applications in robotic data generation, motion planning, and policy evaluation require faithful action-conditioned visual predictions. However, existing methods largely prioritize visual quality over modeling the causal consequences of input actions. As a result, these models may generate visually plausible futures that do not faithfully follow the given actions. To address this limitation, we propose ActRefiner, an efficient plug-and-play module that enables predicted futures to follow the given actions more faithfully. ActRefiner spatially reweights the model's existing action-conditioning signals, concentrating them in action-relevant regions. Implemented as a Transformer with at most 200M parameters, ActRefiner requires only a single training run and can then be deployed across diverse world models. Meanwhile, we introduce ActBench, the first trajectory-based benchmark for precise action following in action-conditioned world models. By comparing generated and simulator keypoint trajectories, ActBench directly evaluates action-following fidelity and sensitivity to action perturbations without relying on black-box VLM judges. Across 9 world models, ActBench reveals that existing models struggle to faithfully respond to subtle action changes, with average errors of 69.8% in direction and 108.8% in magnitude. Across 9 world models, the same ActRefiner improves the aggregate action-following score by 21.0% while preserving video quality in every setting. This improved action fidelity further translates into downstream utility, increasing the F1 score of VLA outcome prediction by 9.8% over the corresponding unrefined world models. Notably, ActRefiner also mitigates optimistic bias in world-model-based policy evaluation, reducing false-success predictions by 28.7% on average.

</details>

---

### [[20_Research/Papers/大模型/Grounded,_Automated,_and_Explainable_A_Neurosymbolic_Framework_for_Robot_Affordance_Reasoning|Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning]]

![[assets/2612.13060_first_page.png|800]]

- **arXiv**: [2612.13060](https://arxiv.org/abs/2612.13060)
- **PDF**: https://arxiv.org/pdf/2612.13060
- **详细分析**: [[20_Research/Papers/大模型/Grounded,_Automated,_and_Explainable_A_Neurosymbolic_Framework_for_Robot_Affordance_Reasoning|Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning]]
- **作者**: Bastien Dussard, Guillaume Sarthou
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.3，大模型 0.4，机器人 1.3）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning》归入 机器人、大模型、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：可见文本中未给出明确实验数字或完整对比表。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

For autonomous robots to operate effectively in dynamic and social environments, they must possess an understanding of their physical capabilities and the objects they can interact with, to determine which action possibilities they afford (affordances). While ontologies provide an interpretable foundation for knowledge representation in robotics, existing approaches often struggle to combine low-level hardware descriptions with high-level multi-agent reasoning and human-understandable explainability. In this paper, we present a consolidated view of previous contributions that together form a neurosymbolic framework integrating hardware grounding, formal Description Logic reasoning, and explanation verbalization into an end-to-end affordance pipeline. First, raw robot hardware descriptions are automatically abstracted through an Large Language Model (LLM)-guided pipeline into a populated knowledge graph to capture embodiment morphology. Second, cascaded ontological rules and matching patterns infer single-agent functional affordances and multi-agent cooperative affordances. Third, to bridge formal logic with human operators, we leverage LLMs to translate raw Web Ontology Language (OWL) justification traces into fluent natural language explanations. By unifying hardware-grounded semantic models, single and multi-agent affordance reasoning, and natural language justification, our framework advances transparent, trustworthy knowledge-driven autonomy for collaborative robotics.

</details>

---

### [[20_Research/Papers/大模型/MariBench_Benchmarking_LLM_Agents_for_Maritime_Operational_Judgment_over_Raw_AIS_Data|MariBench: Benchmarking LLM Agents for Maritime Operational Judgment over Raw AIS Data]]

![[assets/2612.12986_figure.png|800]]

- **arXiv**: [2612.12986](https://arxiv.org/abs/2612.12986)
- **PDF**: https://arxiv.org/pdf/2612.12986
- **详细分析**: [[20_Research/Papers/大模型/MariBench_Benchmarking_LLM_Agents_for_Maritime_Operational_Judgment_over_Raw_AIS_Data|MariBench: Benchmarking LLM Agents for Maritime Operational Judgment over Raw AIS Data]]
- **作者**: He Lu, Zhiren Gong, Fuyao Zhang, Tianbing Xia, Yufan Huang, Wei Yang Bryan Lim, Ran Yan
- **cs 子类**: cs.AI, cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.15（加权：大模型 1.15）
- **关联关键词**: LLM, Agent, Systems

#### 研究背景与动机

《MariBench: Benchmarking LLM Agents for Maritime Operational Judgment over Raw AIS Data》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MariBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language model agents are moving from conversation into operational monitoring, where their judgments trigger real actions. In maritime monitoring, operators make that judgment, screening the Automatic Identification System (AIS), the position stream that large vessels broadcast. However, benign reporting artifacts in this stream, such as a gap while a vessel sits idle, routinely resemble genuine anomalies. Mistaking one for the other raises false alarms until real anomalies go unnoticed. Existing maritime language models answer questions over cleaned or prepared data, and general agent benchmarks score task completion. Whether an agent can tell the two apart over raw AIS has not been tested. We introduce MariBench, the first interactive agent benchmark for maritime operational judgment over raw AIS. Its 380 cases are drawn from one year of real vessel traffic, with each case spanning up to several days. The records stay hidden behind callable tools, scoring covers the tool-use process as well as the answer, and three levels separate perception, judgment, and action on the same evidence. Evaluating 17 models from nine providers, we find the failure lies in judgment, not grounding: grounding accuracy reaches 79% to 100% for most models, yet judgment accuracy stays at 45% to 62%. The dominant failure is over-escalation. Of the 17 models, the 16 that use the tools all label benign cases as anomalies, on a median of 87% of the benign controls, including the two most accurate. Given no evidence, all 17 abstain, yet given benign evidence the tool-using models escalate, treating the presence of a gap as the presence of an anomaly. Finally, two domain experts on the same cases make this mistake far less often. Our findings provide an empirical baseline for understanding and mitigating over-escalation, and we release MariBench for the development of agents with calibrated judgment.

</details>

---

### [[20_Research/Papers/具身智能/Motion_Atlas_Zero-Shot_Humanoid_Control_via_Execution-Aware_Graph_Search|Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search]]

![[assets/2612.12968_figure.png|800]]

- **arXiv**: [2612.12968](https://arxiv.org/abs/2612.12968)
- **PDF**: https://arxiv.org/pdf/2612.12968
- **详细分析**: [[20_Research/Papers/具身智能/Motion_Atlas_Zero-Shot_Humanoid_Control_via_Execution-Aware_Graph_Search|Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search]]
- **作者**: Gao Zhu, Weyl Lu, Weijie Lai, Yubei Chen
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.0（加权：具身智能 1.8，大模型 0.1，机器人 1.1）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Motion Atlas enables zero-shot humanoid control by coupling a promptable controller with execution-aware search. The controller is trained end to end on one GPU without distillation. A command is not an outcome: tracking errors and switches require selecting commands by how they execute. Our atlas predicts one-second outcomes from the current state and calibrates transition risk across human motions. At test time, search scores predicted outcomes for new rewards and goals, while graph search plans reliable paths to target motions. Motion Atlas outperforms the behavior foundation model BFM-Zero on its paper-specified rewards (89% vs. 69% for its best latents) and exceeds four-expert distilled Metatron in wrist reaching and push robustness. Execution prediction raises locomotion-and-reaching return 4.1x and floor recovery to 68-91%, while risk-calibrated planning cuts transition failures 4.7x. Qualitative Unitree G1 deployment demonstrates the interface on hardware.

</details>

---

### [[20_Research/Papers/具身智能/Embodied_Veto_for_Vision-Language-Action_Policies_Training-Free_Runtime_Subtask_Selection_via_Low-Level_Trajectory_Previews|Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews]]

![[assets/2612.12911_first_page.png|800]]

- **arXiv**: [2612.12911](https://arxiv.org/abs/2612.12911)
- **PDF**: https://arxiv.org/pdf/2612.12911
- **详细分析**: [[20_Research/Papers/具身智能/Embodied_Veto_for_Vision-Language-Action_Policies_Training-Free_Runtime_Subtask_Selection_via_Low-Level_Trajectory_Previews|Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews]]
- **作者**: Junn Jeh Tee, Huqing Shen, Chun Yuan
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.5（加权：具身智能 3，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：RePlan-VLA, SafeLIBERO, SmolVLA, X-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Runtime obstacles can make a robot's current subtask impossible to finish without a collision. Action-level steering keeps the language plan fixed and fails when the target itself is blocked, while external vision-language planners switch subtasks without checking the trajectory that the low-level policy will execute. We hypothesise that the motion a frozen vision-language-action (VLA) policy predicts for a subtask is enough to judge whether that subtask is feasible, and we test this with Embodied Veto, a training-free wrapper for generative VLA policies. At each action chunk, the policy previews its end-effector trajectory for the active subtask against padded obstacle boxes, vetoes the subtask when the cost crosses a threshold, and switches to the candidate with the lowest previewed cost. We evaluate on three simulated benchmarks that pair LIBERO-90 with a fine-tuned pi0.5, LIBERO-Goal with SmolVLA, and CALVIN with X-VLA, with obstacles that block the default subtask and at least one alternative. Clean success, meaning success without any collision, reaches 0.86, 0.84, and 0.73 with Hard Selection, 0.29 to 0.49 above switching blindly after the same veto and 0.16 to 0.45 above 7B vision-language planners. The lead holds with ten times larger planners. With boxes estimated from the robot's RGB-D cameras on LIBERO-90 and CALVIN, Hard Selection reaches 0.74 and 0.49, still leading all baselines by 0.18 to 0.49, though 0.23 below simulator boxes on CALVIN. The gain is small when a single obstacle leaves most alternatives free, and all results are in simulation. Within these tested settings, a frozen policy's trajectory previews are sufficient to ground subtask selection.

</details>

---

### [[20_Research/Papers/具身智能/RoboAct-WorldVLA_Reinforcing_Action_Generation_with_a_Latent_Action-Understanding_World_Model|RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model]]

![[assets/2612.12818_figure.png|800]]

- **arXiv**: [2612.12818](https://arxiv.org/abs/2612.12818)
- **PDF**: https://arxiv.org/pdf/2612.12818
- **详细分析**: [[20_Research/Papers/具身智能/RoboAct-WorldVLA_Reinforcing_Action_Generation_with_a_Latent_Action-Understanding_World_Model|RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model]]
- **作者**: Zhiyuan Zhang, Jiaming Liang, Yuxin He, Junyu Shi, Zhengjie Zhang, Yong Sun, Yiqin MA, Danqi Yan, Linzhu Yue, Qiang Nie
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人
- **相关性评分**: 2.5（加权：具身智能 1.2，世界模型 0.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model》归入 具身智能、世界模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, RLBench, Real-World, RoboAct-WorldVLA, SpatialVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models have shown strong potential in robotic manipulation, but imitation-based training primarily encourages them to reproduce demonstrated actions. Such supervision does not explicitly require a model to capture the underlying action dynamics and interaction semantics. A policy may therefore lack intrinsic physical action understanding, generating motions that resemble demonstrations without assessing whether their consequences advance the task. In this regard, we propose RoboAct-WorldVLA, a framework that reinforces action generation with a latent action-understanding world model. Given candidate actions from a flow-based generator or a pretrained VLA policy, the world model predicts their future action representations in a pretrained disentangled latent space. A language-aligned action-value evaluator uses prior action representations to assess whether the predicted future changes align with the task goal, suppressing uncertain or task-inconsistent actions. The prior action representations are generated by an existing action representation encoder, RoboAct-CLIP, which disentangles action dynamics from subject/object features to encourage more generalizable action representations. RoboAct-WorldVLA is trained offline using demonstrations, failed trajectories, and counterfactual candidates, then further refined online in simulation with environment rewards that improve the action generator and calibrate the evaluator. Experiments on RLBench, ManiSkill3, and real-world manipulation show consistent improvements, with average success-rate gains of 3.6-9.0 percentage points for the evaluated VLA backbones. Ablation studies and future-feature prediction diagnostics further support the utility of the action-understanding representations and the resulting prediction-and-evaluation framework.

</details>

---

### [[20_Research/Papers/强化学习/Capturing_Inter-Task_Reinforcement_Learning_Dynamics_for_Adaptive_Task-Sampling|Capturing Inter-Task Reinforcement Learning Dynamics for Adaptive Task-Sampling]]

![[assets/2612.12802_first_page.png|800]]

- **arXiv**: [2612.12802](https://arxiv.org/abs/2612.12802)
- **PDF**: https://arxiv.org/pdf/2612.12802
- **详细分析**: [[20_Research/Papers/强化学习/Capturing_Inter-Task_Reinforcement_Learning_Dynamics_for_Adaptive_Task-Sampling|Capturing Inter-Task Reinforcement Learning Dynamics for Adaptive Task-Sampling]]
- **作者**: Rodrigo Coelho, Ahmed Hendawy, Georg Kruse, Carlo D'Eramo
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.22（加权：大模型 0.1，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Capturing Inter-Task Reinforcement Learning Dynamics for Adaptive Task-Sampling》归入 强化学习、世界模型、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：CAMRL, GridWorld, MTRL, Meta-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-Task Reinforcement Learning (MTRL) trains a single agent on multiple tasks simultaneously, potentially improving performance and sample efficiency through positive transfer. However, MTRL suffers from imbalanced learning: tasks progress at different rates and may interfere with one another. Prior work addresses this problem using specialized task-sampling strategies that prescribe, a priori, how experience should be allocated across tasks. We instead argue that task-sampling strategies should be learned directly from data. For that end, we introduce DynATS, a learned sampler that captures inter-task learning Dynamics for Adaptive Task Sampling. DynATS is trained across sets of tasks using Evolution Strategies to maximize the performance of the multi-task agent as a whole. On MTRL problems, DynATS outperforms existing sampling strategies in sample efficiency, on average. By construction, DynATS transfers seamlessly across task distributions and domains. We transfer a learned sampler trained only on discrete, grid-based task sets to unseen task sets from the same distribution and to unseen continuous-control tasks in MuJoCo and Meta-World, demonstrating that the learned strategies can generalize beyond the environments on which they were trained.

</details>

---

### [[20_Research/Papers/具身智能/Forget-Me-Not_Long-horizon_Visual_Memory_for_Humanoid_Control_with_Large-Scale_Reinforcement_Learning|Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning]]

![[assets/2612.12774_figure.png|800]]

- **arXiv**: [2612.12774](https://arxiv.org/abs/2612.12774)
- **PDF**: https://arxiv.org/pdf/2612.12774
- **详细分析**: [[20_Research/Papers/具身智能/Forget-Me-Not_Long-horizon_Visual_Memory_for_Humanoid_Control_with_Large-Scale_Reinforcement_Learning|Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning]]
- **作者**: Nico Bohlinger, Jan Peters, Carmelo Sferrazza
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 3.72（加权：具身智能 1.5，强化学习 0.96，世界模型 0.16，机器人 1.1）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning》归入 具身智能、机器人、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DeltaNet, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement Learning enables humanoids to learn agile whole-body skills directly from depth images. However, the real world is highly partially observable, so policies must be able to remember observations multiple seconds or even minutes ago. We propose Forget-Me-Not, an architecture that keeps a long-horizon visual memory for Reinforcement Learning policies in three ways. First, we build on Transformer-XL and let our policy attend over a context of past observation encodings, whose entries are managed not according to first-in-first-out but based on their attention scores. Second, we train an odometer network to estimate the robot's pose, which is used to tag each memory entry, and, in motion-tracking tasks, combined with the reference trajectory to reduce tracking drift. Third, we use auxiliary heads to predict height samples and other relevant privileged information to shape the memory representations. We apply Forget-Me-Not to challenging locomotion, loco-manipulation, and motion-tracking tasks that require long-horizon memory. Forget-Me-Not enables the Unitree G1, with a front-facing depth camera, to walk over stepping stones forward, wait for a specified time, and then walk back over the stones that are no longer visible or carry back a box that fully occludes the view. In a cluttered environment, Forget-Me-Not enables the G1 to follow motion trajectories accurately, while avoiding obstacles in front and behind it, and substantially reducing the tracking drift in the horizontal plane on chains of reference motions of up to 10 minutes.

</details>

---

### [[20_Research/Papers/强化学习/S2B-STAR_From_Counterfactual_Shadows_to_Boundary_Feedback_in_Safe_Reinforcement_Learning|S2B-STAR: From Counterfactual Shadows to Boundary Feedback in Safe Reinforcement Learning]]

![[assets/2612.12642_figure.png|800]]

- **arXiv**: [2612.12642](https://arxiv.org/abs/2612.12642)
- **PDF**: https://arxiv.org/pdf/2612.12642
- **详细分析**: [[20_Research/Papers/强化学习/S2B-STAR_From_Counterfactual_Shadows_to_Boundary_Feedback_in_Safe_Reinforcement_Learning|S2B-STAR: From Counterfactual Shadows to Boundary Feedback in Safe Reinforcement Learning]]
- **作者**: Zeqiao Li, Yijing Wang, Haoyu Wang, Zheng Li, Zhiqiang Zuo
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《S2B-STAR: From Counterfactual Shadows to Boundary Feedback in Safe Reinforcement Learning》归入 强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Finite-Set。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Anticipating risky actions before execution is important for safe reinforcement learning (RL), yet the most informative counterfactual actions are often precisely those that should remain unexecuted. A learned cost critic can score these actions, but without observed costs or successor states they cannot directly provide Bellman supervision. To turn counterfactual risk into real training feedback, we propose Shadow-to-Boundary Structured Testing of Action-Space Risk (S2B-STAR), a model-free method for counterfactual shadow auditing and boundary-data collection. At each audited state, recent actor drift defines an update-prioritized search geometry, while twin cost critics rank a finite set of structured shadows. S2B-STAR treats the top-scored shadow as a direction, searches a finite grid from the deterministic actor action toward it, and executes the farthest grid point whose prefix remains score-feasible. The resulting transition supplies observed reward, cost, and successor feedback, while detached audit metadata reweights cost-critic Bellman regression. We characterize finite-set shadow aggregation, update-prioritized linearized risk ascent, routing-induced target shift, and finite-grid prefix transfer. Experiments on continuous-control safety benchmarks show improved joint return--cost performance, stronger hidden-risk discovery, lower false-safe rates for projected boundary actions, improved immediate-cost ranking, and modest computational overhead.

</details>

---

### [[20_Research/Papers/具身智能/PhaseTex_Phase-Guided_Multi-View_Texture_Attacks_on_Vision-Language-Action_Models|PhaseTex: Phase-Guided Multi-View Texture Attacks on Vision-Language-Action Models]]

![[assets/2612.12638_figure.png|800]]

- **arXiv**: [2612.12638](https://arxiv.org/abs/2612.12638)
- **PDF**: https://arxiv.org/pdf/2612.12638
- **详细分析**: [[20_Research/Papers/具身智能/PhaseTex_Phase-Guided_Multi-View_Texture_Attacks_on_Vision-Language-Action_Models|PhaseTex: Phase-Guided Multi-View Texture Attacks on Vision-Language-Action Models]]
- **作者**: Haichao Wang, Xin Li, Li Zhou, Dongxi Li, Mingqiang Wei, Yanwen Guo
- **cs 子类**: cs.AI, cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.8，机器人 0.2）
- **关联关键词**: Multimodal, Robotics, Security

#### 研究背景与动机

《PhaseTex: Phase-Guided Multi-View Texture Attacks on Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, Physical-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models enable versatile robotic manipulation, yet their reliance on visual observations exposes them to adversarial perturbations on the objects they manipulate. Existing object-texture attacks optimize action or feature deviations to effectively disrupt source models, but their effectiveness drops substantially in cross-model tests. We introduce PhaseTex, a phase-guided object-texture attack optimized on a white-box surrogate for black-box transfer across VLA models, grounding texture optimization in the behaviors required for task completion. PhaseTex couples phase-stratified sampling with phase-conditioned objectives that disrupt approach, grasp, carry, and place. We complement these behavioral objectives with action-pixel deviation (APD), which jointly increases deviations in continuous actions and normalized input pixels from clean references. PhaseTex's multi-view extension, MV-PhaseTex, jointly optimizes a shared texture over paired external- and wrist-camera observations through a frozen surrogate, expanding the visual coverage of the attack objective. Experiments on LIBERO demonstrate strong source-model disruption and cross-model attack effectiveness. On LIBERO-Spatial, PhaseTex achieves a 95.4% task failure rate on OpenVLA; MV-PhaseTex reaches 97.8% after transfer to OpenVLA-OFT, compared with 70.6% for Tex3D, while retaining strong attack effectiveness on the source model.

</details>

---

### [[20_Research/Papers/具身智能/Observation-Guided_Coordination_of_Geometry_and_Local_VLA_Policies_for_Long-Horizon_Manipulation|Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation]]

![[assets/2612.12633_first_page.png|800]]

- **arXiv**: [2612.12633](https://arxiv.org/abs/2612.12633)
- **PDF**: https://arxiv.org/pdf/2612.12633
- **详细分析**: [[20_Research/Papers/具身智能/Observation-Guided_Coordination_of_Geometry_and_Local_VLA_Policies_for_Long-Horizon_Manipulation|Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation]]
- **作者**: Huacong Xu, Guang Qi, Haobo Tan, Yunyi Ding, Lihong Wu, Shumeng Xia, Yuxuan Xi, Yitong Li
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, we introduce a stateful agentic execution harness that coordinates geometric tools and a local vision-language-action (VLA) policy through observation-guided handoffs. A single code-writing planner connects target localization, geometric preparation, VLA contact and extraction, visual review, transport, placement, and outcome verification. A visual Monitor inside the VLA tool separates candidate capture from verified extraction and checks placement readiness before release. Approved release is followed by explicit gripper-opening completion and planner inspection of object support. Handoffs use RGB observations and robot proprioception rather than simulator contact truth. Position memory and adapted task skills provide persistent context and execution guidance. Across 50 RoboCasa tasks with 30 retained episodes per task, the Monitor hybrid achieves 85.60% success with adapted skills and 66.13% without task-specific notes. An overlapping extension to 39 episodes per task yields 85.95% and 66.56%, respectively. In the 30-trial cohort, adapted skills reduce mean VLA calls by 15.5% and control steps by 11.1%. The VLA tool path accounts for most recorded tool-call wall time, including visual checks and opening completion, while geometry contributes more control steps. Existing skills comparisons, tool traces, visual-check records, and token-cost analysis characterize executor cooperation. We report infrastructure-error replacement and state-matching sensitivity, and interpret the results as evidence for the implemented coordination workflow and task-guidance package.

</details>

---

### [[20_Research/Papers/强化学习/AnyTool-Agent_API-Guided_Tool_Use_for_Data-Scarce_Ecosystems_via_Execution-Grounded_Policy_Optimization|AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization]]

![[assets/2612.12533_figure.png|800]]

- **arXiv**: [2612.12533](https://arxiv.org/abs/2612.12533)
- **PDF**: https://arxiv.org/pdf/2612.12533
- **详细分析**: [[20_Research/Papers/强化学习/AnyTool-Agent_API-Guided_Tool_Use_for_Data-Scarce_Ecosystems_via_Execution-Grounded_Policy_Optimization|AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization]]
- **作者**: Haowen Gao, Shasha Guo, Liang Pang, Haoran Chen, Zhaoyang Liu, Huawei Shen, Xueqi Cheng
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.5（加权：大模型 0.5，强化学习 1）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：AppWorld, ToolRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Adapting tool-using agents to new API ecosystems presents two challenges. First, the scarcity of demonstrations involving unfamiliar APIs limits the initial policy's ability to generate successful trajectories. Under binary outcome rewards, GRPO assigns zero advantages when all rollouts in a group fail. Second, vanilla GRPO assigns a uniform trajectory-level advantage across generated tokens, overlooking differences among necessary, redundant, and erroneous API calls. We introduce AnyTool-Agent, a two-stage framework that leverages API specifications and sandbox execution to address these challenges. API-Guided Compositional Synthesis constructs tasks bottom-up from target API combinations and existing environment entities. Expert trajectories that pass semantic verification provide supervised fine-tuning demonstrations, while their core API sequences, after successful replay in fresh sandboxes, provide verified references for reinforcement learning. Execution-Grounded Policy Optimization (EGPO) combines reference matching, deterministic execution feedback, and within-group scarcity weighting of reference APIs to score actions without additional model inference during RL. Centered action scores multiplicatively reweight the outcome advantage while preserving the sum of action-level advantages within each trajectory. On AppWorld, our synthesis method covers 2.4 times as many distinct APIs as random exploration at 800 retained tasks per method. Compared with an AppWorld adaptation of APIGen-MT, our method yields 2.16 times as many verified demonstrations per recorded token and, under matched demonstration counts and SFT budgets, improves SFT avg@4 by 10.26 percentage points. Across three backbones on AppWorld and two on BFCL multi-turn, EGPO improves avg@4 over vanilla GRPO by 2.53-6.60 and 3.81-7.38 percentage points, respectively, from matched SFT initializations.

</details>

---

### [[20_Research/Papers/大模型/Rosetta_Reinforcement_Learning_for_Binary_Decompilation_via_Differential_Execution|Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution]]

![[assets/2612.12500_first_page.png|800]]

- **arXiv**: [2612.12500](https://arxiv.org/abs/2612.12500)
- **PDF**: https://arxiv.org/pdf/2612.12500
- **详细分析**: [[20_Research/Papers/大模型/Rosetta_Reinforcement_Learning_for_Binary_Decompilation_via_Differential_Execution|Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution]]
- **作者**: Rahul Chandelkar
- **cs 子类**: cs.AI, cs.CR, cs.LG, cs.SE
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.22（加权：大模型 0.1，强化学习 0.96，世界模型 0.16）
- **关联关键词**: LLM, RL, Security

#### 研究背景与动机

《Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution》归入 强化学习、世界模型、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：HumanEval。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

LLM decompiler refiners rewrite noisy static-decompiler pseudocode into cleaner C, yet models trained with supervised cross-entropy or sparse unit tests often fail agreement on verifier-tested behaviour, hallucinate symbols, and silently erase memory-safety vulnerabilities (Crash Absence). We introduce Rosetta, a 3.4B-active rank-32 LoRA family on Inkling-2-Mini (Rosetta, zero-thinking Rosetta-Fast, and an optional blind repair loop Rosetta-Repair on the same weights) trained over free Ghidra 12.2 inputs via four-stage reinforcement learning (GSPO, privileged-teacher Decomp-SDPO, and KL-anchored GSPO) on 5,908 tasks with no duplicate or near-duplicate rows detected by our audit. Every rollout is graded inside a bubblewrap sandbox by a four-gate verifier combining differential fuzzing, AddressSanitizer/UBSan, explicit Crash Parity, behaviour-gated readability, and AST anti-invention checks. On HumanEval-Decompile Track B, Rosetta's output passes the re-execution tests on 85.37% of stripped binaries, compared with 76.83% for the same backbone before post-training, using the same prompt and inference effort setting, while generating 62% fewer tokens. At higher effort, it achieves 86.59% re-execution on Track B and 81.09% exact agreement on differential fuzz tests across eight benchmarks (N = 1,481). On 454 out-of-distribution builds spanning 169 functions, it reaches 91.41%, a 3 74-point gain over the base model (paired, function-clustered 95% CI: 0.66-6.77 points), and yields 78/108 live ASan-verified PoCs under an independent Qwen3.8-27B security auditor (3.39x Raw Ghidra). With up to two rounds of repair using feedback from the binary, the same model reaches 90.48% across all eight benchmarks and 95.59% on the out-of-distribution builds without access to ground-truth signatures.

</details>

---

### [[20_Research/Papers/具身智能/Kinex_One_Self-Improving_Agent_for_Every_Robot|Kinex: One Self-Improving Agent for Every Robot]]

![[assets/2612.12448_figure.png|800]]

- **arXiv**: [2612.12448](https://arxiv.org/abs/2612.12448)
- **PDF**: https://arxiv.org/pdf/2612.12448
- **详细分析**: [[20_Research/Papers/具身智能/Kinex_One_Self-Improving_Agent_for_Every_Robot|Kinex: One Self-Improving Agent for Every Robot]]
- **作者**: Chenxiao Gao, Rushi Qiang, Haitong Ma, Yizhou Zhao, Huijie Tang, Yuyang Zhang, Lening Li, Na Li, Bo Dai
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 3.1（加权：具身智能 0.9，大模型 0.7，机器人 1.5）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Kinex: One Self-Improving Agent for Every Robot》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Kinex-Sim, Real-Sim, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Coding agents now excel at software engineering, yet controlling physical robots remains difficult without a general embodied harness. Existing harnesses rely on rigid task-specific wrappers, suffer from timing mismatches between simulation and hardware, and expose static tools that cannot accumulate experience. We present the Kinex agent, which equips any foundation model with a general and self-improving robotics harness, allowing it to operate across diverse robot morphologies in both simulation and the real world. Kinex structures robot control into three layers, comprising a Device layer of modular ROS 2 interfaces, an Execution layer orchestrating them via Python asyncio over a persistent runtime with a unified world clock for sim-to-real alignment, and a Skill layer of progressively disclosed procedural guidance. Beyond interactive control, Kinex supports two self-improving deployment modes: Code-as-Policy distills a standalone task program that runs with zero LLM calls, while Code-as-Skill distills a reusable, task-agnostic library of tools and skills that an LLM agent invokes at runtime, transferring across unseen tasks and models. Empirically, on RoboDojo at the highest reasoning effort, Kinex with only raw primitives operates purely zero-shot without prior task knowledge and reaches 77.4% success at up to 4.8x lower API cost than baseline harnesses, while self-improvement via Code-as-Skill raises this to 79.8%. On RoboCasa, Code-as-Skill doubles zero-shot success from 41% to 82% and transfers directly across unseen models. In real-world trials on a physical bimanual robot, Kinex simplifies hardware onboarding and achieves zero-shot control with 32% lower wall time and 49% lower API cost on average than baseline harnesses, while simulation-distilled Code-as-Policy programs transfer zero-shot to cut execution time by over 3x with zero LLM calls at runtime.

</details>

---

### [[20_Research/Papers/大模型/SRGuard_Step-by-Step_Reasoning_Guard_Against_Indirect_Prompt_Injection_in_LLM_Agents|SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents]]

![[assets/2612.12436_first_page.png|800]]

- **arXiv**: [2612.12436](https://arxiv.org/abs/2612.12436)
- **PDF**: https://arxiv.org/pdf/2612.12436
- **详细分析**: [[20_Research/Papers/大模型/SRGuard_Step-by-Step_Reasoning_Guard_Against_Indirect_Prompt_Injection_in_LLM_Agents|SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents]]
- **作者**: Qiang Yu, Chuanyi Liu
- **cs 子类**: cs.AI, cs.CL, cs.CR, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.15（加权：大模型 1.15）
- **关联关键词**: LLM, Agent, Security

#### 研究背景与动机

《SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Indirect prompt injection (IPI) embeds malicious instructions in tool responses and induces large language model (LLM) agents to issue unauthorized tool calls. Existing defenses either leave a high attack success rate (ASR) or block most attacks at the cost of a marked drop in task completion. We propose SRGuard, which derives the verdict on each tool call through guided step-by-step reasoning. Security rules prefilled by the server constrain the reasoning space, and fixed provenance questions guide the auditor in tracing the sources of the call arguments and trigger words before it outputs a four-level verdict. The auditor, Qwen3-8B fine-tuned with low-rank adaptation (LoRA), and a defense server together constitute SRGuard. On the seven AgentDojo and AgentDyn suites, against 11 baseline defenses, SRGuard reaches an ASR of 0.8% to 2.3% on AgentDojo and 1.1% to 3.5% on AgentDyn, where its Utility exceeds that of CaMeL, DRIFT and Progent. The reasoning-based guard StepGuard reaches 5.6%-22.6% and 14.2%-29.8%, respectively; compared with it, SRGuard keeps a similar Utility under attack on AgentDojo and trades a lower Utility on AgentDyn for this ASR reduction. Under five white-box adaptive attacks, its ASR is 1.7% to 3.3%.

</details>

---

### [[20_Research/Papers/强化学习/Adaptive_Traffic_Signal_Control_at_the_Pingit_Intersection_A_Comparative_Study_of_Deep_Q-Network_and_Deep_Deterministic_Policy_Gradient_Meth|Adaptive Traffic Signal Control at the Pingit Intersection: A Comparative Study of Deep Q-Network and Deep Deterministic Policy Gradient Methods]]

![[assets/2612.12362_figure.png|800]]

- **arXiv**: [2612.12362](https://arxiv.org/abs/2612.12362)
- **PDF**: https://arxiv.org/pdf/2612.12362
- **详细分析**: [[20_Research/Papers/强化学习/Adaptive_Traffic_Signal_Control_at_the_Pingit_Intersection_A_Comparative_Study_of_Deep_Q-Network_and_Deep_Deterministic_Policy_Gradient_Meth|Adaptive Traffic Signal Control at the Pingit Intersection: A Comparative Study of Deep Q-Network and Deep Deterministic Policy Gradient Methods]]
- **作者**: Muchammad Daniyal Kautsar, Ridwan Akmal, William Hilmy Susatyo, Putu Annand Kurnia Iswari, Syukron Abu Ishaq Alfarozi
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.4（加权：大模型 0.2，强化学习 1.2）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《Adaptive Traffic Signal Control at the Pingit Intersection: A Comparative Study of Deep Q-Network and Deep Deterministic Policy Gradient Methods》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：DRL, MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Urban traffic congestion is a common issue that leads to significant economic costs, increased air pollution, and a decline in overall quality of life. Traditional fixed-time traffic signal controllers are often incapable of responding to dynamic traffic flows, further contributing to congestion at key intersections. This paper addresses this challenge by investigating the fundamental policy trade-offs between value-based and policy-based deep reinforcement learning (DRL) at the notoriously congested Pingit Intersection in Yogyakarta, Indonesia. We compare two prominent algorithms: the discrete-action Deep Q-Network (DQN) and the continuous-control Deep Deterministic Policy Gradient (DDPG). A high-fidelity microscopic traffic simulation, calibrated against real-world data collected via CCTV and processed using a fine-tuned YOLOv8 model, serves as the training and evaluation environment. Our findings show that both DRL-based agents outperform the baseline system by a considerable margin, reducing peak-hour mean queue lengths by up to 21\%. The comparative analysis reveals a critical insight: while the DDPG agent excels at maximizing throughput on high-traffic roads, the DQN agent provides a more balanced performance, resulting in greater fairness across the intersection. This research demonstrates that the choice of DRL architecture is a crucial policy decision, quantifying the trade-off between maximizing throughput and ensuring system-wide fairness.

</details>

---

### [[20_Research/Papers/机器人/MotionAlign_Motion-Guided_Spatial_Alignment_for_Human--Robot_Calibration|MotionAlign: Motion-Guided Spatial Alignment for Human--Robot Calibration]]

![[assets/2612.12243_figure.png|800]]

- **arXiv**: [2612.12243](https://arxiv.org/abs/2612.12243)
- **PDF**: https://arxiv.org/pdf/2612.12243
- **详细分析**: [[20_Research/Papers/机器人/MotionAlign_Motion-Guided_Spatial_Alignment_for_Human--Robot_Calibration|MotionAlign: Motion-Guided Spatial Alignment for Human--Robot Calibration]]
- **作者**: Tianyi Wang, Khoa Nguyen, Ashwin Bardhwaj, Zihan Zhou, Jiseop Byeon, Christian Claudel, Alexandre Bayen
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《MotionAlign: Motion-Guided Spatial Alignment for Human--Robot Calibration》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Accurate spatial alignment between heterogeneous agents is essential for human--robot collaboration but remains challenging due to asymmetric sensing perspectives, geometric degeneracy, association ambiguity, and independently accumulated localization drift. To address these problems, this paper proposes MotionAlign, a motion-guided spatial alignment framework for automatic human--robot calibration using onboard RGB-D observations and odometry from both headsets and robots, without fiducial markers or prior alignment. Without any robot detector or appearance model, MotionAlign identifies the robot among anonymous moving objects by matching their observed motion to its communicated odometry, jointly estimating this association and the inter-frame transformation. An analytical observability characterization establishes the relationship between trajectory dispersion, yaw uncertainty, and rotational ambiguity, enabling fusion of odometry- and geometry-based constraints. A multi-hypothesis estimator integrates motion, geometric, and visibility evidence to resolve competing alignments and realize confidence-aware commitment and recovery. On a real walk, MotionAlign achieves median and 90th-percentile overlay errors of 0.10 m and 0.20 m, respectively, reducing the median by 75% and the 90th percentile by 89% relative to a one-time AprilTag alignment followed by odometry. In replay-based tests involving synthetic competing movers, MotionAlign eliminates incorrect initial commitments when the robot remains visible and recovers from incorrect commitments under intermittent visibility.

</details>

---

### [[20_Research/Papers/强化学习/Scalable_Simulation_of_Humanoid_Walking_on_Sand_with_Learned_Contact|Scalable Simulation of Humanoid Walking on Sand with Learned Contact]]

![[assets/2612.12146_figure.png|800]]

- **arXiv**: [2612.12146](https://arxiv.org/abs/2612.12146)
- **PDF**: https://arxiv.org/pdf/2612.12146
- **详细分析**: [[20_Research/Papers/强化学习/Scalable_Simulation_of_Humanoid_Walking_on_Sand_with_Learned_Contact|Scalable Simulation of Humanoid Walking on Sand with Learned Contact]]
- **作者**: Mohammad Amin Nabian, Mohammadmehdi Ataei, Junnosuke Kamohara, Clemens Schwarke, Yunrong Guo, Yashraj Narang, Gilles Daviet, Sanjay Choudhry
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: RL

#### 研究背景与动机

《Scalable Simulation of Humanoid Walking on Sand with Learned Contact》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Training humanoid walking policies on sand requires predicting how yielding terrain changes foot contact forces. The material point method (MPM) resolves this interaction accurately, but simulating particles makes policy training expensive. We test whether explicit particles can be replaced during training by the deforming local sand surface, the geometry of the intruding body, and its recent motion. We introduce Neural Sand Contact (NeSC), a learned contact surrogate coupled to a rigid-body simulator. Trained only on scripted MPM contacts, NeSC updates a terrain elevation map, predicts for each surface element of the foot the maximum force the sand can resist in a given direction of motion, and applies the contact force and torque within these limits that most reduce the foot's kinetic energy (maximum dissipation). On held-out MPM contacts with prescribed body motions, NeSC nearly halves force prediction error relative to resistive force theory (RFT), a widely used reduced-order model of granular resistive forces, fitted to MPM contacts (32.1 % versus 60.7 % normalized RMSE). Humanoid policies trained with NeSC on planar sand transfer zero-shot to a full MPM sand bed across flat, sloped, and unseen uneven terrains without falling, matching policies trained in local moving-patch MPM in speed tracking (89-96 % versus 85-90 % of commanded speed). In three hardware trials, a NeSC-trained policy walks on real sand tilted up to 20 degrees. These results suggest that a learned contact model can replace particle simulation for humanoid walking on sand, and its higher throughput accelerates policy training 60-fold (120 to 2 GPU-hours).

</details>

---

### [[20_Research/Papers/具身智能/Fully_On-Board_Real-Time_Multimodal_VLA_Navigation_on_Embedded_Hardware|Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware]]

![[assets/2612.12066_figure.png|800]]

- **arXiv**: [2612.12066](https://arxiv.org/abs/2612.12066)
- **PDF**: https://arxiv.org/pdf/2612.12066
- **详细分析**: [[20_Research/Papers/具身智能/Fully_On-Board_Real-Time_Multimodal_VLA_Navigation_on_Embedded_Hardware|Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware]]
- **作者**: Peter Böhm, Saimunur Rahman, Abdelwahed Khamis, Sagun Man Singh Shrestha, Chris McCool, Peyman Moghadam
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.9（加权：具身智能 2.1，大模型 0.3，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AsyncVLA, DyQ-VLA, LiteVLA, MQA, MultimodalVLA, OmniVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models bring foundation-model perception to robot navigation, but they are commonly evaluated with the model off-board, while a robot in the field must run its policy on an embedded computer. We propose a deployment method that brings GemNav, a Gemma-4-based navigation VLA, fully on-board NVIDIA Jetson Thor and Orin: a single-forward discrete readout that removes the autoregressive action-decoding loop, a strongly-typed TensorRT export with precision assigned per component by graph surgery, and behavioral validation gates. The deployed engines run one control tick in 261 ms on Thor and 398 ms on Orin, track the PyTorch reference to within centimeters per goal modality, and reproduce its obstacle-avoidance behavior; with the same checkpoint, the autoregressive path takes 962 ms. An empirical study of the remaining deployment levers finds that on this hardware integer quantization buys memory at the cost of latency and energy: four-bit weights cut peak memory by about 30% but add 42-138% latency and lose the image-goal modality. Export failures are silent, and an engine can build, emit plausible trajectories, and be blind; the proposed gates catch what offline parity metrics miss.

</details>

---

### [[20_Research/Papers/具身智能/RoboCommons_Open,_Evolving_Evaluation_for_Generalist_Robot_Policies|RoboCommons: Open, Evolving Evaluation for Generalist Robot Policies]]

![[assets/2612.12064_figure.png|800]]

- **arXiv**: [2612.12064](https://arxiv.org/abs/2612.12064)
- **PDF**: https://arxiv.org/pdf/2612.12064
- **详细分析**: [[20_Research/Papers/具身智能/RoboCommons_Open,_Evolving_Evaluation_for_Generalist_Robot_Policies|RoboCommons: Open, Evolving Evaluation for Generalist Robot Policies]]
- **作者**: Yi Ru Wang, Carter Ung, Evan Gubarev, Christopher Tan, Max Argus, Florian Shkurti, Homanga Bharadhwaj, Siddhartha Srinivasa, Dieter Fox
- **cs 子类**: cs.AI, cs.HC, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《RoboCommons: Open, Evolving Evaluation for Generalist Robot Policies》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Gen2Sim, GenSim, LiveBench, RLBench, RoboEval。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalist robotic manipulation policies are expanding in capability, yet their evaluation remains largely confined to tasks anticipated at benchmark design time. We introduce RoboCommons, a language-driven, multi-framework harness for open-ended evaluation that enables users to specify behaviors they wish to evaluate and translates these requests into verified, executable tasks within existing manipulation frameworks. Generated tasks accumulate in a shared, searchable repository, enabling researchers to construct targeted evaluations and continually expand evaluation coverage. Across three manipulation frameworks and more than 300 generated tasks, we show that repository growth increases measured task diversity across language, visual observations, and motion. Our automated verifier achieves 98.5% correctness among accepted tasks under human adjudication while retaining 93.6% of valid tasks. A 26-participant user study demonstrates significantly higher usability and lower perceived workload compared to GenSim and Cursor. Evaluating eight policies across 15 policy-framework combinations and 35,000 episodes, we show that targeted task families and linked variations reveal capability gaps obscured by aggregate success rates, while difficulty-calibrated ratings enable efficient policy comparison under incomplete evaluation coverage and adaptive task selection. Together, these results establish a foundation for robotic evaluation as an extensible, cumulative process that evolves alongside the capabilities it seeks to measure.

</details>

---

### [[20_Research/Papers/强化学习/Acting_on_an_Observational_Log_Offline_Reinforcement_Learning_Agents_Cannot_Identify_What_Their_Actions_Cause_from_the_Log_Alone|Acting on an Observational Log: Offline Reinforcement Learning Agents Cannot Identify What Their Actions Cause from the Log Alone]]

![[assets/2612.12016_first_page.png|800]]

- **arXiv**: [2612.12016](https://arxiv.org/abs/2612.12016)
- **PDF**: https://arxiv.org/pdf/2612.12016
- **详细分析**: [[20_Research/Papers/强化学习/Acting_on_an_Observational_Log_Offline_Reinforcement_Learning_Agents_Cannot_Identify_What_Their_Actions_Cause_from_the_Log_Alone|Acting on an Observational Log: Offline Reinforcement Learning Agents Cannot Identify What Their Actions Cause from the Log Alone]]
- **作者**: Mauricio Gonzalez-Soto
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.52（加权：大模型 0.4，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Acting on an Observational Log: Offline Reinforcement Learning Agents Cannot Identify What Their Actions Cause from the Log Alone》归入 强化学习、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

When an agent acts, we normally take it to be doing something to the world rather than observing it. Reinforcement learning inherits this way of speaking and routinely reads the transition kernel \(P(s'\mid s,a)\) as a description of what the action produces. This reading is harmless when it is stipulated as part of the model, but it becomes a substantive claim when it is inferred from data. An offline agent never intervenes while it learns, and in the large-sample limit the one-step content of its log is an observational kernel \(P_{\mathrm{obs}}(s',a\mid s)\); we ask whether this kernel determines the interventional law \(P(s'\mid \doop(a),s)\). We first give two finite causal graphical models that induce the same observational kernel but disagree under intervention: in one the logged action causes the next state; in the other a latent variable drives both, and the action does nothing. We then show that the same ambiguity arises for every observational kernel, and that a two-step version, in which the confounder is affected by the earlier action, does not repair it. Confounding of this kind is standard in causal inference; our concern is what it implies for offline agency. We separate execution, the capacity to set the action variable, from warrant, evidence that settles at least one comparison between the consequences of the available actions. A deployed offline agent satisfies the first condition but not the second: its log cannot establish that its actions differ in their causal consequences, that they are equivalent, or that one is better.

</details>

---

### [[20_Research/Papers/具身智能/Glance_to_Update,_One_Pass_to_Decide_Real-Time_Vision-Language-Action_Models_for_Autonomous_Driving|Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving]]

![[assets/2612.12009_figure.png|800]]

- **arXiv**: [2612.12009](https://arxiv.org/abs/2612.12009)
- **PDF**: https://arxiv.org/pdf/2612.12009
- **详细分析**: [[20_Research/Papers/具身智能/Glance_to_Update,_One_Pass_to_Decide_Real-Time_Vision-Language-Action_Models_for_Autonomous_Driving|Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving]]
- **作者**: Arash Akbari, Nirav Savaliya, Vikrant Nagpure, Haruya Ishikawa, Yuki Kizumi, Yanzhi Wang, Nakul Agarwal
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, Agent, RL

#### 研究背景与动机

《Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AlpaSim, AutoVLA, DynVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models are emerging as a promising paradigm for autonomous driving, but their latency poses substantial challenges for real-time deployment. Two operations account for much of this cost: processing multi-camera visual histories and generating reasoning token by token. To overcome these limitations, we propose GlanceDrive, an acceleration framework for driving VLAs with three parts. First, Glance uses a small encoder to summarize changes since the last Look as compact delta tokens, which the VLA reads through gated attention alongside the Look's cached context. Second, a Gaze Policy dynamically selects Look (read all camera frames), Glance (read compact visual updates), or Hold (follow the current plan). Third, One-Pass Decide scores candidate decision phrases in a single forward pass and plans from the selected phrase's cached representation. We also introduce a real-time AlpaSim protocol that advances the vehicle on its previous plan during measured inference delays, revealing consequences hidden by standard evaluation that pauses for predictions. Across PhysicalAI-AV and nuReasoning, open-loop speedups in average computation per timestep reach 9.3-10.1$\times$ for Alpamayo 1.5, 2.0-2.2$\times$ for FlashDrive and 6.1-8.6$\times$ for Qwen-Drive-1.0, respectively, with comparable or lower minADE and improved nuReasoning planning scores. On standard (offline) closed-loop AlpaSim, GlanceDrive maintains comparable driving quality at 4.5$\times$ lower simulation-step latency; real-time evaluation preserves its standard-evaluation driving quality as slower baselines deteriorate.

</details>

---

### [[20_Research/Papers/强化学习/A_Survey_of_Expectation-Maximization_Methods_for_Policy_Optimization_in_Deep_Reinforcement_Learning|A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning]]

![[assets/2612.11873_first_page.png|800]]

- **arXiv**: [2612.11873](https://arxiv.org/abs/2612.11873)
- **PDF**: https://arxiv.org/pdf/2612.11873
- **详细分析**: [[20_Research/Papers/强化学习/A_Survey_of_Expectation-Maximization_Methods_for_Policy_Optimization_in_Deep_Reinforcement_Learning|A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning]]
- **作者**: Adrian Mircea Nenu, Satya Prakash Dash, Victor M. Yeom-Song, Yingxiao Huo, Beining Zhang, Yihe Zhou, Hossein Abdi, Brendan Bennett, Samuel Kaski, Mingfei Sun
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 机器人
- **相关性评分**: 3.12（加权：强化学习 2.56，世界模型 0.36，机器人 0.2）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning》归入 强化学习、世界模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Policy optimization is a central problem in reinforcement learning (RL) for which many approaches have been developed to address convergence, stability, and sample efficiency. Expectation-Maximization (EM) brings a probabilistic perspective on policy optimization, viewing it as maximum-likelihood estimation in a latent-variable model, spanning continuous control and robotics, offline RL, preference-based alignment of large language models, self-training with verifiable rewards, learning in world models, diffusion and flow-matching models. In this view, optimality is introduced as observed evidence, and policy optimization is accomplished by inferring which actions are most likely conditioned on achieving future returns. We survey and unify EM-based methods for policy optimization in deep RL through a framework that we term materialize-then-project. In the canonical E-step, a non-parametric target policy is materialized by reweighting an anchor policy by exponentiated advantages, and in the M-step, a parametric policy is projected onto that target through weighted maximum-likelihood estimation. We organize the surveyed literature according to modifications that methods make to the canonical EM loop's E-step or M-step. In addition, we consolidate the practical implementation techniques, including temperature adaptation, advantage estimation and filtering, and trust-region constraints. Finally, we empirically examine a subset of these techniques and provide diagnostics, code-level optimizations, and reproducible implementations.

</details>

---

### [[20_Research/Papers/强化学习/When_the_Loop_Closes_Diagnosing_and_Repairing_RLVR_for_Small_Tool-Use_Agents|When the Loop Closes: Diagnosing and Repairing RLVR for Small Tool-Use Agents]]

![[assets/2612.11854_first_page.png|800]]

- **arXiv**: [2612.11854](https://arxiv.org/abs/2612.11854)
- **PDF**: https://arxiv.org/pdf/2612.11854
- **详细分析**: [[20_Research/Papers/强化学习/When_the_Loop_Closes_Diagnosing_and_Repairing_RLVR_for_Small_Tool-Use_Agents|When the Loop Closes: Diagnosing and Repairing RLVR for Small Tool-Use Agents]]
- **作者**: Ajitabh Kumar
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 世界模型
- **相关性评分**: 1.17（加权：大模型 0.65，强化学习 0.36，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《When the Loop Closes: Diagnosing and Repairing RLVR for Small Tool-Use Agents》归入 大模型、强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：FinAgent-Eval, Qwen-AgentWorld, TRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Single-turn reinforcement learning with verifiable rewards (RLVR) is the default recipe for post-training small tool-use agents after supervised fine-tuning (SFT) on distilled trajectories. We report a controlled null result: across seven RLVR objective formulations, spanning token-, sequence-, chunk-, and multi-objective-level ratios, sharing one anchor checkpoint, reward stack, and training budget, no formulation improves over its SFT initialization beyond seed noise. Training telemetry reveals why. On-policy importance ratios degenerate to unity, within-group reward variance collapses early, and the dominant evaluation failures, multi-turn trajectory pathologies such as redundant-reload loops, never occur inside single-turn rollouts, leaving the reward blind. Raising rollout entropy extends gradient-alive windows yet moves outcomes by nothing: the bottleneck is information, not exploration. We close the loop by executing the tool loop during rollout so the same rewards observe whole trajectories. This repairs the smallest model's collapse: the 2B SFT anchor, which completes only 4.3% of evaluation trajectories, reaches 58.7% under multi-turn GRPO (p = 4.5e-129, n = 3 seeds), matching a 4B SFT agent at half the parameters; and grounded finals (answers traceable to tool payloads) rise in lockstep, 3.7% to 56.0%. Checkpoint analysis traces the gain to the pre-saturation window: 48 of 52 points land by step 25; later steps neither help nor preserve the peak. Whether credit is assigned per trajectory or per turn is secondary (p = .086, consistent across seeds): once outcome rewards saturate at structural correctness, per-turn signal is largely redundant and the binding constraint shifts to reward informativeness. Two infrastructure masquerades each moved scores 10-14 points before trace forensics exposed them. We contribute the diagnosis, the repair, and the forensic protocol behind both.

</details>

---

### [[20_Research/Papers/大模型/Learning_When_to_Release,_Revise,_or_Escalate_Language_Model_Decisions_with_CRDO-AC_Architecture|Learning When to Release, Revise, or Escalate Language Model Decisions with CRDO-AC Architecture]]

![[assets/2612.11820_first_page.png|800]]

- **arXiv**: [2612.11820](https://arxiv.org/abs/2612.11820)
- **PDF**: https://arxiv.org/pdf/2612.11820
- **详细分析**: [[20_Research/Papers/大模型/Learning_When_to_Release,_Revise,_or_Escalate_Language_Model_Decisions_with_CRDO-AC_Architecture|Learning When to Release, Revise, or Escalate Language Model Decisions with CRDO-AC Architecture]]
- **作者**: Lucas Zarzeczny
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.22（加权：大模型 0.5，强化学习 0.56，世界模型 0.16）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《Learning When to Release, Revise, or Escalate Language Model Decisions with CRDO-AC Architecture》归入 强化学习、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：可见文本中未给出明确实验数字或完整对比表。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

When a large language model proposes any action, a supervisor can decide either to release its current intention, request a revision, or escalate the action to a secondary model. Is it possible for a risk-sensitive reinforcement learning based model to reduce severe failures while preserving successful completions at the same review cost? This study compares a constrained risk-sensitive distributional offline actor-critic (CRDO-AC) with soft actor-critic (SAC). The study collects all three candidate responses from each of the 2,048 synthetic cases. It then trains the controllers on two workflows. Based on the 1,024 cases that were held-out from the two workflows, the CRDO-AC averaged 44.0 severe failures across three seeds, compared with 52.3 for SAC. This is a 15.9% relative reduction. From a statistical point of view, the upper one-sided 95% bound on the paired failure-rate difference is -0.13 percentage points. Eligible completion rises from 40.55% to 42.09%, but the lower bound on the difference is -0.40 points. This is below the pre-specified zero-loss margin. In addition, overall disposition accuracy falls. The study also removed the CRDO-AC's explicit downside-tail component which yielded 42.7 severe failures. The full controller of supervisor clears the severe-failure criterion in this benchmark. However, preservation of completion and a benefit that can be attributable to the tail preference remains unestablished.

</details>

---

### [[20_Research/Papers/大模型/Governed_Autonomous_Nanoindentation_on_a_Commercial_Instrument_with_Large_Language_Model_Agents|Governed Autonomous Nanoindentation on a Commercial Instrument with Large Language Model Agents]]

![[assets/2612.11787_first_page.png|800]]

- **arXiv**: [2612.11787](https://arxiv.org/abs/2612.11787)
- **PDF**: https://arxiv.org/pdf/2612.11787
- **详细分析**: [[20_Research/Papers/大模型/Governed_Autonomous_Nanoindentation_on_a_Commercial_Instrument_with_Large_Language_Model_Agents|Governed Autonomous Nanoindentation on a Commercial Instrument with Large Language Model Agents]]
- **作者**: Munireach Nannory, Stephen Puplampu, Sheryl Sanchez, Oliver Winkler, Vivek Chawla, Sergei Kalinin, Mahshid Ahmadi, Dayakar Penumadu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.2（加权：大模型 1.2）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Governed Autonomous Nanoindentation on a Commercial Instrument with Large Language Model Agents》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Self-driving laboratories are transforming chemistry and materials synthesis, yet mechanical testing, which tells whether a candidate material is worth pursuing, still waits for a person at the instrument: many commercial nanoindenters are operated mainly through closed graphical interfaces. Here we show that a team of AI agents can run such an instrument on its own, without any vendor programming interface, by driving its operator software through an allow-listed command layer. From a plain-English objective, a language model compiles machine-checkable goals, a vision-language agent reads the live microstructure, a Gaussian-process surrogate decides where to indent next, and a deterministic rule engine alone decides whether to continue. With a single authorization, the operator handed over the instrument for three hours. Working blind to the specimen's composition, the agents steered the indenter about 200 micrometers into an unexplored region and reached the hardest, stiffest phase they measured (4.3 GPa hardness, 189 GPa modulus), which elemental mapping later identified as an Fe-rich steel particle. On a graded Ta-Ti-Hf-Zr thin-film combinatorial library, the language model went further and chose the sites itself, consulting the surrogate as an advisor, and the campaign met its acceptance criteria. Across 113 logged decisions, the language model advised but never overrode the rule engine. By keeping reasoning flexible and authority deterministic, this architecture brings instruments never designed to be programmed into closed-loop experimentation, opening a path toward autonomous mechanical screening of materials libraries for discovery.

</details>

---
