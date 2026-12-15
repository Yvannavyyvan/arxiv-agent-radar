# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-15 09:17:03 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](http://arxiv.org/abs/2612.22959v1)
**arXiv ID:** `2612.22959v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.22959v1) | **Published:** 2026-12-14
**Authors:** Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, Di Wu et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. Ho...
2. **Key Technical Contributions:** From Abstract: wever, this robustness comes from calling the LLM at every step, which makes them expensive and slow. We ask whether the LLM is actually needed at every step. To answer this, we split a task into atomic actions (atoms), short motions with one checkable effect. We find that executing an atom requires
3. **Methodology & Architecture:** Categories: cs.RO, cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-14. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo](http://arxiv.org/abs/2612.22933v1)
**arXiv ID:** `2612.22933v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.22933v1) | **Published:** 2026-12-14
**Authors:** Haoyan Yang, Sai Akhil Kogilathota, Xiang Li, Solha Park, Tianming Sha et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Despite growing progress in automating different aspects of language model development, the broader process of model improvement remains largely driven by human researchers. We introduce Zevo, a self-improving multi-agent system that transforms language model development into a continuous, feedback-...
2. **Key Technical Contributions:** From Abstract: driven process. Given a user-defined objective, Zevo coordinates the full lifecycle of model improvement, adapting experimental strategies across successive iterations based on validation feedback and accumulated execution experience. To systematically study autonomous model improvement, we introduc
3. **Methodology & Architecture:** Categories: cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-14. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [PRIORA: Integrating Multimodal Reasoning and Learned Action Priors for Generalist Robot Manipulation](http://arxiv.org/abs/2612.22936v1)
**arXiv ID:** `2612.22936v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.22936v1) | **Published:** 2026-12-14
**Authors:** Yuanzhe Ni, Zhangzheng Tu, Yao Mu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Robot-use-agents (RUAs) built on multimodal large language models (MLLMs) can reason about tasks and generate control programs. However, manipulation tasks often involve complex physical interactions that are difficult to specify explicitly in natural language or code. Action foundation models learn...
2. **Key Technical Contributions:** From Abstract:  such behaviors from interaction data but may struggle with complex task reasoning and failure recovery. We introduce PRIORA, a RUA harness built around an MLLM. PRIORA integrates multimodal reasoning and learned action priors through a shared action interface. Motion proposals from the action found
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-14. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [The Metacognitive Anatomy of Multi-Turn Failures in LLMs](http://arxiv.org/abs/2612.22939v1)
**arXiv ID:** `2612.22939v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.22939v1) | **Published:** 2026-12-14
**Authors:** Gabrielle Kaili-May Liu, Ben Bogin, Shawn Xu, Dror Marcus, Shruthi Prabhakara et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Multi-turn (MT) interactions are central to real-world LLM deployment, yet leading models continue to exhibit MT failures such as loss of context, self-contradiction, and failure to adapt. Such failures are increasingly linked to _metacognitive_ deficiencies such as poor calibration or faulty self-a...
2. **Key Technical Contributions:** From Abstract: ssessment of reasoning efficacy. However, how well LLMs monitor their own behavior across turns, and how such monitoring relates to the occurrence of MT failures, remains poorly understood. Existing diagnoses primarily rely on anecdotal or text-based analyses, revealing little about when or why such
3. **Methodology & Architecture:** Categories: cs.CL, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-14. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Where Does Forgetting Live in Actor-Critic? Component-Wise Diagnosis and Targeted Protection in Continual Reinforcement Learning](http://arxiv.org/abs/2612.22921v1)
**arXiv ID:** `2612.22921v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.22921v1) | **Published:** 2026-12-14
**Authors:** Kisung Shin, Chang-Hoon Jeong, Hanwool Sul, Byoung-Tak Zhang

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Reinforcement learning agents that learn tasks in sequence tend to overwrite what they learned before. Most existing methods prevent this by deciding in advance what to protect, such as every weight equally or only the actor. However, whether such a fixed choice matches how the agent is actually for...
2. **Key Technical Contributions:** From Abstract: getting has rarely been examined. To examine this, we probe the actor, the critic, and the shared encoder of actor-critic agents throughout continual training. We find that forgetting is far from uniform. The critic's value error rises first, the policy's divergence follows, and the shared represent
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-14. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Scaling Native Robot Control in Foundation Models from Pre-Training to Real-Time Deployment](http://arxiv.org/abs/2612.22941v1)
**arXiv ID:** `2612.22941v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.22941v1) | **Published:** 2026-12-14
**Authors:** Manyuan Zhang, Pingrui Zhang, Jinjia Lin, Guanglu Wan, Jie Hu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Frontier models such as GPT-6 Astra show that vision-language models (VLMs) can control robots natively as robot-use agents (RUAs), directly outputting end-effector pose targets in native token space without external harnesses or continuous action heads. Yet existing open-weight RUAs apply RL direct...
2. **Key Technical Contributions:** From Abstract: ly to base VLMs without embodied pre-training or multi-task SFT, limiting generalization while requiring slow, multi-second chain-of-thought (CoT) reasoning at every step. We present SPAR (Scaling Pre-training for native Agentic Robot-use), a full-pipeline training paradigm and real-time inference s
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-14. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Just-in-Time Worlds: An Agentic World Model That Grows Where You Go](http://arxiv.org/abs/2612.22951v1)
**arXiv ID:** `2612.22951v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.22951v1) | **Published:** 2026-12-14
**Authors:** Canyu Zhao, Xunzhi Xiang, Zhu Yu, Wenbo Hu, Kunhao Liu et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** We aim for a world that is not authored in advance but grows wherever the user goes. Such a just-in-time world must create new regions before the user arrives, respond to interactions, and keep evolving outside the current view. Video models generate realistic detail but keep no explicit world state...
2. **Key Technical Contributions:** From Abstract:  to preserve such changes, whereas coding agents can build and update explicit worlds but cannot practically model every surface and motion in real time. Combining the two requires an interface that agents can construct fast enough to stay ahead of the user and video models can learn from, yet exist
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-14. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Training-Seed Sensitivity in NeuralBoneReg: A Training- Free Distance-Grid Alternative](http://arxiv.org/abs/2612.22913v1)
**arXiv ID:** `2612.22913v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.22913v1) | **Published:** 2026-12-14
**Authors:** Hamed Amini, Shohreh Kasaei

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Matching a preoperative human bone model with incomplete and noisy intraoperative points is an important task in computer-assisted orthopedic surgery. However, the similar shapes of long bones can make registration difficult by creating local minima. The NeuralBoneReg method learns an unsigned dista...
2. **Key Technical Contributions:** From Abstract: nce field (UDF) for each bone without using paired data. Yet its results may change depending on the training seed. In this study, the effect of training seeds is measured, and the trained UDF is compared with a training-free precomputed point-cloud distance grid (PDG), combined with caching and pla
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-14. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Provenance Tracing for World Models: Was This Agent Trained in My World Model?](http://arxiv.org/abs/2612.22953v1)
**arXiv ID:** `2612.22953v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.22953v1) | **Published:** 2026-12-14
**Authors:** Bihe Zhao, Xun Wang, Franziska Boenisch, Adam Dziedzic

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** World models have become foundational environments for agent training, as training in imagination is more efficient than collecting expensive real-world interactions. However, no existing mechanism can verify whether a deployed agent originated from a specific world model. We propose DreamPrint, the...
2. **Key Technical Contributions:** From Abstract:  first method to trace agents to the world model they were trained in. We watermark the world model by planting key-dependent signals into the policies of agents trained inside it. The watermark can later be recovered by querying the agent alone to determine whether the agent was trained in a given 
3. **Methodology & Architecture:** Categories: cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-14. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching](http://arxiv.org/abs/2612.22935v1)
**arXiv ID:** `2612.22935v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.22935v1) | **Published:** 2026-12-14
**Authors:** Nengneng Yu, Peiqing Chen, Yuchen You, Sixian Xiong, Yibo Zhao et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Self-hosted mixture-of-experts (MoE) models on consumer GPUs increasingly serve concurrent users and parallel agents. Because their weights exceed GPU memory, local engines keep only an expert cache on the GPU, where it competes with request state for memory. Decode throughput therefore peaks at an ...
2. **Key Technical Contributions:** From Abstract: interior batch size that shrinks as contexts grow, and existing engines miss it: serial execution forfeits up to 6.35x decode throughput, and datacenter-style continuous batching loses up to 1.86x. We present BigRabbit, an offloaded MoE serving engine that keeps the batch right-sized throughout serv
3. **Methodology & Architecture:** Categories: cs.AI, cs.MA, cs.OS, cs.PF, cs.SE. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-14. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
