# Tool Routing & Mobile-First Guide

## Choose the right tool class

| Task | First route | Fallback |
|---|---|---|
| Brand brief, script, storyboard, prompts | ChatGPT / Claude | Plain Markdown templates in this repository |
| Precise editable 3D scene | Blender | Browser-based 3D editor if it meets export needs |
| Node-based local image/video pipeline | ComfyUI | Hosted service after quota and privacy check |
| Product image with exact packaging | Reference-guided image editing | Shoot a real photo and composite it |
| Arabic narration | Verified Arabic TTS voice or human recording | Record on phone and clean audio |
| Arabic dialect performance | Native speaker recording | Clearly labeled approximation; never claim dialect fidelity without testing |
| Original soundtrack | Licensed music generator or original composition | Royalty-cleared library with license record |
| Arabic layout and fonts | RTL-aware design tool + verified font | Add text in post-production |
| Website/app prototype | Web stack and accessible components | Static clickable prototype with limitations stated |

## iPhone-only mode

The iPhone can handle:
- Briefing, scriptwriting, storyboards and prompt development.
- Reference collection and visual review.
- Browser-based services, if they support mobile and have an available quota.
- Voice recording, basic audio review and mobile editing.
- GitHub repository browsing and simple file edits.

Do not promise local execution of Blender, ComfyUI or large diffusion/video checkpoints on an iPhone. These generally require a desktop computer or a remote GPU. A remote GPU may be free only within a limited trial/quota, or may be paid.

## Cost and privacy checkpoint

Before any generation or upload:
1. Identify whether it consumes credits or a subscription.
2. Confirm export resolution, watermark, queue and duration caps.
3. Check whether commercial use is allowed.
4. Check whether uploaded images, voices or client assets are retained or used for training.
5. Ask the user before any paid action, trial activation or payment method.
6. Never spend a balance without explicit approval.

## Tool selection score

Score each candidate from 1–5 for: output quality, task fit, mobile access, cost predictability, commercial rights, privacy and export quality. Disqualify tools with unclear licensing or undisclosed costs for commercial work.
