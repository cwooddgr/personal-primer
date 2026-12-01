# Personal Primer

A multi-user web app that delivers one daily intellectual encounter (music, an image, and a text, plus framing) organized into week-long thematic arcs. Tier 2. The philosophy is formation over education: one intentional encounter a day, with no testing, grading, or streaks.

## Commands

```sh
cd functions && npm run build     # tsc for Cloud Functions
cd hosting && npm run build       # tsc plus vite build for the React app
cd hosting && npm run dev         # frontend dev server (port 5173)
firebase emulators:start
```

There are no tests or lint. Deploys go through `firebase deploy` (production). Before a first deploy, set the secret with `firebase functions:secrets:set ANTHROPIC_API_KEY`, and make sure the `web_search` tool is enabled for the Anthropic API account in the developer console, or bundle generation fails.

## Docs

| Topic | File |
|---|---|
| Data model, auth flow, courses and arcs, daily bundle, generation, conversation, memory, API endpoints, and key files | `docs/architecture.md` |
| First-time Firebase setup and adding users | `docs/setup.md` |
| Why the 2024-era design was rebuilt | `REBUILD-SPEC.md` |

## Rules that aren't obvious from the code

- All user data lives under `/users/{userId}/`, and every function in `functions/src/utils/firestore.ts` takes `userId`. `/allowedEmails` is the registration whitelist; add a user there (`docs/setup.md`).
- A season ("Course" in the UI) is 12 arcs of 7 days, planned in one LLM call. One season and one arc are active per user at a time.
- Bundles are keyed `(arcId, dayInArc)`, not by calendar date, and arc progression counts only `engaged` bundles.
- `GET /api/today` never generates inline. It creates a `pending` bundle, and the `bundleGenerator` Firestore trigger does one `web_search` call with a `submit_bundle` tool. Framing text comes from that same call, so it always matches the artifacts.
- Music URLs come from the model; image URLs come from the Wikimedia Commons API.
- No artifact or creator repeats within 30 days; recent exposures are passed to the model.
- Session end, arc end, and voice-preference changes are model tool calls (`conclude_session`, `conclude_arc`, and `update_voice_preference`), not text markers.
