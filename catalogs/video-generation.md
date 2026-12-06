# Video Generation Catalog

> Reviewed: 2026-12-06. Model weights, inference hosting and application software have separate terms and costs.

## Open-weight research routes

| Model / project | Typical use | Important note |
|---|---|---|
| [Wan2.1](https://github.com/Wan-Video/Wan2.1) | Text-to-video, image-to-video and video editing workflows | Official repository lists Apache-2.0. Check the exact checkpoint and current model-card terms. Large variants need substantial compute; the 1.3B route is lighter but still not an iPhone-local workflow. |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | Newer video generation workflows | Verify the exact variant, checkpoint license, VRAM and current ComfyUI workflow before recommending it. |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | High-quality open video research and generation | Tencent community license applies; read territory and commercial restrictions before use. |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | Faster video generation experiments | Distinguish the older LTX-Video project from newer LTX-2 releases; do not transfer one release's license to another. |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Reusable visual node workflows for image/video/audio | Local execution is desktop-oriented; hosted cloud usage may be paid. |

## Production method

1. Lock a visual reference for the subject, set, lighting and palette.
2. Create a shot list; generate short clips per shot rather than one long prompt.
3. Keep each shot's subject description and visual continuity block consistent.
4. Use image-to-video when exact product appearance matters more than free-form text-to-video.
5. Generate clean footage without embedded titles where possible; add typography in editing.
6. Assemble clips, sound design, music, voice, grade and final titles in an editor.

## Cinematic shot prompt structure

[Subject and reference lock]. [Single clear action]. [Shot size and angle]. [Lens character]. [Camera movement and speed]. [Lighting motivation]. [Materials and physical details]. [Environment and atmosphere]. [Temporal behavior]. [Continuity constraints]. [Negative constraints].

Avoid asking a short clip to perform many unrelated actions. One shot should communicate one principal action.

## Mobile-only warning

Most high-quality open video models are not practical to run on an iPhone. Use the phone for briefing, prompt writing, reference preparation, review and editing; use a hosted inference service only after checking its current free quota, export limits, privacy policy and commercial terms. No hosted service is described here as unlimited or guaranteed free.
