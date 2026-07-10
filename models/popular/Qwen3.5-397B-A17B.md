---
tags:
  - LargeLanguageModel
Name:
  - Qwen3.5-397B-A17B
  - Qwen3.5-Plus
Model Family:
  - "[[../collection/Qwen3.5|Qwen3.5]]"
Model Aliases:
  - 千问3.5
Arch Type:
  - MoE(Mixture-of-Experts)
Total Parameters: 397
Active Parameters: 17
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
Architecture:
  - MTP
Training Precision:
Training Budget:
Context Length: 262144
Max Output: 65536
Model Series:
  - Qwen
Authors:
  - "[[../../providers/vendors/Qwen|Qwen]]"
Initial Release Date: 2026-02-16
Release Date: 2026-02-16
Release News URL:
  - "[Qwen3.5: Towards Native Multimodal Agents ](https://qwen.ai/blog?id=qwen3.5)"
  - "[Qwen3.5-397B-A17B is out!! : r/LocalLLaMA ](https://www.reddit.com/r/LocalLLaMA/comments/1r656d7/qwen35397ba17b_is_out/)"
License:
  - Apache 2.0
License URL: https://huggingface.co/Qwen/Qwen3.5-397B-A17B/blob/main/LICENSE
Open Model:
  - Open Weight
Model Weight URL:
  - https://huggingface.co/Qwen/Qwen3.5-397B-A17B
Model GitHUB URL:
Input Price: 0.4
Input Cache Hit Price: 0.06
Output Price(/1M): 2.4
Pricing URL:
  - https://www.alibabacloud.com/help/en/model-studio/model-pricing
  - https://openrouter.ai/qwen/qwen3.5-397b-a17b
Status:
  - Active
Retirement Date:
Alternative Models:
  - "[[./DeepSeek-V4-Flash|DeepSeek-V4-Flash]]"
  - "[[./MiniMax-M3|MiniMax-M3]]"
  - "[[./MiMo-V2.5|MiMo-V2.5]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date:
Logo: "[[../../attachments/icon-llm/qwen-color.svg|Qwen]]"
---

As a native vision-language model, Qwen3.5-397B-A17B demonstrates outstanding results across a full range of benchmark evaluations, including reasoning, coding, agent capabilities, and multimodal understanding, empowering developers and enterprises to achieve significantly greater productivity. Built on an innovative hybrid architecture that fuses linear attention (via Gated Delta Networks) with a sparse mixture-of-experts, the model attains remarkable inference efficiency: although it comprises 397 billion total parameters, just 17 billion are activated per forward pass, optimizing both speed and cost without sacrificing capability. We have also expanded our language and dialect support from 119 to 201, providing broader accessibility and enhanced support to users around the world.

## benchmarks

Compared to the Qwen3 series, the post-training performance gains in Qwen3.5 primarily stem from our extensive scaling of virtually all RL tasks and environments we could conceive. Our approach placed strong emphasis on increasing the difficulty and generalizability of RL environments, rather than optimizing for specific metrics or narrow categories of queries. Below, we illustrate the improvements in general agent capabilities resulting from this RL environment scaling. The overall performance is calculated by averaging the ranking of each model on the following benchmarks: BFCL-V4, VITA-Bench, DeepPlanning, Tool-Decathlon, and MCP-Mark. Additional scaling results across a broader range of tasks will be detailed in our upcoming technical report.

## architecture

### Pretraining

Qwen3.5 advances pretraining across three dimensions—power, efficiency, and versatility:

**Power**: Trained on a significantly larger scale of visual-text tokens compared to Qwen3, with enriched Chinese/English, multilingual, STEM, and reasoning data under stricter filtering. This enables cross-generation parity: Qwen3.5-397B-A17B matches the >1T-parameter Qwen3-Max-Base.

**Efficiency**: Built on Qwen3-Next architecture—higher-sparsity MoE, Gated DeltaNet + Gated Attention hybrid attention, stability optimizations, and multi-token prediction. Under the 32k/256k context length, the decoding throughput of Qwen3.5-397B-A17B is 8.6x/19.0x that of Qwen3-Max, and the performance is comparable. The decoding throughput of Qwen3.5-397B-A17B is 3.5x/7.2 times that of Qwen3-235B-A22B.

**Versatility**: Natively multimodal via early text-vision fusion and expanded visual/STEM/video data, outperforming Qwen3-VL at similar scales. Multilingual coverage grows from 119 to 201 languages/dialects; a 250k vocabulary (vs. 150k) boosts encoding/decoding efficiency by 10–60% across most languages.

### Infrastructure

Qwen3.5 enables efficient native multimodal training via a heterogeneous infrastructure that decouples parallelism strategies across vision and language components, avoiding uniform approaches’ inefficiencies. By exploiting sparse activations for cross-component computation overlap, it achieves near 100% training throughput versus pure-text baselines on mixed text-image-video data. Complementing this, a native FP8 pipeline applies low precision to activations, MoE routing, and GEMM operations—with runtime monitoring preserving BF16 in sensitive layers—yielding ~50% activation memory reduction and >10% speedup while scaling stably to tens of trillions of tokens.

## more resources


