---
tags:
  - LargeLanguageModel
Name:
  - Kimi K2.6
Model Family:
  - Kimi K2.6
Arch Type:
  - MoE(Mixture-of-Experts)
Total Parameters: 1000
Active Parameters: 32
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
  - DeepSeekV3
  - MLA
Training Precision:
Training Budget:
Context Length: 262144
Max Output: 262144
Model Series:
  - Kimi
Authors:
  - "[[../../providers/vendors/Moonshot AI|Moonshot AI]]"
Initial Release Date: 2026-04-20
Release Date: 2026-04-20
Release News URL:
  - "[Kimi K2.6 Tech Blog: Advancing Open-Source Coding ](https://www.kimi.com/blog/kimi-k2-6)"
  - "[Kimi K2.6 Released (huggingface) : r/LocalLLaMA ](https://www.reddit.com/r/LocalLLaMA/comments/1sqscao/kimi_k26_released_huggingface/)"
License:
  - MIT-Modified
  - Logo-Display
License URL: https://huggingface.co/moonshotai/Kimi-K2.6/blob/main/LICENSE
Open Model:
  - Open Weight
Model Weight URL:
  - https://huggingface.co/moonshotai/Kimi-K2.6
  - https://openrouter.ai/moonshotai/kimi-k2.6
Model GitHUB URL:
Input Price: 0.95
Input Cache Hit Price: 0.16
Output Price(/1M): 4
Pricing URL:
Status:
  - Active
Retirement Date:
Alternative Models:
  - "[[./GLM-5.2|GLM-5.2]]"
  - "[[./Claude Fable 5|Claude Fable 5]]"
  - "[[./Claude Opus 4.8|Claude Opus 4.8]]"
  - "[[./DeepSeek-V4-Pro|DeepSeek-V4-Pro]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date:
Logo: "[[../../attachments/icon-llm/moonshot.svg|MoonShot]]"
---

Kimi K2.6, featuring state-of-the-art coding, long-horizon execution, and agent swarm capabilities.

**Agent Swarm and Multi-Agent Orchestration**
Kimi K2.6 includes an Agent Swarm system that scales to 300 domain-specialized sub-agents, executing up to 4,000 coordinated steps in a single autonomous run — up from 100 sub-agents and 1,500 steps in K2.5. The orchestration layer decomposes complex prompts into parallel subtasks and synthesizes outputs into finished deliverables such as research documents, functional websites, or spreadsheets.

**Coding and Full-Stack Development**
The model is optimized for software engineering across Rust, Go, and Python, handling tasks from front-end generation to DevOps and performance optimization. Its coding-driven design capability transforms text prompts and visual mockups into production-ready interfaces. Note: image input is not exposed through the API — vision capabilities are used internally by the model’s MoonViT encoder but are not available as a direct API input parameter.

**Long-Horizon Autonomous Execution**
Kimi K2.6 supports persistent background agent execution, including continuous runs of 12+ hours with thousands of tool calls. It is designed for cross-platform operations and multi-step workflows that extend well beyond standard chat interaction patterns.

## Coding-Driven Design

Based on the strong coding capabilities, Kimi K2.6 can turn simple prompts into complete front-end interfaces, generating structured layouts with deliberate design choices such as aesthetic hero sections, as well as interactive elements and rich animations, including scroll-triggered effects. With strong proficiency in leveraging image and video generation tools, Kimi K2.6 supports the generation of visually coherent assets and contributes to higher-quality, more salient hero sections.


## benchmarks

Kimi K2.6 leads on agentic and coding benchmarks, while trailing on pure math reasoning. All Kimi K2.6 results use thinking mode enabled.
- **SWE-Bench Verified:** 80.2 — within 0.6 points of Claude Opus 4.6 (80.8)
- **BrowseComp:** 83.2 in single-agent mode; 86.3 in Agent Swarm mode
- **IMO-AnswerBench:** 86.0, ahead of Claude Opus 4.6 (75.3)
- **Pure reasoning gap:** GPT-5.4 leads on AIME 2026 (99.2 vs 96.4) and GPQA-Diamond (92.8 vs 90.5). For workloads requiring high single-turn mathematical reasoning accuracy, this gap is relevant.

## architecture

[Kimi K2.6 Model Overview: Architecture, Features & Capabilities __202604](https://deepinfra.com/blog/kimi-k2-6-model-overview)
- **Model type:** Mixture-of-Experts (MoE), 1 trillion total parameters
- **Active parameters:** 32 billion per token
- **Experts:** 384 total, 8 selected per token (plus 1 shared expert), 61 layers
- **Context window:** 262,144 tokens (256K), using Multi-Head Latent Attention (MLA)
- **Vision encoder:** 400M-parameter MoonViT (used internally; image input not exposed via API)
- **Quantization:** Native INT4 and FP4 supported for high-concurrency deployment


- https://x.com/jenzhuscott/status/2047825291071098984
	- Kimi k2.6 used DeepSeek’s v3 architecture. DeepSeek v4 used kimi's muon optimiser.


## more resources


