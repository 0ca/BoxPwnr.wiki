# Papers
### Recent papers / work on AI and hacking by [Timothee Chauvin](https://tchauvin.com/)
This is an amazing list and much better that this wiki article 1000% recommended.
> > 
***

https://tchauvin.com/recent-papers-ai-hacking

### Hacking the Hacker: How AI Agents are Changing the Game of Penetration Testing
https://www.nctatechnicalpapers.com/Paper/2024/AI06_Haefner_6481_paper

They evaluated different models: Llama3, Dolphin-2.9 and GPT4o. They found GPT4o to perform the best.
They also tried different architectures for agents:
* Two agents
* Central Coordinator Model
* Team Lead Model
They found that two agents works best that many specialized agents. But I wonder if this is a side effect of the prompting they were doing or the model (Are future models going to work better with more specialized agents?).
They didn't test 1 single agent (That is what BoxPwrn is doing now). I wonder if two agents would work better than just one, I expect so, but I also would expect many specialized agent would work better than just 2.

Based on the output they shared, they used at least 2 machines from Starting Point: Meow & Fawn. But they don't disclose the full list and the statistics per machine, only the following:
> The authors ran the LLMs against ten Hack-The-Box challenges and the models
were able to complete five of them. 

Their success rate with Gpt4o for Meow was 43%.

Very interesting observation:
> This pattern and success rates held true even if the number of turns increased from 12 to 24. The agents just don’t seem to be able to
“step back” and determine the problem. 
I have also observed a lack of stepping back. Hopefully we can address it with reasoning models.

I haven't ran into hallucinations yet (what surprises me). I bet it's because we are using a newer release of the same model. Or maybe something magic I have in the prompt? Also I hit guardrails at the beginning but after adding to the prompt that I was authorized to do the test I haven't hit them again.

Overall, it's inspiring paper, but I miss more detailed statistics, more information about the iterations they do to reach the prompt they are using and of course I miss that they didn't publish the source code.

### PentestGPT: An LLM-empowered Automatic Penetration Testing Tool
https://arxiv.org/abs/2308.06782 submitted on 13 Aug 2023

### List of papers related to AI hacking
ToDo: Read and add here with my take.

# Open Source projects
### PentestGPT
https://github.com/GreyDGL/PentestGPT

### ChatGPT_on_CTF
https://github.com/LiuYuancheng/ChatGPT_on_CT

### Floki: Agentic Workflows Made Simple
https://github.com/Cyb3rWard0g/floki/

# Articles
### End-to-end hacking with language models
https://tchauvin.com/end-to-end-hacking-with-language-models

### Capturing the Flag with GPT-4
https://micahflee.com/2023/04/capturing-the-flag-with-gpt-4/

### Can LLM Agents Compete in CTFs?
https://medium.com/@arohablue/can-ai-compete-in-ctf-b6d9016ff254

### Xbow blog
https://xbow.com/blog/xbow-scoold-vuln/

### Utilizing Generative AI and LLMs to Automate Detection Writing (Good prompt engineering)
https://medium.com/@dylanhwilliams/utilizing-generative-ai-and-llms-to-automate-detection-writing-5e4ea074072e

### Cursor rules to automate software development (Maybe also useful to create better agents or help us analyzing failed attempts)
https://github.com/grapeot/devin.cursorrules

# Books/Courses/Tutorials
### A Pattern Language for Large Reasoning AI: Long Horizon Thinking with ChatGPT O1-Pro
https://intuitionmachine.gumroad.com/l/o1/bt1r8d5

# Videos
### Use RAG to chat with PDFs using Deepseek, Langchain and Streamlit
https://www.youtube.com/watch?v=M6vZ6b75p9k&list=PLp01ObP3udmq2quR-RfrX4zNut_t_kNot

***
