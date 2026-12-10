# arXiv AI & Computer Science Research Radar
**Generated:** 2026-12-10 02:04:44 UTC
**Target Categories:** cs.AI, cs.LG, cs.CL, cs.CV, cs.RO, cs.MA, cs.NE, stat.ML, cs.SE, cs.CR, cs.DC, cs.IR
**High-Yield Papers Analyzed:** 10

---

### [Agent Capability as a Resource: Feasibility-Oriented Neural Auction for Capability-aware Task Allocation in the Internet of Agents](http://arxiv.org/abs/2612.14229v1)
**arXiv ID:** `2612.14229v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.14229v1) | **Published:** 2026-12-09
**Authors:** Yongju Tong, Jiawen Kang, Ying-Jun Angela Zhang, Jianhang Tang, Xiaohuan Li et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** The Internet of Agents (IoA) enables heterogeneous autonomous agents to collaborate and execute distributed tasks through wired/wireless connectivity. Unlike conventional resource orchestration, task execution in IoA depends on both wireless communication and computing resources and agent-specific p...
2. **Key Technical Contributions:** From Abstract: erception, reasoning, and execution capabilities. Therefore, we propose a new resource-capability-aware task allocation framework for heterogeneous IoA networks. We jointly characterize the physical resources and capabilities of agents through resource-capability profiles and model task requirements
3. **Methodology & Architecture:** Categories: cs.NI, cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** CONCLUSION
In this paper, we proposed a resource-capability-aware task
allocation framework for heterogeneous IoA, jointly charac-
terizing communication, computation, and memory resources
together with perception, reasoning, and execution capabili-
ties. We developed a feasibility-oriented neural unit-demand
auction that incorporates auction platform-verified resource-
capability feasibility into randomized allocation and payment
learning. To improve regret estimation during training, we
further designed a hybrid multi-start best-misreport search
combining diverse initialization, gradient-based refinement,
and derivative-free exploration. Experiments on a common
realistic test set showed that the proposed method substan-
tially reduced emp
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Data-Efficient Attribute Classification for Wildlife Re-Identification with Vision Foundation Models](http://arxiv.org/abs/2612.14262v1)
**arXiv ID:** `2612.14262v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.14262v1) | **Published:** 2026-12-09
**Authors:** Ankit Kumar Upadhyay, Fedor Zolotarev, Ekaterina Nepovinnykh, David Kimiti, Martha Fischer et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Photographic re-identification (re-ID) supports wildlife censuses by matching individuals across images, but upstream classifiers must first determine which detections are usable. Viewpoint (VP) classification groups detections by the visible side so that only same-side annotations are compared. Cen...
2. **Key Technical Contributions:** Contributions
Our main contributions are:
1. A modular pipeline combining SAM3 segmentation, frozen DINOv3 em-
beddings, and lightweight attribute classifiers. New imagery is encoded once;
for each input variant, only a feature standardizer and lightweight classifier
are fitted on CPU, without fine-tuning the visual backbone.
2. A systematic data-efficiency analysis across eight species, seven public
datasets, 13 task settings, 12 training fractions, and five folds. Our approach
reaches within 0.03 of its full-training macro F1 with 66–1,560 labels. When
both approaches use the same masked or unmasked crops, it reaches a shared
target with fewer labels in 10 of 13 settings, ties the CNN in two, and requires
morelabelsinone.Itsfull-dataF1ish
3. **Methodology & Architecture:** Categories: cs.CV, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-09. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [How Many Failures Make a Problem Hard? Sampling-Aware Filter-by-Failure Benchmark Construction](http://arxiv.org/abs/2612.14233v1)
**arXiv ID:** `2612.14233v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.14233v1) | **Published:** 2026-12-09
**Authors:** Abhishek Anand

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** A common way to build a hard benchmark is to keep only problems a reference model fails. When the model samples its answers, one failure is weak evidence: on four open-weight models and up to 2,400 integer-key math problems, at 4k-8k token budgets where most failures are truncations, the reference m...
2. **Key Technical Contributions:** From Abstract: odel's accuracy on the kept set with fresh attempts, which we call the residual accuracy, is still 15-24% on mixed pools (34% for one model on MATH-500 alone), and four failed attempts leave 4-5% (10%). Filtering below the evaluation token budget raises it: after one failed attempt at 4k tokens, the
3. **Methodology & Architecture:** Categories: cs.LG, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-09. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models](http://arxiv.org/abs/2612.14271v1)
**arXiv ID:** `2612.14271v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.14271v1) | **Published:** 2026-12-09
**Authors:** Omar Alama, Rajesh Padgilwar, Anthony Tan, Omid Alizadeh, Sebastian Scherer et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Grounding natural language in 3D space is a key enabler for embodied intelligence, augmented reality, and other computer vision applications. Yet 3D grounding methods mostly focus on objects, and fail to ground free space and surfaces (e.g., "the space behind the sofa"), which are crucial for search...
2. **Key Technical Contributions:** From Abstract: , cleaning, and object placement tasks. The few methods for free-space grounding predict points in a single image, thus failing to reason beyond occlusions. We present FreeGround, a multi-modal large language model that unifies grounding of free space, surfaces, and objects in 3D from multi-view ima
3. **Methodology & Architecture:** Categories: cs.CV, cs.CL, cs.RO. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-09. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [ATLAS: Agentic Template-Centric Log Search for Interactive Root Cause Analysis](http://arxiv.org/abs/2612.14245v1)
**arXiv ID:** `2612.14245v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.14245v1) | **Published:** 2026-12-09
**Authors:** Sayantan Pal, Arpit Mittal, Hezhi Xie, Ayush Kumar, Sean Noh et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** System logs provide critical observability into modern software environments, yet extracting actionable insights is increasingly impeded by the rigidity of standard retrieval methods. Engineers are currently forced to rely on keyword-driven searches that lack semantic flexibility, making debugging w...
2. **Key Technical Contributions:** From Abstract: orkflows vulnerable to log evolution and ineffective when diagnosing unprecedented failure modes. We present ATLAS, an agentic, template-centric log search framework that treats log templates rather than raw log lines as the fundamental retrieval unit. ATLAS combines compact embedding models with hy
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-09. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Variance-Aware Sequence Policy Optimization](http://arxiv.org/abs/2612.14253v1)
**arXiv ID:** `2612.14253v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.14253v1) | **Published:** 2026-12-09
**Authors:** Fangxun Shu, Yue Liao, Lei Zhang, Yongjie Ye, Haiyang Guo et al.

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Eliciting complex visual reasoning capabilities in VLMs via Reinforcement Learning is uniquely challenging due to the extreme heterogeneity of multimodal prompts. Existing policy optimization algorithms such as DAPO and GSPO fundamentally rely on static mechanisms to constrain policy updates. We ide...
2. **Key Technical Contributions:** From Abstract: ntify this as a critical \textit{Static Dilemma}: applying the exact same clipping range across all prompts completely ignores the drastic variations in task difficulty. Consequently, this rigid boundary truncates valuable exploration on complex tasks, while failing to suppress noisy updates on simp
3. **Methodology & Architecture:** Categories: cs.LG, cs.CL. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Conclusion
We identified the Static Dilemma in visual reasoning and
proposed Variance-Aware Sequence Policy Optimization
(VA-SPO), which modulates the trust region using the
model’s real-time policy-ratio variance. Across challenging
multimodalreasoningbenchmarks,VA-SPOconsistentlyim-
provesoverthesymmetricGSPObaseline,andtheadvantage
both scales with model capacity and transfers to text-only
reasoning. These results indicate that dynamic asymmetric
clipping preserves exploratory logic on hard prompts while
suppressingnoisyupdatesoneasyones,apracticaldirection
for multimodal reinforcement learning.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [ReaDMi: Task-Aware Optimization of Reasoning Data Mixtures for Large Language Model Post-Training](http://arxiv.org/abs/2612.14277v1)
**arXiv ID:** `2612.14277v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.14277v1) | **Published:** 2026-12-09
**Authors:** Gautam Singh, Kowshik Thopalli, Shashank Kushwaha, James Diffenderfer, Bhavya Kailkhura

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Although post-training on reasoning data has become a standard approach for improving the task-solving ability of large language models, it remains unclear what constitutes the right reasoning data mixture for a given target task. Prior work on data-mixture optimization has largely focused on pretra...
2. **Key Technical Contributions:** From Abstract: ining, while optimizing reasoning data for post-training remains underexplored. In this work, we propose ReaDMi, a reasoning data mixture optimization approach that performs task-conditioned mixture-optimization over multiple attributes of reasoning data, such as domain and reasoning-trace length. W
3. **Methodology & Architecture:** Categories: cs.LG. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-09. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Rolling KV Caches for Efficient Streaming Inference of Time-Series Foundation Models](http://arxiv.org/abs/2612.14237v1)
**arXiv ID:** `2612.14237v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.14237v1) | **Published:** 2026-12-09
**Authors:** Xiaojian Zhang, Shaoxu Song, Jianmin Wang

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Time-series foundation models provide accurate zero-shot forecasts, but streaming inference is expensive because each arrival slides the input by one patch while conventional inference re-encodes the entire window. Append-only language-model KV caching is inapplicable because a slide also evicts the...
2. **Key Technical Contributions:** From Abstract:  oldest patch and leaves the surviving states stale. We introduce a rolling KV cache that treats cross-window reuse as bounded staleness. Per-layer KV states reside in a ring buffer; each fast update evicts one slot, retains the survivors, and encodes only the new patch, while a full refresh every $
3. **Methodology & Architecture:** Categories: cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** CONCLUSION
Rolling KV encodes one arriving patch between full refreshes. The
period limits cache age and, under the stated assumptions, forecast
deviation. Longer histories pay off when they improve forecasts and
dominate encoding time. On Weather, four times more history at
the same latency budget reduces MSE by 17%. On held-out ETTm2
targets, 𝑅 = 256 gives a 1.08× speedup over StreamingLLM with a
0.17% increase in raw MSE. On 64 Solar streams, rolling is 3.18×
faster than StreamingLLM with 1.08% lower raw MSE across two
blocks. Jointly selecting context and refresh period requires timing
complete cycles and scoring held-out targets.
ACKNOWLEDGMENTS
This work is supported in part by the National Science and Technol-
ogy Major Project (2026
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [Average Forgetting Hides Individual Leaks: Risk-Sensitive Constrained Unlearning for Language Models](http://arxiv.org/abs/2612.14254v1)
**arXiv ID:** `2612.14254v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.14254v1) | **Published:** 2026-12-09
**Authors:** Junyi Chi

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Machine unlearning for language models typically optimizes average forgetting losses, yet individual items may remain highly extractable. Across synthetic corporate secrets and the TOFU benchmark, we show that models unlearned by NPO, GradDiff, and recent distributionally robust methods can exhibit ...
2. **Key Technical Contributions:** From Abstract: mean forget negative log-likelihood above that of a retrained reference while still disclosing individual items under stochastic decoding. We propose Risk-Sensitive Unlearning (RSU), a reference-free framework that minimizes retain loss subject to an explicit budget on aggregated per-item disclosure
3. **Methodology & Architecture:** Categories: cs.LG, cs.AI. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-09. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---

### [BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection](http://arxiv.org/abs/2612.14246v1)
**arXiv ID:** `2612.14246v1` | **PDF:** [View PDF](https://arxiv.org/pdf/2612.14246v1) | **Published:** 2026-12-09
**Authors:** Xinlong Xu, Leiming Yan

#### 5-Point Executive Dossier:
1. **Core Problem & Thesis:** Graph Retrieval-Augmented Generation (GraphRAG) can expose source text that was not itself ranked for query relevance. Prior attacks on conventional RAG target passage retrieval or answer generation, while attacks on GraphRAG typically target graph knowledge or reasoning. By formalizing GraphRAG ret...
2. **Key Technical Contributions:** contributions:
• We analyze GraphRAG at its retrieval interfaces and un-
cover a shared failure: the graph object that earns rele-
vance can differ from the text exposed to the LLM.
• We introduce BadCarrier, a query-aware black-box at-
arXiv:2612.14246v1  [cs.CL]  9 Dec 2026
tack that assigns retrieval to a routing block and prompt
delivery to a co-located prompt block.
• Across the original Microsoft GraphRAG and two recent
state-of-the-art systems (HippoRAG 2 and PropRAG) on
twoofthemostwidelyusedpublicmulti-hopQAbench-
marksinGraphRAGresearch(HotpotQAand2WikiMul-
tiHopQA), BadCarrier attains a 52.1–92.9% attack suc-
cessrate(ASR)intheGPT-4o-minimarkertask,exceed-
ing the strongest baseline by 3.8–45.8 points. Interface
measurementsandab
3. **Methodology & Architecture:** Categories: cs.CL, cs.IR. Focused on AI architecture, computational models, and algorithmic implementation.
4. **Key Results & Findings:** Published on 2026-12-09. Detailed empirical evaluation provided in full manuscript.
5. **Limitations & Radar Notes:** Assessed against specific benchmark environments; real-world scalability and safety guarantees require ongoing evaluation.

---
