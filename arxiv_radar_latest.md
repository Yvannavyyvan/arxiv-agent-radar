# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-29 19:29:14 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [Probabilistic Reasoning Over Visual Evidence for Compositional VQA](http://arxiv.org/abs/2612.45335v1)
**arXiv ID:** `2612.45335v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.45335v1) | **Published:** 2026-12-28
**Authors:** Maxwell Nickell, Zhi Tu, Jimson Huang, Tianyi Zhang

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Training-free compositional methods answer visual questions by chaining pretrained vision and language models to collect intermediate evidence and compose answers. Methods that execute a program to answer a question make hard decisions on each perception, discarding its uncertainty, while methods th...
2. **Key Technical Contributions:** contributions:
C1 We introduce PROVE, a training-free neuro-symbolic framework for compositional VQA that
represents adaptively collected visual evidence as calibrated probabilistic facts in a Bayesian
network and answers by exact inference with ProbLog.
C2 We propose an adaptive evidence collection module guided by the query and history of actions,
which collects evidence without making a hard decision on any perception and without a fixed
evidence collection strategy.
C3 We show that, under matched components, PROVE outperforms six training-free compositional
methods on five benchmarks, gains most from preserving uncertainty on borderline perceptions,
outperforms the non-thinking VLMs it is built on, and improves with the LLM’s reasoning.
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-28. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models](http://arxiv.org/abs/2612.45380v1)
**arXiv ID:** `2612.45380v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.45380v1) | **Published:** 2026-12-28
**Authors:** Kinga Tshering, Sumon Das, Shahriyar Zaman Ridoy, Md. Samiul Alim, Azmine Toushik Wasi et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Fine-tuning can raise a benchmark score while lowering answer accuracy: on GSM8K, supervised fine-tuning (SFT) of Gemma 2 2B raises joint success, the share of responses that the evaluator both accepts and marks correct, by 9.11 percentage points, yet lowers extracted-answer accuracy by 10.89 points...
2. **Key Technical Contributions:** From Abstract:  on the same questions. We introduce the Paired Acceptance-Correctness Audit (PACA), which pairs responses before and after SFT and tracks acceptance and correctness separately. Auditing 15 checkpoints (270M-8B) on three English benchmarks with 300 questions, and five of them on 600 further question
3. **Methodology & Architecture:** Categories: cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-28. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [SWWC-BNF: A Computable Six-Writings Formalism for Chinese Word-Level Morphology, from In-Context Learning to Fine-Tuned Internalization in LLMs](http://arxiv.org/abs/2612.45349v1)
**arXiv ID:** `2612.45349v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.45349v1) | **Published:** 2026-12-28
**Authors:** Li Weigang, Felipe Ofugi Hara, Ana Sofia Schweizer Silvestre, Jaqueline Vasconcelos Braga, Claudio Reis Rodrigues et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large language models (LLMs) read Chinese compounds as subword tokens, leaving the relation between characters implicit: jisuan 'to calculate' and suanji 'to scheme' share their characters but not their structure. SWWC-BNF (Six-Writings Word Coding in Backus-Naur Form) makes this structure explicit,...
2. **Key Technical Contributions:** From Abstract:  writing each compound as a tree of operators; with its character-level counterpart SWPC-BNF, it gives Chinese a recursive representation that is interpretable and computable. We present the complete v2.2 formalism, with 29 operators in four layers. In earlier work, commercial LLMs applied the gramm
3. **Methodology & Architecture:** Categories: cs.CL, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-28. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Nearly Minimax Optimal Reinforcement Learning for Two-Player Zero-Sum Linear Markov Games](http://arxiv.org/abs/2612.45316v1)
**arXiv ID:** `2612.45316v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.45316v1) | **Published:** 2026-12-28
**Authors:** Xuheng Li, Qiwei Di, Qingyue Zhao, Quanquan Gu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** We study online reinforcement learning in episodic two-player zero-sum Markov games with linear function approximation, where the transition kernel and the reward function are linear in a known $d$-dimensional feature map. For $K$ episodes of horizon $H$, the best known computationally efficient alg...
2. **Key Technical Contributions:** From Abstract: orithm has $\tilde{O}(d^{3/2}H^2\sqrt{K})$ regret, which is a factor of $\sqrt{dH}$ larger than the lower bound $Ω(d\sqrt{H^3K})$. In single-agent linear Markov decision processes, this gap has been closed by variance-weighted regression (He et al., 2023; Agarwal et al., 2023), which requires varian
3. **Methodology & Architecture:** Categories: cs.LG, cs.GT, math.OC, stat.ML. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-28. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Reelvolve: Recursively Self-Evolving Code-Video Agents](http://arxiv.org/abs/2612.45391v1)
**arXiv ID:** `2612.45391v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.45391v1) | **Published:** 2026-12-28
**Authors:** Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the interaction timing specif...
2. **Key Technical Contributions:** From Abstract: ied in code while faithfully reproducing the proxy video's crude appearance. This makes it difficult to handcraft a general strategy for deciding what code should explicitly control, to what extent, and how to convey these constraints to the video model. Thus, we propose Reelvolve, a framework for r
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Conclusion
In this work, we introduced Reelvolve, a framework for
recursively self-evolving code-video agents. By represent-
ing production strategies shared across tasks as evolvable
programs, Reelvolve enables agents to conduct autonomous
experiments, accumulate knowledge from generation feed-
back, and jointly refine scene construction and video condi-
tioning at different levels of granularity. We further intro-
duced CVRSI-Bench to systematically evaluate recursive
self-improvement in code-video agents. Experiments across
two video foundation models demonstrate that Reelvolve im-
proves both spatiotemporal control and video quality while
keeping all foundation model parameters fixed. Our find-
14
Reelvolve: Recursively Self-Evolving Co
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [CodePlot-CoT-R1: Reinforced Mathematical Visual Reasoning By Thinking with Code-Driven Images](http://arxiv.org/abs/2612.45386v1)
**arXiv ID:** `2612.45386v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.45386v1) | **Published:** 2026-12-28
**Authors:** Chengqi Duan, Kaiyue Sun, Rongyao Fang, Ke Wang, Zhekai Chen et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Mathematical reasoning often requires visual constructions, such as auxiliary lines or function plots. Text-only reasoning cannot directly inspect these constructions, while generating images in pixel space offers limited control over geometric relationships. We present CodePlot-CoT-R1, a framework ...
2. **Key Technical Contributions:** From Abstract: that interleaves mathematical reasoning with executable plotting code. The model observes each rendered figure before continuing its derivation. We construct Math-VR, a bilingual dataset and benchmark with 89,075 distinct problems, and develop MatplotCode to convert diagrams into plotting scripts fo
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Limitations
Limited by the scale of its training data and its model capacity,
MatplotCode can struggle to reproduce complex diagrams
accurately. When generating plots, the model specifies point
coordinates directly in Python, so the produced plot may not
exactly satisfy geometric constraints such as collinearity or
equal distances. As shown in Figure 9, when solving a midpoint-
quadrilateral problem with AC = BD, the model correctly
identifies EF GH as a rhombus but places midpoint H slightly
off segment AD in the rendered plot. While VLM figure-quality
rewards largely suppress severe plotting defects, integrating
symbolic geometry solvers to enforce strict incidence relations
remains a promising avenue for future work.
VII. CONCLUSION
In t
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Low-Data Visual Adaptation with Strong Full Fine-Tuning and Ensembling Baselines](http://arxiv.org/abs/2612.45329v1)
**arXiv ID:** `2612.45329v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.45329v1) | **Published:** 2026-12-28
**Authors:** Hadi Alsibassi, Nawaf Ahmed, Hassan Ismail

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Vision foundation models adapted using parameter-efficient fine-tuning (PEFT) have been reported to outperform conventional full fine-tuning (FFT) baselines on low-data benchmarks such as VTAB-1K. This has been attributed to overfitting caused by tuning all parameters of a model on limited data, a p...
2. **Key Technical Contributions:** From Abstract: roblem thought to be avoided by PEFT's restriction on trainable parameters acting as an implicit regularizer. We revise the VTAB-1K FFT baselines of four published pipelines. Without restricting trainable parameters, our revisions overturn the method rankings in two pipelines and reduce PEFT's advan
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-28. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Trading Off Autonomy and Learning with Adaptive LLM Cascades](http://arxiv.org/abs/2612.45373v1)
**arXiv ID:** `2612.45373v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.45373v1) | **Published:** 2026-12-28
**Authors:** Yilun Hua, Yoav Artzi

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** We present an adaptive system where two models, a large teacher and a small student, form a cascade in an online deployment scenario. As the queries stream in, a router decides whether the teacher model is needed for each query. We continually update the router and distill from the stronger, larger ...
2. **Key Technical Contributions:** From Abstract: model to the smaller student, whenever the larger model is queried. This creates a non-stationary system, with both the router and the student constantly adapting. The process trades off the overall performance of the system and the autonomy of the small model, which reflects the privacy of the comp
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-28. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation](http://arxiv.org/abs/2612.45392v1)
**arXiv ID:** `2612.45392v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.45392v1) | **Published:** 2026-12-28
**Authors:** Shangzhe Di, Zeren Jiang, Junyu Xie, Dima Damen, Andrew Zisserman et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Camera-controlled video generators simulate only what a camera sees. Once objects or ongoing actions leave the view, off-screen dynamics stall, breaking consistency across time and cameras. We trace this failure to state representation: these models passively cache past observations rather than mode...
2. **Key Technical Contributions:** From Abstract: ling an underlying world, so unseen dynamics cannot progress coherently. We present Evo4D, an agentic framework that represents the world explicitly as an executable 4D scene program in Blender. Given a first frame and a prompt, a coding agent reconstructs the visible 3D scene, extends it into unsee
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Limitations
We summarize the main limitations of Evo4D along three
axes: the procedural 4D scene program, proxy-guided video
translation, and overall system requirements.
Expressiveness of the 4D scene program. Because
the coding agent generates the 4D scene procedurally in
Blender without external 3D assets or textures, its geom-
etry, materials, and lighting only approximate the input
image I0, leaving photorealistic appearance synthesis to
the downstream video model. Moreover, scene dynam-
ics are bounded by what the agent can author program-
matically through keyframes, constraints, and rigid-body
simulation: non-rigid and continuous phenomena—such
as capillary wicking, melting, soft-body deformation, and
fluid dynamics—are approximated
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](http://arxiv.org/abs/2612.45377v1)
**arXiv ID:** `2612.45377v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.45377v1) | **Published:** 2026-12-28
**Authors:** Chongyu Fan, Gaowen Liu, Ramana Rao Kompella, Sijia Liu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control. End-to-end policies, i.e., vision-language-action models (VLAs) and world-action models (WAMs), entangle 3D geometry and kinematics inside their weights and degrade un...
2. **Key Technical Contributions:** From Abstract: der spatial perturbations. Frontier-model agents incur high API costs and latency. Compact vision-language model (VLM) agents rely on external SAM 3 detectors and auxiliary VLAs, or discretize outputs into coarse step tokens. We introduce PodeRUA, a robot-use agent (RUA) built on code at every stage
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-28. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
