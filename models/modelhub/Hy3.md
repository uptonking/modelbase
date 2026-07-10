---
tags:
  - LargeLanguageModel
Name:
  - Hy3
Model Family:
  - Hy3
Arch Type:
  - MoE(Mixture-of-Experts)
Total Parameters: 295
Active Parameters: 21
Input Modalities:
  - Text
Output Modalities:
  - Text
Reasoning:
  - Adaptive
  - Instruct
Capabilities:
  - Tool
Features:
Architecture:
  - MTP
Training Precision:
Training Budget:
Context Length: 262144
Max Output: 128000
Model Series:
  - Hunyuan
Authors:
  - Tencent
Initial Release Date: 2026-04-23
Release Date: 2026-07-06
Release News URL:
  - "[Tencent Hunyuan Officially Releases Hy3 ](https://www.tencent.com/en-us/articles/2202386.html)"
  - "[New open model from Tencent Hy: Hy3 (295B total 21B active - apache 2.0) : r/LocalLLaMA ](https://www.reddit.com/r/LocalLLaMA/comments/1uoozt4/new_open_model_from_tencent_hy_hy3_295b_total_21b/)"
License:
  - Apache 2.0
License URL: https://huggingface.co/tencent/Hy3/blob/main/LICENSE
Open Model:
  - Open Weight
Model Weight URL:
  - https://huggingface.co/tencent/Hy3
Model GitHUB URL:
Input Price: 0.14
Input Cache Hit Price: 0.035
Output Price(/1M): 0.58
Pricing URL:
  - https://openrouter.ai/tencent/hy3
Status:
  - Active
Retirement Date:
Alternative Models:
  - "[[../popular/DeepSeek-V4-Flash|DeepSeek-V4-Flash]]"
  - "[[../popular/MiMo-V2.5|MiMo-V2.5]]"
  - "[[../popular/MiniMax-M3|MiniMax-M3]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date:
Logo: "[[../../attachments/icon-llm/hunyuan-color.svg|Tencent Hy]]"
---

Hy3 is a hybrid fast-and-slow-thinking model built on a Mixture-of-Experts (MoE) architecture, with 295 billion total parameters and 21 billion active parameters, supporting a context length of up to 256K. Its preview version, launched on 23 April as the first model in the Hy3 generation, made significant improvements over Hy2 in complex reasoning, instruction-following, in-context learning, code generation and agent capabilities.

Hy3 has already been adopted across Tencent products and services, including WorkBuddy/CodeBuddy, Yuanbao, Marvis, ima and others. Its API is now available on Tencent Cloud TokenHub, with global third-party developer platforms set to integrate Hy3 progressively.

## benchmarks

## architecture

Complex context retention and multi-turn intent tracking: Through joint optimization of SFT and RL, Hy3 improved on operational pain points like coreference resolution, ellipsis recovery, and multi-turn constraint inheritance. On internal comprehensive multi-turn tests, the issue rate dropped from 17.4% to 7.9%. Hy3 also improved markedly on long-dialogue evals like MRCR. Its outputs are more concise while ensuring complex intents do not decay or drift over long-horizon interactions.

## more resources
