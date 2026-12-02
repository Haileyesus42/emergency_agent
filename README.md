# Emergency Agent

A travel-safety prototype: one SOS press reaches the traveller's emergency contacts by voice call and WhatsApp, with the traveller's profile, location, and trip details attached.

Built for people travelling alone or abroad — the contact who answers needs to know who is in trouble, where they are, and how to reach them, without the traveller having to type any of it under stress.

> **Relationship to the LiveKit pipeline:** this repository is the original, VAPI-based implementation of the emergency calling flow. The outbound voice path has since been re-engineered in [`livekit_emergency_agent`](https://github.com/Haileyesus42/livekit_emergency_agent) (LiveKit + Telnyx, staged conversational agent, retry and SMS fallback). That repository is the current voice implementation; this one remains the reference for the data model, the web client, and the Flutter app.

---

## Contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Quick start](#quick-start)
- [API](#api)
- [Configuration](#configuration)
- [Demo data](#demo-data)
- [Further documentation](#further-documentation)

---

## What it does

- **SOS from the app or web client.** A single action posts an emergency signal for the signed-in traveller.
- **Richer context than a phone call.** The backend assembles a structured briefing — traveller identity, last known location and GPS fix, hotel, current trip, and the ordered contact list — before any message is sent.
- **Multi-channel delivery.** A voice call via VAPI using that briefing, plus a WhatsApp message via Twilio for contacts who cannot answer.
- **Emergency log.** Every trigger is recorded with its call SID and delivery outcome, so the response can be reviewed afterwards.
- **Profile and contact management.** Travellers maintain their own details and an ordered list of emergency contacts; the Flutter app and the web client share the same API.

## Architecture

```
Flutter app (emergency_app/)      Web client (frontend/)
              └────────────┬───────────────┘
                           ▼
              FastAPI backend (backend/)
        auth · profile · contacts · emergency log
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
     VAPI (voice call)          Twilio (WhatsApp)
             │                           │
             └────────► emergency contact ◄┘
```

SQLite by default via SQLAlchemy; swap `DATABASE_URL` for Postgres without code changes.

## Repository layout

```
backend/
  main.py                 FastAPI app, SOS webhook, VAPI webhook, log endpoints
  models/                 User, EmergencyContact, TravelHistory, EmergencyLog
  routes/                 /auth, /user, /user/emergency-contacts
  services/               VAPI, WhatsApp, users, contacts, travel
  schemas/                Pydantic request/response models
frontend/                 Static web client (login, profile, contacts)
emergency_app/            Flutter client for iOS/Android
QUICKSTART.md             Walkthrough of the prototype as it was demoed
FLUTTER_CONVERSION_GUIDE.md  Notes on moving the web UI to Flutter
VAPI_TIMEOUT_TROUBLESHOOTING.md  Diagnosing VAPI call timeouts
test_vapi_*.py, test_whatsapp_fallback.py  Manual integration probes
```

## Quick start

Requires Python 3.10+.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # add Twilio/VAPI credentials, or leave placeholder values
uvicorn backend.main:app --reload --port 8000
```

The backend serves the web client itself, so opening <http://localhost:8000> is enough — no separate frontend server is required. API docs: <http://localhost:8000/docs>.

The Flutter client runs independently:

```bash
cd emergency_app
flutter pub get
flutter run
```

Set `baseUrl` in `emergency_app/lib/config/api_config.dart` to match your backend (`10.0.2.2` for the Android emulator, your LAN IP for a physical device).

## API

| Method | Path | Description |
|---|---|---|
| `POST` | `/auth/login` · `/auth/logout` | Session handling |
| `GET` `PUT` | `/user/profile` | Read or update the traveller profile |
| `GET` `PUT` | `/user/emergency-contacts` | Ordered emergency contacts |
| `POST` | `/emergency/webhook` | Trigger an SOS for a user |
| `GET` | `/emergency/logs` | Paginated emergency log |
| `POST` | `/vapi/webhook` | Call-status callback from VAPI |
| `GET` | `/health` | Liveness |

## Configuration

Copy `.env.example` to `.env` in the repository root (the backend loads it explicitly from there):

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | SQLAlchemy URL; defaults to local SQLite |
| `SECRET_KEY`, `ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES` | JWT settings |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_MESSAGING_SERVICE_SID` | WhatsApp delivery |
| `VAPI_API_KEY`, `VAPI_ASSISTANT_ID`, `VAPI_PHONE_NUMBER_ID` | Voice calls |
| `VAPI_WEBHOOK_SECRET` | Verification of VAPI callbacks |

Leaving the Twilio/VAPI values as placeholders is supported for UI work: the SOS flow records the attempt and logs the failure instead of crashing.

## Demo data

The backend seeds mock travellers and contacts on first run. Sign in with `haile` / `1234` (or `traveler1` / `1234`). These credentials exist for the demo only — delete the seeding calls in `backend/main.py` before deploying anywhere real.

## Further documentation

| Document | Contents |
|---|---|
| [`QUICKSTART.md`](QUICKSTART.md) | Original end-to-end walkthrough of the prototype |
| [`emergency_app/README.md`](emergency_app/README.md) | Flutter client setup |
| [`VAPI_TIMEOUT_TROUBLESHOOTING.md`](VAPI_TIMEOUT_TROUBLESHOOTING.md) | Diagnosing VAPI call timeouts |
| [`livekit_emergency_agent`](https://github.com/Haileyesus42/livekit_emergency_agent) | Current voice-calling implementation |
