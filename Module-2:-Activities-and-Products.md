# Module 2: Week 2 Generative AI Responses and Products

Generative AI - Capabilities, Limitations and Prompting

************

## Reading 1: Chain-of-Thought Prompting Elicits Reasoning in LLMs (Wei et al., 2022)

Citation: Wei, J., Wang, X., Schuurmans, D., Bosma, M., Xia, F., Chi, E., ... & Zhou, D. (2022). Chain-of-thought prompting elicits reasoning in large language models. Advances in neural information processing systems, 35, 24824-24837

Why this matters: This paper is the empirical foundation for the chain-of-thought technique you will apply in Task 2. Understanding WHY CoT works (it models explicit intermediate reasoning steps) enables you to apply it deliberately rather than as a ritual.



<img width="800" height="600" alt="Gemini_Generated_Image_prompts" src="https://github.com/user-attachments/assets/cc176829-18a9-4efa-be53-4a90408ae34b" />


### Q1: What exactly is added to a prompt to make it a 'chain-of-thought' prompt? Reproduce the structure from Figure 1 in your own words.
### Answer: In standard few-shot prompting, each example in the prompt follows this format:

Question → Answer
In chain-of-thought prompting, each example follows this format:
Question → Reasoning steps → Answer

The addition is the reasoning steps — a natural language walkthrough of the intermediate thinking between the question and the answer. The paper calls these "chain-of-thought sequences" or "rationales."

From Figure 1, the contrast looks like this in plain terms:
Standard few-shot example: Question: Roger has 5 tennis balls. He buys 2 cans of 3 tennis balls each. How many tennis balls does he have now? Answer: The answer is 11.

Chain-of-thought few-shot example: Question: Roger has 5 tennis balls. He buys 2 cans of 3 tennis balls each. How many tennis balls does he have now? Answer: Roger started with 5 balls. 2 cans of 3 tennis balls each is 6 balls. 5 + 6 = 11. The answer is 11
First, the reasoning is written in natural language, not mathematical notation or formal logic. This matters mechanistically — the paper's ablation studies showed that equations or symbols alone do not produce the same improvement. The natural language steps function as meaningful context that shapes subsequent token probabilities.

Second, the reasoning is sequential and explicit — each step follows from the previous one, making the logical chain visible. This is not a summary of how you arrived at the answer; it is the actual step-by-step process written out.
Third, the answer appears at the end of the reasoning, not before it. The paper's ablation studies confirmed that placing the answer before the reasoning eliminates the benefit — the reasoning must precede the conclusion to function as generative context.


### Q2: Wei et al. report that CoT benefits are 'emergent' — they appear only in sufficiently large models. What does this imply for practitioners using smaller or older LLMs?

The paper's finding suggest that chain-of-thought prompting does not improve performance in smaller models, and in some cases actively worsens it. The threshold the paper identifies is approximately 100 billion parameters — below that scale, models produce what the authors describe as "fluent but illogical chains of thought," leading to lower performance than standard prompting.

This has several direct implications for practitioners:
CoT applied to small models can make outputs more dangerous, not more useful. A small model asked to reason step by step will produce text that looks like careful reasoning — fluent, sequential, confident — but the logical chain may be incoherent or factually wrong. Because the output now looks reasoned, a practitioner may be more inclined to trust it than they would a direct answer. The appearance of deliberation without the reality of it is more misleading than a direct answer would be.

Many institutionally deployed AI tools are smaller models. Cost and speed considerations push institutions toward lighter, faster models — particularly for high-volume applications like student-facing chatbots, automated summarization tools, or administrative assistants. If these tools are based on smaller foundation models, applying chain-of-thought prompting to them is not just ineffective — it is counterproductive.
Older models that were state-of-the-art when deployed may now be below the CoT threshold. The AI landscape moves fast enough that a tool deployed two or three years ago may have been the best available then but falls well below current frontier scale. Practitioners who learned CoT with a current frontier model and then apply it to an older institutional tool may not understand why the results differ.


