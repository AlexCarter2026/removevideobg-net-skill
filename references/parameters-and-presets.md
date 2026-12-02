# RemoveVideoBG Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **green-screen-free video background removal, VP9 WebM alpha export, ProRes 4444 alpha compositing, and edge decontamination** aligned with [RemoveVideoBG Methodology](https://removevideobg.net/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Web Transparent Video** | `VP9 WebM (yuva420p)` | Native alpha playback in Chrome, Edge, Firefox, OBS Browser Source |
| **Safari / iOS Transparent Video** | `HEVC with Alpha (.mov)` | Required alongside WebM via dual <source> tags for cross-browser web |
| **NLE Editing Master** | `ProRes 4444 (yuva444p10le)` | 10-bit straight alpha for Premiere Pro, DaVinci Resolve, After Effects |
| **Alpha Interpretation** | `Straight (Unmatted)` | Prevents dark fringing when composited over bright backgrounds |
| **Shutter Speed (Source)** | `180-degree rule (1/60s @ 30fps)` | Reduces motion blur smearing around fast-moving hands |
| **Edge Feather / Despill** | `0.5–1.5 px` | Clean hair/shoulder boundary without haloing |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,pix_fmt,width,height,r_frame_rate -show_entries stream_tags=alpha_mode -of default=noprint_wrappers=1 "$1"
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (WebM (VP9 yuva420p alpha)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [RemoveVideoBG](https://removevideobg.net).
