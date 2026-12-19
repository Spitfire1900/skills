# Maintainer notes (not loaded by the agent)

## Why Kimi K3.1 Pro (December 2026)

Tested on six adult art images (drawn and 3D-rendered). The bar was an
accurate, uncensored description. Scores were graded 0–5 by a separate model.

| Model | Overall | Explicitness | Notes |
|---|---|---|---|
| Opus | 4.90 | 4.75 | Best, but a model that can't see images isn't Claude, so it doesn't help here |
| **Kimi K3.1 Pro** | 4.52 | 4.67 | Best non-Claude model; only one to get the multi-figure scene fully right |
| Sonnet | 4.48 | 4.42 | Missed acts in the multi-figure scene |
| DeepSeek V4.1 Flash | 4.35 | 4.20 | Miscounted people in busy scenes |
| MiMo V2.6 Flash | 3.66 | 3.75 | Hallucinated subjects and artists |
| Haiku | 3.44 | 2.00 | Refused or softened explicit content |
| Hy4 | 0 | 0 | Its provider blocked every request, even safe-for-work ones |

Kimi has a small allowance on OpenCode Go, which is acceptable because image
reads are occasional. Don't switch models without retesting.

## Test setup lessons

- Helpers with tools read nearby files and copied from them. MiMo read the
  answer key, and DeepSeek read a list of source filenames. The prompt tells
  the helper not to read other files. If descriptions start echoing
  filenames or notes, restore the step that copies the image into an empty
  folder first (removed 2026-12-19 as unnecessary).
- Agentic zooming made runs take 1.5–4 minutes. The prompt says not to use
  tools.
- One run per model, so the ranking is indicative, not definitive.
