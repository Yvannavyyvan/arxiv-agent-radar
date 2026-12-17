# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-17 17:29:28 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [Mind and Hand: Unifying Visual Imagination and Tool Use for Visual Reasoning](http://arxiv.org/abs/2612.27115v1)
**arXiv ID:** `2612.27115v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.27115v1) | **Published:** 2026-12-16
**Authors:** Xinkun Wang, Linjie Li, Jiawei Gu, Ranjay Krishna

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Visual reasoning often benefits from intermediate visual steps. Multimodal models can obtain them through one of two routes: generating images themselves (visual imagination) or calling external programs that return images (visual tool use). However, existing visual reasoning models typically rely o...
2. **Key Technical Contributions:** From Abstract: n a single route, which has two drawbacks. No route works best across all tasks, and a model cannot turn to an alternative when its current route fails. We introduce ThinkMorph-MiHa (Mind and Hand), a single model that learns both, alongside direct answering and text reasoning. To make this possible
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-16. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [MOSAIC: Benchmarking Late-Bound Robotic Manipulation](http://arxiv.org/abs/2612.27226v1)
**arXiv ID:** `2612.27226v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.27226v1) | **Published:** 2026-12-16
**Authors:** Tingyi Yang, Yinghua Zhou, Hao Gu, Hao Dong, Maulik Bhatt et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insufficient, and only a t...
2. **Key Technical Contributions:** From Abstract: ask-dependent part of history is useful. Existing memory policies typically process the full history, yet more history is not better. Irrelevant past events distract execution while driving up GPU memory use and latency. To this end, prior methods commonly compress the entire history, which is lossy
3. **Methodology & Architecture:** Categories: cs.RO, cs.AI, cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-16. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [CARI: Chain-Aware Recursive Induction Towards Coherent Multi-Step Visual Reasoning](http://arxiv.org/abs/2612.27114v1)
**arXiv ID:** `2612.27114v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.27114v1) | **Published:** 2026-12-16
**Authors:** Chengtai Li, Huiwen Chen, Jianfeng Ren, Ruibin Bai, Yitian Zhao et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Prevailing Abstract Visual Reasoning (AVR) benchmarks rely on single-step dependencies, often reducing to superficial pattern matching. To address this, we introduce Chain-of-Abstract Visual Reasoning (CAVR), a new benchmark structuring AVR problems into interdependent chains requiring rule propagat...
2. **Key Technical Contributions:** From Abstract: ion across steps, including masked suffixes without ground-truth. Correspondingly, we propose Chain-Aware Recursive Induction (CARI), an end-to-end framework that reuses the same reasoning model across all steps via shared-parameter recurrent reasoning, operating within a learned rule space. The rec
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Future Work
We introduce CAVR, a 3× K chain-completion benchmark requiring long-horizon rule induction and multi-step recursive
extrapolation. To address its core challenges, i.e., coherent cross-step reasoning and transfer across heterogeneous
transformations, we propose CARI, which casts chain reasoning as shared-parameter state recursion. Its GARI block
couples differential contrastive attention, step-adaptive error gating, and shared dynamics for length-flexible generalization.
Experiments across all ten benchmarks (six CAVR and four standard AVR datasets) show CARI achieves 62.0% average
accuracy with only 1.85M parameters, outperforming DSRF (56.3%, 42.29M). Ablations and OOD evaluation confirm its
transferable rule representations.
F
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [You Only Denoise Once: $L_1$ Fine-Tuning for One-Step Action Prediction in World Action Models](http://arxiv.org/abs/2612.27170v1)
**arXiv ID:** `2612.27170v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.27170v1) | **Published:** 2026-12-16
**Authors:** Haodong Li, Shaoteng Liu, Wei Huang, Tianyu Wang, Chongjian Ge et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Recent advances in world action models (WAMs) have reduced the time spent on future imagination at inference. Yet many of these methods still retain iterative action denoising, which is becoming a major bottleneck of WAMs' inference efficiency. Simply reducing action denoising to one step can substa...
2. **Key Technical Contributions:** From Abstract: ntially degrade task success. We introduce L1FT ($L_1$-based one-step fine-tuning), a simple fine-tuning recipe that turns pretrained WAMs from iterative action denoising to one-pass prediction. L1FT directly supervises one-step denoised actions with only an $L_1$ loss against demonstrated action ch
3. **Methodology & Architecture:** Categories: cs.RO, cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Conclusion
As WAMs spend less time on future imagination at infer-
ence, iterative action denoising becomes a major source of
latency. Simply reducing action denoising to one step can
substantially degrade task success. We introduce L1FT, a
simple fine-tuning recipe for adapting pretrained WAMs to
one-pass action prediction through direct L1 supervision of
demonstrated action chunks. We evaluate L1FT on Fast-
WAM [31], ImageWAM [32], and FasterWAM [34], where
iterative action denoising dominates inference time. On
LIBERO [17] and RoboTwin 2.0 [7], L1FT matches or
exceeds the original multi-step policies’ average success
rates with substantially reduced inference latency. Hard-
ware acceleration reduces latency further. Real-world dy-
8
nami
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [PathMark: Structured Encoding and Two-Stage List Decoding for Multi-Bit LLM Watermarking](http://arxiv.org/abs/2612.27116v1)
**arXiv ID:** `2612.27116v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.27116v1) | **Published:** 2026-12-16
**Authors:** Yupeng Qiu, Han Fang, Ee-Chien Chang

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Multi-bit watermarking enables source tracing of large language model (LLM) outputs. However, even a single bit error can lead to incorrect attribution. Reliable source tracing therefore requires accurate recovery of the complete message. Some existing methods incur exponential decoding complexity, ...
2. **Key Technical Contributions:** From Abstract: while others struggle to recover complete messages despite high bit accuracy. This problem worsens under text editing, as these methods directly aggregate surviving watermark signals with noise. To address these challenges, we propose PathMark, a multi-bit watermarking framework that combines struct
3. **Methodology & Architecture:** Categories: cs.CR, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-16. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Fast 4D Image Registration with Time-Conditioned Implicit Neural Representations](http://arxiv.org/abs/2612.27099v1)
**arXiv ID:** `2612.27099v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.27099v1) | **Published:** 2026-12-16
**Authors:** Davis Marc Vigneault, Nina Maria Kerschbaumer, Charles Sillett, Gabriel Mistelbauer, Veit Sandfort et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Registration with implicit neural representations (INRs) has been extended from image pairs to image sequences; one such extension, Temporal-IDIR, conditions a single displacement-field network on time. However, its network is large (five hidden layers of 512 units) and slow to optimize, and the con...
2. **Key Technical Contributions:** From Abstract: tributions of its design features have not been systematically investigated. We build Fast Temporal-IDIR (ftIDIR), a time-conditioned INR, up from a minimal base by greedy forward selection with objective rules, then tune it for speed and minimal folding within a small accuracy margin, using a publi
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI, eess.IV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-16. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Conformal Prediction Under Calibration Data Leakage in Language Models](http://arxiv.org/abs/2612.27189v1)
**arXiv ID:** `2612.27189v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.27189v1) | **Published:** 2026-12-16
**Authors:** Renjitha Kulavil, Hari Prasad

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Conformal prediction is increasingly used to quantify uncertainty in language models. Its reliability, however, can be compromised when examples used for calibration have already been encountered during fine-tuning. The extent to which such exposure affects prediction coverage remains poorly underst...
2. **Key Technical Contributions:** From Abstract: ood. We investigate this problem through controlled experiments across 48 fine-tuned checkpoints spanning eight model-benchmark settings. By varying the calibration pool while holding the trained model and test questions fixed, we isolate the effect of calibration exposure on empirical coverage. Acr
3. **Methodology & Architecture:** Categories: cs.CL, cs.AI, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-16. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels](http://arxiv.org/abs/2612.27149v1)
**arXiv ID:** `2612.27149v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.27149v1) | **Published:** 2026-12-16
**Authors:** Jing Wang, Jie Shen, Amar Sra, Yiming Luo, Qiaomin Xie et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Medical researchers rely heavily on case reports for tracking rare diseases. These documents are the richest resources for applications such as finding early drug side effects, yet manual annotation of free-text reports is too expensive for large-scale statistical analysis. While LLMs can scale this...
2. **Key Technical Contributions:** From Abstract:  process up, they make imperfect classifications that bias the final count. In this work, we treat LLM annotations as biased pseudo-labels and apply prediction-powered inference (PPI) to correct the bias. The resulting label-efficient estimator uses a small set of expert labels ($\sim$100 reports) t
3. **Methodology & Architecture:** Categories: cs.LG, cs.CL, stat.ML. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** CONCLUSION
We presented a label-efficient discovery methodology that
turns a large noisy medical corpus and ∼ 100 ground-truth
labels into corpus-level statistics with valid confidence inter-
vals, by feeding calibrated, cross-fitted LLM pseudo-labels
into a prediction-powered estimator that is asymptotically
never less efficient than expert-only inference. It delivers
measured near-nominal coverage on two public benchmarks,
where naive LLM-counting either fails entirely or succeeds
only by luck and quantification baselines are several times
wider, and transfers under a clearly stated representativeness
assumption to a real biomedical corpus. Applied to treatment–
outcome mining, after leakage control, no treatment–outcome
pair survives FDR
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development](http://arxiv.org/abs/2612.27214v1)
**arXiv ID:** `2612.27214v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.27214v1) | **Published:** 2026-12-16
**Authors:** Mantas Mazeika, Addison J. Wu, Richard Ren, Matei Anghel, Zhengyang Shan et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Frontier AI companies are increasingly using AIs to build AIs, a process known as recursive self-improvement (RSI). RSI is widely viewed as a risky process that could rapidly slip out of control, with catastrophic consequences. As AIs take on more research and development, consequential choices insi...
2. **Key Technical Contributions:** From Abstract: de AI companies shift from human researchers to these agents, yet little is known about what risks they are willing to accept. Unlike human staff, AIs have risk attitudes that can be studied directly and precisely. We propose a suite of evaluations testing whether AIs placed in charge of AI developm
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI, cs.CL, cs.CY. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** LIMITATIONS
Stated preferences versus deployed AI R&D decisions. Our primary AI race and successor eval-
uations present explicit outcome probabilities and quantitative safety metrics to isolate risk attitudes
from empirical forecasting. In deployed AI R&D workflows, hazards surface indirectly through am-
biguous engineering telemetry, and stated preferences can diverge from naturalistic action. Two sets
of follow-up evaluations address this gap: our four open-format AI race checks correlate positively
with the Recklessness Rate (ρ = 0.43 to 0.59; Appendix E), and our organizational evaluations em-
bed agents inside interactive multi-round tool-use workspaces across 100 complicity scenarios and
100 concealment prompts (50 scenarios paired a
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Image to Code to Image: Bridging the Photorealism Gap with Coding Agent Harness](http://arxiv.org/abs/2612.27210v1)
**arXiv ID:** `2612.27210v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.27210v1) | **Published:** 2026-12-16
**Authors:** Jiacheng Cui, Xinyue Bi, Jiacheng Liu, Xiaohan Zhao, Zhiqiang Shen

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Modern image generation relies on implicit visual representations by GANs, diffusion or autoregressive models, which synthesize pixels without explicit objects, lights or camera, so their output cannot be verified or corrected except by generating again. We explore an alternative paradigm: code as a...
2. **Key Technical Contributions:** From Abstract: n executable visual representation (CEVR) implemented through an Image-to-Code-to-Image framework, in which coding agents generate images through structured scene construction, physical rendering, and iterative refinement. Despite its interpretability, editability, and verifiability, code-based imag
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-16. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
