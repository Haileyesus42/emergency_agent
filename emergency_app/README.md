# Emergency Agent — Flutter client

The mobile client for the Emergency Agent backend: sign in, review your profile and emergency contacts, and trigger an SOS.

## Screens

| Screen | File | Purpose |
|---|---|---|
| Login | `lib/screens/login_screen.dart` | Username/password against `POST /auth/login` |
| Home | `lib/screens/home_screen.dart` | SOS button and current status |
| Contacts | `lib/screens/contacts_screen.dart` | Ordered emergency contacts |
| Profile | `lib/screens/profile_screen.dart` | Traveller details and location |

State is held in `provider` providers under `lib/services/`; the session token is stored with `flutter_secure_storage`.

## Requirements

- Flutter 3.10+ (`sdk: '>=3.0.0 <4.0.0'`)
- A running backend — see the [repository README](../README.md)

## Run

```bash
flutter pub get
flutter run
```

The API base URL is a compile-time constant in `lib/config/api_config.dart`:

```dart
static const String baseUrl = 'http://localhost:8000';
```

Use `http://10.0.2.2:8000` for the Android emulator, or your machine's LAN IP for a physical device. Android blocks cleartext HTTP by default; for development either allow it in the manifest or point the app at an HTTPS endpoint.

## Sign in

Demo credentials come from the backend's seeded data: `haile` / `1234`. They exist for development only.

## Notes

- The app talks to the backend over plain HTTP and does not pin certificates — acceptable for a prototype, not for release.
- Location is read with `geolocator` and sent with the SOS so the backend briefing can include a GPS fix.
- `README_FLUTTER.md` in this directory records the migration from the web client.
