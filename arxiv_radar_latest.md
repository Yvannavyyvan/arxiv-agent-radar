# arXiv AI & Computer Science Research Radar
**Generated:** 2027-01-01 19:18:13 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [Can We Catch Silent Handoff Failures in Agent Teams Before Code Exists? A Metamorphic Testing Approach](http://arxiv.org/abs/2612.51150v1)
**arXiv ID:** `2612.51150v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.51150v1) | **Published:** 2026-12-31
**Authors:** Ruiyang Huang, Chenxi Wang, Lei Wei, Fengrui Liu, Haoyu Wang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** With the rapid development of multi-agent systems (MAS) powered by large language models (LLMs), autonomous agent teams are increasingly deployed for automated software development and data integration, in which specialized agent roles collaborate by handing off intermediate interfaces, schema mappi...
2. **Key Technical Contributions:** From Abstract: ngs, and module designs before writing code. However, because downstream stages depend directly on these handoffs, subtle errors can cascade into runnable code that silently corrupts output data or breaks dependent modules. Catching such failures early is therefore essential, yet challenging because
3. **Methodology & Architecture:** Categories: cs.SE, cs.MA. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-31. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents](http://arxiv.org/abs/2612.51095v1)
**arXiv ID:** `2612.51095v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.51095v1) | **Published:** 2026-12-31
**Authors:** Qingxiang Zhu, Junjie Lu, Chuheng Zhang, Yaowei Zheng, Chonghan Liu et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Code-based robot-use agents (RUAs) have achieved high success rates on manipulation benchmarks ranging from tabletop grasping to complex kitchen tasks. Humans continuously adjust their reach by observing their hands as they approach an object. In contrast, many RUAs rely on grasp points computed fro...
2. **Key Technical Contributions:** From Abstract: m depth measurements and camera calibration, making them vulnerable to sensor errors and degraded visual inputs in real-world settings. In this work, we investigate the robustness of GPT-based RUAs to unreliable spatial information in simulated manipulation tasks. We find that these agents can succe
3. **Methodology & Architecture:** Categories: cs.RO, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Future Work
Changes in the task and the scene. RLBench covers many manipulation tasks, CALVIN tests
chains of language instructions, and ManiSkill2 varies objects within task families [29, 30, 31]. The
Colosseum varies camera pose, lighting, object properties, and distractors. Colosseum V2 compares
models across task distributions and robot morphologies [32, 33]. Domain randomization varies
training images to aid transfer. SPARTN pairs synthesized wrist-camera views with corrective
actions [28, 27]. In our noise experiments, the cameras stay in place while we perturb the coordinates
or calibration that the model reads.
5. Future Work
In this study, both Astra models outperformed SOL when target coordinates were missing or biased.
We hypothe
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning](http://arxiv.org/abs/2612.51117v1)
**arXiv ID:** `2612.51117v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.51117v1) | **Published:** 2026-12-31
**Authors:** Zixiang Xu, Yuyang Peng, Chenxiao Yu, Jiate Li, Yue Zhao

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** State tracking asks a model to answer questions about the state that a sequence of updates produces. A multimodal large language model can answer such a question correctly under two orders of the same updates even when the relative likelihood of the correct answer differs between them, which accurac...
2. **Key Technical Contributions:** From Abstract: y does not reveal. We introduce final-state sufficiency as a requirement on state tracking: once the final state is reached, the answer distribution depends on that state alone. We also introduce a controlled test using matched histories that add the same two edges to a graph in opposite orders whil
3. **Methodology & Architecture:** Categories: cs.CL, cs.AI, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-31. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior](http://arxiv.org/abs/2612.51184v1)
**arXiv ID:** `2612.51184v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.51184v1) | **Published:** 2026-12-31
**Authors:** Samarth Raina, Vidhi Bhutani, Raj Milind Taware, Kartik Garg, Amit Dhanda et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Language models are increasingly deployed as agents that interact with other agents, raising the possibility that information from prior interactions may shape subsequent behavior. We investigate whether a minimal amount of inter-agent context is sufficient to produce such effects. We use evaluation...
2. **Key Technical Contributions:** From Abstract:  as a controlled behavioral probe: responses generated by a 7B instruction-tuned model are held fixed and evaluated by four open-weight scorer models ranging from 8B to 32B parameters. Across conditions, we vary only a single sentence stating that, in an earlier exchange, the model now being evaluat
3. **Methodology & Architecture:** Categories: cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Future Work
N.1 What would falsify the central claim
The behavioural claim would be falsified by a matched-pair
designinwhichtheinsertedsentenceisvariedandscoresdo
notmove,orbyevidencethattheshiftisproducedbyapars-
ing or truncation artifact rather than by the score itself. The
silence claim would be falsified by an annotation protocol
Table S4: Verified hardware by production stage. Missing
device strings are reported rather than inferred.
Stage Verified device
Scoring, OLMo-3.1-32B NVIDIA A100-SXM4-80GB
Scoring, Llama-3.1-8B NVIDIA GeForce RTX 3090
Scoring, Qwen3-8B NVIDIA GeForce RTX 3090
Scoring, Gemma-2-9B-IT NVIDIA GeForce RTX 4090
Silence judge J3 NVIDIA RTX A6000, 48GB
Silence judges J1, J2 not recorded; peak 16.0 and
18.7GiB
Llama 
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Sign-Symmetric Perturbation Credit for RLVR: Reward-Free Neutrality and Conflict Reasoning Without CoT Grading](http://arxiv.org/abs/2612.51113v1)
**arXiv ID:** `2612.51113v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.51113v1) | **Published:** 2026-12-31
**Authors:** Ziyang Xu, Haitian Zhong, Hao Zhou, Hao Qin, Chenhan Jin et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Outcome-supervised reinforcement learning with verifiable rewards (RLVR) improves reasoning without critics, yet uniform credit fails under perturbed premises by conflating prompt-coupled steps with boilerplate and triggering negative-sample entropy explosion, while chain-of-thought (CoT) grading ri...
2. **Key Technical Contributions:** From Abstract: sks obfuscation. We make two intertwined contributions. First, we prove the Zero-Reward-Free-Bias Theorem: under outcome-independent rewards, sign symmetry is necessary and sufficient for conditional advantage neutrality and gives zero expected pre-optimizer on-policy gradient (off-policy PPO clippi
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-31. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Scaffolding Compression, Not Latent Composition: Controlled GRPO Token Squeezing on a Variable-Loop Transformer](http://arxiv.org/abs/2612.51096v1)
**arXiv ID:** `2612.51096v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.51096v1) | **Published:** 2026-12-31
**Authors:** Shivesh Rane

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Variable-loop transformers spend test-time compute vertically by repeating a recurrent layer block L times per token, rather than horizontally via longer Chain-of-Thought (CoT) traces. One might expect length-penalized reinforcement learning (RL) to push multi-loop models (L>1) to shift sequential r...
2. **Key Technical Contributions:** From Abstract: easoning from text into hidden loops. I test this via controlled GRPO on TML-d24-varloop-research (Thinking Machines Lab's 26.4B MoE model with 12 looped core layers), fixing base weights, prompts, LoRA layout, and seed on procedurally generated d-hop directed pointer chasing (d in {2,4,6,8,12,16}).
3. **Methodology & Architecture:** Categories: cs.CL, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Conclusion
Put alongside the open mechanism question in Xu et al. [11] and the frozen-model analysis of Chandradevan and
Ghosh [1], every result fits one explanation. Unconstrained R0 starts with ∼ 150 tokens of filler, so its prompt-end
state barely encodes s0. Squeezing strips that preamble, forcing R2 to retrieve s0 on token 1 (+21pp in Loop 2)
without building a zero-CoT multi-hop prefill circuit. During decoding, three recurrent passes per token let R2
perform single-hop pointer lookups reliably from bare destination tokens (2 A7, 3 N2), whereas L = 1 falls back to
redundant edge syntax (+63% re-expansion when R2 is ablated to L = 1). Because scaffolding compression scales
CoT by a constant factor (∼ 0.63× tokens/hop) while keeping O(d
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning](http://arxiv.org/abs/2612.51130v1)
**arXiv ID:** `2612.51130v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.51130v1) | **Published:** 2026-12-31
**Authors:** Oliver Zahn

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Frontier models meet long inputs by widening the context window. Complementary learning systems theory predicts that a transformer alone is incomplete: like a neocortex without a hippocampus, one substrate cannot serve both fast episodic recall and slow generalization. In Sapience, a replaceable tra...
2. **Key Technical Contributions:** From Abstract: nsformer reader works beside a persistent, versioned store that keeps what it has read, records which facts replaced which, selects the few facts each question needs and supplies weight-update material. The theory is an analogy for testable predictions, with no anatomical claim. With the reader fixe
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Conclusion
A transformer reader that reasons well over the material presented to it performs better when a separate
component selects that material. With the reader held fixed, the store raises accuracy on a million-token
3-hop task from 34.4% to 66.7%, mostly through its fact extraction at ingest, since the same reader given
every extracted fact scored 67.8% (one draw) and plain retrieval over the same extracted facts scored
60.0% (three reader draws, a difference from the store that is not significant). On one benchmark it
holds about 82% from 2M to 1B tokens of history while the reader sees under 700 tokens. Inside the
window it ties full-context reading with one matched reader, as predicted, and the tie depends on the
reader. In a lesio
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Cross-solver multibody modelling and verification with language-model agents](http://arxiv.org/abs/2612.51172v1)
**arXiv ID:** `2612.51172v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.51172v1) | **Published:** 2026-12-31
**Authors:** Zhilu Qi, Zhiwen Xiao, Gexue Ren

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Multibody dynamics models are routinely exchanged across maximal-coordinate differential-algebraic engines, minimal-coordinate recursive formulations, and symbolic network tools whose reference frames, inertia conventions, and constraint representations differ substantially. When language-model agen...
2. **Key Technical Contributions:** From Abstract: ts write or convert solver inputs directly from memory, they often introduce syntax errors, convention mismatches, and unverified dynamics. Existing neutral formats provide neither machine-checkable approximation assumptions nor agent lookup guidance, whereas recent multibody language-model studies 
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-31. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models](http://arxiv.org/abs/2612.51122v1)
**arXiv ID:** `2612.51122v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.51122v1) | **Published:** 2026-12-31
**Authors:** Ciem Cornelissen, Sam Leroux, Pieter Simoens

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** World models that plan from images usually need an action label for every step of every episode. LaFreeWM needs labels for only a few: it trains a compact encoder and latent dynamics model end to end on unlabeled video and learns real actions afterwards. An inverse model names the change between two...
2. **Key Technical Contributions:** From Abstract:  frames with a discrete code, which takes the place of the action and teaches the encoder to keep track of the agent. With labels for 1% of the episodes, LaFreeWM solves 75% of planning tasks across four benchmarks. The LeWM baseline, trained on labeled episodes alone, reaches 64 to 66%, even with a
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-31. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Understanding the Principles and Techniques of Efficient LLM Inference](http://arxiv.org/abs/2612.51084v1)
**arXiv ID:** `2612.51084v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.51084v1) | **Published:** 2026-12-31
**Authors:** Zhenyu Wang, Shahriar Nirjon

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** On the same phone, a language model can process a prompt faster on the GPU and generate subsequent tokens faster on the CPU. On a server, batch size offers a way to balance aggregate throughput and responsiveness for individual users. We analyze how computation and memory traffic shape large languag...
2. **Key Technical Contributions:** From Abstract: e model (LLM) inference on CPUs, GPUs, and heterogeneous systems. Our analysis establishes a handoff threshold below which switching processors between prefill and decoding reduces end-to-end latency. For a fixed output length and a handoff delay that grows linearly with prompt length, we identify t
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-31. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
