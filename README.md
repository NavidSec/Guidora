# Guidora

Guidora is a consultation-booking platform: specialists (legal, academic, career, and similar) register, set their session lengths and prices, and clients book appointments with them through an Android app.

It started as an academic project and is still in active development. The interesting part for me was wiring a real mobile client to a backend I control end to end.

## Structure

- `client/` — Android app in Kotlin, Retrofit for API calls
- `server/` — Python backend with FastAPI and JWT authentication

The client and server talk over REST with JSON payloads.

## What works so far

- User authentication and onboarding
- Expert registration
- Appointment scheduling
- Pricing configuration for consulting services

Still planned: in-app payments, voice consultations, and a rating system.

## License

MIT. See [LICENSE](LICENSE).
