# Privacy Model

This device has a camera and a microphone pointed at your home. The boundaries are deliberate.

![Privacy boundaries](images/privacy-boundaries.png)

<!-- PLACEHOLDER: privacy-boundaries.png -->

---

## Phase 1 promises

1. **Wake word and capture stay on the Pi.** Audio is held in a rolling in-memory buffer and never persisted by default. After VAD end, utterance PCM is POSTed over LAN to the STT endpoint in use (Ada when Reach speech is enabled; otherwise often `127.0.0.1`).
2. **No inference leaves the LAN.** Vision, orchestration, and (when enabled) speech compute run on the AI server. Nothing goes to the public cloud in Phase 1. PCM leaving the Pi for Ada speech is the **same trust boundary** as CPAI frames.
3. **Camera frames are transient.** Sent to CodeProject.AI for inference, not written to disk by COMSTAR.
4. **Face descriptors live in CodeProject.AI**, on your server, under `userid`s you chose.
5. **Transcripts are session-scoped** and retained under AO's session memory policy — configure retention there.
6. **There is a hardware kill.** Wire a physical switch or use the mic array's mute. Software mute is not a promise you can make to a guest.

![Data flow privacy](images/privacy-data-flow.png)

<!-- PLACEHOLDER: privacy-data-flow.png -->

---

## Immediate stop

```bash
systemctl --user stop comstar-bridge comstar-audio comstar-kiosk comstar-stt comstar-tts
systemctl --user disable comstar-bridge comstar-audio comstar-kiosk comstar-stt comstar-tts
```

Network isolation: unplug Ethernet / disable Wi-Fi on the Pi to confirm offline fallback lines still play.

---

## LAN binding

Production WebSockets bind `127.0.0.1` only. Binding to the LAN requires the [triple gate](Security#lan-binding-triple-gate). Production configs ship with `dev.bind_lan: false`.

---

## Guest / stranger mode

Unrecognised faces get restricted overlays — no Home Assistant, no Google, no terminal control. See [Attention Model](Attention-Model).

---

## Related pages

- [Security](Security)
- [ADR 0003](ADR-0003-Speech-on-Ada)
- [Runbook](Runbook)
- [Contracts](Contracts)