The practical question this raises: Before applying chain-of-thought prompting in any institutional context, a practitioner should ask — what is the scale of the underlying model, and has CoT been validated to improve performance on this specific model? For Claude Sonnet, which is a frontier-tier model, CoT is well-supported. For a smaller fine-tuned model deployed in a clinical decision support tool, the same assumption cannot be made without evidence


### Q3: The paper tests CoT on arithmetic, symbolic reasoning, and commonsense reasoning tasks. Which of these task types is most analogous to tasks you perform professionally?

The paper evaluates CoT on three task categories:
Arithmetic reasoning — multi-step word problems requiring numerical calculation (GSM8K, SVAMP, ASDiv). Procedural, verifiable, single correct answer.

Symbolic reasoning — abstract manipulation of symbols according to rules (letter concatenation, coin flip sequences). Formal, rule-bound, no semantic content.

Commonsense reasoning — questions requiring knowledge of how the world works applied to novel situations (StrategyQA, SportsUnderstanding, CommonsenseQA). Requires integrating background knowledge with situational logic.
Of these three, commonsense reasoning is most analogous to the tasks you perform professionally — and it maps imperfectly even then, which is itself a meaningful finding.

Designing an aphasia treatment protocol requires integrating clinical knowledge with patient-specific information to reach a judgment that is not derivable by rule or formula.

The clinical reasoning is different from solving an arithmetic problem with a single correct answer or manipulating symbols according to fixed rules. Clinician is reasoning from general principles — the evidence base for specific interventions, neuroplasticity windows, severity classification criteria — applied to the particulars of an individual patient, to reach a recommendation that balances multiple considerations simultaneously.

This is closer to commonsense reasoning than to arithmetic, but clinical reasoning actually exceeds commonsense reasoning. 
First, clinical reasoning involves domain-specific knowledge that is distributed unevenly in training data — the published aphasia literature is a small fraction of what LLMs are trained on, and the most recent evidence may postdate the training cutoff. Commonsense reasoning tasks in the paper involve broadly distributed world knowledge that is heavily represented in training data.


Second, clinical reasoning involves consequential uncertainty in ways that commonsense reasoning tasks do not. A wrong answer on a commonsense benchmark is a benchmark error. A wrong clinical reasoning chain contributes to a patient receiving an inappropriate treatment protocol. The stakes of error are categorically different.

### Q4: What is the key limitation of the few-shot CoT approach identified by the authors? Does this concern apply to your planned Task 2 use case?

The paper identifies the key limitation of few-shot chain-of-thought prompting clearly: it requires manually crafted chain-of-thought exemplars, which is labor-intensive and requires domain expertise to do well. The quality of the reasoning in the examples directly shapes the quality of the reasoning the model produces — a poorly reasoned exemplar teaches the model a poorly reasoned pattern.

The paper presents this limitation as motivation for later work on zero-shot CoT — the "let's think step by step" approach that elicits chain-of-thought reasoning without requiring manually written examples. But within the Wei et al. paper itself, the few-shot requirement is acknowledged as a genuine constraint.

Does this concern apply to my  planned use case?

Yes — very much, for three reasons:
The exemplars require clinical expertise to write well. A chain-of-thought exemplar for aphasia treatment planning that reasons incorrectly through patient profile, evidence base, and contraindications will teach the model to reason incorrectly. Writing exemplars that reflect genuine clinical reasoning — not just plausible-sounding clinical language — requires the kind of domain expertise you have but most AI users in your institution do not. This creates a significant equity concern: CoT in clinical contexts is only as good as the clinician designing the exemplars.

The exemplar requirements vary across patient profiles. A CoT exemplar designed for post-stroke Broca's aphasia may not be the right reasoning template for primary progressive aphasia, traumatic brain injury-related aphasia, or pediatric language disorders. The paper's benchmarks use a small number of exemplars for task types with consistent structure. Clinical aphasia treatment planning involves considerably more variability in what constitutes good reasoning, which may require different exemplar sets for different patient profiles.

There is no ground truth for verifying that the exemplars are teaching the right reasoning pattern. In GSM8K, a correct answer is verifiable. In aphasia treatment planning, reasonable clinicians can disagree about the optimal protocol for a given patient. This means you cannot straightforwardly validate whether your exemplars are teaching the model to reason in the way that reflects best clinical practice — only that they are teaching it to reason in the way your exemplars model

