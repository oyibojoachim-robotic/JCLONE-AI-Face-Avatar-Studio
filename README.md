# JCLONE — AI Face Avatar Studio

**Your face. Your digital identity. Your creative world.**

JCLONE is a consent-first web application concept for creating and using an approved digital avatar across photo, video, and avatar-call experiences.

## Run the prototype

This is a static, responsive frontend. Open `index.html` in a modern browser, or serve this directory with any static web server. No build step or API key is required.

## Included experience

- Responsive workspace dashboard with avatar and creation overview.
- My Clones gallery with realistic and stylized avatar concepts.
- Face Capture flow with local image selection, file-size checks, and explicit consent confirmation.
- Photo and Video Studio screens with configurable demo controls and AI-generated media labels.
- Live Avatar call preview with persistent AI-avatar disclosure and simulated call controls.
- Voice Studio and privacy/account settings.
- Mobile-friendly navigation and interactive success/error feedback.

## Important prototype limitations

This repository currently contains a **frontend-only prototype**. It does not create actual face models, generate images or videos, clone voices, authenticate users, store data, or connect video calls. Creation and call actions are simulated. The selected face image is not uploaded or transmitted; it remains a browser-local file selection and is not analyzed. The avatar illustrations and recent creations are UI mockups.

For a production implementation, add a secure backend and vetted providers, with explicit informed consent, verified authorization for third-party likenesses, robust deletion and retention controls, encryption, abuse reporting, visible provenance/watermarking, and strict safeguards against impersonation, fraud, non-consensual sexual imagery, and deceptive calls. Do not process a minor's likeness for deceptive or inappropriate content. Obtain legal and privacy review before handling biometric data.

## Suggested next architecture

- **Web:** React + TypeScript, responsive desktop/mobile application.
- **Android:** Kotlin client using the same authenticated API.
- **API:** Python FastAPI with PostgreSQL and short-lived, scoped access tokens.
- **Media:** Private encrypted object storage with signed uploads, retention policies, and deletion workflows.
- **Realtime:** WebRTC with an explicit AI-avatar indicator visible to all participants.
- **AI integrations:** Provider adapters behind consent and policy checks; no provider should receive media before authorization is recorded.

## Safety principles

1. Only create avatars from a face the user owns or has clear permission to use.
2. Require an affirmative consent step before any future server-side processing.
3. Clearly label generated media and disclose avatar use to every call participant.
4. Provide understandable access, export, and deletion controls for sensitive face data.
5. Never support secret capture, identity fraud, or deceptive impersonation.

