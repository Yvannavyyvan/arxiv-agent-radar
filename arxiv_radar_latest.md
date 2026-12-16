# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-16 20:39:51 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [Theta: A Foundation Model of Neural Networks](http://arxiv.org/abs/2612.25075v1)
**arXiv ID:** `2612.25075v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.25075v1) | **Published:** 2026-12-15
**Authors:** Boris Knyazev, Urban Lutz, Damian Falk, David Jin, Aron Asefaw et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on...
2. **Key Technical Contributions:** contributions:
• Model. We present Theta, a family of transformer autoencoders of neural network weights with a simple
neuron-wisetokenization,avariationalbottleneckwith2×compression,andLAPE,alanguage-augmented
positional embedding (Section 3).
• Data. Wecurate50,000models(about170Bweighttokens)frommorethan3.2MHuggingFacerepositories
with a quality score built from metadata signals, as well as safety and license screens (Section 4).
• Scale. We pretrain Theta-200M, Theta-1B, and Theta-3B on the full collection and study how model size
and training tokens affect downstream behavior (Sections 5 and 6).
• Capabilities without task-specific training (Figure 1). Theta’s latent space organizes models by domain
and model family (Section 6.1); Thet
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI, cs.CL, cs.CV, cs.NE. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-15. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](http://arxiv.org/abs/2612.25122v1)
**arXiv ID:** `2612.25122v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.25122v1) | **Published:** 2026-12-15
**Authors:** Weiye Hu, Baijun Chen, Zhangzheng Tu, Chen Jing, Zeming Yang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -- a capability known as recursive self-improvement (RSI). However, rising success rates on a repeatedly practiced task can reflect narrow trajectory memorizatio...
2. **Key Technical Contributions:** From Abstract: n rather than generalizable competence. To separate transferable capability growth from single-task overfitting, we introduce RoboRSIBench, a benchmark and evaluation framework for embodied RSI. Built on continuous simulation environments, RoboRSIBench comprises 30 dynamic, time-critical, and mobile
3. **Methodology & Architecture:** Categories: cs.RO, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-15. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Modeling Interaction-Aware Driving Behavior using Graph-Based Representations and Multi-Agent Reinforcement Learning](http://arxiv.org/abs/2612.25046v1)
**arXiv ID:** `2612.25046v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.25046v1) | **Published:** 2026-12-15
**Authors:** Fabian Konstantinidis, Moritz Sackmann, Ulrich Hofmann, Christoph Stiller

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Modeling the driving behavior of traffic participants in highly interactive traffic situations, such as roundabouts, poses a significant challenge due to the complex interactions and the variety of traffic situations. To address this task, we propose a combination of graph-based representations of t...
2. **Key Technical Contributions:** From Abstract: he environment with MARL. By utilizing a graph-based representation of the local environment of each vehicle, our approach efficiently accounts for road structures and a varying number of surrounding vehicles interacting with each other. Building upon this representation, MARL enables us to learn a 
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** CONCLUSION
This work focuses on modeling driving behavior in
interactive driving situations. The task is formulated as a
POMG and solved by combining graph-based representations
of the agent’s local environment and MARL. Assuming
homogeneity among the agents enables us to train the model
using the on-policy PPO algorithm, which accounts well for
the non-stationarity arising from multiple agents concurrently
learning in a shared environment. Our approach incorporates a
vectorized representation of an agent’s static environment and
introduces an adapted version of VectorNet [18] to map these
local observations to actions. By utilizing this framework,
our model has the potential to handle diverse situations
without requiring manual feature eng
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [AnchorOpt: Structured Runtime Optimization in Agent Harnesses](http://arxiv.org/abs/2612.25069v1)
**arXiv ID:** `2612.25069v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.25069v1) | **Published:** 2026-12-15
**Authors:** Wei Sun, Tenzin Gyaltsen, Ruofeng Liu, Linh Tran

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery. Optimizing these decisions jointly is challenging: intervention placement determines what can be observed and executed, signals and policies mu...
2. **Key Technical Contributions:** From Abstract: st be designed together, and local modifications interact through downstream trajectories. We introduce AnchorOpt, a structured runtime optimization framework that decomposes this coupled runtime-control problem into tractable local decisions within a fixed agent loop. First, backward localization i
3. **Methodology & Architecture:** Categories: cs.AI, cs.CL, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-15. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Estimating LLM Serving Latency Near and Beyond the Training Data](http://arxiv.org/abs/2612.25078v1)
**arXiv ID:** `2612.25078v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.25078v1) | **Published:** 2026-12-15
**Authors:** Yasmin Moslem, John D. Kelleher

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Choosing hardware for serving a large language model (LLM) requires latency estimates for GPUs and models that have not been measured. In this work, we investigate how the error of such estimates changes when the GPU, the model, or the deployment's configuration differs from the training data, and h...
2. **Key Technical Contributions:** From Abstract: ow much one measured run on the target GPU improves them. We predict time per output token (TPOT) with a roofline bound computed from public specifications and with learned corrections to it. We hold out GPUs, GPU families, models, and attention designs from 3,286 runs of the public InferenceX bench
3. **Methodology & Architecture:** Categories: cs.PF, cs.DC, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-15. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks](http://arxiv.org/abs/2612.25112v1)
**arXiv ID:** `2612.25112v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.25112v1) | **Published:** 2026-12-15
**Authors:** Borun Shi, Alfred Clemedtson

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperfor...
2. **Key Technical Contributions:** From Abstract: m, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbo
3. **Methodology & Architecture:** Categories: cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-15. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Pattern Storage and Retrieval in CA3-Inspired Spiking Neural Networks at Reduced Scales](http://arxiv.org/abs/2612.25084v1)
**arXiv ID:** `2612.25084v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.25084v1) | **Published:** 2026-12-15
**Authors:** Ribka Tiruneh, Joseph A. Kilgore, Gina C. Adam

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Understanding which features of biological neural circuits are needed for stable memory storage and pattern completion can guide the design of adaptive and energy-efficient artificial neural networks. The hippocampal CA3 region is believed to support associative memory through recurrent excitation, ...
2. **Key Technical Contributions:** From Abstract: inhibitory regulation, and synaptic plasticity. Although full-scale CA3 models have demonstrated robust cell-assembly formation and retrieval, whether these functions persist in highly reduced networks with severe size and connectivity constraints remains unclear. We investigate associative memory a
3. **Methodology & Architecture:** Categories: cs.NE, cs.AI, cs.LG, eess.SP. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-15. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [ReSight: Agentic Tracking for Referring Video Object Segmentation](http://arxiv.org/abs/2612.25148v1)
**arXiv ID:** `2612.25148v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.25148v1) | **Published:** 2026-12-15
**Authors:** Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Seyedarmin Azizi

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist across many frames. We pr...
2. **Key Technical Contributions:** From Abstract: esent a training-free agentic framework that equips a multimodal large language model with tools to look, track, and reconsider. The agent combines visual inspection, point-based mask editing, track propagation, and editable written memory to follow the original referring expression. Current predict
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-15. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines with Minimally Important Difference Context](http://arxiv.org/abs/2612.25099v1)
**arXiv ID:** `2612.25099v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.25099v1) | **Published:** 2026-12-15
**Authors:** Xuan Zhong Feng, Keying Lyu, Anas H. Alzahrani

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Clinical practice guidelines require repeated evidence retrieval, screening, appraisal, synthesis, recommendation formulation, and document preparation. Large language models may reduce drafting burden, but unconstrained generation is poorly suited for guideline development because black-box outputs...
2. **Key Technical Contributions:** From Abstract:  can hallucinate, obscure the link between evidence and recommendations, and make the reasoning behind generated text difficult to verify. To address these problems, we present CPGLM, a model-independent, agentic prototype for rapid clinical practice guideline drafting. CPGLM connects a search guide
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** limitations
The final selected pages include the draft’s limitations, proposed updates, threshold extraction table and generated references.
Clinical Practice Guideline GRADE Evidence-Based Recommendations
• Benefits: Incidence of atopic dermatitis at 12 months was reduced (13.2% vs 25.0%,
RR0.53, moderate certainty). Transepidermal water loss data suggested a net lack of
benefit or possible harm (moderate certainty). No reliable effect estimates were available
for skin pH, erythema, or stratum corneum hydration.
• Harms: Infection risk increased (RR=1.55, 95%CI1.15–2.09, moderate certainty).
Transepidermal water loss data indicated potential harm or no benefit (moderate certainty).
No data were available for skin pH, erythema, or stratum c
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget](http://arxiv.org/abs/2612.25139v1)
**arXiv ID:** `2612.25139v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.25139v1) | **Published:** 2026-12-15
**Authors:** Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo, Gertjan J. Burghouts, Cees G. M. Snoek

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights separately for each target sparsity, or train the network itself to support several sparsities. We prop...
2. **Key Technical Contributions:** Contributions
1. Endpoint saliency. We derive a saliency for every MLP neuron and attention head from a second-order
expansion of the change of the generated latent, and estimate it through the full guided sampling
trajectory with random probes (Section 4.1).
2. One ranking for every budget. A greedy pass that keeps the interactions within each output
projection turns one scoring pass on the dense model into a single ranking that serves any constant or
per-stage budget (Section 4.2).
3. Budget conditioning. A budget-conditioned adapter, which offsets the adaLN modulation and rescales
the kept units, recovers the quality lost to pruning with 0.9% of the parameters, while the pretrained
weights stay unchanged (Section 4.3).
2
3. **Methodology & Architecture:** Categories: cs.CV, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-15. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
