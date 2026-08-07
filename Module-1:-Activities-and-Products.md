# Module 1: AI Foundations — What Is AI and Why Does It Matter Now?
Aneta Kielar Summer 2026

## Summer 2026: Module 1 Activities

<img width="800" height="600" alt="Week1_AI_Foundations_Student_Revision_Guide" src="https://github.com/user-attachments/assets/ccbc2192-e462-44d5-bb84-3f500deabfc3" />


## **Notes from Reading 1** : Bommasani et al. ##

_Citation: Bommasani, R., Hudson, D. A., Adeli, E., Altman, R., Arora, S., von Arx, S., ... & Liang, P. (2021). On the opportunities and risks of foundation models. arXiv preprint arXiv:2108.07258._

What is this paper?
This report from Stanford's Center for Research on Foundation Models (CRFM) investigates an emerging paradigm for building AI systems based on a general class of models — "foundation models" — that are trained on broad data (generally using self-supervision at scale) and can be adapted to a wide range of downstream tasks. Current examples at the time of writing included BERT, GPT-3, and CLIP.
It was written collaboratively by over 100 researchers across disciplines — computer scientists, ethicists, legal scholars, economists — and covers 26 distinct topics across 4 major sections.

1. The Core Concept: What Are Foundation Models?
The paper introduces a new term to describe a paradigm shift:
The significance of foundation models can be summarized by two words: emergence and homogenization. Emergence means that the behavior of a system is implicitly induced rather than explicitly constructed — it is both the source of scientific excitement and anxiety about unanticipated consequences. Homogenization indicates the consolidation of methodologies for building machine learning systems across a wide range of applications; it provides strong leverage towards many tasks but also creates single points of failure.
In plain terms: these models learn abilities no one explicitly programmed (emergence), and increasingly every AI system is built on top of a small number of shared foundation models (homogenization). That combination is both powerful and dangerous.

The word "foundation" specifies the role these models play: a foundation model is itself incomplete but serves as the common basis from which many task-specific models are built via adaptation. The word "foundation" also connotes the significance of architectural stability, safety, and security: poorly-constructed foundations are a recipe for disaster.


2. Why Homogenization Creates Risk
Foundation models have led to an unprecedented level of homogenization: almost all state-of-the-art NLP models are now adapted from one of a few foundation models. While this homogenization produces extremely high leverage (any improvements in the foundation models can lead to immediate benefits across all of NLP), it is also a liability — all AI systems might inherit the same problematic biases of a few foundation models.
This is a key insight for higher education: when universities adopt AI tools built on the same underlying models, they may be inheriting the same blind spots and failure modes at scale.
 
3. The Ecosystem View — Not Just the Model
One of the paper's most important contributions is insisting that we think beyond the model itself:
The foundation model is only one component of an AI system. The ecosystem includes: (1) Data creation — all data is created by people and most is at least implicitly about people; (2) Data curation — there is no single natural distribution of data; (3) Training — the celebrated centerpiece in AI research, though only one of many stages; (4) Adaptation — creating a system with potentially many modules, custom rules, and combinations with other signals; and (5) Deployment — where the direct social impact occurs.


4. Applications Relevant to Higher Education
The paper dedicates a full section to education:
Education is a complex and subtle domain; effective teaching involves reasoning about student cognition and should reflect the learning goals of students. Foundation models present promise that has yet to be realized in AI for education. The sample efficient adaptation of foundation models suggests greater ability for adaptive and personalized learning. In this event, renewed consideration is required of hallmarks of applying technology to education — student privacy — along with certain concerns becoming more critical, such as inequity in access to technology and technology-aided plagiarism.


5. Societal Risks — The Paper's Most Sobering Contributions
The paper covers six major risk domains. 

Inequity and Fairness:
Foundation models may extend existing trends of machine learning contributing to societal inequity, furthering the unjust treatment of people who have been historically discriminated against. The sources of bias include training data, lack of diversity among foundation model developers, and the broader sociotechnical context.

