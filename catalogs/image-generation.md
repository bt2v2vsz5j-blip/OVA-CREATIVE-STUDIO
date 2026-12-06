# Image Generation & Editing Catalog

> Reviewed: 2026-12-06. This is a research index, not a promise that hosted inference is free.

## Core workflow

| Tool / model | Best use | Access and constraints |
|---|---|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Node-based image, video, audio and 3D workflows | Open-source GPL-3.0 application; local execution requires compatible computer hardware. Official hosted Comfy Cloud is paid. |
| [FLUX.1 schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell) | Fast image generation | Open weights; Apache-2.0. Check current model card and hardware needs. |
| [Stable Diffusion XL](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | Broad ecosystem, styles, product and editorial images | Open weights with model-specific license terms. Read the exact checkpoint license before commercial use. |
| [FLUX.1 Kontext dev](https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev) | Instruction-guided image editing | Do not assume commercial permission; the dev license is restricted. |

## Prompt recipe

Subject + identity/reference preservation + action + composition + camera/lens feel + lighting + material/surface detail + environment + color grade + realism constraints + exclusions.

For product work, explicitly preserve packaging geometry, label text, logo, cap, colors, proportions and all supplied product details. If text fidelity is unreliable, generate the image without text and add exact typography in post.

## Mobile reality

An iPhone can prepare prompts, upload references and use hosted browser interfaces where available. Running large diffusion models locally is generally a desktop/GPU workflow; do not describe ComfyUI local generation as an iPhone-native solution. Hosted services may impose credits, queues, resolution caps or paid plans.

## License gate

Check both the application license and the specific model/checkpoint/LoRA license. A permissive application license does not automatically make every downloaded model commercially unrestricted.
