# AI Campus Champions Program Summer 2026 — Complete Terminology Glossary
## Weeks 1–5

*Compiled across the full program arc. Sources: Bommasani et al. (2021), Wei et al. (2022), Ji et al. (2023), Noy & Zhang (2023), Dell'Acqua et al. (2023), Stanford AI Index (2025), Buolamwini & Gebru (2018), Bender et al. (2021), NIST AI 100-1 (2023), UNESCO (2021).*

---

## Week 1 — AI Taxonomy & Foundation Models

| Term | Definition | Source |
|---|---|---|
| Artificial Intelligence (AI) | Broadest umbrella term for any computational approach enabling machines to perform tasks normally requiring human reasoning, perception, or decision-making — includes rule-based systems as well as modern neural networks. | General |
| Machine Learning (ML) | A subset of AI in which systems improve performance by finding patterns in data rather than following hand-coded rules. | General |
| Deep Learning | A subset of ML using neural networks with many stacked layers to automatically learn hierarchical representations from raw, unstructured data (images, audio, text) without hand-engineered features. | General |
| Neural Network | The architectural mechanism underlying deep learning — interconnected layers of nodes that transform inputs into outputs via learned numerical weights. | General |
| Foundation Model | A model trained on broad data at scale (via self-supervision) that can be adapted to a wide range of downstream tasks, rather than built for one specific purpose. | Bommasani et al. (2021) |
| Generative AI | AI systems defined by their output type — producing new text, images, audio, video, or code — rather than by architecture. | General |
| Large Language Model (LLM) | A foundation model trained specifically on text via next-token prediction, powering chatbots, writing tools, and reasoning systems. | General |
| Transformer | The neural network architecture (introduced 2017) using self-attention to relate every token in a sequence to every other token in parallel, replacing sequential RNN processing. | General |
| Emergence | Capabilities that appear in a model as a consequence of scale — implicitly induced by training rather than explicitly programmed; cannot be predicted from smaller models. | Bommasani et al. (2021) |
| Homogenization | The trend of a small number of foundation models serving as the shared base for a very large number of downstream applications — creates leverage but also single points of failure. | Bommasani et al. (2021) |
| Fine-tuning | An adaptation method that updates a model's weights via additional training on a smaller, targeted dataset — genuinely modifies the model. | General |
| In-context learning | An adaptation method where examples or instructions are provided directly in the prompt; the model's behavior shifts for that session only — no weights are changed. | General |

---

## Week 2 — Prompting Strategies & Reasoning

| Term | Definition | Source |
|---|---|---|
| Zero-shot prompting | Giving the model a task description with no worked examples; the model relies entirely on pre-trained knowledge to infer format and approach. | General |
| Few-shot prompting | Providing 2–5 worked examples before the target question so the model can pattern-match to a demonstrated format and reasoning structure via in-context learning. | General |
| Chain-of-thought (CoT) prompting | A specific type of few-shot prompting where the worked examples include explicit intermediate reasoning steps (not just question→answer), which the model then replicates before its own answer. | Wei et al. (2022) |
| Reasoning chain | The sequence of explicit intermediate steps connecting a question to its answer; must precede the answer to influence it, since each step conditions the probability of the next. | Wei et al. (2022) |
| Emergent ability | A capability (such as effective CoT reasoning) present only above a scale threshold (~100B parameters) — absent or actively harmful in smaller models. | Wei et al. (2022) |

---

## Week 2 — Hallucination Taxonomy

| Term | Definition | Source |
|---|---|---|
| Hallucination (NLG) | Generated text that is fluent and coherent in appearance but unfaithful to the source input, factually incorrect, or unverifiable. | Ji et al. (2023) |
| Intrinsic hallucination | Output that directly contradicts information present in the source input — detectable by comparing output to source. | Ji et al. (2023) |
| Extrinsic hallucination | Output that adds information beyond the source input — cannot be verified from the source; may be accurate or fabricated. | Ji et al. (2023) |
| Faithfulness | The property of staying consistent with the source input provided — the antonym of hallucination relative to what was given. | Ji et al. (2023) |
| Factual grounding / Factuality | The property of being anchored in what is actually true about the world (not just the source) — verifiable against external authoritative sources. | Ji et al. (2023) |
| Factual hallucination | A claim that is objectively wrong when checked against the world (e.g., a fabricated citation or incorrect statistic). | Extended taxonomy |
| Relational hallucination | Individually correct facts connected in an incorrect relationship (e.g., correct anatomical structures, wrong causal link between them). | Extended taxonomy |
| Temporal hallucination | Information that was accurate at training time but is presented as current when it has since become outdated. | Extended taxonomy |

