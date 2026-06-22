S2026: Module 1 Activities Template
Notes from Reading 1
Guided reading questions (annotate answers as you go):

Q1: How do Bommasani et al. define a 'foundation model'? What two properties (training approach + adaptation range) are central to the definition?

********Answer: Foundational models************ are trained on broad data (generally using self-supervision at a large scale). They are not trained to perform a specific task but  can be adapted to a wide range of downstream tasks. Examples of foundational models at the time of writing included BERT, GPT-3, and CLIP.

Q2: What does the paper mean by 'emergence,' and why does this property make foundation models difficult to predict even for their creators?

****Answer:Emergence**** means that the behavior of a system is implicitly induced rather than explicitly constructed. Properties of the model emerge from the training data and their learning process, rather than explicitly constructed. These models learn abilities no one explicitly programmed.

Q3: The authors identify 'homogenization' as a double-edged property. What are the opportunity and the risk they associate with it?

Answer: Homogenization means that AI system is built on top of a small number of shared foundation models.
While this homogenization produces extremely high leverage (any improvements in the foundation models can lead to immediate benefits across all of NLP), it is also a liability — all AI systems might inherit the same problematic biases of a few foundation models.


Q4: Which example capability mentioned in Section 2 is most directly relevant to work in your professional domain? Why?

Answer:
1. Language processing abilities: generation of linguistic outputs, categorization of linguistic inputs, selection of responses, labelling of sequences, generation tasks, producing new text conditioned on the input. 
2. Recognizing and producing speech, speech to text translation. 



Key terms -- write your own definition after reading:
Term	Your definition (in your own words)

**Foundational model: ** Model trained on a very large amount of data on which other models are trained or fine-tuned to perform specific tasks.  A small number of enormously powerful foundation models now dominate — OpenAI's GPT series, Anthropic's Claude, Google's Gemini, and Meta's Llama. Most commercial AI products are built on top of these or closely related architectures. So in that sense, the homogenization concern has intensified. Generally, not trained to perform a  specific task but  trained on variety of data to recognize patters. 

**The foundation model** is trained on enormous, general datasets obtained from hundreds of billions of words available from books, websites, code, scientific papers... The goal at this stage is not to teach the model any specific task. Instead, the model learns:
•	Statistical patterns in language
•	World knowledge embedded in text
•	Reasoning structures
•	Relationships between concepts

Property 1: Training Approach — Broad data at scale using self-supervision
Property 2: Adaptation Range: The paper emphasizes adaptation rather than direct deployment. A foundation model is not designed to be used as-is for a specific task. Instead, it serves as a base that can be adapted — through fine-tuning, prompting, or other methods — to an enormous variety of downstream applications

It is the combination — generalized training enabling generalized adaptation — that defines the paradigm of foundational models and creates both the opportunity and the risk the paper analyzes.



Fine-tuning: Ways of adapting a foundation model . Training and adapting foundational model to perform a specific set of tasks. 
Fine-tuning is an adaptation method that changes the model itself. After a foundation model is pre-trained, you continue training it  but now on a smaller, targeted dataset relevant to your specific task or domain.

During fine-tuning, the model's weights (the billions of numerical parameters learned during pre-training) are adjusted through additional training. This results in a new version of the original model trained to perform a specific task. 

In-context learning: Another way of adapting a foundation model. In-context learning is an adaptation method that does not change the model at all. Instead, you provide examples, instructions, or background information directly inside the prompt. The text you send to the model at the moment of use. The model reads that context and adjusts its behavior accordingly, for that interaction only.

When the conversation ends, nothing persists. The model's weights are completely unchanged. The next user who sends a message gets the same base model, with no memory of what happened in your session.
This is how we interact with CatGPT or Claude models. 


Emergence: The property of the foundational model that emerges from the training data spontaneously. It is not explicitly programmed or trained top-down. 

Emergence refers to the phenomenon where a model develops capabilities that nobody explicitly programmed or trained it to have. These abilities appear spontaneously as a consequence of training at sufficient scale on broad data. Specific set of abilities emerged from the training process itself

Homogenization:	The idea that many models are based on just few pre-trained foundational models. 

Homogenization refers to the trend where a small number of foundation models serve as the base for a very large number of AI applications. Rather than each application being built from scratch with its own distinct architecture and training, almost everything is now adapted from one of a handful of shared foundations.




