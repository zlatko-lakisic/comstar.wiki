# ADR 0009 — Proactive announcements

**Status:** Accepted (M10.0 ground truth)  
**Date:** 2026-08-07  
**Milestone:** M10

---

## Context

M10 adds proactive announcements. Generating text may need an AO turn while a
terminal `SessionBridge` for that identity is already open.

---

## Decision

Prefer an **intent-only queue** — do not open a second `SessionBridge` for
announce generation when a terminal session already owns that identity.
Delivery timing and session ownership rules live in the full ADR.

Full text: `docs/adr/0009-proactivity.md` in the main repo.

---

## Related

- [ADR Index](ADR-Index)
- [ADR 0010](ADR-0010-Text-Channel)