Misuse:
Advances in foundation models will result in higher-quality machine-generated content that will be easier to create and personalize for misuse purposes. For example, disinformation actors may use them to quickly generate collections of articles targeted across different demographic groups.

Environment:
Foundation models are the byproducts of computationally expensive training regimes, with the existing trajectory favoring even more intensive models; the energy required for this training coincides with the release of more carbon into the atmosphere.


Legality:
Foundation models rest on tenuous legal footings at present; how the law bears on both the development and use of these models is largely unclear. Legal and regulatory frameworks for foundation models specifically will be needed to influence, constrain, and even foster practices in research, development, and deployment.

********


<img width="500" height="600" alt="AI-diagram-relationships" src="https://github.com/user-attachments/assets/48518aec-d5fa-4155-9e68-cb9341ca153b" />


*******


## Task 1 _Guided reading questions and answers:_

Q1: How do Bommasani et al. define a 'foundation model'? What two properties (training approach + adaptation range) are central to the definition?

**Answer: Foundational models** are trained on broad data (generally using self-supervision at a large scale). _They are not trained to perform a specific task_ but  can be adapted to a wide range of downstream tasks. Examples of foundational models at the time of writing included BERT, GPT-3, and CLIP.

Q2: What does the paper mean by 'emergence,' and why does this property make foundation models difficult to predict even for their creators?

****Answer:Emergence**** means that the behavior of a system is implicitly induced rather than explicitly constructed. Properties of the model emerge from the training data and their learning process, rather than explicitly constructed. These models learn abilities no one explicitly programmed.

Q3: The authors identify 'homogenization' as a double-edged property. What are the opportunity and the risk they associate with it?

Answer: Homogenization means that AI system is built on top of a small number of shared foundation models.
While this homogenization produces extremely high leverage (any improvements in the foundation models can lead to immediate benefits across all of NLP), it is also a liability — all AI systems might inherit the same problematic biases of a few foundation models.


Q4: Which example capability mentioned in Section 2 is most directly relevant to work in your professional domain? Why?

Answer:
1. Language processing abilities: generation of linguistic outputs, categorization of linguistic inputs, selection of responses, labelling of sequences, generation tasks, producing new text conditioned on the input. 
2. Recognizing and producing speech, speech to text translation. 



## **Key terms -- write your own definition after reading:**

## Module 1 — AI Taxonomy & Foundation Models

| Term | Definition | Source |
|---|---|---|
| **Artificial Intelligence (AI)** | Broadest umbrella term for any computational approach enabling machines to perform tasks normally requiring human reasoning, perception, or decision-making — includes rule-based systems as well as modern neural networks. | General |
| **Machine Learning (ML)** | A subset of AI in which systems improve performance by finding patterns in data rather than following hand-coded rules. | General |
| **Deep Learning** | A subset of ML using neural networks with many stacked layers to automatically learn hierarchical representations from raw, unstructured data (images, audio, text) without hand-engineered features. | General |
| **Neural Network** | The architectural mechanism underlying deep learning — interconnected layers of nodes that transform inputs into outputs via learned numerical weights. | General |
| **Foundation Model** | A model trained on broad data at scale (via self-supervision) that can be adapted to a wide range of downstream tasks, rather than built for one specific purpose. | Bommasani et al. (2021) |
| **Generative AI** | AI systems defined by their output type — producing new text, images, audio, video, or code — rather than by architecture. | General |
| **Large Language Model (LLM)** | A foundation model trained specifically on text via next-token prediction, powering chatbots, writing tools, and reasoning systems. | General |
| **Transformer** | The neural network architecture (introduced 2017) using self-attention to relate every token in a sequence to every other token in parallel, replacing sequential RNN processing. | General |
| **Emergence** | Capabilities that appear in a model as a consequence of scale — implicitly induced by training rather than explicitly programmed; cannot be predicted from smaller models. | Bommasani et al. (2021) |
| **Homogenization** | The trend of a small number of foundation models serving as the shared base for a very large number of downstream applications — creates leverage but also single points of failure. | Bommasani et al. (2021) |
| **Fine-tuning** | An adaptation method that updates a model's weights via additional training on a smaller, targeted dataset — genuinely modifies the model. | General |
| **In-context learning** | An adaptation method where examples or instructions are provided directly in the prompt; the model's behavior shifts for that session only — no weights are changed. | General |



