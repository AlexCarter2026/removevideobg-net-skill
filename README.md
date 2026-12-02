# RemoveVideoBG Agent Skill (`removevideobg-net-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **green-screen-free video background removal, VP9 WebM alpha export, ProRes 4444 alpha compositing, and edge decontamination** powered by [RemoveVideoBG](https://removevideobg.net).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. RemoveVideoBG Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [AI Video Background Remover & Transparent WebM/ProRes Export](https://removevideobg.net/transparent-video/webm) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/removevideobg-net-skill.git ~/.claude/skills/removevideobg-net-skill
```

Then invoke the skill whenever your task involves green-screen-free video background removal, VP9 WebM alpha export, ProRes 4444 alpha compositing, and edge decontamination. The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Web Transparent Video** | `VP9 WebM (yuva420p)` | Native alpha playback in Chrome, Edge, Firefox, OBS Browser Source |
| **Safari / iOS Transparent Video** | `HEVC with Alpha (.mov)` | Required alongside WebM via dual <source> tags for cross-browser web |
| **NLE Editing Master** | `ProRes 4444 (yuva444p10le)` | 10-bit straight alpha for Premiere Pro, DaVinci Resolve, After Effects |
| **Alpha Interpretation** | `Straight (Unmatted)` | Prevents dark fringing when composited over bright backgrounds |
| **Shutter Speed (Source)** | `180-degree rule (1/60s @ 30fps)` | Reduces motion blur smearing around fast-moving hands |
| **Edge Feather / Despill** | `0.5–1.5 px` | Clean hair/shoulder boundary without haloing |

## Supported Formats

- **Primary Formats**: WebM (VP9 yuva420p alpha), MOV (Apple ProRes 4444 yuva444p10le / HEVC with Alpha), PNG sequence (RGBA)
- **Verification Standard**: Aligned with [RemoveVideoBG Verification Methodology](https://removevideobg.net/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (Talking-Head Presenter to Transparent WebM Overlay for OBS & Web) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (Dual-Format Cross-Browser Hero Cutout (WebM + Safari HEVC Alpha)) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Subject Wearing Dark Jacket Against Dim Background) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [RemoveVideoBG](https://removevideobg.net)
- **Primary Workflow Tool**: [AI Video Background Remover & Transparent WebM/ProRes Export](https://removevideobg.net/transparent-video/webm)
- **Quality & Testing Methodology**: [RemoveVideoBG Methodology](https://removevideobg.net/methodology)
- **Maintainer**: [Alex Carter](https://removevideobg.net/author/alex-carter) · [Walkthrough / Docs](https://youtu.be/KpF45yVl8WU)

## License

MIT — see [`LICENSE`](./LICENSE).
