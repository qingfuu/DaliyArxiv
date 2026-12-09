# cs.CL | Computation and Language | 2026-12-07

#arxiv #ComputerScience

**论文数**: 5

### [[20_Research/Papers/世界模型/PokéWorld_Training_Video_World_Models_for_an_Hours-Long_Role-Playing_Game|PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game]]

![[assets/2612.07628_figure.png|800]]

- **arXiv**: [2612.07628](https://arxiv.org/abs/2612.07628)
- **PDF**: https://arxiv.org/pdf/2612.07628
- **详细分析**: [[20_Research/Papers/世界模型/PokéWorld_Training_Video_World_Models_for_an_Hours-Long_Role-Playing_Game|PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game]]
- **作者**: Minhyuk Hwang, Joonghyuk Shin, Jaesik Park
- **cs 子类**: cs.CL, cs.CV, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.12（加权：强化学习 0.16，世界模型 0.96）
- **关联关键词**: ComputerVision

#### 研究背景与动机

《PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game》归入 世界模型、强化学习 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Video world models show plausible generation following interactive inputs, yet their outcomes can disagree with distant history. To our knowledge, we are the first to study this gap over hours of play: in Pokémon Emerald, choices made minutes to hours earlier determine what appears on screen or whether a story event should occur. Lacking such a benchmark, we construct PokéLogic from gameplay annotated with program state, testing input effects, persistence and history-dependent events, including whether the model recalls the Pokémon chosen at the start (the partner) and starts story events consistent with past gameplay. Using this benchmark, we find that standard training fails on long-context game logic and propose PokéWorld, a three-stage training recipe: (1) pretraining on short clips, (2) stateful training and (3) paired rollout training. Stateful training carries the model's state through whole playthroughs to train recall of past facts, and paired rollout training teaches their use in story events by letting it continue from its own frames after two histories that require different outcomes. In closed-loop tests initialized from recorded history, our recipe improves partner recall from 31% to 91% and the history score from 1% to 86%, compared with standard training of the same backbone on the same data and training ticks. We also provide extensive analyses, probing how game logic evolves inside the model.

</details>

---

### [[20_Research/Papers/大模型/CompactSkills_From_Textual_Skills_to_Latent_Steering_for_LLM_Agents|CompactSkills: From Textual Skills to Latent Steering for LLM Agents]]

![[assets/2612.07134_figure.png|800]]

- **arXiv**: [2612.07134](https://arxiv.org/abs/2612.07134)
- **PDF**: https://arxiv.org/pdf/2612.07134
- **详细分析**: [[20_Research/Papers/大模型/CompactSkills_From_Textual_Skills_to_Latent_Steering_for_LLM_Agents|CompactSkills: From Textual Skills to Latent Steering for LLM Agents]]
- **作者**: Weixuan Wang, Minghao Wu, Wei Wu
- **cs 子类**: cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.25（加权：大模型 1.25）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《CompactSkills: From Textual Skills to Latent Steering for LLM Agents》归入 大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：SkillRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Natural language skills provide reusable procedural knowledge for large language model (LLM) agents that interact with external environments, but keeping full skill descriptions in the input context significantly increases processing costs across turns. Reducing this overhead requires compact representations that preserve procedural knowledge efficiently and guide the agent's behavior effectively. In this work, we introduce CompactSkills, which combines skill compression with activation steering through a shared Skill Compressor and Skill Infusers. The compressor maps skill token representations into a fixed number of continuous vectors, and the infusers retrieve steering updates through cross attention using the current hidden states. We jointly train these modules to match responses from the same frozen LLM with full skill text, then precompute and reuse compact skills across queries and interaction steps without skill text in the input context. Across six benchmarks and three LLM backbones, CompactSkills improves average accuracy over the baseline without skills and the evaluated skill compression and internalization methods. Using 32 vectors per skill yields about $50\times$ compression in skill length on average and significantly reduces total token consumption and time to first token relative to full skill text, at the cost of slightly lower average accuracy across the three main backbones. CompactSkills offers a path toward more efficient and scalable LLM agents by making procedural knowledge reusable across tasks without repeatedly processing full skill descriptions.

</details>

---

### [[20_Research/Papers/大模型/UrbanAgentBench_Evaluating_Multimodal_Agents_for_Real-world_Urban_Task_Solving_in_Fragmented_Spatial_Environments|UrbanAgentBench : Evaluating Multimodal Agents for Real-world Urban Task Solving in Fragmented Spatial Environments]]

![[assets/2612.07105_figure.png|800]]

- **arXiv**: [2612.07105](https://arxiv.org/abs/2612.07105)
- **PDF**: https://arxiv.org/pdf/2612.07105
- **详细分析**: [[20_Research/Papers/大模型/UrbanAgentBench_Evaluating_Multimodal_Agents_for_Real-world_Urban_Task_Solving_in_Fragmented_Spatial_Environments|UrbanAgentBench : Evaluating Multimodal Agents for Real-world Urban Task Solving in Fragmented Spatial Environments]]
- **作者**: Tien Anh Nguyen, Mohammed Eunus Ali, Muhammad Aamir Cheema, Tanzima Hashem, Md Rizwan Parvez
- **cs 子类**: cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.05（加权：大模型 1.05）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《UrbanAgentBench : Evaluating Multimodal Agents for Real-world Urban Task Solving in Fragmented Spatial Environments》归入 大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：CityBench, Co-Gym, MapEval, Real-World, STBench, USTBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Urban environments require AI agents to reason over fragmented, multimodal information sources, including maps, web data, and visual observations, under partial observability. However, existing benchmarks evaluate urban reasoning in a passive setting, where all relevant information is pre-assembled into static prompts. This masks a key limitation: real-world deployment demands active information seeking, multi-step tool use, and interactive clarification. We introduce UrbanAgentBench, a novel interactive benchmark for evaluating agentic reasoning in urban environments. UrbanAgentBench embeds models in a simulated multimodal ecosystem where they must iteratively retrieve missing information, engage in multi-turn clarification, and construct cross-domain API tool chains to achieve verifiable spatial goals. The benchmark consists of 242 verified long-horizon scenarios across Urban-Map-Web and Urban-Satellite, constructed via a hybrid pipeline combining expert annotation, LLM-driven synthesis, and multi-stage verification to ensure spatial validity and execution feasibility. Evaluating eight state-of-the-art LLMs and VLMs reveals a significant gap between reasoning and agency. In Urban-Map-Web tasks, performance degrades from moderate component accuracy to 50% end-to-end success due to compounding errors. In Urban-Satellite tasks, models frequently fail at perceptual grounding despite correct tool usage, resulting in only 35% success. UrbanAgentBench reveals systematic failures in interactive spatial reasoning for agentic urban AI.

</details>

---

### [[20_Research/Papers/具身智能/FAR-1_a_robotics-native_omni-model|FAR-1: a robotics-native omni-model]]

![[assets/2612.06623_first_page.png|800]]

- **arXiv**: [2612.06623](https://arxiv.org/abs/2612.06623)
- **PDF**: https://arxiv.org/pdf/2612.06623
- **详细分析**: [[20_Research/Papers/具身智能/FAR-1_a_robotics-native_omni-model|FAR-1: a robotics-native omni-model]]
- **作者**: FAR Technical Staff
- **cs 子类**: cs.CL, cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.85（加权：具身智能 0.9，大模型 0.45，机器人 1.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《FAR-1: a robotics-native omni-model》归入 机器人、具身智能、大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕论文提出的建模、算法或系统设计进行实验验证。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We introduce FAR-1, a state-of-the-art foundation model for robotics and physical intelligence. FAR-1 is an autoregressive any-to-any model that natively supports text, images, depth maps, segmentation masks, and robot actions. It achieves state-of-the-art performance across many perception and understanding capabilities critical to robotics, and across a range of compute settings, from real-time to multimodal reasoning. Among perception tasks, FAR-1 outperforms specialist models like SAM 3 and DepthAnything3, and is competitive with frontier models like GPT-6 Astra, Gemini 4 Carbon, and Claude Fable 5.2 at a lower compute budget. On visual understanding, embodied reasoning and visual grounding, FAR-1 significantly outperforms the VLM backbones of popular robot manipulation and navigation policies, and also outperforms open-weight VLMs with similar per-token compute. We also demonstrate that FAR-1 can perform visual generation for world modeling applications without hurting its perception or understanding capabilities. We motivate FAR-1's design and showcase it as a powerful base model for a wide range of robotic capabilities, to be explored in future work.

</details>

---

### [[20_Research/Papers/大模型/Evaluating_the_Efficacy_of_Emotion_Steering_in_Large_Language_Model-Based_Virtual_Patients|Evaluating the Efficacy of Emotion Steering in Large Language Model-Based Virtual Patients]]

![[assets/2612.06575_figure.png|800]]

- **arXiv**: [2612.06575](https://arxiv.org/abs/2612.06575)
- **PDF**: https://arxiv.org/pdf/2612.06575
- **详细分析**: [[20_Research/Papers/大模型/Evaluating_the_Efficacy_of_Emotion_Steering_in_Large_Language_Model-Based_Virtual_Patients|Evaluating the Efficacy of Emotion Steering in Large Language Model-Based Virtual Patients]]
- **作者**: Yining Wu, Reyhaneh Hosseinpour, Max Bareither, Tianshu Du, Caitlyn Pratt, Richard M. Golden, Ying Ding
- **cs 子类**: cs.CL, cs.HC
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.15（加权：大模型 1.15）
- **关联关键词**: LLM

#### 研究背景与动机

《Evaluating the Efficacy of Emotion Steering in Large Language Model-Based Virtual Patients》归入 大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：PatientSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Clinical communication training requires learners to recognize and respond to patients' emotional cues. Large language model (LLM)-based virtual patients offer scalable opportunities to practice with different emotional scenarios, but it remains unclear whether they can be steered to express specific emotions at different intensities while preserving the underlying clinical case. We evaluate the efficacy of emotion steering along two primary dimensions: target-emotion alignment and intensity control. We compare three prompt-based strategies (zero-shot, descriptive, and few-shot prompting) with activation-based vector injection for fear, sadness, and anger at mild and strong intensities in respiratory history-taking dialogues. The comparison is conducted on Qwen2.5-7B-Instruct (Qwen), with prompting additionally evaluated on two other models. Across 927 held-out clinician turns, GPT-5 evaluation shows higher overall target-emotion alignment for vector injection than the best prompt-based strategy on Qwen (51.4% versus 34.8%). However, few-shot prompting achieves higher intensity distinguishability for fear (83.0% versus 43.8%) and anger (78.9% versus 64.3%), whereas vector injection performs better for sadness. Steering efficacy also varies with dialogue position and emotion compatibility. Supplementary evaluation reveals lower clinical faithfulness under vector injection than the uninstructed baseline. These findings show that emotion-steering efficacy varies across methods, emotions, and dialogue contexts, and that stronger emotion alignment does not necessarily translate into better intensity control or clinical faithfulness.

</details>

---
