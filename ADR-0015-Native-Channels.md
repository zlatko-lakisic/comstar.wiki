# ADR 0015 — Native multi-channel messaging

**Status:** Accepted  
**Date:** 2026-08-07

| Provider | Backend |
|---|---|
| Telegram | Bot API |
| WhatsApp | Meta Cloud API only (no Baileys) |
| Signal | signal-cli HTTP JSON-RPC |

Pairing uses the same kiosk `pairing.qr` UX as Google. **OpenClaw is not the messaging plane.**

Full text: `docs/adr/0015-native-channels.md` in the main repo.
