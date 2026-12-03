# Sunwai (सुनवाई) — Live Multilingual Captions for Pune Metro Announcements

> **"The metro already announces everything. Sunwai makes sure everyone hears it."**
>
> *Stage 1 Architecture & Build Plan — Build with Gemini: Pune Metro Edition (5 Dec 2026)*  
> *Challenge Theme: Civic and Community Tools (Accessibility + Local Languages)*  
> *Note: Per hackathon rules, this repository contains only the problem spec, architecture plan, and build schedule. All prototype code will be written live on the train on 5 Dec 2026.*

---

## 1. The Problem
Everything a Pune Metro rider needs to know — next station, door side, delays, platform changes, and safety advisories — arrives through a single channel: **a PA speaker in Marathi, Hindi, and English, at speed, over the noise of a moving coach.**

- **63M+ deaf and hard-of-hearing Indians** receive zero information from the PA system.
- **Non-Marathi commuters** (Hinjewadi's IT workforce, students, patients, tourists) struggle to catch rapid Marathi/Hindi station calls.
- **Everyday riders** with headphones, phone calls, or crowded coaches routinely miss stops and disruption notices.

Existing transit apps display static timetables. They cannot hear what the train is actually announcing in real time.

---

## 2. How Gemini Solves It
We treat **the train's PA audio as the live sensor** — requiring zero Maha-Metro API integration.

```text
[Coach PA Audio]
       │ (16 kHz PCM, VAD-trimmed ~6s chunks, store-and-forward queue)
       ▼
[Phone PWA] ──WebSocket──▶ [Cloud Run Relay] ──WSS (BidiGenerateContent)──▶ [Gemini Live API (gemini-4-live)]
       │                                                                            │
       │                                          Domain Context: Pink Line sequence, Civil Court interchange,
       │                                          Maha-Metro announcement templates (send_context_update)
       │                                                                            │
       ▼                                                                            ▼
[QR "Caption Hotspot" Room] ◀─────────────── Structured JSON Event ◀────────────────┘
       │                                     (NEXT_STATION | ARRIVAL | PLATFORM_CHANGE | DELAY | SAFETY)
       ▼
[Nearby Rider Phones] — Live captions in English / हिंदी / मराठी + high-contrast banner + haptics
```

### Core Gemini Capabilities Used
1. **Real-Time Native Audio Streaming (`gemini-4-live`)**: Streams 16 kHz PCM audio with `thinking_level: MINIMAL` for sub-second caption updates.
2. **Domain-Constrained Decoding**: System instructions inject the Pink Line (Civil Court ↔ Maan/Hinjewadi) station sequence, direction, and Maha-Metro announcement patterns—plus dynamic `send_context_update` calls—so noisy Marathi/Hindi speech resolves to valid station names with a confidence score instead of hallucinating.
3. **Structured Event Extraction**: Every utterance is forced into a strict JSON schema:
   ```json
   {
     "type": "NEXT_STATION | ARRIVAL | PLATFORM_CHANGE | DELAY | SAFETY | EMERGENCY",
     "station": "Civil Court",
     "direction": "Towards Maan (Hinjewadi) | Towards Civil Court",
     "urgency": "low | medium | high",
     "confidence": 0.92,
     "language": "en | hi | mr",
     "captions": {
       "en": "Next station: Civil Court (Interchange for Purple & Aqua Lines)",
       "hi": "अगला स्टेशन: सिविल कोर्ट",
       "mr": "पुढील स्टेशन: सिव्हिल कोर्ट"
     }
   }
   ```
4. **Deduplication & Urgency Prioritization**: Ignores non-service ads/chatter, deduplicates repeated announcements, and surfaces safety/platform-change alerts above routine calls.
5. **Designed for Tunnels & Dead Zones**: On-device Voice Activity Detection (VAD) trims silence, a store-and-forward queue buffers chunks across signal drops, and a timetable-anchored predictor keeps the banner honest (`Next: Civil Court — estimated`) inside underground stretches.

---

## 3. Why It Stands Out ("Caption Hotspot")
- **Zero Integration Risk**: No external transit APIs or datasets required; works on any Indian metro, suburban rail, bus stand, or airport PA on day one.
- **One Listener, Many Readers**: One phone captures and processes audio; a scannable **QR code** shares the live caption room to neighboring passengers' phones at minimal bandwidth—turning accessibility into shared coach infrastructure.
- **Privacy by Design**: Ephemeral in-session audio processing only; zero audio storage, no accounts, and auto-expiring rooms.

---

## 4. Two-Hour Train Build Scope (5 Dec, 11:00 AM – 1:00 PM)

| In Scope (MVP on Cloud Run) | Deliberately Out of Scope |
| :--- | :--- |
| Single-page web app deployed on Google Cloud Run | User accounts, login, or ride history |
| Mic capture with VAD + ~6s chunked WebSocket relay | Multi-city / other Pune Metro lines |
| Gemini Live API → structured JSON events + Pink Line context | On-device offline ASR models |
| Full-width `NEXT STATION` banner + urgency alert cards | Ad-filtering ML classifier |
| Instant `EN / हिंदी / मराठी` toggle + high-contrast mode + haptics | Full TTS audio narration |
| QR code live shared-room sync across phones | Historical analytics dashboard |
| Tunnel fallback (store-and-forward + timetable predictor + recorded clip fallback) | Native iOS/Android binaries |

### Execution Timeline (120 Minutes)
- **10:30–11:00 (Boarding)**: Verify Cloud Run env vars, test mic permissions, capture one real coach announcement.
- **11:00–11:25**: Mic → WebSocket → Cloud Run → Gemini Live API raw streaming output.
- **11:25–11:50**: Enforce JSON event schema + Pink Line station priors + confidence scoring.
- **11:50–12:15**: High-contrast banner UI, `EN / हिंदी / मराठी` switcher, event-specific haptic patterns.
- **12:15–12:35**: QR shared-room broadcast + tunnel/offline predictor fallback.
- **12:35–12:50**: Redeploy public Cloud Run service + verify fallback reference clip button.
- **12:50–13:00**: Rehearse 60-second live/airplane-mode demo for Metro Bhavan jury.
