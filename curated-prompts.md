# Curated H3 Prompts — the most reusable of the 1K set

Full prompt text for the curated highlights, with commentary on *why* each works. All samples credit the original dataset: [ostris/minimax_h3_1k](https://huggingface.co/datasets/ostris/minimax_h3_1k).

---

## 1. Rooftop heist — live-action action with dialogue

**Description**
```
[Shot 1] Live-action, modern cinematic film with anamorphic flares and rain-slick night textures, a handheld tracking shot follows two thieves sprinting across a wet rooftop, satchels of stolen bearer bonds bouncing on their backs. The wiry East Asian woman in a black windbreaker (S1), her voice sharp, breathless, and quick-paced, vaults an air duct and shouts: <d>[English] Don't slow down — jump!</d> Her partner, a stocky bearded Black man in his forties, hurdles a vent pipe and clips a stack of paint cans that clatter away behind them. [Shot 2] …
```
**Soundscape**: Pounding footsteps on wet tar, steady rain patter, distant police sirens, paint cans clattering, ragged breathing, two heavy landing grunts, gravel scattering, a burst of pigeon wingbeats.
**Music**: Staccato string ostinato over taiko-style drums at fast tempo, rising dynamics with a crescendo hit on the landing.

**Why it's valuable** — the model recipe for a gripping action sequence in ~4 lines:
- medium + grade up front (`anamorphic flares`, `rain-slick night`),
- explicit camera move (`handheld tracking shot`),
- dialogue wrapped in `<d>[English] …</d>` with a voice direction (`sharp, breathless, quick-paced`),
- concrete sound objects (`paint cans clattering`, `pigeon wingbeats`).

---

## 2. Film-noir office break-in — black-and-white 35mm period piece

**Description**
```
[Shot 1] Shot on 35mm black-and-white film, dense grain, hard scratches raking the frame, deep shadow crush, and an occasional exposure flicker typical of a dupe print, in a cramped office lit only by the amber glow of a desk lamp. A middle-aged white woman in a belted trench coat and slouch hat bursts through a frosted-glass office door, snatches a manila dossier off the desk, and shoves a tall filing cabinet crashing over to block the doorway behind her. Venetian-blind shadows rake across her face as she wrenches open the sash window, swings her legs over the sill, and drops onto the iron fire escape. The camera trucks right…
```
**Soundscape**: Door glass rattling, papers sliding across a desk, a filing cabinet slamming to the floorboards, a window sash screeching, iron fire-escape steps clanging, street steam hissing, a distant foghorn.
**Music**: Solo muted trumpet, slow tempo, a single sustained low note under the voiceover, a soft cymbal roll.

**Why it's valuable** — shows H3 honoring *period texture*: film stock, grain, scratches, and `dupe print` exposure flicker all get realized. The soundscape is a masterclass in diegetic specificity (street steam, foghorn) that sells the era without a single word of "noir".

---

## 3. Mech through glass — 2D action-anime

**Description**
```
[Shot 1] 2D-animated in action-anime style with dynamic speed lines, sharp cel shading, and hard impact-frame poses, a towering humanoid mech crashes shoulder-first through the glass curtain wall of a corporate tower, shards exploding outward in slow-motion glints…
```
**Soundscape**: Glass shattering and raining down, metal groaning and buckling, a deep hydraulic servo whine, cockpit alarms blaring, the percussive thud of heavy footfalls on concrete.
**Music**: Layered brass fanfare over pounding orchestral percussion, fast tempo, loud dynamics.

**Why it's valuable** — anime specifics that H3 executes well: `speed lines`, `cel shading`, `impact-frame poses`. The music field leans *hard* (brass + percussion, `loud dynamics`) and the result holds together — a good template for stylized action.

---

## 4. Space mining foreman — sci-fi, low-gravity

**Description**
```
[Shot 1] Live-action, cinematic, harsh work-light glare cutting across a cracked viewport that reveals the black void beyond, an Australian-accented mining foreman in her forties (no ID, non-vocalizing) pulls herself along a handrail in zero-g, dust motes hanging in the light…
```
**Soundscape**: Rock and metal debris clattering and tumbling in low gravity, atmosphere hissing sharply through a hull breach, a sealand of muffled industrial hums.
**Music**: N/A

**Why it's valuable** — a `(non-vocalizing)` character note is unusual and demonstrates how H3 handles characters that *don't* speak. The zero-g physics read well, and `music: N/A` proves that the soundscape alone can carry a scene.

---

## 5. Late-night variety comedian — 1970s broadcast

**Description**
```
[Shot 1] Live-action, warm-toned 1970s variety-style late-night broadcast with a curtained stage backdrop, a slim comedian in a wide-lapel suit (S1) strides to center stage carrying an oversized fake microphone prop…
```
**Soundscape**: Audience laughter swelling into applause and whistling, the stage floor creaking under S1's dropped knee, the prop microphone crackling with feedback.
**Music**: N/A

**Why it's valuable** — period broadcast styling (`curtained stage backdrop`, `wide-lapel suit`) plus audience-as-soundscape. A strong template for comedy/performance clips where dialogue timing is the make-or-break.

---

## 6. True-crime reenactment — found-footage grade

**Description**
```
[Shot 1] Live-action true-crime reenactment, desaturated blue-grey color grade with harsh raking side-lighting and heavy film grain, on-screen text reading "CASE FILE #4471 — DRAMATIC RECONSTRUCTION", a detective in a rumpled trench coat slides a folded note across an interview table…
```
**Soundscape**: Wind rattling hedge branches, the screwdriver scraping metal and the door frame shuddering in its track, a floodlight's mechanical hum.
**Music**: Low sustained cello drone under a slow single-note piano pulse, swelling on the cut.

**Why it's valuable** — demonstrates **diegetic on-screen text** (`CASE FILE #4471 — DRAMATIC RECONSTRUCTION`), a hard-to-get-right effect. The `desaturated blue-grey grade` + `raking side-light` combo is a repeatable mood recipe.

---

## 7. Projection-mapped cathedral — light as subject

**Description**
```
[Shot 1] Live-action night footage, a Gothic cathedral facade lit by large-scale projection mapping, animated stained-glass patterns bloom and shatter into cascades of painted light that ripple down the stonework…
```
**Soundscape**: A crowd's murmured awe rising into scattered applause, guitar strings buzzing under strummed chords, phone shutter clicks.
**Music**: N/A

**Why it's valuable** — *light itself* as the protagonist. The prompt leans entirely on texture and motion (`bloom and shatter`, `ripple down the stonework`) rather than characters or plot, making it a great reference for pure-visual-clip prompting.

---

## 8. Webcam gaming room — amateur smartphone vibe

**Description**
```
[Shot 1] Grainy webcam footage, slightly compressed with a soft blown-out ring-light glow, in a cluttered teenage bedroom lined with gaming posters a lanky seventeen-year-old boy in a rumpled hoodie stares at a screen…
```
**Soundscape**: Tissue paper crinkling, comic books thudding onto a carpeted floor, a chair creaking under shifting weight, a wet congestion noise.
**Music**: N/A

**Why it's valuable** — `grainy webcam footage, slightly compressed` is a *format instruction* that H3 honors (unlike generic "amateur" wording). The foley list (`tissue paper crinkling`, `comic books thudding`) is exactly the kind of mundane specificity that makes clips feel real.

---

## 9. Desert motorcycle courier — western, live-action

**Description**
```
[Shot 1] Live-action, cinematic, sun-bleached desaturated grade with dust haze hanging low over open desert highway, an Indigenous American courier in his thirties leans low over a dirt-caked motorcycle, a locked case bungeed to the rear rack, weaving between potholes as two riders in leather and bandanas close from behind, one drawing a length of chain and swinging it toward his rear wheel. A woman's voice, clipped and urgent, says in an off-screen voiceover…
```
**Soundscape**: engine growl, dust and gravel spitting, chain clinking against the spokes, wind shear over the helmet.
**Music**: N/A

**Why it's valuable** — a pursuit scene built from *physical detail* (locked case, rear wheel, potholes) rather than stakes words, with an off-screen voiceover handled as `clipped and urgent`. Strong template for chase/road sequences.

---

## 10. Smartphone trampoline — amateur POV

**Description**
```
[Shot 1] Grainy amateur smartphone video, held vertically in a suburban backyard at dusk, a preteen Black girl in shorts and a tank top bounces high on a trampoline, gains momentum, and snaps into a backflip…
```
**Soundscape**: Trampoline springs creaking and twanging under repeated bounces, fabric snapping taut, bare feet slapping the mat, overlapped laughter.
**Music**: N/A

**Why it's valuable** — **vertical format** as an explicit prompt element, plus `held vertically` communicating phone POV. The spring/creak foley is a flawless match for the visuals. A template for casual, social-platform-style clips.

---

*All 1,000 clips with per-clip filters (style, subject, dialogue, music) live at the [interactive atlas](https://neta.art/use-cases/en/h3-1000-prompt-list).*
