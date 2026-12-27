# Character Turnaround Sheet & OC Consistency Prompt Pack

A collection of prompt templates for **indie game developers, 3D modelers (Blender / ZBrush / Maya), comic/webtoon artists, and AI short-drama creators** who need consistent characters without training a custom LoRA.

The eight templates below describe intended edits. The linked Pixmint examples use their own prompts. This pack has no recorded model-by-model test results.

- **Four angles on one sheet** — [Pixmint Character Turnaround Sheet](https://pixmint.ai/character-turnaround-sheet)
- **One character across scenes** — [Pixmint Consistent Character](https://pixmint.ai/consistent-character)
- **Combine references for people, clothing or settings** — [Pixmint Image-to-Image](https://pixmint.ai/image-to-image)

---

## Why This Pack Exists

Check these four details against the original before using a result.

1. **Proportions across views** — compare head height, shoulder position and the line under the feet.
2. **Asymmetric accessories** — specify the character’s own left or right and check each angle.
3. **Face drift across scenes** — compare facial features and hair against the same reference each time.
4. **Two-character scenes** — assign each reference a position (Image 1 on the left, Image 2 on the right), then check that each person kept their own features.

---

## Included Templates

- [`prompts/turnaround-sheets.md`](./prompts/turnaround-sheets.md) — four views in template order (front, three-quarter, side, back) for
  - Anime / webtoon original characters (OCs)
  - 3D game characters
  - Realistic human / live-action cast
  - Non-human game creatures and mascots
- [`prompts/multi-scene-and-group.md`](./prompts/multi-scene-and-group.md) — scene and expression prompts for
  - 6-panel facial expression sheets
  - Outfit swaps with a reference garment or a written description
  - Two-character interaction with separate references
  - A storyboard keyframe for image-to-video

---

## Recommended Workflow (Zero LoRA Training)

1. **Create or upload 1 clean hero reference** (neutral pose, clear face & outfit silhouette).
2. **Generate a 4-View Turnaround Sheet** ([pixmint.ai/character-turnaround-sheet](https://pixmint.ai/character-turnaround-sheet)) to compare the four angles. Check for changes in pose and clothing.
3. **Reuse the same reference** for each edit. For a two-person scene, give each image a distinct role in [Pixmint Image-to-Image](https://pixmint.ai/image-to-image).
4. **Choose a keyframe** and describe one movement in [Pixmint Image-to-Video](https://pixmint.ai/image-to-video).

## Related Open Benchmarks

- **Pixmint (pixmint.ai):** Multi-model AI image & video workspace — https://pixmint.ai
- **AI Image Editor Face-Preservation Benchmark (108 requests, 107 images):** https://github.com/yangxuchuanfitness-cyber/ai-image-editor-likeness-benchmark
- **AI Video Model Benchmarks & Capabilities Matrix (2026):** https://github.com/yangxuchuanfitness-cyber/ai-video-model-benchmarks-2026

## License

MIT
