# Heavy Duty

A Mike Mentzer HIT workout tracker. Log, track and analyse your Heavy Duty training - built as a single-file PWA. No account, no server, no subscriptions.

**[Open the app →](https://guifioreze.github.io/HeavyDuty/)**

> Cópia pessoal (fork) de [zeroaid/HeavyDuty](https://github.com/zeroaid/HeavyDuty), licença MIT, mantida por [guifioreze](https://github.com/guifioreze/HeavyDuty) na branch `custom`. Todo o crédito pelo app original é do autor, ZeroAid.

---

## What is Heavy Duty?

Heavy Duty is Mike Mentzer's High Intensity Training methodology - brief, brutal, and basic. One working set per exercise, taken to absolute muscular failure, with full recovery between sessions. No junk volume, no guesswork.

This app gives you everything you need to follow the system. Consolidated and Legacy splits with a full exercise library, progressive overload tracking, rest-pause logging, exercise variations, custom workouts, and an in-app guide with form cues and Mentzer quotes for every movement. Log your active recovery sessions with photos and let Claude pull your equipment stats (distance, speed, heart rate, calories) straight from the display. AI-powered training analysis, overload trends and HIT-specific coaching - all running locally in your browser with your own API key.

---

## Features

### Workout Tracking
- **Workout logging** - full Heavy Duty exercise library covering HD I, HD II, HIT Mentzer Way and Consolidated routines, plus custom workouts
- **Exercise variations** - for exercises like Pec Deck / Dumbbell Flyes, pick which variation you actually performed
- **Progressive overload** - see your last performance on every exercise before you lift
- **Rest-pause support** - log RP clusters the way Mentzer prescribed
- **Workout history** - full session log with calendar view and date filtering
- **Exercise guide** - form cues, technique notes and Mentzer quotes for every movement

### Active Recovery
- **Recovery logging** - log light cardio and movement sessions between heavy training days
- **Photo capture** - attach a photo to each session via camera or gallery
- **AI photo analysis** - Claude identifies the activity, heart rate zone, duration and recovery observations
- **Equipment stats** - reads distance, speed, heart rate and calories directly from equipment displays, converting to your preferred unit system on the fly
- **Bulk import** - import multiple sessions at once from your camera roll
- **Duplicate detection** - SHA-256 fingerprinting so the same photo can't be imported twice
- **Re-analyse** - re-run AI analysis on any session or all sessions at once
- **Filtering** - filter by activity type, zone, time of day or month

### AI Insights
- **Training analysis** - Claude-powered deep-dive into your workout history, progressive overload trends and recovery patterns
- **HIT-specific coaching** - analysis framed around Heavy Duty principles, not generic fitness advice
- **Mentzer's Verdict** - modify a built-in workout and Claude analyses your changes through the lens of Heavy Duty principles
- **Athlete profile** - age, training history, goal and lifestyle factors fed into every analysis
- **API key management** - bring your own Anthropic key, stored only in `localStorage`

### Data & Backup
- **JSON backup / restore** - full export including workouts, recovery logs, photos and athlete profile
- **Google Drive auto-backup** - syncs after every save, surfaces a reconnect prompt when the session expires
- **IndexedDB photo storage** - no localStorage quota limits
- **Auto migration** - existing photos move from localStorage to IndexedDB on first launch

### App
- **Offline-first PWA** - works without a connection once installed
- **Metric / Imperial** - switch between kg and lbs in Settings; weights, AI analysis and recovery stats all convert on the fly
- **Calendar view** - monthly overview of training and recovery sessions
- **Dark theme** - high-contrast UI optimised for gym and outdoor lighting
- **User manual** - in-app help accessible from Settings
- **Reps validation** - can't save a workout with missing reps

---

## Install

### Browser (PWA)
Visit **[guifioreze.github.io/HeavyDuty](https://guifioreze.github.io/HeavyDuty/)** and tap *Add to Home Screen*.

---

## AI Insights setup

The AI tab uses the [Anthropic Claude API](https://console.anthropic.com/). You supply your own key - it's stored in your browser's `localStorage` and only ever sent directly to Anthropic's API.

1. Get an API key at [console.anthropic.com](https://console.anthropic.com/)
2. Open the app → Insights tab → paste your key

---

## Data & privacy

- All workout and recovery data stored in `localStorage`
- Photos stored in `IndexedDB`
- No server, no account, no analytics
- Export your data any time via Settings → Export JSON Backup
- Optional Google Drive backup - stores one JSON file in your own Drive account
- Your Claude API key never leaves your device

---

## Tech stack

| Layer | Detail |
|---|---|
| App | Single-file HTML/CSS/JS (`index.html`) |
| Hosting | GitHub Pages |
| PWA | Service worker (`sw.js`), Web App Manifest |
| AI | Anthropic Claude API (`claude-opus-4-8`) - raw `fetch` |
| Storage | `localStorage` + `IndexedDB` (photos) |
| Build | GitHub Actions (deploy do GitHub Pages) |

---

## Changelog

O histórico de versões do app original está no [README do upstream](https://github.com/zeroaid/HeavyDuty#changelog).

---

## Contributing

Issues and PRs are welcome. A few things to know:

- The whole app is `index.html` - one file, intentionally
- No build step, no bundler, no dependencies
- CSS design tokens live in `:root` at the top of `<style>`
- Workout types and exercises are in the JS constants near the top of `<script>`
- Bump the service worker cache version in `sw.js` if you change any static assets

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.

---

## License

MIT - see [LICENSE](LICENSE).

---

## Disclaimer

This app has no affiliation with [mikementzer.org](https://mikementzer.org) or Mike Mentzer's estate. Built independently to help followers of the Heavy Duty / HIT methodology track their progress.

If the estate wishes to get in contact: **zeroaid@gmail.com**

---

## Acknowledgements

Inspired by the work and philosophy of **Mike Mentzer** (1951–2001), whose *Heavy Duty* system proved that intensity, not volume, is the stimulus for growth.

> *"The only way to achieve the goal you desire is to take the exact steps necessary to get there."*
> - Mike Mentzer