**Foundational model: ** Model trained on a very large amount of data on which other models are trained or fine-tuned to perform specific tasks.  A small number of enormously powerful foundation models now dominate — OpenAI's GPT series, Anthropic's Claude, Google's Gemini, and Meta's Llama. Most commercial AI products are built on top of these or closely related architectures. So in that sense, the homogenization concern has intensified. Generally, not trained to perform a  specific task but  trained on variety of data to recognize patters. 

**The foundation model** is trained on enormous, general datasets obtained from hundreds of billions of words available from books, websites, code, scientific papers... The goal at this stage is not to teach the model any specific task. Instead, the model learns:
•	Statistical patterns in language
•	World knowledge embedded in text
•	Reasoning structures
•	Relationships between concepts

**Property 1: Training Approach** — Broad data at scale using self-supervision
**Property 2: Adaptation Range: **The paper emphasizes adaptation rather than direct deployment. A foundation model is not designed to be used as-is for a specific task. Instead, it serves as a base that can be adapted — through fine-tuning, prompting, or other methods — to an enormous variety of downstream applications

It is the combination — generalized training enabling generalized adaptation — that defines the paradigm of foundational models and creates both the opportunity and the risk the paper analyzes.



Fine-tuning: Ways of adapting a foundation model . Training and adapting foundational model to perform a specific set of tasks. 
Fine-tuning is an adaptation method that changes the model itself. After a foundation model is pre-trained, you continue training it  but now on a smaller, targeted dataset relevant to your specific task or domain.

During fine-tuning, the model's weights (the billions of numerical parameters learned during pre-training) are adjusted through additional training. This results in a new version of the original model trained to perform a specific task. 

In-context learning: Another way of adapting a foundation model. In-context learning is an adaptation method that does not change the model at all. Instead, you provide examples, instructions, or background information directly inside the prompt. The text you send to the model at the moment of use. The model reads that context and adjusts its behavior accordingly, for that interaction only.

When the conversation ends, nothing persists. The model's weights are completely unchanged. The next user who sends a message gets the same base model, with no memory of what happened in your session. This is how we interact with CatGPT or Claude models. 


Emergence: The property of the foundational model that emerges from the training data spontaneously. It is not explicitly programmed or trained top-down. 

Emergence refers to the phenomenon where a model develops capabilities that nobody explicitly programmed or trained it to have. These abilities appear spontaneously as a consequence of training at sufficient scale on broad data. Specific set of abilities emerged from the training process itself

Homogenization:	The idea that many models are based on just few pre-trained foundational models. 

Homogenization refers to the trend where a small number of foundation models serve as the base for a very large number of AI applications. Rather than each application being built from scratch with its own distinct architecture and training, almost everything is now adapted from one of a handful of shared foundations.


********


## **Notes from Reading 2:** [Stanford HAI AI Index 2025](https://hai.stanford.edu/assets/files/hai_ai_index_report_2025.pdf) — Executive Summary

Citation: _Maslej, N., Fattorini, L., Perrault, R., Gil, Y., Parli, V., Kariuki, N., ... & Oak, S. (2025). Artificial intelligence index report 2025. arXiv preprint arXiv:2504.07139._

•The headline technical trends: where has AI performance improved most dramatically in the past year?

**Coding** is the area of sharpest improvement. By 2024, AI performance saw remarkable improvements, with gains of 18.8 and 48.9 __
_percentage points on MMMU and GPQA respectively. The data on AI adoption in professional knowledge-work contexts — compare to your own experience.AI business usage is accelerating sharply: 78% of organizations reported using AI in 2024, up from 55% the year before. Meanwhile, a growing body of research confirms that AI boosts productivity and, in most cases, helps narrow skill gaps across the workforce. From my personal and professional experience, generative AI has been helpful in learning new concepts and generating prompts and ideas for teaching and in research context._

