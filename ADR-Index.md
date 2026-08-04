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