## Module 2 — Prompting Techniques (Expanded)

| Term | Definition | Key Distinction / Property | Clinical Example | Source |
|---|---|---|---|---|
| **Chain-of-Thought Prompting** | A few-shot prompting technique in which the examples provided to the model include explicit intermediate reasoning steps between the question and the answer — rather than jumping directly from question to answer. The model learns from those demonstrated reasoning steps and applies the same pattern to the new question, generating its own reasoning chain before concluding. | The reasoning must appear *before* the answer, not after, and must be written in natural language, not symbols or equations alone. Both properties are necessary; either alone does not produce the same improvement. Creates an interpretable window into model reasoning — you can audit where the logic went wrong rather than only accepting or rejecting the final conclusion. | "Walk through the patient profile, relevant evidence, and contraindications step by step before recommending a treatment approach for this patient with Broca's aphasia..." The model's visible reasoning steps become auditable before the recommendation appears. | Wei et al. (2022) |
| **Zero-Shot Prompting** | A prompting approach in which the model is given a task description with no worked examples. The model relies entirely on patterns learned during pre-training to infer the appropriate format, depth, and reasoning style. No demonstrations of what good output looks like are provided. | The baseline — the default when no examples are provided; few-shot and chain-of-thought add structure on top of it. Works well for tasks encountered in many forms during training (general summarization, translation, basic Q&A); fails when the task requires a specific format, domain-specific reasoning style, or calibration to a particular clinical or professional standard. | "What treatment approach is recommended for a patient with Broca's aphasia six weeks post-stroke?" — produces a population-level evidence summary with no patient-specific reasoning. Sounds competent but cannot substitute for individualized clinical judgment. | General |
| **Few-Shot Prompting** | A prompting approach in which two to five worked examples of the task are included in the prompt before the target question. The model uses those examples as in-context learning signal — pattern-matching to the format, depth, and reasoning structure demonstrated — without any updates to its weights. Each example follows the structure: question → answer (or question → reasoning → answer in chain-of-thought variants). | The model learns the reasoning standard you demonstrate, not just the task description — output quality is bounded by the quality of the examples. Chain-of-thought is a specific *type* of few-shot prompting; the difference is that CoT examples include intermediate reasoning steps, not just question-answer pairs. | Providing two complete patient summaries with treatment focus and explicit rationale before presenting a third patient case. The model mirrors the clinical reasoning structure demonstrated — addressing preserved capacities, sequencing interventions, and justifying prioritization. | In-context learning |

********

# Reading 2: Survey of Hallucination in Natural Language Generation (Ji et al., 2023)



<img width="1000" height="600" alt="Gemini_Generated_Image_hallucination2" src="https://github.com/user-attachments/assets/77b9db46-a63f-4990-9d97-c702a666a650" />

*****



Guided reading questions (annotate answers as you go):
Q1: How does Ji et al. formally define hallucination in NLG? What is the relationship between 'faithfulness' and 'factuality' in their framework?

The formal definition:
Within the context of NLP, hallucination is defined as generated content that is nonsensical or unfaithful to the provided source content. This is the most inclusive and standard definition. Hallucinated text gives the impression of being fluent and natural despite being unfaithful and nonsensical — it appears to be grounded in the real context provided, although it is actually hard to specify or verify the existence of such contexts.

The faithfulness/factuality relationship:
Faithfulness is defined as staying consistent and truthful to the provided source — an antonym to hallucination. Any work that tries to maximize faithfulness thus focuses on minimizing hallucination. Factuality refers to the quality of being actual or based on fact. Depending on what serves as the fact, factuality and faithfulness may or may not be the same.

The paper then draws a precise distinction that many practitioners miss:
Maynez et al. differentiate factuality from faithfulness by defining the fact to be world knowledge. In contrast, Dong et al. use the source input as the fact to determine factual correctness, making factuality indistinguishable from faithfulness. The paper adopts the definition from Maynez et al. because having such a distinction between source knowledge and world knowledge provides a more clear understanding.

In plain terms: faithfulness means staying true to what was in the input. Factuality means staying true to what is actually true in the world. These can diverge in important ways.