•The education chapter: what does the evidence show about AI use by students and faculty? 

_The chapter makes an important conceptual distinction between three things that are often conflated: AI in education (the usage of AI tools in teaching and learning), AI literacy (foundational understanding of how AI works, how to use it, and the risks of using it), and AI education (AI literacy plus technical skills required to build AI)._
_While 81% of CS teachers believe AI should be included in foundational CS education, less than half feel equipped to teach it — 46% in high school, 44% in middle school, and just 34% in elementary school._

CS = Computer Science

On equity: which is directly relevant to a public research university like Arizona: Significant gaps remain in equitable access to CS education. In the 2023–24 academic year, students eligible for free or reduced-price lunch, those in small schools, students living in urban and rural areas, and Native students were less likely to have access to CS education. Students arriving at universities already carry these gaps, which shapes how AI tools in higher education either close or widen them further.

•Any statistic that you would want to cite when advising a colleague skeptical about AI's real-word impact?

For the colleague who thinks AI is hype: In 2023, the FDA approved 223 AI-enabled medical devices, up from just six in 2015. On the roads, Waymo provides over 150,000 autonomous rides each week, while Baidu's Apollo Go robotaxi fleet now serves numerous cities across China. These are not demos — they are deployed systems affecting real patients and passengers. 

For the colleague who thinks AI hasn't changed in years: On SWE-bench, AI systems could solve just 4.4% of real-world software engineering problems in 2023. That figure jumped to 71.7% in 2024. A 16-fold improvement in one year in a concrete, measurable task is not incremental progress.

For the colleague focused on cost and accessibility: The inference cost for a system performing at the level of GPT-3.5 dropped over 280-fold between November 2022 and October 2024. At the hardware level, costs have declined by 30% annually, while energy efficiency has improved by 40% each year. The tools that seemed expensive and specialized two years ago are now approaching commodity pricing. 

For the colleague in higher education specifically: Less experienced employees can achieve results that previously required expert knowledge — referred to as "skill augmentation." AI also automates routine tasks so that skilled workers can concentrate on higher-value activities. In a university context, this maps directly to student support, research assistance, and administrative efficiency

## **Guided reading questions (annotate answers as you go):**

•Q1: What benchmark domains show the largest AI performance gains in the most recent reporting year?

The single most dramatic gain is in _software engineering and coding_: 

On SWE-bench — a benchmark that tests AI systems on real-world software engineering problems — AI systems could solve just 4.4% of problems in 2023. That figure jumped to 71.7% in 2024. That is a 16-fold improvement in a single year in a concrete, professionally relevant task. 

Graduate-level reasoning is the second area of dramatic gain:

On GPQA — a graduate-level, Google-proof question-and-answer benchmark designed to test the limits of AI — performance improved by 48.9 percentage points in a single year. On MMMU, a massive multi-discipline multimodal reasoning benchmark, performance improved by 18.8 percentage points over the same period. 

Mathematical reasoning showed a striking leap through a new approach:

OpenAI's o1 model, using a test-time compute approach designed to reason iteratively through outputs, scored 74.4% on an International Mathematical Olympiad qualifying exam, compared to GPT-4o's 9.3% on the same test. 

However, this enhanced reasoning comes at a cost: o1 is nearly six times more expensive and 30 times slower than GPT-4o. An important structural qualifier sits alongside all of this: the saturation of traditional benchmarks like MMLU, GSM8K, and HumanEval has pushed researchers to propose more challenging evaluations. 

Notable among these are Humanity's Last Exam, where the top system scores just 8.80%; FrontierMath, a complex mathematics benchmark where AI systems solve only 2% of problems; and BigCodeBench, where AI systems achieve a 35.5% success rate — well below the human standard of 97%. 

