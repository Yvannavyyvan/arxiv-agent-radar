# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-01 00:47:35 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [Bench the Weights: Can AI Agents Debug Neural Networks?](http://arxiv.org/abs/2611.37936v1)
**arXiv ID:** `2611.37936v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2611.37936v1) | **Published:** 2026-11-27
**Authors:** Robin Faro, Antonio Lopardo, Andrea Miele, Aurelien Lucchi, Ilija Bogunovic

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Weight-space programming, the ability to read a network's weights and edit them directly without gradients, is an emerging capability of coding agents. We introduce Bench the Weights, a benchmark that tests whether AI agents can debug neural networks in weight space. Each of its 42 problems is a pub...
2. **Key Technical Contributions:** From Abstract: lic pretrained network, from seven domains and with up to 230 million parameters, in which a bug-injection agent has placed two or three targeted bugs. The bugs touch at most 3% of the weights, are hard to spot, resist simple workarounds and can be reversed exactly. A solver agent receives the modif
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-11-27. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields](http://arxiv.org/abs/2611.37941v1)
**arXiv ID:** `2611.37941v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2611.37941v1) | **Published:** 2026-11-27
**Authors:** Xiaoshen Han, Jiahang Cao, Xinghang Li, Tao Kong, Hang Lai et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Everyday manipulation requires both reasoning and dexterity. A robot must interpret vague instructions, distinguish targets from similar distractors, keep track of progress, and plan spatial arrangements, while also performing precise, coordinated actions. Vision-language model (VLM) agents handle t...
2. **Key Technical Contributions:** From Abstract: he reasoning well, but they are too slow and coarse for real-time control, whereas visuomotor policies show the opposite strengths. We present COMPASS (COMpiled Potentials for Action Selection and Steering), which bridges agentic reasoning and dexterous control through compiled task fields. Before e
3. **Methodology & Architecture:** Categories: cs.RO, cs.AI, cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-11-27. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses](http://arxiv.org/abs/2611.37957v1)
**arXiv ID:** `2611.37957v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2611.37957v1) | **Published:** 2026-11-27
**Authors:** Sohee Yang, Selcuk Gun, Nora Kassner, Rafael Mosquera-Gómez, Minsuk Chang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** As agents improve, users delegate increasingly complex tasks involving sequences of tool calls across multiple services. These requests are often incomplete or constrained, requiring agents to ask for clarification or follow instructions that change how they ordinarily use tools and communicate. Mor...
2. **Key Technical Contributions:** From Abstract: eover, users often make requests through end-user harnesses, such as Hermes and OpenClaw, which change how models act. Therefore, a tool-use benchmark for such tasks must use realistic service interfaces, support multi-turn user interaction, assess instruction-based behavioral steering, and compare 
3. **Methodology & Architecture:** Categories: cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-11-27. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments](http://arxiv.org/abs/2611.37955v1)
**arXiv ID:** `2611.37955v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2611.37955v1) | **Published:** 2026-11-27
**Authors:** Anqi Li, Yijia Weng, Yang You, Yining Hong, Leonidas Guibas

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** A robot in a household faces heterogeneous uncertainty: unknown object locations, unstated arrangement preferences, and a housemate who might move things by unclear habits. Such settings require planning that is grounded in imagination: driven not only by the observed state, but also by beliefs abou...
2. **Key Technical Contributions:** From Abstract: t task-relevant unknowns. This leads to two challenges: identifying and representing the task-relevant unknowns among the unbounded possibilities of an open world and revising them from new observations. To address these challenges, we propose BeliefAct, an LLM-based planning framework that identifi
3. **Methodology & Architecture:** Categories: cs.AI, cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-11-27. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks](http://arxiv.org/abs/2611.37917v1)
**arXiv ID:** `2611.37917v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2611.37917v1) | **Published:** 2026-11-27
**Authors:** Samuel Simko, Punya Syon Pandey, Zhijing Jin, Bernhard Schölkopf

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Automated red-teaming of Large Language Models (LLMs) commonly relies on attack success rates (ASR) as a proxy for real-world harm, implicitly assuming that judge-detected violations correspond to actionable risk. In practice, safety judges are imperfect, and outputs that satisfy automated criteria ...
2. **Key Technical Contributions:** From Abstract: for harm can vary widely in their operational usefulness. In this work, we investigate whether model failure modes can be reshaped so that, when defenses fail, they preferentially produce reduced-actionability outputs rather than highly actionable harm. Inspired by honeypots in computer security, we
3. **Methodology & Architecture:** Categories: cs.CL, cs.AI, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-11-27. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [A Proactive Longitudinal Clinical Agent for ICU Monitoring](http://arxiv.org/abs/2611.37906v1)
**arXiv ID:** `2611.37906v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2611.37906v1) | **Published:** 2026-11-27
**Authors:** Qian Yang, Pengcheng Qiu, Qiaoyu Zheng, Kai Wang, Shanhua Tang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Intensive care unit (ICU) monitoring requires continuous integration of evolving patient records, yet conventional alarm systems lack comprehensive contextual explanations and patient-specific adaptability, generating redundant alerts and still burdening clinicians with repeated review. We developed...
2. **Key Technical Contributions:** From Abstract:  ICUGuardian, a longitudinal clinical agentic assistant powered by large-language models. It is a multi-agent system with chronological clinical memory that coordinates ICU-specific tools and draws on clinical guidelines to support proactive monitoring and free-text interaction with clinicians. In t
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-11-27. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation](http://arxiv.org/abs/2611.37948v1)
**arXiv ID:** `2611.37948v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2611.37948v1) | **Published:** 2026-11-27
**Authors:** Yaobo Liang, Lin Luo, Chengtang Yao, Zhenhua Liu, Xi Chen et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Since the emergence of vision-language-action (VLA) models, research in generalist robot manipulation has increasingly focused on more complex models, incorporating diverse priors and broader modeling frameworks. While they have delivered increasingly strong results, we investigate how far a simple,...
2. **Key Technical Contributions:** From Abstract:  general-purpose VLA architecture can go through effective supervision and pretraining. We present CogACT2, a deliberately simple VLA model for generalist robot manipulation. Our model combines a vision-language model with an action transformer and contains only 2.4B total parameters. We curate hete
3. **Methodology & Architecture:** Categories: cs.RO, cs.AI, cs.CV, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-11-27. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090](http://arxiv.org/abs/2611.37942v1)
**arXiv ID:** `2611.37942v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2611.37942v1) | **Published:** 2026-11-27
**Authors:** Stephen Chung, Wenyu Du

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** It is now common to post-train large language models with reinforcement learning with verifiable rewards (RLVR), but its heavy memory use, and hence high cost, is an important bottleneck for RLVR research and a major expense in training frontier models. We introduce PocketRL, a low-cost, memory-effi...
2. **Key Technical Contributions:** From Abstract: cient RLVR code base that trains a 7B model on a single RTX 5090 and a 27B model on only four, without CPU offloading. PocketRL combines two ideas. First, we project each layer's gradient and optimizer state onto a small basis fitted to the layer's input activations by a QR factorisation, which we c
3. **Methodology & Architecture:** Categories: cs.LG, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Limitations
Our empirical evidence is limited to six mathematics test sets evaluated on one model family at the 1.5B, 7B,
and 27B scales. Evaluating even larger models would be valuable, but it was beyond our available resources.
The cost savings also depend on GPU rental prices and availability, both of which fluctuate and are outside
our control.
20
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [A Quantum Duality for Grokking Transformers](http://arxiv.org/abs/2611.37934v1)
**arXiv ID:** `2611.37934v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2611.37934v1) | **Published:** 2026-11-27
**Authors:** Yu-An Chen, Henry Liao, Jerry Yao-Chieh Hu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** We present a quantum duality for Transformers, and use it to study Grokking. This duality originates from the exact correspondence between the kernel formulation of Transformers and coherent-state representation of bosonic quantum dynamical systems. We highlight its usefulness through a quantum-chao...
2. **Key Technical Contributions:** From Abstract: s-style analysis of Grokking in Transformer training dynamics. In particular, we introduce $\underline{E}$qual-$\underline{T}$ime-$\underline{O}$rdered $\underline{C}$orrelator (ETOC) to characterize the memorization-generalization transitions in Grokking. Our key insight is - ETOC predicts and loca
3. **Methodology & Architecture:** Categories: cs.LG, cond-mat.dis-nn, cs.AI, hep-th, quant-ph. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-11-27. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Sat3D-Bench: Benchmarking Large-Scale 3D Scene Generation from a Single Satellite Image](http://arxiv.org/abs/2611.37929v1)
**arXiv ID:** `2611.37929v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2611.37929v1) | **Published:** 2026-11-27
**Authors:** Congyi Fan, Dezhi Zhu, Youtian Lin, Xuanjia Zhao, Pengming Feng et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Generating a large-scale 3D urban scene from a single satellite image requires preserving scene-wide layout, surface appearance, and relative vertical structure. Visual plausibility alone does not establish fidelity to the corresponding environment, motivating evaluation against paired 3D references...
2. **Key Technical Contributions:** From Abstract: . We introduce Sat3D-Bench, a benchmark comprising 550 high-quality pairs of satellite images and textured 3D urban scenes curated from approximately 56K candidate 3D scenes. The selected scenes span 29 cities across five continents, with scene extents ranging from 100 to 1,000 m. Predictions and re
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-11-27. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
