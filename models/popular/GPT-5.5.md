---
tags:
  - LargeLanguageModel
Name:
  - GPT-5.5
Model Family:
  - GPT-5.5
Arch Type:
  - MoE(Mixture-of-Experts)
Total Parameters:
Active Parameters:
Input Modalities:
  - Text
  - Image
Output Modalities:
  - Text
Reasoning:
  - Adaptive
Capabilities:
  - Tool
  - Vision
Features:
  - Coding
Architecture:
Training Precision:
Training Budget:
Context Length: 1000000
Max Output: 128000
Model Series:
  - GPT
Authors:
  - "[[../../providers/vendors/OpenAI|OpenAI]]"
Initial Release Date: 2026-04-23
Release Date: 2026-04-23
Release News URL:
  - "[Introducing GPT-5.5 | OpenAI ](https://openai.com/index/introducing-gpt-5-5/)"
  - "[Introducing GPT-5.5 : r/OpenAI ](https://www.reddit.com/r/OpenAI/comments/1stqlnh/introducing_gpt55_openai/)"
License:
  - Poprietary
License URL:
Open Model:
  - Closed Weight
Model Weight URL:
Model GitHUB URL:
Status:
  - Active
Input Price: 5
Input Cache Hit Price: 0.5
Output Price(/1M): 30
Pricing URL:
  - https://developers.openai.com/api/docs/pricing
Retirement Date:
Alternative Models:
  - "[[./GPT-5.4|GPT-5.4]]"
  - "[[./Claude Fable 5|Claude Fable 5]]"
  - "[[./Claude Opus 4.8|Claude Opus 4.8]]"
  - "[[./GLM-5.2|GLM-5.2]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date:
Logo: "[[../../attachments/icon-llm/openai.svg|OpenAI]]"
---
GPT‑5.5 understands what you’re trying to do faster and can carry more of the work itself. It excels at writing and debugging code, researching online, analyzing data, creating documents and spreadsheets, operating software, and moving across tools until a task is finished. Instead of carefully managing every step, you can give GPT‑5.5 a messy, multi-part task and trust it to plan, use tools, check its work, navigate through ambiguity, and keep going.

The gains are especially strong in agentic coding, computer use, knowledge work, and early scientific research—areas where progress depends on reasoning across context and taking action over time. GPT‑5.5 delivers this step up in intelligence without compromising on speed: larger, more capable models are often slower to serve, but GPT‑5.5 matches GPT‑5.4 per-token latency in real-world serving, while performing at a much higher level of intelligence. It also uses significantly fewer tokens to complete the same Codex tasks, making it more efficient as well as more capable.

GPT‑5.5 is not just more intelligent; it is more efficient in how it works through problems, often reaching higher-quality outputs with fewer tokens and fewer retries.


## benchmarks
GPT‑5.5 is our strongest agentic coding model to date. On **Terminal-Bench 2.0,** which tests complex command-line workflows requiring planning, iteration, and tool coordination, it achieves a state-of-the-art accuracy of 82.7%. On **SWE-Bench Pro**, which evaluates real-world GitHub issue resolution, it reaches 58.6%, solving more tasks end-to-end in a single pass than previous models. On **Expert-SWE**, our internal frontier eval for long-horizon coding tasks with a median estimated human completion time of 20 hours, GPT‑5.5 also outperforms GPT‑5.4.

## more resources


- [What Is GPT-5.5? OpenAI's Next-Gen AI Model Explained — AI/ML API Blog __202604](https://aimlapi.com/blog/what-is-gpt-5-5-openais-next-gen-ai-model-explained)
	- rumored to incorporate a Mixture-of-Experts (MoE) architecture at the 10¹³-parameter scale (10 Trillion)