# cs.RO | Robotics | 2026-12-07

#arxiv #ComputerScience

**论文数**: 31

### [[20_Research/Papers/机器人/Kinematically_Constrained_Marching_for_Optimal_Reeds-Shepp_Nonholonomic_Path_Planning_on_2-D_Cartesian_Grids|Kinematically Constrained Marching for Optimal Reeds-Shepp Nonholonomic Path Planning on 2-D Cartesian Grids]]

![[assets/2612.07939_figure.png|800]]

- **arXiv**: [2612.07939](https://arxiv.org/abs/2612.07939)
- **PDF**: https://arxiv.org/pdf/2612.07939
- **详细分析**: [[20_Research/Papers/机器人/Kinematically_Constrained_Marching_for_Optimal_Reeds-Shepp_Nonholonomic_Path_Planning_on_2-D_Cartesian_Grids|Kinematically Constrained Marching for Optimal Reeds-Shepp Nonholonomic Path Planning on 2-D Cartesian Grids]]
- **作者**: Ibrahim Ibrahim, Wilm Decré, Jan Swevers
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.2（加权：具身智能 0.3，机器人 0.9）
- **关联关键词**: Agent

#### 研究背景与动机

《Kinematically Constrained Marching for Optimal Reeds-Shepp Nonholonomic Path Planning on 2-D Cartesian Grids》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We present an effective solution for computing locally optimal Reeds-Shepp distances and paths for kinematically-constrained vehicles in environments represented as obstacle-rich 2D Cartesian occupancy grids, addressing the reliance of current methods on discretization and approximation techniques. Our solution leverages a visibility-based marching architecture with continuous analytical expressions for propagating the Reeds-Shepp distance function. We introduce a model to identify reachable and unreachable regions for Reeds-Shepp vehicles, accompanied by a comprehensive representation of the Reeds-Shepp distance function in both cases. Unlike existing approaches, our method computes locally optimal distances and smooth paths globally without discretizing vehicle orientations, motion primitives, or the PDE, and without gradient descent (GD) backtracking, ensuring both accuracy and computational efficiency. Extensive simulations in various environments demonstrate effective improvements over state-of-the-art methods, particularly in complex obstacle-rich scenarios. To facilitate adoption, we provide an open-source solver implemented in C++.

</details>

---

### [[20_Research/Papers/强化学习/Cléo_From_Robot-Use_To_Robot-Dev_Agents|Cléo: From Robot-Use To Robot-Dev Agents]]

![[assets/2612.07934_figure.jpg|800]]

- **arXiv**: [2612.07934](https://arxiv.org/abs/2612.07934)
- **PDF**: https://arxiv.org/pdf/2612.07934
- **详细分析**: [[20_Research/Papers/强化学习/Cléo_From_Robot-Use_To_Robot-Dev_Agents|Cléo: From Robot-Use To Robot-Dev Agents]]
- **作者**: Junyi Zhang, Wenli Xiao, Zihan Wang, Jiaxin Ge, Chuyao Fu, Haozhe Jiang, Ken Zheng, Shaofeng Yin, Xiuyu Li, Pieter Abbeel, Guanya Shi, Trevor Darrell...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.9（加权：具身智能 0.3，大模型 0.5，机器人 1.1）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《Cléo: From Robot-Use To Robot-Dev Agents》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CoRL, URL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots operating in the real world require high-frequency control to respond to their surroundings in real time. Yet existing robot-use agents rely on slow, deliberative System 2 reasoning, often at the expense of real-time responsiveness. We introduce robot-dev agents, which do full-stack robot development with zero task-specific human demos. The agent builds the environment, generates data in it, trains a policy, and autonomously iterates this process to develop a policy that deploys in the real world. The agent reasons during development, and the robot runs a fast policy in the real world. We build Cléo, a robot-dev agent whose policies are fast, agile, reactive, precise, and forceful across tasks from reactive control and precision manipulation to multi-arm coordination.

</details>

---

### [[20_Research/Papers/具身智能/TempoLAM_Stable_Event_Content_and_Adaptive_Temporal_Alignment_for_Long-Horizon_Manipulation|TempoLAM: Stable Event Content and Adaptive Temporal Alignment for Long-Horizon Manipulation]]

![[assets/2612.07906_figure.png|800]]

- **arXiv**: [2612.07906](https://arxiv.org/abs/2612.07906)
- **PDF**: https://arxiv.org/pdf/2612.07906
- **详细分析**: [[20_Research/Papers/具身智能/TempoLAM_Stable_Event_Content_and_Adaptive_Temporal_Alignment_for_Long-Horizon_Manipulation|TempoLAM: Stable Event Content and Adaptive Temporal Alignment for Long-Horizon Manipulation]]
- **作者**: Ziheng Xu, Huaidong Zhang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.6（加权：具身智能 0.9，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《TempoLAM: Stable Event Content and Adaptive Temporal Alignment for Long-Horizon Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；实时应用对效率提出要求；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MAP-VLA, MemoryVLA, OpenVLA, Real-World, UniVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-horizon robotic manipulation requires consistent event intent across action chunks and control that responds to changes in execution tempo. Semantic events and action chunks operate at different timescales: one event can span multiple chunks, while the response to recent commands varies with interaction state. We introduce TempoLAM, an event-guided manipulation framework that combines stable event content with adaptive temporal conditioning. A causal Event Content Encoder (ECE) uses current observations, the instruction, and past-event memory to encode and hold the active event. A learned boundary head determines when to update this code and its memory. An Adaptive Temporal Mapper (ATM) summarizes timestamped visual changes and past commands to form an event-conditioned description of recent motion. The persistent event code and updated tempo context guide a pretrained vision-language-action policy through lightweight additive residuals. Experiments on RoboCasa365 and RoboDojo show improved task performance, event-semantic accuracy, and robustness to changes in execution tempo, while real-robot experiments further demonstrate gains over the baseline.

</details>

---

### [[20_Research/Papers/机器人/Dynamic_Ergodic_Sampling_for_Reconstructing_Pollutant_Plumes_in_Unknown_Marine_Currents|Dynamic Ergodic Sampling for Reconstructing Pollutant Plumes in Unknown Marine Currents]]

![[assets/2612.07807_figure.png|800]]

- **arXiv**: [2612.07807](https://arxiv.org/abs/2612.07807)
- **PDF**: https://arxiv.org/pdf/2612.07807
- **详细分析**: [[20_Research/Papers/机器人/Dynamic_Ergodic_Sampling_for_Reconstructing_Pollutant_Plumes_in_Unknown_Marine_Currents|Dynamic Ergodic Sampling for Reconstructing Pollutant Plumes in Unknown Marine Currents]]
- **作者**: Farhad Ibrahimzade, James Zhu, Pinhas Ben-Tzvi
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 0.8（加权：具身智能 0.3，机器人 0.5）
- **关联关键词**: Robotics

#### 研究背景与动机

《Dynamic Ergodic Sampling for Reconstructing Pollutant Plumes in Unknown Marine Currents》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Monitoring pollution in large, dynamic aquatic environments, such as sewage spills in coastal waters, requires knowing where the pollutant will travel and how it will spread. This depends on the local currents that carry it, which are often unknown because ocean models are too coarse and fixed instruments are too sparse to resolve them. We present a method that allows an underwater robot to collect measurements in unknown currents to estimate the pollutant concentration now and 30 minutes ahead. The robot measures the local current velocity and the pollutant concentration at its position. Because releases occur at random times and entry points within a known source region, the robot must balance estimating the currents with mapping where new plumes may be. The robot maintains linear-Gaussian estimates of the currents and the release history, and values each potential measurement location by the expected decrease in the pollutant map's variance. A dynamic ergodic controller distributes the robot's measurements in proportion to that value. In 90 simulated missions, the error of the pollutant map was lower than with a boustrophedon path, and 20.6% lower than with a greedy planner that used the same value. Pooled over three types of current, the method, which has no weight to tune, matched a baseline that weights the currents against the pollutant by a hand-tuned schedule.

</details>

---

### [[20_Research/Papers/强化学习/MorphMPC_Morphology-Aware_Dexterity_Transfer_Across_Embodiments_via_Differentiable_Contact_Model_Predictive_Control|MorphMPC: Morphology-Aware Dexterity Transfer Across Embodiments via Differentiable Contact Model Predictive Control]]

![[assets/2612.07741_figure.png|800]]

- **arXiv**: [2612.07741](https://arxiv.org/abs/2612.07741)
- **PDF**: https://arxiv.org/pdf/2612.07741
- **详细分析**: [[20_Research/Papers/强化学习/MorphMPC_Morphology-Aware_Dexterity_Transfer_Across_Embodiments_via_Differentiable_Contact_Model_Predictive_Control|MorphMPC: Morphology-Aware Dexterity Transfer Across Embodiments via Differentiable Contact Model Predictive Control]]
- **作者**: Chenchang Li, Wanxin Jin, Haoyong Yu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《MorphMPC: Morphology-Aware Dexterity Transfer Across Embodiments via Differentiable Contact Model Predictive Control》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Transferring human manipulation demonstrations across robot embodiments offers a scalable alternative to collecting robot-specific demonstrations, but differences in contact geometry and actuation make such transfer challenging. We present MorphMPC, a morphology-aware framework that formulates adaptive contact assignment and differentiable contact model predictive control as a bilevel optimization problem. The outer level selects human-to-robot correspondences of contact sites based on closed-loop manipulation performance, while the inner level optimizes robot controls through differentiable contact dynamics. The same contact-implicit MPC formulation supports closed-loop execution on hardware without requiring a simulation-trained policy to be transferred or adapted. We evaluate MorphMPC on 12 simulated manipulation tasks across a four-finger dexterous hand, reduced-finger configurations, and a parallel-jaw gripper. The results show improved task success and tracking accuracy through adaptive contact assignment, particularly when fewer robot fingers are available. Average per-demonstration retargeting time yields an approximately 85x speedup over the RL-based pipeline. Physical experiments achieve 82.5% task success, compared with 47.5% for a fixed-correspondence sampling-based baseline. These results demonstrate the potential to scale human demonstration reuse across robot morphologies within a shared contact-aware control framework.

</details>

---

### [[20_Research/Papers/具身智能/AM-TEC_Action-Relevant_Multimodal_Token_Routing_via_Expert_Choice_in_Vision-Language-Action_Models|AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models]]

![[assets/2612.07450_figure.png|800]]

- **arXiv**: [2612.07450](https://arxiv.org/abs/2612.07450)
- **PDF**: https://arxiv.org/pdf/2612.07450
- **详细分析**: [[20_Research/Papers/具身智能/AM-TEC_Action-Relevant_Multimodal_Token_Routing_via_Expert_Choice_in_Vision-Language-Action_Models|AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models]]
- **作者**: Shichao Fan, Kun Wu, Zhuo Zhou, Wenxi Huang, Ensong Liu, Xinhua Wang, Chengshi Shi, Hongxi Yan, Yifei Li, Xiang Cheng, Zhengping Che, Qingjie Liu...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.7（加权：具身智能 2.4，大模型 0.4，机器人 0.9）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ForceVLA, HiMoE-VLA, HybridVLA, OpenVLA, Real-World, Tactile-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models provide general-purpose capabilities for robotic manipulation. However, adapting them to downstream sensory configurations does not always benefit from richer inputs: single-view observations can outperform multi-view fusion, while introducing modalities scarce or absent during pretraining, such as tactile sensing, can reduce performance. These results suggest that uniformly processing all sensory tokens may be suboptimal because their relevance to action generation varies across task stages. To address this issue, we propose \ourmethod (\textbf{A}ction-Relevant \textbf{M}ultimodal \textbf{T}oken Routing via \textbf{E}xpert \textbf{C}hoice), a mixture-of-experts framework in which an always-on Shared Expert processes the complete multimodal sequence and an \emph{Expert-Choice Token Router} selects a subset of tokens for additional expert processing. We further introduce \emph{Temporal Motion-Saliency Guidance}, which uses temporal motion information to guide ECTR toward motion-salient tokens. % experiments result Experiments on long-horizon and visuo-tactile simulation benchmarks, as well as real-world tasks with a humanoid robot, show that \ourmethod improves manipulation performance over baseline methods and makes more effective use of tactile sensing in contact-rich manipulation.

</details>

---

### [[20_Research/Papers/大模型/AgentHOI_A_Promptable_Agentic_Framework_for_Robust_Humanoid-Object_Interaction|AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction]]

![[assets/2612.07435_figure.png|800]]

- **arXiv**: [2612.07435](https://arxiv.org/abs/2612.07435)
- **PDF**: https://arxiv.org/pdf/2612.07435
- **详细分析**: [[20_Research/Papers/大模型/AgentHOI_A_Promptable_Agentic_Framework_for_Robust_Humanoid-Object_Interaction|AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction]]
- **作者**: Yufei Liu, Xieyuanli Chen, Zilong Zhang, Ang Li, Hainan Pan, Kaihong Huang, Zhiwen Zeng, Yan Xie, Huimin Lu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型, 强化学习
- **相关性评分**: 3.0（加权：具身智能 1.5，大模型 0.2，强化学习 0.2，机器人 1.1）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid robots for general-purpose applications must handle interactions beyond their predefined skills, but acquiring new skills should not require retraining the controller. We present AgentHOI, an agentic framework for humanoid loco-manipulation that integrates an interaction behavior foundation model (BFM) with an agent for skill acquisition and reuse. The BFM exploits forward-backward representations and unsupervised reinforcement learning to embed body and object states in a shared latent space. Its policy follows reward, goal, and motion prompts using only proprioception and object pose. For multi-stage tasks, the agent combines measured latent behaviors with newly generated reward prompts to build state-feedback programs. It improves these programs based on trial outcomes and adds them to a persistent skill library when they pass designed completion criteria. In simulation, AgentHOI outperforms four recent interaction controllers on box pickup, carrying, pushing and kicking. Across four tasks without predefined callable skills, AgentHOI achieves 79.0% held-out success, against 69.9% for staged reward programs. Real-world demonstrations on a humanoid further show shelf placement with acquired skills, long-horizon box transport, object-free dancing, adaptation to changing goals, and recovery from falls, failed grasps, and human interference. These results indicate that AgentHOI can support the acquisition and reuse of new skills without updating the underlying controller. Project page: https://agenthoi.github.io/

</details>

---

### [[20_Research/Papers/具身智能/Robotic_Texture_Recognition_via_Active_Sliding_with_a_Cilia-Inspired_Magnetic_Tactile_Sensor|Robotic Texture Recognition via Active Sliding with a Cilia-Inspired Magnetic Tactile Sensor]]

![[assets/2612.07406_figure.png|800]]

- **arXiv**: [2612.07406](https://arxiv.org/abs/2612.07406)
- **PDF**: https://arxiv.org/pdf/2612.07406
- **详细分析**: [[20_Research/Papers/具身智能/Robotic_Texture_Recognition_via_Active_Sliding_with_a_Cilia-Inspired_Magnetic_Tactile_Sensor|Robotic Texture Recognition via Active Sliding with a Cilia-Inspired Magnetic Tactile Sensor]]
- **作者**: Yu Sum Chen, Yanguang Chen, Chunyu Liu, Shuohan Chen, Ruihan Huang, Hao Ren, Yajing Shen
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《Robotic Texture Recognition via Active Sliding with a Cilia-Inspired Magnetic Tactile Sensor》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CERA-Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Advances in tactile sensing allow robots to estimate normal and shear forces at the fingertips and detect incipient slip during grasping. For fabric recognition, sensing both the fine relief of yarn crossings and loops and their spacing along a scan path remains challenging. We propose a cilia-inspired magnetic tactile sensor that probes fabric texture through active sliding. As the sidewall of a compliant cilium slides over the fabric, the cilium bends and displaces an embedded permanent magnet. A Hall sensor at the base records the resulting changes in the three-axis magnetic field. Our classifier, CERA-Net, uses a learned gate to combine local waveform features from causal temporal convolutions with context from a recurrent encoder. We collected 2,200 robotic scans from 25 fabric specimens, one per class. Using one magnetic field component, CERA-Net achieved 96.82% accuracy on 440 held-out full scans. In offline replay, an early-decision rule reduced mean observation time by 62.3%, from 14.71 to 5.55 s, with 93.86% overall accuracy. These results show that a single sliding cilium provides enough information to distinguish the tested fabrics before the end of most scans.

</details>

---

### [[20_Research/Papers/具身智能/Compositional_Embodied_World_Models_via_Implicit_Coupling|Compositional Embodied World Models via Implicit Coupling]]

![[assets/2612.07233_figure.png|800]]

- **arXiv**: [2612.07233](https://arxiv.org/abs/2612.07233)
- **PDF**: https://arxiv.org/pdf/2612.07233
- **详细分析**: [[20_Research/Papers/具身智能/Compositional_Embodied_World_Models_via_Implicit_Coupling|Compositional Embodied World Models via Implicit Coupling]]
- **作者**: Shaopeng Yi, Chunyan Wang, Wei Dong
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人
- **相关性评分**: 2.7（加权：具身智能 1.2，世界模型 1，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, WorldModel

#### 研究背景与动机

《Compositional Embodied World Models via Implicit Coupling》归入 具身智能、世界模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：PlaNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This paper proposes a compositional world modeling approach via differentiable implicit coupling. The proposed method consists of three parts: two world models trained independently, a six-dimensional spatial wrench interface designed, and a gradient-recomputation scheme to accelerate execution. First, an external payload response world model for the nominal robot model and a payload world model are trained in independent environments. Second, a six-dimensional spatial wrench interface is designed to connect the two world models via linearized implicit coupling with synchronized state updates. Third, a gradient-recomputation scheme is designed to accelerate execution by reconstructing the local derivative graph on demand. Finally, MuJoCo evaluations against baseline and comparative methods demonstrate zero-shot compositional stability.

</details>

---

### [[20_Research/Papers/具身智能/Beyond_Motion_Priors_Adversarial_Force_Priors_for_Generalizable_Humanoid_Parkour|Beyond Motion Priors: Adversarial Force Priors for Generalizable Humanoid Parkour]]

![[assets/2612.07133_figure.png|800]]

- **arXiv**: [2612.07133](https://arxiv.org/abs/2612.07133)
- **PDF**: https://arxiv.org/pdf/2612.07133
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_Motion_Priors_Adversarial_Force_Priors_for_Generalizable_Humanoid_Parkour|Beyond Motion Priors: Adversarial Force Priors for Generalizable Humanoid Parkour]]
- **作者**: Haizhou Wang, Yiting He, Chaoyue Xing, Cailan Ling, Yulong Fu, Daqi Liu, Yiding Ji, Chencheng Dong
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，机器人 1.3）
- **关联关键词**: Robotics, RL, Security

#### 研究背景与动机

《Beyond Motion Priors: Adversarial Force Priors for Generalizable Humanoid Parkour》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid parkour requires coordinated whole-body motion and precise physical interaction with obstacles. Existing motion-tracking approaches can reproduce complex parkour skills, but rely on paired motion-obstacle references whose limited coverage restricts adaptation to new obstacle conditions. Adversarial Motion Priors (AMP) avoid explicit reference tracking by regularizing policy behavior with a motion discriminator. However, because AMP primarily models kinematic motion without explicitly capturing robot-environment interaction, we find that motion priors alone provide insufficient guidance for reliable contact-rich parkour. To address this limitation, we propose Adversarial Force Priors (AFP), a force-aware learning framework that complements the kinematic motion prior with an interaction prior capturing full-body contact forces and the resulting body dynamics. Starting from a single retargeted parkour demonstration, we execute the motion in physics simulation to obtain contact forces and body accelerations. Two obstacle-conditioned discriminators then separately model kinematic motion and interaction dynamics, providing complementary adversarial rewards for policy learning. Combined with task rewards, these priors enable a single visuomotor policy to adapt its motion and interaction strategy to perceived obstacles without tracking the demonstration. At deployment, the policy requires only proprioception, depth observations, and velocity commands, without reference motions or force measurements. Simulation and real-world experiments demonstrate autonomous transitions between locomotion and parkour. The same policy achieves a 95% real-world success rate over 20 trials across four boundary conditions spanning obstacle heights of 70-130 cm and yaw angles up to +/-30 degrees.

</details>

---

### [[20_Research/Papers/具身智能/Same_Look,_Different_Physics_Active_Online_Physical_Identification_for_Precise_Manipulation|Same Look, Different Physics: Active Online Physical Identification for Precise Manipulation]]

![[assets/2612.07122_figure.png|800]]

- **arXiv**: [2612.07122](https://arxiv.org/abs/2612.07122)
- **PDF**: https://arxiv.org/pdf/2612.07122
- **详细分析**: [[20_Research/Papers/具身智能/Same_Look,_Different_Physics_Active_Online_Physical_Identification_for_Precise_Manipulation|Same Look, Different Physics: Active Online Physical Identification for Precise Manipulation]]
- **作者**: Weixing Chen, Yue Chen, Tianhao Cai, Tao Pu, Yang Liu, Liang Lin
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《Same Look, Different Physics: Active Online Physical Identification for Precise Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World, VIP-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Objects with identical appearances can exhibit different contact dynamics due to hidden mass distributions and friction, making precise manipulation difficult from static RGB observations alone. We propose Active-Probing System Identification (AP-SysID), a modular framework that uses a lightweight MLP with fewer than 60K parameters and separates physical identification from downstream action planning. Following an interact, identify, and plan principle, AP-SysID estimates friction and planar center of mass from interaction history, with dedicated probing providing additional motion responses. A lightweight estimator predicts physical parameters, which are projected onto a feasible assembly domain and exposed as an explicit state to downstream planners. Physical estimates are updated after interactions while network weights remain frozen during deployment. To evaluate this framework under controlled physical variations, we introduce VIP-Bench, a benchmark of Visually Identical objects with different Physics, comprising paired visible- and hidden-counterweight conditions. AP-SysID provides an explicit physical state interface for downstream planners, such as MPC and agentic systems. Experiments demonstrate IoU gains exceeding 10 percentage points with MPC and improved manipulation with agentic systems. With only 23 real-world interaction responses and simulation replay for adaptation, AP-SysID further improves real-robot manipulation across multiple downstream systems while keeping estimator weights frozen during deployment. Code is available at https://hcplab-sysu.github.io/AP-SysID.

</details>

---

### [[20_Research/Papers/具身智能/BennuFork_Scaling_Agent_Forks_at_Development_Time_for_LLM-Free_Robot_Policies|BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies]]

![[assets/2612.07080_figure.png|800]]

- **arXiv**: [2612.07080](https://arxiv.org/abs/2612.07080)
- **PDF**: https://arxiv.org/pdf/2612.07080
- **详细分析**: [[20_Research/Papers/具身智能/BennuFork_Scaling_Agent_Forks_at_Development_Time_for_LLM-Free_Robot_Policies|BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies]]
- **作者**: Zheng Sun, Ge Wang, Mingkai Jia, Ziyue Zhu, Rui Zhang, Qiang He, Zhiqi Xiao, Yi Zhong, Quanxing Pan, Ye Tian, Lin Shao
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.7（加权：具身智能 0.6，大模型 1，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The strongest entries on robot manipulation benchmarks spend their compute at inference, calling a large model at every step. We spend it at development time instead: coding agents write the robot controllers, and we scale per-task effort by forking parallel agent sessions. Under our protocol, Sprout-and-Graft, each task is owned by a long-running trunk session; when it stalls, fresh agents (sprouts) are forked from its frozen code with distinct briefs and told to treat the trunk's conclusions as testable hypotheses. Because simulator noise lets a lucky run masquerade as a better idea, a sprout is grafted back only if it clears a paired, interleaved gate pre-registered before the round begins. Over twelve rounds and about 17,000 simulator batches, 147 sprouts ran and 31 were grafted. The resulting frozen code forms BennuFork, a robot policy that makes no LLM or VLM calls at inference and reads only the official observation. In a self-test on the public seed-2 layouts under the official protocol across all 54 RoboDojo task variants, BennuFork reaches a score of 86.4 and a success rate of 81.0%, outperforming the best official entry (74.2 / 68.9%). The same loop transfers to a physical dual-arm robot: agents iterate in a simulator rebuilt from one demonstration of the real scene, and the frozen controllers execute directly on the real arms.

</details>

---

### [[20_Research/Papers/大模型/Parameterized-Action_Reinforcement_Learning_for_Supervisory_Control_of_a_Multimodal_Dynamic-Inversion_Autopilot|Parameterized-Action Reinforcement Learning for Supervisory Control of a Multimodal Dynamic-Inversion Autopilot]]

![[assets/2612.07020_figure.png|800]]

- **arXiv**: [2612.07020](https://arxiv.org/abs/2612.07020)
- **PDF**: https://arxiv.org/pdf/2612.07020
- **详细分析**: [[20_Research/Papers/大模型/Parameterized-Action_Reinforcement_Learning_for_Supervisory_Control_of_a_Multimodal_Dynamic-Inversion_Autopilot|Parameterized-Action Reinforcement Learning for Supervisory Control of a Multimodal Dynamic-Inversion Autopilot]]
- **作者**: İhsan Mert Muhacıroğlu, Atahan Cilan, Emrecan Şirin, Göktuğ İbrahim Taşdöşeyenler, Ümit Can Bekar
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.4（加权：大模型 0.4，强化学习 1）
- **关联关键词**: Multimodal, RL, Systems

#### 研究背景与动机

《Parameterized-Action Reinforcement Learning for Supervisory Control of a Multimodal Dynamic-Inversion Autopilot》归入 强化学习、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：PlaNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Maneuvering a fixed-wing aircraft through a multimodal autopilot requires decisions that combine a discrete maneuver mode with continuous set points, whereas reinforcement learning (RL) studies on aircraft typically use either a discrete maneuver library or continuous control-surface commands. This article formulates the supervisory control of such an autopilot as a parameterized-action Markov decision process. A learned supervisor selects a maneuver mode and its continuous inputs, and an autopilot built on nonlinear dynamic inversion executes them through the inner-loop control augmentation system of a high-fidelity six-degree-of-freedom jet trainer model. On this platform, seven tasks are defined: heading control, altitude control, and target tracking at five difficulty levels. Four parameterized-action RL algorithms from the literature are evaluated without modification or hyperparameter tuning: three model-free algorithms (the parameterized deep Q-network, hybrid proximal policy optimization, and hybrid action representation) and the model-based hybrid latent imagination (HyLI). A hand-designed expert supervisor serves as a reference. With less than a third of the interaction budget of the model-free algorithms, HyLI reaches the level of the expert supervisor in aggregate and exceeds its return on heading control, and all 35 of its training runs exceed a constant-mode hold policy. The learned supervisors use controllers that the expert supervisor leaves unused, including the direct inner-loop controller on the demanding tracking tasks, and rely on frequent controller switching; holding-time constraints during training are therefore the next step.

</details>

---

### [[20_Research/Papers/具身智能/EleNav_Sim-to-Real_Social_Navigation_in_Dynamic_Elevator_Scenes_with_a_Code_World_Model|EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model]]

![[assets/2612.07016_figure.png|800]]

- **arXiv**: [2612.07016](https://arxiv.org/abs/2612.07016)
- **PDF**: https://arxiv.org/pdf/2612.07016
- **详细分析**: [[20_Research/Papers/具身智能/EleNav_Sim-to-Real_Social_Navigation_in_Dynamic_Elevator_Scenes_with_a_Code_World_Model|EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model]]
- **作者**: Yitong Li, Zhen Luo, Luyang Mei, Jinchuan Zhang, Ziquan Lan, Wanyu Li, Xincheng Tang, Wenkang Hu, Lai Jiang, Zhengjie Shu, Ruigang Yang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人, 大模型
- **相关性评分**: 2.9（加权：具身智能 1.5，大模型 0.1，世界模型 0.8，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model》归入 具身智能、世界模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World, SocNavBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied agents are moving from the laboratory into the open human world, making courteous navigation among people a defining requirement for human-robot coexistence. Elevators, which robots must share with people to serve multi-floor buildings, pose this requirement at its most demanding: within a narrow doorway and a fleeting time window, a robot must resolve right-of-way conflicts with exiting, entering, and crossing pedestrians. We present EleNav, which learns such courtesy entirely in simulation and transfers it zero-shot to a real robot. A code world model generates the worlds in which an interaction-aware action-chunk policy learns to reason jointly about pedestrians, doors, and scene geometry from camera and LiDAR, and at deployment predicts pedestrian motion to correct unsafe actions before execution. Across 480 simulated test worlds, EleNav achieves a 94.6 +/- 1.0% success rate and a 94.7 +/- 0.8% social compliance rate, outperforming ACT, Diffusion Policy, and Flow Matching; in 480 real-trajectory replays, its success rate is 91.7% versus 77.1-85.4%. On a wheeled-legged Unitree A2-W among people in a real elevator lobby, it succeeds in 56 of 60 trials (93.3%).

</details>

---

### [[20_Research/Papers/具身智能/Annealed_Particle_Consensus_for_Multimodal_Motion_Planning|Annealed Particle Consensus for Multimodal Motion Planning]]

![[assets/2612.07001_first_page.png|800]]

- **arXiv**: [2612.07001](https://arxiv.org/abs/2612.07001)
- **PDF**: https://arxiv.org/pdf/2612.07001
- **详细分析**: [[20_Research/Papers/具身智能/Annealed_Particle_Consensus_for_Multimodal_Motion_Planning|Annealed Particle Consensus for Multimodal Motion Planning]]
- **作者**: Mizuho Aoki, Taku Okawara, Aoki Takanose, Kenji Koide, Shuji Oishi, Masashi Yokozuka
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.4（加权：具身智能 0.9，大模型 0.4，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Annealed Particle Consensus for Multimodal Motion Planning》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Sampling-based model predictive control (MPC) requires efficient exploration of high-dimensional control-sequence spaces under a limited sampling budget. A key challenge is to refine multiple promising solution candidates while preserving sufficient diversity among them. We propose Annealed Particle Consensus (APC), a unified framework that promotes consensus within promising solution regions while preserving diversity across them. By varying its parameters, APC continuously interpolates between single-mode exploitation and multimodal exploration. We evaluate APC on navigation tasks with unicycle and omnidirectional vehicle models, as well as on quadruped locomotion. Despite substantial differences in the degree of multimodality required across these tasks, APC can be adapted to each task through black-box parameter tuning within the same framework. APC outperforms existing methods across most benchmark settings and performs consistently well across all evaluated tasks. Finally, real-world experiments with dynamic obstacles demonstrate the practical applicability of APC. Project page: https://smrg-aist.github.io/proj_mz_apc/

</details>

---

### [[20_Research/Papers/大模型/AutoStageRL_From_Human_Video_to_Long-Horizon_Loco-Manipulation_Across_Embodiments|AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments]]

![[assets/2612.06980_figure.png|800]]

- **arXiv**: [2612.06980](https://arxiv.org/abs/2612.06980)
- **PDF**: https://arxiv.org/pdf/2612.06980
- **详细分析**: [[20_Research/Papers/大模型/AutoStageRL_From_Human_Video_to_Long-Horizon_Loco-Manipulation_Across_Embodiments|AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments]]
- **作者**: Andrew Ting Yan Li, Zhelin Yang, Quentin Rouxel, Fei Chen
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型, 强化学习
- **相关性评分**: 2.3（加权：具身智能 0.9，大模型 0.3，强化学习 0.2，机器人 0.9）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AutoStageRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Training a reinforcement learning (RL) policy for loco-manipulation requires an expert to shape a reward, a slow process even for a single skill. Long-horizon tasks are even harder: the expert must either write a complicated reward or divide the task into sub-tasks, write a reward for each, and keep each new reward from undoing the skills learned before it, and must redo all of it for every new robot. We present AutoStageRL, which turns one human video and a robot description into a trained policy for any type of embodiment. A vision-language model (VLM) decomposes a long-horizon task into stages (sub-tasks), reads the task's intent from the human video, and writes a reward for each stage, and one policy learns the stages in sequence on top of the robot's pretrained whole-body controller. Because 95% of the VLM's first-attempt sub-task rewards give no learning signal, two mechanisms make the generated rewards usable: reward checks reject untrainable rewards before any training, and a skill-continuity constraint keeps skills acquired in earlier stages rewarded in later stages. We show it on three types of embodiment, a quadruped manipulator (B1Z1), a humanoid (G1), and a wheeled manipulator (CURI), with one human video per task shared by all three. AutoStageRL reaches a 68.1-98.6% success rate on pick-and-lift, drawer opening, and carry-and-place, whereas Eureka-style baselines and an expert-designed reward never complete a task. With AutoStageRL, different embodiments can be taught a new task using only a human video, task observations, and a robot description.

</details>

---

### [[20_Research/Papers/强化学习/SHARP_Surgical_Hybrid_Asymmetric_Residual_Policy_with_Visuomotor_Reinforcement_Learning|SHARP: Surgical Hybrid Asymmetric Residual Policy with Visuomotor Reinforcement Learning]]

![[assets/2612.06973_figure.png|800]]

- **arXiv**: [2612.06973](https://arxiv.org/abs/2612.06973)
- **PDF**: https://arxiv.org/pdf/2612.06973
- **详细分析**: [[20_Research/Papers/强化学习/SHARP_Surgical_Hybrid_Asymmetric_Residual_Policy_with_Visuomotor_Reinforcement_Learning|SHARP: Surgical Hybrid Asymmetric Residual Policy with Visuomotor Reinforcement Learning]]
- **作者**: Jin Wu, Jianshu Hu, Chonlam Ho, Lei Song, Qingbiao Li, Qi Dou, Yutong Ban
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 机器人, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.3，强化学习 1，机器人 0.5）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《SHARP: Surgical Hybrid Asymmetric Residual Policy with Visuomotor Reinforcement Learning》归入 强化学习、机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：AMBF-RL, DSRL, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Surgical manipulation requires precise control under partial observations and limited demonstrations. Imitation learning suffers from compounding errors, while reinforcement learning requires extensive exploration. We introduce Surgical Hybrid Asymmetric Residual Policy (SHARP), which augments a frozen imitation policy with learned closed-loop corrections. SHARP combines an asymmetric actor-critic architecture using privileged simulation information, demonstration-guided residual learning, and scheduled exploration. Across image-based surgical tasks in SurRoL, SHARP improves over non-residual policies and residual reinforcement learning baselines, achieving success rates above 90% on general tasks and up to a twofold gain on challenging bimanual tasks. We also replay policy-inferred trajectories on a physical robot with simulation-matched initial configurations, demonstrating execution across seven surgical manipulation tasks.

</details>

---

### [[20_Research/Papers/具身智能/Genie_Master-Harness_An_Embodied_Continual_Harness_for_Persistent_Multi-Robot_Work|Genie Master-Harness: An Embodied Continual Harness for Persistent Multi-Robot Work]]

![[assets/2612.06958_figure.png|800]]

- **arXiv**: [2612.06958](https://arxiv.org/abs/2612.06958)
- **PDF**: https://arxiv.org/pdf/2612.06958
- **详细分析**: [[20_Research/Papers/具身智能/Genie_Master-Harness_An_Embodied_Continual_Harness_for_Persistent_Multi-Robot_Work|Genie Master-Harness: An Embodied Continual Harness for Persistent Multi-Robot Work]]
- **作者**: JianHeng Song, Mingjie Pan, Yue Zhou, Sukai Wang, Runkun Ju, Xiaowei Cai, Shijie Wu, Shaowei Li, Long Zhang, Youlun Peng, Wangzheng Wang, JiangHan...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.8（加权：具身智能 1.5，大模型 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Genie Master-Harness: An Embodied Continual Harness for Persistent Multi-Robot Work》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Persistent robot work requires general reasoning, responsive manipulation, and reliable recovery as tasks and environments change. We present Genie Master-Harness, an embodied continual harness for persistent multi-robot work. Its Embodied Execution Protocol (EEP) provides an extensible, bidirectional interface for capability invocation, policy guidance, physical feedback, and task continuity. We co-design the guidance interface, demonstration annotations, and policy training inputs so that policies can use agent-provided spatial cues, object references, and detailed language alongside current observations. Retained task state supports coordination and resumption, while asynchronous reflection and memory consolidate execution experience for later guidance, assessment, and recovery. In RoboDojo, the agent further uses execution evidence to revise task solutions, validate candidates through re-execution, and retain supported improvements. Across six real-world tasks, Genie Master-Harness achieves 78.67% macro-averaged success versus 38.83% for a VLM-based Dual-system baseline. Object-reference conditioning raises unseen-product retrieval success from 20% to 92% after fine-tuning on 1,000 SKUs, and the EEP-based workflow reaches 60.38% success on LIBERO-Pro. On RoboDojo, the complete Genie Master-Harness execution configuration achieves 56.42% mean success across five dimensions and an overall score of 61.90. These evaluations examine the complete execution framework, its guidance mechanisms, and its application across physical and simulated task domains.

</details>

---

### [[20_Research/Papers/具身智能/TRACE_Tracking_Intra-_and_Inter-Chunk_Evolution_via_Action-to-Action_Attention_for_VLA_Failure_Detection|TRACE: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection]]

![[assets/2612.06941_figure.png|800]]

- **arXiv**: [2612.06941](https://arxiv.org/abs/2612.06941)
- **PDF**: https://arxiv.org/pdf/2612.06941
- **详细分析**: [[20_Research/Papers/具身智能/TRACE_Tracking_Intra-_and_Inter-Chunk_Evolution_via_Action-to-Action_Attention_for_VLA_Failure_Detection|TRACE: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection]]
- **作者**: Mingxiang Shen, Tianhao Lyu, Yutong Fu, Yuting Chen, Qingchen Li, Guanglei Ding, Jiajia Chen, Yijia Zhang, Guanghui He, Ningyi Xu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 2.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《TRACE: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World, RhinoVLA, SuccessVQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies enable language-conditioned robotic manipulation, yet may still fail silently during closed-loop execution, where mis-grasps, stagnation, or collisions lead to unpredictable consequences and call for reliable online failure detection. Existing detectors commonly rely on external vision-language models, repeated action sampling, or compact policy-internal representations; the former two incur substantial overhead, while the latter discard the dependencies among future actions within each chunk. We show that these dependencies are directly exposed by action-to-action attention in the VLA action expert, and that their evolution provides a signal of execution health: successful rollouts exhibit regular, progress-tracking dynamics, whereas failures are often preceded by stalled, oscillatory, or dispersed patterns. Based on this observation, we propose TRACE (Tracking Intra- and Inter-Chunk Evolution), a lightweight online detector that extracts relational information within each action chunk and causally models its temporal evolution across successive replanning steps. TRACE reuses attention maps from a single policy forward pass, requiring neither external VLMs nor repeated sampling. Across $π_0$, $π_{0.5}$, and RhinoVLA on LIBERO and real-world tasks, TRACE achieves the strongest overall accuracy and timeliness among all compared detectors and generalizes to unseen tasks, with negligible inference-latency overhead.

</details>

---

### [[20_Research/Papers/强化学习/CURRY_A_Vision-Conditioned_Residual_Learning_Framework_for_Agile_Whole-Body_Loco-Manipulation|CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation]]

![[assets/2612.06923_figure.png|800]]

- **arXiv**: [2612.06923](https://arxiv.org/abs/2612.06923)
- **PDF**: https://arxiv.org/pdf/2612.06923
- **详细分析**: [[20_Research/Papers/强化学习/CURRY_A_Vision-Conditioned_Residual_Learning_Framework_for_Agile_Whole-Body_Loco-Manipulation|CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation]]
- **作者**: Zhixing Zhang, Yinhuai Wang, Zixuan Zhuang, Yansong Zhang, Qihan Zhao, Jiayang He, Koukou Luo, Ping Tan
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 强化学习
- **相关性评分**: 1.5（加权：具身智能 0.6，强化学习 0.2，机器人 0.7）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation》归入 机器人、具身智能、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World, Sim-to-Sim, WholeBodyVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Agile whole-body loco-manipulation requires a humanoid robot to use egocentric perception to time contact with objects while maintaining balance. Existing approaches often learn complete pixel-to-action policies through computationally expensive visual reinforcement learning or policy distillation, or compress visual feedback into low-frequency motion commands that may respond slowly during dynamic interactions. To address these limitations, we present CURRY: a vision-Conditioned residUal leaRning fRamework for agile whole-bodY loco-manipulation. It preserves a stable proprioceptive base policy and learns only the vision-dependent action corrections required for interaction. Our framework follows three stages. First, an object-free base policy is trained to track reference whole-body motions. Second, an object-aware teacher policy learns interaction skills using privileged object states. Third, the two policies are queried at matched teacher-visited states, and their action discrepancy is used to supervise a residual policy through behavior-cloning. The residual policy predicts action corrections from proprioception and egocentric depth observations. The proposed framework is evaluated on pick-and-place, catch-and-throw, and single-hand dribbling tasks. We evaluate all three tasks in simulation and successfully deploy pick-and-place and catch-and-throw on a real Unitree G1 humanoid. Experimental results demonstrate that our framework enables a control frequency at 50 Hz using 224x224 depth observations, allowing it to handle diverse and highly dynamic tasks. It further outperforms strong baselines, achieving higher task success rates and greater training efficiency.

</details>

---

### [[20_Research/Papers/具身智能/SpecMotion_Toward_Open-Ended_Robot_Motion_Control|SpecMotion: Toward Open-Ended Robot Motion Control]]

![[assets/2612.06860_figure.png|800]]

- **arXiv**: [2612.06860](https://arxiv.org/abs/2612.06860)
- **PDF**: https://arxiv.org/pdf/2612.06860
- **详细分析**: [[20_Research/Papers/具身智能/SpecMotion_Toward_Open-Ended_Robot_Motion_Control|SpecMotion: Toward Open-Ended Robot Motion Control]]
- **作者**: Banghai Zhang, Borui Xu, Wenyuan Shao, Xiaoyu Ma, Hantao Mei, Lianyu Hu, Zhanxi Wang, Yang Liu
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.2（加权：具身智能 0.9，大模型 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《SpecMotion: Toward Open-Ended Robot Motion Control》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Open-ended applications involve tasks and scenarios that cannot be exhaustively specified in advance. Robots must therefore autonomously formulate and jointly execute new motion requirements. Existing vision-language-action (VLA) and world-action models (WAMs) struggle to generalize to motions beyond their training distributions. Robot-Use Agents (RUAs) leveraging vision-language models (VLMs) expand robots' ability to formulate and execute motions. However, their interfaces rely on predefined skills, programmatic control, or specific motion representations, limiting unified specification of objectives and constraints across controlled entities and physical quantities, and continuous adjustment during execution. We propose SpecMotion, an open-ended motion control framework built around parameterized motion specifications (PMS), extending foundation-model generalization to motion control. PMS uses a six-dimensional structure to specify and combine fine-grained behaviors. The unified motion solver coordinates specifications through a common evaluation interface and receding-horizon optimization. Hierarchical motion refinement (HMR) uses per-specification execution residuals to adjust internal solver targets through rule-based compensation and triggers VLM-based reconstruction of specifications and their temporal organization when local adjustments cease to improve execution. Experiments show that SpecMotion enables VLMs to autonomously specify and execute complex control objectives in a zero-shot setting, achieving a goal success rate 43 percentage points higher than the strongest baseline in complex open-ended tasks and demonstrating strong cross-task and cross-scene adaptability on public manipulation benchmarks. Real-robot experiments validate fine-grained contact manipulation, multi-part coordinated control, and support for newly introduced constraints during execution.

</details>

---

### [[20_Research/Papers/具身智能/$Φ$-WAM_A_Latent_World_Action_Model_Conditioned_on_Control-Relevant_Transitions_for_Vision-Language_Manipulation|$Φ$-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation]]

![[assets/2612.06836_figure.png|800]]

- **arXiv**: [2612.06836](https://arxiv.org/abs/2612.06836)
- **PDF**: https://arxiv.org/pdf/2612.06836
- **详细分析**: [[20_Research/Papers/具身智能/$Φ$-WAM_A_Latent_World_Action_Model_Conditioned_on_Control-Relevant_Transitions_for_Vision-Language_Manipulation|$Φ$-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation]]
- **作者**: Shuaiyang Xie, Jingyi Zhang, Yuxi Wang, He Guan, Xiuze Xia, Mingren Jia, Junyu Dong
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型, 世界模型
- **相关性评分**: 1.5（加权：具身智能 0.6，大模型 0.2，世界模型 0.2，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《$Φ$-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：CoT-VLA, Real-World, UniVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World Action Models (WAMs) have demonstrated the effectiveness of future scene prediction for robotic manipulation. However, existing WAMs predict either pixel-level futures or generic latent representations, both of which may contain control-irrelevant information, such as background and illumination changes. Moreover, predicted futures may deviate from actual outcomes under occlusion, contact ambiguity, and distribution shifts, potentially misleading action generation. We argue that effective robotic foresight requires addressing both what to predict and how predicted futures should influence action generation. To this end, we propose $Φ$-WAM, a latent world action model that integrates control-relevant future prediction with evidence-calibrated action generation. Specifically, a vision-language model predicts control-relevant latent transition specifications from current observations and language instructions, guiding a latent world model to predict future representations aligned with the next action chunk without RGB reconstruction. An evidence-calibrated action module preserves current-observation representations as the primary control pathway while selectively incorporating predicted future evidence through a consistency-supervised residual gate. Experiments on LIBERO, LIBERO-Plus Long, and real-world manipulation tasks demonstrate strong in-distribution performance and out-of-distribution generalization, with particularly clear gains under distribution shifts and challenging long-horizon, contact-sensitive manipulation.

</details>

---

### [[20_Research/Papers/具身智能/Recursive_Self-Improvement_in_Embodied_Agents_What_the_Robot_Experiments_Show|Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show]]

![[assets/2612.06775_first_page.png|800]]

- **arXiv**: [2612.06775](https://arxiv.org/abs/2612.06775)
- **PDF**: https://arxiv.org/pdf/2612.06775
- **详细分析**: [[20_Research/Papers/具身智能/Recursive_Self-Improvement_in_Embodied_Agents_What_the_Robot_Experiments_Show|Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show]]
- **作者**: Zhaoqing He, Hang Li, Xian Pu, Li Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.7（加权：具身智能 1.2，大模型 0.4，机器人 1.1）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Evo-RL, HIL-SERL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot can get better at a task while the procedure that teaches it remains fixed. Recursive self-improvement raises a further question. Can experience change how the robot conducts its next learning experiment, and does the change yield more learning for the same resources? This survey examines that question across robot policies, skill libraries, reward and curriculum design, agent-written training code, and hardware redesign. It traces each reported gain to the artifact that changed, the environment that supplied feedback, and the comparison used to evaluate it. Physical experiments show that robots can collect targeted experience, reuse repairs, and improve policies through repeated trials. Simulated studies offer stronger controls over inheritance, retries, and revisions to the improvement procedure itself. One direct test found that a revised procedure produced useful controllers more often, but its advantage remained unresolved across independent runs. We outline a paired experimental design that measures the value of inherited procedures while accounting for robot time, resets, human assistance, and regression on earlier tasks.

</details>

---

### [[20_Research/Papers/具身智能/DrillMem_Progressive_Retrieval_over_Hierarchical_Memory_for_Long-Horizon_Robotic_Manipulation|DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation]]

![[assets/2612.06747_figure.png|800]]

- **arXiv**: [2612.06747](https://arxiv.org/abs/2612.06747)
- **PDF**: https://arxiv.org/pdf/2612.06747
- **详细分析**: [[20_Research/Papers/具身智能/DrillMem_Progressive_Retrieval_over_Hierarchical_Memory_for_Long-Horizon_Robotic_Manipulation|DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation]]
- **作者**: Haoyue Zhang, Xuanzhi Feng, Hanyong Wang, Ruolan Jiao, Weiheng Gao, Yongjiang Liu, Xiaoyi Pang, Jingcai Guo, Jie Zhang, Song Guo
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.5（加权：具身智能 2.1，大模型 0.3，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-horizon robotic manipulation often depends on past events that are no longer observable, yet the evidence required to resolve them varies across decisions. Existing memory approaches either compress or preselect interaction history (\ie, keyframes), potentially discarding details needed later, or repeatedly invoke a costly vision-language model (VLM) planner to search past observations. We propose \textbf{DrillMem}, a framework for decision model-based progressive retrieval that decouples memory inspection from high-level planning. DrillMem retains interaction history in an event-aligned hierarchy, comprising event summaries (L1), object and action records with keyframes (L2), and full event videos (L3). Guided by unresolved information needs tracked in working memory, a lightweight Memory Driller locates relevant events and progressively retrieves finer-grained evidence only when necessary, stopping when the evidence is judged sufficient for the next decision or the retrieval budget is exhausted. The resulting compact evidence packet is provided to the VLM planner in a single planning call to direct a frozen vision-language-action (VLA) policy. Across five-seed evaluations on RoboMemArena, DrillMem achieves the highest task and cumulative success rates, improving task success by 5.4--11.6 percentage points over full-context and direct search-tool baselines while cutting total planning latency by 41.2\%--59.6\% and 21.7\%--64.5\%, respectively. These results show the benefits of matching memory granularity to decision needs while reducing costly planner calls.

</details>

---

### [[20_Research/Papers/强化学习/World_Model_Predictive_Safety_Filtering|World Model Predictive Safety Filtering]]

![[assets/2612.06735_figure.png|800]]

- **arXiv**: [2612.06735](https://arxiv.org/abs/2612.06735)
- **PDF**: https://arxiv.org/pdf/2612.06735
- **详细分析**: [[20_Research/Papers/强化学习/World_Model_Predictive_Safety_Filtering|World Model Predictive Safety Filtering]]
- **作者**: Madison Bland, Albert Lin, Joseph Bruno, Somil Bansal, Jaime Fisac
- **cs 子类**: cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.3，世界模型 1，机器人 0.5）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《World Model Predictive Safety Filtering》归入 世界模型、机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Model predictive safety filters certify proposed actions by simulating their potential consequences and intervening to preempt downstream failures. While effective and auditable, they traditionally require access to accurate system models and safety constraints in closed-form or black-box representations. Generative action-conditioned world models offer a promising avenue to extend safety filters to open-context settings. Existing latent-space safety filters compress predicted outcomes into an opaque scalar value tied to a particular safety policy. We introduce World Model Predictive Safety Filtering (WMPSF), which uses the world model's imagination as the runtime simulator of a model predictive safety filter. At each decision, WMPSF imagines applying a candidate action followed by hypothetical downstream fallback behaviors to determine whether to intervene. Because the monitor reasons over rollouts, it can evaluate multiple fallbacks without retraining and provide directly inspectable explanations of predicted failures. We evaluate WMPSF on a simulated planar car and a 7-DoF robotic manipulator performing a bottle-disposal task under a semantic safety specification. In simulation, relative to the unfiltered nominal policy, WMPSF reduces collisions by approximately 56% and increases task success by over 80%. On hardware, it halves the failure rate and increases success by over 60%. Across both settings, WMPSF outperforms value-based safety filters while providing directly inspectable rollout explanations for its decisions.

</details>

---

### [[20_Research/Papers/机器人/Discrete-Continuous_Planning_on_Stratified_Configuration_Spaces|Discrete-Continuous Planning on Stratified Configuration Spaces]]

![[assets/2612.06656_figure.png|800]]

- **arXiv**: [2612.06656](https://arxiv.org/abs/2612.06656)
- **PDF**: https://arxiv.org/pdf/2612.06656
- **详细分析**: [[20_Research/Papers/机器人/Discrete-Continuous_Planning_on_Stratified_Configuration_Spaces|Discrete-Continuous Planning on Stratified Configuration Spaces]]
- **作者**: Phone Thiha Kyaw, Jonathan Kelly
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.0（加权：具身智能 0.3，机器人 0.7）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《Discrete-Continuous Planning on Stratified Configuration Spaces》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In multi-modal, or discrete-continuous, planning problems, a robot alternates between making discrete decisions and executing continuous motions. Each discrete decision makes or breaks a constraint, for example when a foot touches or lifts off the ground, thereby changing how the robot can move. Existing planners obtain the set of possible decisions from an abstraction written for each domain, such as modes and transitions, symbolic operators, or convex regions. Even within a single domain, this set is difficult to specify in advance because the number of possible decisions grows combinatorially with the number of constraints. We show that the set of discrete decisions can instead be derived directly from the constraints of the planning problem. The configuration space can be shown to admit a stratification into smooth manifolds, called strata, on each of which the set of active constraints is constant. A discrete decision therefore corresponds to a transition between neighbouring strata. Based on this geometric perspective, we present a sampling-based planner that, given only the constraints and the mechanics of a problem, discovers the strata and the transitions between them by interleaving discrete decisions with continuous motions during the search. In preliminary experiments, the planner solves benchmark problems from both contact-rich manipulation and task and motion planning without domain-specific modes, symbolic operators, or specialized samplers. By planning discrete decisions and continuous motions together, we obtain solution paths that are feasible by construction, without having to refine these decisions after their motions turn out to violate geometric or physical constraints.

</details>

---

### [[20_Research/Papers/机器人/Context-Aware_Failure_Recovery_for_Long-Horizon_Agentic_Robot_Task_Execution|Context-Aware Failure Recovery for Long-Horizon Agentic Robot Task Execution]]

![[assets/2612.06597_figure.jpg|800]]

- **arXiv**: [2612.06597](https://arxiv.org/abs/2612.06597)
- **PDF**: https://arxiv.org/pdf/2612.06597
- **详细分析**: [[20_Research/Papers/机器人/Context-Aware_Failure_Recovery_for_Long-Horizon_Agentic_Robot_Task_Execution|Context-Aware Failure Recovery for Long-Horizon Agentic Robot Task Execution]]
- **作者**: Gyuree Kang, David Hyunchul Shim
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Context-Aware Failure Recovery for Long-Horizon Agentic Robot Task Execution》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Executing natural-language goals over long horizons requires robots to connect high-level task reasoning with the constraints and failures of physical execution. Existing modular systems can detect planning or execution failures, but determining whether to repair the current plan, replan, or terminate requires reasoning over the task and failure context. Any corrective action must also use parameters grounded in the current state. We present an agentic robot system that combines VLM-based task planning, symbolic plan validation, primitive action execution, and a unified failure recovery model. Planning and execution failures are represented through a common structured context and processed by the same recovery model. The model performs structured recovery prediction by combining recovery-strategy classification, corrective-action classification, and action-conditioned parameter ranking over context-dependent candidates. This allows corrective actions to use parameters that vary with the task and environment without relying on free-form generation or a fixed parameter vocabulary. On a 100-sample recovery evaluation, the proposed model achieves 87.0\% overall accuracy with 0.025\,s inference time per sample, outperforming the evaluated baseline approaches. We further validate the integrated system on a real-world mobile manipulator across three tasks, including a long-horizon multi-floor delivery task, where it recovers from both planning violations and physical execution failures.

</details>

---

### [[20_Research/Papers/强化学习/Learning_to_Catch_a_Rocket_Booster_with_Residual_Reinforcement_Learning|Learning to Catch a Rocket Booster with Residual Reinforcement Learning]]

![[assets/2612.06528_figure.png|800]]

- **arXiv**: [2612.06528](https://arxiv.org/abs/2612.06528)
- **PDF**: https://arxiv.org/pdf/2612.06528
- **详细分析**: [[20_Research/Papers/强化学习/Learning_to_Catch_a_Rocket_Booster_with_Residual_Reinforcement_Learning|Learning to Catch a Rocket Booster with Residual Reinforcement Learning]]
- **作者**: Tanay Kumar, Priyank Dubey
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习
- **相关性评分**: 1.0（加权：强化学习 1）
- **关联关键词**: RL

#### 研究背景与动机

《Learning to Catch a Rocket Booster with Residual Reinforcement Learning》归入 强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DRL, TempoRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Tower-based booster recovery requires two machines to meet at one point in space and time: the vehicle must null its position, velocity and attitude errors at the catch height, and the catcher arms must be at the right azimuth and reach when it arrives. Unlike a catch tower with fixed arms, our tower's arms rotate about the vertical axis and extend radially, both under slow rate limits, so the catcher can move to meet the booster. We study this as a single continuous-control problem in which one policy commands both the booster (throttle, two gimbal angles and roll torque) and the rotating, extending arms. A catch is declared only if seven conditions hold at the instant the booster crosses the catch plane, so the terminal reward is sparse and conjunctive. We use model-free reinforcement learning throughout. In a MuJoCo implementation of this task, proximal policy optimization (PPO) trained from scratch never catches the booster, and at a 50 Hz decision rate PPO does not improve on a policy cloned from a cascaded controller. Holding each action of a residual policy on top of that controller for five simulator steps (10 Hz decisions) is the change that makes PPO improve: residual PPO reaches 65.2 +/- 3.2% over four seeds and 72.5% for the best policy, against 57.9% for the controller alone. A controller-fade analysis shows that the learned residual supplies 33-53% of the control effort. All results are in a noise-free simulator.

</details>

---

### [[20_Research/Papers/强化学习/OmniSVIn_Omnidirectional_Underwater_Visual-Inertial_SLAM|OmniSVIn: Omnidirectional Underwater Visual-Inertial SLAM]]

![[assets/2612.06509_figure.png|800]]

- **arXiv**: [2612.06509](https://arxiv.org/abs/2612.06509)
- **PDF**: https://arxiv.org/pdf/2612.06509
- **详细分析**: [[20_Research/Papers/强化学习/OmniSVIn_Omnidirectional_Underwater_Visual-Inertial_SLAM|OmniSVIn: Omnidirectional Underwater Visual-Inertial SLAM]]
- **作者**: Jinyuan Guo, Ioannis Rekleitis
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《OmniSVIn: Omnidirectional Underwater Visual-Inertial SLAM》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Underwater visual--inertial SLAM (VI-SLAM) is challenged by low visibility, turbidity, color distortion, dynamic illumination, and insufficient texture. We present OmniSVIn, to our knowledge the first fully omnidirectional underwater VI-SLAM system. It processes raw images from a dual-opposing-fisheye action camera using the double-sphere model, preserving 360 degree coverage without remapping or field-of-view loss. Deferred landmark promotion and finite-landmark retention improve landmark persistence and robustness in spite of uncertain underwater observations. Opposing-fisheye tracking and keyframe selection policy, together with cross-camera loop closure, exploit complementary views for steady tracking and full surround revisits to improve global map consistency. We also introduce OmniAqua, the first underwater omnidirectional VI-SLAM dataset, of hours-long challenging cave and shipwreck visual--inertial sequences. On OmniAqua, OmniSVIn maintained uninterrupted tracking and produced globally consistent trajectory estimates and landmark maps. These results demonstrate that robust underwater SLAM is achievable with one compact, lightweight, affordable, omnidirectional action camera.

</details>

---

### [[20_Research/Papers/机器人/Bayesian_In-Situ_Joint-Torque_Sensor_Calibration_for_Robotic_Hands_via_Self-Consistency_under_Contact_Constraints|Bayesian In-Situ Joint-Torque Sensor Calibration for Robotic Hands via Self-Consistency under Contact Constraints]]

![[assets/2612.06487_figure.jpg|800]]

- **arXiv**: [2612.06487](https://arxiv.org/abs/2612.06487)
- **PDF**: https://arxiv.org/pdf/2612.06487
- **详细分析**: [[20_Research/Papers/机器人/Bayesian_In-Situ_Joint-Torque_Sensor_Calibration_for_Robotic_Hands_via_Self-Consistency_under_Contact_Constraints|Bayesian In-Situ Joint-Torque Sensor Calibration for Robotic Hands via Self-Consistency under Contact Constraints]]
- **作者**: Leon Sievers, Berthold Bäuml
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.9，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI, Systems

#### 研究背景与动机

《Bayesian In-Situ Joint-Torque Sensor Calibration for Robotic Hands via Self-Consistency under Contact Constraints》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Dexterous manipulation with multi-fingered robotic hands depends on the precise control of contact forces. For torque-controlled hands, achieving the necessary reliability and, especially for learning in simulation, successful sim-to-real transfer relies heavily on accurately calibrated torque sensing. Conventional calibration methodologies, however, are notoriously tedious, often demanding specialized external measurement hardware and partial system disassembly. This paper introduces a novel, autonomous approach that calibrates a complete multi-fingered hand in situ within minutes, simply through pairwise fingertip contacts in multiple configurations. Adding a single external reference measurement then even allows correct metric scaling. The proposed framework exploits the fact that a low-dimensional contact wrench induces a self-consistency constraint on the joint torques of the involved fingers, completely bypassing the need to know the wrench's actual value. Building on this, we present a thorough Bayesian formulation that accounts for sensor and contact-model uncertainty, integrates optional external measurements, and conduct a comprehensive observability analysis. In experiments with the DLR Hand II, our automated procedure achieves a precision on par with the manual benchmark (which requires disassembling the hand) resulting in a force error of only 0.39 N at the fingertip.

</details>

---

### [[20_Research/Papers/具身智能/$Ψ_{0.1}$_A_Steerable_Humanoid_VLA_Model_for_Long-Horizon_Loco-Manipulation|$Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation]]

![[assets/2612.06431_figure.png|800]]

- **arXiv**: [2612.06431](https://arxiv.org/abs/2612.06431)
- **PDF**: https://arxiv.org/pdf/2612.06431
- **详细分析**: [[20_Research/Papers/具身智能/$Ψ_{0.1}$_A_Steerable_Humanoid_VLA_Model_for_Long-Horizon_Loco-Manipulation|$Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation]]
- **作者**: Hongyi Jing, Jionghao Wang, Songlin Wei, Weiduo Yuan, Liang Heng, Haoyi Lin, Yunwan Fu, Junsoo Kim, Andrew Park, Xiawei Liu, Muchen Xu, Xin Li...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 大模型
- **相关性评分**: 4.6（加权：具身智能 3，大模型 0.1，世界模型 0.4，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《$Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when facing out-of-domain tasks. While world models generalize more robustly, their longer inference times hinder humanoid loco-manipulation, which demands real-time execution. Combining the best of both, we present $Ψ_{0.1}$, a hybrid humanoid foundation model with unprecedented steerability that enables up to five minutes of autonomous execution on long-horizon, whole-body loco-manipulation tasks. Specifically, we first train a predictor: a time-conditioned image world model that predicts a future image to steer task execution. We then re-purpose an existing VLA model, which predicts actions from only the current observation, to also condition on a future image. It acts as a planner in action space, steering the humanoid from the current observation toward the future image. Finally, we implement a real-time execution pipeline that streams actions to a whole-body controller, enabling more diverse motions, such as kicking and bending, that are challenging for a decoupled controller. To obtain steerability, we draw on priors from the existing image generation model and further condition it on the time horizon and language instruction. In addition, we pretrain the VLA model with variable-length action chunk prediction, allowing it to better understand the dynamics between the current observation and future image. Compared with baselines, $Ψ_{0.1}$ generalizes better, follows language instructions more reliably, and succeeds more often on long-horizon tasks. Across seven real-world tasks, our model achieves the highest overall performance, outperforming the strongest baseline by 25% in success rate in novel scenes with unseen objects and layouts, and by 43% in task progress on cross-task transitions, supporting whole-body loco-manipulation tasks lasting up to five minutes.

</details>

---
