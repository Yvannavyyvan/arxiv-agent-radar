# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-03 14:17:07 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [SpatialDarwin: Harness Evolution for Spatial Reasoning](http://arxiv.org/abs/2612.04338v1)
**arXiv ID:** `2612.04338v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.04338v1) | **Published:** 2026-12-02
**Authors:** Shwetha Ram, Fabian Caba Heilbron, Pankaj Nathani

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Spatial reasoning remains challenging for frontier vision-language models (VLMs). Recent hand-designed harnesses substantially improve spatial reasoning, suggesting that much of the gap is procedural, not perceptual: the model often sees the right evidence but combines it wrongly. We study whether a...
2. **Key Technical Contributions:** From Abstract: utonomous harness evolution, which has improved other reasoning-heavy tasks, can close this gap, and what it discovers when it does. In SpatialDarwin, a VLM coding agent evolves the spatial reasoning harness around a frozen policy under three conditions: prompt-alone, prompt-and-tools, and prompt + 
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-02. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface](http://arxiv.org/abs/2612.04309v1)
**arXiv ID:** `2612.04309v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.04309v1) | **Published:** 2026-12-02
**Authors:** Md Touhidul Islam, Khan Thamid Hasan, Md Shah Imran Shovon, Alaena Jayden Flores, Mark Tehranipoor et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large language model (LLM) agents expose numerous attack surfaces, e.g., user messages, system prompts, tool outputs, environment states etc. Yet existing studies typically inject malicious prompts through only one specific surface or a limited combination of surfaces. These studies generally bind e...
2. **Key Technical Contributions:** From Abstract: ach malicious prompt to a fixed attack surface. In this paper, we systematically study how the attack surface affects success by delivering the same attack through different surfaces of an agent. We further study whether a chat LLM is vulnerable to such agentic-style multi-surface attacks when provi
3. **Methodology & Architecture:** Categories: cs.CR, cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-02. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Grounded Policy Learning for Computer Use Agents](http://arxiv.org/abs/2612.04357v1)
**arXiv ID:** `2612.04357v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.04357v1) | **Published:** 2026-12-02
**Authors:** Hyunseo Yang, Byungwoo Jeon, Jinheon Baek, Jinwoo Shin

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given screen. We attribute...
2. **Key Technical Contributions:** From Abstract:  this behavior to imitation learning on human demonstrations, in which nearly every action has its intended effect. The agent can therefore predict the next action from the instruction and its previous actions without reading the current screen. To address this, we introduce Grounded Policy Learning
3. **Methodology & Architecture:** Categories: cs.AI, cs.CL, cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Limitations
In this section, we discuss the limitations of GPL and of our
evaluation.
Scope of the evaluation. We apply GPL to two policies
of similar size, Qwen3.5-9B and UI-Venus-2-9B, and mea-
sure task success only on OSWorld-Verified under greedy
decoding. Whether the gain transfers to larger policies and
to web or mobile environments remains to be examined.
Dependence on the annotator. GPL relies on an exter-
nal annotator for the screen descriptions. We remove the
annotator only for UI-Venus-2-9B, where only image coun-
terfactuals are available (Appendix E.3), and whether text
counterfactuals can be constructed without an annotator re-
mains open.
Measure of screen sensitivity. SSI measures whether the
action depends on the current 
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [ActiveBench: Benchmarking Indoor Active Reconstruction in a World That Does Not Wait](http://arxiv.org/abs/2612.04350v1)
**arXiv ID:** `2612.04350v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.04350v1) | **Published:** 2026-12-02
**Authors:** Liming Kuang, Yordanka Velikova, Luca Collorone, Arthur Moreau, Eduardo Pérez-Pellitero et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Active 3D reconstruction has advanced quickly, yet most methods are developed and compared under favorable assumptions about the environment, sensing, and the clock: scenes are static with known bounds, camera poses and depth are provided, and budgets omit in-place rotation or planning time. However...
2. **Key Technical Contributions:** From Abstract: , in deployment, how a method spends its time matters as much as how it selects views. We introduce ActiveBench, a simulation benchmark with unknown scene bounds, explicit sensing contracts, dynamic distractors and a shared live clock. The world, sensors, and drone remain active during compute, turn
3. **Methodology & Architecture:** Categories: cs.CV, cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-02. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts](http://arxiv.org/abs/2612.04348v1)
**arXiv ID:** `2612.04348v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.04348v1) | **Published:** 2026-12-02
**Authors:** Adolfo Gonzalez, Victor Parada

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Multi-horizon demand forecasting presents challenges related to temporal accuracy and cumulative demand volume estimation, even when forecasts are already available. This study proposes Double Conditioning Architecture (DCA), a hybrid and modular neural architecture designed to refine existing forec...
2. **Key Technical Contributions:** From Abstract: asts through double conditioning, volumetric adjustment, and deviation control relative to an external predictive signal. The evaluation involved nine heterogeneous datasets, three temporal partitions, and a twelve-period forecasting horizon, considering three neural configurations: DNN- LSTM-DCA, T
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI, cs.CE. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-02. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Actor-Critic Neural Control Barrier Functions for Metric Temporal Logic Tasks](http://arxiv.org/abs/2612.04327v1)
**arXiv ID:** `2612.04327v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.04327v1) | **Published:** 2026-12-02
**Authors:** Shubham Sanjeev Kolhe, Jie Fu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Recent works have developed control barrier function (CBF) based methods for enforcing safety and temporal constraints in robotic systems. However, synthesizing feedback controllers for nonlinear systems under metric temporal logic specifications remains challenging, due to the stringent timing requ...
2. **Key Technical Contributions:** From Abstract: irements in metric temporal logic. The problem is especially difficult when both the controller and the certificate for satisfying the formula must be learned from data. In this paper, we propose an Actor-Critic Neural Control Barrier Function (AC-CBF) framework for jointly learning feedback policie
3. **Methodology & Architecture:** Categories: cs.RO, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-02. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA](http://arxiv.org/abs/2612.04322v1)
**arXiv ID:** `2612.04322v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.04322v1) | **Published:** 2026-12-02
**Authors:** Jekaterina Novikova, Lovedeep Gondara, Sagarika Suresh, Jack Ji, Jithin Pradeep

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** LLM judges and model agreement are increasingly used as inexpensive substitutes for answer keys, yet it is often unclear what these signals actually measure. We study this question using 19,269 financial QA items whose reference answers can be verified by executing their calculations, together with ...
2. **Key Technical Contributions:** From Abstract: constructed wrong answers. Five LLM judges score answer support and question determinacy. We find that what a judge sees can change the construct it measures. When the stated answer is visible, a question intended to measure whether the context determines a unique answer also discriminates correct f
3. **Methodology & Architecture:** Categories: cs.CL, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-02. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments](http://arxiv.org/abs/2612.04362v1)
**arXiv ID:** `2612.04362v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.04362v1) | **Published:** 2026-12-02
**Authors:** Chengyang Li, Bai Xu, Chi Su, Anqi Li, Haowen Sun et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Existing benchmarks for physical AI remain concentrated on a narrow range of robotic platforms and activities, limiting their ability to assess unfamiliar embodiment use in unexpected conditions. We introduce EmbodiVerse, the first large-scale benchmark focused on open-world embodiments and task sce...
2. **Key Technical Contributions:** From Abstract: narios. It comprises 1,000 tasks spanning 143 embodiments, derived from real-world scenarios and constructed through a comprehensive real-to-sim pipeline. Beyond ideal operating conditions, EmbodiVerse incorporates disruptions encountered in practical deployment, evaluating adaptation to missing con
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-02. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Inferring cognitive profiles with cognition-conditioned deep inverse planning](http://arxiv.org/abs/2612.04336v1)
**arXiv ID:** `2612.04336v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.04336v1) | **Published:** 2026-12-02
**Authors:** Sounak Banerjee, Deepak Edakkattil Gopinath, Bonnie Yang, Emily Sumner, Guy Rosman et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Bounded rationality proposes that humans think and act as best they can given limited cognitive resources. For example, to solve complex problems, people routinely engage in subtasking, in which they chain together solutions to simpler subtasks. But the boundedly rational solution to a task depends ...
2. **Key Technical Contributions:** From Abstract: on a person's cognitive profile, the individual factors that determine what they find rewarding or cognitively effortful. This makes it hard to use bounded rationality to analyze human behavior in naturalistic tasks, as it requires computing optimal solutions under many different candidate profiles.
3. **Methodology & Architecture:** Categories: cs.AI, cs.HC. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-02. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying](http://arxiv.org/abs/2612.04361v1)
**arXiv ID:** `2612.04361v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.04361v1) | **Published:** 2026-12-02
**Authors:** Qixin Xiao, Zhengjie Xu, Ye Li, Haochen Liu, Stella X. Yu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Two humanoids carrying a long object through unfamiliar rooms must navigate narrow passages, coordinate their motions, and maintain stable support. Existing methods typically rely on external tracking or prescribed motion guidance. We propose EgoCo, a hierarchical framework that organizes navigation...
2. **Key Technical Contributions:** From Abstract:  and coordination around the shared object using onboard LiDAR, proprioception, and inter-robot communication. A situation-centric planner selects object waypoints from egocentric perception through privileged imitation and reinforcement learning, without requiring a prior map or route. For coordina
3. **Methodology & Architecture:** Categories: cs.RO, cs.CV, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Limitations
The system is evaluated in static scenes on flat ground, with
a known object geometry and initial formation. The con-
sensus step relies on a radio link between the robots, and
LiDAR is the only exteroceptive sensor. The method is for-
mulated and tested for two robots.
17
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
