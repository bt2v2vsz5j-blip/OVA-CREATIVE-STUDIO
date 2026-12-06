# Voice, Audio & Original Music Catalog

> Reviewed: 2026-12-06. Voice-model code licenses and individual voice/checkpoint licenses may differ.

## Speech generation

| Tool | What it can do | Constraints |
|---|---|---|
| [Piper TTS](https://github.com/rhasspy/piper) / maintained forks | Fast local neural text-to-speech; Arabic Jordanian voice models are listed in voice catalogs | Voice availability and quality vary. Inspect each voice's MODEL_CARD and license. Typical deployment is desktop/Linux/Raspberry Pi, not a one-tap iPhone app. |
| [F5-TTS](https://github.com/SWivid/F5-TTS) | Speech generation and voice-style conditioning research | The repository is MIT, but individual community checkpoints have their own terms. An Arabic F5-TTS Small checkpoint is listed by a community contributor; verify its model card and consent requirements. |
| [VoiceStudio repository](https://github.com/bt2v2vsz5j-blip/VoiceStudio) | User's referenced voice project | Inspect the actual repository's current features, assets, licenses and setup before claiming a voice or endpoint is available. Do not infer unlimited generation. |

## Arabic voice QA

Test each voice with:
- Arabic letters with emphatic and non-emphatic contrasts.
- Hamza forms, taa marbuta, tanween and shadda.
- Numbers, prices, dates and abbreviations.
- Long and short vowels, pauses and sentence-final intonation.
- Modern Standard Arabic and the requested dialect separately.

For Mauritanian Hassaniya, do not label a generic Arabic/Jordanian voice as Hassaniya. Require a real dialect sample or clearly state that the voice is an approximation.

## Music and sound design

Build original music from a brief rather than imitating a named copyrighted track:
- Emotion and energy curve.
- Tempo range and rhythmic density.
- Instrument palette and regional character.
- Intro, build, reveal, climax and tail.
- Space for narration and product sound effects.

Create separate musical identities for separate songs or campaigns. Avoid reusing one backing track everywhere. Confirm the generated audio license and commercial rights for the specific model/service.

## Sound layers

1. Dialogue / narration.
2. Music bed.
3. Foley tied to visible actions.
4. Environmental ambience.
5. Transitions and designed impacts.
6. Final mix: dialogue intelligibility, headroom, loudness and clean tail.

Never clone a real person's voice without clear permission. Do not upload private voice recordings to a third-party service without the user's informed approval.
