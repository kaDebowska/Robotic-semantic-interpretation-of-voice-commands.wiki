## Prompt chaining
- output of one LLM prompt used as the input for the next prompt 
- breaking complex task into smaller steps
- identification of subtasks
- designing prompts so that the output of one prompt be suitable as input for the next
- executing prompts sequentially
- [https://www.datacamp.com/tutorial/prompt-chaining-llm?dc_referrer=https%3A%2F%2Fwww.google.com%2F](https://www.datacamp.com/tutorial/prompt-chaining-llm?dc_referrer=https%3A%2F%2Fwww.google.com%2F)

## Chain-of-thought prompting
- methods that encourage LLMs to explain their reasoning
- showing the LLM some Few-Shot exemplars where the reasoning process is explained

## Prompt Optimization with Textual Gradients 
- inspired by numerical gradient descent
- algorithm uses minibatches of data to form natural language “gradients” that criticize the current prompt
- natural language gradients are then “propagated” into the prompt by editing the prompt in the opposite semantic direction of the gradien
- beam search is used to generate many new candidate prompts for each iteration
- Reid Pryzant, Dan Iter, Jerry Li, Yin Tat Lee, Chenguang Zhu, Michael Zeng. 2023. *Automatic Prompt Optimization with “Gradient Descent” and Beam Search*. [https://arxiv.org/pdf/2305.03495](https://arxiv.org/pdf/2305.03495)

## UniPrompt
- facets extraction and breaking prompt into sections
- task facets optimization (editing sections, deleting seclions, creating new sections)
- data clasterization
- prompts verification on mini batches
- feedback - how each prompt affects model accuracy
- feedbacks aggregation, creating final prompt for each section, combine prompts for one final prompt 
- Juneja, G., Natarajan, N., Li, H., Jiao, J., & Sharma, A. (2024). *Task Facet Learning: A Structured Approach to Prompt Optimization*. Microsoft Research. [https://arxiv.org/html/2406.10504v1](https://arxiv.org/html/2406.10504v1)

## Repository with papers about prompt optimization after 2022
- [https://github.com/jxzhangjhu/Awesome-LLM-Prompt-Optimization](https://github.com/jxzhangjhu/Awesome-LLM-Prompt-Optimization)