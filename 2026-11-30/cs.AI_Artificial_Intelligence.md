# cs.AI | Artificial Intelligence | 2026-11-30

#arxiv #ComputerScience

**论文数**: 23

### [[20_Research/Papers/具身智能/Grounded_in_Imagination_Belief-Guided_Embodied_Task_Planning_in_Uncertain,_Dynamic_Environments|Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments]]

![[assets/2611.37955_figure.png|800]]

- **arXiv**: [2611.37955](https://arxiv.org/abs/2611.37955)
- **PDF**: https://arxiv.org/pdf/2611.37955
- **详细分析**: [[20_Research/Papers/具身智能/Grounded_in_Imagination_Belief-Guided_Embodied_Task_Planning_in_Uncertain,_Dynamic_Environments|Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments]]
- **作者**: Anqi Li, Yijia Weng, Yang You, Yining Hong, Leonidas Guibas
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.9（加权：具身智能 1.2，大模型 0.2，机器人 0.5）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CoBel-World, DUET-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot in a household faces heterogeneous uncertainty: unknown object locations, unstated arrangement preferences, and a housemate who might move things by unclear habits. Such settings require planning that is grounded in imagination: driven not only by the observed state, but also by beliefs about task-relevant unknowns. This leads to two challenges: identifying and representing the task-relevant unknowns among the unbounded possibilities of an open world and revising them from new observations. To address these challenges, we propose BeliefAct, an LLM-based planning framework that identifies and represents task-relevant beliefs as free-form questions with probability-weighted answers, a representation that generalizes beyond a fixed set. To facilitate belief updates, it pairs each hypothesis with a test action that would settle it and the outcome expected if it holds, and updates hypothesis weights by comparing these predictions against subsequent observations. To systematically test planning under heterogeneous uncertainty, we introduce DUET-Bench, a benchmark built on BEHAVIOR-1K with eight household task families, where the initial configuration, the goal interpretation, or an external process is uncertain. On DUET-Bench, BeliefAct achieves the highest overall success rate of 86.7%, the fewest rounds at 61.4 versus 65.3-71.7 for baselines, and the lowest interaction cost of 169.7 m. Under a tighter 60-round budget, it completes 75.0% of episodes versus 65.0-67.5% for all four baselines. Qualitative analysis finds that on dynamic tasks, round savings emerge after the robot first observes an external change, highlighting the role of evidence-driven belief revision. It also transfers to two-agent Communicative Watch-and-Help, maintaining 100% completion with the fewest steps and shortest travel distance.

</details>

---

### [[20_Research/Papers/具身智能/CogACT2_Pretraining_Simple_Vision-Language-Action_Models_for_Strong_and_Generalizable_Robotic_Manipulation|CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation]]

![[assets/2611.37948_figure.png|800]]

- **arXiv**: [2611.37948](https://arxiv.org/abs/2611.37948)
- **PDF**: https://arxiv.org/pdf/2611.37948
- **详细分析**: [[20_Research/Papers/具身智能/CogACT2_Pretraining_Simple_Vision-Language-Action_Models_for_Strong_and_Generalizable_Robotic_Manipulation|CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation]]
- **作者**: Yaobo Liang, Lin Luo, Chengtang Yao, Zhenhua Liu, Xi Chen, Sicheng Xu, Xingyuming Liu, Qingwen Yang, Huizhi Liang, Lingyu Kong, Zili Lin, Huanshuo Dong...
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 4.6（加权：具身智能 3.3，大模型 0.2，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Since the emergence of vision-language-action (VLA) models, research in generalist robot manipulation has increasingly focused on more complex models, incorporating diverse priors and broader modeling frameworks. While they have delivered increasingly strong results, we investigate how far a simple, general-purpose VLA architecture can go through effective supervision and pretraining. We present CogACT2, a deliberately simple VLA model for generalist robot manipulation. Our model combines a vision-language model with an action transformer and contains only 2.4B total parameters. We curate heterogeneous robot demonstrations and unify their actions in camera space through robust calibration. To extend supervision, we introduce ImageAct, which uses scene geometry to convert still images into robot motion targets. Despite its simplicity and compact size, our model outperforms a broad range of state-of-the-art models on diverse simulation benchmarks and achieves strong performance across three real robots on bimanual manipulation and dexterous hand tasks. Comprehensive analysis demonstrates the effectiveness of ImageAct and identifies key training and inference choices that contribute to strong VLA performance. These results demonstrate that simple VLA architectures can achieve strong generalist manipulation capabilities through scalable supervision and effective pretraining.

</details>

---

### [[20_Research/Papers/大模型/COMPASS_Bridging_Agentic_Reasoning_and_Dexterous_Policies_via_Compiled_Task_Fields|COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields]]

![[assets/2611.37941_figure.png|800]]

- **arXiv**: [2611.37941](https://arxiv.org/abs/2611.37941)
- **PDF**: https://arxiv.org/pdf/2611.37941
- **详细分析**: [[20_Research/Papers/大模型/COMPASS_Bridging_Agentic_Reasoning_and_Dexterous_Policies_via_Compiled_Task_Fields|COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields]]
- **作者**: Xiaoshen Han, Jiahang Cao, Xinghang Li, Tao Kong, Hang Lai, Weinan Zhang
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.5（加权：具身智能 1.5，大模型 0.5，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：SkipVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Everyday manipulation requires both reasoning and dexterity. A robot must interpret vague instructions, distinguish targets from similar distractors, keep track of progress, and plan spatial arrangements, while also performing precise, coordinated actions. Vision-language model (VLM) agents handle the reasoning well, but they are too slow and coarse for real-time control, whereas visuomotor policies show the opposite strengths. We present COMPASS (COMpiled Potentials for Action Selection and Steering), which bridges agentic reasoning and dexterous control through compiled task fields. Before execution, the agent reasons about the instruction and the scene, compiling its decisions into a stateful potential field over the policy's action space. At run time, the field evaluates each action chunk proposed by a frozen visuomotor policy. It keeps chunks that make progress, corrects those that deviate from the agent's decisions, and leaves the policy in full control near each target. With no agent queries in the control loop, execution remains smooth while preserving the policy's reactivity and robustness during contact-rich manipulation. On four real-world bimanual tasks, COMPASS improves the average success rate from 6.7% to 76.7%. Further experiments highlight the complementary roles of agent reasoning and policy motor skills. Project page: https://compass-field.github.io

</details>

---

### [[20_Research/Papers/具身智能/Parvulus_A_10M-Scale_World_Action_Model_for_Robot_Manipulation|Parvulus: A 10M-Scale World Action Model for Robot Manipulation]]

![[assets/2611.37870_first_page.png|800]]

- **arXiv**: [2611.37870](https://arxiv.org/abs/2611.37870)
- **PDF**: https://arxiv.org/pdf/2611.37870
- **详细分析**: [[20_Research/Papers/具身智能/Parvulus_A_10M-Scale_World_Action_Model_for_Robot_Manipulation|Parvulus: A 10M-Scale World Action Model for Robot Manipulation]]
- **作者**: Abdullah Ali Sivas, Peter Cho-Ho Lam, Zirui Zhou, Yong Zhang
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Parvulus: A 10M-Scale World Action Model for Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MicroVLA, TurboVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-based robot manipulation increasingly relies on multi-billion parameter models. However, standard imitation learning uses capacity inefficiently. In this work, we show that latent physical grounding improves policy representations. Auxiliary generative decoders ground representations in spatial geometry and dynamics during training. These decoders detach entirely at inference. Trained from scratch on the LIBERO corpus, our 9.9M parameter policy, Parvulus, achieves a 90-92\% success rate. It operates at $&gt;100\,\text{Hz}$ with $&lt;10\,\text{ms}$ latency. By matching models over $100\times$ larger, Parvulus advances the Pareto frontier of parameter efficiency among language-conditioned policies.

</details>

---

### [[20_Research/Papers/具身智能/ALV_Advancing_Whole-Body_Intelligence_in_Reverse,_from_Action_to_Language_to_Vision|ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision]]

![[assets/2611.37854_figure.png|800]]

- **arXiv**: [2611.37854](https://arxiv.org/abs/2611.37854)
- **PDF**: https://arxiv.org/pdf/2611.37854
- **详细分析**: [[20_Research/Papers/具身智能/ALV_Advancing_Whole-Body_Intelligence_in_Reverse,_from_Action_to_Language_to_Vision|ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision]]
- **作者**: Cao Zhuo, Zhang Yingsheng, Qi Zekun, Chen Xuchuan, Li Zekai, Liu Dairu, Yu Ruixi, Niu Luyang, Wang He, Yi Li
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.2（加权：具身智能 1.5，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；实时应用对效率提出要求；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ControlNet, SwitchBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action and world-action models have advanced robotic manipulation by learning from large-scale demonstrations. Yet extending this recipe to humanoids is challenging: whole-body demonstrations are scarce, and imperfect motion can compromise balance. We argue that whole-body intelligence should instead be built from the body up, establishing reliable motor capabilities before introducing language and vision. We present ALV, a progressive framework that learns Action, Language, and Vision in this order. First, we construct an execution-grounded action space from tracker-verified motion. We then train a language-conditioned flow policy that generates and continually reconditions whole-body motion from instructions and proprioception, enabling interactive control as intent changes. Finally, we introduce visual conditioning and post-train the generative backbone on teleoperated demonstrations. Experiments show that ALV generates realistic motions with strong execution robustness across trackers, perturbations, and long horizons, while significantly improving online instruction switching. Furthermore, the learned motion prior enhances subsequent VLA training, achieving first-class performance among humanoid models. ALV offers a bottom-up path toward humanoid whole-body intelligence, where higher-level capabilities build upon reliable motion.

</details>

---

### [[20_Research/Papers/具身智能/Beyond_Decoupled_Control_Rethinking_Whole-Body_Navigation_for_Humanoid_Robots|Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots]]

![[assets/2611.37799_figure.png|800]]

- **arXiv**: [2611.37799](https://arxiv.org/abs/2611.37799)
- **PDF**: https://arxiv.org/pdf/2611.37799
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_Decoupled_Control_Rethinking_Whole-Body_Navigation_for_Humanoid_Robots|Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots]]
- **作者**: Haihong Hao, Hui Zhu, Tingda Zhuang, Wenwen Luo, Chen Liang, Lei Chen, Mingfei Han, Xiaojun Chang, Zhihui Li
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.7（加权：具身智能 2.4，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Realizing this potential requires rethinking the conventional separation between navigation and manipulation. In this work, we revisit whole-body humanoid navigation and present HumiAct, a unified framework that couples a high-level reasoning planner with a shared vision-language-action policy and whole-body controller for coordinated planning, locomotion, and manipulation. We establish a training and evaluation ecosystem spanning heterogeneous datasets and physics-based simulation with paired-route protocols. Paired runs on the same routes reveal a vision dependence dilemma. Camera feedback helps the humanoid stay on course, yet changing image appearance alone degrades performance due to reliance on scene-specific cues. We introduce latent action guidance to distill action-conditioned motion priors from cross-embodiment navigation and manipulation trajectories into the shared policy, reducing appearance sensitivity without inference overhead. Built on GR00T, HumiAct's single shared policy outperforms fine-tuned baselines and separately trained specialists on direct navigation, planner-guided navigation, manipulation, and tasks that combine navigation with physical interaction. We further validate the system on a real humanoid across navigation and interaction tasks. Together, HumiAct and its data-to-robot ecosystem advance humanoid navigation toward unified whole-body intelligence.

</details>

---

### [[20_Research/Papers/强化学习/Structuring_Robotic_Harnesses_Through_Adversarial_and_Collaborative_Play|Structuring Robotic Harnesses Through Adversarial and Collaborative Play]]

![[assets/2611.37676_figure.png|800]]

- **arXiv**: [2611.37676](https://arxiv.org/abs/2611.37676)
- **PDF**: https://arxiv.org/pdf/2611.37676
- **详细分析**: [[20_Research/Papers/强化学习/Structuring_Robotic_Harnesses_Through_Adversarial_and_Collaborative_Play|Structuring Robotic Harnesses Through Adversarial and Collaborative Play]]
- **作者**: Hanjun Yoo, Kelvin Li, Kian Hosseinkhani, Kaito Suzuki, Youngwoon Lee, Ke Li, Trevor Darrell, Roei Herzig
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.7（加权：具身智能 0.3，大模型 0.1，机器人 1.3）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Structuring Robotic Harnesses Through Adversarial and Collaborative Play》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic harnesses let foundation models solve physical tasks through generated code policies. However, these policies still struggle to remain robust to variations in objects and their locations, camera views, or backgrounds, and to generalize across tasks. In this paper, we argue that refining a code policy only on the given task and scenes leaves failures in new scenes or tasks undetected until deployment. Inspired by how coaches rally with players to expose weaknesses and teach new skills, we introduce RALLY, a harness-agnostic framework that structures policy refinement as a two-player game. Alice is an additional agent that reads the policy of an existing harness (Bob) and proposes environment variations or related tasks on which Bob refines it. We consider two settings. To improve policy robustness, Alice acts as an adversary and proposes task-preserving variations (e.g., camera views or object positions) meant to break the current policy. To help the policy generalize across tasks, Alice acts as a collaborator and proposes related tasks (e.g., manipulating a different object), and Bob extends the same policy to solve each new task. We refine all policies on LIBERO. With Alice as an adversary, RALLY raises zero-shot success for ASPIRE (+19.9%), RHO (+15.0%), and GaP (+13.7%) on LIBERO-Pro, LIBERO-Plus, and LIBERO-MAX. With Alice as a collaborator, policies refined on one task of a suite reach 62.8% average success on the suite's other tasks, compared with 11.7% without Alice. Notably, RALLY enables Sonnet 5.5 to outperform Fable 5.2 at a third of its cost, and our simulation-refined policies succeed in 92.5% of real-robot trials on new tasks.

</details>

---

### [[20_Research/Papers/强化学习/LaGarNet_Latent_World_Models_for_Quasi-Static_Pick-and-Place_Garment_Flattening|LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening]]

![[assets/2611.37632_figure.png|800]]

- **arXiv**: [2611.37632](https://arxiv.org/abs/2611.37632)
- **PDF**: https://arxiv.org/pdf/2611.37632
- **详细分析**: [[20_Research/Papers/强化学习/LaGarNet_Latent_World_Models_for_Quasi-Static_Pick-and-Place_Garment_Flattening|LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening]]
- **作者**: Halid A. Kadi, John Oyekan, Kasim Terzic
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.3，世界模型 1.2，机器人 0.5）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening》归入 世界模型、机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：LaGarNet, PlaNet, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Manipulating cloth is a grand challenge in robotics: its many degrees of freedom yield an enormous state-action space that makes learning-based control extremely difficult to train. We present a goal-conditioned recurrent state-space model (GC-RSSM) that learns the latent dynamics of pick-and-place garment manipulation. Unlike the velocity- and position-controlled settings in which latent world models are usually studied, high-level pick-and-place is quasi-static: consecutive observations are not temporally continuous, and each transition is a single large deformation. We first show that a latent world model nonetheless learns useful dynamics in this regime; our method LaGarNet matches the state-of-the-art performance of mesh-based continuous planning methods on the difficult task of garment flattening whilst using five times fewer parameters and inferring over an order of magnitude faster. Also trained on our coverage-alignment reward and on our generalisable data collection procedure, LaGarNet produces a single policy that flattens four garment types in both simulation and the real world

</details>

---

### [[20_Research/Papers/具身智能/FIDO_the_Robot_Dog_Learning_Dynamics_Models_via_In-the-Wild_Fetch|FIDO the Robot Dog: Learning Dynamics Models via In-the-Wild Fetch]]

![[assets/2611.37297_figure.png|800]]

- **arXiv**: [2611.37297](https://arxiv.org/abs/2611.37297)
- **PDF**: https://arxiv.org/pdf/2611.37297
- **详细分析**: [[20_Research/Papers/具身智能/FIDO_the_Robot_Dog_Learning_Dynamics_Models_via_In-the-Wild_Fetch|FIDO the Robot Dog: Learning Dynamics Models via In-the-Wild Fetch]]
- **作者**: Michelle Pan, Maximilian Du, Sriram Yenamandra, Ajay Sridhar, Mark Zolotas, Dorsa Sadigh, Jennifer Grannen
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型, 大模型
- **相关性评分**: 2.5（加权：具身智能 0.9，大模型 0.1，世界模型 0.2，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《FIDO the Robot Dog: Learning Dynamics Models via In-the-Wild Fetch》归入 机器人、具身智能、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning generalizable dynamics models requires diverse, grounded training data. Existing approaches trained on internet-sourced data are constrained by the availability of high-quality samples, while the diversity of real-world data collection efforts is limited by infrastructure and operator demands. In our work, we propose collecting dynamics data through natural, embodied robot interactions. We present Fetch Interaction for Dynamics Observation (FIDO), a robot quadruped that collects in-the-wild dynamics data by playing fetch. FIDO first observes a ball trajectory thrown by a user. Then, it retrieves the ball and returns it, creating a naturally engaging and repeatable interaction that yields grounded observations of object dynamics, including the arc of throws, the effect of gravity, and the variability of real-world conditions. We collect FIDO data across N=18 users in three in-the-wild environments. A projectile dynamics model trained on this data exhibits strong transfer to unseen domain-adjacent tasks. FIDO outperforms a pretrained VLM baseline by 29.1% on shuttlecock trajectory prediction in badminton and by 26.8% on ball trajectory prediction in baseball, with both results improving monotonically with the diversity of collected fetch data. Our learned dynamics model is also directly useful for robot planning: a robot plans through these learned dynamics to catch a balloon before it hits the ground, where the addition of FIDO data improves catching performance by 20.0%. These results suggest that in-the-wild interaction diversity is a key driver of learning generalizable physical dynamics. Additional visuals can be found at our website https://fido-robot.github.io/site

</details>

---

### [[20_Research/Papers/具身智能/Less_Fusion,_Same_Action_Revisiting_Redundant_Connectivity_in_Mixture-of-Transformer_based_Robot_Policy_Models|Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models]]

![[assets/2611.37247_figure.png|800]]

- **arXiv**: [2611.37247](https://arxiv.org/abs/2611.37247)
- **PDF**: https://arxiv.org/pdf/2611.37247
- **详细分析**: [[20_Research/Papers/具身智能/Less_Fusion,_Same_Action_Revisiting_Redundant_Connectivity_in_Mixture-of-Transformer_based_Robot_Policy_Models|Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models]]
- **作者**: Songyao Jin, Kun Zhou, Xinyue Wang, Lukun He, Jinglin Cao, Lingjun Mao, Wenpeng Xu, Fan Feng, Biwei Huang
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：InternVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Mixture-of-Transformers (MoT) robot policies typically maintain dense expert connectivity across network depth, yet it remains unclear how much of this connectivity is actually necessary for downstream adaptation. We conduct a systematic empirical study of expert connectivity redundancy by sparsifying pretrained MoT policies during fine-tuning across multiple architectures and robot manipulation benchmarks. We find that substantial portions of dense expert connectivity can be removed while largely preserving downstream performance, and that different sparse masks with matched budgets achieve similar results, suggesting that no particular subset of expert connections is uniquely indispensable. Motivated by this flexibility, we introduce a structured pruning pattern that concentrates cross-expert connectivity in the early layers of the network. Using early-half fusion as a representative configuration, this design maintains comparable task success while enabling practical deployment simplifications, including truncation of unused conditioning layers and reduction of historical KV-cache storage in autoregressive policies. Deployment measurements further show reductions in loaded parameters, GPU memory, and per-chunk latency. Together, our results suggest that dense expert connectivity in pretrained MoT robot policies is substantially redundant, and that structured pruning provides a simple path toward more efficient deployment without training a new model from scratch.

</details>

---

### [[20_Research/Papers/具身智能/EmbodiedMonitor_Can_Embodied_Agents_Reliably_Assess_Their_Own_Performance|EmbodiedMonitor: Can Embodied Agents Reliably Assess Their Own Performance?]]

![[assets/2611.37053_figure.png|800]]

- **arXiv**: [2611.37053](https://arxiv.org/abs/2611.37053)
- **PDF**: https://arxiv.org/pdf/2611.37053
- **详细分析**: [[20_Research/Papers/具身智能/EmbodiedMonitor_Can_Embodied_Agents_Reliably_Assess_Their_Own_Performance|EmbodiedMonitor: Can Embodied Agents Reliably Assess Their Own Performance?]]
- **作者**: Xueyuan Yang, Yuxi Wang, Ruizhe Chen, Zhenliang Zhang, Yujia Peng
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.5（加权：具身智能 1.5，大模型 0.5，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《EmbodiedMonitor: Can Embodied Agents Reliably Assess Their Own Performance?》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ALFWorld, TextWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Appropriate trust in human-robot collaboration depends on embodied agents' ability to assess their own performance accurately and communicate uncertainty reliably. The dynamic nature of embodied tasks and the uncertainty of execution outcomes require self-assessment throughout the entire execution process: agents must continually judge current progress, recognize the effects of individual actions, and update their expectations of the final outcome accordingly. We introduce EmbodiedMonitor, a benchmark for self-monitoring before, during, and after task execution. The benchmark spans 39 high-fidelity indoor scenes, 152 object categories, and 41,321 task instances across four levels, incorporating controlled perturbations such as action failures and state disruptions. Along the same execution trajectory, the benchmark precisely aligns four core types of self-assessment across the pre-execution, online, and post-execution stages (current-progress judgments, process-change judgments, final-outcome forecasts, and post-execution retrospective assessments) with the underlying environmental ground truth, jointly evaluating judgment accuracy and confidence calibration. Closed-loop evaluation of eight widely used multimodal models reveals that, while current frontier models exhibit some self-assessment capabilities, progress overestimation, overconfidence, false progress reports, and missed regressions remain widespread. These findings indicate that current models cannot yet support reliable trust calibration in human-robot collaboration. EmbodiedMonitor provides a standardized benchmark and empirical evidence for systematically diagnosing the reliability limits of embodied self-assessment and advancing reliable self-monitoring methods.

</details>

---

### [[20_Research/Papers/具身智能/Predicting_Body-Part_Engagement_for_Humanoid_Loco-Manipulation|Predicting Body-Part Engagement for Humanoid Loco-Manipulation]]

![[assets/2611.37025_figure.png|800]]

- **arXiv**: [2611.37025](https://arxiv.org/abs/2611.37025)
- **PDF**: https://arxiv.org/pdf/2611.37025
- **详细分析**: [[20_Research/Papers/具身智能/Predicting_Body-Part_Engagement_for_Humanoid_Loco-Manipulation|Predicting Body-Part Engagement for Humanoid Loco-Manipulation]]
- **作者**: Xinzhe Chen, Liangming Zhao, Xinyi Jiang, Shaozheng Zheng, Xue Ren, Qiongjie Cui, Zeyang Liu, Xingyu Chen, Xuguang Lan
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，机器人 1.3）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Predicting Body-Part Engagement for Humanoid Loco-Manipulation》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, Real-World, WholeBodyVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid loco-manipulation requires the torso, arms, wrists, hands and base to coordinate their motions throughout a task, with each part serving a distinct role and following its own timing. The prevailing approaches use vision-language-action models (VLAs) or world action models (WAMs) to generate high-dimensional whole-body actions directly from their intermediate representations. However, this paradigm leaves the action head to implicitly infer when and how strongly each body part should engage, which can limit how well VLAs and WAMs learn loco-manipulation. We propose IMPEL to explicitly predict body-part engagement over the action horizon before generating whole-body actions. Body-part engagement describes each part's target-directed participation and the hands' contact state. For training, we recover it from teleoperation demonstrations without annotation or external models by anchoring part targets to later events. An engagement forecaster predicts it from vision-language features and proprioception, and its latent representation conditions the action head as a prior. We validate IMPEL across eight simulated loco-manipulation tasks against GR00T N1.7, $Ψ_0$, $π_{0.5}$ and DreamZero, and eight real-world Unitree G1 tasks spanning loco-manipulation and standing manipulation. IMPEL reaches 74.3% average success in simulation, 5.0 points above the strongest baseline $Ψ_0$, and 69.4% on the real robot, 14.4 points above the best of the evaluated baselines. Our project page is available at https://impel-humanoid.github.io/.

</details>

---

### [[20_Research/Papers/大模型/G-Skill_Graph-Grounded_Skill_Evolution_for_Agentic_Reinforcement_Learning|G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning]]

![[assets/2611.36935_first_page.png|800]]

- **arXiv**: [2611.36935](https://arxiv.org/abs/2611.36935)
- **PDF**: https://arxiv.org/pdf/2611.36935
- **详细分析**: [[20_Research/Papers/大模型/G-Skill_Graph-Grounded_Skill_Evolution_for_Agentic_Reinforcement_Learning|G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning]]
- **作者**: Jue Hou, Chengyi Yang, Renxu Bao, Zhishang Xiang, Junnan Zhu, Delai Qiu, Yining Wang, Shengping Liu, Jinsong Su
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.57（加权：大模型 0.45，强化学习 0.96，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning》归入 强化学习、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ALFWorld, SkillRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Equipping large language model agents with reusable skills improves exploration and generalization in agentic reinforcement learning. However, existing skill-learning methods typically distill trajectories into isolated skills via costly language-model generation and update the bank only by adding or removing whole skills, leaving cross-trajectory experience underutilized and local flaws hard to revise. We propose G-Skill, a graph-grounded skill evolution framework that represents accumulated experience as persistent task-specific state-transition graphs rather than standalone skills. Through Graph-Grounded Skill Construction, G-Skill exploits shared states across rollouts to derive dual-granularity Task Skills and Step Skills from graph structure without additional language-model generation. Through Skill Evolution, new rollouts expand each graph so task-level procedures and state-level action experience are continually refined in place and retrieved to guide subsequent policy learning, letting skills and the policy co-evolve. Experiments on ALFWorld and WebShop across two model families show that G-Skill outperforms existing skill-based baselines and improves diverse reinforcement learning methods, while ablations and analyses support its cross-trajectory path recombination and fine-grained local refinement. Code is available at https://github.com/XMUDeepLIT/G-Skill.

</details>

---

### [[20_Research/Papers/具身智能/SpatialToM_Modeling_Multi-Agent_Theory_of_Mind_for_Embodied_Spatial_Intelligence|SpatialToM: Modeling Multi-Agent Theory of Mind for Embodied Spatial Intelligence]]

![[assets/2611.36849_figure.png|800]]

- **arXiv**: [2611.36849](https://arxiv.org/abs/2611.36849)
- **PDF**: https://arxiv.org/pdf/2611.36849
- **详细分析**: [[20_Research/Papers/具身智能/SpatialToM_Modeling_Multi-Agent_Theory_of_Mind_for_Embodied_Spatial_Intelligence|SpatialToM: Modeling Multi-Agent Theory of Mind for Embodied Spatial Intelligence]]
- **作者**: Han Yin, Yining Hong, Jiageng Liu, Jieneng Chen, Ruohan Zhang, Manling Li, Li Fei-Fei, Jiajun Wu, Tianmin Shu, Leonidas Guibas, Yejin Choi
- **cs 子类**: cs.AI, cs.CL, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.45（加权：具身智能 1.5，大模型 0.65，机器人 0.3）
- **关联关键词**: Agent, EmbodiedAI

#### 研究背景与动机

《SpatialToM: Modeling Multi-Agent Theory of Mind for Embodied Spatial Intelligence》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ESI-Bench, MMToM-QA, ToMBench, VQA, VSI-Bench, ViewSpatial-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Spatial intelligence is not merely egocentric, but fundamentally intersubjective: it emerges where our perceived world and the unseen worlds of other agents seamlessly interlock. We introduce SpatialToM, a benchmark for embodied spatial theory of mind, where agents must reconstruct others' mental states from spatial perspectives, observation histories, and goal-directed actions. SpatialToM organizes 14 task types into three hierarchical tiers: (L0) Perception, reasoning about perspective and visibility; (L1) Cognition, attributing and integrating others' knowledge and beliefs; and (L2) Action, leveraging these inferences for guidance and multi-agent coordination. Built in VirtualHome, SpatialToM comprises 1,172 questions grounded in agents' distinct perceptual, cognitive and active experiences. Evaluation of state-of-the-art VLMs reveals that explicit memory and denser observations offer selective gains in spatial grounding and knowledge attribution, but remain vulnerable to perceptual errors and belief reconstruction failures. Oracle physical records improve accuracy from 61.1% to 87.1%, yet models still struggle with belief uncertainty, spatial-temporal reasoning, and collaborative actions. These findings expose a gap between perceiving the world and understanding the minds that inhabit it.

</details>

---

### [[20_Research/Papers/具身智能/SciGenesis_Building_Executable_Scientific_Worlds_for_Embodied_Intelligence|SciGenesis: Building Executable Scientific Worlds for Embodied Intelligence]]

![[assets/2611.36784_figure.png|800]]

- **arXiv**: [2611.36784](https://arxiv.org/abs/2611.36784)
- **PDF**: https://arxiv.org/pdf/2611.36784
- **详细分析**: [[20_Research/Papers/具身智能/SciGenesis_Building_Executable_Scientific_Worlds_for_Embodied_Intelligence|SciGenesis: Building Executable Scientific Worlds for Embodied Intelligence]]
- **作者**: Rui Li, Zixuan Hu, Fucheng Cai, Chenxi Li, Zhangrui Zhao, Minting Pan, Lei Bai, Weinan Zhang, Lingyu Duan, Wangmeng Zuo, Dongzhan Zhou
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.1（加权：具身智能 2.4，大模型 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《SciGenesis: Building Executable Scientific Worlds for Embodied Intelligence》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Infinigen-Sim, PartNet, Real-World, SciGenesis-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

AI scientists can already search the literature, propose hypotheses and design experiments, yet wet-lab execution still largely depends on human researchers. Embodied agents could take over these complex, repetitive operations, but training them directly on real instruments is risky, making simulation a practical alternative. Existing simulation assets, however, primarily target household settings and lack realistic instrument behavior. To address this critical gap, we present SciGenesis, a library of 500 high-quality scientific instrument assets across five disciplines: general laboratory work, chemistry, biology, medical laboratory science and physics. Each instrument is modeled part by part with live state-driven displays, and its physical and electronic mechanisms are composed following its manual. A shared scientific environment models processes, samples and containers, linking instrument operation to experimental outcomes. Based on these executable assets, we further introduce SciGenesis-Bench to evaluate multimodal LLMs, vision-language-action (VLA) and world-action models (WAM) across visual question answering, closed-loop operation and robot manipulation, in both simulation and real instruments. We find that while leading LLMs read displays and identify next steps well, they often fail to ground controls or blocking evidence and struggle to complete closed-loop procedures safely, whereas manipulation policies trained in SciGenesis transfer reliably to real benches. Code, assets and demos are available at https://rui-li023.github.io/scigenesis-site.

</details>

---

### [[20_Research/Papers/具身智能/ZETA_Towards_Real-time_AGI_in_the_Frontier_AAA_Game_with_Zeroth_Embodied_Task_Agent|ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent]]

![[assets/2611.36517_figure.png|800]]

- **arXiv**: [2611.36517](https://arxiv.org/abs/2611.36517)
- **PDF**: https://arxiv.org/pdf/2611.36517
- **详细分析**: [[20_Research/Papers/具身智能/ZETA_Towards_Real-time_AGI_in_the_Frontier_AAA_Game_with_Zeroth_Embodied_Task_Agent|ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent]]
- **作者**: Jiahao Lu, Shicheng Fang, Jiajun Chen, Chuanyuan Tan, Chunbiao Feng, JingJing Gong, Yining Zheng, Yuxin Wang, Xipeng Qiu
- **cs 子类**: cs.AI, cs.CL
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 世界模型
- **相关性评分**: 2.25（加权：具身智能 1.2，大模型 0.85，世界模型 0.2）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent》归入 具身智能、大模型、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Frontier AAA games provide a challenging testbed for artificial general intelligence (AGI), requiring agents to master diverse skills, interact with dynamic environments in real time, and pursue complex objectives over extended temporal horizons. While recent game agents have demonstrated promising capabilities in small-scale games and isolated segments of AAA titles, sustained gameplay remains challenging due to highly state-dependent action semantics and the tension between real-time responsiveness and long-horizon reasoning. To address these challenges, we introduce ZETA (Zeroth Embodied Task Agent), a generalist embodied agent powered by our trained vision-language model, MOSS-ZETA-preview. ZETA adopts a dual-system architecture that decouples fast, reactive control (System 1) from long-horizon reasoning and memory management (System 2), allowing the agent to respond to immediate environmental changes while maintaining persistent task awareness. Furthermore, we introduce a dual-path inference infrastructure that addresses KV cache inconsistency arising from history compression, enabling efficient inference over prolonged interactions. ZETA successfully completes 20 hours of main-story gameplay in Grand Theft Auto V (GTA V) and demonstrates promising cross-game generalization to Grand Theft Auto VI (GTA VI) in live-streamed gameplay. We release our dual-system agent framework and inference infrastructure, with the model weights to follow upon the official model release. As a bonus, we release gameplay trajectories collected by ZETA in GTA VI to facilitate future research on world models.

</details>

---

### [[20_Research/Papers/具身智能/EmbodiedExploreGym_Completing_Embodied_Tasks_through_Exploration,_Interaction,_and_Memory|EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory]]

![[assets/2611.36464_figure.png|800]]

- **arXiv**: [2611.36464](https://arxiv.org/abs/2611.36464)
- **PDF**: https://arxiv.org/pdf/2611.36464
- **详细分析**: [[20_Research/Papers/具身智能/EmbodiedExploreGym_Completing_Embodied_Tasks_through_Exploration,_Interaction,_and_Memory|EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory]]
- **作者**: Yiyan Ji, Ziteng Feng, Jiayi Tian, Qianqian Xie, wang jingbo, Jiaming Wang, Hang Zhang, Fei Wang, Yuting Xu, Tianlin Zhang, Xu Hu, Xiuxian Li...
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型
- **相关性评分**: 1.4（加权：具身智能 1.2，大模型 0.2）
- **关联关键词**: Multimodal, Agent, EmbodiedAI

#### 研究背景与动机

《EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory》归入 具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EmbodiedBench, EmbodiedEval, EmbodiedExploreBench, EmbodiedExploreGym, EmbodiedMemory-Bench, GOAT-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multimodal large language models (MLLMs) increasingly serve as embodied brains that plan tasks and invoke tools over extended interactions. Evaluating this role calls for diverse tasks that connect exploration, information acquisition, and subsequent decisions through a common execution interface. We introduce EmbodiedExploreGym, a configurable 3D interactive environment built on UnrealZoo for constructing and evaluating embodied tasks. The Gym provides first-person observations and a unified tool interface that handles spatial computation and path execution, so evaluation can focus on task planning. Within this environment, we construct EmbodiedExploreBench, comprising 307 validated tasks covering 12 task types in 11 indoor and outdoor scenes. Evaluation of 12 MLLMs on this benchmark measures sustained task execution, with the strongest model, Gemini-4-Argon, completing 67.43% of tasks. Long-term memory distinguishes model performance, and the rankings by subtask completion and overall task success reveal the importance of coordinating execution across task stages. These findings identify priorities for developing embodied agents powered by MLLMs that can reliably plan and complete these tasks.

</details>

---

### [[20_Research/Papers/具身智能/Looped-WAM_Efficient_Robotic_Manipulation_via_Looped_World_Action_Modeling|Looped-WAM: Efficient Robotic Manipulation via Looped World Action Modeling]]

![[assets/2611.36219_figure.png|800]]

- **arXiv**: [2611.36219](https://arxiv.org/abs/2611.36219)
- **PDF**: https://arxiv.org/pdf/2611.36219
- **详细分析**: [[20_Research/Papers/具身智能/Looped-WAM_Efficient_Robotic_Manipulation_via_Looped_World_Action_Modeling|Looped-WAM: Efficient Robotic Manipulation via Looped World Action Modeling]]
- **作者**: Jingpeng Yang, Yikun Wang, Panjun Liu, Xinyao Zhuang, Weiye Xu, Jiajun Deng, Wengang Zhou, Houqiang Li
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics

#### 研究背景与动机

《Looped-WAM: Efficient Robotic Manipulation via Looped World Action Modeling》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World Action Models (WAMs) have attracted increasing attention for their ability to jointly model robot actions and their visual consequences. However, their substantial computational and memory demands hinder efficient deployment. Existing acceleration strategies primarily focus on step distillation, feature reuse, and token pruning, with less attention to the parameter efficiency of the underlying architecture. In this paper, we propose Looped-WAM, a parameter-efficient WAM built on a looped Transformer architecture that shares block parameters across recurrent iterations. Looped-WAM matches the performance of larger models with fewer parameters and a smaller memory footprint, while allowing test-time computation to be adjusted through recurrent depth. We further observe that recurrent refinement reduces the number of robot execution steps required for task completion. We introduce an adaptive computation mechanism that varies recurrent depth during inference to further reduce execution steps while maintaining task success rates. Extensive evaluations on the LIBERO-Plus and RoboTwin 2.0 simulation benchmarks, together with real-world manipulation experiments, demonstrate the effectiveness of Looped-WAM in balancing efficiency and manipulation performance. These results establish Looped-WAM as a new baseline for compact and compute-adaptive WAMs, providing a foundation for further exploration of recurrent architectures for robotic manipulation.

</details>

---

### [[20_Research/Papers/具身智能/Stage_by_Stage_Coordinating_Vision-Language-Action_Policy_and_Code-as-Policy_for_Long-Horizon_Manipulation|Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation]]

![[assets/2611.35981_figure.png|800]]

- **arXiv**: [2611.35981](https://arxiv.org/abs/2611.35981)
- **PDF**: https://arxiv.org/pdf/2611.35981
- **详细分析**: [[20_Research/Papers/具身智能/Stage_by_Stage_Coordinating_Vision-Language-Action_Policy_and_Code-as-Policy_for_Long-Horizon_Manipulation|Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation]]
- **作者**: Yuchen Sun, Haoyu Wang, Hang Zhang, Qihang Yan, Qi Jia, Guangtao Zhai
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.6（加权：具身智能 2.1，大模型 0.2，机器人 0.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：HarnessVLA, Hi-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Hierarchical embodied agents for long-horizon manipulation increasingly leverage vision-language models (VLMs) to coordinate pretrained vision-language-action (VLA) policies and Code-as-Policy programs. However, executor reassignment can be coupled with objective transitions, and execution context can become inconsistent across handoffs, limiting fine-grained collaboration within an unfinished objective. We introduce STAGE, an execution framework built on global-local coordination and selective context retention. The VLM planner specifies stages based on observed task progress, each defined by a fixed instruction and a completion criterion. It determines whether to continue the current stage, advance to a new stage, or initiate a recovery stage. Within each stage, the VLM planner coordinates interleaved VLA and code execution at a shared observation interval measured in action steps. STAGE preserves VLA context across executor handoffs within a stage and reinitializes it from the current observation at stage transitions. Experiments on RoboCasa365 and LIBERO-PRO demonstrate that STAGE combines the complementary strengths of VLA policies and code-as-policy programs, outperforming standalone executors and strong agentic baselines. STAGE also achieves performance competitive with recursive self-improvement methods without relying on prior target-task exploration or the resulting memory. Further analysis highlights its potential for coordinating execution across coupled goals.

</details>

---

### [[20_Research/Papers/大模型/Multimodal_Generative_Quantum_Circuit_Optimization_with_Verifier-Guided_Reinforcement_Learning|Multimodal Generative Quantum Circuit Optimization with Verifier-Guided Reinforcement Learning]]

![[assets/2611.35822_first_page.png|800]]

- **arXiv**: [2611.35822](https://arxiv.org/abs/2611.35822)
- **PDF**: https://arxiv.org/pdf/2611.35822
- **详细分析**: [[20_Research/Papers/大模型/Multimodal_Generative_Quantum_Circuit_Optimization_with_Verifier-Guided_Reinforcement_Learning|Multimodal Generative Quantum Circuit Optimization with Verifier-Guided Reinforcement Learning]]
- **作者**: Xiaodi Li, Linghui Chen, Tao Zhang
- **cs 子类**: cs.AI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.4（加权：大模型 0.4，强化学习 1）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Multimodal Generative Quantum Circuit Optimization with Verifier-Guided Reinforcement Learning》归入 强化学习、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MaxRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Quantum circuit optimization replaces a circuit with an equivalent one using fewer costly operations: two-qubit gates, which dominate error on noisy hardware, and non-Clifford $T$ gates, which dominate fault-tolerant overhead. We formulate this task as graph-conditioned sequence-to-sequence generation and introduce \method{} (Graph-Augmented Fusion Transformer for Quantum circuit optimization), a multimodal GNN-Transformer that jointly encodes a source circuit's gate-token sequence and simplified ZX diagram in a Transformer encoder and autoregressively generates an optimized circuit. The model is first pretrained by supervised learning on millions of verified triples of a random source circuit, its simplified ZX diagram, and a target circuit optimized by PyZX. It is then fine-tuned by reinforcement learning: a verifier checks whether each generated circuit is equivalent to the reference circuit, and a reward function scores its gate-count reduction relative to that reference. We compare Group Relative Policy Optimization (GRPO) with Maximum-Likelihood Reinforcement Learning (MaxRL), whose binary-reward objective we generalize to continuous non-negative rewards, and propose a Hybrid advantage estimator that combines the strengths of both. A size curriculum further extends training from short (20--100-gate) circuits up to 300 gates on 5--20 qubits. On held-out benchmarks, verifier-guided RL with curriculum training raises equivalence accuracy (pass@8) on 20--100-gate circuits from $67.7\%$ under supervised learning to $94.1\%$ while surpassing PyZX in two-qubit gate reduction and nearly matching its $T$-gate counts, and scales optimization to 300-gate circuits while generalizing to deeper unseen circuits.

</details>

---

### [[20_Research/Papers/强化学习/COACT_Learning_Human-Humanoid_Collaborative_Carrying_via_Contact-Guided_Motion_Tracking|COACT: Learning Human-Humanoid Collaborative Carrying via Contact-Guided Motion Tracking]]

![[assets/2611.35808_figure.png|800]]

- **arXiv**: [2611.35808](https://arxiv.org/abs/2611.35808)
- **PDF**: https://arxiv.org/pdf/2611.35808
- **详细分析**: [[20_Research/Papers/强化学习/COACT_Learning_Human-Humanoid_Collaborative_Carrying_via_Contact-Guided_Motion_Tracking|COACT: Learning Human-Humanoid Collaborative Carrying via Contact-Guided Motion Tracking]]
- **作者**: Yibo Xia, Rui Li, RongSheng Qu, Weixin Li, Yunhong Wang
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《COACT: Learning Human-Humanoid Collaborative Carrying via Contact-Guided Motion Tracking》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Human--humanoid collaborative carrying requires establishing contact for lifting, maintaining it during carrying, and releasing it after placing. Existing approaches either rely on model-based pipelines with hand-crafted subtasks and per-subtask contact constraints, or learn only lifting or carrying with pre-established robot--object contact. To enable lifting--carrying--placing behavior from an initially unheld object without hand-crafted subtasks, we propose COACT, a contact-guided motion tracking framework that learns a single policy from human--object--human demonstrations, with demonstrated contact as explicit guidance for both retargeting and policy learning. We first introduce COACT-Retarget, a contact-guided dynamic retargeting method that converts imperfect human demonstrations into dynamically feasible references with stable hand--object contact and minimal penetration. Building on these high-quality trajectories, we further propose COACT-Policy, a closed-loop collaborative policy learning procedure that couples COACT-Partner, a physical co-actuating partner, with a single humanoid policy through shared object dynamics. Contact labels guide partner assistance and humanoid contact behavior, enabling the policy to learn contact transitions, whole-body coordination, load sharing, and adaptation across multiple objects and motions. In simulation, the policy completes the full lifting--carrying--placing sequence on 83.86% of the training references and achieves 46.78% under large initial object-pose perturbations, outperforming policies trained on other retargeting references in both settings. On real hardware, the same policy achieves 76.67% success over 120 trials across 7 objects and 12 lifting--carrying--placing sequences.

</details>

---

### [[20_Research/Papers/具身智能/Boundary_Fragility_in_Chunked_Robot_Manipulation_and_Post-Training|Boundary Fragility in Chunked Robot Manipulation and Post-Training]]

![[assets/2611.35684_figure.png|800]]

- **arXiv**: [2611.35684](https://arxiv.org/abs/2611.35684)
- **PDF**: https://arxiv.org/pdf/2611.35684
- **详细分析**: [[20_Research/Papers/具身智能/Boundary_Fragility_in_Chunked_Robot_Manipulation_and_Post-Training|Boundary Fragility in Chunked Robot Manipulation and Post-Training]]
- **作者**: Qiancheng Zhou
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Boundary Fragility in Chunked Robot Manipulation and Post-Training》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, RIPT-VLA, RLinf-VLA, SimpleVLA-RL, SmolVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Foundation models for robot manipulation bridge slow inference and fast control by executing a chunk of future actions open-loop per query, yet frequently fail during fine contact, unseen resistance, and retries. Existing remedies assume open-loop errors accumulate uniformly over time, globally shortening horizons or averaging overlapping predictions. We show that this boundary fragility arises not from uniform drift across smooth motion regimes, which remain locally contractive, but specifically across physical contact boundaries and decision branching boundaries, where targeted interventions suffice without shortening smooth interiors. During execution, lag induces slip on curved rims while initial finger-pad compression masks unseen joint friction; bounding delayed gain before touch and probing post-compression displacement with closure withdrawal lifts asynchronous completion from 41.4% to 90.6% and cuts peak backstop force from 452.9 N to 183.6 N. Once contact exposes free versus jammed motion, cross-boundary regression collapses onto the majority route; truncating supervision on this feedback boundary with contact replanning raises flow-matching jam recovery from 35.0% to 88.3% while leaving non-branching tasks in LIBERO-SelfTest unchanged. Yet even when imitation preserves multiple routes, reinforcement post-training leaves retries repeating blocked motions by collapsing only the opening branch choice while keeping within-branch execution intact; running the pre-RL policy solely across the opening steps restores 7B VLA 3D approach coverage from 0.227 to 0.342 with full accuracy (0.675). Code and LIBERO-SelfTest are available at https://github.com/ershiyidian/libero-selftest and https://huggingface.co/datasets/esyd/libero-selftest.

</details>

---

### [[20_Research/Papers/强化学习/Vehicle-Dynamics-Aware_Motion_Planning_for_Pothole-Hazard_Mitigation|Vehicle-Dynamics-Aware Motion Planning for Pothole-Hazard Mitigation]]

![[assets/2611.35065_figure.png|800]]

- **arXiv**: [2611.35065](https://arxiv.org/abs/2611.35065)
- **PDF**: https://arxiv.org/pdf/2611.35065
- **详细分析**: [[20_Research/Papers/强化学习/Vehicle-Dynamics-Aware_Motion_Planning_for_Pothole-Hazard_Mitigation|Vehicle-Dynamics-Aware Motion Planning for Pothole-Hazard Mitigation]]
- **作者**: Xiang Wang, Scott Piersall, Zihang Zou, Liqiang Wang, Rongjie Yu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 强化学习
- **相关性评分**: 1.6（加权：具身智能 0.3，强化学习 0.2，机器人 1.1）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Vehicle-Dynamics-Aware Motion Planning for Pothole-Hazard Mitigation》归入 机器人、具身智能、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Potholes, recognized as the second most frequent pre-crash event, compromise traffic safety, vehicle structural integrity, and ride comfort. Existing countermeasures, primarily active suspension control and longitudinal speed regulation, struggle to mitigate structural impacts without increasing multi-vehicle conflict risks, particularly rear-end collisions. Leveraging extended preview information on pothole geometry and location through vehicle-to-everything (V2X) communication, this study proposes a vehicle-dynamics-aware motion planning framework incorporating proactive intra-lane lateral maneuvering to extend conventional mitigation strategies. The framework integrates microscopic tire-pothole impact mechanics, vertical quarter-car dynamics, and car-following behaviors within a unified closed-loop simulation environment. Curriculum learning is incorporated into the Soft Actor-Critic (SAC) algorithm to progressively increase task complexity, mitigating training instability caused by abrupt and sparse physical impact penalties. Comprehensive simulations across diverse pothole geometries, preview distances, speed ranges, and car-following interactions validate the framework. For geometrically avoidable hazards, the trained policy executes proactive lateral bypassing, achieving 95.8% impact-load compliance while reducing pothole-passage travel time by approximately 50%. Under unavoidable conditions, adaptive speed regulation achieves 46.7% impact-load compliance while reducing rear-end collisions from 13.3% to 1.7% compared with braking-heavy baselines. These results demonstrate the potential of integrating low-level physical dynamic constraints into motion planning frameworks to enhance localized hazard mitigation.

</details>

---
