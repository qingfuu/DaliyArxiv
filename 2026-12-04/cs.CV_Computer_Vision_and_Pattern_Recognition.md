# cs.CV | Computer Vision and Pattern Recognition | 2026-12-04

#arxiv #ComputerScience

**论文数**: 20

### [[20_Research/Papers/具身智能/DexNDF_Object-Aware_Geometric_Dexterous_Hand_Priors|DexNDF: Object-Aware Geometric Dexterous Hand Priors]]

![[assets/2612.06306_figure.png|800]]

- **arXiv**: [2612.06306](https://arxiv.org/abs/2612.06306)
- **PDF**: https://arxiv.org/pdf/2612.06306
- **详细分析**: [[20_Research/Papers/具身智能/DexNDF_Object-Aware_Geometric_Dexterous_Hand_Priors|DexNDF: Object-Aware Geometric Dexterous Hand Priors]]
- **作者**: Zuhao Liu, Tolga Birdal
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《DexNDF: Object-Aware Geometric Dexterous Hand Priors》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field. We represent revolute joints on a product of circles via our TorusHand. Through embodiment-specific embeddings, object-aware grasp pooling, and negative sampling, we learn a shared conditional field, which is formulated as an energy-based model, that connects distance-field gradients to the Riemannian score, yielding a score direction supervision alongside distance regression. Our novel stochastic tempered geodesic projection unifies denoising and sampling. To zero-shot generalize to unseen hands, we train only a lightweight adapter using kinematic correspondences, requiring no target-hand interaction data. Over six training embodiments and one unseen hand, we demonstrate improved denoising and manipulation performance across pose denoising, pose generation, dexterous grasping, RL-based imitation learning, and model predictive control.

</details>

---

### [[20_Research/Papers/机器人/Cluster-Robust_Information_Fusion_for_RGB-D_Gaussian_Splatting_SLAM_in_Degenerate_Scenes|Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes]]

![[assets/2612.06255_figure.png|800]]

- **arXiv**: [2612.06255](https://arxiv.org/abs/2612.06255)
- **PDF**: https://arxiv.org/pdf/2612.06255
- **详细分析**: [[20_Research/Papers/机器人/Cluster-Robust_Information_Fusion_for_RGB-D_Gaussian_Splatting_SLAM_in_Degenerate_Scenes|Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes]]
- **作者**: Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: ComputerVision

#### 研究背景与动机

《Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Despite its ability to generate photorealistic scene reconstructions, 3D Gaussian Splatting (3DGS) SLAM still faces challenges in reliable camera tracking in scenes with limited texture or poor geometric structure. Recent approaches address degeneracies through Hessian analysis and additional constraints. However, the Hessian reflects how strongly measurements constrain the solution, not necessarily how reliable those constraints are, and may become overconfident when residuals share common errors. We propose CR-GS SLAM, a joint tracker that estimates the camera pose through a Gauss-Newton optimization over robust G-ICP residuals, a map-to-frame photometric term, and a constant-velocity motion prior. Instead of trusting each term's Hessian, we correct its information using a cluster-robust sandwich estimator over image tiles, reducing confidence along directions affected by correlated residuals. Errors shared by the whole frame, which may escape tile statistics, are addressed through innovation tests between the registration estimates and the motion prior. As a result, each source of information contributes constraints according to its estimated directional reliability. Experiments on TUM RGB-D and OpenLORIS datasets show lower ATE RMSE in structureless and self-similar environments compared with several state-of-the-art methods. On OpenLORIS corridors, our method achieves the lowest error among the evaluated methods, with up to 69% reduction compared with GS-ICP SLAM, and 21% compared with Spectral GS-SLAM. The corrected information also reduces the average normalized estimation error squared (ANEES) by approximately a factor of 2.3, while running at 27 FPS on a laptop GPU.

</details>

---

### [[20_Research/Papers/机器人/WAX_Grounding_World-Action_Representation_for_Cross-Embodiment_Robot_Learning|WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning]]

![[assets/2612.06185_figure.png|800]]

- **arXiv**: [2612.06185](https://arxiv.org/abs/2612.06185)
- **PDF**: https://arxiv.org/pdf/2612.06185
- **详细分析**: [[20_Research/Papers/机器人/WAX_Grounding_World-Action_Representation_for_Cross-Embodiment_Robot_Learning|WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning]]
- **作者**: Zhihao Sun, Xinjiang Wang, Yujian Hu, Liu Liu, Yuhan Guo, Haoyi Jiang, Xia Chen, Taojun Ding, Zhizhong Su, Yu-Gang Jiang, Zuxuan Wu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Cross-embodiment learning enables robot models to benefit from a broader range of manipulation experience from humans and diverse robots. However, differences in action spaces and motion patterns make it challenging to learn shared representations across embodiments. Grounding shared world-action representations therefore requires establishing comparable motion semantics while accounting for embodiment-related differences in visual dynamics. We present WAX, a world-action model that grounds shared action representations in task-space motion and dynamics learning in visual context. For action grounding, a staged training procedure first learns shared end-effector motion from human and robot data, then introduces embodiment-specific joint supervision during adaptation while retaining task-space supervision. For dynamics grounding, a compact visual context representation conditions future video prediction on motion trends and embodiment-related motion patterns. Directed video-to-action attention further makes predicted future features available for action generation. We train WAX on about 10,000 hours of human data and only 250 hours of robot data. Evaluations on diverse benchmarks demonstrate its effectiveness across gripper and dexterous-hand manipulation. Comprehensive ablations demonstrate the benefits of grounding dynamics learning in visual context and action representations in shared task-space motion, and validate the staged training design.

</details>

---

### [[20_Research/Papers/具身智能/PlanSimArt_Image-Grounded_Structural_Planning_with_a_Multimodal_Large_Language_Model_for_Simulation-Ready_Articulated_Asset_Generation|PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation]]

![[assets/2612.06124_figure.png|800]]

- **arXiv**: [2612.06124](https://arxiv.org/abs/2612.06124)
- **PDF**: https://arxiv.org/pdf/2612.06124
- **详细分析**: [[20_Research/Papers/具身智能/PlanSimArt_Image-Grounded_Structural_Planning_with_a_Multimodal_Large_Language_Model_for_Simulation-Ready_Articulated_Asset_Generation|PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation]]
- **作者**: Xiaoye Wang, Yang Miao, Runyi Yang, Letian Shi, Deheng Zhang, Lei Sun, Luc Van Gool, Danda Pani Paudel
- **cs 子类**: cs.CV
- **归属领域**: 大模型
- **相关领域**: 大模型, 具身智能, 机器人
- **相关性评分**: 1.7（加权：具身智能 0.3，大模型 1.2，机器人 0.2）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation》归入 大模型、具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PartNet, PhysXNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Simulation-ready articulated assets require more than visible surfaces: part decomposition, kinematic structure, and physical properties must all be inferred from a single partial view. We observe that an object's structure can be specified far more coarsely than its geometry, and propose PlanSimArt, which first plans an articulated object and then decodes its geometry under that plan. A multimodal large language model produces an explicit structural plan, comprising part semantics, 3D part layouts, image-space part grounding, joint parameters, and physical attributes. A query-based decoder aggregates contextual representations from the full multimodal conversation with dense image features, enabling parallel prediction of whole-object geometry codes. Since an accurate plan can become a shortcut that allows the geometry decoder to bypass visual evidence, we introduce structural-context corruption during training and supervise decoded shapes with input silhouettes, keeping geometry grounded in visual evidence. The planned layout and decoded shape then condition part synthesis and kinematic assembly, yielding assets directly exportable to URDF and MJCF. On 1,310 objects from PhysXNet and PhysX-Mobility, PlanSimArt achieves the best geometric fidelity and 3D part-layout accuracy among existing methods while remaining competitive in physical-attribute prediction, with roughly $5\times$ less training compute and a $20\times$ faster structured-prediction stage than the strongest prior approach. Its image-space grounding further enables a fully automatic pipeline with negligible loss in quality, and the generated assets support robotic manipulation in reconstructed scenes.

</details>

---

### [[20_Research/Papers/具身智能/Next-WAM_Any-to-any_World_Action_Model_for_Robotic_Manipulation|Next-WAM: Any-to-any World Action Model for Robotic Manipulation]]

![[assets/2612.05971_figure.png|800]]

- **arXiv**: [2612.05971](https://arxiv.org/abs/2612.05971)
- **PDF**: https://arxiv.org/pdf/2612.05971
- **详细分析**: [[20_Research/Papers/具身智能/Next-WAM_Any-to-any_World_Action_Model_for_Robotic_Manipulation|Next-WAM: Any-to-any World Action Model for Robotic Manipulation]]
- **作者**: Dongming Wu, Xilin He, Yijia Fan, Hangjian Ye, Jiaxu Wang, Ryan Ji, Shuo Jiang, Runwei Guan, Peiwen Sun, Fei Zhou, Chuang Yu, Mingxing Wen...
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.6（加权：具身智能 2.4，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Next-WAM: Any-to-any World Action Model for Robotic Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：BagelVLA, CoT-VLA, LingBot-VLA, OneTwoVLA, OpenVLA, RynnVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. Nevertheless, both paradigms struggle to jointly reason over task intent, forecast visual outcomes, and output precise actions. In this work, we introduce Next-WAM, an any-to-any World-Action Model that unifies these capabilities within a single multimodal framework. Built upon a Mixture-of-Transformers (MoT) architecture, our model consists of understanding, generation, and action experts with disjoint parameters and structured joint attention. It fuses modality-specific encodings while enabling cross-modal information exchange. Powered by this design, Next-WAM consumes visual history, produces subtask text as control guidance, predicts future observations, and outputs continuous action chunks. Notably, by masking future-image latents from the action attention stream, Next-WAM leverages visual prediction to supervise control representations, without needing to generate future images at action inference time. Trained without extra embodied pretraining, Next-WAM attains 98.4\% success on LIBERO and 72.5\% on LIBERO-Plus, outperforming Fast-WAM by 0.8\% and 21.0\%, respectively. Real-robot experiments further validate Next-WAM's capacity to reason from task instructions for manipulation. Source code and checkpoints will be made public.

</details>

---

### [[20_Research/Papers/强化学习/The_Camera_Changes_the_Image,_Not_the_Physics_Learning_Robot_Policies_from_View-Independent_Consequences|The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences]]

![[assets/2612.05956_figure.png|800]]

- **arXiv**: [2612.05956](https://arxiv.org/abs/2612.05956)
- **PDF**: https://arxiv.org/pdf/2612.05956
- **详细分析**: [[20_Research/Papers/强化学习/The_Camera_Changes_the_Image,_Not_the_Physics_Learning_Robot_Policies_from_View-Independent_Consequences|The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences]]
- **作者**: Tuan Van Vo, Anamika J H, Ian Reid
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型
- **相关性评分**: 1.6（加权：具身智能 0.3，世界模型 0.2，机器人 1.1）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences》归入 机器人、具身智能、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Move the camera away from its training view, and a robot policy often fails, although the task has not changed. The move changes what the policy sees, not what its actions do to the scene. Existing methods treat this failure as a problem of perception. They imitate rendered views, re-render the test image, or align features and actions across views or with 3D geometry, but none judges whether the policy's own action is still correct under a novel view. Our key idea is to judge actions by the consequence of an action, i.e. what it does to the scene, which is the same from every view. Surprisingly, we observe that an action-conditioned video world model trained only on canonical views still predicts this consequence faithfully under novel views, so its predictions can supervise the policy under views the model has never seen. We propose ViCoL. A Consequence Teacher pools these predictions across cameras into a view-independent consequence, and a Consequence Critic learns to predict it from the state and action alone. The frozen critic judges each proposed action by its consequence, and the policy learns to produce the demonstrated consequence from two training views of the same state. Only the policy runs at test time. On 24 RoboCasa tasks, ViCoL makes Diffusion Policy, $π_0$ and GR00T N1.6 more robust to novel views than imitation on the same training views, without losing canonical success. ViCoL also outperforms prior methods built for camera changes under novel views. On a real robot, it raises success several-fold on three challenging multi-step tasks, with a moved or shaking camera. Beyond camera changes, it also raises success under all seven perturbation types of LIBERO-Plus. Our analysis shows that ViCoL keeps actions consistent across views. These results suggest that policies become more robust to novel views when they learn what their actions do, not how the scene looks.

</details>

---

### [[20_Research/Papers/世界模型/Cosmos_as_a_Few-Shot_Robot_Learner|Cosmos as a Few-Shot Robot Learner]]

![[assets/2612.05803_first_page.png|800]]

- **arXiv**: [2612.05803](https://arxiv.org/abs/2612.05803)
- **PDF**: https://arxiv.org/pdf/2612.05803
- **详细分析**: [[20_Research/Papers/世界模型/Cosmos_as_a_Few-Shot_Robot_Learner|Cosmos as a Few-Shot Robot Learner]]
- **作者**: Zhuoyang Chen, Jiahang Cao, Hanzhong Guo, Qihao Zheng, Chunfeng Song, Ping Luo, Andrew F. Luo
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型
- **相关性评分**: 1.6（加权：具身智能 0.3，世界模型 0.2，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Cosmos as a Few-Shot Robot Learner》归入 机器人、具身智能、世界模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ImageNet, MetaWorld, ResNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Pretrained world models offer a potential foundation for data-efficient robot learning, yet the best way to extract useful representations for control is unclear. We investigate Cosmos3-Nano-16B as a few-shot robot learner, freezing its weights and training only a lightweight behavior-cloning head. We evaluate ten tasks across MetaWorld, Franka Kitchen, and Adroit with 5, 10, or 25 demonstrations per task. Control performance depends strongly on readout location, denoising stage, and robot-state conditioning. Understanding features from middle layers outperform final-layer features on MetaWorld and Kitchen; generation features extracted early in denoising outperform later readouts across all benchmarks in the stateless setting. State conditioning further improves MetaWorld performance, with benefits varying across benchmarks. Selected readouts are competitive with R3M at five demonstrations but lag at larger budgets. These findings motivate a broader goal for world models: learning generalizable world representations that serve as a reusable foundation for rapid adaptation across tasks and environments.

</details>

---

### [[20_Research/Papers/具身智能/When_Does_a_Small_VLA_Pay_Off_A_Controlled_Study_of_SmolVLA_and_Diffusion_Policy_on_PushT|When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT]]

![[assets/2612.05650_figure.png|800]]

- **arXiv**: [2612.05650](https://arxiv.org/abs/2612.05650)
- **PDF**: https://arxiv.org/pdf/2612.05650
- **详细分析**: [[20_Research/Papers/具身智能/When_Does_a_Small_VLA_Pay_Off_A_Controlled_Study_of_SmolVLA_and_Diffusion_Policy_on_PushT|When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT]]
- **作者**: Aniello Raffaele Patrone
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, ResNet, SmolVLA, U-Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU. We compare SmolVLA (450M parameters) with Diffusion Policy trained from scratch on PushT, using 100 evaluation episodes on fixed start positions, three training seeds for every headline configuration and paired significance tests. The answer depends on what is held equal and on how each method is configured. At equal training steps SmolVLA wins clearly (42% vs. 10% success) and needs fewer demonstrations. Its default recipe, however, keeps the vision encoder frozen: it collapses under pixel noise and without its training instruction, and at equal training compute Diffusion Policy matches it. Adapting only the vision encoder makes SmolVLA the most accurate and most robust policy in our study (68% success, 54-61% under perturbations) and at least as good as Diffusion Policy at equal compute. Conversely, Diffusion Policy's apparent inference cost disappears with a 10-step DDIM sampler (212 ms per action chunk on a laptop GPU). We release code, configurations and per-episode results.

</details>

---

### [[20_Research/Papers/具身智能/One_Memory,_Three_Interfaces_Aligned_Latent_Codes_for_Shared_World_Memory_and_the_Capacity-Interference_Limit|One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit]]

![[assets/2612.05638_figure.png|800]]

- **arXiv**: [2612.05638](https://arxiv.org/abs/2612.05638)
- **PDF**: https://arxiv.org/pdf/2612.05638
- **详细分析**: [[20_Research/Papers/具身智能/One_Memory,_Three_Interfaces_Aligned_Latent_Codes_for_Shared_World_Memory_and_the_Capacity-Interference_Limit|One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit]]
- **作者**: Haoxuan Jia, Yang Liu, Yingguang Yang, Feiyu Han, Shang Luo, Kefu Xu, Congjing Ran, Bin Chong
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 机器人, 强化学习
- **相关性评分**: 1.42（加权：具身智能 0.6，强化学习 0.16，世界模型 0.36，机器人 0.3）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit》归入 具身智能、世界模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models now keep persistent, geometry-consistent latent memory, but each consumer rebuilds its own copy: a latent cache for video generation, a rendered snapshot for language queries, a token bank for action policies. The same opened drawer is stored three times, and the copies can disagree. Recent "unified" models share a backbone, attention or an action vocabulary, not the memory itself. We propose BindGram, an alignment representation that makes one latent memory readable and writable by a generative, a language-query and an action interface while every backbone stays frozen. The test is cross-interface transfer: memory written through one interface must be read correctly through another. Two results delimit when this is possible. A capacity-interference lower bound shows that below a critical code budget no encoder can drive all three interface distortions to zero; interference is moved, never removed. A transfer bound shows that cross-interface error is at most the adapter's Lipschitz constant times the write-alignment residual, and is tight. In a controlled synthetic domain, constraining the write side raises cross-interface consistency from chance to 0.94, while an unconstrained shared store reaches only 0.43. We also evaluate on embodied generation, question answering and manipulation benchmarks.

</details>

---

### [[20_Research/Papers/具身智能/CLOSURE-VLA_Narrow_Visual_States_for_Efficient_Robot_Policies|CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies]]

![[assets/2612.05230_figure.png|800]]

- **arXiv**: [2612.05230](https://arxiv.org/abs/2612.05230)
- **PDF**: https://arxiv.org/pdf/2612.05230
- **详细分析**: [[20_Research/Papers/具身智能/CLOSURE-VLA_Narrow_Visual_States_for_Efficient_Robot_Policies|CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies]]
- **作者**: Youwen Xu, Yunjie Tan, Rongxiang Zeng, Jing Guo, Zhijian Wu, Zhiyu Zhang, Yixian Li
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：APS-VLA, AdaVLA, BehaviorVLA, CLOSURE-VLA, CogVLA, FastVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot policies run hundreds of visual positions at full width each time they predict an action. CLOSURE-VLA allocates full-width computation and attention access separately. After a shared prefix, 64 visual positions stay wide and the other 448 carry independently updated 128-dimensional states at their original positions. We freeze the backbone and fit the narrow pathway on demonstrations using student-path readouts on OpenVLA-OFT, prefix key/value targets on flow policies, and action supervision on both. On OpenVLA-OFT, CLOSURE reaches 96.35% average LIBERO success versus 96.95% for dense, with a 1.91x decoder-trunk and 1.34x full-policy speedup. Against matched-prefix dense, full-policy speedups average 1.30x on $π_0$ and 1.31x on $π_{0.5}$. Success is 89.90% and 96.30%, compared with 93.10% and 96.75% for the native dense policies. On 400 paired $π_0$ starts, CLOSURE solves 362 episodes and spatial-PCA deletion at K88 solves 262. Their full-policy median latencies differ by at most 0.55 ms per suite on an A800. On $π_{0.5}$, CLOSURE solves 390/400 starts versus 341/400 for spatial-PCA deletion at K80, at an extra 7.47-7.94 ms per query.

</details>

---

### [[20_Research/Papers/大模型/MotionRelay_Real-Time_Generation_and_Continuous_Execution_of_Long-Horizon_Humanoid_Motions|MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions]]

![[assets/2612.05191_figure.png|800]]

- **arXiv**: [2612.05191](https://arxiv.org/abs/2612.05191)
- **PDF**: https://arxiv.org/pdf/2612.05191
- **详细分析**: [[20_Research/Papers/大模型/MotionRelay_Real-Time_Generation_and_Continuous_Execution_of_Long-Horizon_Humanoid_Motions|MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions]]
- **作者**: Yuwei Gui, Shuai Yuan, Siyuan Meng, Wenhao Cui, Ruibing Hou, Bingpeng Ma, Shiguang Shan
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.9（加权：具身智能 1.5，大模型 0.1，机器人 1.3）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions》归入 具身智能、机器人、大模型 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent advances in multimodal motion generation and whole-body control have enabled humanoid robots to perform expressive motions conditioned on text or music. However, generating an entire reference trajectory before execution delays motion onset and prevents the robot from responding to new commands mid-motion. Generating reference segments concurrently with tracking reduces startup latency, but each segment must arrive before the execution buffer runs out and continue smoothly from already committed frames. We present MotionRelay, an online framework that coordinates concurrent motion generation and whole-body tracking across segment boundaries and command switches. Its Execution-Aligned Relay synchronizes newly generated segments with the advancing execution timeline while preserving committed frames. Variable-prefix training promotes coherent continuation, and four-step flow distillation enables low-latency synthesis. In simulation, MotionRelay substantially reduces boundary discontinuities at segment boundaries while maintaining motion quality and tracking stability. On a physical Unitree G1 humanoid, MotionRelay enables smooth motion transitions in response to real-time text commands and uninterrupted tracking of minute-long music-driven performance.

</details>

---

### [[20_Research/Papers/具身智能/JPT-Pruner_Joint_Patch-Token_Pruning_for_Vision-Language-Action_Models|JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models]]

![[assets/2612.05108_figure.png|800]]

- **arXiv**: [2612.05108](https://arxiv.org/abs/2612.05108)
- **PDF**: https://arxiv.org/pdf/2612.05108
- **详细分析**: [[20_Research/Papers/具身智能/JPT-Pruner_Joint_Patch-Token_Pruning_for_Vision-Language-Action_Models|JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models]]
- **作者**: Zhengxin Li, Chongzhen Tian, Hui Yuan, Longyue Qian, Tao Zhou, Jinglin Zhang
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，大模型 0.3，机器人 0.2）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models》归入 具身智能、大模型、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, Real-World, SpecPrune-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Visual pruning in vision-language-action (VLA) models faces a trade-off: pruning patches before the visual encoder (VE) reduces encoding cost but causes information loss, whereas pruning tokens before the large language model (LLM) better preserves task performance but leaves VE computation unchanged. To balance these trade-offs, we propose JPT-Pruner, a training-free framework that jointly prunes patches before the VE and tokens before the LLM using independent retention budgets, without modifying the VLA architecture. Specifically, we use the LLM attention maps from the previous observation to predict the patch and token importance maps of the current observation through inter-observation visual matching. The predicted importance maps guide both patch and token pruning without extra full-token inference passes. On four LIBERO suites with $π_{0.5}$, JPT-Pruner (token-only) saves 51.73% of average per-episode FLOPs with a success rate (SR) drop of only 0.02 percentage points; JPT-Pruner (patch-only) achieves the lowest VE cost; and JPT-Pruner (joint) nearly halves the unpruned model's VE cost with an SR drop of 0.40 percentage points. Latency measurements confirm full-pipeline speedups. Further evaluations on OpenVLA-OFT and a real robotic platform support the applicability of our method across models and in real-world settings. Code will be publicly released.

</details>

---

### [[20_Research/Papers/世界模型/Seoul_World_Model_2_Agentic_Simulation_of_a_Real_City_from_Ground_to_Sky|Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky]]

![[assets/2612.05086_figure.png|800]]

- **arXiv**: [2612.05086](https://arxiv.org/abs/2612.05086)
- **PDF**: https://arxiv.org/pdf/2612.05086
- **详细分析**: [[20_Research/Papers/世界模型/Seoul_World_Model_2_Agentic_Simulation_of_a_Real_City_from_Ground_to_Sky|Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky]]
- **作者**: Geon Yeong Park, Gayoung Lee, Jungho Lee, Minhyeok Heo, Minkyung Kwon, Hyunwook Choi, Junho Kim, Jong Chul Ye, Sujung Kim, Jin-Hwa Kim
- **cs 子类**: cs.CV, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: WorldModel, ComputerVision

#### 研究背景与动机

《Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky》归入 世界模型、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AlayaWorld, ChatSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to observe it. A flood spreading across a district is best seen from above; a tree falling onto a street, from the ground. A recent real-city world model, Seoul World Model (SWM1), renders long-range videos across Seoul from retrieved street-view images, but it leaves these decisions to user-specified text prompts and camera paths, and it observes the city only from street level. To mitigate these limitations, we present Seoul World Model 2 (SWM2), an agentic world simulator that makes these decisions from a natural-language query and observes the city from street level to aerial views. Its agentic workflow derives scenario constraints from terrain, building, and other geospatial records, and plans a camera route at the altitude the scenario calls for. It then edits the retrieved references into a simulation draft that shows the scenario's extent and progression while preserving the surrounding cityscape, and the world model synthesizes the dynamics between these states. To observe the city from above, we synthesize flight videos from sparse aerial panoramas. The world model is trained jointly on aerial and street-level videos, with camera motion normalized to a shared scale so that the same camera control applies at both altitudes. SWM2 reduces street-level FVD by 27.3% and aerial camera error by 65.9% relative to SWM1. It also achieves the best simulation performance among the evaluated video world models and video editing models.

</details>

---

### [[20_Research/Papers/具身智能/PEACH_Grasping_Fast,_Accelerating_Objects_with_a_VLA_and_High-Speed_Vision|PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision]]

![[assets/2612.05027_first_page.png|800]]

- **arXiv**: [2612.05027](https://arxiv.org/abs/2612.05027)
- **PDF**: https://arxiv.org/pdf/2612.05027
- **详细分析**: [[20_Research/Papers/具身智能/PEACH_Grasping_Fast,_Accelerating_Objects_with_a_VLA_and_High-Speed_Vision|PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision]]
- **作者**: Taiga Ohbe, Taku Senoo, Atsushi Konno
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.5（加权：具身智能 3，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：DSDyn-VLA, DynamicVLA, ForeTime-VLA, Leap-VLA, ReflexVLA, ResNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models have recently been applied to moving objects, but they have mostly been evaluated at up to about 1 m/s, and faster objects have mainly been struck or caught in flight, which tolerates larger errors than grasping. Prior work reduces or compensates for inference latency; we hypothesize that perception remains the bottleneck: (H1) explicitly estimating the object's motion, which most VLAs and world action models (WAMs) lack, lets a policy match it despite latency, and (H2) high-rate observations fed directly to action generation keep this estimate fresh for fast, accelerating objects. Here, we propose PEACH: Perception-Enhanced Agile Control of VLAs with High-Speed Vision. It augments a pretrained VLA with a lightweight fast module that reads high-speed vision at hundreds of fps and encodes the object's motion state into a motion feature, and with an asynchronous flow-matching action expert that updates action chunks at about 100 Hz. In preliminary simulation experiments on conveyor grasping at 0.1-1.8 m/s and up to 2.5 m/s$^2$, PEACH outperforms all eight VLA and WAM baselines in every condition and at every speed, reaching 86.9% at constant speed versus 15.0% for the strongest baseline. Removing the motion feature reduces success to 11.7% (H1), and under acceleration, success falls from 88-89% at 250-500 fps to 72-74% at 50-100 fps (H2). We further plan to validate PEACH with a real robot arm and conveyor.

</details>

---

### [[20_Research/Papers/机器人/ToolCraft_Learning_State-Changing_Manipulation_Skills_For_Robotic_Tool_Use|ToolCraft: Learning State-Changing Manipulation Skills For Robotic Tool Use]]

![[assets/2612.04995_figure.png|800]]

- **arXiv**: [2612.04995](https://arxiv.org/abs/2612.04995)
- **PDF**: https://arxiv.org/pdf/2612.04995
- **详细分析**: [[20_Research/Papers/机器人/ToolCraft_Learning_State-Changing_Manipulation_Skills_For_Robotic_Tool_Use|ToolCraft: Learning State-Changing Manipulation Skills For Robotic Tool Use]]
- **作者**: Priyanka Mandikal, Shivin Dass, Roberto Martín-Martín, Kristen Grauman
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《ToolCraft: Learning State-Changing Manipulation Skills For Robotic Tool Use》归入 机器人、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：RoboToolBench, ToolCraftBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Tool use is a long-standing challenge in robotics: tasks such as slicing, peeling, and mashing require robots to repeatedly transform objects while adapting to their geometry and material properties. Humans acquire such skills by observing others, reusing familiar movement patterns, and refining them through interaction. Inspired by seminal work in developmental psychology on repeated motor patterns in tool use, we model these behaviors as reusable motion primitives, factorizing them into where to act and how to interact. We introduce ToolCraft, which extracts these primitives from long-horizon demonstrations, organizes them in a compact skill space, and learns representative skill modes. At deployment, these modes support coarse-to-fine exploration on novel objects. We further introduce ToolCraftBench, a physics-based simulation benchmark for repeated tool-mediated object state changes. Across simulation experiments, ToolCraft outperforms monolithic trajectory imitation and fixed-primitive baselines, generalizes across action locations and novel tool geometries, and adapts to unseen objects with few interactions. Real-robot experiments further demonstrate that imperfect primitives recovered from human videos can initialize the skill space and be refined through interaction. These results support learned, reusable tool-use primitives as a data-efficient representation for object state change tasks. Project page: https://vision.cs.utexas.edu/projects/toolcraft

</details>

---

### [[20_Research/Papers/强化学习/GRIPWorld_Interaction-Aware_Robot_World_Modeling_with_Single-Pass_Geometric_Guidance|GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance]]

![[assets/2612.04926_figure.png|800]]

- **arXiv**: [2612.04926](https://arxiv.org/abs/2612.04926)
- **PDF**: https://arxiv.org/pdf/2612.04926
- **详细分析**: [[20_Research/Papers/强化学习/GRIPWorld_Interaction-Aware_Robot_World_Modeling_with_Single-Pass_Geometric_Guidance|GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance]]
- **作者**: Bin Han, Zhexin Zhang, Zhixin Wu, Yangyang Xu, Jun Yu
- **cs 子类**: cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 世界模型, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.3，世界模型 0.4，机器人 1.1）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance》归入 机器人、世界模型、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、世界模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Ctrl-World, DeltaWorld, DepthWorld, GRIPWorld, GigaWorld, IRASim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning. However, RGB-centric prediction learns spatial structure implicitly, while explicit geometry generation introduces additional denoising, and scene-wide objectives do not explicitly prioritize manipulation-critical regions. To address these challenges, we propose GRIPWorld, an interaction-aware robot world model with single-pass geometric guidance. An action-conditioned depth-prediction branch learns future scene structure and provides intermediate features in a single forward pass per prediction window, guiding RGB denoising without sampling a complete future-depth sequence. Targeted interaction-region supervision further shapes these conditioning features to retain manipulation-relevant local information. Experiments demonstrate improved visual fidelity, spatial consistency, and local interaction quality in predicted robot videos. Real-world experiments further demonstrate the model's utility for policy evaluation and policy improvement through synthetic data augmentation.

</details>

---

### [[20_Research/Papers/具身智能/Coarse-to-Refine_Trajectory_Self-Refinement_in_Single_Autoregressive_Pass_for_Driving_VLA|Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA]]

![[assets/2612.04922_figure.png|800]]

- **arXiv**: [2612.04922](https://arxiv.org/abs/2612.04922)
- **PDF**: https://arxiv.org/pdf/2612.04922
- **详细分析**: [[20_Research/Papers/具身智能/Coarse-to-Refine_Trajectory_Self-Refinement_in_Single_Autoregressive_Pass_for_Driving_VLA|Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA]]
- **作者**: Canyu Chen, Yuguang Yang, Jianing Pang, Zhewen Tan, Cheng Chi, Chunyang Liu, Kehua Sheng, Linlin Yang, Xiaoyan Luo, Bo Zhang, Yan Wang, Baochang Zhang
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习
- **相关性评分**: 1.7（加权：具身智能 1.5，强化学习 0.2）
- **关联关键词**: Multimodal, Agent, RL

#### 研究背景与动机

《Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA》归入 具身智能、强化学习 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Computer Vision and Pattern Recognition 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AutoVLA, ColaVLA, ELF-VLA, IL-to-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning. While explicit test-time thinking has driven mainstream progress in Large Language Models (LLMs), how to effectively utilize reasoning in driving VLA remains unsettled. We revisit this gap through Coarse-to-Refine (C2R), a trajectory self-refinement framework for driving VLA that completes refinement in a single autoregressive pass. C2R first predicts a coarse trajectory, performs explicit reasoning over it, and then generates a refined trajectory autoregressively. We show that the refinement formulation itself drives Imitation Learning improvement while enabling Reinforcement Learning to utilize reasoning content for further optimization. C2R establishes VLA state-of-the-art performance across standard and challenging benchmarks, achieving 92.1 PDMS on NAVSIM v1, 90.4 EPDMS$^\dagger$ on NAVSIM v2, and 49.6 EPDMS on NavHard. EPDMS$^\dagger$ denotes the bug-fixed EPDMS metric released by the official repository of NAVSIM v2. Code: https://mashiroln.github.io/coarse2refine/ .

</details>

---

### [[20_Research/Papers/具身智能/Wand3D_Arm-as-Wand_Calibration_and_Canonical_3D_Lifting_for_Camera-Transferable_Robot_Manipulation|Wand3D: Arm-as-Wand Calibration and Canonical 3D Lifting for Camera-Transferable Robot Manipulation]]

![[assets/2612.04817_figure.png|800]]

- **arXiv**: [2612.04817](https://arxiv.org/abs/2612.04817)
- **PDF**: https://arxiv.org/pdf/2612.04817
- **详细分析**: [[20_Research/Papers/具身智能/Wand3D_Arm-as-Wand_Calibration_and_Canonical_3D_Lifting_for_Camera-Transferable_Robot_Manipulation|Wand3D: Arm-as-Wand Calibration and Canonical 3D Lifting for Camera-Transferable Robot Manipulation]]
- **作者**: Cheng Niu, Sheng-Jen Hsieh
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.2，机器人 1.1）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《Wand3D: Arm-as-Wand Calibration and Canonical 3D Lifting for Camera-Transferable Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：CtRNet, RLBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We study how to reuse a trained manipulation policy after its external camera is moved, without target-view demonstrations or fine-tuning. Such moves are common when workstations are reconfigured and can sharply reduce policy success even though the task remains unchanged. We propose Wand3D, in which the robot locates the camera itself through a short, task-independent arm sweep. Using the recovered pose, Wand3D aligns and fuses external and wrist observations in a canonical robot-frame grid, whose locations retain the same physical meaning across camera placements. This representation enables the trained policy to operate with unchanged parameters. In simulation on five RLBench tasks and 40 unseen camera placements, half outside the training range, Wand3D achieves 72.8% average closed-loop success, 17.6 percentage points above the strongest baseline, which receives the same estimated poses. Average success is only 0.7 points lower outside the training range. Replacing the estimated poses with ground truth changes average success by less than two points in either camera set.

</details>

---

### [[20_Research/Papers/具身智能/Look_or_Wait_Dispersion-Gated_Sensor_Acquisition_for_Driving_Vision-Language-Action_Models|Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models]]

![[assets/2612.04672_figure.png|800]]

- **arXiv**: [2612.04672](https://arxiv.org/abs/2612.04672)
- **PDF**: https://arxiv.org/pdf/2612.04672
- **详细分析**: [[20_Research/Papers/具身智能/Look_or_Wait_Dispersion-Gated_Sensor_Acquisition_for_Driving_Vision-Language-Action_Models|Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models]]
- **作者**: Cigdem Kokenoz, Alkim Domeke, Christopher Salas, Long Cheng, Mert D. Pesé, Bing Li
- **cs 子类**: cs.CV
- **归属领域**: 具身智能
- **相关领域**: 具身智能
- **相关性评分**: 1.5（加权：具身智能 1.5）
- **关联关键词**: Multimodal

#### 研究背景与动机

《Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models》归入 具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenDriveVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Driving vision-language-action (VLA) models commit to a trajectory from whatever sensors they are given, with no native signal that the stream is not enough. We ask whether that signal is already in the model: can its own sampling disagreement (dispersion, measured before acting) tell it when its sensors are insufficient, when to look or to wait, and which sensor to acquire? On a 10B driving VLA restricted to its forward camera, split-half dispersion predicts the committed plan's error across 768 held-out scenes (rho = +0.33) and, more usefully, where restoring the cameras pays: the camera gain grows from +0.58 to +1.49 m across dispersion quartiles. A calibrated threshold transfers to unseen clips, turning cameras on for 30% of frames while capturing 43% of the benefit; the same statistic drives deferral, closing 43% of the oracle risk-coverage gap; and a camera dose-response localizes the need to seeing further rather than wider: one added tele camera closes 86% of the late-horizon gap, two side cameras 34%. The loop replicates with LiDAR on a truncated-diffusion planner (NAVSIM), where dispersion beats the planner's own mode-based uncertainty, and two audits confirm the signal is information, not an order-statistics artifact. One statistic, read before acting, prices when to look, when to wait, and which sensor to turn on.

</details>

---

### [[20_Research/Papers/强化学习/InSync_Aligning_System_1_and_System_2_in_Agentic_Robotics_via_Reinforcement_Learning|InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning]]

![[assets/2612.04415_figure.png|800]]

- **arXiv**: [2612.04415](https://arxiv.org/abs/2612.04415)
- **PDF**: https://arxiv.org/pdf/2612.04415
- **详细分析**: [[20_Research/Papers/强化学习/InSync_Aligning_System_1_and_System_2_in_Agentic_Robotics_via_Reinforcement_Learning|InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning]]
- **作者**: Junwei Yu, Tsung-Han Wu, Zirui Wang, Fangzhou Zhao, Guanyou Li, Joseph E. Gonzalez, Adam Yala, David M. Chan, XuDong Wang, Trevor Darrell
- **cs 子类**: cs.CV, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能, 世界模型, 大模型
- **相关性评分**: 2.62（加权：具身智能 0.3，大模型 0.1，强化学习 0.96，世界模型 0.16，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning》归入 机器人、强化学习、具身智能 方向。该论文围绕 Computer Vision and Pattern Recognition 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：EB-Habitat。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Combining System 2 VLM planners with System 1 low-level policies is a powerful approach to agentic robotics. However, existing VLM planners often fail to track the outcomes of System 1 action execution, leading to commands that conflict with the current world state. To address this issue, we introduce InSync, the first reinforcement learning (RL) framework for agentic robotics to explicitly align System 2 planning with System 1 execution through turn-level feedback. InSync extends GRPO with a world-state verifier that provides rewards at two stages. Before execution, the verifier checks whether proposed commands account for expected state changes; after execution, it checks whether subsequent plans adapt to actual execution outcomes. The verifier is used only during training, so the planner requires no privileged world-state information at inference. Our framework supports a wide range of low-level policies, including symbolic skill executors, VLAs, and WAMs. Across EB-ALFRED and RoboLab-120, InSync consistently outperforms existing RL baselines with up to 4.5x better training efficiency than GRPO. Furthermore, InSync generalizes to unseen environments and tasks, achieving at least 1.3x higher task success and 3x fewer planning inconsistencies than prior agentic RL methods on EB-Habitat. It also transfers across low-level policies from $π_{0.5}$ to Cosmos3-Nano-Policy without further training.

</details>

---
