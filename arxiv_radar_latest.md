# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-24 18:09:16 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [The Harness: One Agent Harness for Anything that Acts](http://arxiv.org/abs/2612.39739v1)
**arXiv ID:** `2612.39739v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.39739v1) | **Published:** 2026-12-23
**Authors:** Sihan Xu, Zilin Wang, Hui Shen, Zhengjie Xu, Weiyang Jin et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast but narrow; foundation...
2. **Key Technical Contributions:** From Abstract:  models are general but slow, costly, and unsafe when every action waits on them. We present The Harness, an open platform in which one harness turns a foundation model into a policy for any embodiment. Every decision is ordered code, then learned policy, then language model: the model writes progra
3. **Methodology & Architecture:** Categories: cs.AI, cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-23. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Learning Efficient Linguistic Protocols for Agent Communication](http://arxiv.org/abs/2612.39676v1)
**arXiv ID:** `2612.39676v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.39676v1) | **Published:** 2026-12-23
**Authors:** Zheng Wei Lim, Ivan Titov

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Large language model (LLM) agents often exchange verbose and redundant messages, incurring substantial computational overhead. Yet shorter messages can impose greater reasoning demands on their recipients, and messages of equal length can incur different decoding costs. We propose Efficient Linguist...
2. **Key Technical Contributions:** From Abstract: ic Protocols for Agent Communication (ELPAC), a lightweight framework that accounts for three dimensions of communication efficiency: sender output length, receiver processing effort, and architecture-specific decoding efficiency. Through curriculum-based reflective optimization, ELPAC learns human-
3. **Methodology & Architecture:** Categories: cs.CL, cs.MA. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-23. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](http://arxiv.org/abs/2612.39754v1)
**arXiv ID:** `2612.39754v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.39754v1) | **Published:** 2026-12-23
**Authors:** Jihyuk Byun, Jungmyung Wi, Geewook Kim

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do depends on the servic...
2. **Key Technical Contributions:** From Abstract: e, so an agent must follow the policy of its operator. We call this ability controllability, and existing benchmarks rarely measure it on live web services. We introduce H2WA, a benchmark of 283 tasks on 15 live websites, in English and Korean, where helpfulness to the user and harmlessness to other
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-23. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Code2Object : Benchmarking and Harnessing Agentic 3D Code Generation](http://arxiv.org/abs/2612.39734v1)
**arXiv ID:** `2612.39734v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.39734v1) | **Published:** 2026-12-23
**Authors:** Qinfeng Xiao, Chenhan Jiang, Wenyi Li, Xinyuan Zhang, Bo Yang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Frontier MLLMs excel at structured mechanical CAD modeling, yet how well they transcribe arbitrary, in-the-wild 3D objects into artist-grade procedural code remains unclear. To bridge this gap, we introduce Code2Object across three core contributions. First, we construct Code2Object-Bench for wild-t...
2. **Key Technical Contributions:** From Abstract: o-procedural 3D coding over 368 artist-authored assets across 11 categories, 40 subcategories, and diverse modeling styles, totaling 1,104 tasks with paired 3D ground truth under Multi-view-to-3D (MV-to-3D), Single-view-to-3D (SV-to-3D), and Clay-to-3D. Second, whereas existing metrics offer limited
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-23. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback](http://arxiv.org/abs/2612.39703v1)
**arXiv ID:** `2612.39703v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.39703v1) | **Published:** 2026-12-23
**Authors:** Vijayaraghavan Murali, Shubham Ugare, Pengcheng Yin, Satish Chandra

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Reinforcement learning (RL) with execution feedback has improved coding agents on public benchmarks, where each task comes with a test. Such feedback could help agents adapt to languages and frameworks underrepresented in their training data. In proprietary codebases, however, most real-world editin...
2. **Key Technical Contributions:** contributions:
• We introduce EditRL, an approach to adapting coding agents to proprietary code through agentic
RL on editing tasks mined from real developer–agent interactions. To our knowledge, EditRL is the
3. **Methodology & Architecture:** Categories: cs.SE, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Conclusion
We presented EditRL, an approach to adapting coding agents to proprietary code through reinforcement
learning on real developer editing tasks. By synthesizing execution-verified tests and combining them with
static analysis, EditRL turns everyday developer–agent interactions into a source of training supervision.
On a large industrial monorepo, EditRL improves pass@1 from 71.7% to 85.4%, outperforming Muse Spark
1.3 while using fewer tokens. Our ablations demonstrate that static and dynamic feedback are complementary
not only in the errors they detect but also in the behavior they encourage during training.
Our analysis suggests that adapting coding agents to an unfamiliar codebase need not rely solely on teaching
them its APIs a
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [A harness for evaluating coding agents that build surrogate models](http://arxiv.org/abs/2612.39727v1)
**arXiv ID:** `2612.39727v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.39727v1) | **Published:** 2026-12-23
**Authors:** Maxwell Bolt, Maurice Reimer, Ilias Bilionis

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Common engineering tasks, such as optimization and uncertainty quantification, require a large number of forward model solves and are often infeasible for expensive simulators. Approximating these simulators with machine learning surrogates pays the cost of training upfront to create an approximate ...
2. **Key Technical Contributions:** From Abstract: model that computes a forward solve in milliseconds. Powerful reasoning large language models with coding agent software, such as Codex and Claude Code, provide the foundation to automate time-intensive scientific machine learning tasks. Evaluation of these agents needs careful consideration and for
3. **Methodology & Architecture:** Categories: cs.CE, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-23. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](http://arxiv.org/abs/2612.39766v1)
**arXiv ID:** `2612.39766v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.39766v1) | **Published:** 2026-12-23
**Authors:** Yuxuan Zhang, Yiwen Xie, Haoxiang Cao, Shaoyong Li, Hao Zhang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Can AI agents rebuild a website simply by interacting with it? We introduce WebsiteBench, a benchmark of 70 full-stack websites built and reviewed by experts. In each task, an agent has 16 hours to explore a reference website through a browser and build an offline replica that matches its appearance...
2. **Key Technical Contributions:** From Abstract:  and behavior. The agent can revisit the reference website throughout development but has no access to its source code. We evaluate reconstructions using 46,916 hidden tests covering page responses, visual fidelity, multi-step interactions, and state persistence across restarts. Across eight frontie
3. **Methodology & Architecture:** Categories: cs.CL, cs.SE. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-23. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability](http://arxiv.org/abs/2612.39664v1)
**arXiv ID:** `2612.39664v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.39664v1) | **Published:** 2026-12-23
**Authors:** Leon Swazinna, Elisabeth Kirsten, Bruno Demattos Nogueira, Asja Fischer, Muhammad Bilal Zafar

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** LLMs are commonly evaluated using a single accuracy score, yet under non-greedy decoding an LLM can return different answers to the same question, even with the prompt and decoding configuration held fixed. We study this answer instability, sampling repeated generations across six models, five bench...
2. **Key Technical Contributions:** contributions: (i)
We establish answer (in)stability as an evaluation
dimension distinct from accuracy, and show both
empirically and theoretically how stable accuracy
can coexist with substantial answer instability. (ii)
We characterize where instability concentrates and
show that answer-changing generations typically
diverge early. (iii) We show that instability can be
predicted before generation and harness it to guide
self-consistency and allocate inference-time com-
pute more efficiently. Together, our findings show
that accuracy alone gives an incomplete account of
model behavior under stochastic generation. Eval-
uations should report not only how often a model
is correct, but also how concentrated its answer
distribution is at the p
3. **Methodology & Architecture:** Categories: cs.CL, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-23. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Session Master Kit: Running a Long-Lived Autonomous Loop](http://arxiv.org/abs/2612.39690v1)
**arXiv ID:** `2612.39690v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.39690v1) | **Published:** 2026-12-23
**Authors:** Leszek Sliwko

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an open-source coordination kit that keeps an autonomou...
2. **Key Technical Contributions:** From Abstract: s loop of such agents running across many sessions. One long-lived master session plans and reviews, worker agents from several providers implement the changes, and one human decides. First, decisions persist: tasks, questions, and answers live in an append-only ledger, and a hook can hold compactio
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Conclusion
This paper presented Session Master Kit, with which one developer kept LLM agents working on a large
project and on the kit itself, across compactions, restarts, and changes of provider, and then brought two
more projects under the same master. Of the 1,498 tasks in its ledger, 1,409 were done.
Two ideas carry this result. Decisions live in files, in a ledger, numbered questions, and a handover note
that is refreshed before the context is compacted, so that they outlast any session. Token use is a design
goal: between the two recorded periods, the average context per request of the main sessions fell from about
380k to 185k tokens. With the routine work automated, one master session orchestrated several projects
side by side and 
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work](http://arxiv.org/abs/2612.39769v1)
**arXiv ID:** `2612.39769v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.39769v1) | **Published:** 2026-12-23
**Authors:** Weijie Lyu, Dingyi Dai, Ming-Hsuan Yang

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Classic psychology experiments are increasingly used to study language-model agents, but agents may already know them from their training data. The usual fix disguises the experiment as a new task, but the agent is still given this task alone, whereas in real use such a request arrives in the middle...
2. **Key Technical Contributions:** From Abstract:  of other work. We build a simulated food-delivery platform and run six classic experiments on obedience, conformity and helping in three forms: the original procedure, a stand-alone task transposed to the platform, and the same task embedded in an ordinary working day. In the original form, the six
3. **Methodology & Architecture:** Categories: cs.AI, cs.CL, cs.CY. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-23. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
