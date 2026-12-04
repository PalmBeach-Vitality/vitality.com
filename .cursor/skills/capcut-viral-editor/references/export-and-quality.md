# Export and quality recipes

Research stamp: 2026-09-11. Official CapCut Help (2K/4K export, Jan 2026) + creator/export guides + r/CapCut quality threads.

## Principles

1. Match export fps to timeline/source (30↔30, 60↔60). Mismatches cause soft frames and off-beat cuts.
2. Do not upscale 1080p masters to 4K — larger file, no real detail.
3. Prefer MP4 + H.264 for social delivery.
4. Export High / custom higher bitrate rather than CapCut’s smallest default when quality matters.
5. Review the **saved file** full-screen on a phone before upload (preview ≠ export).

## When 1080×1920 vs 4K

| Choose | When |
| --- | --- |
| **1080×1920 (default)** | Most TikTok/Reels/Shorts; 1080 sources; daily posting; talking-head |
| **True 4K vertical or 4K master** | Native 4K sources; heavy reframes/crops; text-dense screen recordings; YouTube where extra resolution survives compression |
| **Avoid 4K** | Upscaling HD; weak phone CPU/thermal; Web free accounts with bitrate/watermark limits |
| **TikTok 4K waste** | Community reports 4K/high-fps TikTok uploads often recompress poorly — prefer 1080p matched fps unless you have a measured reason |

Official: 2K/4K availability depends on device, OS, CapCut surface, and source resolution. Desktop has the fullest control; Mobile options hide on unsupported phones; Web needs capable browser/HW and may cloud-render.

## Platform starter recipes (SDR)

Assume 9:16 social post unless noted.

### TikTok / Instagram Reels / Facebook Reels

- Resolution: 1080×1920
- FPS: 30 (60 only if source is real 60 and motion needs it)
- Codec/container: H.264 / MP4
- Bitrate guidance: ~8–16 Mbps @30fps; ~12–24 Mbps @60fps (if CapCut exposes numeric/custom). Else Quality = High / Better.
- HDR: off unless entire pipeline is HDR and platform destination expects it

### YouTube Shorts

- Same 1080×1920 H.264/AAC baseline
- Bitrate toward upper end of 1080p range if lots of motion/text
- Optional: true 4K upload from 4K sources as compression hedge (not guaranteed)

### Desktop export path

`Export` (top-right) → set Resolution, Frame Rate, Bitrate (**Recommended · Lower · Higher · Custom** when exposed), Codec H.264 (HEVC exists on some builds — prefer H.264 for social), Format MP4 → Export.

**Proxy note:** Desktop proxy can soften *preview* without matching final export quality (CapCut Help: video quality change after exporting). Always judge the saved file.

### Mobile export path

Tap resolution chip near `Export` → 1080P (or 2K/4K if listed) → Export. Highest practical quality. HDR only if project is HDR.

### Web export path

`Export` → choose 1080p/2K/4K if offered → expect cloud time; Pro may remove free-tier 4K limits/watermarks (verify account).

## Soft / mushy / ruined exports — community fixes

**Widely reported (Desktop):** Menu → Settings → Performance → disable **Speed up hardware encoding** and **Speed up hardware decoding**, then re-export. Especially for 1080→1080. (r/CapCut, Aug 2025 and earlier GPU threads.) Anecdotal caveat: some users prefer HW on when downscaling 4K→1080 — A/B both.

Other consensus:

- Match project fps to source; set fps in **project** settings, not only export
- Update GPU drivers; prefer official CapCut desktop installer over stale store builds when quality bugs appear
- Heavy interpolation / optical-flow speed + HW encode = mush — simplify
- Beat-sync cuts drifting after export → fps/timebase mismatch (29.97 vs 30, VFR phone video)

## Color / levels pitfalls

- Crushed blacks: lift shadows slightly; avoid max contrast + dark LUT
- Oversharpening: skip aggressive sharpen effects before social recompression
- Caption clipping: keep text inside safe zone; add shadow/box for contrast; never tiny grey text
- Skin: prefer mild warmth over teal-orange cinema on UGC faces

## Audio loudness (practical)

- Voice clearest element; music ducked under VO
- Avoid brickwall clipping (watch CapCut meters / listen on phone speaker)
- Platform loudness varies — normalize by ear for mobile speakers, not club volume
- SFX: few, short, quieter than VO

## Stabilize / reframe without zoom-jitter

- Stabilize once lightly; over-stabilize warps edges
- Punch-in: 105–120% scale keyframes over 8–16 frames, not every sentence
- Reframe talking-head eyes ~upper third inside safe zone
- Screen recordings: keyframe zooms to cursor/UI; export higher bitrate


## Color space default

Prefer **SDR / Rec.709** for TikTok/Reels/Shorts unless the full pipeline and destination are HDR.
