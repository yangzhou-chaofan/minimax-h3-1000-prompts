# MiniMax H3 — 1,000-Prompt Curation

[![Interactive Atlas](https://img.shields.io/badge/Interactive%20Atlas-1%2C000%20clips%20%E2%80%94%20every%20prompt%20%E2%80%94%20every%20style-neta.art-blue)](https://neta.art/use-cases/en/h3-1000-prompt-list)

> ## 🌟 Outstanding: browse the interactive atlas
>
> **All 1,000 clips — every prompt, every style, every filter — at**
> **[neta.art H3 1000 Prompt List](https://neta.art/use-cases/en/h3-1000-prompt-list)**
>
> Filter by shooting style and subject, flip per-clip prompt / soundscape / music / aspect-ratio / dialogue metadata, and generate or download any clip in one click.

![Interactive atlas — browse and filter all 1,000 H3 clips](assets/atlas-browse.png)

![Single-clip detail card — full prompt, soundscape and music](assets/clip-detail.png)

A curated index and analysis of the **MiniMax H3 1K prompt dataset**. This repo highlights the most reusable prompts, explains H3's 3-field prompt structure, compares H3 against other video models, and points to an interactive atlas of all 1,000 clips.

> **Dataset credit:** the original prompt/video pairs come from [ostris/minimax_h3_1k](https://huggingface.co/datasets/ostris/minimax_h3_1k) on Hugging Face — 1,000 text prompts + 768p (~0.6MP) videos generated with `minimax_h3_fl2va_pruned_int8_convrot.safetensors`, 30 steps.

---

## Why this dataset matters

`ostris/minimax_h3_1k` is the rare kind of video-prompt dataset that is **structured, reproducible, and broad**:

- **Structured:** each sample is split into three distinct fields (see below), so you can study how text maps to image, sound, and music *separately*.
- **Reproducible:** generation settings are pinned (model checkpoint, 30 steps, 768p base), so prompts are comparable across clips.
- **Broad:** 1K samples covering live-action, 2D anime, film noir, dashcam, true-crime reenactment, newsroom, gaming, music videos and more.

## The 3-field prompt structure

Every H3 sample is a JSON record with three fields. Understanding them is the single biggest lever for writing better H3 prompts.

| Field | What it controls | Example |
|---|---|---|
| `integrated_multimodal_description` | Visual scene + action + dialogue, shot by shot (`[Shot 1]`, `[Shot 2]`…) | `[Shot 1] Live-action, modern cinematic film with anamorphic flares and rain-slick night textures, a handheld tracking shot follows two thieves sprinting across a wet rooftop…` |
| `overall_soundscape` | Diegetic sound design: footsteps, ambience, collisions | `Pounding footsteps on wet tar, steady rain patter, distant police sirens…` |
| `non_diegetic_music` | Score/music; `N/A` when absent | `Staccato string ostinato over taiko-style drums at fast tempo…` |

**Patterns that recur in the strongest prompts:**

1. **Front-load the medium and grade** — `Live-action, modern cinematic film with anamorphic flares…`, `Shot on 35mm black-and-white film, dense grain…`. Naming the film stock/grade anchors the whole generation.
2. **Name the camera move** — `handheld tracking shot`, `trucks right`, `wide-angle and slightly fisheyed`. H3 follows explicit camera language well.
3. **Structure dialogue as `<d>[English] …</d>`** — inline dialogue tags keep speech synced to the shot.
4. **Write soundscape as a comma-chain of concrete sources** — `footsteps`, `rain`, `sirens`, `clattering` — not abstract words like "tense".
5. **Use `N/A` for music deliberately** — many top clips are music-less; the soundscape carries them.

## Curated highlights

Hand-picked, reusable prompts with commentary — see [curated-prompts.md](curated-prompts.md).

Quick list (full prompt text + why in the file):

- **Rooftop heist (action, live-action)** — anamorphic flares + handheld tracking, dialogue-tagged. #000
- **Film-noir office break-in (black-and-white 35mm)** — period grain + chiaroscuro + diegetic sound. #120
- **Mech crashing through glass (2D action-anime)** — cel shading + impact frames + brass fanfare. #380
- **Space mining foreman (sci-fi, low-gravity)** — harsh work-light + non-vocalizing character. #040
- **Late-night variety comedian (1970s broadcast)** — curtained stage + audience reactions. #250
- **True-crime reenactment (found-footage grade)** — on-screen case-file text + raking side-light. #660
- **Projection-mapped cathedral (live event)** — light-as-subject + crowd ambience. #940
- **Webcam gaming room (amateur smartphone vibe)** — ring-light + cluttered bedroom + foley. #520
- **Desert motorcycle courier (western, live-action)** — dust haze + locked case + voiceover. (in dataset)
- **Smartphone trampoline (amateur POV)** — vertical format + spring foley. #800

## Model comparison notes

Where H3's strengths and limits show up relative to peers, based on prompt behavior across this dataset:

| Dimension | MiniMax H3 | Notes vs. Seedance / Veo / Kling |
|---|---|---|
| Prompt fidelity | **High** — follows medium/grade + camera language | Seedance is strong on style transfer; H3 tends to hold complex multi-shot scenes together better |
| Dialogue / lip-sync | Strong with `<d>[…]</d>` tags | Veo 3 is the reference for dialogue; H3 is competitive at 5–15s clips |
| Sound design | Excellent — `overall_soundscape` is genuinely diegetic | Kling has solid audio; H3's foley detail is a differentiator |
| Multi-shot continuity | Good within a single prompt | Longer coherent narratives favor H3 over single-shot models |
| Style range | Wide (noir / anime / webcam / broadcast) | Broad, though very niche visual styles still favor dedicated fine-tunes |

*These are observational notes from curating the 1K set, not a formal benchmark.*

## Roadmap

- [x] Curated highlights of the most reusable prompts
- [x] Prompt-structure guide (3-field anatomy)
- [ ] Tagged index of all 1,000 prompts by style/subject (via the [interactive atlas](https://neta.art/use-cases/en/h3-1000-prompt-list))
- [ ] Dialogue vs. music-less comparison table
- [ ] Failed-prompt autopsies (what does *not* work in H3)
- [ ] Open-source H3 vs. API H3 prompt behavior comparison

Contributions welcome — open an issue or PR.

## License

The curation and commentary in this repo are original. The underlying dataset belongs to its author (`ostris`) — please respect its terms and credit the original when reusing prompts. See [ostris/minimax_h3_1k](https://huggingface.co/datasets/ostris/minimax_h3_1k).
