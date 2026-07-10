---
tags:
  - LargeLanguageModel
Name:
  - MiMo-V2.5
Model Family:
  - MiMo-V2.5
Arch Type:
  - MoE(Mixture-of-Experts)
Total Parameters: 310
Active Parameters: 23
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
Architecture:
  - SWA(Sliding Window Attention)
Training Precision:
Training Budget: 48T
Context Length: 1000000
Max Output: 128000
Model Series:
  - MiMo
Authors:
  - "[[Xiaomi]]"
Initial Release Date: 2026-04-22
Release Date: 2026-04-22
Release News URL:
  - "[Introducing MiMo-V2.5 | Xiaomi ](https://mimo.xiaomi.com/mimo-v2-5)"
  - "[MiMo-V2.5 Has released : r/LocalLLaMA ](https://www.reddit.com/r/LocalLLaMA/comments/1ssqkha/mimov25_has_released/)"
License:
  - MIT
License URL:
Open Model:
  - Open Weight
Model Weight URL:
  - https://huggingface.co/XiaomiMiMo/MiMo-V2.5
Model GitHUB URL:
Input Price: 0.14
Input Cache Hit Price: 0.0028
Output Price(/1M): 0.28
Pricing URL:
  - https://mimo.mi.com/docs/en-US/price/pay-as-you-go
  - https://openrouter.ai/xiaomi/mimo-v2.5
Status:
  - Active
Retirement Date:
Alternative Models:
  - "[[./DeepSeek-V4-Flash|DeepSeek-V4-Flash]]"
  - "[[./Qwen3.5-397B-A17B|Qwen3.5-397B-A17B]]"
  - "[[./MiniMax-M3|MiniMax-M3]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date:
Logo: "[[../../attachments/icon-llm/xiaomimimo.svg|Mimo]]"
---

With native visual and audio understanding, MiMo-V2.5 reasons seamlessly across modalities, surpasses MiMo-V2-Pro in agentic performance, and supports up to 1 million tokens of context.

Its language backbone inherits from [MiMo-V2-Flash](https://github.com/XiaomiMiMo/MiMo-V2-Flash)'s hybrid sliding-window attention architecture, augmented with dedicated visual and audio encoders (both pretrained in-house) connected through lightweight projectors.

MiMo-V2.5 delivers sharper perception for precise visual reasoning, complex chart analysis, and deep multimodal understanding, with native support for up to 1 million tokens of context.

## benchmarks



## architecture

Training goes through five stages: _text pre-training_ on diverse corpora to build the LLM backbone; _projector warmup_ to align the audio and visual projectors with the language model; _multimodal pre-training_ at scale on high-quality cross-modal data; _supervised fine-tuning and agentic post-training_, during which the context window is progressively extended from 32K to 256K to 1M; and finally _RL and [MOPD](https://arxiv.org/html/2601.02780v2#S4)_, which further strengthens perception, reasoning, and agentic capabilities.


## more resources


