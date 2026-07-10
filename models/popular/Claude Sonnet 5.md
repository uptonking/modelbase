---
tags:
  - LargeLanguageModel
Name:
  - Claude Sonnet 5
Model Family:
  - "[[../collection/Claude Sonnet|Claude Sonnet]]"
Arch Type:
Total Parameters:
Active Parameters:
Input Modalities:
  - Text
  - Image
  - PDF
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
  - Claude
Authors:
  - "[[../../providers/vendors/Anthropic|Anthropic]]"
Initial Release Date: 2026-07-01
Release Date: 2026-07-01
Release News URL:
  - "[Introducing Claude Sonnet 5 ](https://www.anthropic.com/news/claude-sonnet-5)"
  - "[Introducing Claude Sonnet 5, our most agentic Sonnet yet. : r/ClaudeAI ](https://www.reddit.com/r/ClaudeAI/comments/1ujwggp/introducing_claude_sonnet_5_our_most_agentic/)"
  - "[What's new in Claude Sonnet 5 - Claude Platform ](https://platform.claude.com/docs/en/about-claude/models/whats-new-sonnet-5)"
License:
  - Poprietary
License URL:
Open Model:
  - Closed Weight
Model Weight URL:
Model GitHUB URL:
Status:
  - Active
Input Price: 2
Input Cache Hit Price: 0.2
Output Price(/1M): 10
Pricing URL:
  - https://platform.claude.com/docs/en/about-claude/pricing
  - https://openrouter.ai/anthropic/claude-sonnet-5
Retirement Date:
Alternative Models:
  - "[[./Claude Opus 4.7|Claude Opus 4.7]]"
  - "[[./GPT-5.5|GPT-5.5]]"
  - "[[./GLM-5.2|GLM-5.2]]"
  - "[[./Kimi K2.6|Kimi K2.6]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date:
Logo: "[[../../attachments/icon-llm/claude-color.svg|Claude]]"
---
Claude Sonnet 5 is built to be the most agentic Sonnet model yet. It can make plans, use tools like browsers and terminals, and run autonomously at a level that, just a few months ago, required larger and more expensive models.

On agentic safety, the model is better at refusing malicious requests and resisting hijack attempts in prompt injection attacks. The model shows lower rates of hallucination and sycophancy than Sonnet 4.6. 

### Adaptive thinking on by default

On Claude Sonnet 4.6, requests without a `thinking` field run without thinking. On Claude Sonnet 5, the same requests run with [adaptive thinking](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking). To turn thinking off, pass `thinking: {type: "disabled"}` . Because `max_tokens` is a hard limit on total output (thinking plus response text), revisit it for workloads that ran without thinking on Claude Sonnet 4.6.

### Sampling parameters not accepted

Setting `temperature` , `top_p` , or `top_k` to a non-default value returns a 400 error. Remove these parameters when migrating; the default value (or omitting the parameter) is accepted. Use system-prompt instructions to guide model behavior. This is new for Sonnet-class models; the same constraint was previously introduced on Claude Opus 4.7.

### Manual extended thinking removed

Manual extended thinking ( `thinking: {type: "enabled", budget_tokens: N}` ) was deprecated on Claude Sonnet 4.6; on Claude Sonnet 5 it is removed and returns a 400 error, the same as on Claude Opus 4.8 and Claude Opus 4.7. Use adaptive thinking with the [effort parameter](https://platform.claude.com/docs/en/build-with-claude/effort) instead.

## benchmarks

The charts below compare the performance of Sonnet 5 with Sonnet 4.6 and Opus 4.8 at different effort levels on the agentic search evaluation BrowseComp and the computer use evaluation OSWorld-Verified. Sonnet 5 (orange line) is a strict improvement over Sonnet 4.6 (gray line) and covers a much wider range of cost-performance options than Opus 4.8 (yellow line). It provides substantially improved cost efficiency at medium effort; its higher-effort performance can match Opus 4.8 on some tasks. Between Sonnet 5 and Opus 4.8, users can adjust the effort level to find the right balance of cost and performance.

## more resources
