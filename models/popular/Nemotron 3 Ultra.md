---
tags:
  - LargeLanguageModel
Name:
  - Nemotron 3 Ultra
Model Family:
  - Nemotron 3
Arch Type:
  - MoE(Mixture-of-Experts)
Total Parameters: 550
Active Parameters: 55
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
Training Budget: 20T
Context Length: 1000000
Max Output: 128000
Model Series:
  - Nemotron
Authors:
  - NVIDIA
Initial Release Date: 2026-06-04
Release Date: 2026-06-04
Release News URL:
  - "[nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16 · Hugging Face : r/LocalLLaMA ](https://www.reddit.com/r/LocalLLaMA/comments/1twla1k/nvidianvidianemotron3ultra550ba55bbf16_hugging/)"
License:
  - OpenMDW-1.1
License URL: https://openmdw.ai/license/1-1/
Open Model:
  - Open Weight
Model Weight URL:
  - https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16
Model GitHUB URL:
Input Price: 0.5
Input Cache Hit Price: 0.1
Output Price(/1M): 2.2
Pricing URL:
  - https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b
Status:
  - Active
Retirement Date:
Alternative Models:
  - "[[./Qwen3.5-397B-A17B|Qwen3.5-397B-A17B]]"
  - "[[./MiMo-V2.5|MiMo-V2.5]]"
  - "[[./DeepSeek-V4-Flash|DeepSeek-V4-Flash]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date: 2026-05-01
Logo: "[[../../attachments/icon-llm/nvidia-color.svg|NVIDIA]]"
---

Nemotron-3-Ultra-550B-A55B-BF16 is a frontier-scale large language model (LLM) trained by NVIDIA, designed to deliver strong agentic, reasoning, and conversational capabilities. It is optimized for the most demanding workloads, including complex multi-step agents, long-context analysis, and high-accuracy reasoning over code, math, and science.

The model employs a hybrid Latent Mixture-of-Experts (LatentMoE) architecture, utilizing interleaved Mamba-2 and MoE layers, along with select Attention layers. Like the Super model, the Ultra model incorporates Multi-Token Prediction (MTP) layers for faster text generation and improved quality, and it is trained using an NVFP4 pre-training recipe to maximize compute efficiency.

The supported languages include: English, French, Spanish, Italian, German, Japanese, Hindi, Korean, Brazilian Portuguese, and Chinese.


## benchmarks



## architecture


The model utilizes the LatentMoE architecture, where tokens are projected into a smaller latent dimension for expert routing and computation, improving accuracy per byte. The Ultra model is pre-trained using an NVFP4 recipe — sharing the quantization-aware pre-training approach pioneered in the Nemotron 3 family. The majority of linear layers use NVFP4 for weights, activations, and gradients, while select layers (including latent projections, MTP layers, QKV/attention projections, and embeddings) are maintained in BF16 or MXFP8 for training stability. The model includes Multi-Token Prediction (MTP) layers using a shared-weight design across prediction heads. This improves training signal quality, enables faster inference via native speculative decoding, and supports more stable autoregressive drafting at longer draft lengths compared to independently trained offset heads.

## more resources


