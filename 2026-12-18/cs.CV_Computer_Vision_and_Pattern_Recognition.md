# cs.CV | Computer Vision and Pattern Recognition | 2026-12-18

#arxiv #ComputerScience

**论文数**: 14

### [[20_Research/Papers/具身智能/MEO-WM_Multi-view_Efficiency-Oriented_World_Model_for_Better_Zero-Shot_Robotic_Planning|MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning]]

![[assets/2612.29441_figure.png|800]]

- **arXiv**: [2612.29441](https://arxiv.org/abs/2612.29441)
- **PDF**: https://arxiv.org/pdf/2612.29441
- **详细分析**: [[20_Research/Papers/具身智能/MEO-WM_Multi-view_Efficiency-Oriented_World_Model_for_Better_Zero-Shot_Robotic_Planning|MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning]]
- **作者**: Yiwei Lyu, Stefano Ambrogio, Ziyun Li, Anxhelo Diko, Honglak Lee, Todd C. Hollon, Chiao Liu, Barbara De Salvo, Jieyu Lin
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 世界模型, 具身智能
- **相关性评分**: 2.7（加权：具身智能 0.6，世界模型 1，机器人 1.1）
- **关联关键词**: Agent, Robotics, WorldModel

#### 研究背景与动机

《MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning》归入 机器人、世界模型、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、世界模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Ctrl-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Zero-shot robotic planning with latent world models is a promising approach towards enabling manipulation without task-specific training. Existing approaches typically rely on a single camera view, limiting the precision of three-dimensional perception and robustness to occlusion. Extending these models to multiple views can improve planning accuracy, but substantially increases computational cost, making repeated world-model inference prohibitively expensive. In this work, we introduce Multi-view Efficiency-Oriented World Model (MEO-WM), an efficient action-conditioned V-JEPA-based world model that jointly predicts future representations of multiple camera views using a computationally efficient predictor architecture. MEO-WM achieves approximately 6x lower predictor FLOPs than a naive three-view extension of V-JEPA-AC baseline, while requiring 2x less predictor computation than the original single-view V-JEPA-AC. Extensive experiments on both simulated and real-world robotic environments demonstrate that MEO-WM maintains strong planning accuracy and task success rates while reducing inference latency. Furthermore, we introduce Dynamic View Weighting (DVW), which adaptively adjusts the relative contributions of individual views to the planning objective to enable non-greedy, U-shaped manipulation trajectories without explicitly specified intermediate subgoals or hierarchical planning. Together, our results demonstrate that MEO-WM can simultaneously improve planning accuracy, computational efficiency, and task-solving capabilities for zero-shot robotic manipulation.

</details>

---

### [[20_Research/Papers/强化学习/EVidRL_Efficient_Long-Video_Reinforcement_Learning_through_Cross-Stage_Execution_Orchestration|EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration]]

![[assets/2612.29397_figure.png|800]]

- **arXiv**: [2612.29397](https://arxiv.org/abs/2612.29397)
- **PDF**: https://arxiv.org/pdf/2612.29397
- **详细分析**: [[20_Research/Papers/强化学习/EVidRL_Efficient_Long-Video_Reinforcement_Learning_through_Cross-Stage_Execution_Orchestration|EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration]]
- **作者**: Fanzhe Yan, An Wang, Hankun Dai, Ming Hu, Jiaqi Yu, Xuanyu Zheng, Kaiyu Jiang, Bin Wen, Lin Wang, Chengru Song
- **cs 子类**: cs.CV, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: Multimodal, RL, ComputerVision

#### 研究背景与动机

《EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration》归入 强化学习、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EVidRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-video reinforcement learning (RL) is essential for advancing the visual understanding capabilities of vision-language models in tasks such as movie comprehension and video question answering. However, group-based RL algorithms such as GRPO generate and optimize multiple trajectories sharing the same visual prompts, incurring substantial computational redundancy across execution stages. Existing systems lack a unified approach to reusing computation across training trajectories, execution engines, and inference replicas. In this paper, we present EVidRL, a redundancy-aware execution framework that coordinates computation reuse throughout the RL pipeline. To this end, EVidRL introduces three complementary techniques: distributed shared-prefix training tailored to compressed attention under context parallelism; cross-engine visual feature reuse between rollout and training; and prompt-affinity routing to improve visual feature and prefix KV cache reuse. Long-horizon evaluations on a 305B-scale DeepSeek-V4-Flash-Vision model across two distinct experimental configurations demonstrate that EVidRL achieves end-to-end speedups of $2.94\times$ and $2.90\times$, respectively, over a verl 0.9.1 baseline.

</details>

---

### [[20_Research/Papers/强化学习/Imitative_Autonomous_Play_for_Robotic_World_Model_Data_Collection|Imitative Autonomous Play for Robotic World Model Data Collection]]

![[assets/2612.29261_figure.png|800]]

- **arXiv**: [2612.29261](https://arxiv.org/abs/2612.29261)
- **PDF**: https://arxiv.org/pdf/2612.29261
- **详细分析**: [[20_Research/Papers/强化学习/Imitative_Autonomous_Play_for_Robotic_World_Model_Data_Collection|Imitative Autonomous Play for Robotic World Model Data Collection]]
- **作者**: Albert J. Zhai, Huang Huang, Yide Shentu, Philipp Wu
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能, 强化学习
- **相关性评分**: 2.72（加权：具身智能 0.3，强化学习 0.16，世界模型 1.36，机器人 0.9）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《Imitative Autonomous Play for Robotic World Model Data Collection》归入 世界模型、机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PlayWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models enable robots to predict the dynamics of their environment, opening up new avenues for policy improvement and evaluation. One of the most important drivers for the accuracy of a world model is its training data -- a robust dynamics model requires training data that covers a diverse spectrum of physical interactions. A viable method for acquiring such training data is collecting exploratory "play" data through teleoperation. However, this is a costly approach due to the human labor required. In this work, we investigate the possibility of learning an autonomous play policy from a small amount of human-teleoperated play, using modern behavior cloning techniques. We measure the training utility of the data collected by such imitative auto-play (IAP) policies and compare it to teleoperated play data. The results show that IAP provides a promising pathway towards more efficient data collection with reduced human involvement.

</details>

---

### [[20_Research/Papers/大模型/DualWM_Feature-Space_Planning_and_Video_Generation_from_a_Single_Diffusion_Network|DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network]]

![[assets/2612.29191_figure.png|800]]

- **arXiv**: [2612.29191](https://arxiv.org/abs/2612.29191)
- **PDF**: https://arxiv.org/pdf/2612.29191
- **详细分析**: [[20_Research/Papers/大模型/DualWM_Feature-Space_Planning_and_Video_Generation_from_a_Single_Diffusion_Network|DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network]]
- **作者**: Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能, 强化学习, 大模型
- **相关性评分**: 1.62（加权：具身智能 0.3，大模型 0.1，强化学习 0.16，世界模型 0.56，机器人 0.5）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network》归入 世界模型、机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Ctrl-World, DepthWorld, IRASim, UNet, UniSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video. Video diffusion world models generate video, but need tens of denoising steps per prediction, too many for a planner that compares thousands of candidates. We show that one network can be both a feature-space world model, for planning, and a video world model, for generation. First, we introduce DualWM, a video diffusion world model that also predicts the features of a vision foundation model (DINOv2) in its first denoising step, from the past frames and the candidate actions alone. These features capture the content and layout of the scene rather than its exact appearance, so a planner can compare the prediction directly with the goal image after a single denoising step, without generating the video. Second, we show that DualWM plans more accurately than three feature-space world models. On held-out DROID episodes, it reduces the error of the planned motion from 4.3 cm for the best of them to 2.6 cm, and it reaches the goal more often in closed loop, both in simulation and on a real robot. Third, we show that the network also generates better video than the same model trained for video alone, most clearly on the wrist camera, by feeding the predicted features back during generation.

</details>

---

### [[20_Research/Papers/大模型/EarthDataBench_Benchmarking_LLM_Agents_for_Long-Horizon_Scientific_Data_Production|EarthDataBench: Benchmarking LLM Agents for Long-Horizon Scientific Data Production]]

![[assets/2612.29183_first_page.png|800]]

- **arXiv**: [2612.29183](https://arxiv.org/abs/2612.29183)
- **PDF**: https://arxiv.org/pdf/2612.29183
- **详细分析**: [[20_Research/Papers/大模型/EarthDataBench_Benchmarking_LLM_Agents_for_Long-Horizon_Scientific_Data_Production|EarthDataBench: Benchmarking LLM Agents for Long-Horizon Scientific Data Production]]
- **作者**: Hao Chen, Zhe Jiang, Jun Zhu, Feng Liu, Fenghua Ling, Peiqin Zhuang, Haobo Li, Xinyu Gu, Lei Bai
- **cs 子类**: cs.CV
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.1（加权：大模型 1.1）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《EarthDataBench: Benchmarking LLM Agents for Long-Horizon Scientific Data Production》归入 大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DSBench, Earth-Bench, EarthDataBench, FReDNet, OmniEarth-Bench, OpenEarth-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Transforming heterogeneous Earth data into reliable scientific products requires complex, labor-intensive processing, limiting the pace and scale of research. Although large language model (LLM) agents have demonstrated success in automating a range of scientific tasks, their ability to produce research-quality Earth-science data remains insufficiently assessed. We introduce EarthDataBench, a benchmark of 40 executable, paper-derived tasks spanning seven Earth-science topics and diverse data sources, processing mechanisms, and product types. Tasks require agents to complete long-horizon scientific workflows, integrating heterogeneous data and implementing domain-specific methods to produce research-quality datasets. Unlike existing QA benchmarks that rely on matching reference answers, our evaluation combines comparisons with expert products and validation against independent observations, enabling assessment of whether agent-generated products match or surpass expert-reference quality. Across 11 LLMs and 17 model--harness configurations, 59.2\% of outcomes pass scientific-consistency checks, but only 15.0\% reach expert-reference quality or higher and 0.7\% outperform expert references on independent validation. Our empirical results suggest that reliable execution remains a key bottleneck in scientific data production, even when methods are prescribed. EarthDataBench provides a testbed for advancing research-ready data production in Earth science and assessing improvements beyond expert references.

</details>

---

### [[20_Research/Papers/具身智能/Pelican-Sim_2.0_A_Unified_World_Model_Simulator_for_Open-World_Embodied_Interaction|Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction]]

![[assets/2612.28983_figure.png|800]]

- **arXiv**: [2612.28983](https://arxiv.org/abs/2612.28983)
- **PDF**: https://arxiv.org/pdf/2612.28983
- **详细分析**: [[20_Research/Papers/具身智能/Pelican-Sim_2.0_A_Unified_World_Model_Simulator_for_Open-World_Embodied_Interaction|Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction]]
- **作者**: Shilong Zou, Qinghua Xing, Guoze Sun, Shilin Zhang, Zeyuan Ding, Yi Zhang, Yuhang Huang, Lingfeng Tan, Junwei Liao, Zebin Huang, Wei Li, Ke Cheng...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人
- **相关性评分**: 3.5（加权：具身智能 1.8，世界模型 1，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction》归入 具身智能、世界模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：HTEWorld, IRASim, Open-World, Pelican-Sim, PrimeSim, Qwen-RobotWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly. Generative world models offer a complementary route to scalable interaction, but extending them from localized manipulation to open-world settings requires composable control, learning from heterogeneous supervision, and persistent scene context. We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, and mobile manipulation. We represent global movement and local manipulation as composable visual action videos and model their coupled consequences with a three-stream diffusion transformer. A three-stage training strategy progressively adapts visual dynamics to general and embodied videos, learns factorized controls through cross-domain multi-task supervision, and models their coupled effects using jointly annotated mobile-manipulation trajectories. Our Agentic Keyframe Memory (AKM) module retrieves earlier views of relevant scenes and objects to guide generation beyond the recent observation window. Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMScore), and leads the official TriWorldBench rankings for tri-view consistency (87.68) and task alignment (87.65). Its SV Score exceeds that of the best listed baseline by 5.53 to 10.53 points across the five WorldOracle settings. Its EWMScore of 64.50 surpasses WEM (Wan2.2) by 3.02 points. We will release our training code and model weights.

</details>

---

### [[20_Research/Papers/具身智能/RoboForcing_Streaming_Action-Conditioned_World_Models_across_Embodiments|RoboForcing: Streaming Action-Conditioned World Models across Embodiments]]

![[assets/2612.28590_figure.png|800]]

- **arXiv**: [2612.28590](https://arxiv.org/abs/2612.28590)
- **PDF**: https://arxiv.org/pdf/2612.28590
- **详细分析**: [[20_Research/Papers/具身智能/RoboForcing_Streaming_Action-Conditioned_World_Models_across_Embodiments|RoboForcing: Streaming Action-Conditioned World Models across Embodiments]]
- **作者**: Runjia Qian, Yunhan Zhou, Fan Wu, Jiaxing Li, Fan Xie, Zile Wang, Guanjie Chen, Kai Zou, Yaokun Li, Zidong Wang, Jihai Zhang, Yunyi Li...
- **cs 子类**: cs.CV
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 具身智能, 机器人
- **相关性评分**: 1.8（加权：具身智能 0.6，世界模型 1，机器人 0.2）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《RoboForcing: Streaming Action-Conditioned World Models across Embodiments》归入 世界模型、具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：IC-World, UniSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Action-conditioned video world models offer a promising approach to simulating physical interactions for embodied AI. To support applications such as policy learning, evaluation, and planning, these models need to learn from diverse sources of physical interactions, faithfully follow commanded actions, and efficiently generate future observations. However, learning from diverse sources is challenging due to differences in their action spaces and camera configurations. We propose RoboForcing, a streaming action-conditioned video world model trained jointly on human and robot interaction videos. We represent both human and robot actions as 2D trajectories by projecting hand and gripper keypoints onto the image plane using per-frame camera poses. We train a mixture-of-experts (MoE) diffusion transformer with 30B total parameters and 2.9B active parameters per token on 7,227 hours of videos. To enable efficient streaming generation, we combine block-causal training with consistency distillation, and further optimize the generator on its own rollouts using a higher-fidelity bidirectional model as the target distribution. We evaluate video prediction across human and robot interactions and measure action controllability on an egocentric human video benchmark. Across 99 held-out cases spanning human and robot interactions, our distilled 4-step generator outperforms its 40-step causal teacher by a median of 0.45 dB in PSNR. On our benchmark for egocentric human video generation, RoboForcing outperforms Cosmos3 Nano and Super, reducing the median hand keypoint error by 67.4% and 69.4%, respectively.

</details>

---

### [[20_Research/Papers/具身智能/Decoupled_Latent_Dynamics_for_Reconstruction-Free_World_Models|Decoupled Latent Dynamics for Reconstruction-Free World Models]]

![[assets/2612.28582_figure.png|800]]

- **arXiv**: [2612.28582](https://arxiv.org/abs/2612.28582)
- **PDF**: https://arxiv.org/pdf/2612.28582
- **详细分析**: [[20_Research/Papers/具身智能/Decoupled_Latent_Dynamics_for_Reconstruction-Free_World_Models|Decoupled Latent Dynamics for Reconstruction-Free World Models]]
- **作者**: Jiahua Ma, Qibin Hu, Yiran Qin, Xuyang Li, Wangxin Liu, Yulan Guo, Ruimao Zhang
- **cs 子类**: cs.CV
- **归属领域**: 世界模型
- **相关领域**: 世界模型
- **相关性评分**: 1.6（加权：世界模型 1.6）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Decoupled Latent Dynamics for Reconstruction-Free World Models》归入 世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

JEPA-based latent world models enable efficient planning by predicting compact future representations without pixel-level reconstruction. However, existing approaches typically apply a uniform next-latent-state prediction mechanism to predictive factors with different temporal properties. This tends to favor globally predictive features at the expense of fine-grained spatial information, producing rollouts that remain globally coherent but are inaccurate in local geometry and spatial configuration. We propose DeWM (Decoupled Latent World Model), a reconstruction-free world model designed to organize the predictive factors into functionally distinct latent components and separately model their transitions according to their respective temporal properties. Specifically, DeWM functionally decomposes the predictive latent state into a task-state component and a spatial-detail component. The former captures smooth macroscopic task progression, whereas the latter preserves local geometric relations and event-sensitive spatial changes. Subsequently, DeWM introduces a component-specialized predictor comprising two separate latent velocity-field branches. The Task-State Evolution Branch places greater emphasis on velocity matching to capture smooth task evolution, whereas the Spatial-Detail Transition Branch prioritizes the accuracy of the integrated next state to preserve fine-grained spatial transitions. During deployment, this functional decomposition further enables configurable Event--Evolution Planning Modes, through which we can manually specify task-dependent preferences between fine-grained spatial fidelity and coherent task evolution without retraining. Experiments across navigation, manipulation, and continuous-control benchmarks show that DeWM improves spatially sensitive planning while maintaining competitive performance on general dynamics tasks.

</details>

---

### [[20_Research/Papers/世界模型/CoWM_Budget-Adaptive_Latent_Planning_with_Action-Coherent_World_Model|CoWM: Budget-Adaptive Latent Planning with Action-Coherent World Model]]

![[assets/2612.28519_figure.png|800]]

- **arXiv**: [2612.28519](https://arxiv.org/abs/2612.28519)
- **PDF**: https://arxiv.org/pdf/2612.28519
- **详细分析**: [[20_Research/Papers/世界模型/CoWM_Budget-Adaptive_Latent_Planning_with_Action-Coherent_World_Model|CoWM: Budget-Adaptive Latent Planning with Action-Coherent World Model]]
- **作者**: Xin Wen, Jiahua Ma, Wangxin Liu, Ruimao Zhang
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: Agent, WorldModel

#### 研究背景与动机

《CoWM: Budget-Adaptive Latent Planning with Action-Coherent World Model》归入 世界模型、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

JEPA-based world models have emerged as a promising approach to visual planning by learning environment dynamics in latent space. However, translating predicted dynamics into control actions often relies on computationally expensive online planning, such as Model Predictive Control (MPC), limiting their applicability on resource-constrained platforms. In this work, we propose CoWM, a lightweight action-coherent world model that enables budget-adaptive planning by replacing iterative proposal-distribution optimization with learned action proposal generation and parallel future evaluation. CoWM integrates a flow-matching-based Action Head and an action-conditioned Latent Head within a shared diffusion transformer (DiT), promoting compatibility between generated actions and their predicted futures through shared representations and estimated-action inputs during training. To accommodate varying computational budgets, CoWM introduces a budget-adaptive inference framework with three modes, namely CoWM-Prediction for direct action execution, CoWM-Selection for parallel proposal evaluation and selection, and CoWM-Refinement for bounded gradient-based refinement. This framework enables flexible latency-quality trade-offs without retraining. We evaluate CoWM on eight visual-control tasks across four computing platforms. On the standard benchmark, CoWM-Selection achieves a mean success rate of 98.25% with only 10.65M parameters, while delivering a 2.87-9.23x speedup over LeFlow in decision latency across all four platforms.

</details>

---

### [[20_Research/Papers/具身智能/Spike-guided_Distillation_Enables_Energy-Efficient_Multimodal_Reasoning|Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning]]

![[assets/2612.28168_figure.png|800]]

- **arXiv**: [2612.28168](https://arxiv.org/abs/2612.28168)
- **PDF**: https://arxiv.org/pdf/2612.28168
- **详细分析**: [[20_Research/Papers/具身智能/Spike-guided_Distillation_Enables_Energy-Efficient_Multimodal_Reasoning|Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning]]
- **作者**: Zinan Liu, Soumyaratna Debnath, Zhaolin Men, Lin Wang
- **cs 子类**: cs.CV, cs.LG, cs.NE
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 1.2（加权：具身智能 0.6，大模型 0.4，机器人 0.2）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning》归入 具身智能、大模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OK-VQA, VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Artificial intelligence has achieved remarkable progress in multimodal understanding through large Vision-Language Models (VLMs), which map visual and linguistic concepts into shared, continuous semantic spaces. However, the immense computational cost of the dense, synchronous matrix multiplications underlying these models fundamentally restricts their deployment in real-time, resource-constrained environments. By contrast, biological nervous systems process complex sensory streams with exceptional energy efficiency using sparse, event-driven temporal spikes. While Spiking Neural Networks (SNNs) replicate this biological efficiency, bridging the representational gap between the continuous, high-dimensional embeddings of modern VLMs and the discrete temporal dynamics of SNNs remains a formidable scientific challenge. Here, we introduce SpikeVLM, an end-to-end spike-guided knowledge distillation framework that translates continuous multimodal representations into a compact, event-driven spiking architecture. By stabilizing temporal spiking dynamics across hierarchical layers and explicitly aligning temporally aggregated spike tokens with the visual and linguistic manifolds of a teacher model, our framework enables SNNs to achieve complex, cross-modal reasoning. Evaluated across diverse static and neuromorphic benchmarks, SpikeVLM retains up to 92.5% of the continuous model's reasoning performance while operating entirely on sparse synaptic events. This structural shift requires only 4.6% of the original model parameters and reduces energy consumption by 84.3%, providing a scalable pathway for integrating highly capable, energy-efficient neuromorphic perception into embodied AI and edge robotics.

</details>

---

### [[20_Research/Papers/具身智能/KART_Key-Value_Adapter_for_Rig_Transfer_to_Generalize_a_Driving_VLA_Across_Vehicle_Platforms|KART: Key-Value Adapter for Rig Transfer to Generalize a Driving VLA Across Vehicle Platforms]]

![[assets/2612.28003_figure.png|800]]

- **arXiv**: [2612.28003](https://arxiv.org/abs/2612.28003)
- **PDF**: https://arxiv.org/pdf/2612.28003
- **详细分析**: [[20_Research/Papers/具身智能/KART_Key-Value_Adapter_for_Rig_Transfer_to_Generalize_a_Driving_VLA_Across_Vehicle_Platforms|KART: Key-Value Adapter for Rig Transfer to Generalize a Driving VLA Across Vehicle Platforms]]
- **作者**: HyunSeo Jang, Seung-Hyun Kong
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.8（加权：具身智能 1.5，机器人 0.3）
- **关联关键词**: Multimodal, ComputerVision

#### 研究背景与动机

《KART: Key-Value Adapter for Rig Transfer to Generalize a Driving VLA Across Vehicle Platforms》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AlpaSim, X-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A vision-language-action driving model on another vehicle observes the road through a different camera rig. This study investigated how much the released Alpamayo 2 Edge degrades in closed loop when only the camera rig changes, and whether it can be adapted without target-vehicle recordings. At the reported inference latency, its scene score on validation scenes decreased from 0.953 (passenger-vehicle rig) to 0.775 (truck rig) and 0.698 (bus rig). Neither image reprojection nor supervised fine-tuning improved closed-loop driving. KART, a key-value adapter for rig transfer, adds a low-rank correction to the cached keys and values read by the frozen action expert. Its 4.1M parameters learn from the model's own best samples in simulation. With another truck's recordings added, KART raised the scene score on test scenes with the truck rig from 0.670 to 0.732 and lowered the at-fault collision rate from 0.144 to 0.096. With an unseen bus rig, the scene score increased from 0.657 to 0.710. KART reduced the displacement error by 37% on held-out scenes of that truck and, trained in simulation alone with randomized rigs, by 14% on a real passenger vehicle with a different camera configuration. The released model can thus be adapted without retraining.

</details>

---

### [[20_Research/Papers/具身智能/Inside_the_Maze_Explicit_Planning_Costs_for_Navigation_Latent_World_Models|Inside the Maze: Explicit Planning Costs for Navigation Latent World Models]]

![[assets/2612.27870_figure.png|800]]

- **arXiv**: [2612.27870](https://arxiv.org/abs/2612.27870)
- **PDF**: https://arxiv.org/pdf/2612.27870
- **详细分析**: [[20_Research/Papers/具身智能/Inside_the_Maze_Explicit_Planning_Costs_for_Navigation_Latent_World_Models|Inside the Maze: Explicit Planning Costs for Navigation Latent World Models]]
- **作者**: Liuyang Bai, Xinhao Liu, Jing Zhang, Chen Feng
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型
- **相关性评分**: 1.2（加权：世界模型 1.2）
- **关联关键词**: Agent, EmbodiedAI, WorldModel

#### 研究背景与动机

《Inside the Maze: Explicit Planning Costs for Navigation Latent World Models》归入 世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Latent world models support visual planning by predicting and evaluating the consequences of candidate actions. In partially observed image-goal navigation, short imagined rollouts often end at intermediate viewpoints, whose latent similarity to the goal can misrepresent progress along the remaining route. We introduce NavLWM, a task-directed latent world model with a joint-embedding predictive architecture (JEPA). It jointly learns visual dynamics, remaining geodesic distance, and blocked-motion risk, and uses these costs to evaluate imagined action sequences. On 200 Gibson episodes, learning and planning with explicit distance costs increases arrival success from 40.5% to 62.5%. Incorporating blocked-motion prediction and its corresponding planning cost further raises success to 71.0% and reduces the blocked-action rate from 35.4% to 17.8%. Training and planning ablations further show benefits from jointly learning these costs with latent dynamics and combining them during action selection. These results establish the value of explicit costs for guiding progress through partially observed spaces.

</details>

---

### [[20_Research/Papers/世界模型/Pose-JEPA_Learning_Pose-Grounded_Representation_for_Latent_World_Models|Pose-JEPA: Learning Pose-Grounded Representation for Latent World Models]]

![[assets/2612.27869_figure.png|800]]

- **arXiv**: [2612.27869](https://arxiv.org/abs/2612.27869)
- **PDF**: https://arxiv.org/pdf/2612.27869
- **详细分析**: [[20_Research/Papers/世界模型/Pose-JEPA_Learning_Pose-Grounded_Representation_for_Latent_World_Models|Pose-JEPA: Learning Pose-Grounded Representation for Latent World Models]]
- **作者**: Kenta Ito, Hideo Saito, Masashi Hatano
- **cs 子类**: cs.CV
- **归属领域**: 世界模型
- **相关领域**: 世界模型
- **相关性评分**: 1.2（加权：世界模型 1.2）
- **关联关键词**: WorldModel, ComputerVision

#### 研究背景与动机

《Pose-JEPA: Learning Pose-Grounded Representation for Latent World Models》归入 世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning-based 3D vision has made significant progress in both camera pose estimation and novel view synthesis. While pose estimation infers the camera motion between observed views, novel view synthesis generates images from a given camera pose. Bridging these directions requires a representation that is both grounded in pose and predictive of unseen appearance. We propose Pose-JEPA, a camera-pose-conditioned latent world model that unifies relative camera pose estimation and novel view prediction. Given a context image and a relative 6-DoF camera pose, Pose-JEPA predicts the latent representation of the target view. By shaping the representation with pose-grounding objectives, the correct relative camera pose becomes identifiable through latent-space search without an explicit pose head or additional post-training. On WildRGB-D, Pose-JEPA achieves an AUC@30 of 87.9, outperforming two-view geometry models. The predicted latent can be decoded into a target-view image and a depth map given a relative camera motion. These results demonstrate that a single pose-grounded latent dynamics model supports both inverse camera pose estimation and forward prediction of unseen views.

</details>

---

### [[20_Research/Papers/具身智能/Improving_Generalist_Policies_via_Contrastive_Flow_at_Test-Time|Improving Generalist Policies via Contrastive Flow at Test-Time]]

![[assets/2612.27445_figure.png|800]]

- **arXiv**: [2612.27445](https://arxiv.org/abs/2612.27445)
- **PDF**: https://arxiv.org/pdf/2612.27445
- **详细分析**: [[20_Research/Papers/具身智能/Improving_Generalist_Policies_via_Contrastive_Flow_at_Test-Time|Improving Generalist Policies via Contrastive Flow at Test-Time]]
- **作者**: Dwip Dalal, Chahit Jain, Aditya Potnis, Paul Pamichev, Yanlin Chen, Svetlana Lazebnik, Unnat Jain
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Improving Generalist Policies via Contrastive Flow at Test-Time》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-World, StarVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalist robot policies often generate actions that follow the action distribution learned in the training scenes, even when the current observation differs. We make an interesting observation: such a policy already localizes the action-relevant visual regions in its text-to-vision attention, yet the generated actions remain under-conditioned on those regions. To ground the actions in these regions, we propose ContrastFlow, a test-time method that needs no additional training and no auxiliary models. ContrastFlow masks the attended visual tokens to obtain a negative reference from the policy itself, and amplifies the contrast between the velocity predictions with and without those tokens during flow integration. We show that ContrastFlow substantially improves the vision-language-action model $π_{0.5}$ and the world action model Cosmos3 on the out-of-distribution tests of LIBERO-PRO and the 120 tasks of RoboLab in simulation. In real-world evaluations across four fine-grained manipulation tasks, our method improves the performance of five models ($π_{0.5}$, MolmoAct2, Anchor-Align, Cosmos3-Edge, and Qwen-GR00T) spanning three architectures while incurring minimal inference overhead. We further show, through a detailed analysis, that ContrastFlow shifts action plans toward the target and reduces their variance by about half. Project Page: contrastflow.github.io

</details>

---
