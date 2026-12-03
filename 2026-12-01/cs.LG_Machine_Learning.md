# cs.LG | Machine Learning | 2026-12-01

#arxiv #ComputerScience

**论文数**: 8

### [[20_Research/Papers/具身智能/Terrain-Grounded_Imagination_A_Recipe_for_Training_Perceptive_Legged_Locomotion_through_a_World_Model|Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model]]

![[assets/2611.41771_figure.png|800]]

- **arXiv**: [2611.41771](https://arxiv.org/abs/2611.41771)
- **PDF**: https://arxiv.org/pdf/2611.41771
- **详细分析**: [[20_Research/Papers/具身智能/Terrain-Grounded_Imagination_A_Recipe_for_Training_Perceptive_Legged_Locomotion_through_a_World_Model|Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model]]
- **作者**: Matthias Heyrman, Marco Hutter
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人, 强化学习
- **相关性评分**: 4.72（加权：具身智能 2.1，强化学习 0.56，世界模型 1.16，机器人 0.9）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model》归入 具身智能、世界模型、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to calculate state transitions at every time step. A world model is a learned, differentiable transition function that requires fewer simulator steps to learn, and model-based reinforcement learning uses it to reduce collection time. Typically, such a model would also have to predict the environment that the robot walks on and the resulting perceptive inputs for the policy. However, the terrain is generated before training and is therefore already known in simulation. We present terrain-grounded imagination (TGI), in which the world model only learns how the robot responds to a pre-generated terrain, and rewards, terminations, and robot perception are computed from differentiable queries of the terrain geometry. New terrain or perception changes the query rather than what the world model learns. Policies are trained on 3D terrains that require contact-rich locomotion for climbing, and we demonstrate using 3D perception to pass under overhangs. A world model that predicts the contact force on every body of the robot also makes rewards on contact forces available in imagination, and cutting the gradient at terrain edges reduces falls. Compared to training in simulation with proximal policy optimization (PPO), TGI policies match or exceed its success rate, with more falls for the humanoid. Training for the same number of iterations takes 6.1x less time for humanoid locomotion on 2.5D terrain and 4.9x less time for contact-rich quadruped locomotion, for which PPO uses default settings.

</details>

---

### [[20_Research/Papers/具身智能/Morphological_Symmetries_of_Deformable_Objects_Theory,_Taxonomy,_and_Applications_to_Robot_Manipulation|Morphological Symmetries of Deformable Objects: Theory, Taxonomy, and Applications to Robot Manipulation]]

![[assets/2611.41530_figure.png|800]]

- **arXiv**: [2611.41530](https://arxiv.org/abs/2611.41530)
- **PDF**: https://arxiv.org/pdf/2611.41530
- **详细分析**: [[20_Research/Papers/具身智能/Morphological_Symmetries_of_Deformable_Objects_Theory,_Taxonomy,_and_Applications_to_Robot_Manipulation|Morphological Symmetries of Deformable Objects: Theory, Taxonomy, and Applications to Robot Manipulation]]
- **作者**: Riccardo Morandi, Katharina Friedl, Loizos Hadjiloizou, Francesco Buso, Seungyeon Kim, Ulises Campodónico, Danica Kragic, Noémie Jaquier
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Morphological Symmetries of Deformable Objects: Theory, Taxonomy, and Applications to Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic manipulation of deformable objects increasingly relies on learned dynamics models and policies, whose data efficiency and generalization improve markedly by embedding known physical structure as inductive bias. This paper studies morphological symmetries as one such structure, inherent to many deformable objects yet largely ignored, that arises from dynamically-equivalent body parts such as the two ends of a rope, or the sleeves of a shirt. We formalize them as relabelings of material points combined with rotations and reflections in $\mathrm{O}(3)$, and derive the conditions under which the dynamics of continuous and discretized deformable objects are equivariant. We then establish that the morphological symmetry group exploitable in a manipulation problem is the intersection of the symmetry groups of all its constituents, i.e., shape, mass, material, environment, task, and discretization, and introduce a lattice-based taxonomy to identify it in practice. Our experiments show that simulators and learned dynamics models do not preserve these symmetries by default, and that policies exploiting them generalize to unseen symmetric scenes.

</details>

---

### [[20_Research/Papers/具身智能/Heed_Obedience_Reward_and_Written_Memory_for_Vision-Language-Action_Policies|Heed: Obedience Reward and Written Memory for Vision-Language-Action Policies]]

![[assets/2611.41246_first_page.png|800]]

- **arXiv**: [2611.41246](https://arxiv.org/abs/2611.41246)
- **PDF**: https://arxiv.org/pdf/2611.41246
- **详细分析**: [[20_Research/Papers/具身智能/Heed_Obedience_Reward_and_Written_Memory_for_Vision-Language-Action_Policies|Heed: Obedience Reward and Written Memory for Vision-Language-Action Policies]]
- **作者**: Mehmet Turan Yardımcı
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 大模型, 世界模型
- **相关性评分**: 3.12（加权：具身智能 1.8，大模型 0.3，强化学习 0.36，世界模型 0.16，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Heed: Obedience Reward and Written Memory for Vision-Language-Action Policies》归入 具身智能、机器人、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Machine Learning 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：RMR-VLA, RobotAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Some tasks cannot be solved from the current camera image: a robot that boils an egg has to know how long the egg has been in the water. A vision-language-action (VLA) policy has a vision-language model (VLM) and an action head that outputs the actions. The VLM can keep such history as text, and a written memory reaches the action head as text, like an instruction. It helps only if the head follows that text. We measure this on GR00T N1.7. An instruction that replaces the first one during an episode is mostly ignored. The policy completed the new task in 96 of 2160 episodes, and in 44 of these it finished the old task first. A second VLA policy, pi0.5, completed the new task in 18 of 2160. Our method, Heed, has two parts. One is an obedience reward for online reinforcement learning (RL). It pays for fulfilling the instruction currently in the policy's input, and the instruction is switched within one scene. The other is a memory of notes written by the VLM. GR00T N1.7 is released with a shortened VLM that keeps 16 of the 28 layers of its language model, and writing notes needs a complete one. With a public model of 28 layers in its place, four checkpoints solve 332 of 400 episodes, against 335 with the shortened one. With the best of five prompts, the notes give the state of the task correctly in 34 of 60 frames. Notes make the text input long. A 500-token note with no instruction lowers one released checkpoint from 82 to 33 of 100 episodes. A head fine-tuned with the complete VLM and without notes drops from 86 to 54 under the same note. Fine-tuned with notes of varying length, it solves 88 of 100. Our hypotheses: the obedience reward raises the share of switches the policy follows, and notes raise the success of an obedient head on memory tasks. The full paper's main evaluation uses the benchmark suites LocoManiLab and RobotAgentBench; LIBERO serves only for fast preliminary tests.

</details>

---

### [[20_Research/Papers/具身智能/Venture_Long-Term_Exploration_with_a_Novelty_Reward_for_Vision-Language-Action_Policies|Venture: Long-Term Exploration with a Novelty Reward for Vision-Language-Action Policies]]

![[assets/2611.41235_first_page.png|800]]

- **arXiv**: [2611.41235](https://arxiv.org/abs/2611.41235)
- **PDF**: https://arxiv.org/pdf/2611.41235
- **详细分析**: [[20_Research/Papers/具身智能/Venture_Long-Term_Exploration_with_a_Novelty_Reward_for_Vision-Language-Action_Policies|Venture: Long-Term Exploration with a Novelty Reward for Vision-Language-Action Policies]]
- **作者**: Mehmet Turan Yardımcı
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 2.82（加权：具身智能 1.8，强化学习 0.36，世界模型 0.16，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Venture: Long-Term Exploration with a Novelty Reward for Vision-Language-Action Policies》归入 具身智能、机器人、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：EvoVLA, RobotAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot may work in the same environment for years and will meet tasks that its pretraining never covered. Online reinforcement learning (RL) can teach such tasks from the robot's own experience. The usual way to explore injects noise into the sampling of the actions. This noise only varies what the policy already does and rarely finds a solution that needs many new steps. We add a second kind of exploration: a small novelty term in the reward. The policy, a vision-language-action (VLA) model, computes three signals about itself: the novelty of what it sees, its competence and the entropy of its sampled actions. The signals set the scale of the injected noise, and the novelty signal also forms the novelty term in the reward. We call the method Venture. The noise explores in the short term, the novelty reward in the long term, toward states the policy has not visited. We study this with GR00T N1.7 in simulation. Four released policies, each fine-tuned on one group of ten tasks, solve 74 to 95 of 100 episodes of their own group and 0 to 2 of 100 on each other group. For one of these policies, the network behind the novelty signal scores an episode of a task with zero success as more novel than an episode of a solved task with probability 0.82 to 0.84. For a second VLA policy, pi0.5, the probability is 0.95 to 0.97 within a pool of 90 further tasks. Chance is 0.5. Our main hypothesis is that the novelty reward raises success on tasks with zero success at the start. A first pair of RL runs on this pool, one training seed each, shows no gain on these tasks. On ten held-out tasks where the starting policy solves 74 of 100 episodes, the run with the reward solves 75 at the end of training and the run without it 66. The difference is within chance (p = 0.12). The full paper's main evaluation uses the benchmark suites LocoManiLab and RobotAgentBench; LIBERO serves only for fast preliminary tests.

</details>

---

### [[20_Research/Papers/强化学习/Myodyssey_A_Muscle-Driven_Motion_Generalist_Trained_through_a_Differentiable_Musculoskeletal_World_Model|Myodyssey: A Muscle-Driven Motion Generalist Trained through a Differentiable Musculoskeletal World Model]]

![[assets/2611.40448_figure.png|800]]

- **arXiv**: [2611.40448](https://arxiv.org/abs/2611.40448)
- **PDF**: https://arxiv.org/pdf/2611.40448
- **详细分析**: [[20_Research/Papers/强化学习/Myodyssey_A_Muscle-Driven_Motion_Generalist_Trained_through_a_Differentiable_Musculoskeletal_World_Model|Myodyssey: A Muscle-Driven Motion Generalist Trained through a Differentiable Musculoskeletal World Model]]
- **作者**: Yifei Yuan, Xianlian Zhou
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 具身智能, 机器人, 强化学习
- **相关性评分**: 2.22（加权：具身智能 0.6，强化学习 0.16，世界模型 0.96，机器人 0.5）
- **关联关键词**: RL, WorldModel

#### 研究背景与动机

《Myodyssey: A Muscle-Driven Motion Generalist Trained through a Differentiable Musculoskeletal World Model》归入 世界模型、具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalist motion-tracking policies trained on hundreds of hours of motion capture reproduce diverse human movements with humanoid robots and torque-driven characters. However, extending this capability to musculoskeletal models remains costly because of their more complex joint structures and muscle geometry, together with the need to control hundreds of redundant muscles. We present Myodyssey, a muscle-driven motion generalist for a 354-muscle full-body model, trained through a differentiable musculoskeletal world model. The world model computes muscle forces and joint torques analytically using a fitted surrogate of the muscle geometry and learns only the skeletal and contact dynamics from these torques, accelerating policy learning relative to an activation-input world model. The policy likewise observes its muscles through the joint torques, making its observation invariant to activation differences in the torque-null space that produce no net torque. Under the same effort penalty, this observation reduces excess muscle effort from 232 to 38%. Trained on 175 h of flat-ground motion, Myodyssey tracks 97.8% of the motions of 8 held-out subjects and all 108 test motions from KIT, an unseen dataset, under a 0.5 m tracking threshold. Further training on the full 182 h library with a local heightmap extends the policy to terrain, with 92 to 100% success on stairs, ramps, seats and box steps and 81% on KIT terrain, while retaining 98.2% flat-ground success. The flat-ground policy reaches about 90% validation success under the 0.5 m threshold after about 25 min, and both training stages run to early stopping in about 11 h on a single RTX PRO 6000 GPU. These results show that exploiting known muscle mechanics in both dynamics learning and policy observation enables efficient training of muscle-driven generalists with broad motion coverage and lower excess muscle effort.

</details>

---

### [[20_Research/Papers/具身智能/AIRoA_MoMa_A_Fleet-Scale_Platform_for_Mobile-Manipulation_Data_Collection,_Conversion,_and_VLA_Pre-Training|AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training]]

![[assets/2611.40310_figure.png|800]]

- **arXiv**: [2611.40310](https://arxiv.org/abs/2611.40310)
- **PDF**: https://arxiv.org/pdf/2611.40310
- **详细分析**: [[20_Research/Papers/具身智能/AIRoA_MoMa_A_Fleet-Scale_Platform_for_Mobile-Manipulation_Data_Collection,_Conversion,_and_VLA_Pre-Training|AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training]]
- **作者**: Ryosuke Takanami, Petr Khrapchenkov, Jumpei Arima, Takuya Okubo, Genki Sano, Akinobu Mizutani, Tomohiro Motoda, Kensuke Chiyoma, Masafumi Takahashi, Akihito Goto, Yueh-Hua Wu, Hakaru Tamukoh...
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.2（加权：具身智能 1.5，机器人 0.7）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training》归入 具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AgiBot-World, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot policies are often pre-trained on diverse real-world demonstrations and then fine-tuned for individual tasks. For mobile manipulation tasks such as shelf restocking, demonstrations must capture both base motion and object handling. Collecting such data across sites requires consistent procedures, yet a finished dataset reveals little about how demonstrations were recorded, checked, and selected for training. We present the AIRoA MoMa (Mobile Manipulation) platform, which we used to collect over 80,000 hours of teleoperation data with 56 Toyota Human Support Robots across eight sites. We record the order and outcome of each step so users can select individual steps while retaining their task context. We release rebake, which converts ROS recordings into LeRobot episodes, and AIRoA MoMa 5k, a dataset of 5,025 hours of successful steps. We continually pre-trained the $\pi_{0.5}$ vision-language-action model on 15,952 hours of internal data and release the checkpoint and training code. Fine-tuned policies succeeded in 60 of 70 real-robot trials (85.7%) across 14 steps from five tasks, each tested from its designated initial state.

</details>

---

### [[20_Research/Papers/具身智能/Parameter-Efficient_Multi-Task_Reinforcement_Learning_for_Vision-Language-Action_Models|Parameter-Efficient Multi-Task Reinforcement Learning for Vision-Language-Action Models]]

![[assets/2611.39685_figure.png|800]]

- **arXiv**: [2611.39685](https://arxiv.org/abs/2611.39685)
- **PDF**: https://arxiv.org/pdf/2611.39685
- **详细分析**: [[20_Research/Papers/具身智能/Parameter-Efficient_Multi-Task_Reinforcement_Learning_for_Vision-Language-Action_Models|Parameter-Efficient Multi-Task Reinforcement Learning for Vision-Language-Action Models]]
- **作者**: Xueyang Guo, Yihan Zhou, Jiayu Qu, Hongrui Zhu, Mingcong Li, Xu Yang, Jiale Chen, Yilin Mo
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 机器人, 世界模型, 大模型
- **相关性评分**: 3.32（加权：具身智能 1.8，大模型 0.1，强化学习 0.96，世界模型 0.16，机器人 0.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Parameter-Efficient Multi-Task Reinforcement Learning for Vision-Language-Action Models》归入 具身智能、强化学习、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Full-RL, LoRA-RL, MetaWorld, OpenVLA, PE-RL, Qwen-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) post-training improves vision-language-action (VLA) models from environment feedback, yet updating the entire multimodal model is costly. Freezing the backbone and training compact adapters reduces this overhead, but how adapter design governs VLA post-training remains poorly understood. We study parameter-efficient multi-task RL post-training for VLA models under matched experimental conditions. Apparent performance gaps across adapter parameterizations stem primarily from the per-update policy step size they induce rather than from adapter capacity: a fixed learning rate produces markedly different policy steps across structures, and this mapping drifts upward during training. Mechanistic analysis shows that sampling noise dominates single-step gradients, so parameterization mainly sets how a learning rate maps to a policy step, whereas across steps only a small shared signal accumulates, enabling a compact adapter aligned with the principal input directions of the pretrained weights to reach comparable success. Building on this diagnosis, we present PE-RL, which pairs online closed-loop step-size regulation toward a plateau target with zero-residual principal-direction initialization of a single low-rank adapter. Across distinct VLA architectures, RL algorithms, and multi-task manipulation benchmarks, PE-RL matches full-parameter RL while updating less than 0.5% of the parameters.

</details>

---

### [[20_Research/Papers/具身智能/Rewarding_Success_as_Risk_Auditing_an_Evaluator_Revision_in_an_Embodied_VLA_Safety_Leaderboard|Rewarding Success as Risk: Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard]]

![[assets/2611.39445_figure.png|800]]

- **arXiv**: [2611.39445](https://arxiv.org/abs/2611.39445)
- **PDF**: https://arxiv.org/pdf/2611.39445
- **详细分析**: [[20_Research/Papers/具身智能/Rewarding_Success_as_Risk_Auditing_an_Evaluator_Revision_in_an_Embodied_VLA_Safety_Leaderboard|Rewarding Success as Risk: Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard]]
- **作者**: Penghao Jiang
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.2（加权：具身智能 2.7，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Rewarding Success as Risk: Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard》归入 具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Meta-World, OpenVLA, SmolVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Safety leaderboards for vision-language-action (VLA) models rank policies by cumulative safety cost, treating the evaluator as fixed even though code changes across releases. We audit the VLA-Arena leaderboard and uncover a systematic defect in the Fall predicate of its released evaluator that makes safety cost rise with task success. Under a null policy that never moves the robot, the released evaluator judges 0.867 [95% CI 0.849, 0.883] of teapot object-trials and all 1,950 static-object trials as fallen across 5 of the 8 Fall-bearing cells (2 of 3 suites), while the current evaluator flags 0 of 5,720 object-trials. The cause is a mismatched reference pose: an overwritten reset-time yaw compared through a quaternion-order bug in the dynamic suite, or an asset spawn height set about 7 cm too high in the static suite. Because the released evaluator charges Fall only on task success, policies incur spurious risk penalties simply for succeeding. On identical DynamicObstacles L0 rollouts, the released and current evaluators reverse the cost order of $\pi_0$ and SmolVLA, replicated on fresh seeds (gap 2.44 [1.79, 3.08] versus -14.22 [-16.22, -12.28]). Removing the Fall term alone collapses the released-evaluator gap to -0.15 [-0.34, 0.05]. In a pre-registered out-of-sample DynamicObstacles L1 test, the null-policy charge per success predicts the released Fall cost of three policies from their success counts (observed/predicted 1.017-1.074, all 90% lower bounds above 0.8). Version fingerprints show 26 of 30 leaderboard entries are compatible with the released evaluator family, whose commits all contain this check, and the pip-installable release and 14 of 18 forks still ship it. We will release the audit kit, including version fingerprints, a null-policy predicate probe, and same-rollout version-swap re-scoring with per-episode data, and recommend evaluator version cards.

</details>

---
