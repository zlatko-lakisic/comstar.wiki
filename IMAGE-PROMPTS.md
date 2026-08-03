# Image Prompts (Gemini)

Each illustration has its **own full prompt file** under [`image-prompts/`](image-prompts/), named to match the PNG:

| PNG output | Prompt file |
|---|---|
| `images/hero-banner.png` | [`image-prompts/hero-banner.md`](image-prompts/hero-banner.md) |
| `images/architecture-overview.png` | [`image-prompts/architecture-overview.md`](image-prompts/architecture-overview.md) |
| … | … |

Every `*.md` in that folder already includes the **style guide + subject prompt + negative prompt** ready to paste into Gemini. Save the generated image as `images/<same-name>.png`.

---

## How to use

1. Open `image-prompts/<name>.md` (same stem as the PNG you want).
2. Copy the entire fenced `text` block.
3. Paste into Gemini / Imagen.
4. Export to `images/<name>.png`.

Priority batch (P0):

- [`hero-banner.md`](image-prompts/hero-banner.md)
- [`architecture-overview.md`](image-prompts/architecture-overview.md)
- [`product-walkup.md`](image-prompts/product-walkup.md)
- [`design-principles.md`](image-prompts/design-principles.md)
- [`three-machines.md`](image-prompts/three-machines.md)
- [`speech-vs-brain.md`](image-prompts/speech-vs-brain.md)
- [`attention-ladder.md`](image-prompts/attention-ladder.md)
- [`state-machine-diagram.md`](image-prompts/state-machine-diagram.md)

---

## Full index (83)