---

## Week 2 — Benchmarks & Capability Evaluation

| Term | Definition | Source |
|---|---|---|
| Benchmark | A standardized test measuring AI performance on a specific task type, enabling objective comparison across models. Examples: SWE-bench (coding), GPQA (graduate-level science), MMLU (multitask language understanding), FrontierMath (advanced mathematics), PlanBench (logical planning). | AI Index (2025) |
| Frontier model | The most capable AI model available at a given moment — the constantly moving leading edge of the field, typically from a small number of well-resourced labs (Anthropic, OpenAI, Google DeepMind, Meta). | AI Index (2025) |
| Reasoning benchmark | A benchmark specifically designed to test multi-step reasoning rather than fact retrieval. MMLU covers 57 academic subjects and is now largely saturated (90%+ scores). GPQA is expert-written and "Google-proof," requiring genuine reasoning rather than surface retrieval; performance improved 48.9 percentage points in one year (2023–2024). | AI Index (2025) |
| GSM8K | Grade School Math 8,000 — ~8,000 grade-school word problems testing multi-step arithmetic reasoning; now largely saturated. | Cobbe et al. (2021) |
| SVAMP | A benchmark testing robustness of math reasoning by introducing small linguistic variations to expose surface-pattern-matching rather than genuine understanding. | Patel et al. (2021) |
| ASDiv | A Simple Diverse math word-problem corpus testing generalization across varied problem types and linguistic phrasing. | Miao et al. (2020) |
| AI adoption rate | The proportion of organizations, workers, or people actively using AI tools, tracked over time. 78% of organizations reported using AI in 2024, up from 55% the year before — a 23-point jump. Adoption varies by country: only ~39% of people in the U.S. view AI as more beneficial than harmful, much lower than China or Indonesia. | AI Index (2025) |
| Compute scaling | Training models with progressively larger computational resources; performance improves predictably with more compute, data, and model size (subject to diminishing returns). | AI Index (2025) |

---

## Week 3 — Productivity Research Methods

| Term | Definition | Source |
|---|---|---|
| Randomized Controlled Trial (RCT) | An experimental design randomly assigning participants to treatment/control groups, enabling causal (not merely correlational) inference. | Noy & Zhang (2023) |
| Treatment effect | The causal impact of an intervention — the outcome difference between treatment and control groups attributable to the intervention itself. | Noy & Zhang (2023) |
| Skill compression | The phenomenon where AI access narrows the performance gap between lower- and higher-skilled workers — lower-skilled workers gain disproportionately more. | Noy & Zhang (2023) |
| Task completion time | Elapsed time from task start to submission — one of two primary productivity outcome measures in AI experiments. | Noy & Zhang (2023) |
| Output quality assessment | A systematic method (e.g., peer grading on a defined scale) for evaluating output quality; validity of productivity claims depends on what this metric can and cannot detect. | Noy & Zhang (2023) |

---

## Week 3 — Human-AI Collaboration & the Jagged Frontier

