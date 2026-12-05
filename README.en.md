<p align="center">
  <img src="assets/alphafde-logo.jpeg" alt="AlphaFDE" width="96" />
</p>

<h1 align="center">AICUT</h1>

<p align="center">
  Local-first, agent-native video editing workstation for short-form spoken video
</p>

<p align="center">
  <a href="README.md">简体中文</a> · English
</p>

<p align="center">
  <img alt="Type" src="https://img.shields.io/static/v1?label=type&message=product--showcase&labelColor=333333&color=666666" />
  <img alt="Deployment" src="https://img.shields.io/static/v1?label=deployment&message=local--first&labelColor=333333&color=666666" />
  <img alt="Export" src="https://img.shields.io/static/v1?label=export&message=Jianying%205.9&labelColor=333333&color=666666" />
  <img alt="Org" src="https://img.shields.io/static/v1?label=org&message=AlphaFDE&labelColor=333333&color=666666" />
</p>

---

> **Note**: This repository serves as the public **product showcase and documentation** for **AICUT**. Core source code is maintained privately by [AlphaFDE](https://github.com/Alpha-FDE), delivering local deployments and Forward Deployed Engineering (FDE) solutions for new media, e-commerce, and cross-border teams.

## Overview

**AICUT** is a local-first, agent-native editing workstation built for short-form spoken video teams. It breaks a spoken script into timed story beats, matches each line against a structured local footage library by shot type and semantics, and generates an editable native **Jianying Pro (5.9+)** draft.

Through the embedded **AICUT Agent** and unified tool interfaces, editors and AI agents work on the same timeline and media library, while footage, scripts, transcripts, project data, and model credentials remain on local storage by default.

## Screenshots

### Editing Workbench & Agent Collaboration

Navigation for Assets, Editor, Logs, and CLI sits on the left; the 9:16 vertical preview and five-track timeline (Subtitles, Video, Voiceover, SFX, Music) occupy the center; the right-hand AICUT Agent panel drives voiceover, captions, footage matching, transitions, SFX, and BGM onto the timeline directly from script input.

![AICUT Editing Workbench and Agent Collaboration](assets/workbench.png)

### Local Asset Library

Multi-dimensional filtering across asset types (video, script, audio, draft), shot categories, and folder groups turns raw team shoots into a structured, searchable local footage library.

![AICUT Local Asset Library](assets/asset-workbench.png)

## Key Capabilities

- **Script-driven footage matching** — splits spoken lines into semantic beats, selects optimal in-points from local clips by shot type and content tags, and produces a reviewable edit plan before timeline assembly.
- **Native Jianying 5.9 draft export** — exports editable multi-track drafts with main video, picture-in-picture, captions, narration, sound effects, and transitions ready for final finishing.
- **Agent-native timeline workflow** — exposes timeline edits, asset search, and draft inspection through standardized tool interfaces shared across UI and CLI agents.
- **On-device media analysis** — performs scene segmentation and semantic tagging locally so unreleased commercial footage stays inside the team's workstation.
- **Multi-model routing & credential isolation** — routes multiple LLM providers with per-model reasoning controls while isolating API keys in OS keychain or local server configuration.
- **Local-first with optional gated access** — listens on localhost by default, with an optional authenticated gateway when cross-device review is required.

## Workflow

1. **Ingest & analyze locally** — import raw video clips, scripts, and drafts into the Asset Library for local semantic tagging.
2. **Script breakdown & matching** — submit a product or spoken script to match beats with best-fit footage segments.
3. **Agent-assisted refinement** — adjust in-points, captions, transitions, SFX, and background music alongside AICUT Agent.
4. **Export Jianying draft** — write an immediately editable draft package to Jianying Pro.

## Data & Privacy Boundary

- Source videos, project SQLite stores, analysis indexes, and exported drafts remain on local machine directories.
- External requests are made only when a configured LLM or speech provider is explicitly invoked.
- Telemetry and unauthenticated external access are disabled by default.

## Enterprise Deployment & Contact

For local enterprise deployment, custom media pipeline integration, or AlphaFDE engineering engagements:

- Products: [alphafde.cn/products](https://alphafde.cn/products)
- Contact: [alphafde.cn/contact](https://alphafde.cn/contact)

## Acknowledgments & Notice

AICUT's timeline ergonomics and editing architecture draw inspiration from the broader open-source video-editing ecosystem. This public repository is strictly for product showcase and documentation; source code and distribution builds are not hosted here.