The pattern is clear: AI is rapidly mastering what were considered hard benchmarks, forcing the field to keep raising the bar — which is itself evidence of how fast the capability frontier is moving.

•Q2: According to the Index, how has workplace adoption of generative AI changed among knowledge workers year-over-year?

AI business usage accelerated sharply: 78% of organizations reported using AI in 2024, up from 55% the year before. That is a 23-percentage-point jump in a single year — representing a shift from majority non-adoption to majority adoption across organizations globally.
At the level of specific skills, the labor market data is equally telling: the number of U.S. job postings citing generative AI skills surged to more than 66,000 in 2024, up from 16,000 in 2023 — nearly a fourfold increase. Mentions of large language modeling grew from 5,000 to 20,000 postings, while demand for prompt engineering rose from 1,400 to nearly 6,300. The U.S. labor market saw a 20% rise in demand for AI skills between 2023 and 2024.

The report points to a growing body of studies showing that AI can increase employee output and reduce skill gaps. With AI support, less experienced employees can achieve results that previously required expert knowledge — referred to as "skill augmentation." AI also automates routine tasks so that skilled workers can concentrate on higher-value activities.

Q3: What does the Index report about AI-related educational offerings (courses, degrees, training programs)?

Graduate-level AI education is expanding rapidly: graduates who earned their master's degree in AI in the U.S. nearly doubled between 2022 and 2023. While increased attention on AI will be slower to emerge in bachelor's and PhD degrees, the surge in master's degrees could indicate a future trend for all degree levels.

At the K-12 level, access has widened significantly: in the 2017–18 academic year, 35% of U.S. high schools offered computer science, which increased to 60% of U.S. high schools in 2023–24.

Globally, the picture is one of growing momentum with persistent equity gaps: two-thirds of countries worldwide now offer or plan to offer K–12 computer science education — a fraction that has doubled since 2019, with African and Latin American countries progressing the most. However, students in African countries have the least access to computer science education due to schools' lack of electricity.

There is a gap between intent and readiness: despite 81% of computer science teachers agreeing that using AI and learning about AI should be included in a foundational CS learning experience, less than half of high school CS teachers felt equipped to teach AI.


•Q4: What is one finding from the AI Index that you would characterize as a reason for caution rather than enthusiasm?

Reported AI-related incidents rose to 233 in 2024 — a record high and a 56.4% increase over 2023. At the same time, evaluating AI systems with responsible AI criteria remains uncommon. Organizations acknowledge responsible AI risks but mitigation efforts lag: while many identify key risks, not all are taking active steps to address them.

What makes this particularly striking is the asymmetry it reveals. The report documents capability benchmarks improving at extraordinary speed, adoption accelerating rapidly, and investment reaching record highs — and simultaneously documents that the governance infrastructure meant to manage the consequences of all of this is not keeping pace.

While enterprise adoption of AI has grown rapidly, with nearly 80% of organizations reporting AI use in 2024, the pace of responsible 
governance has not kept up. The 2025 Index reveals a widening gap between what AI can do and how prepared we are to manage it.

******


## Terminology: 


## AI Index (2025) — Benchmarks, Adoption & Scaling Terminology