| Term | Definition | Source |
|---|---|---|
| Jagged technological frontier | The uneven, non-intuitive boundary of AI capability — tasks of similar apparent difficulty can fall on opposite sides, with AI helping on one and degrading performance on the other. | Dell'Acqua et al. (2023) |
| Inside-frontier task | A task within AI's reliable capability boundary — typically linguistic, well-represented in training data, and addressable via pattern completion. AI assistance reliably improves speed and quality. | Dell'Acqua et al. (2023) |
| Outside-frontier task | A task requiring contextual, integrative judgment the model cannot access — AI assistance reliably degrades performance relative to working without it. | Dell'Acqua et al. (2023) |
| Centaur collaboration | A human-AI style keeping work clearly divided — the human leads and owns judgment; AI executes bounded subtasks. Appropriate for outside-frontier work. | Dell'Acqua et al. (2023) |
| Cyborg collaboration | A human-AI style with deep integration throughout the workflow — human and AI co-shape both problem framing and solution. Appropriate for inside-frontier work. | Dell'Acqua et al. (2023) |
| Self-automator | A pattern where task definition and execution are both largely abdicated to AI with minimal human engagement — associated with the least skill development in either domain or AI use. | Dell'Acqua et al. (2023) |
| Over-reliance | Accepting AI outputs with insufficient scrutiny, via two mechanisms: automation bias (lowered critical threshold) and persuasion bombing (AI escalates rhetorical justification when challenged rather than disclosing limitations). | Dell'Acqua et al. (2023) |

---

## Week 4 — Bias, Fairness, and Epistemic Limits (Gender Shades)

| Term | Definition | Source |
|---|---|---|
| Intersectional bias | A disparity emerging specifically at the overlap of two or more demographic dimensions (e.g., gender and skin type), larger or structurally different from what either dimension alone would predict. Rooted in Kimberlé Crenshaw's 1989 legal scholarship on intersectionality. Darker-skinned females were ~21% of the benchmark but 61–72% of all classification errors. | Buolamwini & Gebru (2018) |
| Fitzpatrick skin type scale | A six-category dermatological scale (Type I, palest, through Type VI, deeply pigmented) originally developed to predict UV burn sensitivity — not a general race/ethnicity proxy. Darker categories were added later as extensions to a scale built around lighter skin, giving it less resolution at the darker end. | Buolamwini & Gebru (2018) |
| Representation bias | A skew in training data where some subgroups are systematically underrepresented, causing a model to learn those subgroups' features less reliably. Existing benchmarks examined (IJB-A, Adience) were 80–86% lighter-skinned. | Buolamwini & Gebru (2018) |
| Benchmark dataset bias | A skew specifically in the datasets used to test and report accuracy — distinct from training-data bias. If a benchmark underrepresents a subgroup, "high accuracy" claims were never actually tested on that subgroup. | Buolamwini & Gebru (2018) |
| Accuracy disparity | The gap in error rate between the best- and worst-performing subgroups on the same system and task. IBM showed the largest gap — 34.4 percentage points between lighter-skinned males (best, near 0% error) and darker-skinned females (worst, ~35% error). | Buolamwini & Gebru (2018) |

---

## Week 4 — Stochastic Parrots

| Term | Definition | Source |
|---|---|---|
| Stochastic parrot | A system that manipulates linguistic form — probabilistically recombining patterns of language observed at massive scale — without grounding in communicative intent, a model of the world, or a model of the listener. The claim is about the source of meaning, not performance: whatever meaning a reader perceives originates in their own interpretive act, not in the model's generation process. | Bender et al. (2021) |
| Bias encoding in training data | Internet-scraped training corpora are neither neutral nor comprehensive, because internet participation is demographically skewed, specific data-collection choices compound the skew, and even well-intentioned content filtering can suppress marginalized voices. "Bigger dataset" gets treated as synonymous with "more representative dataset," when scale can simply reproduce and amplify existing skew. | Bender et al. (2021) |
| Misdirected research efforts | The field's concentrated investment in beating benchmark leaderboards through ever-larger models carries a real opportunity cost, since benchmark performance can be achieved via statistical shortcuts rather than genuine task competence — crowding out alternative research directions. | Bender et al. (2021) |
| Coherence without comprehension | Text can feel coherent and meaningful to a human reader for reasons that have nothing to do with the generating system having understood anything. "Coherence is in the eye of the beholder" — the feeling of meaning arises from the reader's own linguistic competence, not evidence the model possessed communicative intent. | Bender et al. (2021) |

---

## Week 5 — NIST AI Risk Management Framework (AI RMF 1.0, 2023)

