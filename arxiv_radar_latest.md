# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-30 18:55:29 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State](http://arxiv.org/abs/2612.47118v1)
**arXiv ID:** `2612.47118v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.47118v1) | **Published:** 2026-12-29
**Authors:** Haowen Sun, Yiwei Zhang, Ruian Zeng, Yanran Zhang, Wenzhao Zheng et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Multi-agent world models aim to generate consistent observations of a shared, evolving environment from different viewpoints. However, the limited coverage of individual perspective views makes it difficult to maintain global consistency across agents even when individual predictions are plausible. ...
2. **Key Technical Contributions:** From Abstract: Our key insight is to reformulate multi-agent generation as joint prediction of an explicit shared scene state and the agents' observations. We use panoramic video since it provides context in all viewing directions while retaining the 2D frame structure used by pretrained video generators. Based on
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-29. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots](http://arxiv.org/abs/2612.47105v1)
**arXiv ID:** `2612.47105v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.47105v1) | **Published:** 2026-12-29
**Authors:** Xiangru Jian, Zhiang Wu, Lingwei Gu, Wei Pang, Jimmy Lin et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update. Existing CUAs generate repetitive outputs during decoding and rely on fixed post-action delays, making them inefficient and leaving the GPU underutilized. To address these b...
2. **Key Technical Contributions:** From Abstract: ottlenecks, we introduce EchoCUA, a lossless acceleration system that reuses earlier responses to accelerate decoding and repurposes post-action waits for speculative early inference. During decoding, EchoCUA merges candidate continuations retrieved from earlier responses with those from a lightweig
3. **Methodology & Architecture:** Categories: cs.CL, cs.AI, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-29. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Trojan Workers in Decentralized LLM Inference](http://arxiv.org/abs/2612.47153v1)
**arXiv ID:** `2612.47153v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.47153v1) | **Published:** 2026-12-29
**Authors:** Niccolò Ronchetti

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Decentralized AI worms such as Akvan shard an open-weight large language model (LLM) across compromised edge and IoT devices to generate exploits without a central server or kill switch. Because the weights are public, a defender can join the swarm with a honeypot (Trojan) worker hosting one interio...
2. **Key Technical Contributions:** From Abstract: r layer to quietly sabotage generated code. Prior work assumes peer-to-peer activation monitors easily catch fake workers. We test whether a Trojan worker can evade those monitors and still achieve defensive disruption. We run an exact local simulation of layer-sharded inference on two open-weight m
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI, cs.CR. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-29. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Grounding Video Understanding in 4D Motion Evidence](http://arxiv.org/abs/2612.47136v1)
**arXiv ID:** `2612.47136v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.47136v1) | **Published:** 2026-12-29
**Authors:** Xuejun Zhang, Jiateng Liu, Jeonghwan Kim, Cheng Qian, Jiarui Yao et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Despite recent advances in video understanding, vision-language models (VLMs) still struggle to understand and reason about motion. A key challenge is establishing how a scene changes across frames and connecting those dynamics to the objects and events referenced by a question. To address this chal...
2. **Key Technical Contributions:** From Abstract: lenge, we propose a training-free framework that grounds video understanding in motion evidence from a frozen 4D perception model. Our query grounding localizes the relevant objects over time, while object-initialized point tracking establishes correspondences across frames. These correspondences su
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-29. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations](http://arxiv.org/abs/2612.47164v1)
**arXiv ID:** `2612.47164v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.47164v1) | **Published:** 2026-12-29
**Authors:** Suhwan Choi, Jaeyoon Jung, Seonghu Jeon, Woojin Cheong, MinSeo Kim et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Frontier vision-language models (VLMs) can control robots through their native text interface even on tasks that require memory and reasoning. On RoboMME, zero-shot success reaches 92.1% for GPT-6 Astra but only 2.6-18.5% for the three open-weight robot control VLMs we evaluate. We introduce WoRV-0,...
2. **Key Technical Contributions:** Contributions
Figure 1. WoRV-0. A training demonstration (top), the model (middle) and results with compute cost (bottom).
Abstract
Frontier vision-language models (VLMs) can control robots through their native text interface even on tasks
that require memory and reasoning. On RoboMME, zero-shot success reaches 92.1% for GPT-6 Astra but
only 2.6–18.5% for the three open-weight robot control VLMs we evaluate. We introduce WoRV-0, a compact
9B VLM trained in simulation to remember, reason and act. It remembers evidence that is no longer visible,
infers rules from the outcomes of its actions and controls the robot through Adaptive Keypose, a text-based
action representation that specifies how to move and when to request feedback. Our data engi
3. **Methodology & Architecture:** Categories: cs.RO, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-29. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Neural networks in contact geometry](http://arxiv.org/abs/2612.47119v1)
**arXiv ID:** `2612.47119v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.47119v1) | **Published:** 2026-12-29
**Authors:** Mark Lowell, Kevin Sackel, Michael G. Sullivan

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** This article introduces contact neural nets (ContNN) and proves they satisfy the universal approximation theorem in the space of (co-orientation preserving) contactomorphisms of $\R^{2n+1}.$ It suffices to use two types of contact layers, each with a single hidden neuron (a fixed nonaffine single-va...
2. **Key Technical Contributions:** From Abstract: riable function between two trainable affine maps). A forthcoming version of this article includes some applications. The article contains both a conventional proof and a Lean proof.
3. **Methodology & Architecture:** Categories: stat.ML, cs.LG, math.SG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-29. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models](http://arxiv.org/abs/2612.47121v1)
**arXiv ID:** `2612.47121v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.47121v1) | **Published:** 2026-12-29
**Authors:** Akshit Srivastava, Pin-Yu Chen

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large Language Models (LLMs) are widely used for distributed inference, where separate instances of the model, each serving their own users, such as LLM-powered devices across a hospital's wards or agents from a multi-agent system. Ideally, each of these instances needs safety guardrails trained cen...
2. **Key Technical Contributions:** From Abstract: trally on labelled data. However, these data are often inaccessible across deployments due to privacy and data-sharing constraints and dedicated guard models are often too large to run alongside small, locally deployed models. Hence, this paper presents Federated Inference Guardrail (FIG), a framewo
3. **Methodology & Architecture:** Categories: cs.LG, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-29. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Selection Regret: Validating Automatic Evaluators for Robot Policies](http://arxiv.org/abs/2612.47170v1)
**arXiv ID:** `2612.47170v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.47170v1) | **Published:** 2026-12-29
**Authors:** Dongda Li, Senem Velipasalar

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Automatic evaluators choose which robot policy to deploy, yet they are validated by rank correlation with real-robot success over three to eight policies. A rank correlation does not say whether the evaluator's top pick is the best policy or what a wrong pick costs. We introduce a decision-level aud...
2. **Key Technical Contributions:** contributions:
1. A decision-level audit for automatic evaluators. It validates an evaluator by the decision it supports. It
measures the cost of the pick with its uncertainty, the uncertainty of the reference, and how stable the pick
is, each against a named reference population and candidate set. It checks these measures on held-out
sessions, reweighted populations, and larger candidate sets.
2. An empirical study of published validations and of eight evaluators. We reconstruct all 82 published
evaluator–reality correlations and audit eight open-weight evaluator configurations on RoboArena and
ArmnetBench, which yields the conclusions above. We also show that the audit applies to a simulator’s
published results (
3. **Methodology & Architecture:** Categories: cs.RO, cs.AI, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-29. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Towards a Universal Sequence Embedding: A Multi-Domain, Multi-Task Benchmark for Self-Supervised Methods](http://arxiv.org/abs/2612.47169v1)
**arXiv ID:** `2612.47169v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.47169v1) | **Published:** 2026-12-29
**Authors:** Egor Surkov, Andrey Savochkin, Grigorii Gulii, Konstantin Sozykin, Dmitry Osin et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Self-supervised learning (SSL) aims to learn reusable representations. However, existing benchmarks, particularly for event-sequence data, provide limited evidence of how effectively the same pretrained encoder can serve multiple downstream tasks. The focus on individual domains also limits comparis...
2. **Key Technical Contributions:** From Abstract: ons of SSL objectives across different types of sequential data. We introduce a benchmark spanning 12 datasets, four domains, and 42 dataset-task settings. Using this benchmark, we evaluate seven SSL methods alongside two types of non-pretrained baselines, using one multi-objective hyperparameter se
3. **Methodology & Architecture:** Categories: cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-29. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Extraction of Adverse Drug Events Using Knowledge-enhanced Transformer-based Models](http://arxiv.org/abs/2612.47103v1)
**arXiv ID:** `2612.47103v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.47103v1) | **Published:** 2026-12-29
**Authors:** Yu Geng, Li Liu, William K. Cheung

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Adverse drug events (ADEs) pose a significant challenge to patient safety and call for advanced methods to identify and extract them from clinical notes. We investigate two innovative approaches to improving ADE extraction. The first uses biomedical knowledge graphs to guide model training through e...
2. **Key Technical Contributions:** From Abstract: mbedding space mapping. The second uses GPT to augment the training data and thereby distill knowledge from a large language model (LLM). Extensive experiments on the 2018 n2c2 dataset demonstrate that both approaches improve ADE detection while maintaining or improving model efficiency. Our finding
3. **Methodology & Architecture:** Categories: cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-29. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
