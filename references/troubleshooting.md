# RemoveVideoBG Production Troubleshooting Matrix

Common real-world failure modes encountered during **green-screen-free video background removal, VP9 WebM alpha export, ProRes 4444 alpha compositing, and edge decontamination**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Solid black background instead of transparency in Chrome/OBS** | Encoded with yuv420p instead of yuva420p or missing -auto-alt-ref 0 in libvpx-vp9 | Always verify pix_fmt=yuva420p and alpha_mode=1 via ffprobe. |
| 2 | **Transparent WebM fails to load on iOS Safari** | Safari does not support VP9 alpha in <video> | Serve dual <source> tags: HEVC-with-Alpha (.mov) first for Safari, VP9 WebM second for Chrome/Firefox. |
| 3 | **Dark halo around hair on white web backgrounds** | Premultiplied alpha interpreted as straight alpha | Set NLE/compositor interpretation to Straight (Unmatted) and apply subtle edge color decontamination. |
| 4 | **Flickering cutout around rapid hand gestures** | Slow camera shutter (1/25s) creating heavy motion blur | Shoot at 1/60s–1/125s with clear subject-background contrast and distinct lighting separation. |
| 5 | **Massive ProRes 4444 file size slowing web loads** | Uploading NLE master directly to website | Use ProRes 4444 only inside Premiere/Resolve/After Effects; transcode to VP9 WebM (< 5 MB) for web delivery. |
| 6 | **Audio track accidentally dropped during alpha transcode** | Using -an flag when talking-head audio is needed | Add -c:a libopus -b:a 128k for WebM with synced speech. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [RemoveVideoBG Verification Methodology](https://removevideobg.net/methodology) and test in the actual target player, slicer, browser, or print preflight tool.