| Term | Definition | Source |
|---|---|---|
| AI RMF Core Functions (GOVERN, MAP, MEASURE, MANAGE) | The four organizing activities of the framework. GOVERN is cross-cutting, establishing organizational policy and accountability. MAP establishes context for a specific AI system before measurement. MEASURE runs testing/evaluation/verification/validation (TEVV) against trustworthiness properties. MANAGE allocates resources to identified risks — prioritizing, responding, monitoring, decommissioning. | NIST AI 100-1 (2023) |
| AI Trustworthiness Properties | Seven evaluative characteristics: valid and reliable (foundational), safe, secure and resilient, accountable and transparent, explainable and interpretable, privacy-enhanced, and fair with harmful bias managed. These trade off against each other; overall trustworthiness is only as strong as the weakest property. | NIST AI 100-1 (2023) |
| AI Actor | Any individual or organization playing an active role in the AI lifecycle — designers, developers, deployers, operators, end users, third-party vendors, TEVV specialists, domain experts, procurement staff, governance leadership, and affected individuals/communities. | NIST AI 100-1 (2023), adapted from OECD (2019) |
| Risk Management | Coordinated organizational activities to direct and control risk, where risk is the probability of an event combined with the magnitude of its consequences. Impacts can be positive, negative, or both. Treated as iterative and continuous across the full AI lifecycle. | NIST AI 100-1 (2023), adapted from ISO 31000:2018 |
| Principles-Based Governance | A governance approach specifying desired outcomes without prescribing specific technical methods or structures to achieve them. Advantage: flexible across rapidly changing technology and diverse sectors. Limitation: no fixed compliance bar, so organizations can claim alignment while differing enormously in actual rigor. | NIST AI 100-1 (2023) |

---

## Week 5 — UNESCO Recommendation on the Ethics of Artificial Intelligence (2021)

| Term | Definition | Source |
|---|---|---|
| Multi-stakeholder Governance | An approach requiring formal involvement of parties beyond government and industry — explicitly including civil society, marginalized communities, and young people — in shaping AI governance, not merely commenting on decisions made elsewhere. | UNESCO (2021) |
| Human Rights-Based AI Governance | A governance approach grounding AI oversight in binding international human rights law rather than organizational risk tolerance. A highly accurate AI system can still constitute a governance failure if it undermines human dignity or autonomy. AI systems can never hold legal personality or bear ultimate accountability. | UNESCO (2021) |
| Right to Privacy (UNESCO Framing) | Privacy treated as a precondition for exercising other rights — freedom of expression, freedom from discrimination, due process — rather than one technical property to be balanced against accuracy or utility. Data should be owned by the individuals it describes, with a right to access and delete it. | UNESCO (2021) |
| Meaningful Human Oversight | Human review of an AI-informed decision that carries genuine authority to override the outcome, occurs before the human's judgment is shaped by the AI's framing, and is backed by a real, resourced path to contest the outcome. Distinguished from formal oversight — a "human in the loop" step lacking actual power to change the result. | UNESCO (2021), extended for institutional application |
| Equity in AI Benefit Distribution | The concern that AI's benefits accrue disproportionately to wealthy nations and well-resourced institutions, while its costs — environmental impact, labor displacement, system failure exposure — fall on communities least equipped to benefit. | UNESCO (2021) |

---

## References

Bender, E. M., Gebru, T., McMillan-Major, A., & Shmitchell, S. (2021). On the dangers of stochastic parrots: Can language models be too big? 🦜 In *Proceedings of the 2021 ACM Conference on Fairness, Accountability, and Transparency* (pp. 610–623). Association for Computing Machinery. https://doi.org/10.1145/3442188.3445922

Bommasani, R., Hudson, D. A., Adeli, E., Altman, R., Arora, S., von Arx, S., Bernstein, M. S., Bohg, J., Bosselut, A., Brunskill, E., Brynjolfsson, E., Buch, S., Card, D., Castellon, R., Chatterji, N., Chen, A., Creel, K., Davis, J. Q., Demszky, D., ... Liang, P. (2021). *On the opportunities and risks of foundation models* (arXiv:2108.07258). arXiv. https://doi.org/10.48550/arXiv.2108.07258

