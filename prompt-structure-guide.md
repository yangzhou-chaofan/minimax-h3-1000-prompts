# How to write a MiniMax H3 prompt — anatomy guide

Built from analyzing the 1,000 samples in [ostris/minimax_h3_1k](https://huggingface.co/datasets/ostris/minimax_h3_1k). Each H3 prompt is a JSON record with three fields.

## The 3 fields

### 1. `integrated_multimodal_description` — the visual brain

The bulk of the prompt. Two core elements:

**a) Medium + grade header.** The first phrase almost always names the medium and the visual treatment:

- `Live-action, modern cinematic film with anamorphic flares and rain-slick night textures`
- `Shot on 35mm black-and-white film, dense grain, hard scratches raking the frame`
- `2D-animated in action-anime style with dynamic speed lines, sharp cel shading`
- `Grainy webcam footage, slightly compressed with a soft blown-out ring-light glow`

This header is the strongest lever on the whole generation. Changing it swaps the entire look.

**b) Shot-by-shot action.** Scenes are decomposed as `[Shot 1]`, `[Shot 2]`, … each describing:
- **camera move** — `handheld tracking shot`, `camera trucks right`, `wide-angle and slightly fisheyed`
- **subject + action** — named characters (`S1`), what they do, in physical terms (`vaults an air duct`, `shoves a tall filing cabinet crashing over`)
- **environment details** — `wet rooftop`, `cracked viewport`, `curtained stage backdrop`
- **dialogue** — wrapped as `<d>[English] text</d>`, often with a delivery note (`her voice sharp, breathless, and quick-paced`)

### 2. `overall_soundscape` — the diegetic sound design

A comma-chain of concrete sound *objects*, never abstractions:

```
Pounding footsteps on wet tar, steady rain patter, distant police sirens,
paint cans clattering, ragged breathing, two heavy landing grunts, gravel scattering,
a burst of pigeon wingbeats.
```

The pattern: **source + action** (`footsteps on wet tar`), stacked 6–10 deep. H3 turns this into surprisingly specific foley.

### 3. `non_diegetic_music` — the score

Either a concrete musical direction or `N/A`:

```
Staccato string ostinato over taiko-style drums at fast tempo, rising dynamics with a crescendo hit on the landing.
```

`N/A` is a deliberate choice, not an omission — many of the strongest clips are carried by the soundscape alone.

## Recurring patterns (the "rules" extracted)

1. **Front-load the medium and grade** — the first 10 words decide the film.
2. **Name the camera move** — H3 follows `handheld tracking`, `trucks right`, `fisheye` reliably.
3. **Physical actions over emotional words** — `shoves the cabinet crashing over` beats `she panics`.
4. **Dialogue in `<d>[lang] …</d>` with a delivery note** — sync and tone both improve.
5. **Sound = concrete sources, comma-chained** — `cigarette lighter clicking`, `hat brim crumpling`; never `tense music`.
6. **Use `N/A` music when soundscape carries the scene**.
7. **Format instructions are first-class** — `held vertically`, `slightly compressed`, `on-screen text reading "…"` all get honored.
8. **Characters can be non-vocalizing** — `(no ID, non-vocalizing)` is respected.

## A fill-in-the-blank template

```
integrated_multimodal_description:
[Shot 1] <MEDIUM + GRADE>, <CAMERA MOVE>, <SUBJECT> <PHYSICAL ACTION>,
<ENVIRONMENT DETAILS>. <S2> says: <d>[LANG] <DIALOGUE></d>. [Shot 2] …
overall_soundscape:
<SOURCE1 + ACTION>, <SOURCE2 + ACTION>, <SOURCE3 + ACTION>, …
non_diegetic_music:
<CONCRETE MUSICAL DIRECTION>  |  N/A
```

---

*See [curated-prompts.md](curated-prompts.md) for worked examples, or browse all 1,000 clips at the [interactive atlas](https://neta.art/use-cases/en/h3-1000-prompt-list).*