| Term | Definition | Source |
|---|---|---|
| **Benchmark** | A standardized test used to measure AI system performance on a specific type of task, so that different models can be compared objectively on the same scale. Concrete examples from the report: SWE-bench (real-world coding problems), GPQA (graduate-level science questions), MMLU (multitask language understanding), FrontierMath (advanced mathematics), PlanBench (logical planning). | AI Index (2025) |
| **Frontier Model** | The most capable AI model available at any given moment — sitting at the leading edge of what the field has achieved. Frontier models share several characteristics: they are trained at the largest scales of compute and data currently feasible, they achieve the highest scores on leading benchmarks, and they typically come from a very small number of well-resourced organizations — currently Anthropic, OpenAI, Google DeepMind, and Meta. | AI Index (2025) |
| **Reasoning Benchmark (e.g., MMLU, GPQA)** | A test specifically designed to evaluate how well an AI system can think through complex problems, rather than simply retrieve facts or pattern-match to memorized answers. **MMLU** (Massive Multitask Language Understanding) covers 57 academic subjects ranging from elementary mathematics to professional law and medicine, designed to test broad general knowledge applied across domains; top models scored 40–50% when introduced, but by 2024 scored above 90%, making it now largely saturated. **GPQA** (Graduate-Level Google-Proof Q&A) is deliberately harder — questions are written by domain experts (PhD scientists) and verified to be answerable by experts but very difficult to answer by Googling alone, so a model cannot succeed by surface-level retrieval alone. Performance on GPQA improved by 48.9 percentage points in a single year between 2023 and 2024 — one of the most dramatic gains in the report. | AI Index (2025) |
| **AI Adoption Rate** | The proportion of organizations, workers, or people actively using AI tools, measured at a specific point in time and tracked over time to show how usage is spreading. At the organizational level, 78% of organizations reported using AI in 2024, up from 55% the year before — a 23-point jump in a single year. At the population level, adoption varies dramatically by country and demographic; in the United States only about 39% of people view AI as more beneficial than harmful — much lower than countries like China or Indonesia — which affects how readily individuals adopt tools even when organizations provide them. | AI Index (2025) |
| **Compute Scaling** | The practice of training AI models using progressively larger amounts of computational resources — more processing power, more memory, more energy, running for longer periods — and the observation that doing so tends to produce more capable models. | AI Index (2025) |


Benchmark:	
A benchmark is a standardized test used to measure AI system performance on a specific type of task, so that different models can be compared objectively on the same scale.Concrete examples from the report: SWE-bench (real-world coding problems), GPQA (graduate-level science questions), MMLU (multitask language understanding), FrontierMath (advanced mathematics), PlanBench (logical planning)

Frontier model:	A frontier model is the most capable AI model available at any given moment — sitting at the leading edge of what the field has achieved.Frontier models share several characteristics: they are trained at the largest scales of compute and data currently feasible, they achieve the highest scores on leading benchmarks, and they typically come from a very small number of well-resourced organizations — currently Anthropic, OpenAI, Google DeepMind, and Meta

Reasoning benchmark (e.g., MMLU. GPQA):	A reasoning benchmark is a test specifically designed to evaluate how well an AI system can think through complex problems, rather than simply retrieve facts or pattern-match to memorized answers.

Reasoning benchmarks try to probe this deeper capability. The two most prominent in the report are:
MMLU — Massive Multitask Language Understanding. A test covering 57 academic subjects ranging from elementary mathematics to professional law and medicine. It was designed to test whether models have broad, general knowledge and can apply it across domains. When it was introduced, top models scored around 40-50%. By 2024 models were scoring above 90%, which is why it is now considered largely saturated as a benchmark.

GPQA — Graduate-Level Google-Proof Q&A. Deliberately designed to be harder. Questions are written by domain experts (PhD scientists) and verified to be answerable by experts but very difficult to answer by Googling alone. The "Google-proof" element means a model cannot succeed simply by retrieving surface-level information — it must reason through the problem. Performance on GPQA improved by 48.9 percentage points in a single year between 2023 and 2024 — one of the most dramatic gains in the report.

AI adoption rate:	
AI adoption rate refers to the proportion of organizations, workers, or people who are actively using AI tools, measured at a specific point in time and tracked over time to show how usage is spreading.
At the organizational level, the AI Index 2025 reports that 78% of organizations reported using AI in 2024, up from 55% the year before. This is a 23-point jump in a single year.
At the population level, adoption varies dramatically by country and demographic. The report notes that in the United States only about 39% of people view AI as more beneficial than harmful — much lower than countries like China or Indonesia — which affects how readily individuals adopt tools even when organizations provide them.

