---
tags:
  - LargeLanguageModel
Name:
  - MiniMax-M3
Model Family:
  - MiniMax-M3
Arch Type:
  - MoE(Mixture-of-Experts)
Total Parameters: 428
Active Parameters: 23
Input Modalities:
  - Text
  - Image
Output Modalities:
  - Text
Reasoning:
  - Adaptive
  - Instruct
Capabilities:
  - Tool
  - Vision
Features:
  - Cowork
Architecture:
  - MSA(MiniMax Sparse Attention)
Training Precision:
Training Budget:
Context Length: 1000000
Max Output: 128000
Model Series:
  - MiniMax
Authors:
  - "[[../../providers/vendors/MiniMax|MiniMax]]"
Initial Release Date: 2026-06-01
Release Date: 2026-06-01
Release News URL:
  - "[MiniMax M3: Frontier Coding, 1M Context, Native Multimodality ](https://www.minimax.io/blog/minimax-m3)"
  - "[Minimax M3 is out: First open model with frontier coding + 1M context : r/LLMDevs ](https://www.reddit.com/r/LLMDevs/comments/1ttp99p/minimax_m3_is_out_first_open_model_with_frontier/)"
License:
  - minimax-community-license
  - Logo-Display
  - Authorization-Request
License URL: https://huggingface.co/MiniMaxAI/MiniMax-M3/blob/main/LICENSE
Open Model:
  - Open Weight
Model Weight URL:
  - https://huggingface.co/MiniMaxAI/MiniMax-M3
Model GitHUB URL:
Input Price: 0.3
Input Cache Hit Price: 0.06
Output Price(/1M): 1.2
Pricing URL:
  - https://platform.minimax.io/docs/guides/pricing-paygo
  - https://openrouter.ai/minimax/minimax-m3
Status:
  - Active
Retirement Date:
Alternative Models:
  - "[[./DeepSeek-V4-Flash|DeepSeek-V4-Flash]]"
  - "[[./Qwen3.5-397B-A17B|Qwen3.5-397B-A17B]]"
  - "[[./MiMo-V2.5|MiMo-V2.5]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date:
Logo: "[[../../attachments/icon-llm/minimax-color.svg|MiniMax]]"
---

M3 reaches frontier-level performance on specialized tasks such as coding and agentic work. It uses MSA (MiniMax Sparse Attention), a new attention architecture proposed by our team, and supports ultra-long context windows of up to 1M tokens. To much anticipation, it is also a natively multimodal model that supports image and video input and can operate a desktop computer.

In terms of Coding capabilities, M3 shows significant improvements over M2, approaching the level of leading overseas closed-source models in areas such as bugfix, frontend/backend development, and performance optimization.

In terms of Agentic capabilities, M3 performs strongly on commonly used office workflows like search and Office-suite tasks, and has also become initially usable in the financial domain.

### Multimodality: Interleaved Training, Continued Scaling

M3 is a model that has undergone mixed-modality training from Step 0. This native multimodal approach allows the semantic spaces of different modalities to merge more naturally and deeply.

Meanwhile, our extensive experiments show that interleaved data scales more easily than synthetic data. As a result, during the M3 cycle, we re-architected the entire text pretraining data pipeline, producing a large volume of interleaved data and incorporating it into model training.

## benchmarks

Coding and agentic capabilities are key areas of improvement for M3. Across internationally recognized benchmarks spanning software engineering and terminal execution, M3 reaches the frontier:

- SWE-Bench Pro: 59.0%
- Terminal-Bench 2.1: 66.0%
- SWE-fficiency: 34.8%
- KernelBench Hard: 28.8%
- MCP Atlas: 74.2%

## architecture

MSA is a clean and easily extensible new sparse attention architecture. It gives M3 a 1M context window and makes context truly another dimension that can be scaled.

Sparse attention mechanisms generally avoid the complexity-explosion problem by adding a pre-filtering stage. Compared with approaches like DSA and MoBA, MSA can partition the KV into blocks more precisely, achieving higher effective context coverage.

At the same time, we also optimized directly at the operator level, adopting a "KV outer gather Q" approach that uses KV blocks as the outer loop to aggregate the queries that hit them. Each block is read only once and memory access is contiguous; under M3's head configuration, the arithmetic intensity is significantly better than common methods—more than 4× faster than the open-source Flash-Sparse-Attention and flash-moba.

## more resources
