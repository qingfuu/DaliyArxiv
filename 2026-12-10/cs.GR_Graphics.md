# cs.GR | Graphics | 2026-12-10

#arxiv #ComputerScience

**论文数**: 2

### [[20_Research/Papers/具身智能/Contact_Mechanics_of_Highly_Deformable_and_Dynamic_Robots_via_Strain-Based_Modeling|Contact Mechanics of Highly Deformable and Dynamic Robots via Strain-Based Modeling]]

![[assets/2612.15202_figure.png|800]]

- **arXiv**: [2612.15202](https://arxiv.org/abs/2612.15202)
- **PDF**: https://arxiv.org/pdf/2612.15202
- **详细分析**: [[20_Research/Papers/具身智能/Contact_Mechanics_of_Highly_Deformable_and_Dynamic_Robots_via_Strain-Based_Modeling|Contact Mechanics of Highly Deformable and Dynamic Robots via Strain-Based Modeling]]
- **作者**: Anup Teejo Mathew, Anees Peringal, Daniele Caradonna, Fathinah Asma Izzati, Vincent Lebastard, Frederic Boyer, Federico Renda
- **cs 子类**: cs.GR, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.9，机器人 0.9）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《Contact Mechanics of Highly Deformable and Dynamic Robots via Strain-Based Modeling》归入 机器人、具身智能 方向。该论文围绕 Graphics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：结果验证了方案可行性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：SoRoSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Safe and adaptive physical interaction is one of the defining principles of soft robotics. These interactions often involve fast, highly dynamic motions with large deformations. While contact mechanics has matured for rigid-body dynamics, simulating such interactions accurately and efficiently for highly deformable and dynamic robots remains an open problem. We present a modular contact mechanics framework for hybrid soft-rigid robots based on the Geometric Variable Strain (GVS) approach, a geometrically exact, strain-based reduced-order model. Combined with GVS, a Lagrangian convex decomposition of each rod lets the collision detection and contact solvers of rigid-body robotics apply directly to hybrid robots. Contact is resolved at the velocity level, either as a Nonlinear Complementarity Problem (NCP) or with a compliant model solved by strongly convex optimization, both with rolling and spin resistance. Both solvers use implicit-explicit time integration and handle constraints such as closed chains, coordinate-controlled joints, joint limits, and length-controlled cables. The framework is implemented in SoRoSim++, an open-source C++ physics engine for soft robots (https://github.com/GVSRobotics/sorosimpp). On benchmarks with impacts, self-contact, grasping, and frictional moments, the two solvers agree within 4% of the rod length, run 2.4 to 12.3 times faster than real time, and are compared with a discretized Cosserat rod simulator. To demonstrate practical applications, we apply the framework to a hybrid soft-rigid gripper, a quadruped with flexible legs, and dual-arm manipulation of a deformable linear object. Finally, the simulation is compared with an experiment on a hybrid soft-rigid serial robot (a Franka arm with a length-controlled tendon-driven continuum robot) in frictional contact with a plane, with an RMS marker error of 2.5% of the robot length.

</details>

---

### [[20_Research/Papers/机器人/Designing_a_Rigid-Panel_Robot_Mouth_for_Animation_and_Practical_Effects|Designing a Rigid-Panel Robot Mouth for Animation and Practical Effects]]

![[assets/2612.13795_figure.png|800]]

- **arXiv**: [2612.13795](https://arxiv.org/abs/2612.13795)
- **PDF**: https://arxiv.org/pdf/2612.13795
- **详细分析**: [[20_Research/Papers/机器人/Designing_a_Rigid-Panel_Robot_Mouth_for_Animation_and_Practical_Effects|Designing a Rigid-Panel Robot Mouth for Animation and Practical Effects]]
- **作者**: Isabel Whelchel
- **cs 子类**: cs.GR, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《Designing a Rigid-Panel Robot Mouth for Animation and Practical Effects》归入 机器人、具身智能 方向。该论文围绕 Graphics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot characters in animation and film are often made expressive by letting their faces bend like flesh, contradicting the rigid materials they are built from. Animatronics have a similar limitation: most rely on a flexible skin stretched over their mechanisms, and without it they can show little emotion. This project presents the design, fabrication, and testing of a fully hard-surface, 3D-printable animatronic mouth capable of producing readable human visemes and expressions without the use of flexible skin or deformable materials. The solution takes inspiration from everyday machines like escalators and airport baggage carousels, where rigid panels move along a flexible base to create curved shapes without bending themselves. Applying this idea, an existing open-source animatronic mouth was redesigned to give the lips more independent movement. The design was then 3D-printed, assembled, and animated. In testing, it produced many of the basic mouth shapes needed for speech, along with clear expressions such as smiling and snarling. Some visemes, particularly those that depend on a tongue, remain difficult to reproduce and point to improvements in future work. Overall, the project shows that a robot character built only from hard parts can communicate speech and emotion convincingly without breaking the physical rules of its design. With further refinement, the same approach could bring more believable robot characters to both the screen and live performance.

</details>

---
