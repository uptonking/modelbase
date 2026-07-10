---
tags:
  - LargeLanguageModel
Name:
  - GLM-5.2
Model Family:
  - GLM-5.2
Arch Type:
  - MoE(Mixture-of-Experts)
Total Parameters: 753
Active Parameters: 40
Input Modalities:
  - Text
Output Modalities:
  - Text
Reasoning:
  - Adaptive
Capabilities:
  - Tool
Features:
  - Coding
Architecture:
  - MTP
  - IndexShare
  - IndexCache
  - DSA-like
Training Precision:
  - BF16
Training Budget:
Context Length: 1000000
Max Output: 128000
Model Series:
  - GLM
Authors:
  - "[[../../providers/vendors/Z.ai|Z.ai]]"
Initial Release Date: 2026-06-16
Release Date: 2026-06-16
Release News URL:
  - "[GLM-5.2: Built for Long-Horizon Tasks ](https://z.ai/blog/glm-5.2)"
  - "[zai-org/GLM-5.2 is here! : r/LocalLLaMA ](https://www.reddit.com/r/LocalLLaMA/comments/1u7kcwf/zaiorgglm52_is_here/)"
License:
  - MIT
License URL: https://huggingface.co/zai-org/GLM-5.2/blob/main/LICENSE
Open Model:
  - Open Weight
Model Weight URL:
  - https://huggingface.co/zai-org/GLM-5.2
  - https://modelscope.cn/models/ZhipuAI/GLM-5.2
Model GitHUB URL: https://github.com/zai-org/GLM-5
Input Price: 1.4
Input Cache Hit Price: 0.26
Output Price(/1M): 4.4
Pricing URL:
  - https://docs.z.ai/guides/overview/pricing
  - https://openrouter.ai/z-ai/glm-5.2
Status:
  - Active
Retirement Date:
Alternative Models:
  - "[[./Claude Fable 5|Claude Fable 5]]"
  - "[[./Claude Opus 4.8|Claude Opus 4.8]]"
  - "[[./GPT-5.5|GPT-5.5]]"
  - "[[./Kimi K2.6|Kimi K2.6]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date:
Technical Report:
Logo: "[[../../attachments/icon-llm/zai.svg|Z.ai]]"
---

GLM-5.2 is the latest flagship model for long-horizon tasks from z.ai. It marks a substantial leap in long-horizon task capability over its predecessor GLM-5.1 and, for the first time, delivers that capability on a **solid 1M-token context**. GLM-5.2's new capabilities include:
- **Solid 1M Context:** A solid 1M-token context that stably sustains long-horizon work
- **Advanced Coding with Flexible Effort**: Stronger coding capabilities with multiple thinking effort levels to balance performance and latency
- **Improved Architecture**: We propose [IndexShare / IndexCache](https://arxiv.org/abs/2603.12201), which reuses the same indexer across every four sparse attention layers, reducing per-token FLOPs by 2.9× at a 1M context length. We also improve GLM-5.2’s MTP layer for speculative decoding, increasing the acceptance length by up to 20%
- **Pure Open**: An MIT open-source license — no regional limits, technical access without borders

GLM-5.2 introduces effort level control, enabling users to explicitly balance model capability against task execution speed and computational cost.

## benchmarks

On standard coding benchmarks, GLM-5.2 is the strongest open-source model, improving on GLM-5.1 by a wide margin: 81.0 vs. 63.5 on Terminal-Bench 2.1 and 62.1 vs. 58.4 on SWE-bench Pro. It also closes much of the gap to the closed-source frontier — on Terminal-Bench 2.1 (81.0) it lands within a few points of Claude Opus 4.8 (85.0) — while staying ahead of Gemini 3.1 Pro.

## architecture

To support 1M context length, in GLM-5.2, we apply IndexShare to reduce the computational cost of the indexer in DSA. Specifically, in GLM-5.2, every 4 transformer layers share a lightweight indexer. The indexer is placed at the first of 4 layers and topk indices are used for 4 layers. This reduces the computation of indexer dot product and topk operation in 3/4 layers. GLM-5.2 is trained with IndexShare from mid-training with 128K sequence length, outperforming GLM-5.1 on long-context benchmarks with less computation.

We improve the MTP layer of GLM-5.2 for speculative decoding with two objectives: 1) Minimize the cost of the MTP layer as draft model; 2) Maximize the acceptance rate of speculative decoding.

## more resources

- [GLM-5.2: Built for Long-Horizon Tasks __20260616](https://z.ai/blog/glm-5.2)
