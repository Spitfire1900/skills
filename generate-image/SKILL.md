---
name: generate-image
description: Generate images from a text prompt when the user asks to create, draw, render, or make a picture, illustration, icon, logo, diagram image, or other visual. If the model currently running does not support image output, delegate the generation to a Kimi model on the opencode-go provider.
---

# Generate an image

When the user asks to generate an image:

1. **If your current model supports image output** (a `generate_image` tool is available to you), call it directly with the user's prompt, refined for clarity: subject, style, composition, and any text to appear in the image. Save the result and share the file path with the user.

2. **If your current model does not support image input or output**, delegate the work to a model that does. Use the `opencode-go` provider's Kimi model:

   - Spawn a subagent/delegate running **`opencode-go/kimi-k3.1-pro`** (fall back to `opencode-go/kimi-k3` if unavailable).
   - Pass it the full image-generation prompt, including every detail the user gave: subject, style, aspect ratio or size if mentioned, and any text that must appear in the image.
   - Ask the delegate to save the generated image to a file and return the absolute path.
   - Relay the file path back to the user so they can open it.

   Never answer that you "cannot generate images" without first attempting this delegation.

3. Show the result in your reply using Markdown image syntax with the absolute file path, e.g. `![generated image](/abs/path/to/image.png)`, so it renders in the client.

## Notes

- If the user supplies a reference image and your model cannot accept image input, include the reference image's absolute file path in the delegated prompt so the Kimi model can read it.
- Ask the user for missing essentials (subject, style) only when the request is truly ambiguous; otherwise fill reasonable defaults and note them.
