# COMSTAR AI

> An always-on, embodied AI presence for your home.  
> It sees you, knows you, listens for you, and answers with a face.

![COMSTAR hero banner](images/hero-banner.png)

<!-- PLACEHOLDER: hero-banner.png -->

**Status:** pre-alpha · **License:** Apache-2.0 · **Platform:** Raspberry Pi 4 · **Brain:** [agentic-orchestration](https://github.com/zlatko-lakisic/agentic-orchestration)

---

## What you get

A small screen on a Raspberry Pi, a camera, a microphone, and a speaker. It runs continuously. When you walk into frame it recognises you, greets you by name, and waits. You ask it something. An emblem avatar answers you out loud.

Behind that is a CrewAI-based, model-agnostic orchestration engine with dynamic planning, per-task MCP tools, session memory, and a learning loop. COMSTAR is a **face for that engine**, not a wrapper around a chatbot.

Everything runs on your own hardware. No cloud dependency required for Phase 1.

![Product concept — walk-up greeting](images/product-walkup.png)

<!-- PLACEHOLDER: product-walkup.png -->

---

## Wiki map

| Section | Start here |
|---|---|
| **Understand** | [What is COMSTAR](What-is-COMSTAR) · [Architecture](Architecture) · [Attention Model](Attention-Model) |
| **Build** | [Getting Started](Getting-Started) · [Installation](Installation) · [Configuration](Configuration) |
| **Interfaces** | [Contracts](Contracts) — every cross-process boundary |
| **Operate** | [Runbook](Runbook) · [Dev Loop](Dev-Loop) · [Troubleshooting](Troubleshooting) |
| **Decide** | [ADR Index](ADR-Index) |
| **Plan** | [Roadmap](Roadmap) · [Milestones](Milestones) · [Progress Tracker](Progress-Tracker) |

---

## Design principles

| Principle | Meaning |
|---|---|
| **Local by default** | Nothing leaves the LAN unless you explicitly wire it to. |
| **Thin client, fat brain** | The Pi does I/O. Speech compute prefers AO-advertised sidecars on the AI server. |
| **Identity is the session** | Face recognition selects the AO session and its memory. |
| **The room is a tool** | Presence and vision are MCP tools the planner can call. |
| **Latency is a feature** | If a response takes longer than ~15s, the interaction is broken. |

![Design principles visual](images/design-principles.png)

<!-- PLACEHOLDER: design-principles.png -->

---

## Architecture at a glance

```
Raspberry Pi 4 (terminal)          AI server (RTX 4000 Ada)
├ camera / mic / display           ├ agentic-orchestration :8765
├ comstar-audio (wake + VAD)       ├ speech STT/TTS :8090 / :8091
├ comstar-bridge (Dart)            └ CodeProject.AI :32168
└ Chromium kiosk (SVG avatar)
```

Full diagram: [Architecture](Architecture).

![Architecture overview diagram](images/architecture-overview.png)

<!-- PLACEHOLDER: architecture-overview.png -->

---

## Phase 1 success criterion

Walk up → greeted by name → ask a question → spoken answer **under 15 seconds**.

See [Roadmap](Roadmap) and [Progress Tracker](Progress-Tracker) for where we are.

---

## Quick links for operators

- Enroll a face → [Vision & Face Enrollment](Vision-and-Face-Enrollment)
- Pair orchestration (mTLS) → [Admin Console](Admin-Console) · [ADR 0013](ADR-0013-AO-mTLS-Ada)
- Start processes → [Runbook](Runbook)
- Mac + Pi loop → [Dev Loop](Dev-Loop)
- Something broken → [Troubleshooting](Troubleshooting)
- Inject events without walking into frame → [Admin Console](Admin-Console) · [Dev Loop](Dev-Loop#2-the-admin-console)

---

<p align="center"><sub>Not a mystical AI. A tool you engineered — transparent, hackable, fast.</sub></p>
