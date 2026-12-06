# 3D, Assets & Arabic Typography

## 3D creation

- [Blender](https://www.blender.org/) — free and open-source 3D suite for modeling, rigging, animation, simulation, rendering, compositing and video editing. Software is free; capable hardware and production time are not.
- [Poly Haven](https://polyhaven.com/) — HDRIs, textures and 3D models released under CC0. The asset license permits commercial use without attribution; the website logo is not included in that permission.
- [Blender Manual](https://docs.blender.org/manual/en/latest/) — official documentation.

## 3D pipeline

Brief → blockout → topology/modeling → UVs → PBR materials → lighting → camera → animation/rig → simulation → render → compositing → grade → delivery.

For product advertising, prioritize accurate silhouette, scale, label placement, surface roughness, reflections and contact shadows. A generated still is not an editable Blender scene.

## Arabic fonts

- [Google Fonts](https://fonts.google.com/) — discover Arabic-capable families; verify each font's language coverage and license page.
- [Google Fonts repository](https://github.com/google/fonts) — font files and per-family license files.
- Prefer families with explicit Arabic support and test actual glyph shaping, not only the font preview.

## Arabic typography QA

Check:
- RTL paragraph and mixed Arabic/Latin layout.
- Correct joining and ligatures.
- Hamza, dots, taa marbuta, yaa/alif maqsura and diacritics.
- Numerals and punctuation.
- Line breaks, kashida and font fallback.
- Readability at mobile sizes.

Do not reverse Arabic text manually. Use a proper shaping engine and RTL layout. Generated image text should be treated as unreliable until proofread.