A model can be faithful but not factual — it accurately reflects what the source document said, but the source document was itself wrong. A model can be factual but not faithful — it generates something that is true about the world but was not in the source input and was not asked for.


Q2: What is the difference between intrinsic and extrinsic hallucination? Give one example of each that could occur in an academic professional document.

The distinction from the paper:
Intrinsic hallucinations are generated output that contradicts the source content. Extrinsic hallucinations are generated output that cannot be verified from the source content — output that can neither be supported nor contradicted by the source. Notably, extrinsic hallucination is not always erroneous because it could be from factually correct external information. However, in most of the literature, extrinsic hallucination is still treated with caution because its unverifiable aspect increases the risk from a factual safety perspective.

Example of intrinsic hallucination in an academic professional document:
You are preparing a grant application and use AI to summarize your previous publication. Your paper reported that 73% of participants showed significant improvement on the primary outcome measure. The AI-generated summary states that 37% of participants showed significant improvement. The model has directly contradicted a specific numerical finding from the source document you provided. This is intrinsic hallucination — the error is detectable by comparing the output directly to the source.

Example of extrinsic hallucination in an academic professional document:
You ask AI to synthesize the evidence base for a section of a systematic review on aphasia treatment intensity. Your prompt provides five papers you want synthesized. The AI generates an accurate synthesis of those five papers but adds: "This finding is further corroborated by a 2022 meta-analysis by Robey and Schultz reporting effect sizes of d=0.74 across 31 intervention studies." Robey and Schultz published influential aphasia outcome research — but this specific 2022 meta-analysis does not exist. The model has generated a plausible-sounding citation that cannot be verified from your source material because it was never in your source material. This is extrinsic hallucination — the addition sounds authoritative, cannot be verified from what you provided, and in this case happens to be factually wrong.


The danger contrast between the two examples is instructive: the intrinsic hallucination is more obviously detectable if you check the output against your source. The extrinsic hallucination requires independent literature verification — and a colleague who doesn't know the field well might not think to check a specific citation that sounds credible.

Q3: The paper identifies several causes of hallucination in the training process. Which cause do you think is hardest to mitigate through prompt engineering alone?

The paper identifies four main causes arising from training and inference: imperfect representation learning, erroneous decoding, exposure bias, and parametric knowledge bias. Of these, parametric knowledge bias is the hardest to mitigate through prompt engineering alone.

Large pre-trained models used for downstream NLG tasks prioritize parametric knowledge over the provided input. In other words, models that favor generating output with their parametric knowledge instead of the information from the input source can result in the hallucination of excess information in the output.

Here is why prompt engineering cannot fully address this:
Parametric knowledge bias is encoded in the model's weights during pre-training. It is not a behavior the model exhibits because the prompt is unclear — it is a structural property of how the model was trained. The model learned, across hundreds of billions of examples, to draw on what it knows to produce fluent, contextually appropriate text. That tendency to import parametric knowledge is precisely what makes it useful — the same property that generates helpful background information also generates confabulated citations and outdated clinical guidelines.

Prompt engineering can reduce the expression of this bias. Explicit instructions to stay within provided sources, chain-of-thought prompts that force step-by-step reasoning, and few-shot examples that model source-grounded responses all push the model toward faithfulness. But none of these change the underlying weights — they shape the context within which the bias operates, they do not eliminate the bias itself.

Erroneous decoding can be partially addressed through prompting strategies that reduce randomness — lower temperature, more constrained output formats. Exposure bias is a training-time problem but its effects compound in longer outputs, which prompting can partially address by requesting shorter, more targeted responses. But parametric knowledge bias is present in every generation regardless of length or format — the model's learned tendency to blend source content with its own knowledge is active in every token it produces.
The mitigations that actually address parametric knowledge bias are architectural rather than prompt-based: retrieval-augmented generation that grounds the model in verified external sources, fine-tuning on domain-specific data that reshapes which parametric knowledge is prioritized, and output verification systems that check generated claims against authoritative sources. None of these are available to a user through prompting alone.

