# cs.CV | Computer Vision and Pattern Recognition | 2026-12-21

#arxiv #ComputerScience

**论文数**: 12

### [[20_Research/Papers/具身智能/NaviWAM_Coupled_World-Action_Prediction_for_Embodied_Navigation|NaviWAM: Coupled World-Action Prediction for Embodied Navigation]]

![[assets/2612.30565_figure.png|800]]

- **arXiv**: [2612.30565](https://arxiv.org/abs/2612.30565)
- **PDF**: https://arxiv.org/pdf/2612.30565
- **详细分析**: [[20_Research/Papers/具身智能/NaviWAM_Coupled_World-Action_Prediction_for_Embodied_Navigation|NaviWAM: Coupled World-Action Prediction for Embodied Navigation]]
- **作者**: Lu Yue, Jiahang Liu, Siyuan Li, Pengju Tian, Qi Su, Zirui Zhou, Tianyu Xu, Minghan Li, Wenbo Cui, Zhiyong Wang, Ruochen Xu, Feitian Zhang...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.0（加权：具身智能 1.5，大模型 0.2，机器人 0.3）
- **关联关键词**: LLM, Agent, EmbodiedAI

#### 研究背景与动机

《NaviWAM: Coupled World-Action Prediction for Embodied Navigation》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：AstraNav-World, Chen2025AstraNavWorld, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied navigation requires agents to translate task specifications and evolving visual observations into executable motion. Action labels supervise low-dimensional trajectories but do not directly constrain the richer visual changes along a route. We introduce NaviWAM, a coupled world--action prediction framework that complements trajectory supervision with next-frame feature prediction. A vision--language model integrates the task with long-horizon visual history to condition a shared dual-stream predictor. The predictor supports two separately invoked tasks: trajectory prediction (Policy) and next-frame feature prediction (NF). Shared parameters and cross-stream attention allow NF supervision to update components used for navigation. Labeled navigation sequences supervise both tasks, while additional video--instruction pairs provide NF targets without trajectory annotations. The same objective supports offline target-domain video adaptation: target videos contribute NF supervision, while source trajectories retain Policy supervision through replay. At deployment, only the Policy task is sampled, without generating future visual observations. With separately trained vision-and-language and point-goal models, NaviWAM achieves competitive results across continuous navigation benchmarks. Under matched data and optimization budgets, NF improves RxR-CE SR/SPL by 1.5/2.2 points, with additional videos contributing a further 3.2/2.4 points, reaching 63.6/52.5. On VLNVerse, video-based NF adaptation improves fine- and coarse-grained SR by 6.91 and 7.07 points, respectively, without target-scene trajectory supervision.

</details>

---

### [[20_Research/Papers/具身智能/HeyCine_Language-Directed_Embodied_Cinematography_via_Progress-Grounded_Relational_Control|HeyCine: Language-Directed Embodied Cinematography via Progress-Grounded Relational Control]]

![[assets/2612.30436_figure.png|800]]

- **arXiv**: [2612.30436](https://arxiv.org/abs/2612.30436)
- **PDF**: https://arxiv.org/pdf/2612.30436
- **详细分析**: [[20_Research/Papers/具身智能/HeyCine_Language-Directed_Embodied_Cinematography_via_Progress-Grounded_Relational_Control|HeyCine: Language-Directed Embodied Cinematography via Progress-Grounded Relational Control]]
- **作者**: Kui Wu, Beiyu Guo, Peijin Lin, Fuyuan Yang, Haijun Liu, Siwen Wang, Zhoujun Li, Hao Chen, Fangwei Zhong
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.8（加权：具身智能 1.5，机器人 0.3）
- **关联关键词**: Multimodal, EmbodiedAI, RL

#### 研究背景与动机

《HeyCine: Language-Directed Embodied Cinematography via Progress-Grounded Relational Control》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We study language-directed embodied cinematography, where a physical camera autonomously films a moving subject from a plain-language shot. Such a shot demands steady progress and real-time reaction to unpredicted subject motion and platform lag, yet open-loop planners lose the subject and numeric-goal controllers stall when intent changes mid-shot. We introduce HeyCine, a progress-grounded relational control framework that keeps shot progress and real-time correction separate. Its vision-language planner reads the language shot, past frames, and a coarse progress estimate, predicting short-horizon camera-subject relation changes without relying on elapsed time. Grounding turns these changes into concrete targets, re-anchoring them to live views and locking distance and height when instructed. Those targets drive a residual flight policy trained to recover from abrupt switches and a fast gaze loop; together they keep the subject in frame. The framework is trained on CineKite-1M, a 28-hour synthetic flight dataset (810K+ verified clips) from our automated closed-loop pipeline, and evaluated on our CineKite benchmark across 35 shot categories. Across 14 unseen high-fidelity scenes, HeyCine reaches 97.2% direction consistency on single-shot episodes, with 11-21x lower jerk than privileged numeric-goal controllers. Under mid-shot switches, it also outperforms numeric-goal MPC on all six metrics.

</details>

---

### [[20_Research/Papers/具身智能/The_Evaluator_Within_Uncovering_Emergent_Self-Evaluation_in_Embodied_Models|The Evaluator Within: Uncovering Emergent Self-Evaluation in Embodied Models]]

![[assets/2612.30320_figure.png|800]]

- **arXiv**: [2612.30320](https://arxiv.org/abs/2612.30320)
- **PDF**: https://arxiv.org/pdf/2612.30320
- **详细分析**: [[20_Research/Papers/具身智能/The_Evaluator_Within_Uncovering_Emergent_Self-Evaluation_in_Embodied_Models|The Evaluator Within: Uncovering Emergent Self-Evaluation in Embodied Models]]
- **作者**: Yongkang Deng, Weijie Tu, Zhirui Fang, Samith Va, Pengxu Wei, Xiu Li, Jianbin Jiao, Weijian Deng
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.8（加权：具身智能 1.5，机器人 0.3）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《The Evaluator Within: Uncovering Emergent Self-Evaluation in Embodied Models》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

How much does an embodied model reveal about its own execution reliability through the actions it generates? Recent work demonstrates the promise of intrinsic self-evaluation, but its measured effectiveness depends on how action predictions are converted into execution-level scores. We investigate whether conventional scoring underestimates this capability and identify the choices that better expose the underlying reliability evidence. We present an empirical reassessment of intrinsic self-evaluation across autoregressive and diffusion- or flow-based embodied models. On the same recorded executions, we examine how token selection, action-prediction alignment, normalization, and temporal aggregation affect two intrinsic signals: action-token confidence and consistency between successive action chunks. We find that these choices can substantially change how well the signals distinguish successful from failed executions. Guided by this analysis, we construct simple scores that convert outputs already produced during action generation into execution-level scores, without auxiliary detector training, additional action samples, or labeled target-task calibration. Experiments on LIBERO-Reflect and LIBERO-Plus, supplemented by real-world manipulation, demonstrate that intrinsic self-evaluation can be stronger than conventional scoring suggests.

</details>

---

### [[20_Research/Papers/具身智能/CrossMemVLA_Anchor-Event_Memory_Coupling_for_Vision-Language-Action_Models|CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models]]

![[assets/2612.30283_figure.png|800]]

- **arXiv**: [2612.30283](https://arxiv.org/abs/2612.30283)
- **PDF**: https://arxiv.org/pdf/2612.30283
- **详细分析**: [[20_Research/Papers/具身智能/CrossMemVLA_Anchor-Event_Memory_Coupling_for_Vision-Language-Action_Models|CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models]]
- **作者**: Wei Chai, Jiahao Zhu, Hongqing Liu, Di Wu, Xuetao Xing, Huaxia Xia
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：CrossMemVLA, EventVLA, KC-VLA, KeyMemVLA, MemoryVLA, RMBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In long-horizon manipulation, task-relevant visual cues may disappear from view, while similar observations can correspond to different execution stages, requiring robots to recover historical visual evidence and infer task progress from past events. These two processes are interdependent: task progress determines which historical visual evidence is relevant, while that visual evidence, in turn, helps resolve ambiguities in progress inference. Jointly addressing visual evidence retrieval and task progress estimation under a limited memory budget therefore poses a key challenge. To address this challenge, we introduce CrossMemVLA, a sparse predictive memory framework that augments pretrained vision-language-action (VLA) models through anchor-event memory coupling. Visual anchor memory jointly learns keyframe selection and compact visual encoding, storing local candidate features paired with summaries of their source frames. Semantic event memory represents execution history as phase-status records and combines this history with current observations to construct progress-aware queries. The coupling mechanism is bidirectional: progress-aware queries guide dynamic selection of relevant local features within stored anchors, while selected visual evidence is fused with event history for current event recognition and multi-horizon future event prediction. Shared visual evidence and event prediction distributions jointly condition VLA action generation through bounded-length prefixes. Across 17 tasks in RMBench and RoboTwin-MeM, CrossMemVLA achieves mean success rates of 83.2% and 84.0%, respectively, outperforming the corresponding EventVLA configurations by 15.4 and 8.8 percentage points. On three real-robot tasks, CrossMemVLA achieves 70.7% mean success, compared with 1.3% for $π_{0.5}$ and 44.0% for EventVLA on the same bimanual platform.

</details>

---

### [[20_Research/Papers/具身智能/Vision-Language_Reward_Models_Confuse_Near-Misses_with_Successes_in_Robot_Manipulation|Vision-Language Reward Models Confuse Near-Misses with Successes in Robot Manipulation]]

![[assets/2612.30279_figure.png|800]]

- **arXiv**: [2612.30279](https://arxiv.org/abs/2612.30279)
- **PDF**: https://arxiv.org/pdf/2612.30279
- **详细分析**: [[20_Research/Papers/具身智能/Vision-Language_Reward_Models_Confuse_Near-Misses_with_Successes_in_Robot_Manipulation|Vision-Language Reward Models Confuse Near-Misses with Successes in Robot Manipulation]]
- **作者**: Kevin Yang, Kanpat Vesessook, Aaron Zhang
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Vision-Language Reward Models Confuse Near-Misses with Successes in Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：FailBench, GE-Sim, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language models (VLMs) are increasingly used as reward models for robot manipulation, where they filter and rerank a policy's rollouts. They are typically evaluated on how well they separate successful rollouts from failed ones. Most failures in these evaluations are obvious, such as a dropped object, yet reward models are now often applied to policies that are already competent, where nearly every rollout ends close to success. To measure this setting, we find for each task in simulation how far the object can be moved before the task no longer counts as complete, and we create failures just past that limit (near-misses) and far beyond it (gross failures). We test thirteen judges on four LIBERO suites. Every functional judge is worse at telling successes from near-misses than from gross failures. This also holds for failures that a robot policy (OpenVLA) makes on its own, not only for the failures we create. In a blinded study, people shown the judges' own frames see the near-misses that judges miss on two of the three suites. On the third, near-misses are close to the limit of what the images show. When a judge picks the best of three rollouts, near-misses erase on average 30-61% of its advantage over picking at random, depending on the suite. We also create rollouts in which the object is moved but the task still succeeds. Judges score these lower than untouched successes, so their scores fall with displacement. Across the judges we test, near-miss accuracy varies more from task to task than from judge to judge, so a benchmark's score depends heavily on which tasks it includes. Fine-tuning on our near-misses helps on new tasks from the suites it was trained on but does not transfer reliably to an unseen suite. We recommend that reward-model benchmarks report near-miss accuracy separately and show how it varies with task difficulty.

</details>

---

### [[20_Research/Papers/大模型/LSM-VLM_Combining_Long-_and_Short-Term_Memory_with_a_World_Model_for_3D_Spatial_Reasoning|LSM-VLM: Combining Long- and Short-Term Memory with a World Model for 3D Spatial Reasoning]]

![[assets/2612.30223_figure.png|800]]

- **arXiv**: [2612.30223](https://arxiv.org/abs/2612.30223)
- **PDF**: https://arxiv.org/pdf/2612.30223
- **详细分析**: [[20_Research/Papers/大模型/LSM-VLM_Combining_Long-_and_Short-Term_Memory_with_a_World_Model_for_3D_Spatial_Reasoning|LSM-VLM: Combining Long- and Short-Term Memory with a World Model for 3D Spatial Reasoning]]
- **作者**: Jiageng Liu, Nirav Savaliya, Faizan Siddiqui, Sahith Reddy Chada, Enna Sachdeva
- **cs 子类**: cs.CV
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型
- **相关性评分**: 1.4（加权：大模型 0.6，世界模型 0.8）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《LSM-VLM: Combining Long- and Short-Term Memory with a World Model for 3D Spatial Reasoning》归入 世界模型、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：ESI-Bench, VQA, VSI-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A video can show every object in a question yet omit the viewpoint needed to answer it. LSM-VLM combines a long-term scene graph with a short-term bird's-eye-view map for 3D spatial reasoning. A vision-language model selects a target node in the graph. If the video covers the target pose, the system retrieves a frame. Otherwise, a world model generates views along a path planned on the map. To limit the effect of hallucinations, we update map cells using geometric confidence and admit objects to the graph only when the map supports them. Reusing observed views reduces world-model calls from 2.4 to 1.7 per question on VSI-Bench. With Qwen3-VL-8B, LSM-VLM scores 69.2% on VSI-Bench and 63.6% on SQA3D. It gains 7.7 points over the fine-tuned backbone on VSI-Bench, including 27.4 on relative direction and 18.8 on route planning.

</details>

---

### [[20_Research/Papers/强化学习/DexSkydive_Real-Time_Computer-Use_Agents_Steer_In-Hand_Manipulation_through_a_Curve_Dynamics_Model|DexSkydive: Real-Time Computer-Use Agents Steer In-Hand Manipulation through a Curve Dynamics Model]]

![[assets/2612.30130_figure.png|800]]

- **arXiv**: [2612.30130](https://arxiv.org/abs/2612.30130)
- **PDF**: https://arxiv.org/pdf/2612.30130
- **详细分析**: [[20_Research/Papers/强化学习/DexSkydive_Real-Time_Computer-Use_Agents_Steer_In-Hand_Manipulation_through_a_Curve_Dynamics_Model|DexSkydive: Real-Time Computer-Use Agents Steer In-Hand Manipulation through a Curve Dynamics Model]]
- **作者**: Haoyu Zhao, Xudong Wang, Feibo Duan, Weiguang Zhao, Chen Gao, Jianshu Zhou, Shuicheng Yan
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 具身智能, 大模型, 机器人
- **相关性评分**: 2.2（加权：具身智能 0.6，大模型 0.5，世界模型 0.8，机器人 0.3）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《DexSkydive: Real-Time Computer-Use Agents Steer In-Hand Manipulation through a Curve Dynamics Model》归入 世界模型、具身智能、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Real-time computer-use agents such as Skydive can operate any software through its GUI, but the GUIs of robots were not designed for them, least of all for dexterous manipulation. A dexterous hand appears as a list of separate joint sliders, so an agent has to spread a single hand pose over many drags and many time steps while the object in the hand keeps moving. We present DexSkydive, a framework that pairs a GUI built for computer-use agents with a model that makes complex manipulation real-time. The GUI replaces the sliders with one curve over all joints, which an agent reads at a glance and writes with a single stroke. Our semantic Curve Dynamics Model (CDM) turns each command of the agent into the evolution of this curve at the rate of contact and rolls it seconds ahead, so that the GUI shows where the hand is heading, while a frozen residual policy adds the contact correction. On this GUI, Skydive forms gestures such as a fist or a victory sign on an Allegro Hand with one stroke each. On pen spinning with the Wuji Hand 2 in MuJoCo, DexSkydive spins the pen through the CDM in all 20 trials, and the hand keeps the pen in 36 of 40 sessions in which the command changes every few seconds, with the whole loop running at 50 Hz. To our knowledge, DexSkydive is the first system to control a dexterous hand through one curve over all joints, which lets computer-use agents steer it in real time. Project page: https://gulucaptain.github.io/DexSkydive/.

</details>

---

### [[20_Research/Papers/具身智能/Beyond_Scene_Geometry_Benchmarking_and_Enhancing_Embodied_Metric_Reasoning|Beyond Scene Geometry: Benchmarking and Enhancing Embodied Metric Reasoning]]

![[assets/2612.30012_figure.png|800]]

- **arXiv**: [2612.30012](https://arxiv.org/abs/2612.30012)
- **PDF**: https://arxiv.org/pdf/2612.30012
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_Scene_Geometry_Benchmarking_and_Enhancing_Embodied_Metric_Reasoning|Beyond Scene Geometry: Benchmarking and Enhancing Embodied Metric Reasoning]]
- **作者**: Zhijie Lin, Shimao Chen, Duanchu Wang, Di Wang
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.5（加权：具身智能 1.2，大模型 0.1，机器人 0.2）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Beyond Scene Geometry: Benchmarking and Enhancing Embodied Metric Reasoning》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：ESQA, MSQA, Real-3DQA, ScanNet, ScanQA, VSI-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Understanding a 3D scene alone does not tell an embodied agent what it can safely do. Such judgments require interpreting geometric quantities relative to the agent's pose and, where relevant, its physical attributes. Existing evaluations cover quantitative scene geometry and qualitative relations from a given pose, leaving quantitative judgments grounded in the agent's configuration insufficiently examined. We introduce Embodied Situated Question Answering (ESQA), a benchmark of 170,251 questions in ScanNet scenes, with eleven tasks spanning situated perception, metric reasoning, and action-oriented geometric assessment. Each question specifies a numerical agent pose and, where needed, physical attributes, so that judgments depend on the agent's configuration as well as the scene. To support this reasoning, we address the separation between object-level visual features and the agent's pose, which is typically supplied as text for subsequent language-model reasoning. We propose SelfRel-a2o, which learns agent-object geometric representations through self-supervised consistency under joint scene-agent transformations and pose-conditioned reconstruction, then uses them for query-wise modulation of the corresponding visual features. On ESQA, our model improves pose-dependent measurement and action judgments, reaching relative-angle and relative-position threshold accuracies of 39.93% and 52.10%, 23.53 and 25.34 percentage points above the respective strongest competitors. SelfRel-a2o also consistently improves multiple object-level backbones on established situated question answering benchmarks and retains its benefits on robot-captured scenes without target-domain fine-tuning.

</details>

---

### [[20_Research/Papers/世界模型/CoWM-Forecast_A_Collaborative_Occupancy_World_Model_for_Dynamic_4D_Scene_Forecasting|CoWM-Forecast: A Collaborative Occupancy World Model for Dynamic 4D Scene Forecasting]]

![[assets/2612.29959_figure.png|800]]

- **arXiv**: [2612.29959](https://arxiv.org/abs/2612.29959)
- **PDF**: https://arxiv.org/pdf/2612.29959
- **详细分析**: [[20_Research/Papers/世界模型/CoWM-Forecast_A_Collaborative_Occupancy_World_Model_for_Dynamic_4D_Scene_Forecasting|CoWM-Forecast: A Collaborative Occupancy World Model for Dynamic 4D Scene Forecasting]]
- **作者**: Jingliang He, Xiongwei Zhao, Hanye Li, Jinwen Xie, Zihao Zhang, Baiyu Pan, Yiming Ma, Yanqun Tang, Xu Zhu
- **cs 子类**: cs.CV
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型
- **相关性评分**: 1.1（加权：大模型 0.1，世界模型 1）
- **关联关键词**: Agent, WorldModel, ComputerVision

#### 研究背景与动机

《CoWM-Forecast: A Collaborative Occupancy World Model for Dynamic 4D Scene Forecasting》归入 世界模型、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OccWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Occupancy world models (OWMs) forecast future 3D semantic occupancy grids over time by propagating latent states from an ego vehicle's observation history. However, ego-only forecasting is fundamentally observation-bounded: occluded or out-of-range scene elements cannot be reliably predicted even when they are visible to neighboring connected automated vehicles (CAVs). To address this gap, we propose CoWM-Forecast, a collaborative occupancy world model for communication-constrained 4D occupancy forecasting. CoTokenizer compresses dense semantic occupancy grids into discrete bird's-eye-view (BEV) token maps using a codebook shared across CAVs, enabling neighboring CAVs to transmit only compact token indices. CoFormer then performs collaborative latent forecasting through a Cross-Agent Context (CAC) Encoder and a Spatio-Temporal Propagation (STP) Decoder. The CAC Encoder aggregates pose-aligned current token representations from neighboring CAVs, while the STP Decoder leverages current and historical collaborative evidence to forecast future ego-centric occupancy states. Experiments on Co3SOP and CoHFF show that CoWM-Forecast consistently outperforms both single-vehicle world models and the multi-vehicle forecasting baseline given ground-truth future ego trajectories. Compared with the state-of-the-art occupancy forecasting baseline, CoWM-Forecast achieves relative improvements of 9.17% and 12.52% in semantic mean intersection over union (mIoU) averaged across the 1-, 2-, and 3-second forecasting horizons on Co3SOP and CoHFF, respectively. At the 3-second horizon, the corresponding relative improvements are 9.86% and 13.72%, respectively.

</details>

---

### [[20_Research/Papers/具身智能/GeoFirst_Learning_World-Consistent_Geometry_for_Robust_Robot_Manipulation|GeoFirst: Learning World-Consistent Geometry for Robust Robot Manipulation]]

![[assets/2612.29886_figure.png|800]]

- **arXiv**: [2612.29886](https://arxiv.org/abs/2612.29886)
- **PDF**: https://arxiv.org/pdf/2612.29886
- **详细分析**: [[20_Research/Papers/具身智能/GeoFirst_Learning_World-Consistent_Geometry_for_Robust_Robot_Manipulation|GeoFirst: Learning World-Consistent Geometry for Robust Robot Manipulation]]
- **作者**: Hongxiao Yu, Tianyi Yan, Zhenxin Zhu, Bing Wang, Guang Chen, Hangjun Ye, Lue Fan, Zhaoxiang Zhang
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.5（加权：具身智能 1.5，大模型 0.1，机器人 0.9）
- **关联关键词**: LLM, Robotics, EmbodiedAI

#### 研究背景与动机

《GeoFirst: Learning World-Consistent Geometry for Robust Robot Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AnyCamVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World-action models (WAMs) have shown promise for embodied intelligence, but their core value lies in the latent representations learned through prediction rather than explicit future imagination. Existing WAMs rely on RGB video prediction, which lacks 3D geometric structure, while depth-based approaches treat depth as an auxiliary task from limited viewpoints---yielding representations that lack cross-view consistency and degrade under observation perturbations. We present \textbf{GC-WAM} (Geometry Consistent World-Action Model), which replaces RGB video prediction with metric depth prediction as the primary future-state supervision signal, encouraging the video foundation model to learn geometry-grounded latent representations rather than appearance-centric ones. GC-WAM introduces per-view depth normalization to preserve geometric detail across camera views, cross-view world consistency via an InfoNCE-based loss for viewpoint-invariant representations, and a geometry-first curriculum that first learns geometry then jointly learns geometry and action. Experiments on LIBERO Plus show that GC-WAM achieves \textbf{79.7\%} average success rate (\textbf{+29.8 pp} over the RGB baseline) and \textbf{82.3\%} with embodied pre-training, and reaches \textbf{85.4\%} Clean2Clean on RobotTwin; controlled analyses show that frozen-feature geometry readouts track policy success and that the gains stem primarily from our objective design rather than pretraining initialization. \textbf{Different Views, Same World.

</details>

---

### [[20_Research/Papers/大模型/Auditing_VLM-Written_Novelty_Labels_Behind_an_Agent's_Tool-Reuse_Measurement|Auditing VLM-Written Novelty Labels Behind an Agent's Tool-Reuse Measurement]]

![[assets/2612.29692_figure.png|800]]

- **arXiv**: [2612.29692](https://arxiv.org/abs/2612.29692)
- **PDF**: https://arxiv.org/pdf/2612.29692
- **详细分析**: [[20_Research/Papers/大模型/Auditing_VLM-Written_Novelty_Labels_Behind_an_Agent's_Tool-Reuse_Measurement|Auditing VLM-Written Novelty Labels Behind an Agent's Tool-Reuse Measurement]]
- **作者**: Jingzi Guo, Ge Jin, Siyang Shao, Yiren Wang, Kefei Yan, Frank F. Yang, Ziyi Yang
- **cs 子类**: cs.CV, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.1（加权：大模型 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Auditing VLM-Written Novelty Labels Behind an Agent's Tool-Reuse Measurement》归入 大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Claims about generalisation rest on splitting a benchmark into familiar and novel items, and foundation models increasingly write such splits. A model-written split is itself evaluation data: it can be audited, and conclusions may depend on it. We study one case on ARC-AGI-3, a benchmark of simulated grid games without novelty annotations. A vision-language model (VLM) labels each level as familiar (S), reconfigured (V), or new (N) from rendered first frames and auxiliary game information. We freeze the labels for a pre-registered test of whether a multimodal agent reuses its self-written tools more on familiar levels, and audit them with five human annotators who had not seen the labels, a second VLM, and fixed-prompt reruns. The agent reuses about a quarter of its tools, but whether it prefers familiar levels remains inconclusive under every model label set (77% vs. 78% with the original labels). The audit shows that the comparison depends on the labeller: Cohen's $κ$ is 0.27 to 0.67 between the VLM and a human and 0.15 to 0.52 between two humans, and the sources disagree mostly on the middle category, which the comparison excludes, so the label source decides which 90 to 147 of 179 cases are compared. We distil three lessons and three open questions for evaluations that split visual benchmarks with model-written labels.

</details>

---

### [[20_Research/Papers/具身智能/Hyper-Dynamic_Robot_Manipulation|Hyper-Dynamic Robot Manipulation]]

![[assets/2612.29536_figure.png|800]]

- **arXiv**: [2612.29536](https://arxiv.org/abs/2612.29536)
- **PDF**: https://arxiv.org/pdf/2612.29536
- **详细分析**: [[20_Research/Papers/具身智能/Hyper-Dynamic_Robot_Manipulation|Hyper-Dynamic Robot Manipulation]]
- **作者**: Zhenyang Feng, Jimin Heo, Erik Sudderth, Unnat Jain
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 3.12（加权：具身智能 1.5，强化学习 0.36，世界模型 0.16，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Hyper-Dynamic Robot Manipulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DynamicVLA, ReflexVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humans learn reactive skills like catching a ball in two parts: they first learn how a thrown ball flies, then practice moving their own hands to meet it. Getting robots to succeed at these tasks requires a similar process. However, manipulation is usually trained as one visuo-motor skill, by imitating demonstrations teleoperated by human experts. In hyper-dynamic tasks, the object moves at several meters per second, and the robot has a fraction of a second to react. A human expert teleoperating the robot cannot keep up, and the demonstrations miss much of the skill. We instead decouple visuo-motor learning, as people do. Until contact, the object's motion does not depend on the robot, so the robot learns these scene dynamics by watching. The robot then learns its actor dynamics by practice, with reinforcement learning in a physics simulator. Without demonstrations teleoperated by a human expert, our ExoDyn policy catches 65% of balls thrown from 6 meters away, blocks 80% of lightsaber swings, and completes 94% of handovers from a walking person, achieving better-than-teleoperation quality success. Vision-language-action models fall far behind on all three skills, and baseline RL policies trained on hand-designed physical parameters catch less than half as many balls. Project webpage: https://exodyn-robot.github.io/

</details>

---
