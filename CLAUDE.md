# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal Primer is a multi-user web application that delivers a single, thoughtful daily intellectual encounter. It curates three artifacts daily (music, image, text) plus framing text, organized into week-long thematic "arcs."

**Core philosophy:** Formation over education, one intentional encounter per day, no testing/grading/streaks.

The project was re-architected from an earlier 2024-era design; see `REBUILD-SPEC.md` for the rationale and the shape of that change.

## Tech Stack

- **Frontend:** React 18 + Vite (in `hosting/`)
- **Backend:** Node.js 20 / TypeScript with Firebase Cloud Functions v2 (in `functions/`)
- **Database:** Firebase Firestore
- **LLM:** Anthropic Claude API (`claude-opus-5-5`, since 2026-09-22) via `@anthropic-ai/sdk`, using the `web_search` server tool for artifact discovery and verification
- **Authentication:** Firebase Auth (multi-user with email whitelist)

## Build and Deploy Commands

```bash
# Install dependencies
cd functions && npm install
cd hosting && npm install

# Set the API secret (required before deploy)
firebase functions:secrets:set ANTHROPIC_API_KEY

# Local development
cd hosting && npm run dev          # Frontend dev server (port 5173)
firebase emulators:start           # Firebase emulators

# Build
cd functions && npm run build      # Compile TypeScript
cd hosting && npm run build        # Build React app

# Deploy
firebase deploy                    # Deploy everything
firebase deploy --only functions   # Deploy only functions
firebase deploy --only hosting     # Deploy only hosting
firebase deploy --only firestore   # Deploy security rules + indexes
```

**Deploy prerequisite:** the `web_search` tool must be enabled on the Anthropic API account (developer console settings). Bundle generation fails without it.

## Docs map

| Topic | File |
|---|---|
| Architecture: data model, auth flow, courses and arcs, daily bundle, generation, conversation, memory, API endpoints, key files | `docs/architecture.md` |
| First-time Firebase setup, adding users | `docs/setup.md` |
| Why the 2024-era design was rebuilt | `REBUILD-SPEC.md` |

## Architecture in brief

- All user data lives under `/users/{userId}/` (seasons, arcs, dailyBundles, exposures, conversations, sessionInsights); `/allowedEmails` is the registration whitelist. Every `functions/src/utils/firestore.ts` function takes `userId`.
- A season ("Course" in the UI) is 12 arcs of 7 days, planned in one LLM call. Bundles are keyed `(arcId, dayInArc)`, not calendar date.
- `GET /api/today` never generates inline: it creates a `pending` bundle and the `bundleGenerator` Firestore trigger (`functions/src/triggers/bundleTrigger.ts`) does one `web_search` call with a `submit_bundle` tool; image URLs come from the Wikimedia Commons API.
- Session and arc end, and voice-preference changes, are model tool calls (`conclude_session`, `conclude_arc`, `update_voice_preference`), not text markers.
- Adding a user: add their email to `/allowedEmails/{email}` in Firestore (details in `docs/setup.md`).

## Key Constraints

- No artifact or creator repeats within a 30-day window (recent exposures are passed to the model)
- Music URLs come from the model; image URLs are resolved via the Wikimedia Commons API
- Framing text is produced in the same call as artifact selection, so it always matches what is displayed
- Bundle generation runs out-of-band in a Firestore trigger; `GET /api/today` is non-blocking
- Bundle identity is `(arcId, dayInArc)`; arc progression counts only `engaged` bundles
- One season active at a time, 12 arcs per season, 7 days per arc
- One arc active at a time per user

