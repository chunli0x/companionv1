# Companion

An offline, on-device AI pet. It listens, generates a reply, checks it, and
speaks — entirely on local hardware, with no network connection.

Website: [offline.pet](https://offline.pet)

## Pipeline

The runtime runs a four-stage loop on-device:

1. **Speech recognition** — a local model transcribes microphone audio to text.
2. **Generation** — a small local language model writes a reply.
3. **Safety check** — every generated line is reviewed on-device before it is
   spoken; a line that fails is replaced with a safe fallback.
4. **Speech synthesis** — a local text-to-speech model renders the reply.

![Companion architecture](architecture.png)

## Input handling

- **Wake word** — the device responds only when addressed by name; it ignores
  background speech and strips the name from the reply.
- **Voice activity detection** — non-speech audio is filtered before
  transcription, reducing false transcriptions in noisy environments.
- **Resampling** — microphone input is resampled to the model rate at
  44.1 kHz, 48 kHz, and 16 kHz.

## Memory

Structured, bounded fields: name, family, home, likes, dislikes. Values are
validated before they are stored.

## Hardware

- Jetson Orin Nano (v2)
- Raspberry Pi 5, 8 GB (v1)
- USB microphone
- USB speaker
- Fully offline — no Wi-Fi, no cloud, no subscription

## Privacy

Speech is processed locally and never uploaded. Owner data stays on the device
and can be cleared at any time.

## Roadmap

v2 runs on a Jetson Orin Nano: more onboard compute for a larger model, vision,
and movement. v1 runs on a Raspberry Pi 5.

- **Jetson Orin Nano:** the four-stage loop (listen, generate, check, speak)
  moves over with headroom to spare.
- **Vision:** an onboard camera, so it sees what it is looking at.
- **Movement:** four legs, walking fully on-device.
- **Safety hardening:** the safety layer is measured honestly — scored on a
  held-out set it never saw. It clears every rule at an ~8% false-block rate.
- **Learning:** the learning path stays human-guided. The language model
  ships unmodified and out-of-the-box; what improves is a separate judgment
  layer fed by consented feedback.
- **V3 dock:** a charging dock that is also the one place optional, consented
  data can leave the device, closing the learning loop.

## Resources

- Website — [offline.pet](https://offline.pet)
- Safety results — [RESULTS.md](RESULTS.md)
- Walking (simulation) — [SIM-RESULTS.md](SIM-RESULTS.md)
- Training — [Capture](https://capture.fun)

## Status

v1 runs offline. The safety layer measures an ~8% false-block rate on a
held-out set, with every rule clearing its recall target — see `RESULTS.md`
for the full numbers and method.