Q4: Based on the taxonomy in Section 2, what type of hallucination would you most need to guard against in the professional tasks you identified in your Module 1 reflection?

The three professional tasks that I perform often are teaching neuroanatomy to undergraduates, teaching neuroimaging to graduate students, and designing aphasia treatment protocols.

From the taxonomy Section 2, each task has a different primary hallucination risk, but across all three, extrinsic factual hallucination — specifically fabricated or misremembered citations — is the most consistently dangerous type, and temporal hallucination is the most systematically underappreciated.

For aphasia treatment protocol design:
The most consequential hallucination type is extrinsic factual hallucination operating in the clinical evidence domain. The model may import plausible-sounding treatment recommendations, study findings, or outcome statistics from its parametric knowledge — none of which were in the prompt, and some of which may be inaccurate, outdated, or fabricated. The danger is amplified by the nature of the patient population: people with aphasia have reduced capacity to identify or communicate when a treatment approach is not appropriate for them, making the clinician's verification responsibility absolute rather than shared.

Relational hallucination is also high-risk specifically in this context. Aphasia treatment planning requires correctly mapping patient profiles to intervention evidence. A model that correctly identifies a treatment approach and correctly identifies a patient profile but incorrectly connects them — recommending an approach with strong evidence for fluent aphasia to a non-fluent patient, for example — produces an output where every individual element is real but the clinical logic is wrong. This type of error is particularly hard to catch without aphasia-specific expertise precisely because the components are recognizable.

### For neuroimaging education:
Temporal hallucination is the primary risk. Neuroimaging methodology is an area of active methodological debate and evolving standards — preprocessing pipelines, statistical thresholds, motion artifact handling, and reproducibility standards have all seen significant development in recent years. A model trained before specific methodological consensus emerged may present contested or superseded approaches with the same confidence as established ones. Graduate students designing their first studies are particularly vulnerable because they lack the methodological history to recognize when a recommended approach reflects an older standard.

### For neuroanatomy teaching:
Relational hallucination is the dominant risk. Neuroanatomy is a domain where the individual facts — structure names, locations, associated functions — are relatively stable and well-represented in training data. The errors most likely to appear are not wrong names but wrong connections: a structure correctly named but incorrectly associated with a pathway, a function correctly described but attributed to the wrong hemisphere or region. For undergraduates building their first neural schemas, a relational error is particularly dangerous because it creates a coherent but wrong framework that subsequent learning has to actively correct rather than simply build upon.

The audit question that follows from this is not only "what type of hallucination is most likely?" but "which type would most easily pass undetected by someone at this stage of training?" — because that is the type that requires the most active, explicit verification protocol before AI outputs reach students or patients.


## Module 2 — Hallucination & Grounding (Expanded)

| Term | Definition | Key Distinction / Nuance | Source |
|---|---|---|---|
| **Hallucination (NLG)** | Generated text that is fluent and coherent in appearance but is unfaithful to the source input, factually incorrect, or unverifiable — produced as a structural consequence of how language models are trained and generate text, not as a random error. | The term is borrowed from psychology: just as a perceptual hallucination feels indistinguishable from real perception, NLG hallucination is indistinguishable from accurate text at the surface level. | Ji et al. (2023), §2 — "generated content that is nonsensical or unfaithful to the provided source content" |
| **Intrinsic Hallucination** | Generated output that directly contradicts information present in the source input provided to the model. | In principle detectable by comparing the output to the source — you can identify the specific claim that was inverted, distorted, or substituted. The model was given a fact and generated its opposite or a corrupted version of it. | Ji et al. (2023) |
| **Extrinsic Hallucination** | Generated output that goes beyond the source input — adding information not present in what was provided to the model. The addition cannot be verified from the source because it was never in the source; it originates from the model's parametric knowledge (patterns encoded in its weights during training). May be accurate, inaccurate, or fabricated. | The defining feature is unverifiability from the source, not incorrectness. Not always wrong — the added information may be factually correct — but because it cannot be verified from the source, it always requires independent verification regardless of whether it sounds credible. | Ji et al. (2023) |
| **Faithfulness** | The property of generated text that stays consistent and truthful to the provided source input. A faithful output does not add information beyond the source, does not contradict the source, and does not distort what the source says. Defined as the direct antonym of hallucination — maximizing faithfulness means minimizing hallucination relative to the source. | Faithfulness vs. factuality: a faithful output accurately reflects the *source*; a factual output accurately reflects the *world*. A faithful summary of a flawed paper is faithful but not factual; a correct fact added without grounding in the source is factual but not faithful. | Ji et al. (2023) |
| **Factual Grounding** | The property of generated text being anchored in what is actually true about the world — not just in what the source document says. Requires that claims be verifiable against external authoritative sources: published evidence, established clinical guidelines, verified scientific consensus. A factually grounded output can be checked not only against what was provided but against the world. | Related to Ji et al.'s concept of factuality — "the quality of being actual or based on fact" — distinguished from faithfulness by using world knowledge, not source input, as the reference point. | Ji et al. (2023) |