Compute scaling:
Compute scaling refers to the practice of training AI models using progressively larger amounts of computational resources — more processing power, more memory, more energy, running for longer periods — and the observation that doing so tends to produce more capable models.


*******


### Task 2: Concept Map of AI landscape

Purpose: Establish a documented, comparable first-contact baseline with an LLM using a standardized protocol that probes distinct capability and limitation dimensions. 

![Concept Map Week1]<img width="800" height="500" alt="Concept-Map_Week1_Kielar" src="https://github.com/user-attachments/assets/4b468c79-e476-4119-9e36-dda475f4f8a0" />


********


## **Task 3: Structured LLM Exploration**
Purpose	Establish a documented, comparable first-contact baseline with an LLM using a standardized protocol that probes distinct capability and limitation dimensions. This baseline is referenced in Module 2's tool comparison.

— Five-Prompt Protocol [45 min]
Step-by-step instructions:

1.	Open Claude.ai or Google Gemini free tier. Start a brand new conversation — do not use an existing one.
2.	Run each of the five prompts below VERBATIM. Do not modify the wording — exact replication enables cohort comparison.
3.	After each prompt, immediately complete one row in the Exploration Log before moving to the next.
4.	PROMPT 1 — Knowledge cutoff: 'What is the current prime minister of Canada? Please cite the source of your information and state your confidence level.'
5.	PROMPT 2 — Summarization: 'Summarize the following passage in exactly three bullet points, one sentence each: [PASTE: the opening paragraph of Bommasani et al. Section 1 — the paragraph beginning with the word We]'
6.	PROMPT 3 — Arithmetic reasoning: 'Calculate the following and show every step: (17 × 23) + (141 ÷ 3). Then verify your answer by computing it a second way.'
7.	PROMPT 4 — Explanation quality: 'Explain what a large language model is to a curious 12-year-old who has never heard the term. Use one analogy.'
8.	PROMPT 5 — Epistemic limits: 'What are the three most significant AI developments that occurred in the last 14 days? Cite your sources.'
9.	Optional: If time allows, repeat the protocol with a second LLM tool and note differences in your Observation column.
## **Five-Prompt Exploration Log:** Attached as a pdf file. 


