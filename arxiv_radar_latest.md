# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-04 20:10:52 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers](http://arxiv.org/abs/2612.06316v1)
**arXiv ID:** `2612.06316v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.06316v1) | **Published:** 2026-12-03
**Authors:** Haodi Weng, Bohan Li, Tong Zhao, Dongcheng Luo, Zhenxin Diao et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** End-to-end autonomous driving increasingly relies on Transformer architectures, yet their growing parameter count and inference cost remain major obstacles to real-time deployment. We investigate whether looped Transformers, which reuse a small set of blocks across computation steps, can reduce mode...
2. **Key Technical Contributions:** From Abstract: l size and inference cost without sacrificing driving performance. Taking a strong Transformer-based driving architecture as our testbed, we systematically introduce looping into its perception, trajectory generation, and trajectory scoring modules. We find that looping is effective for perception a
3. **Methodology & Architecture:** Categories: cs.CV, cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Future Work
As discussed in Sec. 5, selective looping could be extended
to other driving architectures and to temporal inputs and ad-
ditional sensor modalities. LoopDrive also opens a direc-
tion that fixed-depth planners do not have. Since one model
runs with different loop counts (Sec. L), it could choose the
loop count per scene, using few loops in simple scenes and
more in complex ones, similar to fast and slow thinking.
In a preliminary analysis, choosing the best loop count for
each scene would clearly improve over any fixed count, but
the best count does not simply follow scene difficulty, and
simple signals such as the Stage-1 score do not predict it.
Learning to estimate how much computation a scene needs
is therefore a promising 
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Agentic Geometric Perception](http://arxiv.org/abs/2612.06322v1)
**arXiv ID:** `2612.06322v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.06322v1) | **Published:** 2026-12-03
**Authors:** Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observ...
2. **Key Technical Contributions:** From Abstract: ations, where images and videos captured in the wild may require different sources of evidence and reasoning strategies. Existing methods, whether feed-forward, optimization-based, or their combination, follow inference procedures designed in advance, limiting their ability to handle unexpected inpu
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-03. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Agentic Policies: A Tutorial](http://arxiv.org/abs/2612.06301v1)
**arXiv ID:** `2612.06301v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.06301v1) | **Published:** 2026-12-03
**Authors:** Benjamin A. Christie, Simon Stepputtis, Dylan P. Losey

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** General-purpose policies are a goal of modern robotics. One route is to train ever-larger robot foundation models on as much robot data as possible, as internet-scale data did for language models. But robot data is scarcer and more expensive than language and vision data. Agentic policies take a dif...
2. **Key Technical Contributions:** From Abstract: ferent route: they pair an off-the-shelf language or vision-language model with a harness that the designer builds to connect the model to the robot. The model is never trained on the robot or task. Instead, it uses its common-sense reasoning in a closed loop: it decides what to sense or how to move
3. **Methodology & Architecture:** Categories: cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-03. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [MINDI: The Missing Instance Dimension in Visual Foundation Models](http://arxiv.org/abs/2612.06304v1)
**arXiv ID:** `2612.06304v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.06304v1) | **Published:** 2026-12-03
**Authors:** Florent Chiaroni, Ola Ahmad

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. As a result, extracting instance-level p...
2. **Key Technical Contributions:** From Abstract: redictions from frozen backbones commonly requires sophisticated task-specific decoders. We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic cap
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-03. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning](http://arxiv.org/abs/2612.06293v1)
**arXiv ID:** `2612.06293v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.06293v1) | **Published:** 2026-12-03
**Authors:** Saman Motamed, Minghao Chen, Luc Van Gool, Iro Laina

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Many visual question answering (VQA) tasks on video depend on how specific objects move, change and interact, such as which one moved, what hit it, how many landed in a basket, or whether what happened was physically plausible. A person could answer such questions from a clip that shows only the obj...
2. **Key Technical Contributions:** From Abstract: ects, with everything else blanked out. Is that enough for a video language model (VLM), and if not, what else does it need to see? To address this question, we analyze object-centric reasoning in VLMs, tracing which visual tokens carry information about individual objects. For this analysis, we bui
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-03. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [FireAnt: Efficient on-device agentic phone control](http://arxiv.org/abs/2612.06285v1)
**arXiv ID:** `2612.06285v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.06285v1) | **Published:** 2026-12-03
**Authors:** Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps, Alex Batlle Casellas, Aleksandr Ermolov et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is no...
2. **Key Technical Contributions:** From Abstract: t incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those apps only expose GUI as interfacing option. As a result, the strongest available agents for that interface are large vision-language models (LVMs). Attempts at increasing system effic
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-03. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?](http://arxiv.org/abs/2612.06314v1)
**arXiv ID:** `2612.06314v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.06314v1) | **Published:** 2026-12-03
**Authors:** Yusuf Dalva, Arpit Bansal, Ashwini Pokle, Peyman Milanfar, Mauricio Delbracio

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Training generative vision models natively across multiple resolutions and aspect ratios is costly with standard patch-based tokenizers. The visual token count grows linearly with image area, while the cost of computing self-attention scores in a diffusion transformer (DiT) grows quadratically with ...
2. **Key Technical Contributions:** our main contributions
below.
• We introduce ScaleTok, a unified visual tokenizer for im-
ages of varying resolutions and aspect ratios. An explicit
allocation rule controls how the length of its 1D latent
representation scales with image area. To support these
geometries within a single model, we propose Continu-
ous Aspect-Aware Positional Embeddings (CAPE), which
crop a shared coordinate grid to each aspect ratio before
resizing it, avoiding unequal stretching of the two axes.
• We present a controlled analysis of how latent capacity
should scale with image area across different backbone
widths. Square-root allocation approaches the reconstruc-
tion fidelity of linear allocation with a shorter sequence,
reducing downstream DiT compute wh
3. **Methodology & Architecture:** Categories: cs.CV. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-03. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [DexNDF: Object-Aware Geometric Dexterous Hand Priors](http://arxiv.org/abs/2612.06306v1)
**arXiv ID:** `2612.06306v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.06306v1) | **Published:** 2026-12-03
**Authors:** Zuhao Liu, Tolga Birdal

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field. We represent revolute joints on a product of circles via our TorusHand. Through...
2. **Key Technical Contributions:** From Abstract:  embodiment-specific embeddings, object-aware grasp pooling, and negative sampling, we learn a shared conditional field, which is formulated as an energy-based model, that connects distance-field gradients to the Riemannian score, yielding a score direction supervision alongside distance regression.
3. **Methodology & Architecture:** Categories: cs.RO, cs.CV, stat.ML. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-03. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Self-Reinforcing Creativity in Diffusion Generative Models](http://arxiv.org/abs/2612.06302v1)
**arXiv ID:** `2612.06302v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.06302v1) | **Published:** 2026-12-03
**Authors:** Maya Vishnevsky, Shelly Golan, Guy Ohayon, Daniel Cohen-Or, Or Patashnik

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Creativity is commonly understood as the production of content that is both novel and meaningful. While existing diffusion models can synthesize images that appear to generalize beyond the training data, their creative capacity remains limited. In this paper, we present a method for fine-tuning a di...
2. **Key Technical Contributions:** In this work, we
study computational creativity in the context of visual con-
tent generation. For example, given the prompt “musical in-
strument”, standard sampling may produce familiar instru-
ments, whereas the bottom example in Figure 1 presents an
unfamiliar design that nevertheless remains recognizable as
a musical instrument. In the current data-driven era, many
computational tasks are solved by learning patterns from
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI, cs.GR, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-03. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos](http://arxiv.org/abs/2612.06297v1)
**arXiv ID:** `2612.06297v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.06297v1) | **Published:** 2026-12-03
**Authors:** Mingfei Chen, Amrita Mazumdar, Elie Aljalbout, Alperen Degirmenci, Shengze Wang et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task. While existing works study social navigation or conversational...
2. **Key Technical Contributions:** From Abstract:  interaction in isolation, we address both together and formulate this fundamental capability as interaction-aware navigation, pursuing a destination while orienting toward live speakers within a natural reaction window even when the speaker is independent of the destination. We present RoboLINE, th
3. **Methodology & Architecture:** Categories: cs.RO, cs.AI, cs.CV, cs.HC. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-03. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
