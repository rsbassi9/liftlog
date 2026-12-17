# LiftLog

LiftLog is a workout tracker that runs entirely in the browser. You log strength, bodyweight and cardio sessions, and it tracks PRs, shows progress charts, and gives coaching. Some of that coaching comes from rules in the app and some comes from Claude. It is plain HTML, CSS and JavaScript, with no backend and no build step.

## Features

**Logging**
- Start a workout, name it, add exercises and log sets (reps, weight, RPE; distance and duration for cardio)
- Supersets, dropsets and per-set notes
- New sets pre-fill from the previous set; completing a set starts the rest stopwatch
- Finish summary with duration, volume, set count and PR detection
- Templates (starting from one pre-fills targets from your last session), editing past sessions, repeating a workout
- Exercise picker with search, suggestions based on the workout name (e.g. "Push Day" suggests push exercises), per-exercise stats, and custom exercises tagged by muscle, movement pattern and equipment
- kg or lbs display (weights are stored in kg)

**History and progress**
- Searchable history with filters (this week, this month, PRs) and expandable session details
- Share a session as formatted text copied to the clipboard
- Progress tabs: key compound lifts with estimated 1RM and sparklines, a front/back body heatmap of 4-week set volume per muscle group, a 13-week calendar, weekly volume and frequency charts (Chart.js), per-exercise charts, rep-range PRs (1/3/5/8/10/12+ RM, Epley 1RM), and progress photos

**Rule-based coaching (runs locally, no API)**
- Fatigue flags (RPE rising without weight progress), PR-opportunity flags, volume-drop flags
- Plateau detection, with a suggested fix
- Split detection (PPL, Upper/Lower, Full Body, Bro Split)
- Next-session recommendation based on how recently each muscle was trained and its volume, plus a Quick Start
- In-session micro-coach and live PR flash as you type

**AI coaching (Claude)**
- Weekly debrief: a 3-4 sentence review of the week's sessions, muscle volume, split, PRs and flags
- 4-week plan builder: a 4-question wizard (days per week, goal, experience, equipment) that returns a structured JSON plan
- PR insight: a short analysis of one exercise's rep-range PRs

## How the AI coaching works

The browser builds a prompt from your logged data and sends it with `fetch` straight to `https://api.anthropic.com/v1/messages` using model `claude-sonnet-4-20250514`. There is no server in between. Responses are cached in localStorage: the weekly debrief per user per week, and PR insights per user per exercise.

**The requests have no API key.** They set only `Content-Type`. They do not set `x-api-key`, `anthropic-version` or the browser-access header, and the app has no setting where you can enter a key. The app was first built and run inside Claude.ai, which handled authentication for these calls. Opened as a standalone page, the AI features will fail. The rest of the app works without them.

## Data storage

Everything is saved in the browser's `localStorage` under keys prefixed with `ll_`, scoped per user: workouts, templates, custom exercises, unit preference, progress photos (as base64 JPEG), and cached AI output. Nothing is sent to a server except the prompts sent to the Anthropic API.

## Accounts

The start screen offers Google sign-in through Google Identity Services. The app decodes the ID token in the browser and uses it only to choose which local data profile to load. The token is not verified and nothing is synced. Each Google account gets its own profile on that device. A few email addresses are mapped in `app.js` to the original seeded profiles (Ham, Bassi, Jana), which load sample workout history the first time they are used.

The "Continue local demo" button only appears when `GOOGLE_CLIENT_ID` in `app.js` is empty. With the client ID committed in the repo, users must sign in with Google.

## Running it

Serve the folder from a local web server, then open `index.html`:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Google sign-in only works from origins listed for the OAuth client ID. To run it under your own origin, create a Google OAuth Web client and set `GOOGLE_CLIENT_ID` in `app.js`, or clear that value to use the local demo. You can also deploy the folder as static files (for example to Netlify or GitHub Pages).

## Files

- `index.html`, `app.js`, `style.css`: the current app
- `workout-tracker-v3.html`: the earlier single-file version (no Google sign-in)
- `LIFTLOG_PROJECT_BRIEF.md`: design and development notes

## Known limitations

- AI features need an authenticated path to the Anthropic API that the code doesn't provide (see above). Calling the API directly from a browser would also expose any key placed in client code.
- Data lives only in one browser on one device. There is no sync, no backup, and no export. Clearing site data deletes it.
- localStorage is limited to about 5 MB, and progress photos stored as base64 can fill it quickly.
- Google sign-in only selects a profile. It does not secure the data, and anyone using the same browser can read localStorage.
- Templates are saved without their set data. Targets are rebuilt from your last session when you start a template.
