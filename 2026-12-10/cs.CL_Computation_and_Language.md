# cs.CL | Computation and Language | 2026-12-10

#arxiv #ComputerScience

**论文数**: 2

### [[20_Research/Papers/具身智能/FreeGround_Unifying_3D_Free-Space_and_Object_Grounding_with_Gaussian_Mixture_Models|FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models]]

![[assets/2612.14271_figure.png|800]]

- **arXiv**: [2612.14271](https://arxiv.org/abs/2612.14271)
- **PDF**: https://arxiv.org/pdf/2612.14271
- **详细分析**: [[20_Research/Papers/具身智能/FreeGround_Unifying_3D_Free-Space_and_Object_Grounding_with_Gaussian_Mixture_Models|FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models]]
- **作者**: Omar Alama, Rajesh Padgilwar, Anthony Tan, Omid Alizadeh, Sebastian Scherer, Luca Carlone
- **cs 子类**: cs.CL, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 1.25（加权：具身智能 0.6，大模型 0.35，机器人 0.3）
- **关联关键词**: LLM, EmbodiedAI, ComputerVision

#### 研究背景与动机

《FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models》归入 具身智能、大模型、机器人 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：FreeGroundQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Grounding natural language in 3D space is a key enabler for embodied intelligence, augmented reality, and other computer vision applications. Yet 3D grounding methods mostly focus on objects, and fail to ground free space and surfaces (e.g., "the space behind the sofa"), which are crucial for search, cleaning, and object placement tasks. The few methods for free-space grounding predict points in a single image, thus failing to reason beyond occlusions. We present FreeGround, a multi-modal large language model that unifies grounding of free space, surfaces, and objects in 3D from multi-view images, by predicting a 3D Gaussian mixture density over the scene. To train FreeGround, we build a scalable data generation pipeline over annotated 3D scans and create a dataset of 3.2M question-density pairs. In extensive experiments, we show that FreeGround provides a unified solution for 3D free-space grounding, object grounding, and 2D pointing. On 3D free-space grounding, FreeGround outperforms strong agentic methods by +22%. It also reaches 63.5 Acc@0.25 on ScanRefer without object proposals, a new state of the art among RGB-only methods.

</details>

---

### [[20_Research/Papers/大模型/Variance-Aware_Sequence_Policy_Optimization|Variance-Aware Sequence Policy Optimization]]

![[assets/2612.14253_figure.png|800]]

- **arXiv**: [2612.14253](https://arxiv.org/abs/2612.14253)
- **PDF**: https://arxiv.org/pdf/2612.14253
- **详细分析**: [[20_Research/Papers/大模型/Variance-Aware_Sequence_Policy_Optimization|Variance-Aware Sequence Policy Optimization]]
- **作者**: Fangxun Shu, Yue Liao, Lei Zhang, Yongjie Ye, Haiyang Guo, Gengyuan Liu, Liang Xiao, Shuicheng Yan, Julian McAuley, Chao Feng
- **cs 子类**: cs.CL, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.57（加权：大模型 0.25，强化学习 1.16，世界模型 0.16）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Variance-Aware Sequence Policy Optimization》归入 强化学习、大模型、世界模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Eliciting complex visual reasoning capabilities in VLMs via Reinforcement Learning is uniquely challenging due to the extreme heterogeneity of multimodal prompts. Existing policy optimization algorithms such as DAPO and GSPO fundamentally rely on static mechanisms to constrain policy updates. We identify this as a critical \textit{Static Dilemma}: applying the exact same clipping range across all prompts completely ignores the drastic variations in task difficulty. Consequently, this rigid boundary truncates valuable exploration on complex tasks, while failing to suppress noisy updates on simpler ones. To address this, we propose Variance-Aware Sequence Policy Optimization (VA-SPO), a dynamic RL framework that replaces rigid constraints with a variance-aware, asymmetric clipping mechanism. Utilizing Policy Ratio Variance ($σ_r$) as a real-time confidence monitor, VA-SPO dynamically expands the upper clipping bound for positive advantages to secure rare, correct reasoning paths during high-variance exploration. Conversely, it strictly compresses the lower bound for negative advantages to rigidly filter out incorrect reasoning. Extensive experiments on Qwen3-VL models (2B and 8B) across challenging benchmarks (MathVision, MathVista, DynaMath, and WeMath) demonstrate that VA-SPO significantly outperforms standard static baselines, including DAPO and GSPO, establishing a new algorithmic paradigm for visual reasoning. Our code is publicly available at https://github.com/shufangxun/vaspo

</details>

---
