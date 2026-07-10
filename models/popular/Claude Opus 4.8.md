---
tags:
  - LargeLanguageModel
Name:
  - Claude Opus 4.8
Model Family:
  - "[[../collection/Claude Opus|Claude Opus]]"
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
Initial Release Date: 2026-05-28
Release Date: 2026-05-28
Release News URL:
  - "[Introducing Claude Opus 4.8  ](https://www.anthropic.com/news/claude-opus-4-8)"
  - "[Introducing Claude Opus 4.8 : r/ClaudeAI ](https://www.reddit.com/r/ClaudeAI/comments/1tq99mu/introducing_claude_opus_48/)"
  - "[What's new in Claude Opus 4.8 - Claude Platform ](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-8)"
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
Output Price(/1M): 25
Pricing URL:
  - https://platform.claude.com/docs/en/about-claude/pricing
  - https://openrouter.ai/anthropic/claude-opus-4.8
Retirement Date: 2027-05-28
Alternative Models:
  - "[[./Claude Fable 5|Claude Fable 5]]"
  - "[[./Claude Opus 4.7|Claude Opus 4.7]]"
  - "[[./GPT-5.5|GPT-5.5]]"
  - "[[./GLM-5.2|GLM-5.2]]"
  - "[[./Kimi K2.6|Kimi K2.6]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date: 2026-01-01
Logo: "[[../../attachments/icon-llm/claude-color.svg|Claude]]"
---

Claude Opus 4.8 is built on Opus 4.7 with sharper judgment, more honesty about its own progress, and the ability to work independently for longer than its predecessors. Available today for the same price.

###  Mid-conversation system messages

Claude Opus 4.8 accepts  `role: "system"`  messages immediately after a user turn in the  `messages`  array (subject to [placement rules](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages#limitations)). This lets you append updated instructions later in a long-running conversation without restating the full system prompt. Updating instructions this way preserves [prompt cache](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) hits on the earlier turns and reduces input cost on agentic loops. No beta header is required. See [Mid-conversation system messages](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages) for usage details.

###  Refusal stop details

The  `stop_details`  object on refusal responses (available since Claude Opus 4.7) is now publicly documented. When Claude declines to complete a request, this object describes the category of refusal, in addition to the existing  `refusal`  stop reason. Your application can use it to tell apart different classes of declined request and route the user to the right next step. No beta header is required. See [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#refusal-response) for the category list and [Stop reasons and fallback](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons) for handling guidance.

###  Effort defaults

The [effort parameter](https://platform.claude.com/docs/en/build-with-claude/effort) default on Claude Opus 4.8 is  `high`  on all surfaces, including the Claude API and Claude Code. If you set effort explicitly today, your setting is unchanged. See [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) for per-level guidance.

###  Fast mode

[Fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode) is now available for Claude Opus 4.8 as a research preview on the Claude API. Set  `speed: "fast"`  with the  `fast-mode-2026-02-01`  beta header to get up to 2.5x higher output tokens per second from the same model at premium pricing. See [Fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode) for access, supported models, and pricing.

###  Lower prompt cache minimum

The minimum cacheable prompt length on Claude Opus 4.8 is 1, 024 tokens, down from 2, 048 tokens on Claude Opus 4.7. Prompts that were too short to cache on Claude Opus 4.7 can now create cache entries with no code changes. See [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#cache-limitations) for per-model minimums.

## benchmarks

## more resources
