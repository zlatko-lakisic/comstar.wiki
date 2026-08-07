# ADR 0006 — House presence via Home Assistant person entities

**Status:** Accepted  
**Date:** 2026-08-05  
**Milestone:** Phase 2 (P2.1)

---

## Context

ADR 0005 deferred HA presence mapping. The household already tracks people as
Assist-exposed `person.*` entities. COMSTAR needs an authoritative “who’s home”
snapshot without driving the hallway attention FSM from house cameras.

---

## Decision

1. Source of truth for house presence is Home Assistant `person.*` (optionally `zone.home`).
2. COMSTAR uid → HA entity via yaml aliases; auto-discover Assist-exposed people.
3. Do not drive hallway attention from house cams in this ADR.

Full text: `docs/adr/0006-house-presence-ha.md` in the main repo.

---

## Related

- [ADR Index](ADR-Index)
- [Directory Identity](Directory-Identity)
