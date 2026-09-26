# Setup and user management

> **Author:** Claude Code (coder) · **Date:** 2026-09-26 · **Status:** moved verbatim from `CLAUDE.md` when it was slimmed (decided-by-user 2026-09-26); provenance stamps inside the text are the originals.

## First-Time Setup

1. Create a Firebase project at console.firebase.google.com
2. Enable Firestore, Authentication (Email/Password), and Functions
3. Copy `hosting/.env.example` to `hosting/.env` with your Firebase config
4. Enable the `web_search` tool on your Anthropic API account
5. Run `firebase functions:secrets:set ANTHROPIC_API_KEY`
6. Deploy security rules and indexes: `firebase deploy --only firestore`
7. Add allowed emails to the `/allowedEmails` collection in Firestore

The first course is planned automatically on a user's first visit — no seed script is needed.

## Managing Users

### Adding a new user
1. Add their email to `/allowedEmails/{email}` in the Firestore Console
2. The user can then register via the signup form
