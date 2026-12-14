# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-14 03:00:46 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems](http://arxiv.org/abs/2612.17924v1)
**arXiv ID:** `2612.17924v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.17924v1) | **Published:** 2026-12-11
**Authors:** Taiyu Zhu, Yifan Wu, Weilin Jin, Ying Li

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Multi-agent systems solve complex tasks through sustained interaction, yet local errors can propagate through execution and ultimately cause task failure. Most prior work relies on post-hoc failure attribution using complete trajectories, thereby preventing failures from being detected during execut...
2. **Key Technical Contributions:** From Abstract: ion. Recent studies have begun to audit trajectories online during execution. With only a growing prefix available, evidence revealing a decisive error may not emerge until later steps. Existing online approaches to general task failures either identify the alarmed step as the error or return alarm 
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-11. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Distinguishing Public and Private Routes in Latent Planning](http://arxiv.org/abs/2612.17960v1)
**arXiv ID:** `2612.17960v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.17960v1) | **Published:** 2026-12-11
**Authors:** Anthony J. DeCostanzo, Jeffrey Seely, Lorenzo Fontolan

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Interventions on a language model's internal state can change later output by changing an intermediate token that the model then reads. A future-token effect therefore does not establish that influence persists internally after the intermediate token is fixed. We introduce a six-cell intervention as...
2. **Key Technical Contributions:** From Abstract: say and a four-stage causal-validity ladder to distinguish this public route from private influence that survives token control. In occupation completion, planning nodes selected using noun-related criteria without requiring an article effect in Qwen3 4B-14B act predominantly through the generated a
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-11. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Look Again: Interactive Gaussian Scene Segmentation with Agent-Guided Correction](http://arxiv.org/abs/2612.17945v1)
**arXiv ID:** `2612.17945v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.17945v1) | **Published:** 2026-12-11
**Authors:** Wentao Sun, Yiping Chen, Jingxiang Li, Lingfei Ma, John S. Zelek et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Selecting an object in a 3D Gaussian scene requires both a consistent set of primitives and dense masks in every registered image, and correcting that selection requires inspecting the scene from many viewpoints. We present Look Again, an interactive Gaussian segmentation framework in which a learne...
2. **Key Technical Contributions:** From Abstract: d segmentor and a visual agent operate on one shared primitive target. Frozen DINOv3 descriptors are lifted onto Gaussians and processed by a point transformer with signed click attention. The predicted primitive probabilities are projected into each view and refined by an RGB decoder, so every corr
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Conclusion
We presented Look Again, which couples Gaussian seg-
mentation with agent-guided correction through a single
shared target. Click-conditioned point context defines the
target on Gaussian primitives, while probability projection
and RGB decoding turn it into dense image masks; inde-
pendent class heads with shared-class agreement extend the
same model to automatic semantics. The joint segmentor at-
tains the highest 3D and 2D instance mIoU among the com-
pared methods on both indoor objects and aerial buildings.
A visual agent that calls it as a tool improves residential-
building selection, including in cameras it never observes,
without ground-truth feedback or retraining.
Limitations. The agent’s gains are conditional: they
are
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Learning to Revise When Updates Arrive Mid-Reasoning](http://arxiv.org/abs/2612.17973v1)
**arXiv ID:** `2612.17973v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.17973v1) | **Published:** 2026-12-11
**Authors:** Kaiwen Zhong, Yuchen Gao, Yilun Hua

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Users often update the details of a request while a model is in the middle of producing a reasoning trace to solve it. An update can invalidate parts of the reasoning the model has already done, requiring it to reflect what has changed while preserving what remains correct. Recent work shows that su...
2. **Key Technical Contributions:** From Abstract: ch interruptions and request updates substantially degrade model performance, even though the model can solve the updated request if it is given upfront. We extend the prior work's evaluation with new protocols for in-depth analysis and present a method to improve this ability through training. Our 
3. **Methodology & Architecture:** Categories: cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-11. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Learning from Expert Takeovers: Adaptive Single-Stage Post-Training for Closed-Loop Autonomous Driving](http://arxiv.org/abs/2612.17955v1)
**arXiv ID:** `2612.17955v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.17955v1) | **Published:** 2026-12-11
**Authors:** Deqing Liu, Yinfeng Gao, Xueyi Liu, Yiqing Zhang, Xun Yang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** End-to-end driving policies trained on fixed demonstrations suffer from closed-loop distribution shift, where small errors can lead to unseen safety-critical states. Expert takeover data offer targeted corrections for these failures without unsafe trial and error. However, effectively exploiting the...
2. **Key Technical Contributions:** From Abstract: se data remains challenging: methods based on preference learning lack active exploration, and pipelines that sequentially apply supervised fine-tuning (SFT) and reinforcement learning (RL) are costly and sensitive to SFT initialization. We therefore propose \textbf{Takeover-Driven Supervised-Reinfo
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-11. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Temporal Dynamics of Semantic Lenia: From Autoregressive Senescence in Large Language Models to Certified Positive-Entropy Invariant Subsystems](http://arxiv.org/abs/2612.17946v1)
**arXiv ID:** `2612.17946v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.17946v1) | **Published:** 2026-12-11
**Authors:** Yoshihiko Kayama, Kojiro Hata

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** During long-horizon LLM text generation with growing key-value (KV) contexts, decoding dynamics often degrade into repetition. Inspired by Lenia, Semantic Lenia steers logits via closed-loop unimodal feedback combining target attraction with an upper repulsive ceiling. We study its dynamics in three...
2. **Key Technical Contributions:** From Abstract:  stages. First, in single-prompt runs up to 800 tokens on Llama-3.1-8B (FP16) and Llama-3.1-70B (4-bit NF4), normalized terminal attention entropy declined in 70B while both models showed intermittent Fisher sensitivity drops (autoregressive senescence). Repulsive ceilings delayed long-window 4-gram
3. **Methodology & Architecture:** Categories: cs.AI, cs.CL, cs.LG, nlin.CD. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Conclusion
First, baselines showed declining normalized (but rising raw) attention entropy in 70B and Fisher sensitivity drops in
both; in 3/6 pairs, repulsion delayed 4-gram repetition by 3.0×–5.5× and lowered common-horizon median inertia by
7
Temporal Dynamics of Semantic Lenia AROB 2027 PREPRINT
16×–60× (47×–105× in divergence windows), though excess repulsion caused alternation and late repeats persisted.
Second, the 3-role field has a Cantor set conjugate to Σ+ 2 (vs. attraction-only fixed points); under bounded feedback, the
coupled model admits Σ+ 2 as a continuous factor (htop ≥ ln 2), while BF16 trials showed upper-tail separation (30/32
pairs; 16/16 seeds, p = 3.05 × 10−5) and late-mean CI including zero. Third, the heuristic rep
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [TOAST: Requirement Compilation and Trusted Refinement against Prompt Injection](http://arxiv.org/abs/2612.17952v1)
**arXiv ID:** `2612.17952v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.17952v1) | **Published:** 2026-12-11
**Authors:** Ruofan Liu, Yun Lin, Jin Song Dong

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Indirect prompt injection (IPI) hijacks LLM-based tool-calling agents through instructions hidden in tool outputs. System-level defenses enforce security outside the model, but decide which data may affect the run in coarse or uncertain ways. Plan-based and policy-based defenses fix the plan or the ...
2. **Key Technical Contributions:** From Abstract: rules before any data is read, so they block the values and steps that data-dependent tasks need. Alignment-based defenses let the run change, but rely on a model that reads the attacker's text to decide whether each call fits the task. We propose TOAST, which reformulates IPI defense as online trus
3. **Methodology & Architecture:** Categories: cs.CR, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-11. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [QuantEL: Quantization-Informed Activation Editing Localization for Hallucination Mitigation in Quantized LLMs](http://arxiv.org/abs/2612.17917v1)
**arXiv ID:** `2612.17917v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.17917v1) | **Published:** 2026-12-11
**Authors:** Tianbo Wang, Lingyan Meng, Yuqing Ma, Zhange Zhang, Jian Yang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Despite the practical benefits of quantized large language models (LLMs) for resource-constrained deployment, they remain vulnerable to hallucinations due to quantization-induced information loss, posing serious reliability risks in real-world applications. Activation editing provides an effective a...
2. **Key Technical Contributions:** From Abstract: nd efficient solution for mitigating hallucinations. However, existing methods identify editable heads primarily based on probe accuracy, failing to account for quantization-induced degradation and thus struggling to prioritize the repair-critical heads in quantized LLMs. To address these limitation
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Conclusion
In this paper, we propose QuantEL, a quantization-
informed editing localization framework that steers
quantized LLMs toward repair-critical heads for
mitigating hallucinations. Extensive experiments
have confirmed that QuantEL achieves superior
mitigation performance with minimal overhead
across multiple LLMs and quantization strategies
on TruthfulQA. One limitation of QuantEL, as
well as other activation editing methods, is its
reliance on access to internal model activations,
which restricts its applicability to closed-source
LLMs. In future work, we intend to extend Quan-
tEL to broader compression settings and more di-
verse alignment tasks.
Acknowledgements
This work was supported by the National Natural
Science Foundation 
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Tensorized Anytime Coverage Planning for Dubins Vehicles](http://arxiv.org/abs/2612.17913v1)
**arXiv ID:** `2612.17913v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.17913v1) | **Published:** 2026-12-11
**Authors:** Xiong Xiong, An T. Le, Meng Guo

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Coverage planning for curvature-constrained vehicles requires finding collision-free trajectories that cover target regions under motion constraints. This is computationally challenging because coverage often requires long trajectories, while curvature constraints restrict feasible motion connection...
2. **Key Technical Contributions:** From Abstract: s. To address this challenge, this paper proposes a GPU-accelerated anytime coverage planner for a Dubins vehicle. The method employs a coverage-state tree with tensorized Dubins and coverage evaluation, enabling efficient multilayer expansion to rapidly find feasible trajectories. Batched joint ref
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-11. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [MinCPSD: Distillation of a Black-Box Model into a Thinking Model with Minimal Contrastive On-Policy Self-Distillation](http://arxiv.org/abs/2612.17933v1)
**arXiv ID:** `2612.17933v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.17933v1) | **Published:** 2026-12-11
**Authors:** Jiahui Li, Chenxu Zhang, Jin Lu, Fei Dou

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** The strongest reasoning models are served as black boxes that expose neither token probabilities nor their chains of thought, so distilling them usually means fine-tuning a student on text it did not generate. For a student that already thinks step by step, off-policy imitation disrupts its reasonin...
2. **Key Technical Contributions:** From Abstract: g process, whereas on-policy self-distillation (OPSD) conditions on a full solution that lies far from the student's own failed attempt. We propose MinCPSD, which turns the black-box teacher into a trajectory-level diagnostician. Reading a failed student chain, the teacher locates where reasoning de
3. **Methodology & Architecture:** Categories: cs.LG, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-11. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
