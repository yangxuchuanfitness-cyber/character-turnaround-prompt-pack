# Character Turnaround Sheet & OC Consistency Prompt Pack

A production-ready prompt library for **indie game developers, 3D modelers (Blender / ZBrush / Maya), comic/webtoon artists, and AI short-drama creators** who need consistent characters without training a custom LoRA.

- **1-Click 4-View Character Turnaround Generator:** [Pixmint Character Turnaround Sheet](https://pixmint.ai/character-turnaround-sheet)
- **Consistent Character + 6 Matching Scenes:** [Pixmint Consistent Character](https://pixmint.ai/consistent-character)
- **Multi-Reference Iterative Workbench (up to 16 refs + 20 Cloud Character Slots):** [Pixmint Image-to-Image](https://pixmint.ai/image-to-image)

---

## Why This Pack Exists

Generating one great character image is easy; keeping **the exact same character** across front/side/back modeling angles, new outfits, different lighting, and two-character interaction shots is where most workflows break.

These structured prompt templates solve the 4 most common failure modes:
1. **Proportion drift across views** — solved with explicit orthogonal A-pose alignment and shared horizontal baseline anchors.
2. **Asymmetric accessory flipping** — solved by declaring left/right details explicitly (e.g., *shoulder pauldron on left shoulder only*).
3. **"Cousin effect" face drift during scene swaps** — solved by pinning the original character reference and locking facial geometry + hair silhouette.
4. **Two-character identity blending** — solved by assigning strict spatial roles (`Image 1 = Character A on left`, `Image 2 = Character B on right`).

---

## Included Templates

- [`prompts/turnaround-sheets.md`](./prompts/turnaround-sheets.md) — 4-view orthogonal turnaround sheets (Front, Side, Back, 3/4) for:
  - Realistic human / live-action cast
  - Anime / webtoon original characters (OCs)
  - 3D game mascots & stylized vinyl figures
  - Non-human game creatures & mecha units
- [`prompts/multi-scene-and-group.md`](./prompts/multi-scene-and-group.md) — Consistent character continuation prompts for:
  - Outfit swaps while keeping exact face & body proportions
  - 6-panel facial expression sheets
  - Two-character interaction / short-drama framing without identity bleed
  - Scene lighting shifts ready for Image-to-Video animation

---

## Recommended Workflow (Zero LoRA Training)

1. **Create or upload 1 clean hero reference** (neutral pose, clear face & outfit silhouette).
2. **Generate a 4-View Turnaround Sheet** ([pixmint.ai/character-turnaround-sheet](https://pixmint.ai/character-turnaround-sheet)) to lock front, side, back, and 3/4 proportions.
3. **Save the character to your reusable library** and pin it (`📌`) while iterating scenes, outfits, or expressions in [Pixmint Image-to-Image](https://pixmint.ai/image-to-image).
4. **Animate winning keyframes directly** in [Pixmint Image-to-Video](https://pixmint.ai/image-to-video) (HappyWan 45s / MiniMax H3 2K / Seedance 2.5).

## Related Open Benchmarks

- **Pixmint (pixmint.ai):** Multi-model AI image & video workspace — https://pixmint.ai
- **AI Image Editor Face-Preservation Benchmark (108 Single-Run Edits):** https://github.com/yangxuchuanfitness-cyber/ai-image-editor-likeness-benchmark
- **AI Video Model Benchmarks & Capabilities Matrix (2026):** https://github.com/yangxuchuanfitness-cyber/ai-video-model-benchmarks-2026

## License

MIT