Buolamwini, J., & Gebru, T. (2018). Gender shades: Intersectional accuracy disparities in commercial gender classification. In *Proceedings of the 1st Conference on Fairness, Accountability and Transparency* (Vol. 81, pp. 77–91). PMLR.

Cobbe, K., Kosaraju, V., Bavarian, M., Chen, M., Jun, H., Kaiser, L., Plappert, M., Tworek, J., Hilton, J., Nakano, R., Hesse, C., & Schulman, J. (2021). *Training verifiers to solve math word problems* (arXiv:2110.14168). arXiv. https://doi.org/10.48550/arXiv.2110.14168

Dell'Acqua, F., McFowland III, E., Mollick, E. R., Lifshitz-Assaf, H., Kellogg, K., Rajendran, S., Krayer, L., Candelon, F., & Lakhani, K. R. (2023). *Navigating the jagged technological frontier: Field experimental evidence of the effects of AI on knowledge worker productivity and quality* (Harvard Business School Working Paper No. 24-013). Harvard Business School. https://doi.org/10.2139/ssrn.4573321

Ji, Z., Lee, N., Frieske, R., Yu, T., Su, D., Xu, Y., Ishii, E., Bang, Y. J., Madotto, A., & Fung, P. (2023). Survey of hallucination in natural language generation. *ACM Computing Surveys, 55*(12), Article 248. https://doi.org/10.1145/3571730

Maslej, N., Fattorini, L., Perrault, R., Parli, V., Reuel, A., Brynjolfsson, E., Etchemendy, J., Ligett, K., Lyons, T., Manyika, J., Niebles, J. C., Shoham, Y., Wald, R., & Clark, J. (2025). *The AI Index 2025 annual report*. Stanford University, Human-Centered Artificial Intelligence Institute.

Miao, S., Liang, C., & Su, K. (2020). A diverse corpus for evaluating and developing English math word problem solvers. In *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics* (pp. 975–984). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.acl-main.92

National Institute of Standards and Technology. (2023). *Artificial intelligence risk management framework (AI RMF 1.0)* (NIST AI 100-1). U.S. Department of Commerce. https://doi.org/10.6028/NIST.AI.100-1

Noy, S., & Zhang, W. (2023). Experimental evidence on the productivity effects of generative artificial intelligence. *Science, 381*(6654), 187–192. https://doi.org/10.1126/science.adh2586 (See also NBER Working Paper No. 31161)

Patel, A., Bhattamishra, S., & Goyal, N. (2021). Are NLP models really able to solve simple math word problems? In *Proceedings of the 2021 Conference of the North American Chapter of the Association for Computational Linguistics* (pp. 2080–2094). Association for Computational Linguistics. https://doi.org/10.18653/v1/2021.naacl-main.168

Raji, I. D., & Buolamwini, J. (2019). Actionable auditing: Investigating the impact of publicly naming biased performance results of commercial AI products. In *Proceedings of the 2019 AAAI/ACM Conference on AI, Ethics, and Society* (pp. 429–435). Association for Computing Machinery. https://doi.org/10.1145/3306618.3314244

Resnik, D. B., & Hosseini, M. (2026). Disclosing artificial intelligence use in scientific research and publication: When should disclosure be mandatory, optional, or unnecessary? *Accountability in Research, 33*(2). https://doi.org/10.1080/08989621.2025.2481949

UNESCO. (2021). *Recommendation on the ethics of artificial intelligence* (SHS/BIO/PI/2021/1). United Nations Educational, Scientific and Cultural Organization. https://unesdoc.unesco.org/ark:/48223/pf0000381137

Wei, J., Wang, X., Schuurmans, D., Bosma, M., Ichter, B., Xia, F., Chi, E., Le, Q., & Zhou, D. (2022). Chain-of-thought prompting elicits reasoning in large language models. *Advances in Neural Information Processing Systems, 35*, 24824–24837.

---

*Compiled for the AI Campus Champions program, University of Arizona.*

