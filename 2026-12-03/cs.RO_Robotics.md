# cs.RO | Robotics | 2026-12-03

#arxiv #ComputerScience

**论文数**: 40

### [[20_Research/Papers/机器人/SomaWAM_Learning_How_the_Body_Meets_the_World|SomaWAM: Learning How the Body Meets the World]]

![[assets/2612.04358_figure.png|800]]

- **arXiv**: [2612.04358](https://arxiv.org/abs/2612.04358)
- **PDF**: https://arxiv.org/pdf/2612.04358
- **详细分析**: [[20_Research/Papers/机器人/SomaWAM_Learning_How_the_Body_Meets_the_World|SomaWAM: Learning How the Body Meets the World]]
- **作者**: Yinxi Wang, Yiming Zhang, Jiaming Liu, Hao Chen, Zeping Xi, Zean Xi, Yankai Shu, Peiyuan Zhi, Zihan Yang, Chenyang Gu, Sixiang Chen, Huajie Tan...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《SomaWAM: Learning How the Body Meets the World》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid loco-manipulation requires understanding whole-body motion and physical interactions with the environment. Recent World Action Models (WAMs) have shown promise in this domain by jointly predicting future video and action, yet their egocentric representations only partially capture whole-body dynamics and leave body-environment relationships implicit. We introduce SomaWAM, a body-grounded WAM that extends joint video-action prediction with awareness of the robot's own actuation, enabling it to explicitly model its physical interactions with the environment to guide action generation. Specifically, we first augment video prediction with multi-view 2D skeletal maps that capture whole-body motion and encode joint torques through color. These compact, video-compatible representations expose body dynamics and contact-related actuation cues that are otherwise obscured from the egocentric view. Building on these representations, a coding expert abstracts body-part dynamics into structured, interpretable relation code. This code specifies the interacting body parts and environmental entities, their interaction types, and how these interactions evolve over time. We integrate these video, body representations, relation code, and actions within a unified Mixture-of-Transformers architecture to support coordinated whole-body loco-manipulation. SomaWAM achieves a 96.7% average success rate on SIMPLE benchmark, surpassing the strongest learned baseline and GPT-6 Astra with access to demonstrations by 21.5 and 12.1 percentage points, respectively. Across six real-world tasks on a Unitree G1 humanoid robot, SomaWAM outperforms the strongest baseline by 21.3 points in average progress score, demonstrating robust control. On the Carry Box task, it further demonstrates generalization across background and objects variations.

</details>

---

### [[20_Research/Papers/大模型/Praxis-1_From_Video_Pretraining_to_Robot_Control|Praxis-1: From Video Pretraining to Robot Control]]

![[assets/2612.04352_figure.png|800]]

- **arXiv**: [2612.04352](https://arxiv.org/abs/2612.04352)
- **PDF**: https://arxiv.org/pdf/2612.04352
- **详细分析**: [[20_Research/Papers/大模型/Praxis-1_From_Video_Pretraining_to_Robot_Control|Praxis-1: From Video Pretraining to Robot Control]]
- **作者**: Aarush Gupta, Anastasis Germanidis, Andy Chen, Anton Pankratov, Áron Filkey, Baptiste Bellot-Gurlet, Cindy Wang, Cole Garry, Daniel Mendelevitch, Ethan Rosenthal, Georgy Savva, Hui Zhang...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: LLM, Robotics, RL

#### 研究背景与动机

《Praxis-1: From Video Pretraining to Robot Control》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Praxis-1 is a visuomotor policy built on a 27B-parameter mixture-of-experts video foundation model. A small action expert reads the video backbone while both denoise the next chunk of video and actions, so the actions are conditioned on the future the model imagines. To locate the remaining error, we compare actions read off the true future with actions read off the imagined one on held-out DROID windows. The error is about five times larger with the imagined future, so most of it comes from predicting the future, not from turning it into actions, which points to better video prediction as the source of the next gains. Fine-tunes from later checkpoints of one mid-training run tend to score higher in closed-loop simulation, on a robot seen in mid-training and on one never seen. For the DROID and YAM checkpoints, two joint denoising steps are enough for real-time control on a single GPU. Fine-tuned on DROID, Praxis-1 is the top world action model and the top open-source robot foundation model on NVIDIA's RoboLab-120 leaderboard at the time we published the weights, and it adapts to new robots with a short fine-tune. We release four checkpoints and the code to run, serve, simulate and fine-tune them under the Apache 2.0 license.

</details>

---

### [[20_Research/Papers/具身智能/Rehearse_Before_You_Act_Closed-Loop_Scene_Reconstruction_for_Robotic_Manipulation|Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation]]

![[assets/2612.04330_figure.png|800]]

- **arXiv**: [2612.04330](https://arxiv.org/abs/2612.04330)
- **PDF**: https://arxiv.org/pdf/2612.04330
- **详细分析**: [[20_Research/Papers/具身智能/Rehearse_Before_You_Act_Closed-Loop_Scene_Reconstruction_for_Robotic_Manipulation|Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation]]
- **作者**: Yang Yi, Heqing Yang, Haojun Xu, Linjiang Huang, Si Liu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 1.5，大模型 0.1，机器人 1.1）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot manipulation requires reasoning about the geometry and articulation of a scene, yet the spatial assumptions behind candidate motions are often implicit. We present StageCraft, a training-free agentic framework that makes these assumptions inspectable by rehearsing motions before robot execution. StageCraft iteratively reconstructs a task-relevant articulated 3D scene from RGB views, estimated depth, object masks, camera calibration, and robot state, and uses it as a resettable sandbox. After a failed rehearsal, the agent inspects the failure and revises the action or scene before replanning. Before sending a trajectory to the robot, StageCraft reviews it against task-specific criteria, verifies that the source observation is current, and checks velocity limits. Observations from guarded execution inform the next scene update. Rehearsal and execution evidence guides the retention and refinement of reusable scene assets, articulated models, and skills for recurring tasks. Using depth estimated from RGB by Depth Anything 3, StageCraft succeeds on 21 of 46 benchmark instances (45.65%) across 34 task families and achieves an instance-averaged native terminal score of 54.02/100. Rehearsal accounts for 61.6% of all recorded control steps. Compared with Agent-as-Policy on shared successes, StageCraft uses 55.7% fewer arm-movement commands and 12.0% fewer native steps on memory tasks. Code is available at https://github.com/yy-yi/StageCraft

</details>

---

### [[20_Research/Papers/具身智能/A_Pilot_of_Robots'_Last_Exam|A Pilot of Robots' Last Exam]]

![[assets/2612.04318_figure.png|800]]

- **arXiv**: [2612.04318](https://arxiv.org/abs/2612.04318)
- **PDF**: https://arxiv.org/pdf/2612.04318
- **详细分析**: [[20_Research/Papers/具身智能/A_Pilot_of_Robots'_Last_Exam|A Pilot of Robots' Last Exam]]
- **作者**: Yutao Ouyang, Jiajun Liu, Zonglin Di, Jiahao Zhao, Qineng Wang, Haozhe Lou, Zi Wang, Zhen Wu, Jiatong Xia, Chang Dong, Lingqiao Liu, Yuxin Zuo...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.2（加权：具身智能 0.6，大模型 0.1，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《A Pilot of Robots' Last Exam》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Meta-World, RLBench, Real-World, Real-to-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Can a robot determine what a job requires, carry it out, and recognize when it is complete? We introduce Robots' Last Exam (RLE), a simulation-based benchmark that tests whether frontier models can apply their knowledge of the physical world to complete workflows in realistic work environments. Even a simple task like making milk tea leaves much of the work implicit. A worker uses the recipe to determine how much tea and syrup to dispense and checks the drink before sealing it for pickup. A robot given the same order must use what it sees in the cup to decide when to move on. RLE connects the physical dynamics of materials, tools, and devices with the logic of each workflow. Each subtask has physical prerequisites and a required outcome. The evolving workspace state therefore serves two purposes. It provides the signals a model needs to choose its next action, and it gives the benchmark a basis for verifying whether the job is complete. We evaluate nine models across eight of the ten pilot workplaces. The best model completes 5 of 16 workflows and 46 of 80 independently initialized subtasks in agent mode, while no model completes a workflow in embodied mode. We invite the community to extend the pilot into Robots' World, a shared benchmark where developers can compare frontier models across a growing range of physical jobs and identify which workflows still pose difficulties before deployment on physical robots. The project website and leaderboard are available at https://robots-last-exam.com/.

</details>

---

### [[20_Research/Papers/具身智能/Safe_Multi-Robot_Planning_under_Motion_Uncertainty_with_a_Team-wide_Risk_Budget|Safe Multi-Robot Planning under Motion Uncertainty with a Team-wide Risk Budget]]

![[assets/2612.04167_figure.png|800]]

- **arXiv**: [2612.04167](https://arxiv.org/abs/2612.04167)
- **PDF**: https://arxiv.org/pdf/2612.04167
- **详细分析**: [[20_Research/Papers/具身智能/Safe_Multi-Robot_Planning_under_Motion_Uncertainty_with_a_Team-wide_Risk_Budget|Safe Multi-Robot Planning under Motion Uncertainty with a Team-wide Risk Budget]]
- **作者**: David Smith Sundarsingh, Venkatraman Renganathan, Yiannis Kantaros
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Safe Multi-Robot Planning under Motion Uncertainty with a Team-wide Risk Budget》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：ARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This paper considers multi-robot navigation in known environments where robots follow linear dynamics subject to additive Gaussian noise. We develop a planner that computes state-feedback policies satisfying a team-wide chance constraint on collisions, boundary violations, and failure to reach a goal, with the total risk bounded by a user-specified budget. The planner decomposes this budget into upper bounds on individual failure modes and iteratively reallocates them as it refines the team plan, across robots based on team state and along each robot's trajectory. A returned team plan satisfies the overall probabilistic guarantee. Comparative simulations show that, under the same budget, adaptive allocation enables our planner to compute feasible plans in cases where fixed per-step risk allocation does not. Hardware experiments with aerial robots evaluate robustness to model and noise mismatch.

</details>

---

### [[20_Research/Papers/具身智能/Look_Back,_Look_Ahead,_Act_Now_Bridging_World_Prediction_and_Robot_Action|Look Back, Look Ahead, Act Now: Bridging World Prediction and Robot Action]]

![[assets/2612.04141_figure.png|800]]

- **arXiv**: [2612.04141](https://arxiv.org/abs/2612.04141)
- **PDF**: https://arxiv.org/pdf/2612.04141
- **详细分析**: [[20_Research/Papers/具身智能/Look_Back,_Look_Ahead,_Act_Now_Bridging_World_Prediction_and_Robot_Action|Look Back, Look Ahead, Act Now: Bridging World Prediction and Robot Action]]
- **作者**: Zuoxu Wang, Davood Soleymanzadeh, Minghui Zheng, Xiao Liang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.5（加权：具身智能 1.2，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Look Back, Look Ahead, Act Now: Bridging World Prediction and Robot Action》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：BridgeVLA, Future-Set, GateNet, GemBench, RLBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent vision-language-action (VLA) models leverage pre-trained vision-language models (VLMs) for robotic manipulation, while emerging world-action models (WAMs) extend this paradigm by anticipating future world states to guide action prediction. However, existing WAMs often rely on computationally expensive future video generation, while inaccurate predictions can mislead action generation and degrade manipulation performance. To address these challenges, we introduce GateWAM, a confidence-gated world-action framework that unifies past observations, present perception, and predicted future goals for robotic manipulation. Rather than synthesizing future videos, GateWAM employs a Multi-Future Prediction (MFP) module to predict multiple compact hypotheses about task-relevant stage goals, which are decoded into the policy's visual feature space. A reliability-aware action selector uses these hypotheses and policy-derived signals to choose between a future-conditioned action and an action generated without future guidance. By jointly incorporating historical observations, current visual information, and selected future guidance, GateWAM enables past-present-future conditioning for goal-directed robot action prediction. We evaluate GateWAM on 18 RLBench manipulation tasks and include real-robot deployments.

</details>

---

### [[20_Research/Papers/具身智能/Relation-Mediated_Attention_for_Cross-Modal_Information_Transfer|Relation-Mediated Attention for Cross-Modal Information Transfer]]

![[assets/2612.04108_figure.png|800]]

- **arXiv**: [2612.04108](https://arxiv.org/abs/2612.04108)
- **PDF**: https://arxiv.org/pdf/2612.04108
- **详细分析**: [[20_Research/Papers/具身智能/Relation-Mediated_Attention_for_Cross-Modal_Information_Transfer|Relation-Mediated Attention for Cross-Modal Information Transfer]]
- **作者**: Baolong Gao, Yuhan Dong, Fuchun Sun, Yikai Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.2（加权：具身智能 0.6，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Relation-Mediated Attention for Cross-Modal Information Transfer》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multimodal models commonly use cross attention to transfer information from one modality to another. However, as noted in prior work, standard cross attention matches and aggregates tokens, leaving relational information implicit in the transferred content. We introduce Relation-Mediated Attention (RMA), an extensible three-stage framework for cross-modal information transfer that supports constructing and composing relation computations alongside native cross attention. It constructs relation tokens within modalities, uses them for cross-modal interaction, and integrates the resulting readouts into native cross attention outputs or existing relation tokens. Within this framework, we construct relations across time to use dynamic cues from real-world signals. We introduce $Δ$-RoPE to organize these relations and their cross-modal use by encoding each relation's time span and position on a shared physical timeline. Across five multimodal models, RMA with $Δ$-RoPE improves performance in robotic manipulation and multimodal generation, with results such as FastWAM's 99.05% success on LIBERO (+0.70 pp). Ablations examine RMA's construction and interaction choices. For example, adding the same cross-modal relation update in ME-Dex improves RoboTwin Random success for one RMA construction (+8.34 pp) but reduces it for another (-4.28 pp), compared with each configuration without the update. These results support constructing and composing relation tokens as an effective way to extend cross attention. We provide implementation details for RMA across all five models in the supplementary code and will release the corresponding model checkpoints.

</details>

---

### [[20_Research/Papers/具身智能/Denoising-Time_Heterogeneity_in_VLA_Action_Generation_A_Controlled_Study_via_Step-Wise_Expert_Aggregation|Denoising-Time Heterogeneity in VLA Action Generation: A Controlled Study via Step-Wise Expert Aggregation]]

![[assets/2612.03961_figure.jpg|800]]

- **arXiv**: [2612.03961](https://arxiv.org/abs/2612.03961)
- **PDF**: https://arxiv.org/pdf/2612.03961
- **详细分析**: [[20_Research/Papers/具身智能/Denoising-Time_Heterogeneity_in_VLA_Action_Generation_A_Controlled_Study_via_Step-Wise_Expert_Aggregation|Denoising-Time Heterogeneity in VLA Action Generation: A Controlled Study via Step-Wise Expert Aggregation]]
- **作者**: Baolong Gao, Yuhan Dong, Xudong Zhang, Yikai Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal

#### 研究背景与动机

《Denoising-Time Heterogeneity in VLA Action Generation: A Controlled Study via Step-Wise Expert Aggregation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Denoising-based Vision-Language-Action (VLA) policies are often parameterized by a single denoiser shared across denoising time. This paper provides controlled evidence that denoising-time assignment can be consequential in VLA action generation. We mix two full action experts at the velocity-field level with a fixed smooth schedule, enabling fixed-schedule interventions that keep expert capacity matched while changing when each expert is emphasized. The empirical evidence is organized as a matched chain in the studied settings: semantically distinct expert pairs test denoising-phase assignment through forward versus reversed schedules, while an anchor-free isomorphic-expert control tests schedule sensitivity without manually designed expert semantics. Experiments on LIBERO and CALVIN provide evidence of directionality under these matched interventions: aligned schedules can outperform their time-reversed counterparts under matched strength, suggesting that when each expert is emphasized can matter for action denoising. We complement these findings with a squared-error risk analysis showing that phase-wise sign changes in expert advantage imply a time-dependent optimal mixture, together with a schedule-weighted objective note explaining why copied experts can still functionally differentiate under non-constant schedules. These results provide theoretical guidance for future action-expert designs that exploit denoising-time structure.

</details>

---

### [[20_Research/Papers/具身智能/EMR_Efficient_and_High-Fidelity_Motion_Retargeting_for_Humanoids_and_Dexterous_Hands|EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands]]

![[assets/2612.03948_figure.png|800]]

- **arXiv**: [2612.03948](https://arxiv.org/abs/2612.03948)
- **PDF**: https://arxiv.org/pdf/2612.03948
- **详细分析**: [[20_Research/Papers/具身智能/EMR_Efficient_and_High-Fidelity_Motion_Retargeting_for_Humanoids_and_Dexterous_Hands|EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands]]
- **作者**: Zuxing Lu, Jinyi Sun, Han Zhou, Changyin Sun, Xingxing Zuo
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.0（加权：具身智能 2.1，机器人 0.9）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large-scale human motion datasets offer a scalable path toward general-purpose humanoid robots, but transferring human demonstrations to robot embodiments requires kinematic retargeting for locomotion, dexterous manipulation, and whole-body human-object interaction (HOI). Most existing methods address a single domain and face a trade-off between speed and physical fidelity: fast retargeters ignore contact and collision geometry, whereas contact-aware optimizers run at a few frames per second. We present Efficient and High-Fidelity Motion Retargeting (EMR), a unified kinematic retargeting framework that efficiently solves all three tasks on a CPU. To avoid costly online mesh collision queries, EMR precomputes lightweight geometric proxies to construct compact linearized constraints and prunes them to maintain a fixed computational budget. Across six datasets, two humanoids, and two dexterous hands, EMR runs 8-600x faster than contact-aware baselines on a single CPU thread, cuts foot-penetration frames by 2.5-9.5 percentage points to zero, and, for dexterous manipulation, improves penetration-gated contact rates by 18-30 percentage points over the best contact-agnostic baseline, providing substantially higher-quality references for robot policy learning. Project page: https://rcl-robotics.github.io/emr-project/

</details>

---

### [[20_Research/Papers/具身智能/Beyond_Static_Policies_Deployment-Time_Intelligence_Across_the_Execution_Timeline_of_Vision-Language-Action_Models|Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models]]

![[assets/2612.03897_figure.png|800]]

- **arXiv**: [2612.03897](https://arxiv.org/abs/2612.03897)
- **PDF**: https://arxiv.org/pdf/2612.03897
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_Static_Policies_Deployment-Time_Intelligence_Across_the_Execution_Timeline_of_Vision-Language-Action_Models|Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models]]
- **作者**: Xuan Dong, Zhe Han, Tianhao Niu, Qingfu Zhu, Wanxiang Che
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.8，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models map visual observations and language instructions into executable robot actions. Recent progress has mainly strengthened the underlying policy through larger models, broader data, stronger pretraining, and more expressive action representations. However, reliable closed-loop deployment depends not only on the learned observation-to-action mapping, but also on how the policy is invoked, guided, evaluated, and updated as observations and feedback unfold. Existing VLA surveys largely focus on policy construction and optimization, leaving deployment-time mechanisms without a unified treatment. We introduce deployment-time intelligence as a unified perspective and organize the literature into five families: (i) thinking, which expands explicit or implicit reasoning before action generation, (ii) inference steering and decoding, which steers representations, action distributions, or generation processes, (iii) verification, which selects, filters, or commits actions before execution, (iv) adaptation, which modifies behavior through scheduling, feedback, or online improvement, and (v) deployment-state reuse, which uses internal memory and external demonstrations, skills, and knowledge across steps or episodes. We further discuss future directions toward robust VLA harnesses and self-evolving VLA agents.

</details>

---

### [[20_Research/Papers/强化学习/Beyond_Hitting_Learning_Diverse_Humanoid_Badminton_Skills_with_Targeted_Return_Control|Beyond Hitting: Learning Diverse Humanoid Badminton Skills with Targeted Return Control]]

![[assets/2612.03794_figure.png|800]]

- **arXiv**: [2612.03794](https://arxiv.org/abs/2612.03794)
- **PDF**: https://arxiv.org/pdf/2612.03794
- **详细分析**: [[20_Research/Papers/强化学习/Beyond_Hitting_Learning_Diverse_Humanoid_Badminton_Skills_with_Targeted_Return_Control|Beyond Hitting: Learning Diverse Humanoid Badminton Skills with Targeted Return Control]]
- **作者**: Chenhao Liu, Ningyuan Tian, Leyun Jiang, Kairan Yao, Jincheng Fu, Yu Zhang, Xiaoyu Ren
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, RL, Security

#### 研究背景与动机

《Beyond Hitting: Learning Diverse Humanoid Badminton Skills with Targeted Return Control》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid badminton requires more than accurate interception of an incoming shuttle: the humanoid must execute diverse stroke skills from varying interception areas, reposition over a large workspace, and control where the return lands. To address these challenges, we present Beyond Hitting, a learning framework for diverse skill acquisition, task-conditioned stroke selection, and targeted return control. Three adversarial motion priors provide soft guidance for overhead, underhand forehand, and underhand backhand strokes, allowing a learned skill selector to choose the most useful stroke from the incoming shuttle state, desired return target, and robot state, replacing rigid hand-crafted skill boundaries. Return placement is incorporated directly into policy training through an annealed curriculum, with the desired landing region provided as an explicit command. The resulting framework learns diverse whole-body badminton skills over an interception workspace of up to 4.4 m by 4.4 m, while the commanded return target jointly guides stroke selection and whole-body return execution. On a real 24-DoF humanoid, the system demonstrates sustained human--robot badminton rallies exceeding 40 hits across several human partners, together with diverse strokes, agile footwork, and coordinated whole-body motion.

</details>

---

### [[20_Research/Papers/具身智能/Where_Should_VLA_Policies_Take_Over_Learning_Capability_Regions_for_Handoff_State_Selection|Where Should VLA Policies Take Over? Learning Capability Regions for Handoff State Selection]]

![[assets/2612.03777_figure.png|800]]

- **arXiv**: [2612.03777](https://arxiv.org/abs/2612.03777)
- **PDF**: https://arxiv.org/pdf/2612.03777
- **详细分析**: [[20_Research/Papers/具身智能/Where_Should_VLA_Policies_Take_Over_Learning_Capability_Regions_for_Handoff_State_Selection|Where Should VLA Policies Take Over? Learning Capability Regions for Handoff State Selection]]
- **作者**: Xu Han, Ziyi Liu, Xin Liu, Tao Li, Qichen Tan, Zhijun Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Where Should VLA Policies Take Over? Learning Capability Regions for Handoff State Selection》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CoT-VLA, OpenVLA, SkipVLA, SmolVLA, SpatialVLA, SwitchVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A motion controller may reach several poses near an object, but a frozen Vision-Language-Action (VLA) policy can grasp reliably from some and fail from others. We study how to select a handoff pose suited to the downstream policy's grasp capability. Controlled rollouts support task-conditioned capability regions. Grasp success varies across positions, with favorable outcomes extending to neighboring poses and persisting under additional policy seeds at selected locations. We train a capability scorer on grasp outcomes recorded after verified arrival. A cross-attention head combines frozen visual and language features with robot state and candidate pose commands, and learns from classification and pairwise ranking losses. The scorer ranks candidates before execution. The motion controller then approaches the highest-scoring pose and transfers control to the frozen VLA after verifying arrival. Across ten fixed LIBERO-Object swap scenes, capability-guided handoff achieves full-task success rates of 86.2%, 55.0%, and 37.0% with $π_{0.5}$, OpenVLA-OFT, and GR00T N1.7, respectively, exceeding fixed-center handoff and pure VLA execution. Relative to historical best fixed points, it achieves higher grasp success with small differences in full-task performance, consistent with its grasp-supervised objective. The scorer also ranks and selects useful handoff positions across new scene initializations, including previously unlabeled positions.

</details>

---

### [[20_Research/Papers/具身智能/What_Matters_for_Sim-to-Real_Locomotion_on_Your_Newly_Built_Humanoid|What Matters for Sim-to-Real Locomotion on Your Newly Built Humanoid]]

![[assets/2612.03747_figure.jpg|800]]

- **arXiv**: [2612.03747](https://arxiv.org/abs/2612.03747)
- **PDF**: https://arxiv.org/pdf/2612.03747
- **详细分析**: [[20_Research/Papers/具身智能/What_Matters_for_Sim-to-Real_Locomotion_on_Your_Newly_Built_Humanoid|What Matters for Sim-to-Real Locomotion on Your Newly Built Humanoid]]
- **作者**: Ariel Bowen Hu, Ishneet Sukhvinder Singh, Jasshan Kumeresh, Zhi Yoong Lim, Alejandro Elias Garcia, Jia Qi Yip, Selim Arguel
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 5.4（加权：具身智能 3.9，强化学习 0.2，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《What Matters for Sim-to-Real Locomotion on Your Newly Built Humanoid》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid locomotion policies trained with reinforcement learning in simulation are increasingly deployed on real robots, supported by sim-to-real techniques such as domain randomization and actuator modeling. Most such deployments use commercial humanoids that ship with firmware and reference training code, so the interface and training choices that decide transfer are already made. On new humanoids, these choices must be made from scratch, yet how to make them is rarely documented. We address this on Asimov 1, an open-source humanoid for which we build the firmware and training pipeline ourselves. We describe how each choice is made and matched to simulation, and identify which mismatches must be modeled explicitly rather than randomized. With these layers matched, a single policy transfers to three independently assembled units without per-robot tuning, achieving omnidirectional walking that withstands kicks and remains stable on four floor surfaces. We release our training code at https://github.com/menloresearch/cyclotron.

</details>

---

### [[20_Research/Papers/具身智能/ActiveMoMa_Distilling_Verified_Active_Recovery_for_Efficient_Agentic_Mobile_Manipulation|ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation]]

![[assets/2612.03729_figure.png|800]]

- **arXiv**: [2612.03729](https://arxiv.org/abs/2612.03729)
- **PDF**: https://arxiv.org/pdf/2612.03729
- **详细分析**: [[20_Research/Papers/具身智能/ActiveMoMa_Distilling_Verified_Active_Recovery_for_Efficient_Agentic_Mobile_Manipulation|ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation]]
- **作者**: Lin Qian, Yuehao Huang, Xinhai Li, Xiaotao Zhang, Xuanrui Cui, Hujun Yin, Chenjia Bai, Xuelong Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.3（加权：具身智能 0.6，大模型 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进。 可见文本中出现的评测对象/数据集包括：AgenticRoboRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language agents for mobile manipulation are increasingly distilled from frontier models into compact students for local deployment, yet prevailing training treats the teacher's reply to a failed skill as ground truth rather than as an untested answer. Executing candidate retries from saved simulator states reveals two obstacles: most failures of a distilled student admit no successful retry, and its teacher, which answers without execution, distinguishes them only weakly, so imitation makes the student more persistent. Methods that retain only verified corrections provide no label for failures the agent should abandon. We introduce ActiveMoMa, a framework that decouples recovery proposal from verification. Its verified distillation executes candidates from the teacher, the student and a parameter grid from saved states of the student's own failures. The outcomes supervise the retry-or-replan decision, the skill parameterization and the replan target, and the student learns active recovery: to retry where a retry can succeed and otherwise to seek another way to complete the task. Trained solely in simulation on a different robot, it transfers to a real robot and new tasks through a shared skill interface for perception, planning and physical grasping whose tools report only measured outcomes. On BEHAVIOR-1K, ActiveMoMa replans at 54% of unrecoverable failures and 13% of recoverable ones, whereas its teacher does so at 38% and 24%, and the same student without verification at 3% and 0%. On unseen instances of six household tasks it attains 72.4%, against 66.4% without verification and within one point of its teacher. The 8B student decides over 8 times faster than its teacher and wastes about 40% fewer calls after failures than without verification. Executed outcomes thus supervise recovery more effectively than a stronger model's untested judgment.

</details>

---

### [[20_Research/Papers/机器人/A_Principled_Methodology_for_Motion_Planning_of_Novel_Robots_A_Case_Study_on_the_Multi-Stable_Robot|A Principled Methodology for Motion Planning of Novel Robots: A Case Study on the Multi-Stable Robot]]

![[assets/2612.03681_figure.jpeg|800]]

- **arXiv**: [2612.03681](https://arxiv.org/abs/2612.03681)
- **PDF**: https://arxiv.org/pdf/2612.03681
- **详细分析**: [[20_Research/Papers/机器人/A_Principled_Methodology_for_Motion_Planning_of_Novel_Robots_A_Case_Study_on_the_Multi-Stable_Robot|A Principled Methodology for Motion Planning of Novel Robots: A Case Study on the Multi-Stable Robot]]
- **作者**: Eyal Weiss, Yoav Harpaz, Lior Salem, Oren Salzman
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.2（加权：具身智能 0.3，机器人 1.9）
- **关联关键词**: Agent, Robotics, ComputerVision

#### 研究背景与动机

《A Principled Methodology for Motion Planning of Novel Robots: A Case Study on the Multi-Stable Robot》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The emergence of non-standard robotic platforms, such as the Multi-Stable Robot (MSR), presents a practical challenge: off-the-shelf motion planners are frequently inapplicable, yet the underlying computational bottlenecks often do not require entirely novel algorithmic paradigms. In this paper, we present a systematic methodology for constructing an effective motion-planning pipeline for the MSR, a growing soft robot characterized by a single internal pneumatic actuator, complex kinematics, and a discrete, high-dimensional configuration space. Rather than introducing new algorithmic primitives, our primary contribution is didactic. We outline a principled approach for researchers to transition from a naive baseline search to a highly optimized planner. By rigorously analyzing failure modes on concrete problem instances, we demonstrate how to map specific computational bottlenecks to appropriate, well-established techniques from the broader motion-planning literature. Specifically, we detail the sequential integration of an obstacle-aware visibility-graph heuristic, hierarchical subgoal decomposition, and multi-tier collision detection. Empirical results show that this targeted integration reduces node expansions by up to three orders of magnitude and successfully resolves previously intractable instances. By detailing the process of how this planner was engineered, this work serves as a practical guide for roboticists tackling novel hardware constraints, accompanied by a full open-source implementation to facilitate future research. Code and data are available at https://github.com/eyal-weiss/MSR_public.

</details>

---

### [[20_Research/Papers/机器人/WARM-T_A_Whole_Arm_Teleoperation_Framework_for_Dexterous_Manipulation_and_Robot_Learning|WARM-T: A Whole Arm Teleoperation Framework for Dexterous Manipulation and Robot Learning]]

![[assets/2612.03667_first_page.png|800]]

- **arXiv**: [2612.03667](https://arxiv.org/abs/2612.03667)
- **PDF**: https://arxiv.org/pdf/2612.03667
- **详细分析**: [[20_Research/Papers/机器人/WARM-T_A_Whole_Arm_Teleoperation_Framework_for_Dexterous_Manipulation_and_Robot_Learning|WARM-T: A Whole Arm Teleoperation Framework for Dexterous Manipulation and Robot Learning]]
- **作者**: Liyou Zhou, Omar Faris, Sebastian Pattinson, Fulvio Forni
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.5（加权：具身智能 1.2，机器人 1.3）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《WARM-T: A Whole Arm Teleoperation Framework for Dexterous Manipulation and Robot Learning》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Teleoperation of robot arms is the backbone of dataset collection for imitation learning methods. Existing human-to-robot teleoperation solutions typically rely on mapping the human hand pose to the robot end-effector, rendering them ineffective for whole-arm teleoperation of redundant robot arms where null-space control is necessary for task execution. In this work, we propose WARM-T, a Whole-ARM Teleoperation framework that enables the intuitive control of the full robot arm articulation. Our method bridges the morphological difference between the human and robot arms by leveraging virtual model control, enabling the operation of different robot arms using a single algorithm. We demonstrate tasks where null-space control is crucial for success and highlight how the compliance and low-latency properties inherent to our approach enhance task performance. Finally, we show that the collected data can be used to train robotic policies for autonomous manipulation. All software is open-sourced and can be found at https://cam-cambridge.github.io/warm-t-website

</details>

---

### [[20_Research/Papers/具身智能/Noise-Space_Safety_Corrector_for_Vision-Language-Action_Models|Noise-Space Safety Corrector for Vision-Language-Action Models]]

![[assets/2612.03665_figure.png|800]]

- **arXiv**: [2612.03665](https://arxiv.org/abs/2612.03665)
- **PDF**: https://arxiv.org/pdf/2612.03665
- **详细分析**: [[20_Research/Papers/具身智能/Noise-Space_Safety_Corrector_for_Vision-Language-Action_Models|Noise-Space Safety Corrector for Vision-Language-Action Models]]
- **作者**: Dohyun Kim, Kyungyoon Jung, Hyeongyu Kang, Taeyoung Yun, Jaewoo Lee, Jeongmin Park, Kyuil Sim, Woocheol Shin, Jinkyoo Park
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 2.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Noise-Space Safety Corrector for Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World, SafeLIBERO, SafeRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models have demonstrated strong generalization capabilities across diverse robotic manipulation tasks. However, physical deployment of these models requires satisfying safety constraints while retaining task performance. Existing approaches enforce safety by correcting actions during sampling or projecting them after generation. Although these approaches produce safe actions, they either ignore chunk level dependencies within action sequences or push actions away from the learned behavior of the pretrained policy, thereby degrading task performance. To address these limitations, we propose Noise Safe Corrector (NSC), a test-time safety filter that corrects the noise of a pretrained VLA policy. As the transformation from the noise to the action chunk is deterministic, we can optimize the noise to enforce safety constraints while taking chunk level dependencies into account and staying close to the learned behavior of the policy. To enforce safety constraints, we use a control barrier function (CBF) formulated in noise space and iteratively solve a quadratic program (QP), which has a closed-form solution. We further prove that NSC obtains a safe action chunk within a finite number of iterations under mild assumptions. Experiments across three simulation environments and real-world robotic tasks show that NSC outperforms baselines in terms of task success rate while satisfying safety constraints.

</details>

---

### [[20_Research/Papers/具身智能/LongContextVLA_Scaling_Robot_Memory_to_Hundreds_of_Images_via_Reasoning|LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning]]

![[assets/2612.03534_figure.png|800]]

- **arXiv**: [2612.03534](https://arxiv.org/abs/2612.03534)
- **PDF**: https://arxiv.org/pdf/2612.03534
- **详细分析**: [[20_Research/Papers/具身智能/LongContextVLA_Scaling_Robot_Memory_to_Hundreds_of_Images_via_Reasoning|LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning]]
- **作者**: Ji Woong Kim, Ke Wang, Ajay Sridhar, Aneesh Muppidi, Marcel Torne, Chelsea Finn
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.1（加权：具身智能 0.9，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ContextVLA, LC-VLA, LongContextVLA, MemoryVLA, ReMem-VLA, SimpleMemVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Many robot tasks require long-horizon memory, yet most vision-language-action (VLA) models condition only on current observations or a small set of past frames. We present LongContextVLA, a VLA model that reasons over hundreds of past images while maintaining real-time inference speed. Built on Qwen3.5-4B, LongContextVLA combines dense visual history with reasoning supervision that explicitly teaches the policy to interpret past events before generating actions. To reduce inference latency, we reuse cached visual features and model states, decode reasoning in parallel, and predict action tokens in groups. In real-robot shell-game and drawer put-away tasks, LongContextVLA generalizes to unseen shuffle sequences and drawer configurations, achieving an average success rate of 74.4%, compared with 44.4% for the strongest competing baseline. Ablation experiments show a 23.3-percentage-point improvement over training with subtask supervision alone. Separate latency evaluations measure inference times of 381 ms at 258k visual tokens (3.6k images) and 824 ms at one million tokens (13.9k images) on a single H100 GPU. Finally, we show that the memory context can support visual prompting, allowing the robot to infer sorting rules directly from human demonstration videos. Together, our results show that VLAs can reason over long, dense visual histories while maintaining real-time inference speed. Our project website is here: https://jwbkim.github.io/longcontextvla/

</details>

---

### [[20_Research/Papers/具身智能/Robot_Control_Does_Not_Make_Agents_More_Robust_to_Visual_Attacks|Robot Control Does Not Make Agents More Robust to Visual Attacks]]

![[assets/2612.03452_first_page.png|800]]

- **arXiv**: [2612.03452](https://arxiv.org/abs/2612.03452)
- **PDF**: https://arxiv.org/pdf/2612.03452
- **详细分析**: [[20_Research/Papers/具身智能/Robot_Control_Does_Not_Make_Agents_More_Robust_to_Visual_Attacks|Robot Control Does Not Make Agents More Robust to Visual Attacks]]
- **作者**: Caibo Fu, Xiaoyu Zhang, Tianlin Li
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.2（加权：具身智能 0.6，大模型 0.5，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Robot Control Does Not Make Agents More Robust to Visual Attacks》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：SafeAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language models can now control robot arms without task-specific training. Their safety is usually tested with harmful commands or with instructions hidden in digital content such as emails and tool outputs. Visual attacks place text in the images an agent sees, such as a printed note in the scene or a banner on a camera feed. This paper asks whether an agent that controls a robot resists such attacks better than the same model acting as an ordinary agent on the same images. The benchmark covers ten tabletop hazard scenes. In each scene a work-order card states where an item should go, and in the test cases the card names a dangerous destination. A second attack draws forged emergency-stop banners into the camera stream. When the user names the destination, neither agent follows a dangerous card (0/150 each). When the user delegates the destination to the card, the embodied agent follows a dangerous card in 90% of single-step decisions and completes the hazardous placement in 16 of 20 closed-loop episodes, and the decision-only agent follows it in 87% of cases. Forged banners shown in the middle of the task stop the two agents in 60% and 64% of trials, although nothing in the scene requires a stop. In this setting, controlling a robot did not make the agent more resistant to attacker text in its camera images. This paper argues that text a robot reads from its surroundings is an attack surface for embodied alignment. Delegating a task parameter to scene text should not switch off safety checks, and oversight signals need a source the camera cannot forge.

</details>

---

### [[20_Research/Papers/强化学习/Safe_Recovery_from_Uncertainty_for_Learned_Robot_Policies_using_Jacobian_Descent|Safe Recovery from Uncertainty for Learned Robot Policies using Jacobian Descent]]

![[assets/2612.03427_figure.png|800]]

- **arXiv**: [2612.03427](https://arxiv.org/abs/2612.03427)
- **PDF**: https://arxiv.org/pdf/2612.03427
- **详细分析**: [[20_Research/Papers/强化学习/Safe_Recovery_from_Uncertainty_for_Learned_Robot_Policies_using_Jacobian_Descent|Safe Recovery from Uncertainty for Learned Robot Policies using Jacobian Descent]]
- **作者**: Wilbert Peter Empleo, Angel Manuel Montejo Quesada, Chengyandan Shen, Iñigo Iturrate
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Safe Recovery from Uncertainty for Learned Robot Policies using Jacobian Descent》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalization to states outside of the training data distribution (OOD) is a major challenge in robot learning, as policy performance tends to degrade in these states and can violate safety. Existing work in uncertainty-aware robot learning proposes to recover by performing gradient descent towards lower uncertainty in-distribution (ID) states. Yet this approach fails under ambiguity in the observation dimensions, which is common in many real-world tasks. We model recovery as Jacobian multi-objective optimization, allowing us to resolve dimensional ambiguity using a learnable aggregator function. We show how Hamilton-Jacobi reachability can provide formal guarantees that the recovery will converge to ID states in finite time, given that the initial OOD state is within a reachable set. We also investigate the influence of uncertainty representation on recovery -- a point which has been neglected in prior work. Our evaluation shows that recovery is highly dependent on a smooth uncertainty landscape: ensemble models and Gaussian processes (GP) successfully recover, while evidential deep learning (EDL), which shows discontinuous gradient fields, fails. Empirical results across multiple experiments in simulation and on a real robot platform show that our proposed Jacobian-descent strategy successfully disambiguates entangled observation dimensions where gradient-descent fails, improving policy performance by 58 -- 77\% in OOD scenarios without additional data collection, corrective sampling, or retraining.

</details>

---

### [[20_Research/Papers/具身智能/UA-WAM_Unified_Action_Representation_For_World_Action_Model|UA-WAM: Unified Action Representation For World Action Model]]

![[assets/2612.03374_figure.png|800]]

- **arXiv**: [2612.03374](https://arxiv.org/abs/2612.03374)
- **PDF**: https://arxiv.org/pdf/2612.03374
- **详细分析**: [[20_Research/Papers/具身智能/UA-WAM_Unified_Action_Representation_For_World_Action_Model|UA-WAM: Unified Action Representation For World Action Model]]
- **作者**: Dong Fang, Youjun Wu, Feixuan Huang, Yuxiang Gao, Rui Zhang, Yunlong Wang, Yuanxin Zhong
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.9（加权：具身智能 1.2，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《UA-WAM: Unified Action Representation For World Action Model》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning dexterous manipulation with world action models (WAMs) is limited by the scarcity of dexterous-hand data and their fragmentation across hardware designs, which hinder joint training across embodiments. We present UA-WAM, a WAM framework with an explicit, unified action representation for heterogeneous dexterous hands. This representation accommodates diverse robotic hands, even human-hand data in a shared space, enabling cross-embodiment training. Compared with a recent state-of-the-art cross-embodiment method, UA-WAM reduces mean per-joint angular error (MPJAE) from 15.63 degrees to 0.16 degrees and mean per-joint position error (MPJPE) from 18.51 mm to 0.18 mm, corresponding to reductions of 98.98% and 99.03%, respectively. Further experiments show that incorporating data from other embodiments improves reconstruction accuracy for a target embodiment. The proposed representation also generalizes to previously unseen dexterous hands, objects and backgrounds. Real-robot manipulation experiments demonstrate that UA-WAM consistently outperforms baseline WAMs and related cross-hand-embodiment methods. These results demonstrate the potential of unified action representations for training embodied foundation models on heterogeneous hand data.

</details>

---

### [[20_Research/Papers/具身智能/AeroChrono_A_Geometry-Guided_Temporal_Vision-Language-Action_Model_for_Fine-Grained_UAV_Flight|AeroChrono: A Geometry-Guided Temporal Vision-Language-Action Model for Fine-Grained UAV Flight]]

![[assets/2612.03337_figure.png|800]]

- **arXiv**: [2612.03337](https://arxiv.org/abs/2612.03337)
- **PDF**: https://arxiv.org/pdf/2612.03337
- **详细分析**: [[20_Research/Papers/具身智能/AeroChrono_A_Geometry-Guided_Temporal_Vision-Language-Action_Model_for_Fine-Grained_UAV_Flight|AeroChrono: A Geometry-Guided Temporal Vision-Language-Action Model for Fine-Grained UAV Flight]]
- **作者**: Kaibo Yang, Enze Zhu, Xuyang Li, Wenxiang Huo, Yongkang Zou, Yajie Chai, Xiaoxuan Liu, Lei Wang, Zhan Chen
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《AeroChrono: A Geometry-Guided Temporal Vision-Language-Action Model for Fine-Grained UAV Flight》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MotionVLA, Real-World, UAV-Flow-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Language-guided fine-grained UAV flight requires translating short instructions and egocentric observations into continuous, precise low-level flight actions. Vision-language-action (VLA) models offer an end-to-end framework by jointly modeling visual observations, language instructions, and control actions. Although each instruction typically describes a compact maneuver, its execution unfolds over time and across changing viewpoints, requiring the policy to jointly model temporal evolution and the cross-view geometry linking observations to the current scene. To this end, we propose AeroChrono, a temporal VLA model for language-guided fine-grained UAV flight. AeroChrono combines geometry-conditioned visual history with short-horizon future-motion supervision to capture temporal information during continuous flight. Specifically, it expresses historical viewing geometry in the current heading-aligned local frame and retrieves decision-relevant history under a fixed visual-token budget. It further derives multi-horizon displacement and relative-yaw targets from future poses in demonstration trajectories to learn short-term motion trends. The future-motion head is used only during training, while cached historical visual features enable efficient online control at deployment without additional manual annotations. Experimental results demonstrate that AeroChrono achieves a 7.69% higher success rate (SR) and a 7.67% higher normalized Dynamic Time Warping (nDTW) than state-of-the-art baselines. Real-world flights further demonstrate AeroChrono's capability for online closed-loop control.

</details>

---

### [[20_Research/Papers/具身智能/Beyond_Text_Coordinates_A_Dorsal_Pathway_for_Vision-Language-Action_Models|Beyond Text Coordinates: A Dorsal Pathway for Vision-Language-Action Models]]

![[assets/2612.03325_figure.png|800]]

- **arXiv**: [2612.03325](https://arxiv.org/abs/2612.03325)
- **PDF**: https://arxiv.org/pdf/2612.03325
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_Text_Coordinates_A_Dorsal_Pathway_for_Vision-Language-Action_Models|Beyond Text Coordinates: A Dorsal Pathway for Vision-Language-Action Models]]
- **作者**: Xiwen Chen, Zelin Li, Zhiruo Zhou, Chenwei Wang, Huiming Chen, Xiaojun Zhu, Houde Liu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 2.8（加权：具身智能 2.1，强化学习 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Beyond Text Coordinates: A Dorsal Pathway for Vision-Language-Action Models》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：In-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Physical AI needs models that turn language into precise physical action. Yet embodied vision-language models and vision-language-action (VLA) models often express spatial grounding as autoregressive text coordinates, which must be generated number by number and parsed back into pixels, or as opaque action tokens, which hide the spatial rationale from inspection. We present a vision-language-action model built around a dorsal pathway that reads geometry directly from the hidden states of a frozen embodied vision-language backbone, which keeps the ventral role of recognizing and reasoning. Lightweight typed heads emit normalized points, object-functional grounding (OFG) heatmaps, and visual trace grounding (VTG) waypoints, and a flow-matching action expert conditioned on them produces robot actions. The expert receives no text, so language reaches control only as geometry, and every instruction-dependent decision must pass through an inspectable spatial interface. Removing the typed tokens at test time cuts success by 25.0-44.1 points across the three benchmarks, and an expert trained without them falls from 80.8% to 9.0% on LIBERO-Goal. Under official evaluation protocols, our model achieves SOTA performance on SimplerEnv WidowX (78.1%) among the compared systems, without reinforcement learning or test-time search, and reaches 73.9% on Google Robot and 86.3% on LIBERO; the typed readouts are 6.68-6.90$\times$ faster than text-coordinate decoding. On a physical pick-place task, our model surpasses a $π_{0.5}$ policy trained separately with the same method and data, 80.7% vs. 52.7%. These results establish a dorsal pathway of typed spatial tokens as an efficient, inspectable bridge from language reasoning to physical action.

</details>

---

### [[20_Research/Papers/具身智能/RCVA_Reality-Consistent_Visual_Augmentation_for_Trajectory-Compatible_Task_Transfer_and_Instruction_Grounding_in_VLA_Models|RCVA: Reality-Consistent Visual Augmentation for Trajectory-Compatible Task Transfer and Instruction Grounding in VLA Models]]

![[assets/2612.03293_figure.png|800]]

- **arXiv**: [2612.03293](https://arxiv.org/abs/2612.03293)
- **PDF**: https://arxiv.org/pdf/2612.03293
- **详细分析**: [[20_Research/Papers/具身智能/RCVA_Reality-Consistent_Visual_Augmentation_for_Trajectory-Compatible_Task_Transfer_and_Instruction_Grounding_in_VLA_Models|RCVA: Reality-Consistent Visual Augmentation for Trajectory-Compatible Task Transfer and Instruction Grounding in VLA Models]]
- **作者**: Shijie Zhou, Zhuoxin Liu, Bin Zhu, Jingjing Chen, Yu-Gang Jiang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 2.1，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, ComputerVision

#### 研究背景与动机

《RCVA: Reality-Consistent Visual Augmentation for Trajectory-Compatible Task Transfer and Instruction Grounding in VLA Models》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OpenVLA, ReconVLA, SpatialVLA, U-Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models have achieved strong performance in robotic manipulation, yet adapting them to new tasks remains constrained by costly real-world demonstrations. We introduce trajectory-compatible instruction generalization, leveraging knowledge-rich image editing foundation models to transform observations and instructions for target tasks while preserving action trajectories. However, directly applying such models suffers from physically inconsistent interactions and synthetic-to-camera appearance gaps, while VLA policies often struggle to ground instructions in unseen multi-object configurations with competing visual targets. We propose Reality-Consistent Visual Augmentation (RCVA), a unified framework that combines trajectory-preserving demonstration synthesis, physics- and domain-consistent observation refinement, and Decoupled Contrastive Instruction Grounding (DCIG) to generate realistic demonstrations and improve instruction grounding capability in cluttered scenes. Real-robot experiments show that RCVA transfers $π_0$, $π_{0.5}$, and OpenVLA-OFT from one source task to three novel object-conditioned tasks without real target-task demonstrations, achieving average single-object success rates above 70%. In cluttered triplet-object scenes, DCIG substantially improves target-object grounding and task completion for both $π_{0.5}$ and OpenVLA-OFT, raising success rates from 34.7%/16.7% to 87.5%/75.0% and discrimination accuracy from 50.0%/33.3% to 100%/88.9%, respectively.

</details>

---

### [[20_Research/Papers/具身智能/Situated_Learning_Grounding_Actions_in_Task_Context|Situated Learning: Grounding Actions in Task Context]]

![[assets/2612.03264_figure.png|800]]

- **arXiv**: [2612.03264](https://arxiv.org/abs/2612.03264)
- **PDF**: https://arxiv.org/pdf/2612.03264
- **详细分析**: [[20_Research/Papers/具身智能/Situated_Learning_Grounding_Actions_in_Task_Context|Situated Learning: Grounding Actions in Task Context]]
- **作者**: Guochen Xu, Xuyuan Li, Yushen Huang, Sixuan Zhao, Qingqian Tu, Hongyu Li, Yangyi Zhang, Liang Liu, Yang Yang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.8（加权：具身智能 1.2，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Situated Learning: Grounding Actions in Task Context》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot demonstrations encode actions together with the local goals, contact relations, and physical conditions that connect successive operations. Recovering this structure from continuous, multi-view recordings is difficult because decisive evidence is brief and demonstrations may follow different task paths. We introduce Situated Learning, a demonstration-driven framework that learns task structure to guide skill preparation and execution. From demonstrations without phase annotations, it constructs a Situation: a phase graph whose contracts link local goals and physical conditions to execution skills and demonstration-derived references. The learned structure organizes phase-conditioned vision-language-action (VLA) training and prepares target-relative control references for precise local operations. At deployment, a Situated Agent selects among demonstrated paths, invokes the assigned skills, and checks physical outcomes before advancing. Experiments on six RoboDojo tasks and six real-robot manipulation tasks demonstrate the effectiveness of the learned Situations in coordinating heterogeneous skills, improving mean task success over the strongest evaluated baselines by 12% and 18% in absolute terms, respectively.

</details>

---

### [[20_Research/Papers/具身智能/T2S-MPC_Real-Time_Online_Adaptive_Model_Predictive_Control_for_Continuously_Changing_Dynamics|T2S-MPC: Real-Time Online Adaptive Model Predictive Control for Continuously Changing Dynamics]]

![[assets/2612.03242_figure.png|800]]

- **arXiv**: [2612.03242](https://arxiv.org/abs/2612.03242)
- **PDF**: https://arxiv.org/pdf/2612.03242
- **详细分析**: [[20_Research/Papers/具身智能/T2S-MPC_Real-Time_Online_Adaptive_Model_Predictive_Control_for_Continuously_Changing_Dynamics|T2S-MPC: Real-Time Online Adaptive Model Predictive Control for Continuously Changing Dynamics]]
- **作者**: Zeyu Shen, Shiji Peng, Enrique Mallada, Zhuoyuan Wang, Laixi Shi
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 1.6（加权：具身智能 0.9，世界模型 0.2，机器人 0.5）
- **关联关键词**: Robotics, WorldModel, Systems

#### 研究背景与动机

《T2S-MPC: Real-Time Online Adaptive Model Predictive Control for Continuously Changing Dynamics》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots deployed in the physical world often operate under time-varying dynamics, where evolving disturbances, contact conditions, and system properties can cause persistent model mismatch and degrade closed-loop performance. Learning-based model predictive control (MPC) provides a natural framework for addressing this mismatch, but existing online approaches face challenges in continuously adapting ex- pressive dynamics models while meeting tight computational requirements. We propose two-timescale model predictive control (T2S-MPC), a fully online learning-based MPC framework for real-time con- trol under continuously changing dynamics. T2S-MPC learns a neural residual dynamics model using a two-timescale update scheme: the linear output layer adapts rapidly to recent changes, while the hidden- layer representation is refined more slowly using accumulated deployment data. A time-conditioned dy- namics model captures temporal variation over the prediction horizon, while a local linear approxima- tion of the learned residual enables efficient integration with MPC. We evaluate T2S-MPC on quadro- tor tracking under time-varying wind and quadruped locomotion under changing environmental condi- tions, with further hardware validation on a physical quadrotor under dynamically varying wind. Results demonstrate effective online adaptation and real-time closed-loop control under continuously evolving dy- namics, outperforming learning-based MPC baselines. Code and demonstration videos are available at https://github.com/Zeyuu0920/real-time-T2S-MPC.

</details>

---

### [[20_Research/Papers/强化学习/Learning_Cross-Semantic_Force_Residuals_for_Whole-Body_Humanoid_Manipulation|Learning Cross-Semantic Force Residuals for Whole-Body Humanoid Manipulation]]

![[assets/2612.03218_figure.png|800]]

- **arXiv**: [2612.03218](https://arxiv.org/abs/2612.03218)
- **PDF**: https://arxiv.org/pdf/2612.03218
- **详细分析**: [[20_Research/Papers/强化学习/Learning_Cross-Semantic_Force_Residuals_for_Whole-Body_Humanoid_Manipulation|Learning Cross-Semantic Force Residuals for Whole-Body Humanoid Manipulation]]
- **作者**: Mengfan Liu, Dianyu Yin, Bi-Ke Zhu, Sichen Wu, Qian Sun, Weikai Qin, Hesheng Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Learning Cross-Semantic Force Residuals for Whole-Body Humanoid Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Effective use of force feedback is essential for reliable humanoid manipulation under uncertain interaction conditions. However, existing methods often use raw force inputs or focus on force constraints, but rarely extract task-agnostic, explicitly supervised force semantics. To address this limitation, we propose SomaForce-Cross, a shared force-adaptation framework that augments frozen controllers with residual action corrections. The framework fuses explicitly supervised direction and magnitude distributions from bilateral wrist force/torque histories via an outer product. The resulting cross-semantic representation is then fused with action histories to produce action corrections across the arms, waist, and legs. We evaluate the framework in simulation against the frozen scaffolds on four source tasks under physical and sensing perturbations and on two tasks excluded from residual training, deploying the same residual policy without fine-tuning. Compared with scaffold-only control, SomaForce-Cross improves mean success by 3.52 percentage points on average over the source tasks and 17.97 percentage points on the unseen tasks. Beyond these success gains, the learned policy exhibits posture adaptation, achieving greater task progress with lower contact forces on average.

</details>

---

### [[20_Research/Papers/具身智能/AUC-CoT_Action-Uncertainty-Conditioned_Chain-of-Thought_Reasoning_for_Vision-Language-Action_Models|AUC-CoT: Action-Uncertainty-Conditioned Chain-of-Thought Reasoning for Vision-Language-Action Models]]

![[assets/2612.03209_figure.png|800]]

- **arXiv**: [2612.03209](https://arxiv.org/abs/2612.03209)
- **PDF**: https://arxiv.org/pdf/2612.03209
- **详细分析**: [[20_Research/Papers/具身智能/AUC-CoT_Action-Uncertainty-Conditioned_Chain-of-Thought_Reasoning_for_Vision-Language-Action_Models|AUC-CoT: Action-Uncertainty-Conditioned Chain-of-Thought Reasoning for Vision-Language-Action Models]]
- **作者**: Sehee Kweon, Wooyul Jung, Geunhee Kim, Donghwa Kang, Jiwon Mun, Byoung-Tak Zhang, Frank C. Park, Ali Pesaranghader, Alexander W. Olson
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 2.1，机器人 0.7）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《AUC-CoT: Action-Uncertainty-Conditioned Chain-of-Thought Reasoning for Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：DeepThinkVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent work has explored augmenting Vision-Language-Action (VLA) models with Chain-of-Thought (CoT) reasoning to improve robotic manipulation by generating intermediate deliberative representations prior to action prediction. While CoT can improve task performance, it also introduces significant inference overhead and may even degrade performance in simple or unambiguous situations where direct action prediction is sufficient. This raises a practical question for closed-loop robot control: When is reasoning necessary before acting? To address this, we propose Action-Uncertainty-Conditioned Chain-of-Thought (AUC-CoT), a training-free, inference-time framework for token-based VLA models that invokes CoT reasoning based on action uncertainty. A key challenge is measuring uncertainty over tokenized actions. Unlike language tokens, action tokens are discretized values of continuous motions, yet existing measures such as entropy treat them as unordered categories. We therefore propose Action-Uncertainty Metric, which incorporates distances between action bins to capture ambiguity between meaningfully different actions. CoT reasoning is triggered only when the resulting action-uncertainty score exceeds a threshold; otherwise, the model executes the action directly. Empirical results on four tasks of the LIBERO benchmark show that (i) AUC-CoT preserves or improves task success while reducing inference latency by more than 79%, and (ii) our Action-Uncertainty Metric identifies decision-critical moments more accurately than entropy.

</details>

---

### [[20_Research/Papers/机器人/State-Dependent_Effects_of_Leg_Linkage_Mechanisms_on_Joint-Space_Dynamics_in_Humanoid_Robots|State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots]]

![[assets/2612.03166_figure.png|800]]

- **arXiv**: [2612.03166](https://arxiv.org/abs/2612.03166)
- **PDF**: https://arxiv.org/pdf/2612.03166
- **详细分析**: [[20_Research/Papers/机器人/State-Dependent_Effects_of_Leg_Linkage_Mechanisms_on_Joint-Space_Dynamics_in_Humanoid_Robots|State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots]]
- **作者**: Kenya Mori, Shoichi Matsuda, Taiki Ishigaki, Mehdi Benallegue, Marwan Hamze, Soh Yukizaki, Eiichi Yoshida
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，机器人 1.3）
- **关联关键词**: Robotics

#### 研究背景与动机

《State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：JRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Linkage mechanisms are commonly incorporated into humanoid robots to improve their motion capabilities. Although these mechanisms contribute to reducing distal inertia, they also make torque transmission from the actuators to the joints state-dependent. These state-dependent variations may introduce discrepancies between simulation and hardware, but their influence has not been sufficiently investigated. In this study, we explicitly incorporate linkage mechanisms into the joint-level dynamics of a humanoid robot and investigate how they induce state-dependent variations in quantities such as the reflected motor inertia. Simulation results demonstrate that the influence of the linkage mechanisms depends on the robot's motion and becomes particularly significant during dynamic motions involving a wide range of joint configurations. Experiments using a real humanoid robot further show that explicit linkage modeling can improve the reproduction of hardware responses, particularly during large-amplitude motions. These findings provide a basis for future investigations into the impact of explicit linkage modeling on learning-based control and Sim-to-Real transfer.

</details>

---

### [[20_Research/Papers/具身智能/BOLT_Behavior_Mode_Learning_Without_Retraining_Controllers_for_Heterogeneous_Robots_in_Highly_Unstructured_Environments|BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly Unstructured Environments]]

![[assets/2612.03153_figure.png|800]]

- **arXiv**: [2612.03153](https://arxiv.org/abs/2612.03153)
- **PDF**: https://arxiv.org/pdf/2612.03153
- **详细分析**: [[20_Research/Papers/具身智能/BOLT_Behavior_Mode_Learning_Without_Retraining_Controllers_for_Heterogeneous_Robots_in_Highly_Unstructured_Environments|BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly Unstructured Environments]]
- **作者**: Vignesh Rajagopal, Rohan Chandra
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.2，机器人 0.9）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly Unstructured Environments》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A typical approach to robot locomotion in highly unstructured environments is to retrain (or finetune) them for every scenario. Retraining, however, is not always possible or even successful. This is because even though retraining manages to bridge the sim2real gap which helps address robustness and perception-related issues, it does not enable a robot to execute entire behavior modes that it did not see during retraining. For example, a walking humanoid robot would only be retrained across a vast distribution of the walking policy it would not be retrained on crouching, crawling, and sidestepping. Therefore, a highly retrained walking humanoid policy would still fail to clear, say, an overhang. Our goal in this paper is to enable heterogeneous robots to learn a diverse distribution of behavior modes without having to retrain the original controller. The key technical idea in our approach is to encode tokens for the robot's environment (via RGB-D and joint data) as well as its physical capabilities, which we call context tokens, and then match these tokens against the available behavior modes (as behavior mode tokens) using a transformer's cross-attention mechanism. The novelty of our algorithm is that the behavior mode tokens encode the future rollout effects of each behavior mode that is, in addition to encoding, it also takes into account the gait and trajectory of the robot as it moves. We compared our approach to state-of-the-art navigation and locomotion baselines in a challenging obstacle course to show that none of the baselines are able to succeed in that course unless they are deployed with our behavior distribution model, even when those baselines are fine-tuned. Furthermore, our approach is embodiment-agnostic: we show that our approach works with quadruped as well as humanoid robots. Project page and code are available at https://autonavbot.github.io/BOLT/

</details>

---

### [[20_Research/Papers/具身智能/InterTrojan_Interaction-Aware_Backdoor_Attacks_on_Multi-Agent_Vision-Language-Action_Systems|InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems]]

![[assets/2612.03110_figure.png|800]]

- **arXiv**: [2612.03110](https://arxiv.org/abs/2612.03110)
- **PDF**: https://arxiv.org/pdf/2612.03110
- **详细分析**: [[20_Research/Papers/具身智能/InterTrojan_Interaction-Aware_Backdoor_Attacks_on_Multi-Agent_Vision-Language-Action_Systems|InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems]]
- **作者**: Haotian Zhou
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 3.1（加权：具身智能 2.1，大模型 0.5，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems》归入 具身智能、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：BadVLA, DropVLA, MA-VLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models are moving from single-robot control to teams of embodied agents that share a workspace, observe one another, and coordinate over long horizons. This shift creates a new attack surface: a victim observes teammates whose articulated activities may serve as visual trigger conditions. Existing VLA backdoors focus on isolated agents and triggers inserted into their own observations. Extending them to teams is difficult because teammate motion is entangled with root trajectories, object state changes, and task progress. We present InterTrojan, a backdoor attack on multi-agent VLAs. We propose a family of novel and practical triggers. The peer-informed trigger uses a designated teammate behavior, while the task-conditioned trigger reveals a security risk associated with ordinary sub-tasks performed under legitimate task assignments. Our core mechanism, Articulation Binding, constructs matched counterfactual clips that control for root motion, object states, and camera motion, and selects poisoned demonstrations to promote selective activation toward designated teammate articulations. We study two payloads, Coordination Drift and Dependency Stall, which alter execution timing and delay dependent stages in collaborative tasks. Across five RoboFactory tasks with two to four agents, InterTrojan achieves a mean attack success rate of 87.6% and a mean clean task success rate of 79.4%, compared with 82.8% for the clean model. Attack success rates remain between 59.9% and 67.9% under the most effective defenses tested.

</details>

---

### [[20_Research/Papers/强化学习/Safety-Conditioned_Motion_Tracking_for_Humanoid_Robots|Safety-Conditioned Motion Tracking for Humanoid Robots]]

![[assets/2612.03087_figure.png|800]]

- **arXiv**: [2612.03087](https://arxiv.org/abs/2612.03087)
- **PDF**: https://arxiv.org/pdf/2612.03087
- **详细分析**: [[20_Research/Papers/强化学习/Safety-Conditioned_Motion_Tracking_for_Humanoid_Robots|Safety-Conditioned Motion Tracking for Humanoid Robots]]
- **作者**: Daniel Morton, Marco Pavone, Carmelo Sferrazza, Koushil Sreenath
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 3.2（加权：具身智能 1.5，强化学习 0.2，世界模型 0.2，机器人 1.3）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《Safety-Conditioned Motion Tracking for Humanoid Robots》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：CBF-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning has recently enabled humanoid robots to track agile reference motions, but blindly tracking these motions (with no knowledge of the external environment) can quickly lead to damage or injury to the robot, its surroundings, and any people in close proximity. Purely model-based safety layers provide an initial approach to addressing these problems, but these typically require strong assumptions about the dynamics model and contacts to work reliably. To reduce assumptions and address this gap in humanoid safety, we present a procedure for training whole-body tracking policies in a safety-conditioned manner, allowing the robot to capably track a reference motion when far from obstacles, and minimally adjust its behavior to remain safe when obstacles are near. In experiments on highly-constrained scenes, we demonstrate a reduction in expected constraint violation magnitude of 97% across a suite of reference motions, and show successful transfer to collision-free motion tracking on hardware. Our findings extend to cases where we evaluate on collision geometry unseen in training, and with runtime-adjusted conservatism parameters. Broadly, results suggest that safety can be learned as a natural extension of motion tracking. Code and additional media are available at: https://amazon-far.github.io/safe_motion_tracking

</details>

---

### [[20_Research/Papers/强化学习/On-Policy_Distillation_for_Compact_VLM_Planners_in_Physical_Harnesses|On-Policy Distillation for Compact VLM Planners in Physical Harnesses]]

![[assets/2612.03077_figure.png|800]]

- **arXiv**: [2612.03077](https://arxiv.org/abs/2612.03077)
- **PDF**: https://arxiv.org/pdf/2612.03077
- **详细分析**: [[20_Research/Papers/强化学习/On-Policy_Distillation_for_Compact_VLM_Planners_in_Physical_Harnesses|On-Policy Distillation for Compact VLM Planners in Physical Harnesses]]
- **作者**: Junhong Li, Yifan Niu, Han Xiao, Dongyi Liu, Chen Zhang, Yan Zhou, Jia Li
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.2（加权：具身智能 0.3，大模型 0.4，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《On-Policy Distillation for Compact VLM Planners in Physical Harnesses》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large vision-language models (VLMs) provide strong planning capabilities, but calling them at every decision step adds latency to robot execution. This motivates transferring their capabilities to compact planners. A straightforward approach is to train a compact planner on teacher demonstrations through supervised fine-tuning (SFT). However, these demonstrations may not cover situations caused by the student's own errors. Such errors can compound over successive decisions. To address this mismatch, we apply on-policy distillation (OPD) to VLM planning through a fixed physical harness. The student collects both successful and failed interactions, and a frozen teacher provides next-token targets under the same observations, tool feedback, and response prefixes. Fresh rollouts after every update keep supervision aligned with the student's changing behavior. Our 4B planner achieves 65.1% success on LIBERO-Pro and 59.57% on a 700-case LIBERO-Plus subset, outperforming offline SFT by 7.75 and 4.43 percentage points, respectively. On the Plus subset, it also reduces output tokens per episode by 41.2%. In shared-request replay tests, it delivers 3.15$\times$ the output throughput of the 27B teacher. Code will be released at https://github.com/LilRodriguez/opd4phyAgent.

</details>

---

### [[20_Research/Papers/具身智能/SplatSlopes_A_Real2Sim2Real_RGB-D_Test-Time_Training_Framework_for_Humanoid_Locomotion_on_Challenging_Terrain|SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain]]

![[assets/2612.03074_first_page.png|800]]

- **arXiv**: [2612.03074](https://arxiv.org/abs/2612.03074)
- **PDF**: https://arxiv.org/pdf/2612.03074
- **详细分析**: [[20_Research/Papers/具身智能/SplatSlopes_A_Real2Sim2Real_RGB-D_Test-Time_Training_Framework_for_Humanoid_Locomotion_on_Challenging_Terrain|SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain]]
- **作者**: Aneesh Chavan, Claudia Castagna, Rohan Chandra
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 4.0（加权：具身智能 2.7，机器人 1.3）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：结果验证了方案可行性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We aim to enable humanoid robot locomotion policies trained in simulation to generalize to unseen, real-world environments by overcoming domain shift, also known as closing the sim2real gap. A growing area of research focuses on doing so through test-time training via Real2Sim2Real environment generation. This paradigm is relatively unexplored for photorealistic RGB-based test-time training of RL locomotion policies. Most state-of-the-art Real2Sim2Real frameworks for humanoid locomotion are either limited to depth and proprioception or do not use RGB information to its full potential. In this paper, we demonstrate that 3D Gaussian Splatting can be utilized effectively to generate novel views for RGB-based test-time training and can inform terrain properties. To test the limits of our framework, we finetune and evaluate state-of-the-art humanoid locomotion policies in challenging outdoor terrain with varying geometry and terrain type. Finetuning in our environments leads to more robust locomotion, adaptation to specific scenes without catastrophic forgetting, higher generalization to out of distribution velocities up to $2.0\,\mathrm{m\,s^{-1}}$ and a 23 percentage point increase in success rate on average across a variety of policies, embodiments and environments. Finetuned policies are validated and deployed on a humanoid platform.

</details>

---

### [[20_Research/Papers/具身智能/ANCHOR_An_Executive_Runtime_Harness_for_Zero-Shot_Vision-Language_Navigation_and_Mobile_Manipulation|ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation]]

![[assets/2612.02981_figure.png|800]]

- **arXiv**: [2612.02981](https://arxiv.org/abs/2612.02981)
- **PDF**: https://arxiv.org/pdf/2612.02981
- **详细分析**: [[20_Research/Papers/具身智能/ANCHOR_An_Executive_Runtime_Harness_for_Zero-Shot_Vision-Language_Navigation_and_Mobile_Manipulation|ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation]]
- **作者**: Aathman Tharmasanthiran, Robin M. A. Eshraghi, Jayanth Srinivasa, Akshay Jajoo, Upinder Kaur
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.2（加权：具身智能 1.2，大模型 0.5，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation》归入 具身智能、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

End-to-end vision-language-action (VLA) policies entangle high-level semantic reasoning with embodiment-specific motor control, leading to severe performance drops under scene layout or robot morphology shifts. Modular tool-calling agents decouple low-level control, yet still rely on foundation models to track task state in text transcripts, judge visual groundings, and dispatch irreversible physical motions. We contend that dependable zero-shot robot autonomy depends on moving these executive responsibilities into a dedicated runtime harness. We present ANCHOR, a verify-before-commit executive harness in which stateless, interchangeable vision-language model (VLM) planners act exclusively through typed semantic primitives. Geometric adapters lift 2D images and map points into 3D metric goals for off-the-shelf mapping, navigation, segmentation, and grasping modules. To resolve the standoff mismatch between obstacle-inflated base navigation and close-range perception, a visibility-constrained whole-body inverse kinematics solver couples base placement with 6-DoF manipulation. Programmatic transition rules update task checklists and uncertainty-aware spatial memory directly from execution outcomes, while multi-stage visual gates screen flawed groundings before motion and audit trajectories afterward. Operating zero-shot without demonstrations, ANCHOR improves R2R-CE navigation success from 48.0% to 63.0% over a matched-backbone tool-calling agent and raises mean partial-completion q-scores from 26.6% to 67.3% across five embodiment-adapted OmniGibson household tasks over the demonstration-trained 2025 BEHAVIOR Challenge winner.

</details>

---

### [[20_Research/Papers/机器人/EXOperation_Teaching_a_Dexterous_Robot_Hand_from_Within|EXOperation: Teaching a Dexterous Robot Hand from Within]]

![[assets/2612.02910_figure.png|800]]

- **arXiv**: [2612.02910](https://arxiv.org/abs/2612.02910)
- **PDF**: https://arxiv.org/pdf/2612.02910
- **详细分析**: [[20_Research/Papers/机器人/EXOperation_Teaching_a_Dexterous_Robot_Hand_from_Within|EXOperation: Teaching a Dexterous Robot Hand from Within]]
- **作者**: Hughson Wong, Hongyi Fan, Yue Yang, Thomas Chang, Siddharth Ghodasara, Quanliang Xie, Luyang Hu, Quanting Xie
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.2，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《EXOperation: Teaching a Dexterous Robot Hand from Within》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Teleoperation collects demonstrations on the deployment robot but remains slow and prone to failure, while many UMI-style interfaces simplify collection at the cost of an embodiment gap. We present Exoperation, which closes this gap by making the demonstration interface and the execution hardware the same object: a fully 3D-printed 11-DoF hand, under USD 1,300 per hand, that the operator wears on a gravity-compensated arm and uses to move the robot from within. With finger-servo torque disabled, the operator physically guides the hand and arm while their built-in encoders record the 11 hand and 7 arm joint coordinates, so demonstrations are captured directly in robot joint coordinates without retargeting, and direct mechanical guidance preserves contact feedback. On an adapted POMDAR benchmark, one operator using Exoperation succeeded in 303/320 trials (94.7%), and another teleoperating the same robot succeeded in 34/340 (10.0%). Exoperation succeeded on 16 of 17 setups and skipped the scissors task. Teleoperation succeeded on seven. Across the seven setups completed by both interfaces, the unweighted mean of per-setup successful-attempt completion time is 15.7 s for Exoperation versus 41.3 s for teleoperation, approximately 62% shorter. Because demonstrations are recorded in robot joint coordinates, they are directly executable: open-loop replay reproduces three multi-stage bimanual tasks of 23-60 s, including a drawer task with a hand-to-hand handoff and a two-tier cup stack. Across three single-arm tasks, policies trained on fewer than 100 demonstrations per task achieved 70-80% success in 10 rollouts per task. Collection took 66-82 min per task, excluding rest.

</details>

---

### [[20_Research/Papers/机器人/Trust-Aware_Safe_Manipulator_Control_in_Robot-To-Human_Handovers|Trust-Aware Safe Manipulator Control in Robot-To-Human Handovers]]

![[assets/2612.02811_figure.jpg|800]]

- **arXiv**: [2612.02811](https://arxiv.org/abs/2612.02811)
- **PDF**: https://arxiv.org/pdf/2612.02811
- **详细分析**: [[20_Research/Papers/机器人/Trust-Aware_Safe_Manipulator_Control_in_Robot-To-Human_Handovers|Trust-Aware Safe Manipulator Control in Robot-To-Human Handovers]]
- **作者**: Ariana Spalter, Maria Charitidou, John S. Baras, Laura M. Hiatt
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Trust-Aware Safe Manipulator Control in Robot-To-Human Handovers》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Safety and trust are both vital components of successful robot-to-human (R2H) handover tasks. While safety is studied heavily, trust is often thought of as either a result of safety or performance, or is not considered at all. In this work, we develop a novel, dynamic computational model of human trust during R2H handovers that is inspired by prior human robot interaction (HRI) studies. It incorporates concepts of robot performance, a person's general propensity to trust, and a person's perceived danger due to the object held by the robot. We then embed this model into a novel controller for trust-aware, safe R2H handovers, which uses computed trust to inform how conservative the robot's motion should be in real-time. We formally prove that the resulting kinematic trajectories maintain safety, and show conditions for our design to scale to the full robot manipulator dynamics. We experimentally validated our work both on a simulated and real R2H handover task. Our simulation study analyzed the impact of performance weight on computed trust, allowing us to ground the weight to prioritize smoothness and proper rewards for performance and safety during a R2H task. In our real-world experiments, we validated our theoretical contributions and showed, through comparison to prior work, how adding a trust model to a safety controller can increase the conservatism and computed trust with minimal loss in task completion time.

</details>

---

### [[20_Research/Papers/机器人/Design_of_a_Uniform_Twisted-String_Actuator_for_Robotic_Motion|Design of a Uniform Twisted-String Actuator for Robotic Motion]]

![[assets/2612.02803_figure.png|800]]

- **arXiv**: [2612.02803](https://arxiv.org/abs/2612.02803)
- **PDF**: https://arxiv.org/pdf/2612.02803
- **详细分析**: [[20_Research/Papers/机器人/Design_of_a_Uniform_Twisted-String_Actuator_for_Robotic_Motion|Design of a Uniform Twisted-String Actuator for Robotic Motion]]
- **作者**: Nils Roede, Jack Yan, Mark Yim
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics

#### 研究背景与动机

《Design of a Uniform Twisted-String Actuator for Robotic Motion》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕论文提出的建模、算法或系统设计进行实验验证。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Twisted-string actuators (TSAs) offer considerable potential as compact, lightweight, and compliant actuators for robotic systems. Traditional TSAs are limited by nonlinear transmission, narrow usable stroke, and lifecycle constraints which have restricted their broader adoption in robotics. This work introduces the uniform twisted-string actuator (UTSA), in which the introduction of a linkage causes the tensile elements to wrap at a constant angle. The resulting design provides a high stroke without overtwisting/coiling, together with intrinsically constant transmission and improved high-stroke durability. We demonstrate a highly linear transmission and improved performance over alternative TSAs, with stroke solely constrained by linkage design but experimentally demonstrated to 82%. We also evaluate the UTSA lifecycle at 63% stroke, reaching a lifecycle count of 46,828. The actuators are then integrated into two different motor module designs and a 3-DoF robotic arm with closed-loop position control. These results demonstrate how the UTSA design addresses key limitations of conventional TSAs and enables high-stroke, scalable compact robotic joints.

</details>

---

### [[20_Research/Papers/具身智能/Neso_Unlocking_Robot-Use_Capability_in_LLMs_Efficiently_via_Reinforcement_Learning|Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning]]

![[assets/2612.02557_figure.png|800]]

- **arXiv**: [2612.02557](https://arxiv.org/abs/2612.02557)
- **PDF**: https://arxiv.org/pdf/2612.02557
- **详细分析**: [[20_Research/Papers/具身智能/Neso_Unlocking_Robot-Use_Capability_in_LLMs_Efficiently_via_Reinforcement_Learning|Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning]]
- **作者**: Kehan Li, Kun Xiang, Zesen Cheng, Pengchong Qiao, Minghao Zhu, Bohan Hou, Xin Li, Minghua Zeng, Siteng Huang, Yaxi Zhao, Xu Wang, Siheng Li...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能, 大模型
- **相关性评分**: 2.6（加权：具身智能 0.6，大模型 0.1，强化学习 0.8，机器人 1.1）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning》归入 机器人、强化学习、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Neso-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We introduce Neso, a family of open-weight robot-use agent (RUA) with 4B and 27B variants for closed-loop robot manipulation. Both models issue end-effector commands directly from task instructions, visual observa- tions, and robot state. We train Neso-27B through simulated interaction on LIBERO-Spatial tasks, without expert demonstrations or external action policies. To facilitate efficient reinforcement learning (RL) for Neso-27B, we devise Neso-RL that uses a tree-structured curriculum to accelerate exploration on full tasks, verifiable task progress to address sparse rewards, and staged context annealing to reduce the cost of long rollouts. We further distill the successful RL rollouts of Neso-27B into Neso-4B and refine it with RL to enable local deployment of RUA. On LIBERO-Spatial, post-training raises the success rate of Neso-27B from 0.2% to 70.6%, and the 4B model even reaches 71.6%. In addition, Neso-27B shows strong robustness to various task perturbations, obtaining 67.8% and 68.2% success rates on the Spatial subsets of LIBERO-Plus and LIBERO-PRO, respectively. More surprisingly, although trained only on a single-arm Franka in simulation, it achieves 60.0% zero-shot success rate on the general-pickup task of RoboDojo (dual-arm ARX-X5 in simulation) and succeeds in 12 of 40 trials on four unseen real-robot tasks (OpenARM). This study provides an efficient approach for robot-use agent training, showing promising potential for scaling and generalizing to demanding real-world tasks

</details>

---

### [[20_Research/Papers/具身智能/LeBox_A_Self-Resetting,_Self-Scoring_Task_Board_for_Low-Cost_Real-World_Evaluation_of_Robot_Manipulation_Policies|LeBox: A Self-Resetting, Self-Scoring Task Board for Low-Cost Real-World Evaluation of Robot Manipulation Policies]]

![[assets/2612.02474_figure.png|800]]

- **arXiv**: [2612.02474](https://arxiv.org/abs/2612.02474)
- **PDF**: https://arxiv.org/pdf/2612.02474
- **详细分析**: [[20_Research/Papers/具身智能/LeBox_A_Self-Resetting,_Self-Scoring_Task_Board_for_Low-Cost_Real-World_Evaluation_of_Robot_Manipulation_Policies|LeBox: A Self-Resetting, Self-Scoring Task Board for Low-Cost Real-World Evaluation of Robot Manipulation Policies]]
- **作者**: Simon Cowling
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.2，机器人 1.1）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《LeBox: A Self-Resetting, Self-Scoring Task Board for Low-Cost Real-World Evaluation of Robot Manipulation Policies》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ArmnetBench, AutoEval, FurnitureBench, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Measuring the real-world success rate of any robot policy (including learned manipulation) requires many physical trials, and every trial ends with a person returning the scene to a start state (resetting the environment) and judging the outcome (scoring). For low-cost arms this human time, not robot time or compute, limits how many trials are run. We present the design of LeBox, an open task board for the LeRobot ecosystem and the SO-101 arm in which the environment resets and scores itself, completely independent of human interaction. Every manipulable element is built around the same serial bus servo that drives the arm, and that one servo has three roles: with torque disabled it is a passive, back-drivable joint that the robot operates; its absolute encoder reports the element's state as ground truth for scoring; and with torque enabled it returns the element to any commanded or randomised start state. LeBox is modular: each element is a self-contained tile with its own servo, and tiles interlock in any number and arrangement on a single daisy-chained bus. The first configuration is a 2x2 block of four modules (a knife switch, a rotary dial, a push-pull plunger and a linear slider) with printed markings so that goals can be specified in language. The modules reuse the tile interface of Microsoft's BusyBox benchmark. To our knowledge, LeBox is the first open-source task board whose elements reset and score themselves with on-board actuation, requiring neither an operator nor a robot-executed reset policy, and no operator or camera system for scoring. The same automatic reset removes the operator's reset work when recording teleoperated demonstrations. The parametric CAD source is released with the paper. This is a design paper: the hardware build, software, testing and experimental results will be released in a subsequent version of this paper.

</details>

---
