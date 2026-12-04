# CapCut feature map (Mobile / Desktop / Web)

Research stamp: 2026-09-11. Paths from CapCut Help + product pages. Labels drift by version/region — if missing, search in-app and note `verify in current CapCut version`.

## Surfaces

| Capability | Mobile | Desktop | Web |
| --- | --- | --- | --- |
| Timeline edit, split, speed, text, basic effects | Yes | Yes | Yes |
| Auto Captions / Recognise Subtitles | Yes | Yes | Yes |
| Auto Highlight Keywords (with Auto Captions) | Often | Yes (documented) | Verify |
| Auto Cut / Beat-aware AI cut | Yes (rollout) | Yes (rollout) | **No** (early 2026 Help) |
| Keyframes (pos/scale/opacity/rotation) | Yes | Yes (strongest) | Limited / verify |
| Masks + mask keyframes | Yes | Yes | Verify |
| Compound / nested clips | Limited | Yes (right-click compound) | Verify |
| Custom LUT import (.cube/.3dl) | Usually no — grade elsewhere or use built-in | Yes via Adjustment → LUT | Verify |
| 2K/4K export | Device + source + region dependent | Fullest control | Conditional (browser/HW/cloud) |
| Brand kit / Teams brand tools | Account-dependent | Account-dependent | Account-dependent |
| Template library + template links | Strong (TikTok-adjacent) | Templates catalog (newer builds) | Templates + cloud |

## Core editing

- **Timeline / layers:** Stack video, overlay, text, stickers, audio. Prefer fewer layers; flatten only when exporting a master you will not re-edit.
- **Compound clips (Desktop):** Group layers to move/mask/effect as one unit. Use after picture lock when applying a shared punch-in or color.
- **Keyframes:** Desktop — select clip → Video/Basic → diamond on Position, Scale, Rotation, Opacity; change value at new playhead. Mobile — select clip → keyframe icon on transform properties (verify label). Use for punch-in, not constant jitter zooms.
- **Masks:** Desktop Video → Mask; animate mask properties separately from clip transform. Soft feather for subject reveals; hard masks look cheap on faces.
- **Overlays / blend modes:** Screen/Add for light leaks sparingly; Multiply for textures. One overlay family per video.
- **Effects / animations / transitions:** Prefer cut > subtle zoom > soft dissolve. Whoosh + spin + glitch stacks read as amateur. Cap in-app transition length short.
- **Speed / curve speed / freeze:** Constant speed for talk tracks; curve speed for B-roll emphasis; freeze on reaction or product hero (0.3–1.0s). Match export fps to timeline.
- **Color:** Desktop Adjustment — Curves (Luma/RGB), HSL, color wheels, filters, LUT import. Mobile — Adjust (brightness/contrast/sat/temp) + filters; custom LUT often unavailable. Grade after cuts; protect skin (pull orange/red HSL carefully).
- **Audio:** Separate voice, music, SFX tracks; keyframe music duck under speech; avoid clipping.

## Captions & text

**Desktop:** Captions → Auto Captions → language (+ optional bilingual / Auto Highlight Keywords) → Generate → edit on timeline.
**Mobile:** Captions → Auto Captions → language → Generate → tap blocks to edit.
**Web:** Captions → Auto Captions → Recognise → language → Generate.

Manual cleanup required: names, numbers, brand terms, line breaks (≤2 lines), timing on jump cuts. Keyword highlight: 1–3 words per beat max. Kinetic text templates OK for hooks; avoid karaoke rainbow on every word unless niche expects it.

Finish picture lock before generating captions when possible (community consensus: caption re-sync pain after heavy cuts).

## AI tools (shipping as of 2026 Help / guides — confirm in-app)

| Tool | Use when | Notes |
| --- | --- | --- |
| Auto Captions | Speech-heavy videos | All surfaces; advanced speaker/SRT may be Desktop/Web + region |
| Auto Cut | Music montages, speech-pause pacing | Mobile + Desktop; **not Web**; access paths vary (AI toolbar vs Templates → AI Creation) |
| Beat Sync / music-driven cut | B-roll to track | Often free; still polish manually |
| Auto / Smart Cutout | Subject isolation, green-screen-less | Basic may be free; advanced often Pro; watch hair/edge chatter |
| Auto Reframe | 16:9 → 9:16 | Often Pro; verify subject tracking |
| TTS / text-to-speech | Faceless VO | Voice quality varies; prefer real VO when possible |
| AI Auto-Edit / avatars / gen tools | Draft only | Pro/credits/region; never ship unreviewed AI assemblies for brand claims |

Pro vs Free: Free handles cut/caption/basic beat work. Pro expands premium assets, AI limits, cutout/reframe, cloud/4K comfort. Some AI actions use **credits** even with Pro — treat badge + credit prompt as authoritative.

## Templates vs original projects

- **Original project:** Best for quality control, re-exports, brand consistency.
- **Template remix:** Fast for trends; strip template outros that look like watermarks; replace hook text; do not stack a new template on an already-exported MP4 if you still have the project.
- Mobile remains strongest for one-tap template discovery; Desktop better for long timelines and export control.

## Project / safe margins

- Aspect: 9:16 for short-form defaults; 1:1 or 16:9 only if user needs feed/thumbnail variants.
- Keep faces and burned-in captions in the **center safe zone** (see `platform-specs.md`). CapCut has no universal “TikTok safe margin” guide overlay on all builds — preview on device or draft upload.


## Compound clips caveat

Desktop tutorials describe Create Compound Clip / nesting; **not confirmed on a CapCut Help article in the 2026-09-11 pass**. Treat as `verify in current CapCut version`. Grouped/template assets may hide some property controls.

## Subscription naming

Accounts may show **Standard vs Pro** (and sometimes Ultra/Teams). Free/Standard covers core timeline work; Pro expands premium assets and many AI tools. Some AI actions also consume **credits** even with Pro — trust the in-app badge and credit prompt. See CapCut Help: difference between Standard and Pro subscription; credit types.


## Brand assets / Spaces

Brand libraries and shared assets are managed via CapCut **Spaces** / brand-asset workflows on supported accounts (Help + resource pages, 2026). Availability depends on plan and account type — verify in-app. Prefer Spaces presets over one-off styling when the user has a brand kit.

## Remove silence / filler tools

Some builds expose auto remove-silence or filler-word tools. These are **version- and plan-gated**. Always review cuts manually; never trust auto-filler alone for talk tracks (r/NewTubers + r/CapCut).
