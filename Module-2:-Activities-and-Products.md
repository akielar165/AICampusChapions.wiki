# Module 2: Week 2 Generative AI Responses and Products

Generative AI - Capabilities, Limitations and Prompting

************

## Reading 1: Chain-of-Thought Prompting Elicits Reasoning in LLMs (Wei et al., 2022)

Citation: Wei, J., Wang, X., Schuurmans, D., Bosma, M., Xia, F., Chi, E., ... & Zhou, D. (2022). Chain-of-thought prompting elicits reasoning in large language models. Advances in neural information processing systems, 35, 24824-24837

Why this matters: This paper is the empirical foundation for the chain-of-thought technique you will apply in Task 2. Understanding WHY CoT works (it models explicit intermediate reasoning steps) enables you to apply it deliberately rather than as a ritual.



<img width="1408" height="768" alt="Gemini_Generated_Image_prompts" src="https://github.com/user-attachments/assets/cc176829-18a9-4efa-be53-4a90408ae34b" />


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


## Link to Module 2 Activities and Products [here](https://github.com/akielar165/AICampusChapions/blob/main/docs/Module%202_Responses%20and%20Products.pdf)


## Prompting Strategies Summary Graphic:

<img width="800" height="400" alt="Gemini_Generated_Image_prompts" src="https://github.com/user-attachments/assets/cec965e3-73fb-4887-a590-fa329214c4e0" />



## Generative AI and Hallucinations Summary Graphics
<img width="800" height="400" alt="Gemini_Generated_Image_hallucinations1" src="https://github.com/user-attachments/assets/fd897a54-8ae6-48a5-85d2-764157a465e5" />


<img width="800" height="400" alt="Gemini_Generated_Image_hallucination2" src="https://github.com/user-attachments/assets/4d34d017-79ea-463a-bccb-fdcaf923be3a" />
