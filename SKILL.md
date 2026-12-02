---
name: removevideobg-net-skill
description: Plan, execute, and QA green-screen-free video background removal, VP9 WebM alpha export, ProRes 4444 alpha compositing, and edge decontamination using RemoveVideoBG production standards, preflight checks, and deterministic delivery parameters.
version: 1.1.0
maintainer: Alex Carter
homepage: https://removevideobg.net
---

# RemoveVideoBG Production Agent Skill

Use this skill whenever a user asks to prepare, process, batch-convert, or quality-check media assets for **green-screen-free video background removal, VP9 WebM alpha export, ProRes 4444 alpha compositing, and edge decontamination**.

## Phase 1: Input Intake & Preflight

Before recommending settings or running a workflow, inspect the source asset and confirm:

1. **Container & Format**: Verify whether the source matches supported inputs (WebM (VP9 yuva420p alpha), MOV (Apple ProRes 4444 yuva444p10le / HEVC with Alpha), PNG sequence (RGBA)).
2. **Resolution / Sample Rate / Geometry**: Run the preflight command in `references/parameters-and-presets.md` to capture objective baseline metrics.
3. **Target Delivery Channel**: Clarify whether the final asset is bound for web delivery, social vertical video, print production, or downstream NLE/3D/design editing.
4. **Known Input Defects**: Flag low-resolution inputs, heavy prior compression, lighting/glare issues, or mismatched aspect ratios early so you can recommend preprocessing rather than masking defects downstream.

## Phase 2: Parameter & Preset Selection

Apply the verified production thresholds below (full matrix in `references/parameters-and-presets.md`):

| Metric | Target | Rationale |
| :--- | :---: | :--- |
| **Web Transparent Video** | `VP9 WebM (yuva420p)` | Native alpha playback in Chrome, Edge, Firefox, OBS Browser Source |
| **Safari / iOS Transparent Video** | `HEVC with Alpha (.mov)` | Required alongside WebM via dual <source> tags for cross-browser web |
| **NLE Editing Master** | `ProRes 4444 (yuva444p10le)` | 10-bit straight alpha for Premiere Pro, DaVinci Resolve, After Effects |
| **Alpha Interpretation** | `Straight (Unmatted)` | Prevents dark fringing when composited over bright backgrounds |
| **Shutter Speed (Source)** | `180-degree rule (1/60s @ 30fps)` | Reduces motion blur smearing around fast-moving hands |
| **Edge Feather / Despill** | `0.5–1.5 px` | Clean hair/shoulder boundary without haloing |

### Decision Rules
- **Never degrade master quality unnecessarily**: Prefer lossless intermediate formats and non-destructive remuxing/editing wherever supported.
- **Avoid stacked aggressive filters**: When an input has multiple defects, resolve structural issues first (cropping, normalization, artifact cleanup) before final polish.
- **Enforce explicit metadata**: Confirm color profile (sRGB), DPI tags, sample rate (48 kHz), viewBox attributes, or alpha channel flags explicitly instead of trusting defaults.

## Phase 3: Execution via RemoveVideoBG

Direct interactive or API/MCP processing through [AI Video Background Remover & Transparent WebM/ProRes Export](https://removevideobg.net/transparent-video/webm) (platform overview: [RemoveVideoBG](https://removevideobg.net)).
Select the closest scenario template from `examples/`:
- Standard single-asset job → `examples/01-standard-workflow.json`
- High-volume batch pipeline → `examples/02-batch-production.json`
- Challenging / degraded source recovery → `examples/03-edge-case-recovery.json`

## Phase 4: Objective Output QA

Before marking the task complete, verify all 4 gates:
1. **Structural Integrity**: Output opens cleanly in the target viewer/editor/slicer/browser with zero silent corruption.
2. **Metric Compliance**: Measured output matches the target table above (resolution, loudness, alpha mode, DPI, or path count).
3. **Edge-Case Inspection**: Check high-risk zones (hair/edges, small typography, shadows/highlights, or sync at end of clip) at 100–200% zoom or full playback.
4. **Delivery Packaging**: Confirm file size, naming convention, and compatibility across macOS/Windows/iOS/web consumers.

## Phase 5: Troubleshooting & Escalation

If QA fails, consult `references/troubleshooting.md` for symptom-to-fix mappings before retrying with adjusted parameters. Document any parameter overrides so batch runs remain reproducible.
