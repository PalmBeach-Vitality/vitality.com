# Video quality analysis

Research stamp: 2026-09-11.

## Intake scan (before creative work)

For each major clip note:

| Check | Look for |
| --- | --- |
| Resolution / aspect | Native vs upscaled; 9:16 vs letterbox |
| Sharpness | Soft lens, motion blur, missed focus |
| Noise / compression | Blockiness, mosquito noise, banding in skies |
| Exposure | Clipped highlights, crushed shadows |
| WB / cast | Green/magenta skin, mixed lighting |
| Rolling shutter / warp | Skew on pans |
| Audio | Noise floor, clipping, plosives, off-mic |
| Codec/bitrate | Overcompressed phone re-encode |

Unfixable: severe missed focus, tiny bitrate mess, clipped dialogue with no alt take — say so early.

## Scopes for QC

- Waveform: illegal levels
- Parade: channel imbalance
- Vectorscope: oversat / skin drift
- Histogram: stacked shadows or empty highlights

## Continuity QC

- Eye line and screen direction across cuts
- Wardrobe / prop / hand position at cut boundaries (pause on last/first frame)
- Lighting direction consistency
- Background geometry jumps (AI or multi-cam)

## Export / delivery quality

- Soft preview (proxy) ≠ soft export ≠ soft after platform upload — test all three.
- Don’t upscale HD to 4K for “quality.”
- Match timeline fps to source; mismatches cause mush and off-beat cuts.
- Social: high bitrate H.264 MP4 masters; see CapCut viral skill for CapCut-specific HW-encode tips.

## Audio as edit quality

- Voice clearer than music
- Remove breaths/filler where style allows
- Duck music under VO
- Check on phone speaker

## Senior review order

1. Story clarity / hook
2. Continuity & eye trace
3. Pacing
4. Color match
5. Motion/effects restraint
6. Captions & safe zones
7. Technical noise/softness
8. Loudness & export


## Deep-pass enrichments (2026-09-11)

### File/tech gate
- Confirm codec/profile, resolution, fps, bit depth, chroma subsampling.
- Tag **Rec.709** unless HDR is intentional end-to-end.
- Keep an archive mezzanine before social recompress encodes.
- Filename/version must match the cut you’re QC’ing.

### Picture defects to hunt
- Blocking, banding, mosquito noise, chroma bleed
- Rolling shutter on pans
- Flash / black / frozen / dead frames

### Graphics / safe
- Titles roughly in ~90% title-safe; critical action ~93% action-safe (broadcast habit; still use platform UI preview for social)
- Captions accurate, synced, high contrast; no placeholders
- Clear of TikTok/Reels/Shorts UI chrome

### Audio destinations
- Sync check head/mid/tail
- Dialogue intelligible + level-stable; music ducked; clicks/plosives cleaned
- Meet destination **LUFS + true peak** when the platform/spec matters; always spot-check phone speaker
- No dropouts

### Rights / finish
- Music/stock licenses; permissions
- CTA/links correct
- Muted viewing still works (burned-in text carries)
- Regression-check after note fixes
