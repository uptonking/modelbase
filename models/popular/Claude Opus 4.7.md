---
tags:
  - LargeLanguageModel
Name:
  - Claude Opus 4.7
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
Initial Release Date: 2026-04-16
Release Date: 2026-04-16
Release News URL:
  - "[Introducing Claude Opus 4.7 ](https://www.anthropic.com/news/claude-opus-4-7)"
  - "[Introducing Claude Opus 4.7, our most capable Opus model yet. : r/ClaudeAI ](https://www.reddit.com/r/ClaudeAI/comments/1sn57af/introducing_claude_opus_47_our_most_capable_opus/)"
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
  - https://openrouter.ai/anthropic/claude-opus-4.7
Retirement Date: 2027-04-16
Alternative Models:
  - "[[./Claude Opus 4.8|Claude Opus 4.8]]"
  - "[[./GPT-5.5|GPT-5.5]]"
  - "[[./GLM-5.2|GLM-5.2]]"
  - "[[./Kimi K2.6|Kimi K2.6]]"
Language Support:
Q4 or 4bit Quant Size:
Knowledge Cut-off Date: 2026-01-01
Logo: "[[../../attachments/icon-llm/claude-color.svg|Claude]]"
---

Opus 4.7 is a notable improvement on Opus 4.6 in advanced software engineering, with particular gains on the most difficult tasks. Users report being able to hand off their hardest coding work—the kind that previously needed close supervision—to Opus 4.7 with confidence. Opus 4.7 handles complex, long-running tasks with rigor and consistency, pays precise attention to instructions, and devises ways to verify its own outputs before reporting back.

The model also has substantially better vision: it can see images in greater resolution. It’s more tasteful and creative when completing professional tasks, producing higher-quality interfaces, slides, and docs. 

Below are some highlights and notes from our early testing of Opus 4.7:
- _Instruction following_. Opus 4.7 is substantially better at following instructions. Interestingly, this means that prompts written for earlier models can sometimes now produce unexpected results: where previous models interpreted instructions loosely or skipped parts entirely, Opus 4.7 takes the instructions literally. Users should re-tune their prompts and harnesses accordingly.
- _Improved multimodal support_. Opus 4.7 has better vision for high-resolution images: it can accept images up to 2, 576 pixels on the long edge (~3.75 megapixels), more than three times as many as prior Claude models. This opens up a wealth of multimodal uses that depend on fine visual detail: computer-use agents reading dense screenshots, data extractions from complex diagrams, and work that needs pixel-perfect references.1
- _Real-world work_. As well as its state-of-the-art score on the Finance Agent evaluation (see table above), our internal testing showed Opus 4.7 to be a more effective finance analyst than Opus 4.6, producing rigorous analyses and models, more professional presentations, and tighter integration across tasks. Opus 4.7 is also state-of-the-art on [GDPval-AA](https://artificialanalysis.ai/evaluations/gdpval-aa), a third-party evaluation of economically valuable knowledge work across finance, legal, and other domains.
- _Memory_. Opus 4.7 is better at using file system-based memory. It remembers important notes across long, multi-session work, and uses them to move on to new tasks that, as a result, need less up-front context.

## benchmarks

## more resources
