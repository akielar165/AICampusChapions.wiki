# Module 2: Week 2 Generative AI Responses and Products

Generative AI - Capabilities, Limitations and Prompting

************

## Reading 1: Chain-of-Thought Prompting Elicits Reasoning in LLMs (Wei et al., 2022)

Citation: Wei, J., Wang, X., Schuurmans, D., Bosma, M., Xia, F., Chi, E., ... & Zhou, D. (2022). Chain-of-thought prompting elicits reasoning in large language models. Advances in neural information processing systems, 35, 24824-24837

Why this matters: This paper is the empirical foundation for the chain-of-thought technique you will apply in Task 2. Understanding WHY CoT works (it models explicit intermediate reasoning steps) enables you to apply it deliberately rather than as a ritual.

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



********


## Link to Module 2 Activities and Products [here](https://github.com/akielar165/AICampusChapions/blob/main/docs/Module%202_Responses%20and%20Products.pdf)


## Prompting Strategies Summary Graphic:

<img width="800" height="400" alt="Gemini_Generated_Image_prompts" src="https://github.com/user-attachments/assets/cec965e3-73fb-4887-a590-fa329214c4e0" />



## Generative AI and Hallucinations Summary Graphics
<img width="800" height="400" alt="Gemini_Generated_Image_hallucinations1" src="https://github.com/user-attachments/assets/fd897a54-8ae6-48a5-85d2-764157a465e5" />


<img width="800" height="400" alt="Gemini_Generated_Image_hallucination2" src="https://github.com/user-attachments/assets/4d34d017-79ea-463a-bccb-fdcaf923be3a" />
