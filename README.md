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

The AI features use your own Anthropic API key (bring your own key). To set it, tap the account chip next to the LiftLog logo, paste your key into **Anthropic API key**, and press **Save key**. You can get a key from the [Anthropic Console](https://console.anthropic.com/); usage is billed to your Anthropic account.

The browser builds a prompt from your logged data and sends it with `fetch` straight to `https://api.anthropic.com/v1/messages` using the model selected in the Account modal. There is no server in between. Each request sends the `x-api-key`, `anthropic-version: 2023-06-01` and `anthropic-dangerous-direct-browser-access: true` headers. Responses are cached in localStorage: the weekly debrief per user per week, and PR insights per user per exercise.

The key is stored only in this browser's `localStorage` (key `ll_anthropic_api_key`) and is sent only to `api.anthropic.com`. It is shared by every profile in that browser and is not removed on log out; use **Clear key** to remove it. If no key is set, the AI features show a message asking you to add one, and a rejected key or API error is shown in place of the result. The rest of the app works without a key.

### Choosing the model

Under **Claude model** in the Account modal, pick `claude-sonnet-4-5` (the default), `claude-opus-4-5` or `claude-haiku-4-5`, then press **Save model**. You can also type any model ID into the custom field. If it is filled in, it overrides the dropdown, and clearing it goes back to the dropdown choice. The choice is stored in `localStorage` (`ll_ai_model` and `ll_ai_model_custom`) and, like the API key, applies to every profile in that browser. A custom ID isn't checked by the app; if the API rejects it, the error shows in place of the AI result.

## Data storage

Everything is saved in the browser's `localStorage` under keys prefixed with `ll_`, scoped per user: workouts, templates, custom exercises, unit preference, progress photos (as base64 JPEG), and cached AI output. The Anthropic API key, if you add one, is stored once per browser rather than per user. Nothing is sent to a server except the prompts (and your key) sent to the Anthropic API.

### Exporting your data

Open the Account modal and press **Download my data**. That downloads `liftlog-export-<profile>-<YYYY-MM-DD>.json` with the signed-in profile's stored keys, including their full values: workouts, templates, custom exercises, unit preference, split and split library, UI/onboarding flags, progress photos (with the base64 image data, so the file can be large), and cached AI debriefs and PR insights. The file looks like `{ app, exportedAt, profile, data: { "<localStorage key>": value, ... } }`. It never includes browser-wide keys: the Anthropic API key, the Google sign-in session, or the model setting. Export only covers the signed-in profile; to export another profile, sign in as that account.

### Importing your data

Open the Account modal and press **Import data**, then choose a file made by **Download my data**. The app checks that the file is valid JSON with `app: "LiftLog"`, a `profile` name and a `data` object, then asks you to confirm. The confirmation shows the profile name and export date from the file. If you confirm, the signed-in profile's existing data is cleared and replaced with the file's data, and the app reloads so the imported workouts, templates, custom exercises, splits, PRs and photos show up straight away.

- Data always goes into the profile you're signed in to. Keys are renamed from the file's profile to yours, so you can restore a backup on another device or move data between accounts.
- Only the per-profile keys that export writes are imported (workouts, templates, custom exercises, unit, split, split library, UI/onboarding flags, photos, cached AI debriefs and PR insights). Anything else in the file is skipped, including any API key, sign-in session or model setting, even if someone added one by hand.
- Import is refused while a workout is being logged or edited. Finish or discard it first.
- A file that isn't JSON, isn't a LiftLog export, has workouts/templates/photos/custom exercises in the wrong format, or has no profile data is rejected with a message, and nothing changes.
- If the browser runs out of storage partway through (large photo sets can do this), the previous data is put back and an error is shown.
- Import replaces data rather than merging it, and can't be undone. Download your current data first if you might want it back.

## Accounts

The start screen offers Google sign-in through Google Identity Services. The app decodes the ID token in the browser and uses it only to choose which local data profile to load. The token is not verified and nothing is synced. Each Google account gets its own profile on that device. `LEGACY_PROFILE_CLAIMS` in `app.js` can optionally map Google account emails to the original seeded profiles (Ham, Bassi, Jana), which load sample workout history the first time they are used. It is empty in this repo, so by default every account gets its own new profile.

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

- The API key sits in plain text in localStorage, so anyone with access to this browser, or any script running on the page, can read it. Use a key you can revoke, and clear it on shared devices.
- Data lives only in one browser on one device. There is no sync or automatic backup. You can download a JSON export and import it again later (see above), but that is manual. Import replaces the profile's data instead of merging it. Clearing site data deletes everything that hasn't been exported.
- localStorage is limited to about 5 MB, and progress photos stored as base64 can fill it quickly.
- Google sign-in only selects a profile. It does not secure the data, and anyone using the same browser can read localStorage.
- Templates are saved without their set data. Targets are rebuilt from your last session when you start a template.
