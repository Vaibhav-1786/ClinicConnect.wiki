## Google Sign-In

The backend supports Google ID-token authentication. The frontend uses `VITE_GOOGLE_CLIENT_ID`.

## SMTP

SMTP is used for account recovery and OTP email flows.

## OpenRouter

The AI assistant can use OpenRouter through `OPENROUTER_API_KEY` and `OPENROUTER_MODEL`. The security policy notes that user messages are sent to this third-party provider when the AI assistant is enabled.

## WebRTC

Video consultation uses WebRTC with STUN and HTTP long-poll signalling. The project documentation notes that TURN is not currently configured.

## PWA

The frontend uses `vite-plugin-pwa` and provides an installable PWA with an offline app shell and read-only offline receptionist queue.