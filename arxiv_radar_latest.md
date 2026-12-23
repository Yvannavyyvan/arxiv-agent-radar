# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-23 18:30:38 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [PurpAgent: Integrating Security Reasoning into Coding Agents](http://arxiv.org/abs/2612.37651v1)
**arXiv ID:** `2612.37651v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.37651v1) | **Published:** 2026-12-22
**Authors:** Yifeng Ding, Zhe Wang, Haoyu Zhai, Xinzhuo Li, Xiaona Zhou et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In t...
2. **Key Technical Contributions:** From Abstract: his paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security obligations that guide verification and repair in the original coding trajectory. We further develop
3. **Methodology & Architecture:** Categories: cs.CR, cs.CL, cs.LG, cs.SE. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Limitations
We acknowledge that the functional effect of Pur-
pAgent Harness depends on the backend. FuncPass
decreases from 53.23% to 46.77% for GPT-5.6 Sol
and from 57.53% to 51.61% for Grok 4.6 (Table 1),
and both Anthropic DCR Harness variants retain
a higher FuncPass than PurpAgent Harness with
Claude Opus 4.6 (Table 4). In the 20-task third-
party red-teaming evaluation (Table 2), the overall
Test Pass rate also decreases slightly. However, Sec-
Pass remains our primary metric, because a patch
with a detected vulnerability would not be merged
regardless of its functional correctness. On this
metric, PurpAgent Harness improves over mini-
SWE-agent on all seven backends, including GPT-
5.6 Sol and Grok 4.6 (Table 1), and outperforms
bot
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction](http://arxiv.org/abs/2612.37736v1)
**arXiv ID:** `2612.37736v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.37736v1) | **Published:** 2026-12-22
**Authors:** Robin Courant, Vicky Kalogeiton, Iasonas Kokkinos

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations. We formulate this prob...
2. **Key Technical Contributions:** From Abstract: lem as a decentralized multi-agent control task involving two virtual human agents. Each agent has access to partial egocentric observations and fine-grained contact goals specified by body-surface marker pairs. Collaboration emerges through online multi-agent reinforcement learning (MARL) of a sing
3. **Methodology & Architecture:** Categories: cs.CV, cs.GR, cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-22. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](http://arxiv.org/abs/2612.37731v1)
**arXiv ID:** `2612.37731v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.37731v1) | **Published:** 2026-12-22
**Authors:** Zhiyang Chen, Fan Long, Zhendong Su

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises candidate volume 3.6x...
2. **Key Technical Contributions:** From Abstract: , yet finds fewer distinct valid bugs than standalone Claude Code because validity collapses from 68% to 22%. We show that this paradox arises because expensive LLMs write new generators dynamically while CPU execution remains an essential physical check whose feedback is sparse, delayed, and noisy 
3. **Methodology & Architecture:** Categories: cs.PL, cs.AI, cs.CR, cs.SE. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-22. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation](http://arxiv.org/abs/2612.37753v1)
**arXiv ID:** `2612.37753v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.37753v1) | **Published:** 2026-12-22
**Authors:** Minghui Guo, Linghao Liu, Meng Luo, Bobo Li, Hao Fei

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Video models can now render shots that hold up in an advertisement or a short film. A single prompt still rarely yields a film that a client would accept. Commercial work must follow the brief, keep production craft consistent across shots, and remain accountable and editable after delivery. We pres...
2. **Key Technical Contributions:** From Abstract: ent UniVA-Skill, an open-source full-stack harness that equips the UniVA Plan-Act agent for this kind of production. The harness packages production knowledge as 99 Skills and seven Pipelines over 33 media tools. One protocol serves coding agents, a resumable service, and a Web timeline editor. Two 
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-22. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [VoxWM: A Self-Evolving Voxel World Model](http://arxiv.org/abs/2612.37697v1)
**arXiv ID:** `2612.37697v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.37697v1) | **Published:** 2026-12-22
**Authors:** Xingjian Tian, Zhehan Tan, Hongyi Chen, Guohuan Xie, Haoqin Zhang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines entangle memory, physics, and appearance inside bounded rollouts. We introduce VoxWM (Self-Evolving Voxe...
2. **Key Technical Contributions:** From Abstract: l World Model), a decoupled paradigm centered on an unbounded, explicit Global Voxel Map as the sole cross-module and cross-frame state interface. Deterministic external storage handles spatial addressing and user interaction exactly, while independent neural operators--communicating strictly via di
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-22. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Arguing about Responsibility: Defeasible Responsibility Attribution in Probabilistic Multiagent Systems with Imperfect Information](http://arxiv.org/abs/2612.37674v1)
**arXiv ID:** `2612.37674v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.37674v1) | **Published:** 2026-12-22
**Authors:** Chunyan Mu, Muhammad Najib, Nir Oren

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Responsibility attribution in probabilistic multi-agent systems is not purely causal: two agents may contribute equally to an undesirable outcome, yet deserve different responsibility verdicts because they had different information. We study responsibility in concurrent stochastic games with imperfe...
2. **Key Technical Contributions:** From Abstract: ct information, augmented with records of agents' perceptions. We separate causal contribution, measured by a Shapley-style counterfactual measure applied to policies and to individual acts on a realised run, from blameworthiness, determined defeasibly by an external adjudicator. The adjudicator obs
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-22. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](http://arxiv.org/abs/2612.37726v1)
**arXiv ID:** `2612.37726v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.37726v1) | **Published:** 2026-12-22
**Authors:** Mona Schirmer, Edward Eichhorn, Metod Jazbec, Eric Nalisnick, Michael Muthukrishna

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs already shape the choices of human researchers? We extract the research idea (problem, method, and evalu...
2. **Key Technical Contributions:** From Abstract: ation) of all 100K papers submitted to ICLR from 2017 to 2027 and track how the toolkit researchers use to solve technical challenges evolves over time. Surprisingly, decades-old statistical techniques such as Holm correction spiked in 2027 as sharply as recent breakthroughs like agent harnesses. Un
3. **Methodology & Architecture:** Categories: cs.AI, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-22. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Frontier Models are Strong Closed-Loop Drivers](http://arxiv.org/abs/2612.37685v1)
**arXiv ID:** `2612.37685v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.37685v1) | **Published:** 2026-12-22
**Authors:** Liangyu Zhong, Joachim Sicking, Yi Wang, Fabian Hueger, Hanno Gottschalk

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Recent advances in frontier vision-language models (VLMs) have demonstrated their potential for embodied decision-making, yet their capabilities in closed-loop driving remain largely unexplored. In this work, we systematically evaluate frontier generalist VLMs such as GPT-6.2-Astra and Claude Fable ...
2. **Key Technical Contributions:** From Abstract: 5.2 as standalone driving agents without driving-specific fine-tuning or architectural modifications. Using a natural-language interface that translates visual observations and navigation instructions into target speeds and geometric paths, we evaluate these models on Bench2Drive and Fail2Drive in t
3. **Methodology & Architecture:** Categories: cs.RO, cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** limitations
shared by frontier VLMs.
26
5 10 20 50 100 200
Mean latency per API call (seconds, log scale)
20
40
60
80
100Driving score
6.2 Sol (high)
29.7 s · 901 tokens
6.2 Astra (high)
15.6 s · 318 tokens
6 Astra (high)
23.4 s · 483 tokens
6.1 Sol (low)
10.7 s · 262 tokens
6.1 Sol (medium)
14.5 s · 390 tokens 6.1 Sol (high)
26.3 s · 889 tokens
6.1 Sol (x-high)
104.0 s · 2,979 tokens
6.1 Terra (high)
8.8 s · 258 tokens
6 Luna (high)
19.9 s · 790 tokens
Opus 5.5 (high)
13.6 s · 1,114 tokens
Sonnet 5.5 (high)
11.7 s · 1,229 tokens
Haiku 5.5 (high)
13.3 s · 1,678 tokens
Fable 5.1 (high)
14.0 s · 915 tokens
Fable 5.2 (high)
18.9 s · 1,592 tokens
500 1,000 2,000
Output tokens per call
OpenAI Anthropic
Figure 9: Driving score versus API latency 
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Certainly Rational? What LLM Uncertainty Quantification Can Reveal in Strategic Games](http://arxiv.org/abs/2612.37656v1)
**arXiv ID:** `2612.37656v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.37656v1) | **Published:** 2026-12-22
**Authors:** Dylan Bouchard, Huiwen Hu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large language models (LLMs) increasingly make strategic decisions in settings where optimal actions depend on the behavior of other decision-makers. While prior work has examined the strategic rationality of LLMs, considerably less is known about what their uncertainty reveals about individual deci...
2. **Key Technical Contributions:** From Abstract: sions and collective outcomes in strategic games. We evaluate uncertainty quantification methods based on self-consistency, reflexive assessment, and token-probabilities across nine classical game families and five open-weight LLMs. Self-consistency in strategy space predicts best responses to speci
3. **Methodology & Architecture:** Categories: cs.GT, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-22. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](http://arxiv.org/abs/2612.37744v1)
**arXiv ID:** `2612.37744v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.37744v1) | **Published:** 2026-12-22
**Authors:** Chongjun Tu, Wei Cheng, Peng Ye, Yicheng Rong, Gang Yu et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruner...
2. **Key Technical Contributions:** From Abstract: s break reasoning closure, and conventional joint distillation can disrupt correct predictions at smaller budgets. We present Nested-MoE, a lightweight two-stage framework that adapts one pretrained MoE into a strictly nested family of intact-expert sub-models across memory budgets. First, recalibra
3. **Methodology & Architecture:** Categories: cs.LG, cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-22. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
