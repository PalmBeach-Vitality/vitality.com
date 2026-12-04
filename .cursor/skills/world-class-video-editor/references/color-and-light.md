# Color and light

Research stamp: 2026-09-11. Craft consensus from Resolve/Premiere color pedagogy + colourist practice.

## Order of operations (technical before creative)

1. **Normalize** — same color space / gamma family when possible (Log → timeline space; don’t mix Rec.709 and Log untreated).
2. **Hero shot** — pick best-exposed, best-balanced clip as match target.
3. **Exposure / contrast** — waveform or parade: lift shadows off the floor, keep highlights from illegal clip unless intentional.
4. **White balance / cast** — RGB parade on neutrals; kill green/magenta accidents.
5. **Saturation** — global, then protect skin.
6. **Secondaries** — skin, sky, product; windows/masks as needed.
7. **Creative look / LUT** — last, or as a controlled node after match. Never LUT-first on mismatched cameras.

Auto Shot Match / Apply Match = starting point only; always refine on scopes + split screen.

## Shot matching recipe

1. Side-by-side stills of hero vs problem clip.
2. Match mid grey / face brightness first (audience notices luminance jumps).
3. Match shadow hue (shadow casts break “same scene” fastest).
4. Match highlight color and specular warmth.
5. Align skin on vectorscope near flesh line — **reference, not a single universal coordinate** (complexion, makeup, lighting shift it).
6. Match overall contrast shape (not just mean brightness).
7. Only then push a shared look.

## Scopes (what to trust)

| Scope | Use for |
| --- | --- |
| Waveform (luma) | Exposure, crush, clip |
| RGB Parade | Channel casts, WB |
| Vectorscope | Hue, sat, skin line |
| Histogram | Quick tonal distribution |

Read scopes at the **end** of the grade chain (what the viewer gets).

## Lighting → grade decisions

- Hard sun + open shade mismatch: match by lifting shade exposure carefully; don’t crush sun to “even” if it kills highlight texture.
- Mixed Kelvin (window + tungsten): neutralize key face first; leave background cast if motivated.
- Flat phone light: add gentle contrast + micro-contrast; avoid fake cinema teal that muddies skin.
- Product/beauty: prioritize accurate skin and product hue over stylized grade.

## Hue, tone, temperature vocabulary

- **Temperature** — blue↔amber
- **Tint** — green↔magenta
- **Hue** — which color
- **Saturation** — how much color
- **Luminance / tone** — brightness of that color
- **Contrast** — relationship of darks to lights

CapCut/phone approximation: Adjust (brightness/contrast/sat/temp/tint) → HSL if available → mild LUT. Desktop Resolve/Premiere preferred for multi-cam match.

## Common failures

- Crushed blacks (no shadow detail) + glowing mids
- Oversaturation until skin orange/magenta
- Teal-orange LUT on every UGC face
- Different cameras graded independently without a hero reference
- Matching by eye only on an uncalibrated phone screen — spot-check on a second display when stakes are high

## CapCut notes

- Desktop: Adjustment curves / HSL / filters / LUT import (.cube) — verify panel names.
- Mobile: basic Adjust + filters; custom LUT often unavailable — grade hero on Desktop or external, then conform.
- Keep social delivery SDR; HDR only if full pipeline + destination support it.


## 12 highest-signal rules (deep pass 2026-09-11)

1. Correct before create: exposure → WB → match → look.
2. Color management normalizes encoding; it does **not** match shots by itself.
3. Match exposure (faces/mids) before white balance and saturation.
4. Neutralize accidental shadow casts — viewers feel them even when they can’t name them.
5. Skin is the primary grade target; fix with primaries before heavy keys/secondaries.
6. Skin-tone line is a reference under neutral light, not a law under motivated light.
7. Feed every LUT only the gamut/gamma it was built for; prefer CST/color-management for technical maps.
8. Creative LUTs go on balanced, matched images — mid/late pipeline, intensity dialed down.
9. Social default = SDR Rec.709; HDR only with tested mastering + SDR fallback.
10. Don’t crush blacks to fake cinema — shape lift/gamma (or curves) and question the look LUT.
11. Oversat and teal-orange presets are amateur tells; target hues, protect diverse skin.
12. Trust scopes over tired eyes; on CapCut use hero-match + multi-device checks, escalate to Resolve/Premiere/FCP when matching or HDR matters.
