# cs.CL | Computation and Language | 2026-12-09

#arxiv #ComputerScience

**论文数**: 5

### [[20_Research/Papers/世界模型/AgentBlackBox_Learning_Counterfactual_World_Models_for_Debugging_and_Repairing_Language_Agents|AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents]]

![[assets/2612.13437_figure.png|800]]

- **arXiv**: [2612.13437](https://arxiv.org/abs/2612.13437)
- **PDF**: https://arxiv.org/pdf/2612.13437
- **详细分析**: [[20_Research/Papers/世界模型/AgentBlackBox_Learning_Counterfactual_World_Models_for_Debugging_and_Repairing_Language_Agents|AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents]]
- **作者**: Guoshenghui Zhao, Jinting Liu, Tan Yu, Weijie Zhao
- **cs 子类**: cs.CL
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型
- **相关性评分**: 1.45（加权：大模型 0.65，世界模型 0.8）
- **关联关键词**: Agent, WorldModel

#### 研究背景与动机

《AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents》归入 世界模型、大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AgentBench, DBBench, OSBench, WebWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Language agents often fail when intermediate errors derail execution. We introduce AgentBlackBox, which converts failed executions into replay-verified counterfactual supervision. It diagnoses failures, proposes executable repairs, and evaluates them through verified replay from appropriate restart conditions. These branches train a Counterfactual Agent World Model (CAWM) to predict outcomes and post-repair trajectories. Its primary ranking score is read before trajectory decoding. On 2WikiMultiHopQA, DBBench, and OSBench, CAWM achieves threshold-grouped average precision of .73298/.57350/.55484 and mixed-group Top-1 accuracies of .923/.796/.873. With one repair trial, CAWM recovers 84.3-92.4% of failures with a successful candidate. Across all retained failures, the corresponding rates are 15.49%, 12.16%, and 12.92%. At the same budget on 2WikiMultiHopQA, CAWM recovers 32 more failures than always applying the final-answer check.

</details>

---

### [[20_Research/Papers/大模型/LLM_Memory_After_Source_Revocation_Claim_Persistence_and_Targeted_Invalidation_in_RAG|LLM Memory After Source Revocation: Claim Persistence and Targeted Invalidation in RAG]]

![[assets/2612.12564_first_page.png|800]]

- **arXiv**: [2612.12564](https://arxiv.org/abs/2612.12564)
- **PDF**: https://arxiv.org/pdf/2612.12564
- **详细分析**: [[20_Research/Papers/大模型/LLM_Memory_After_Source_Revocation_Claim_Persistence_and_Targeted_Invalidation_in_RAG|LLM Memory After Source Revocation: Claim Persistence and Targeted Invalidation in RAG]]
- **作者**: Chuhong Xu, Bo Su, Ziyao Chen, Ruiyang Xu, Shimeng Dai, Xinyu Qiu
- **cs 子类**: cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.15（加权：大模型 1.15）
- **关联关键词**: LLM

#### 研究背景与动机

《LLM Memory After Source Revocation: Claim Persistence and Targeted Invalidation in RAG》归入 大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：AuthMem-Bench, DisentQA, HotpotQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In retrieval-augmented generation, cached answers and model-written notes can serve queries after source withdrawal. Large language model (LLM) memory writing changes which retrieved claims survive this withdrawal and what recovery must remove. We compare memory transformations and writer models on fixed input answers. On public question-answering inputs, two human annotators find that Claude Haiku rewriting leaves fewer planted claims than deterministic extraction while discarding more initially correct content. Paired input-to-memory comparisons reveal losses concealed by final correctness totals, as gains on other inputs offset some discarded answers. On a fixed subset, replacing Claude Haiku with GPT-5.6 Sol under the same correction-capable prompt increased target retention from 10/43 to 36/43 under the primary annotator. The second annotator confirmed the increase. On 200 newly assigned facts, the same Haiku prompt omits the supplied value from most outputs for both valid and invalid inputs. Human later-answer labels associate retained claims with subsequent adoption after withdrawal. A prototype records generation-time dependencies to compare recovery policies over the same stored state. In offline replay of fixed queries, full cascade invalidates all recorded descendants of revoked sources, including useful notes. Screening those descendants with a content detector preserves more useful notes but can leave planted claims. Regeneration restores memory availability and raises the correct-only memory count while losing some previously correct content. The LLM writer's semantic choices shape post-revocation content and what recovery must remove.

</details>

---

### [[20_Research/Papers/大模型/Certunda_Certified_Rounding_for_Bit-Identical_LLM_Inference_Across_Independent_Implementations|Certunda: Certified Rounding for Bit-Identical LLM Inference Across Independent Implementations]]

![[assets/2612.12468_first_page.png|800]]

- **arXiv**: [2612.12468](https://arxiv.org/abs/2612.12468)
- **PDF**: https://arxiv.org/pdf/2612.12468
- **详细分析**: [[20_Research/Papers/大模型/Certunda_Certified_Rounding_for_Bit-Identical_LLM_Inference_Across_Independent_Implementations|Certunda: Certified Rounding for Bit-Identical LLM Inference Across Independent Implementations]]
- **作者**: Yunqi Zhang, Vassil Dimitrov, Shaileshh Bojja Venkatakrishnan, Shayan Hamidi Dehshali
- **cs 子类**: cs.CL, cs.DC, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 世界模型
- **相关性评分**: 1.27（加权：大模型 0.75，强化学习 0.36，世界模型 0.16）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《Certunda: Certified Rounding for Bit-Identical LLM Inference Across Independent Implementations》归入 大模型、强化学习、世界模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Components of large language model (LLM) systems that should compute the same function do not: a training engine that rescores reinforcement learning (RL) rollouts gets different log-probabilities than the inference engine that generated them, GPUs from different vendors and generations give different outputs, and auditors cannot tell tampering and bugs from numerical noise. Implementations add the same products in different orders, and rounding to BF16 occasionally turns a last-bit difference into a different stored value. Existing fixes, such as deterministic, batch-invariant kernels, make every component run the same kernels in the same order, which ties agreement to one implementation. We specify the result instead. Under correctly rounded inference, every stored value is the exact result of its operation, rounded once, so any two compliant implementations produce identical bits, whatever their kernels, batching, parallelism, or GPU. Exact computation is slow, but today's FP32 results almost always round correctly already. Certified rounding keeps fast tensor-core arithmetic, proves most outputs correctly rounded with a rigorous error bound from a validated hardware model, and recomputes the rest. For attention, an integer base-2 running maximum makes FlashAttention's BF16 probabilities independent of tiling. With Certunda, our implementation, the whole Llama-3.1-8B-Instruct model gives the same bits on NVIDIA H100 and AMD MI300X across batch sizes, tensor-parallel degrees, and decoding modes, and only 2-8% of linear-layer outputs are recomputed. Our RL rollouts generated on MI300X and rescored on H100 agree on every log-probability, while vLLM and Hugging Face differ on more than 90% of tokens. In small-batch decoding, certification costs 1.6-2.2x the same kernel without it, and with FP64 matrix units for larger batches, certified rounding is 6-144x faster than exact accumulation.

</details>

---

### [[20_Research/Papers/大模型/FlashMEM_Bridging_Agent_Memory_and_Efficient_LLM_Inference|FlashMEM: Bridging Agent Memory and Efficient LLM Inference]]

![[assets/2612.11982_figure.png|800]]

- **arXiv**: [2612.11982](https://arxiv.org/abs/2612.11982)
- **PDF**: https://arxiv.org/pdf/2612.11982
- **详细分析**: [[20_Research/Papers/大模型/FlashMEM_Bridging_Agent_Memory_and_Efficient_LLM_Inference|FlashMEM: Bridging Agent Memory and Efficient LLM Inference]]
- **作者**: Huanming Shen, Mengyao Xu, Jiahao Wang, Yifan Zhang, Hongtao Chen, Chen Lin, Peilin LI, Ziwei Yuan, Yongwei Wu, Mingxing Zhang
- **cs 子类**: cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.15（加权：大模型 1.15）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《FlashMEM: Bridging Agent Memory and Efficient LLM Inference》归入 大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：LongMemEval。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

LLM agents increasingly face long-horizon tasks requiring sustained reasoning over extended interaction histories. What agents need to remember depends on what they will be asked, yet memory must be constructed well in advance. To accommodate diverse future queries, existing systems tend to preserve increasingly rich memories, driving up both construction and inference costs. However, preserving access to historical information does not require retaining all of it in constructed memory. Building on this insight, we introduce FlashMem, a framework that co-designs agent memory and LLM serving. Its memory organization provides readily usable context while guiding on-demand access to original evidence. At the serving level, we observe that memory workloads repeatedly process the same text segments under varying prompt compositions, exposing substantial opportunities for computation reuse beyond shared prefixes. The serving engine exploits this property through efficient KV reuse, accelerating both the proposed and existing memory pipelines. Across LoCoMo, LME-S, and HaluMem, FlashMem achieves performance improvements of 10.9%, 33.1%, and 62.3%, respectively, while reducing inference costs by 93.4%, 91.1%, and 83.2%. Compared with state-of-the-art PIC methods, FlashMem reduces time to first token (TTFT) by 30.2%, while requiring 84.6% less persistent KV storage than RAG with PIC. Our full code and results will be released at https://github.com/kvcache-ai/FlashMEM.

</details>

---

### [[20_Research/Papers/具身智能/PAT_A_Local_Physical_Agent_That_Teaches_Its_Own_VLA|PAT: A Local Physical Agent That Teaches Its Own VLA]]

![[assets/2612.04896_figure.png|800]]

- **arXiv**: [2612.04896](https://arxiv.org/abs/2612.04896)
- **PDF**: https://arxiv.org/pdf/2612.04896
- **详细分析**: [[20_Research/Papers/具身智能/PAT_A_Local_Physical_Agent_That_Teaches_Its_Own_VLA|PAT: A Local Physical Agent That Teaches Its Own VLA]]
- **作者**: Juyi Lin, Siyuan Ma, Yu Qi, Jingwu Luo, Xiaomeng Yang, Chence Yang, Sen Fang, Geng Yuan, Yanzhi Wang
- **cs 子类**: cs.CL, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.85（加权：具身智能 1.8，大模型 0.75，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《PAT: A Local Physical Agent That Teaches Its Own VLA》归入 具身智能、大模型、机器人 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, X-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models follow language commands across many scenes, yet struggle with vague or knowledge-intensive instructions, multi-step tasks and recovery. A vision-language orchestrator that hands a VLA one subgoal at a time can follow such instructions, but the VLA is trained without it, and naively fine-tuning the VLA often lowers overall system success. We present PAT, a local physical agent that trains its VLA inside this hierarchy. Specifically, executor self-bootstrapping teaches the VLA to carry out the orchestrator's subgoals, and orchestrator distillation trains a local vision-language model to serve as the orchestrator so that the agent needs no cloud API. Across eight benchmarks in three simulators, PAT significantly outperforms the VLA alone by up to 21.5 pp. With the same distilled orchestrator, self-bootstrapping significantly lifts the agent over its frozen VLA by 8.0-13.1 pp on newly generated tasks, and by 7.8 pp without simulator success signals. A hierarchical agent can thus improve its VLA from its own successes without new expert demonstrations. Webiste: https://lukelin-web.github.io/pat-website/

</details>

---
