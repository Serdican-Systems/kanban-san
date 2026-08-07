# Kanban-San — Mascot Production Spec

Target style: **chibi sprite** (reference #2) — a small, square-framed chibi rendered as true pixel art, scaled up with nearest-neighbour.

This document is the complete brief. Hand it to yourself, an artist, or an image model — it is written so all three can work from it.

---

## 1. Why the current mascot has to be rebuilt, not patched

The mascot in `index.html` is inline SVG: ~30 `<rect>` elements in a `48×56` viewBox, with expressions applied by rewriting `innerHTML` on elements addressed by ID (`eyeL`, `eyeR`, `m-mouth`, `m-zzz`, `m-spark`).

That approach has a hard ceiling:

- Flat fills only. No shading ramps, no rim light, no anti-alias-free soft forms — the things that separate "programmer pixel art" from real pixel art.
- Every new pose is hand-written rectangles. A properly shaded 64×64 chibi frame is 800–1,500 filled cells. Nobody is writing that by hand, and the DOM will not enjoy it either.
- Poses are CSS transforms (`bob`, `cheer`, `dash`) applied to a static image. That reads as a sticker being moved around, not a character animating.

The replacement is a **PNG sprite atlas plus a JSON manifest**, drawn by a small JS blitter. The atlas for the entire v1 set lands around 8–14KB — smaller than the current inline SVG markup.

**One exception:** keep the `16×16` header badge as hand-coded SVG. It is genuinely small, it is the favicon, and it stays crisp at any size.

---

## 2. Canvas and proportions

| Property | Value |
|---|---|
| Cell size | **64 × 64 px** |
| Character bounding box | ~40 w × 54 h, bottom-aligned with 4px floor margin |
| Headroom reserved | 6px top — for the ahoge, jump apex, and FX overshoot |
| Head height | ~26px (**≈2.4 heads tall** — proper chibi) |
| Eye size | 4 × 5 px each, 1px specular highlight, 6px inter-pupil gap |
| Display scale | Integer only: **2× (128px)** desktop, **1× (64px)** mobile |

**No 1.5×, no 110%, no `width` in a non-multiple of 64.** The current CSS renders the mascot at `70×82` on mobile, which is a non-integer scale of `48×56` and will shred the pixel grid the moment real art goes in. Fix that in the same change.

### Silhouette rules

The character must be identifiable filled in as a single flat colour at 32px. Four features carry the silhouette and may not be softened:

1. **Ahoge** — the single hair cowlick. This is the logo.
2. **Katana held low at her right side**, tip angled back. It reads "she deletes things."
3. **Pleated skirt flare** — a hard trapezoid, not a soft bell.
4. **Asymmetric hair** — one side noticeably longer. Symmetry is what makes chibis look generic.

### Character read

Kanban-San is a **small samurai board-keeper**: attentive and warm, not hyper. Sailor-uniform silhouette says "assistant"; the katana says "she is the one who clears your backlog." Default expression is *alert and pleased*, roughly a 3 on a 10-point excitement scale. Reserve the big reactions for actual events — a mascot that is always thrilled is noise.

---

## 3. Palette — 24 colours, locked

Derived from the app's existing CSS variables so she sits *inside* the UI rather than on top of it. This is a hard limit; a frame with a 25th colour fails QA.

```
OUTLINE   OL1 #140b26   OL2 #2a1b47
SKIN      SK1 #ffe6c4   SK2 #f7cfa2   SK3 #d9a578
HAIR      HR1 #6b52a0   HR2 #4a3568   HR3 #33244d   HR4 #201435
UNIFORM   UN1 #4a3d78   UN2 #33285a   UN3 #241c42   UN4 #16102b
MINT      AC1 #a8ecd0   AC2 #7fd1ae   AC3 #4c8f75
PINK      PK1 #ff8fc6   PK2 #ff6fb5   PK3 #b83f7d
STEEL     ST1 #eaf7ff   ST2 #9fd8ff
GOLD      GD1 #ffd166   GD2 #b8873a
FX        FX1 #ffffff
```

Notes on use:

- **Outline is selective.** `OL1` on the outer silhouette only, 1px. Interior forms are separated by value, not by lines. Never pure black — `#000000` against the `#1b1030` background creates a dead hole.
- **Light direction:** single key light from **upper-left at 45°**. Two shading steps maximum on any surface.
- **Rim light is mandatory** on the upper-right edge of hair and shoulders, using `HR1` / `UN1`. The app background is very dark; without a rim she dissolves into it. This is the single highest-impact rendering decision in the spec.
- **Dithering:** permitted only on the skirt fold and the blade gradient. Nowhere else — scattered dither at 64px reads as noise.
- **The uniform moved from mint to dark plum.** Mint stays as the sailor collar and neckerchief trim (`AC1`–`AC3`) and the pink tie (`PK1`–`PK3`). A large mint mass at 64px flattens against the mint column accents; as a trim it pops.

---

## 4. Layering — the decision that makes expressions affordable

Do **not** draw one sprite per (pose × expression). That is 5 × 8 = 40 full frames, and adding one expression later costs five redraws.

Split into three stacked layers, each its own region of the atlas:

| Layer | Size | Contents |
|---|---|---|
| **BODY** | 64 × 64 | Head shape, hair (back + front), torso, arms, skirt, legs, boots, katana |
| **FACE** | 28 × 16 | Eyes, brows, mouth, blush — transparent elsewhere |
| **FX** | 64 × 64 | Sparkles, zzz, sweatdrop, slash arc, dust, exclamation — transparent elsewhere |

Rendered as three absolutely-positioned elements sharing the atlas, composited bottom-to-top.

**Alignment rule:** every BODY frame declares its own `faceAnchor: [x, y]` in the manifest — the top-left where the FACE patch is pasted. Do not assume a fixed anchor, because the cheer and slash poses tilt the head, and a face pasted at a fixed offset on a tilted head is the most obvious possible artifact.

Cost with layering: **17 body frames + 8 face patches + 6 FX** instead of 40+ full sprites. A new expression later costs one 28×16 patch.

---

## 5. Frame list — v1

### Body animations (17 frames)

| Clip | Frames | Timing | Notes |
|---|---|---|---|
| `idle` | 4 | 150ms, loop | Breathing: torso ±1px, hair tips lag 1 frame behind, ahoge ±2px. Do not simply translate the whole sprite — that is what the current CSS `bob` does and it reads as a bouncing sticker. |
| `cheer` | 6 | 80ms, once | Crouch → launch → apex (hold 2 frames) → land → settle. Squash 1px on the crouch, stretch 1px on the launch. |
| `slash_windup` | 2 | 100ms, once | Blade raised, weight shifted back, `determined` face. |
| `slash_strike` | 3 | 60ms, once | Follow-through. The **FX slash arc carries the motion**, not the body. |
| `sleep` | 2 | 700ms, loop | Slumped, slow breathe. |
| *(spare)* | — | — | Leave 2 empty cells in the atlas for `walk` in v2. |

The existing CSS `@keyframes dash` (a 140px horizontal translate) should be **kept** and layered under the new frames — she dashes to the card *and* plays `slash_windup` → `slash_strike` on arrival. Position via transform, pose via frames.

### Face patches (8)

| Name | Description |
|---|---|
| `neutral` | Default. Alert, slight upward mouth. |
| `blink` | Lids closed, 1px flat line. Fires every 3–5s over any pose. |
| `smile` | Soft mouth curve, light blush. |
| `cheer` | `^_^` closed happy eyes, open mouth, full blush. |
| `sleep` | Flat closed lids, tiny mouth. |
| `worried` | Inner brows raised, small mouth. |
| `determined` | Brows lowered, mouth flat, eye highlight sharpened to 1px. Used for slash. |
| `surprised` | Wide eyes, small round mouth. |

### FX overlays (6)

`sparkle` · `zzz` · `sweatdrop` · `slash_arc` · `dust_puff` (cheer landing) · `exclaim`

---

## 6. Atlas layout and manifest

```
assets/mascot/
  kanban-san.png          # 512 × 320 indexed PNG, 24-colour palette, no alpha except 0/255
  kanban-san.json         # frame manifest
  kanban-san.aseprite     # editable source — REQUIRED deliverable
  palette.gpl             # 24-colour palette, GIMP/Aseprite format
```

Atlas regions:

- **Rows 0–2** (`y 0–191`): BODY cells, 64×64, 8 per row, left-to-right in the order listed above.
- **Row 3** (`y 192–207`): FACE patches, 28×16, 8 across, x-stride 32.
- **Rows 4–5** (`y 224–319`): FX cells, 64×64, 6 across.

Manifest shape:

```json
{
  "cell": [64, 64],
  "faceCell": [28, 16],
  "scaleAllowed": [1, 2, 3],
  "clips": {
    "idle":         { "frames": [0,1,2,3], "durations": [150,150,150,150], "loop": true },
    "cheer":        { "frames": [4,5,6,6,7,8], "durations": [80,80,80,80,80,120], "loop": false },
    "slash_windup": { "frames": [10,11], "durations": [100,100], "loop": false },
    "slash_strike": { "frames": [12,13,14], "durations": [60,60,60], "loop": false },
    "sleep":        { "frames": [15,16], "durations": [700,700], "loop": true }
  },
  "faceAnchors": { "0": [18,16], "1": [18,16], "4": [19,18], "6": [20,14] },
  "faces": ["neutral","blink","smile","cheer","sleep","worried","determined","surprised"],
  "fx":    ["sparkle","zzz","sweatdrop","slash_arc","dust_puff","exclaim"]
}
```

Rendering: three stacked `<div>`s with `background-image: url(kanban-san.png)`, `image-rendering: pixelated`, driven by a `requestAnimationFrame` ticker that sets `background-position`. Roughly 60 lines of JS, replacing the ~35 lines of SVG mutation currently in the `mascot` object. Avoid CSS `steps()` animations — they cannot express per-frame durations or coordinate three layers.

---

## 7. Production routes

**Route A — hand-pixel in Aseprite.** Best result, full control, source you own. Realistic effort for the v1 set (17 body + 8 face + 6 FX, including palette work and cleanup) is roughly **20–30 focused hours** for someone competent at 64px character work.

**Route B — AI base, hand cleanup.** Fastest path to something shippable. The three reference images are consistent with this route. Protocol in §8. Expect roughly 60% of the quality of Route A at roughly 20% of the time.

**Route C — commission.** Post the deliverable list from §6 verbatim so bids are comparable. **Explicitly require the `.aseprite` source file** — without it you cannot add a single expression later without going back to the artist.

**Recommended:** Route B for v1, ship it, let the reaction system (Tier 4.3 in `IMPROVEMENTS.md`) reveal which poses actually get used. Then commission Route C for the final set. Do not pay for 40 frames before you know which 17 you need.

---

## 8. AI generation protocol (Route B)

1. **Generate at 4× target — 256×256 — with a pixel-art-native model.** Do not generate a smooth illustration and apply a "pixelate" filter; filtered downscales produce off-grid clusters that no amount of cleanup fixes.
2. **Lock the character.** Fixed seed, identical prompt stem, vary only the pose clause. Stem:

   > `chibi pixel art sprite, 2.4 heads tall, single character, front-facing, dark violet asymmetric hair with one ahoge cowlick, dark plum sailor uniform with mint collar and pink neckerchief, pleated skirt, dark boots, katana held low at right side, limited 24-colour palette, hard pixel edges, no anti-aliasing, single light source upper-left, rim light upper-right, flat transparent background, full body, centered`

   Negative: `anti-aliasing, gradient, blur, soft shading, 3d render, outline on interior, multiple characters, text, watermark, photorealistic, extra limbs`

3. **Nearest-neighbour downscale to 64×64.** No bicubic, no Lanczos.
4. **Snap to the palette in OKLab space, not RGB.** RGB-nearest muddies skin tones badly — `SK2` and `SK3` will collapse into each other.
5. **Strip the alpha fringe.** Any pixel with alpha between 1 and 254 becomes either 0 or 255.
6. **Hand-fix the face on every single frame.** No model keeps eyes pixel-aligned across frames, and drifting eyes are the number-one tell of amateur sprite work. This is why the FACE layer exists — fix eight patches once instead of seventeen faces repeatedly.
7. **Reject any frame** that fails the QA script below.

---

## 9. QA checklist

Before a frame ships:

- [ ] ≤ 24 unique colours, all from §3
- [ ] Zero semi-transparent pixels (alpha is 0 or 255 only)
- [ ] Silhouette readable as a flat fill at 32px
- [ ] Ahoge, katana, skirt flare, hair asymmetry all present
- [ ] Light direction consistent — key upper-left, rim upper-right
- [ ] No interior outlines; no pure black
- [ ] Eyes land on identical coordinates across all FACE patches (verify by overlay-diff, not by eye)
- [ ] Character bottom-aligned to the same baseline in every BODY frame
- [ ] Renders correctly at 1×, 2×, and 3× with no resampling artifacts

Automated portion:

```python
from PIL import Image
import sys

PALETTE = {  # paste the 24 hexes from §3
    "140b26","2a1b47","ffe6c4","f7cfa2","d9a578","6b52a0","4a3568","33244d",
    "201435","4a3d78","33285a","241c42","16102b","a8ecd0","7fd1ae","4c8f75",
    "ff8fc6","ff6fb5","b83f7d","eaf7ff","9fd8ff","ffd166","b8873a","ffffff",
}

img = Image.open(sys.argv[1]).convert("RGBA")
px  = list(img.getdata())

alphas = {a for *_, a in px}
bad_a  = alphas - {0, 255}
colors = {f"{r:02x}{g:02x}{b:02x}" for r, g, b, a in px if a == 255}
bad_c  = colors - PALETTE

print(f"unique colors: {len(colors)}")
if bad_a: print(f"FAIL semi-transparent alphas: {sorted(bad_a)}")
if bad_c: print(f"FAIL off-palette colors: {sorted(bad_c)}")
if not bad_a and not bad_c: print("PASS")
```

---

## 10. Integration — what changes in `index.html`

Small but non-trivial; worth doing in the same pass as Tier 5 fixes.

1. Delete the inline `<svg id="mascot">` block and the `express()` `innerHTML` mutations.
2. Replace `#mascot-wrap` with a 3-layer stack (`.m-body`, `.m-face`, `.m-fx`), `image-rendering: pixelated`, `transform: scale(2)` with `transform-origin: bottom right` on the wrapper.
3. Fix the mobile breakpoint to `scale(1)` — remove the `70×82` non-integer sizing.
4. Rewrite the `mascot` object as a small state machine: `mascot.play(clip, { face, fx, then })`, with an rAF ticker advancing `background-position`.
5. Keep `say()`, `dash()`, and the blink interval — they map cleanly onto the new API.
6. Preload the atlas before first paint so the first `cheer` on page load isn't a blank square.
