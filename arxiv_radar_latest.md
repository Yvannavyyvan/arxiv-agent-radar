# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-31 19:20:56 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [Understanding Hidden-State Structure for Latent Communication in Multi-Agent LLMs](http://arxiv.org/abs/2612.49102v1)
**arXiv ID:** `2612.49102v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.49102v1) | **Published:** 2026-12-30
**Authors:** Weibo Li, Xiyang Hu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Latent communication methods for multi-agent LLMs often split hidden states into shared and private components, yet how agents' internal representations differ, how shared context reshapes them, and whether private-labeled features capture agent-specific information remain unclear. We study three sa...
2. **Key Technical Contributions:** From Abstract: me-model agents on GSM8K and MATH. After answering independently, each agent answers again after reading its own prior answer (own history), one shared answer, or all three answers. We compare their final-layer, last-token states by within-question dispersion and by the share of variance outside a s
3. **Methodology & Architecture:** Categories: cs.AI, cs.CL, cs.MA. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-30. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation](http://arxiv.org/abs/2612.49083v1)
**arXiv ID:** `2612.49083v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.49083v1) | **Published:** 2026-12-30
**Authors:** Anikait Singh, Chelsea Finn, Aviral Kumar, Rémi Munos

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large language model (LLM) agents are increasingly deployed in open-ended environments where task objectives are under-specified and no task-specific evaluator is available. Reinforcement learning (RL) and inference-time search have driven major gains in verifiable domains such as math and coding, b...
2. **Key Technical Contributions:** From Abstract: ut these gains rely on a verification-generation (VG) gap: checking a solution is easier than producing one. In open-ended tasks, however, this gap cannot be assumed, because a verifier must first infer what constitutes success. This raises a central question: can an agent construct or widen such a 
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI, cs.CL, cs.MA. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-30. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Executable Financial Reasoning in the FinReason Cup: Program Induction and Rule-Based Audit Verification](http://arxiv.org/abs/2612.49058v1)
**arXiv ID:** `2612.49058v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.49058v1) | **Published:** 2026-12-30
**Authors:** Aditi Patodiya

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Template-generated reasoning benchmarks can state in each question the calculation it expects. We present an executable-reasoning pipeline for such benchmarks that calls no language model at prediction time. It identifies each question's template from its number-masked text, induces an exact-arithme...
2. **Key Technical Contributions:** contributions:
• An executable-reasoning pipeline for template-generated
problems that answers every case by executing a pro-
gram, with no language-model call at prediction time,
instantiated for Task 1: rational-aware shape identification
with zero conflicting keys, a five-stage exact program
build whose search alone validates 283 of 290 template
finals, a serialisation and answer policy derived from
the scorer’s own code, and AI-assisted, author-reviewed
programs for the 116 hidden templates. Every score
comes from the organizers’ unmodified tooling, whose
published baseline figures our harness reproduces to the
last digit (Sections III and IV).
• A measured limit of program induction from solved ex-
amples, and the check that catches it
3. **Methodology & Architecture:** Categories: cs.SE, cs.CL, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** CONCLUSION
An executable-reasoning pipeline that builds one exact pro-
gram per template from eleven solved instances and the stated
recipes matches every final answer and step of the cup’s gold-
withheld development leaderboard, but exact agreement with
those instances does not by itself show that a formula is right.
On 101 of the 290 templates the labelled draws share a relation
that evaluation draws break, and on 38 the search selected a
formula that reproduces every labelled instance yet contradicts
the recipe the question states. A held-out rebuild from the
same labelled pool misses 76 of its 86 such components: the
withheld draw shares the sampler. A scan for exact parameter
relations locates the risk, and the stated-recipe check on t
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Do We Need Agents at Test Time? Rethinking Agentic Vision-and-Language Navigation](http://arxiv.org/abs/2612.49133v1)
**arXiv ID:** `2612.49133v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.49133v1) | **Published:** 2026-12-30
**Authors:** Liwei Zhu, Sen Wang, Leyan Zhou, Yunfei Bao, Miao Kang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Does adaptive navigation require a planning agent at test time? Existing agentic vision-and-language navigation (VLN) methods rely on online reasoning to orchestrate skills, verify task progress, and recover from deviations. We observe that, while navigation tasks vary, much of their decision logic ...
2. **Key Technical Contributions:** From Abstract: is shared across instructions and environments. This motivates \textbf{A2G} (\textbf{A}gents to \textbf{G}raphs), a framework that shifts agentic reasoning from online decision-making to offline policy construction. A2G compiles navigation experience into a reusable, executable policy graph through 
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-30. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [RestoreJev: Learning Agentic Image Restoration with System One Decisions](http://arxiv.org/abs/2612.49100v1)
**arXiv ID:** `2612.49100v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.49100v1) | **Published:** 2026-12-30
**Authors:** Song Fei, Tian Ye, Sicheng Yang, Wenxue Li, Lei Zhu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Real-world photographs often exhibit interacting degradations, making restoration quality sensitive to the order of operations. For many restoration agents, planning with language or vision-language models and testing candidate tools introduce substantial inference latency. We introduce RestoreJev, ...
2. **Key Technical Contributions:** From Abstract: which reformulates agentic image restoration as sequential decision making under Jev's System One paradigm. Given the current image and goal, RestoreJev predicts a probability distribution over 23 tools spanning eight degradation types and the option to stop in one forward pass. A tool's contributio
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-30. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [A Unified 3D Generation Model for the Agent Era](http://arxiv.org/abs/2612.49085v1)
**arXiv ID:** `2612.49085v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.49085v1) | **Published:** 2026-12-30
**Authors:** Jianfeng Xiang, Sicheng Xu, Ruicheng Wang, Zelong Lv, Yue Dong et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** In the agent era, 3D creation is increasingly shifting from single-pass synthesis toward closed-loop workflows that flexibly compose generation, inspection, and modification. Existing 3D generative systems, however, typically rely on specialized models trained for individual stages of a predefined w...
2. **Key Technical Contributions:** From Abstract: orkflow. We introduce TRELLIS.3, a unified 3D generative foundation model that decouples model training from workflow design. We formulate diverse 3D operations as conditional geometry generation within a designated spatial domain, guided by semantic references, 3D spatial cues, and clean geometric 
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-30. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [GraphSim: A Library for GNN-based Rigid-Body Physics Prediction](http://arxiv.org/abs/2612.49119v1)
**arXiv ID:** `2612.49119v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.49119v1) | **Published:** 2026-12-30
**Authors:** Zongyao Yi, Joachim Hertzberg, Martin Atzmueller

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing. This encode-process-decode pipeline is shared by several published methods, but only as separate codebases, ...
2. **Key Technical Contributions:** From Abstract: if publicly available at all, which makes them hard to compare and benchmark. We present GraphSim, a PyTorch library in which these GNN models share one common pipeline with interchangeable graph building methods and decoding specifications. The models can therefore be directly compared and serve as
3. **Methodology & Architecture:** Categories: cs.RO, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-30. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [QMimic: Simple and Fast Humanoid Motion Tracking with Model-Free Off-Policy Reinforcement Learning](http://arxiv.org/abs/2612.49114v1)
**arXiv ID:** `2612.49114v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.49114v1) | **Published:** 2026-12-30
**Authors:** Thomas Bi, Carmelo Sferrazza, Raffaello D'Andrea

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** A single policy that tracks more than 100,000 humanoid motions can now be trained within minutes on a single GPU. Most existing methods do so by backpropagating through a learned world model or a differentiable simulator. In this report, we show that model-free off-policy reinforcement learning can ...
2. **Key Technical Contributions:** From Abstract: do the same without a world model or simulator gradients. We present QMimic, which scales up HE-FastSAC, a recent off-policy method, and uses a simplified motion sampler. On the 129,514 motions of BONES-SEED, QMimic learns to track every motion with a simulated Unitree G1 in 10 minutes on one RTX 50
3. **Methodology & Architecture:** Categories: cs.RO, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-30. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Learning with empirical measures: practical transformers with universality guarantees](http://arxiv.org/abs/2612.49054v1)
**arXiv ID:** `2612.49054v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.49054v1) | **Published:** 2026-12-30
**Authors:** Maria-Luiza Vladarean, Pouria Fatemi, Suvrit Sra

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** We propose the Quantile Transformer, a transformer-based architecture for learning with empirical measures. This architecture alleviates the computational burden of existing transformer layers for this task, which either require all-to-all particle interactions or rely on expensive optimal transport...
2. **Key Technical Contributions:** From Abstract:  subprocedures. For measures on $\mathbb R$, we encode each empirical measure as a finite-dimensional token derived from order statistics and establish universal approximation guarantees for continuous maps on compact classes. For measures on $\mathbb R^d$, we extend both the construction and the un
3. **Methodology & Architecture:** Categories: cs.LG, stat.ML. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-30. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Center Then Whiten: Benchmarking Frozen ViTs on Dense Matching](http://arxiv.org/abs/2612.49134v1)
**arXiv ID:** `2612.49134v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.49134v1) | **Published:** 2026-12-30
**Authors:** Luca Scharr, Pablo Acuaviva, Paolo Favaro

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Finding the same point in two views of a scene is a natural test of a vision model. Yet cosine matching with frozen vision transformers can favor unrelated points simply because they occupy the same image location. Consider how DINOv2 and DINOv3 compare on two dense matching benchmarks, NAVI and SPa...
2. **Key Technical Contributions:** From Abstract: ir-71k. DINOv3 scores slightly higher on both if we extract its features before final normalization and lower if we extract them afterward. Subtracting each location's mean feature over unlabeled images removes both reversals. Even then, rescaling one feature axis can change a match. We prove that w
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-30. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
