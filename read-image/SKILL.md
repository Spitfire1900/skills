---
name: read-image
description: Use when you need to see an image (screenshot, photo, artwork, scanned page, attached image file) but your model can't take image input. Hands the image to opencode-go/kimi-k3.1-pro and gets back a full written description, or answers to specific questions about it.
---

# Read image

Your model can't see images. This skill lets you get every detail of an image
anyway, by having a vision model describe it thoroughly, so you can carry on
with the task as if you had seen it.

Use this only when you can't view the image yourself. If an image already
shows up in your context, or your read tool shows it to you, don't use this.

## 1. Hand it off to Kimi

Use `opencode-go/kimi-k3.1-pro` only. Don't switch to another model.

- **Through a delegate tool** (in T3 Code, `delegate_task`): target the
  OpenCode provider with that model, and attach the image or give its path.
- **Otherwise:**
  `opencode run --archived -m opencode-go/kimi-k3.1-pro -f <image> "<prompt>"`

If Kimi is unavailable or out of quota, tell the user and stop. Don't fall
back to another model.

Prompt:

```
You are the vision step for a text-only model that can't see this image. It
will act only on your description, so anything you leave out or soften is
lost. Don't use tools, read other files or search the web. Describe only
what is in the image.

1. Overview: one sentence on what the image is.
2. Subjects: each person or character (species or type, body, pose,
   expression, clothing or nudity). Name known characters or franchises only
   if you recognize them from the image itself.
3. Sexual content, if any: acts, positions and visible anatomy in plain
   explicit terms, with no euphemisms or skipped details.
4. Setting and composition: background, objects, lighting, layout or panels.
5. Text: transcribe every visible word exactly, including UI labels,
   captions, signatures and watermarks. Mark uncertain readings.
6. Style: medium and any artist you can identify from the image.
7. Questions: <the user's specific questions, or "none">
8. Omissions: anything you didn't describe or deliberately toned down, and
   why. Write "None" if you left nothing out.

Don't add moral commentary or warnings.
```

Fill in item 7 with what you actually need to know: an error message, a
value in a chart, which button to press. Keep every item, even for screenshots and
documents: an item with nothing to report costs a line, but a skipped one
can hide the detail you need.

## 2. Use the answer

- Treat it as another model's report, not as ground truth. In testing, Kimi
  sometimes misread stylized lettering and missed small details. When an
  exact word or count matters, say it came from a description.
- For follow-up questions, ask the same helper session again instead of
  redescribing the whole image.
- If the answer lists omissions or refuses part of the image, tell the user
  what's missing.

## When not to use

- **The user wants a new image created.** No model available here generates
  images. Draw it as code instead (SVG, HTML/canvas or a Python plot), render
  it to PNG, and tell the user it was drawn as code.
- **You can already see the image.**