| Prompt file | Output PNG |
|---|---|
| [adr-0001-audio-sink.md](image-prompts/adr-0001-audio-sink.md) | `images/adr-0001-audio-sink.png` |
| [adr-0002-render-path.md](image-prompts/adr-0002-render-path.md) | `images/adr-0002-render-path.png` |
| [adr-0003-speech-ada.md](image-prompts/adr-0003-speech-ada.md) | `images/adr-0003-speech-ada.png` |
| [adr-0004-terminal-control.md](image-prompts/adr-0004-terminal-control.md) | `images/adr-0004-terminal-control.png` |
| [adr-timeline.md](image-prompts/adr-timeline.md) | `images/adr-timeline.png` |
| [agent-contracts-first.md](image-prompts/agent-contracts-first.md) | `images/agent-contracts-first.png` |
| [ai-server-services.md](image-prompts/ai-server-services.md) | `images/ai-server-services.png` |
| [architecture-overview.md](image-prompts/architecture-overview.md) | `images/architecture-overview.png` |
| [attention-ladder.md](image-prompts/attention-ladder.md) | `images/attention-ladder.png` |
| [audio-capture-pipeline.md](image-prompts/audio-capture-pipeline.md) | `images/audio-capture-pipeline.png` |
| [avatar-animation-channels.md](image-prompts/avatar-animation-channels.md) | `images/avatar-animation-channels.png` |
| [avatar-presets.md](image-prompts/avatar-presets.md) | `images/avatar-presets.png` |
| [avatar-states.md](image-prompts/avatar-states.md) | `images/avatar-states.png` |
| [baselines-ai-server.md](image-prompts/baselines-ai-server.md) | `images/baselines-ai-server.png` |
| [baselines-topology.md](image-prompts/baselines-topology.md) | `images/baselines-topology.png` |
| [config-map.md](image-prompts/config-map.md) | `images/config-map.png` |
| [contract-ao-reach.md](image-prompts/contract-ao-reach.md) | `images/contract-ao-reach.png` |
| [contract-bridge-audio.md](image-prompts/contract-bridge-audio.md) | `images/contract-bridge-audio.png` |
| [contract-bridge-kiosk.md](image-prompts/contract-bridge-kiosk.md) | `images/contract-bridge-kiosk.png` |
| [contract-cpai.md](image-prompts/contract-cpai.md) | `images/contract-cpai.png` |
| [contracts-map.md](image-prompts/contracts-map.md) | `images/contracts-map.png` |
| [credits-collage.md](image-prompts/credits-collage.md) | `images/credits-collage.png` |
| [deploy-layout.md](image-prompts/deploy-layout.md) | `images/deploy-layout.png` |
| [design-principles.md](image-prompts/design-principles.md) | `images/design-principles.png` |
| [dev-console.md](image-prompts/dev-console.md) | `images/dev-console.png` |
| [dev-four-loops.md](image-prompts/dev-four-loops.md) | `images/dev-four-loops.png` |
| [dev-inject.md](image-prompts/dev-inject.md) | `images/dev-inject.png` |
| [dev-loop-topology.md](image-prompts/dev-loop-topology.md) | `images/dev-loop-topology.png` |
| [embodied-vs-screen.md](image-prompts/embodied-vs-screen.md) | `images/embodied-vs-screen.png` |
| [enrollment-lighting.md](image-prompts/enrollment-lighting.md) | `images/enrollment-lighting.png` |
| [env-vars-routing.md](image-prompts/env-vars-routing.md) | `images/env-vars-routing.png` |
| [face-enrollment.md](image-prompts/face-enrollment.md) | `images/face-enrollment.png` |
| [first-contact-sequence.md](image-prompts/first-contact-sequence.md) | `images/first-contact-sequence.png` |
| [getting-started-path.md](image-prompts/getting-started-path.md) | `images/getting-started-path.png` |
| [glossary-header.md](image-prompts/glossary-header.md) | `images/glossary-header.png` |
| [google-pairing.md](image-prompts/google-pairing.md) | `images/google-pairing.png` |
| [hardware-bom.md](image-prompts/hardware-bom.md) | `images/hardware-bom.png` |
| [hero-banner.md](image-prompts/hero-banner.md) | `images/hero-banner.png` |
| [installation-flow.md](image-prompts/installation-flow.md) | `images/installation-flow.png` |
| [latency-budget.md](image-prompts/latency-budget.md) | `images/latency-budget.png` |
| [latency-report.md](image-prompts/latency-report.md) | `images/latency-report.png` |
| [listening-three-doors.md](image-prompts/listening-three-doors.md) | `images/listening-three-doors.png` |
| [m3-pure-machine.md](image-prompts/m3-pure-machine.md) | `images/m3-pure-machine.png` |
| [m8-first-contact.md](image-prompts/m8-first-contact.md) | `images/m8-first-contact.png` |
| [make-doctor.md](image-prompts/make-doctor.md) | `images/make-doctor.png` |
| [mcp-fast-vs-slow.md](image-prompts/mcp-fast-vs-slow.md) | `images/mcp-fast-vs-slow.png` |
| [mcp-hosted-vs-tunnel.md](image-prompts/mcp-hosted-vs-tunnel.md) | `images/mcp-hosted-vs-tunnel.png` |
| [mcp-topology.md](image-prompts/mcp-topology.md) | `images/mcp-topology.png` |
| [mic-distance.md](image-prompts/mic-distance.md) | `images/mic-distance.png` |
| [milestone-map.md](image-prompts/milestone-map.md) | `images/milestone-map.png` |
| [milestones-journey.md](image-prompts/milestones-journey.md) | `images/milestones-journey.png` |
| [pi-process-map.md](image-prompts/pi-process-map.md) | `images/pi-process-map.png` |
| [privacy-boundaries.md](image-prompts/privacy-boundaries.md) | `images/privacy-boundaries.png` |
| [privacy-data-flow.md](image-prompts/privacy-data-flow.md) | `images/privacy-data-flow.png` |
| [product-walkup.md](image-prompts/product-walkup.md) | `images/product-walkup.png` |
| [progress-bars.md](image-prompts/progress-bars.md) | `images/progress-bars.png` |
| [progress-dashboard.md](image-prompts/progress-dashboard.md) | `images/progress-dashboard.png` |
| [proto-vs-comstar.md](image-prompts/proto-vs-comstar.md) | `images/proto-vs-comstar.png` |
| [repo-layout.md](image-prompts/repo-layout.md) | `images/repo-layout.png` |
| [roadmap-multiroom.md](image-prompts/roadmap-multiroom.md) | `images/roadmap-multiroom.png` |
| [roadmap-phases.md](image-prompts/roadmap-phases.md) | `images/roadmap-phases.png` |
| [runbook-cover.md](image-prompts/runbook-cover.md) | `images/runbook-cover.png` |
| [security-layers.md](image-prompts/security-layers.md) | `images/security-layers.png` |
| [security-triple-gate.md](image-prompts/security-triple-gate.md) | `images/security-triple-gate.png` |
| [software-stack.md](image-prompts/software-stack.md) | `images/software-stack.png` |
| [speak-lifecycle.md](image-prompts/speak-lifecycle.md) | `images/speak-lifecycle.png` |
| [speech-path-overview.md](image-prompts/speech-path-overview.md) | `images/speech-path-overview.png` |
| [speech-prefer-fallback.md](image-prompts/speech-prefer-fallback.md) | `images/speech-prefer-fallback.png` |
| [speech-prefer-path.md](image-prompts/speech-prefer-path.md) | `images/speech-prefer-path.png` |
| [speech-vs-brain.md](image-prompts/speech-vs-brain.md) | `images/speech-vs-brain.png` |
| [state-machine-diagram.md](image-prompts/state-machine-diagram.md) | `images/state-machine-diagram.png` |
| [stt-fixture-labeling.md](image-prompts/stt-fixture-labeling.md) | `images/stt-fixture-labeling.png` |
| [terminal-sleep-volume.md](image-prompts/terminal-sleep-volume.md) | `images/terminal-sleep-volume.png` |
| [three-machines.md](image-prompts/three-machines.md) | `images/three-machines.png` |
| [transition-ambient-noticed.md](image-prompts/transition-ambient-noticed.md) | `images/transition-ambient-noticed.png` |
| [transition-happy-path.md](image-prompts/transition-happy-path.md) | `images/transition-happy-path.png` |
| [troubleshooting-flow.md](image-prompts/troubleshooting-flow.md) | `images/troubleshooting-flow.png` |
| [trust-boundaries.md](image-prompts/trust-boundaries.md) | `images/trust-boundaries.png` |
| [vision-degraded.md](image-prompts/vision-degraded.md) | `images/vision-degraded.png` |
| [vision-poll-loop.md](image-prompts/vision-poll-loop.md) | `images/vision-poll-loop.png` |
| [wake-roc.md](image-prompts/wake-roc.md) | `images/wake-roc.png` |
| [wake-word-training.md](image-prompts/wake-word-training.md) | `images/wake-word-training.png` |
| [ws-envelope.md](image-prompts/ws-envelope.md) | `images/ws-envelope.png` |

---

## Optional stand-in

The main repo’s `docs/comstar-banner.png` can temporarily live at `images/hero-banner.png` until Gemini generates a replacement.
