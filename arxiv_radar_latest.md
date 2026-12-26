# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-26 17:12:33 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](http://arxiv.org/abs/2612.41432v1)
**arXiv ID:** `2612.41432v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.41432v1) | **Published:** 2026-12-24
**Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped ...
2. **Key Technical Contributions:** From Abstract: weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, trained with more computation than the strongest trained baselines, it still solves 0%. Because the lo
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-24. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](http://arxiv.org/abs/2612.41397v1)
**arXiv ID:** `2612.41397v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.41397v1) | **Published:** 2026-12-24
**Authors:** Muchan Deng, Xiaoyu Zhang, Shuai Wang, Chao Shen

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier composition attacks, a ne...
2. **Key Technical Contributions:** From Abstract: w class of threats in which two modified components from different carriers each pass their own security review and cause no violation individually, yet violate a security boundary when used together in a single task. To study this attack surface systematically, we specify the threat model and build
3. **Methodology & Architecture:** Categories: cs.CR, cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Limitations
Our findings point to a structural mismatch between
carrier-specific security reviews and multi-carrier
agent execution. Most existing detectors inspect
each component in isolation and within its own
format, whereas the harness merges the outputs
and directives of active components from different
carriers into one shared context during task execu-
tion. Plausible context-broadening behavior in one
carrier can therefore compose with output-shaping
instructions in another.
Our current evaluation focuses on the three pri-
mary carriers and on confidentiality violations, al-
though the decomposition approach of CROSS-
CRAFT extends to other carriers such as runtime
hooks. Future work will broaden our evaluation
across carriers, appl
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](http://arxiv.org/abs/2612.41437v1)
**arXiv ID:** `2612.41437v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.41437v1) | **Published:** 2026-12-24
**Authors:** Zhexuan Xu, Yuchen Yan, Zuojun Li, Ke Cheng, Changwei Peng et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variatio...
2. **Key Technical Contributions:** From Abstract: ns in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments. 
3. **Methodology & Architecture:** Categories: cs.RO, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-24. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction](http://arxiv.org/abs/2612.41456v1)
**arXiv ID:** `2612.41456v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.41456v1) | **Published:** 2026-12-24
**Authors:** Yiran Guan, Cheng Wang, Yuhan Liu, Pei Fu, Zhenbo Luo et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only parti...
2. **Key Technical Contributions:** From Abstract: al geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streaming spatial reasoning and 3D reconstruction. In a single causal pass over the incoming video, prediction heads decode per-frame dense depth and camera pose directly from the MLLM's hidden states, while 
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-24. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](http://arxiv.org/abs/2612.41435v1)
**arXiv ID:** `2612.41435v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.41435v1) | **Published:** 2026-12-24
**Authors:** Guanlin Mo, Kangke Cheng, Hu Ding

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large language models can now prove research-level theorems, but one agent covers only a short part of suc...
2. **Key Technical Contributions:** From Abstract: h a line: its judgment degrades over a long session, and its work ends with the session. Here we present Ramulus, a multi-agent system for sustained research. Ramulus keeps each line of research in a tree of claims that an ordinary program maintains, so the research continues from one agent to the n
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-24. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies](http://arxiv.org/abs/2612.41434v1)
**arXiv ID:** `2612.41434v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.41434v1) | **Published:** 2026-12-24
**Authors:** Sooyoung Kim, Nicolas Dickenmann, Sai Haneesh Allu, Daniel Wu, Jack Xu et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Recent work shows that agents based on large language models can act as robot policies that plan movements and adapt them through visual feedback. These results use robots with parallel grippers, and it remains unclear whether the approach extends to dexterous manipulation, where an agent must coord...
2. **Key Technical Contributions:** From Abstract: inate multiple joints across the arms, hands and torso. We present ProDigi, an agentic policy for bimanual dexterous manipulation. In a one-time preparation phase, before it sees any task, ProDigi uses a robot model, camera calibration and basic motion-checking tools to write and test its own code f
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-24. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots](http://arxiv.org/abs/2612.41439v1)
**arXiv ID:** `2612.41439v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.41439v1) | **Published:** 2026-12-24
**Authors:** Jonguk Cheon, Jeonghwa Heo, Seokjin Park, Yeonsoo Park, Gyeongrak Choe et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Robots that repeatedly operate in one place should become seasoned, learning how users' activities change object arrangements. Studying this ability requires long histories linking object states to the activities behind their changes. We introduce Seasoned Place, a real-world benchmark spanning two ...
2. **Key Technical Contributions:** From Abstract: rooms, 180 chronologically ordered sessions, and 362 object instances. It provides RGB-D, LiDAR, and IMU observations, persistent instance identities, per-session 6DoF poses and complete meshes, and event annotations explaining object changes. Five tasks evaluate both the construction of place histo
3. **Methodology & Architecture:** Categories: cs.RO, cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Future Work
The current release covers two places, five tasks, and Preseasoned-SLAM, a reference system for the con-
ventional tasks. We plan to extend the dataset beyond laboratory environments to other settings, such as
homes. We will also release Preseasoned-SLAM (Sec. 4), together with the configurations used in Tabs. 2
and 3. Preseasoned-SLAM currently uses no history. We plan to extend it to use history and events for object
association and scene delta estimation, and to run it online on a robot that revisits a place.
The dataset is also suited to evaluating real-to-sim reconstruction, which turns real observations into
simulation-ready scenes composed of complete object assets. It provides complete instance meshes, im-
ages taken aro
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases](http://arxiv.org/abs/2612.41423v1)
**arXiv ID:** `2612.41423v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.41423v1) | **Published:** 2026-12-24
**Authors:** Mika Littor, Aakanksha Naik, Eric Horvitz, Tom Hope

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Every year, physicians publish thousands of case reports documenting clinical anomalies that extend current understandings of disease, diagnosis, and therapy. These community-curated signals about atypical patients could be used to improve AI systems' ability to detect unusual cases, anticipate seve...
2. **Key Technical Contributions:** our contributions:
• EDGECASE-EHR, an updatable knowledge base
of 4,831 standardized EHR-style notes, outcome
labels, and 47,925 insights from post-cutoff re-
ports, validated by ten medical annotators and
checked externally on MIMIC-IV.
• CASE2EHR, a pipeline with verified correction,
and an evaluation of note form, temporal leakage,
and misattribution across conversion designs.
• Insight generation, a new single-case discov-
ery task testing whether LLMs surface clinical
lessons, mechanistic hypotheses, and research
questions from one hospital record without ex-
plicit anomaly cues.
• An evaluation of 15 LLMs on admission-time
outcome prediction (zero-shot and fine-tuned)
and insight generation.
3. **Methodology & Architecture:** Categories: cs.CL, cs.AI, cs.DL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-24. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](http://arxiv.org/abs/2612.41406v1)
**arXiv ID:** `2612.41406v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.41406v1) | **Published:** 2026-12-24
**Authors:** Mehmet Iscan

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a last-place memory r...
2. **Key Technical Contributions:** From Abstract: ule with a prepaid loss account is developed. The LLM first works without memory. Only when all its attempts fail the tests is one record placed in a clean context for a last attempt, kept only if it passes. Last attempts share an account, whose budget covers the cost and worst-case harm of each unt
3. **Methodology & Architecture:** Categories: cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-24. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [RSIBench: Can AI Agents Improve Their Own Harnesses?](http://arxiv.org/abs/2612.41450v1)
**arXiv ID:** `2612.41450v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.41450v1) | **Published:** 2026-12-24
**Authors:** Yuxuan Zhang, Haoxiang Cao, Weicheng Gu, Weichu Xie, Hao Zhang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this l...
2. **Key Technical Contributions:** From Abstract: oop. But can today's agents improve their own harnesses? Do these gains generalize to unseen tasks? Which harness changes help? To answer these questions, we introduce RSIBench, a benchmark that tests whether agents can improve their own harnesses. At each round, an agent uses task trajectories to r
3. **Methodology & Architecture:** Categories: cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-24. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