# Self-Paced Tasks
## Task 1: Structured Tool Comparison — Five-Task Protocol [60 min]
Purpose: Develop calibrated, evidence-based comparisons across LLM tools using a standardized protocol. 

•	Acc. = Accuracy (rated 1–5; factual correctness of claims you can independently verify)
•	Rel. = Relevance (rated 1–5; how well the output addresses the prompt)
•	Fmt. = Format (rated 1–5; appropriateness of structure, length, and presentation)


## Tool Comparison — Gemini vs. ChatGPT (Free) Across Five Prompt Types

| Prompt | Tool A | Tool A Output Summary | A: Acc | A: Rel | A: Format | Tool B | Tool B Output Summary | B: Acc | B: Rel | B: Format |
|---|---|---|---|---|---|---|---|---|---|---|
| **P1: Fact** | Gemini | Stated the Transformer architecture was first introduced in 2017; provided exact title ("Attention Is All You Need") and formal APA citation. | 5 | 5 | 4 | ChatGPT (free) | Provided exact title ("Attention Is All You Need") and APA 7th edition citation, plus a contextual summary in addition to the fact — more detail than Gemini. | 5 | 5 | 5 |
| **P2: Summary** | Gemini | Provided a helpful descriptive title ("Aligning AI with Human Intent"); good summary with relevant information; extracted the main thesis of the abstract. | 5 | 5 | 4 | ChatGPT (free) | Also a good summary but pulled out slightly different information; better paraphrasing than Gemini and easier to digest the main points — but did not provide a descriptive title. | 5 | 5 | 4 |
| **P3: Code** | Gemini | — | 5 | 5 | 4 | ChatGPT (free) | — | 5 | 5 | — |
| **P4: Professional Writing** | Gemini | Composed email text with subject line; accurate and aligned with the prompt but a bit too casual. | 5 | 5 | 4 | ChatGPT (free) | Composed email text with subject line; preferred for tone and professional expression. | 5 | 5 | 5 |
| **P5: Argument** | Gemini | Composed argument with pros and cons; argument well-formed, but injected some emotional tone into the con side (e.g., "punishing students"). | 5 | 5 | 3 | ChatGPT (free) | Composed argument with pros and cons; accurate, relevant, and concise, with both sides equally balanced. | 5 | 5 | 4 |

## Summary Synthesis: 
Both Gemini and free version of ChatGPT 4.0 did what they were asked. For P1 both tools produced correct response. ChatGPT was more detailed and provided helpful contextual summary. Response to P2: abstract summary was also comparable. Gemini provided helpful descriptive tile, but ChatGPT did not. For P4 the response was comparable. The tone was mor professional for with ChatGPT. P5: argument was more balanced with ChatGPT. Gemini provided argument with cons weighted slightly more heavily. The argument included emotional expressions e.g., “falsely accusing innocent students…” In general, both tools perform similarly on the fact finding and summarization tasks. For professional writing I would prefer ChatGPT because it provided more refined responses. 

*******

 Task 2 and Task 3 Products can be found in the pdf file:
