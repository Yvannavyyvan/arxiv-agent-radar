# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-22 18:36:15 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [LLM Agents Can Beat Commercial EDA Tool from Scratch](http://arxiv.org/abs/2612.35488v1)
**arXiv ID:** `2612.35488v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.35488v1) | **Published:** 2026-12-21
**Authors:** Ming Chen, Chengrui Gao, Rong-Xi Tan, Peng Xie, Ruo-Tong Chen et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** In Electronic Design Automation (EDA), physical design largely determines a chip's power, performance, and area (PPA). While some AI-for-EDA approaches tune flow parameters, we ask whether Large Language Model (LLM) agents can design and implement placement and routing algorithms from scratch withou...
2. **Key Technical Contributions:** From Abstract: t existing EDA engines. To our knowledge, we are the first to show that the resulting tools can outperform both OpenROAD and a leading commercial flow. (1) Surpassing existing EDA tools. Guided solely by PPA and verification feedback, GPT-6.3-Astra develops separate C++ tools for seven RISC-V design
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI, cs.CE, cs.SE. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-21. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Multi-Agent Negotiation: Disentangling Role-Based Social Biases from Incentives in LLMs](http://arxiv.org/abs/2612.35473v1)
**arXiv ID:** `2612.35473v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.35473v1) | **Published:** 2026-12-21
**Authors:** Yanru Jiang, Jay Patel

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large language model (LLM) agents are increasingly used to simulate social interactions. However, their behavior may reflect social priors (i.e., biases) associated with assigned roles rather than solely the incentives specified by a simulation. We study this phenomenon in multi-agent negotiation by...
2. **Key Technical Contributions:** From Abstract:  manipulating role framing while holding the underlying game structure and incentives fixed. In particular, models with stronger reasoning capabilities alter their interactive strategies in response to role naming without compromising negotiation performance, whereas smaller models are more sensitiv
3. **Methodology & Architecture:** Categories: cs.MA, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-21. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](http://arxiv.org/abs/2612.35476v1)
**arXiv ID:** `2612.35476v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.35476v1) | **Published:** 2026-12-21
**Authors:** Baiyang Dai, Yuanda Xu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside an isolated sandbox w...
2. **Key Technical Contributions:** From Abstract: ith fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9$ pp HarmBench across three seeds) where static localization baselines stall ($\le +2.1$ pp), sequentially peeling four nearly o
3. **Methodology & Architecture:** Categories: cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-21. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots](http://arxiv.org/abs/2612.35514v1)
**arXiv ID:** `2612.35514v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.35514v1) | **Published:** 2026-12-21
**Authors:** Runpei Dong, Xialin He, Saurabh Gupta, C. Karen Liu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with phys...
2. **Key Technical Contributions:** From Abstract: ical execution reveals kinematic-dynamic mismatches, and (3) language-only recursive self-improvement distills verified reflections, tools, and skills into transferable context without weight updates. We present SIMON, built on code as self-improving motion synthesis: it writes 50 Hz whole-body moti
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-21. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Omni-Agent: Harnessing Agents for Any Modality](http://arxiv.org/abs/2612.35524v1)
**arXiv ID:** `2612.35524v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.35524v1) | **Published:** 2026-12-21
**Authors:** Hao Fei, Mingyang Hao, Tianjie Ju, Bobo Li, Shengqiong Wu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** The data that people and instruments produce extend far beyond text, images, audio and video: medical volumes, physiological and seismic signals, radar, 3D scans, and their combinations. Native omni-modal models ingest only 15 of the 126 modalities in the atlas we compile, and coding agents open alm...
2. **Key Technical Contributions:** From Abstract: ost any file yet often misread its content. We present Omni-Agent, an open-source agent harness that lets any LLM perceive, understand and reason over arbitrary modalities without training. It builds on one observation: modalities form an open set, whereas the data forms that carry them are closed. 
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-21. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [One Object, Many Forms: Equivariant Object Representations in Vision Foundation Models via Post-Training](http://arxiv.org/abs/2612.35491v1)
**arXiv ID:** `2612.35491v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.35491v1) | **Published:** 2026-12-21
**Authors:** Syed Mohammed Danish, Rishubh Parihar, R. Venkatesh Babu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Vision foundation models trained via self-supervised learning learn powerful semantic representations, yet their robustness to spatial and contextual changes in objects remains poorly understood. In this work, we study foundation model equivariance under object identity-preserving transformations (I...
2. **Key Technical Contributions:** From Abstract: P transformations) - operations that alter an object's 3D position, orientation, background, or scene composition. To systematically evaluate this, we introduce ObjectIP-Bench, a diverse benchmark of paired images capturing controlled IP transformations. Evaluating state-of-the-art DINO and V-JEPA m
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-21. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Graph2Rule: Learning Behavioral Rules from Transformer Computation Graphs](http://arxiv.org/abs/2612.35501v1)
**arXiv ID:** `2612.35501v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.35501v1) | **Published:** 2026-12-21
**Authors:** Homaira Huda Shomee, Dong Cao, Sourav Medya

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large language models (LLMs) exhibit distinct internal computation patterns across different input types, yet these patterns remain difficult to characterize due to complex interactions among distributed attention heads and feed-forward neurons. Our goal is to understand whether these component inte...
2. **Key Technical Contributions:** From Abstract: ractions contain behavior-specific patterns and whether these patterns can be expressed in an interpretable form. To achieve this, we propose Graph2Rule, a framework to represent the computation of a pretrained transformer as a directed weighted graph. In this graph, nodes represent selected attenti
3. **Methodology & Architecture:** Categories: cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-21. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Adaptability-Aware Task and Motion Planning for Reliable Execution under Uncertainty](http://arxiv.org/abs/2612.35510v1)
**arXiv ID:** `2612.35510v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.35510v1) | **Published:** 2026-12-21
**Authors:** Anxing Xiao, David Hsu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** We consider task and motion planning (TAMP) under uncertain state estimates and action outcomes. Nominal feasibility alone does not predict closed-loop performance when execution involves sensing and repair. We propose adaptability-aware TAMP as a new formulation to find nominally feasible plans wit...
2. **Key Technical Contributions:** From Abstract: h low expected execution costs under a fixed sensing-and-repair strategy. We hypothesize that adaptability depends jointly on tolerating unresolved uncertainty and correcting observed deviations, and can be efficiently estimated without explicitly solving execution-time replanning. To achieve this, 
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-21. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [OmegaLoop: Towards Scalable Deep Looping in Language Models](http://arxiv.org/abs/2612.35519v1)
**arXiv ID:** `2612.35519v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.35519v1) | **Published:** 2026-12-21
**Authors:** Jingbo Zhou, Huan Ma, Xinjiang Lu, Yihao Lv, Zhenghai Chen et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Looped Transformers increase the effective depth of large language models (LLMs) without adding parameters. Although prior work has shown promising results, loop depth (i.e., the number of iterations) has not yet proven to be a reliable and efficient scaling axis for LLMs. Controlled studies show th...
2. **Key Technical Contributions:** From Abstract: at gains from additional loops diminish rapidly, whereas decoding latency grows roughly linearly with loop depth. For looping to scale efficiently, each additional loop should reliably improve accuracy without incurring excessive latency. To address these challenges, we introduce OmegaLoop, a unifie
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-21. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Driving-LRM: 4D Large Reconstruction Model for Driving Scenes](http://arxiv.org/abs/2612.35513v1)
**arXiv ID:** `2612.35513v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.35513v1) | **Published:** 2026-12-21
**Authors:** Junge Zhang, Yanqi Jia, Runze Liao, Xiangbo Gao, Zhengzhong Tu et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** High-fidelity driving simulation is essential for advancing autonomous driving systems in perception, planning, and policy learning. As simulation becomes a scalable alternative to real-world data collection, photorealistic and spatio-temporally consistent rendering is critical for bridging the sim-...
2. **Key Technical Contributions:** From Abstract: to-real gap. However, achieving such realism is challenging due to complex motion dynamics, diverse scene appearances, and sparse sensor observations in real-world driving data. To address these, we propose Driving-LRM, a 4D large reconstruction model for driving scenes built around a Spatio-Tempora
3. **Methodology & Architecture:** Categories: cs.CV, cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** CONCLUSION
In this paper, we propose an efficient feed-forward 4D
Gaussian Splatting framework for high-fidelity dynamic
driving scene reconstruction. A novel Spatio-Temporal BEV
decoder, paired with a dynamic gate and a threshold-based
patch filter, explicitly disentangles static environments from
moving agents, suppressing motion blur and geometric
degradation. On the Waymo Open Dataset and nuScenes,
our method achieves state-of-the-art novel view synthesis,
outperforming baselines in photorealism with competitive
geometric accuracy and inference speed. Ultimately, this
scalable, temporally consistent framework advances real-to-
sim simulation pipelines.
Limitations and Future Work. Driving-LRM models each
moving agent with a constant vel
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
