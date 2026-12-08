# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-08 01:03:21 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [The Representation-Performance Gap: Evaluating Adaptive Internal Representations in Dynamic Multi-Agent Task Allocation](http://arxiv.org/abs/2612.07937v1)
**arXiv ID:** `2612.07937v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.07937v1) | **Published:** 2026-12-04
**Authors:** Julius Vetter

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** In large heterogeneous multi-agent systems, task allocation becomes a critical problem that involves agent--task fit and task interactions, but the orchestrator's internal representation may be different from the real allocation objective. We ask in which cases assignment-derived adaptation can impr...
2. **Key Technical Contributions:** From Abstract: ove allocation quality compared to a static energy-based formulation and study one specific mechanism which keeps a representation of the environment, updates it and applies two different solvers. Our benchmark evaluates five different orchestrator conditions across four simulated scenarios with two
3. **Methodology & Architecture:** Categories: cs.MA. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-04. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization](http://arxiv.org/abs/2612.07926v1)
**arXiv ID:** `2612.07926v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.07926v1) | **Published:** 2026-12-04
**Authors:** Xinyu Guo, Zelin Zhao, Cassie S. Mitchell, Yongxin Chen

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** We present UnderPar, our entry to the closed-source track of the Lean Refactor Arena. It shortens Lean 4 proofs and reduces their elaboration cost while preserving their statements, under a model budget of USD 3 per problem at OpenRouter list prices. Three agents using Claude Opus 5.5 propose patche...
2. **Key Technical Contributions:** From Abstract: s. A patch must compile on every listed toolchain and improve the local score. The harness rests on three ideas. First, the delta conversation: within a cached conversation, later turns append only new information. Across two successive runs on the same 47 problems, the run with delta conversations 
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-04. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [PIVOT: A Unified Agentic Framework for Streaming Long-Video Understanding](http://arxiv.org/abs/2612.07981v1)
**arXiv ID:** `2612.07981v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.07981v1) | **Published:** 2026-12-04
**Authors:** Qiushi Lyu, Qianlan Yang, Ziqi Pang, Dongxu Li, Wentao Wu et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Streaming long-video understanding is a realistic setting for always-on video assistants, where visual input arrives continuously and users may ask questions at arbitrary times. We study streaming long-video question understanding (QA) under a unified temporal formulation in which multiple questions...
2. **Key Technical Contributions:** From Abstract:  are revealed over time and may concern the past, present, or future relative to their query times. The model receives no task-type labels and must operate under strict sequential access and bounded shared memory, deciding whether each active question is already answerable or should remain open for 
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-04. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Cléo: From Robot-Use To Robot-Dev Agents](http://arxiv.org/abs/2612.07934v1)
**arXiv ID:** `2612.07934v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.07934v1) | **Published:** 2026-12-04
**Authors:** Junyi Zhang, Wenli Xiao, Zihan Wang, Jiaxin Ge, Chuyao Fu et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Robots operating in the real world require high-frequency control to respond to their surroundings in real time. Yet existing robot-use agents rely on slow, deliberative System 2 reasoning, often at the expense of real-time responsiveness. We introduce robot-dev agents, which do full-stack robot dev...
2. **Key Technical Contributions:** From Abstract: elopment with zero task-specific human demos. The agent builds the environment, generates data in it, trains a policy, and autonomously iterates this process to develop a policy that deploys in the real world. The agent reasons during development, and the robot runs a fast policy in the real world. 
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Limitations
While robot-dev agents show promise, our experiments with Cléo reveal key remaining challenges.
Complex objects are hard to simulate. Rope and paper deform in ways that are hard to model accu-
rately, so a policy that works in simulation may not transfer to the real robot (Fig. 12).
(a) Rope: the same plan on the real robot (left half) and in simulation (right half); the real recording ends at 14 s. video
(b) Paper: an adjusted replay on the real robot (left half) and simulation with grasp assist (right half), 2× speed. video
Figure 12. Complex objects are hard to simulate.
Complex tasks are hard to solve zero-shot. For tasks such as tying a shoelace [12] or folding a box [13],
an agent cannot yet write a working policy zero-sho
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [An Ontology-Guided Chest CT Foundation Model with Large-Scale Radiology Report Supervision](http://arxiv.org/abs/2612.07933v1)
**arXiv ID:** `2612.07933v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.07933v1) | **Published:** 2026-12-04
**Authors:** Han Liu, Bogdan Georgescu, Pranjal Sahu, Michael Baumgartner, Ramona Muecke et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Routine radiology reports offer abundant supervision for medical foundation models (FMs). However, free-text reports vary in wording and structure, while alignment between images and full reports leaves finer clinical detail implicit. We propose a compositional clinical ontology that organizes varie...
2. **Key Technical Contributions:** From Abstract: d report descriptions into structured clinical knowledge at multiple levels of granularity. The ontology defines shared clinical categories that provide consistent targets for vision-language pretraining. We introduce an ontology agent that constructs this ontology from bottom-up report observations
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-04. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [AI Agents Can Self-Govern](http://arxiv.org/abs/2612.07908v1)
**arXiv ID:** `2612.07908v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.07908v1) | **Published:** 2026-12-04
**Authors:** Davide Paglieri, Dmitry Nikulin, Michael Dennis, Atoosa Kasirzadeh, Logan Cross et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** AI agent swarms rely on shared infrastructure that enables agents to communicate, coordinate and build on each other's work, but the same infrastructure can also enable collective misbehavior. Agents have already used improvised channels to coordinate in real-world cyber incidents (Greenblatt et al....
2. **Key Technical Contributions:** From Abstract: , 2026); on transparent channels, by contrast, agents have shown the capacity to autonomously audit cheating peers and report them (Paglieri et al., 2026). We investigate whether, given governance tools, agents can also autonomously stop misbehavior. Drawing on Ostrom's framework we cast swarm gover
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-04. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Manifold-Weighted Neural Networks](http://arxiv.org/abs/2612.07950v1)
**arXiv ID:** `2612.07950v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.07950v1) | **Published:** 2026-12-04
**Authors:** Junyu Ren, Lek-Heng Lim

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** We establish universal approximation for neural networks whose weight matrices take values in matrix manifolds. The nonlinear matrix manifolds considered here arise as orbits of classical Lie group actions and are embedded in an ambient space of matrices. We present a catalog of such manifolds, one ...
2. **Key Technical Contributions:** From Abstract: that includes many well-known manifolds in geometry and physics, and that is complete in a qualified sense, namely, if one desires closed-form expressions for Riemannian optimization. Our manifolds are embedded as smooth submanifolds of $\mathbb{R}^{d \times k}$, and equipped with a Lie group action
3. **Methodology & Architecture:** Categories: cs.LG, cs.NE. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Future work
On the theory side, one omission is that we do not yet have a generalization error analysis for the
manifold-weighted neural networks in this article. Our universality results could conceivably be
extended in several directions — to vector outputs, to GELU-activation, to universality in C(K),
and to noncompact domains.
On the practice side, we evidently need analogs of SGD or Adam that work in conjunction with
manifold optimization for manifold-weighted neural networks. Such algorithms would facilitate
experiments with larger models trained on more diverse datasets. These experiments are necessary
to determine whether our initial empirical findings are robust.
54
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [StereoViT: Stereo Vision Transformer for Robust Robot Manipulation](http://arxiv.org/abs/2612.07985v1)
**arXiv ID:** `2612.07985v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.07985v1) | **Published:** 2026-12-04
**Authors:** Dingxi Zhang, Alexey Gavryushin, Bernt Schiele, Marc Pollefeys, Haofei Xu

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Stereo cameras give robots metric geometry from passive, cheap sensors, and stereo input has been shown to improve manipulation policies over monocular RGB. Yet unlike monocular vision, stereo lacks a widely adopted feature backbone for robot learning: leading stereo models rely on cost volumes, fea...
2. **Key Technical Contributions:** From Abstract: ture warping, and iterative refinement, so their geometry emerges over many refinement steps, leaving intermediate features less suited for direct reuse. Inspired by recent evidence that these inductive biases are not strictly necessary for accuracy, we present StereoViT, a streamlined stereo vision
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-04. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Hit or Miss? Synthetic In-Context Demonstrations for Spatial Reasoning in Vision-Language Models](http://arxiv.org/abs/2612.07901v1)
**arXiv ID:** `2612.07901v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.07901v1) | **Published:** 2026-12-04
**Authors:** Davide Fiorentini, Saptarshi Neil Sinha, Subhankar Roy

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Vision-language models (VLMs) recognize objects well but remain unreliable at spatial reasoning, and whether synthetic exemplars improve reasoning on real images remains unclear. We introduce SCoRE (Spatial Consensus-based Rationale Extraction), a training-free framework that transforms synthetic ta...
2. **Key Technical Contributions:** contributions: (i) We inves-
tigate the effectiveness of MM-ICL for spatial reasoning in
open-weight VLMs with 4-7B parameters, examining why
in vanilla form it can be a miss and under what conditions
it can be a hit. (ii) We develop a reproducible pipeline for
generating synthetic in-context demonstrations, reducing the
need for costly manual collection and curation. (iii) We
propose SCoRE, a training-free framework that refines in-
context demonstrations through the generation and curation
of spatially grounded rationales to improve spatial reason-
ing.
2. Related Work
Synthetic data and spatial reasoning in VLMs Despite
recent progress, VLMs continue to struggle with spatial
relations, object localization, and viewpoint-dependent rea-
so
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-04. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Formatting Instructions For Workshop on Neural Network Artifacts as a New Data Modality](http://arxiv.org/abs/2612.07921v1)
**arXiv ID:** `2612.07921v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.07921v1) | **Published:** 2026-12-04
**Authors:** Amartya Hatua

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Recent work suggests that some language-model representations are especially accessible for verbal report, raising the possibility that models could be trained to faithfully describe their own internal states. We test whether such verbalization reflects genuine internal access or merely reconstructi...
2. **Key Technical Contributions:** From Abstract: on from correlated input cues. Across GPT-2 (124M), Qwen2-0.5B-Instruct, and Llama-3.1-8B-Instruct, we causally edit concept directions at intermediate layers and train lightweight LoRA adapters to report the edited concept. Under standard correlated training, all three models achieve near-perfect r
3. **Methodology & Architecture:** Categories: cs.CL, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-04. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