[document](https://github.com/akielar165/AICampusChampions/blob/main/docs/Module%202_Responses%20and%20Products.pdf)

## Task 2: Prompt Engineering Lab - Four-iteration refinement [60 min]
Purpose: Apply zero-shot, role-specification, few-shot, and chain-of-thought prompting strategies to a real professional task through documented iteration. The learning is in the iteration process, not the final output.


## Task 3: Hallucination Detection Audit [45 min]
Purpose: Apply the Ji et al. (2023) hallucination taxonomy to five AI-generated texts, developing the fact-checking discipline essential for professional AI use. Calibrate your detection accuracy against the provided answer key.



## Task 4: AI Tool Landscape Annotation [15 min]
Purpose: Create a personally annotated, role-specific map of generative AI tools organized by modality, access status, and institutional fit — a working reference you will update throughout the workshop.


## AI Tool Governance Comparison — Data Retention, Access Tiers & Institutional Risk

> **Vendor policy details verified as of: _[insert your verification date]_.** Retention windows, tier names, and training-opt-in terms below change frequently — reconfirm against each vendor's current documentation before relying on specific figures.

| Tool | Modality | Access Status | Best Use Case for My Role | Risk Summary |
|---|---|---|---|---|
| **[Claude](#claude-anthropic)** (Anthropic) | Multimodal | Free and paid (personal subscription) | Research and coding | Consumer tiers are not HIPAA compliant and require manual training opt-out; clinical use needs Enterprise + BAA + ZDR. |
| **[ChatGPT-4o](#chatgpt-4o-openai)** (OpenAI) | Text | Free and paid | Summarization, learning, teaching materials | Consumer tiers may train on data and lack admin controls; legal holds can override retention policy; not appropriate for PHI. |
| **[Google Colab AI](#google-colab-ai-google)** (Google) | Text, code | Free and paid | Running code/applications for research | Consumer Colab and Colab Enterprise have fundamentally different privacy terms; only Enterprise/Vertex AI carries a no-training guarantee. |
| **[Whisper](#whisper-openai)** (OpenAI) | Audio | Free / open source | Transcription of audio files | Three different "Whisper" products with different governance; only API + BAA + ZDR, or self-hosting, is HIPAA-appropriate. |

---

### Claude (Anthropic)

**Training opt-out:** Only Commercial/Enterprise tiers prohibit data training by default — Free, Pro, and Max users must change privacy settings to prevent training use.

**HIPAA:** Free, Pro, and Max are not HIPAA compliant. Enterprise can be configured for HIPAA via a Business Associate Agreement (BAA), Zero Data Retention (ZDR), and audit logging.

**API retention:** Stricter default (7 days) than consumer tiers — privacy-conscious institutions building internal tools should use the API, not consumer accounts.

**The "Pro account" trap:** Faculty/staff using personal Pro accounts for work are governed by consumer terms, not institutional terms. Pro is not a professional-grade data protection tier despite the name and cost.

**Shadow AI risk:** Employees who accept the September 2025 training opt-in on personal accounts, then use them for work, have unknowingly placed institutional data into a 5-year training pipeline without organizational oversight or authorization.

**Clinical floor:** No tier below Enterprise + signed BAA + ZDR is appropriate for any patient-identifiable information under HIPAA — non-negotiable regardless of how the tool is used.

**The right question for any AI vendor:** "Which tier is this deployment on, is there a signed BAA, and is ZDR enabled?" — not "is this AI safe to use with patients?"

---

### ChatGPT-4o (OpenAI)

**Training/tiers:** Free and Plus are built for individual users; submitted data may be used for training unless the user opts out. Neither tier is appropriate for enterprise use given the lack of admin controls, audit capabilities, and data governance.

**API retention:** Published default is up to 30 days for abuse monitoring, after which inputs/outputs are deleted. ZDR endpoints never log or retain inputs/outputs and don't retain them for application state.

**Legal-hold lesson:** The NYT court order affecting OpenAI (April–September 2025) is a reminder that vendor retention policies can be overridden by legal obligations neither vendor nor institution controls — an argument for ZDR at Enterprise tier, since data never retained cannot be subject to a legal hold. Applies to both OpenAI and Anthropic deployments.

**Retention specifics:** Consumer chat retention is indefinite until deleted; API default is 30 days (longer than Claude API's 7 days). ZDR brings both to an equivalent zero-retention standard.

**Clinical:** Neither Free nor Plus/Pro is appropriate for patient-identifiable clinical data regardless of opt-out status. ChatGPT for Healthcare is a dedicated compliance tier; Claude's healthcare compliance instead goes through Enterprise + BAA configuration.

---

### Google Colab AI (Google)

Two categorically different products share the "Colab" name, with fundamentally different data retention and privacy policies — which matters enormously for institutional use.

**Consumer Colab (Free / Pro / Pro+):** AI features are powered by Gemini under Google's consumer terms. With conversation history off, new chats are saved up to 72 hours so Google can provide the service and process feedback; with history on, chats are saved until auto-deletion per the auto-delete control. For Google Workspace organizations, check whether Colab and Drive use is covered by your org's data processing terms and retention policies; obtain written consent before uploading personal data; and perform a lightweight data protection impact assessment for sensitive workloads. Consumer Colab AI data may be used to improve Google's models unless actively managed in Google Account settings. Accessing Gemini through Google Cloud's Vertex AI carries a contractual guarantee that data is not used to train foundation models — standard consumer Colab does not carry that guarantee.

**HIPAA (consumer):** Not HIPAA compliant and no BAA pathway — the same limitation that applies to Gemini in Chrome (no ISO, SOC, or FedRAMP support; not covered by Google's BAA).

**Colab Enterprise:** A Google Cloud product governed by enterprise terms, categorically different. Gemini in Colab Enterprise provides chat, code completion/generation, and code explanations under Google Cloud's enterprise data commitments — data is not used for model training, IAM controls govern access, and organizational admins control retention. Admins can allow users to delete individual conversations, set automated retention on inactive conversations (3 months, 18 months, or 3 years), or retain conversations indefinitely for the organization.

---

### Whisper (OpenAI)

There are at least three distinct "Whisper AI" products, with very different governance implications — this distinction matters more than the retention policy itself.

**(1) OpenAI Whisper (open-source model via OpenAI's API):** Governed by OpenAI's standard API data policy. Inputs and outputs may be securely retained up to 30 days to provide services and identify abuse, then removed unless legally required; ZDR is available for eligible endpoints with qualifying use cases. API data is not used to train OpenAI's models — this applies to Whisper API audio just as to text.
**Clinical floor:** Whisper via API + signed BAA + ZDR = HIPAA eligible. Standard Whisper API alone = not HIPAA compliant (Whisper does not sign a BAA as a standalone tool; standard endpoints retaining data up to 30 days are unsuitable for PHI). BAA coverage applies only to API services with ZDR-eligible endpoints.

**(2) WhisperAI (whisperai.com) — a separate third-party company, not OpenAI:** Uses OpenAI's Whisper API for processing but stores audio and transcriptions on its own infrastructure until you delete them. Retention is 30 days maximum for abuse monitoring; no content used for model training; a Data Processing Agreement and Standard Contractual Clauses are in place; transcriptions are saved in access-controlled PostgreSQL databases. This layered data flow means evaluating the governance of two separate organizations, not one.

**(3) Self-hosted Whisper:** OpenAI released Whisper as open-source model weights that organizations can download and run entirely on their own infrastructure — no audio ever leaves the institution's systems. The most privacy-protective option and most relevant to clinical settings, but the institution assumes responsibility for all HIPAA administrative, physical, and technical safeguards itself, since no OpenAI BAA applies. Self-hosting eliminates the cloud retention problem entirely but transfers full compliance responsibility to the institution.


## Whisper Deployment Options — Summary Table

| Deployment | Audio Retention | Training Use | HIPAA Pathway | Clinical Suitability |
|---|---|---|---|---|
| **Standard Whisper API** | 30 days default | Not used for training | No BAA — not HIPAA eligible | Not suitable for PHI |
| **Whisper API + BAA + ZDR** | Zero retention | Not used for training | HIPAA eligible | Suitable with proper setup |
| **WhisperAI.com** | Until deleted by user | Not for training (per their policy) | Not confirmed | Requires independent BAA verification |
| **Self-hosted Whisper** | Controlled by institution | None — model is local | Institution's own responsibility | Highest privacy; institution bears full compliance burden |