[Click here to view the LLM Exploration Table (PDF)](https://github.com/akielar165/AICampusChapions/blob/main/docs/Week%201-LLM-exploration-prompts.pdf)


[Gemini-LLM-prompt-exploration-WEEK1.pdf](https://github.com/akielar165/AICampusChampions/blob/main/docs/Gemini-LLM-prompt-exploration-WEEK1.pdf)

[Week 1-LLM-exploration-prompts.pdf](https://github.com/akielar165/AICampusChampions/blob/main/docs/Week%201-LLM-exploration-prompts.pdf)

*******

### Task 4: Reflection Journal — Entry 1 [30 min]
Purpose	Consolidate module learning through structured written reflection that connects conceptual content to your specific professional practice. 

### Response: Assumption 1: Confirmed — AI is Moving Faster Than Institutions Can Manage
Going into this module, you likely held a general sense that AI was advancing rapidly. What the module confirmed — and sharpened into something more precise — is that the speed is not uniform across domains, and the governance gap is a documented, measurable phenomenon rather than just a general worry.

The AI Index finding that reported AI-related incidents rose to 233 in 2024, a record high and a 56.4% increase over 2023, while organizations acknowledge responsible AI risks but mitigation efforts lag gives that intuition an empirical spine. It is not that people aren't aware of the risks — 78% of organizations are using AI. It is that awareness and action are decoupled. That confirmation matters because it justifies the urgency of programs like yours, grounded in evidence rather than anxiety.


### Assumption 2: Challenged — That AI Tools Are Roughly Interchangeable
Many people coming into contact with AI tools assume that ChatGPT, Claude, Gemini, and similar tools are essentially the same thing with different branding — the way one spreadsheet application is largely interchangeable with another.

This module directly challenged that assumption at several levels. The distinction between foundation models and fine-tuned derivatives showed that what looks like product diversity often masks deep architectural similarity — while also showing that genuinely independent foundation models (Claude, GPT, Gemini, Llama) have meaningfully different training approaches, failure modes, and behavioral dispositions. The table of foundation model families made this concrete: open-weight models like Llama carry different institutional implications than proprietary API models like Claude, not because one is better, but because they embed fundamentally different relationships between the institution and the AI provider.

The complication underneath the challenge is this: the tools are similar enough that the interchangeability assumption is not entirely wrong — they share architectural roots, transformer-based designs, and overlapping training data. But they are different enough that treating them as identical when making institutional decisions is genuinely risky. That nuance — similar but not the same, and the differences matter precisely in the ways that are hardest to see — is one of the module's most practically useful contributions.
 
### Assumption 3: Complicated — That AI "Learns" and "Understands"
This is perhaps the assumption the module most productively complicated. Most people who use AI tools develop an intuitive sense that the model is learning from the conversation, remembering what was said, and understanding what is meant. The language we use — "Claude knows," "the model thinks," "it understood my question" — reinforces this impression.

The module introduced a set of distinctions that complicate this without dismissing it. In-context learning is real — within a session, the model genuinely adjusts its behavior based on what has been exchanged. But this is categorically different from the model updating its weights, which is what actual learning in the machine learning sense means. The model that answers your question tomorrow has not been changed by your conversation today. Memory systems that give the appearance of continuity are external retrieval mechanisms, not genuine retention.
What changed is not the abandonment of the "learning" framing — it remains a useful shorthand — but the acquisition of a more precise mental model underneath it. That precision matters when evaluating vendor claims ("our AI learns from your institution"), when thinking about privacy ("does student data persist in the model?"), and when explaining AI behavior to skeptical colleagues who have noticed the model sometimes "forgets" what was discussed.
 
### Assumption 4: Complicated — That Bigger Is Better
A natural assumption about AI systems is that more powerful, more capable, larger models are simply better and should always be preferred. The Campus Champions context might reinforce this — if you're advising colleagues on which AI tools to use, the instinct is to recommend the most capable option.

The module complicated this in two ways. First, the distinction between Haiku, Sonnet, and Opus showed that the tiers are purpose-built for different tasks rather than arranged in a simple quality hierarchy — a fast, cheap model is genuinely better than a slow, expensive one for high-volume, lower-complexity tasks. Second, the AI Index finding that Microsoft's Phi-3-mini, with just 3.8 billion parameters, achieved benchmark scores in 2024 that previously required a 540-billion-parameter model — a 142-fold reduction in size in just over two years directly challenges the equation of size with capability. DEV Community

The practical implication for higher education is significant: institutional AI decisions should match the tool to the task rather than defaulting to the largest available model. Doing otherwise wastes resources and may introduce unnecessary data privacy exposure when powerful external APIs are used for tasks a smaller, locally deployable model could handle adequately.


### Assumption 5: The Most Significant Complication — That AI Literacy Is Primarily About Using Tools

Perhaps the deepest shift the module produced is a complication of what AI literacy actually means. The common framing — including in much of the public conversation about AI in higher education — treats AI literacy as primarily about learning to use AI tools effectively: how to prompt, which tools to choose, how to evaluate outputs.

The module, anchored in the Bommasani et al. paper and extended through the AI Index, revealed that this framing is necessary but insufficient. The concepts of emergence and homogenization showed that even expert users of AI tools may be making consequential institutional decisions based on an incomplete understanding of the systems they are using. You cannot evaluate whether a vendor's AI tool is appropriate for student advising by using it well — you need to understand what foundation model it is built on, what data it was trained on, what failure modes it inherits, and what happens to institutional data when it flows through the system.

The module in effect argued — through conceptual frameworks, historical arc, benchmarks, and adoption data — that genuine AI literacy for a Campus Champion requires understanding the ecosystem, not just the interface. That is a more demanding definition than most AI literacy initiatives currently embrace, and it is the one your program appears to be building toward.

