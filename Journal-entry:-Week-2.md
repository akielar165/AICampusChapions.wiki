Journal Entry Week 2. Module 2 Reflection, Aneta Kielar, June 25, 2026
Module 2: Week 2 Generative AI Responses and Products
Generative AI - Capabilities, Limitations and Prompting

Reading 1: Chain-of-Thought Prompting Elicits Reasoning in LLMs (Wei et al., 2022)

Q1: What exactly is added to a prompt to make it a 'chain-of-thought' prompt? Reproduce the structure from Figure 1 in your own words.

Answer: In standard few-shot prompting, each example in the prompt follows this format:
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

Q2: Wei et al. report that CoT benefits are 'emergent' — they appear only in sufficiently large models. What does this imply for practitioners using smaller or older LLMs?

The paper's finding suggest that chain-of-thought prompting does not improve performance in smaller models, and in some cases actively worsens it. The threshold the paper identifies is approximately 100 billion parameters — below that scale, models produce what the authors describe as "fluent but illogical chains of thought," leading to lower performance than standard prompting.

This has several direct implications for practitioners:
CoT applied to small models can make outputs more dangerous, not more useful. A small model asked to reason step by step will produce text that looks like careful reasoning — fluent, sequential, confident — but the logical chain may be incoherent or factually wrong. Because the output now looks reasoned, a practitioner may be more inclined to trust it than they would a direct answer. The appearance of deliberation without the reality of it is more misleading than a direct answer would be.

Many institutionally deployed AI tools are smaller models. Cost and speed considerations push institutions toward lighter, faster models — particularly for high-volume applications like student-facing chatbots, automated summarization tools, or administrative assistants. If these tools are based on smaller foundation models, applying chain-of-thought prompting to them is not just ineffective — it is counterproductive.
Older models that were state-of-the-art when deployed may now be below the CoT threshold. The AI landscape moves fast enough that a tool deployed two or three years ago may have been the best available then but falls well below current frontier scale. Practitioners who learned CoT with a current frontier model and then apply it to an older institutional tool may not understand why the results differ.

The practical question this raises: Before applying chain-of-thought prompting in any institutional context, a practitioner should ask — what is the scale of the underlying model, and has CoT been validated to improve performance on this specific model? For Claude Sonnet, which is a frontier-tier model, CoT is well-supported. For a smaller fine-tuned model deployed in a clinical decision support tool, the same assumption cannot be made without evidence


Q3: The paper tests CoT on arithmetic, symbolic reasoning, and commonsense reasoning tasks. Which of these task types is most analogous to tasks you perform professionally?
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
