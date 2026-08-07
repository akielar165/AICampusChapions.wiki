Journal Entry Week 1
'Module 1 Reflection | [Aneta Kielar] | [June 22, 2026]'


<img width="1000" height="800" alt="Week1_AI_Paradigm_Shift_in_Medicine" src="https://github.com/user-attachments/assets/bd1cd9f1-1c81-4462-8e40-bbb2dc5f0f3b" />



*******
## Module 1 — Foundation Model Comparison

| | Claude | ChatGPT | Gemini |
|---|---|---|---|
| **Developer** | Anthropic | OpenAI | Google DeepMind |
| **Foundation** | Independent | Independent | Independent |
| **Architecture** | Transformer-based | Transformer-based | Transformer-based |
| **Training approach** | Constitutional AI | RLHF + proprietary | RLHF + proprietary |
| **Underlying biases / failure modes** | Distinct | Distinct | Distinct |
	
_They share a family resemblance — but they are not the same system, and they don't share the same failure modes. That distinction matters when institutions are making decisions about which tools to adopt and for what purposes._

*********



PROMPT A:
What assumption about AI did this module confirm, challenge, or complicate? Describe the assumption and what changed. (Sentence starter: 'Before this module, I assumed AI... After reading/exploring, I now understand...')

Response: Assumption 1: Confirmed — AI is Moving Faster Than Institutions Can Manage:

_Going into this module, I had a sense that AI was advancing rapidly. What the module confirmed, and sharpened into something more precise, is that the speed is not uniform across domains, and the governance gap is a documented, measurable phenomenon rather than just a general worry. The AI Index finding that reported AI-related incidents rose to 233 in 2024, a record high and a 56.4% increase over 2023, while organizations acknowledge responsible AI risks but mitigation efforts lag. It is not that people aren't aware of the risk,  78% of organizations are using AI. It is that awareness and action are decoupled._

Assumption 2: Challenged — That AI Tools Are Roughly Interchangeable:

_This module directly challenged that assumption at several levels. The distinction between foundation models and fine-tuned derivatives showed that what looks like product diversity often masks deep architectural similarity — while also showing that genuinely independent foundation models (Claude, GPT, Gemini, Llama) have meaningfully different training approaches, failure modes, and behavioral dispositions._
_The complication underneath the challenge is that the tools are similar enough that the interchangeability assumption is not entirely wrong , they share architectural roots, transformer-based designs, and overlapping training data. But they are different enough that treating them as identical when making institutional decisions is genuinely risky._

Assumption 3: Complicated — That AI "Learns" and "Understands":

_Models can learn but it depends on the type of learning. In-context learning is real — within a session, the model genuinely adjusts its behavior based on what has been exchanged. But this is categorically different from the model updating its weights, which is what actual learning in the machine learning sense means. The model that answers question in the text prompt tomorrow has not been changed by conversation today. Memory systems that give the appearance of continuity are external retrieval mechanisms, not genuine retention._

PROMPT B:
What one aspect of how LLMs work technically surprised you most — and why does it matter for your professional context? (Sentence starter: 'I was surprised to learn that LLMs... This matters for my work because...')

_Response: In this module, there were many new concepts and ideas. What was surprising is that many generative models are based on just few foundational models that are trained on a large amount of data. In addition, these foundational models are owned by just a few companies: e.g., Atrophic, Google, ChatGPT. The training weights are not publicly available. It was also interesting to learn that Claude itself is a foundational model, and each variation of Claude (e.g. Opus, Haiku) are a separately trained foundational models with different levels of exposure to the training data._
_It was also surprising to learn that generative models are not very good at arithmetic._

PROMPT C:
Name one specific recurring task in your role that you now think could be affected by current AI. Be concrete: name the task, identify the AI mechanism, and describe one realistic impact scenario — positive or cautionary. (Sentence starter: 'One task I perform regularly is [specific task]. Based on what I learned, [specific AI mechanism] could [specific impact]...')

Response: 
_One task I perform regularly is designing individualized treatment protocols for patients with aphasia. Based on what I learned, fine-tuned clinical language models could support evidence synthesis across a rapidly expanding literature — but the homogenization of foundation model outputs risks producing population-level recommendations that obscure the patient-specific factors that responsible clinical reasoning depends on._