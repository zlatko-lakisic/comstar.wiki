# ADR Index

Architecture Decision Records for COMSTAR. Full text also lives in `docs/adr/` in the main repo.

![ADR timeline](images/adr-timeline.png)

<!-- PLACEHOLDER: adr-timeline.png -->

---

## Accepted decisions

| # | Title | Status | Date | One-liner |
|---|---|---|---|---|
| [0001](ADR-0001-Audio-Routing) | Audio routing | Accepted | 2026-08-02 | Kiosk (Chromium) is the TTS sink |
| [0002](ADR-0002-Render-Path) | Avatar render path | Accepted (interim) | 2026-08-02 | Local HTMLAudio/SVG now; no streamed frames in Phase 1 |
| [0003](ADR-0003-Speech-on-Ada) | Speech compute on Ada | Accepted | 2026-08-03 | Prefer Reach `SpeechClient` sidecars; env URL fallback |
| [0004](ADR-0004-Terminal-Control) | Terminal control | Accepted | 2026-08-03 | Sleep + volume via tunnelled `client.terminal` MCP |
| [0005](ADR-0005-LDAP-Identity) | FreeIPA identity binding | Accepted | 2026-08-03 | IPA `uid` + `comstarFaceId`; biometrics stay in CPAI |
| [0006](ADR-0006-House-Presence-HA) | House presence via HA | Accepted | 2026-08-05 | `person.*` is who’s-home; not hallway FSM |
| [0007](ADR-0007-Full-Duplex-AEC) | Full-duplex + AEC | Accepted | 2026-08-05 | Default `half` until AEC barge-in is proven |
| [0008](ADR-0008-TTS-Engine) | TTS engine | Proposed | 2026-08-07 | Kokoro on Ada; Piper fallback on Pi |
| [0009](ADR-0009-Proactivity) | Proactive announcements | Accepted | 2026-08-07 | Intent queue; no second SessionBridge |
| [0010](ADR-0010-Text-Channel) | Text channel | Accepted | 2026-08-07 | Telegram; distinct session ids from terminal |
| [0011](ADR-0011-Road-VPN) | Road VPN phone-home | Accepted | 2026-08-07 | OpenVPN/L2TP via NM; at-home = local CIDRs |
| [0012](ADR-0012-Admin-Network) | Admin host network | Accepted | 2026-08-07 | Wi‑Fi + IPv4 via whitelisted nmcli |
| [0013](ADR-0013-AO-mTLS-Ada) | AO Reach mTLS | Accepted | 2026-08-07 | HTTPS + client certs; Admin AO pairing |
| [0014](ADR-0014-Fallback-Hotspot) | Offline SoftAP | Accepted | 2026-08-07 | `COMSTAR-<host>` open AP at `10.87.65.1` |
| [0015](ADR-0015-Native-Channels) | Native multi-channel | Accepted | 2026-08-07 | TG + WA Cloud + signal-cli; QR pairing; no OpenClaw |
| [0016](ADR-0016-Nextcloud) | Nextcloud productivity | Accepted (spike) | 2026-08-07 | Tunnel MCP complements Google accounts |

---

## How to add an ADR

1. Write `docs/adr/NNNN-title.md` in the main repo (Context → Decision → Consequences).
2. Mirror a wiki page here and link it from this index.
3. Update [Contracts](Contracts) if the decision closes a SPEC option.

---

## Related pages

- [Architecture](Architecture)
- [Software Stack](Software-Stack)
- [Contracts](Contracts)
