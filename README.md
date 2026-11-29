# Heavy Duty

A Mike Mentzer HIT workout tracker. Log, track and analyse your Heavy Duty training - built as a single-file PWA with a native Android wrapper. No account, no server, no subscriptions.

**[Open the app →](https://zeroaid.github.io/HeavyDuty/)**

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
- **Native Android app** - TWA with branded splash screen, black nav bar, no browser chrome
- **Metric / Imperial** - switch between kg and lbs in Settings; weights, AI analysis and recovery stats all convert on the fly
- **Calendar view** - monthly overview of training and recovery sessions
- **Dark theme** - high-contrast UI optimised for gym and outdoor lighting
- **User manual** - in-app help accessible from Settings
- **Reps validation** - can't save a workout with missing reps

---

## Install

### Browser (PWA)
Visit **[zeroaid.github.io/HeavyDuty](https://zeroaid.github.io/HeavyDuty/)** and tap *Add to Home Screen*.

### Android (native TWA)
Grab the latest `app-release.apk` from [Releases](https://github.com/zeroaid/HeavyDuty/releases), enable *Install unknown apps* in your Android settings and install.

> The TWA uses Digital Asset Links for verification. Once Chrome verifies the app, the URL bar disappears and it runs fully native with a black system nav bar.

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
| Android | Trusted Web Activity via `android-browser-helper` |
| AI | Anthropic Claude API (`claude-opus-4-8`) - raw `fetch` |
| Storage | `localStorage` + `IndexedDB` (photos) |
| Build | GitHub Actions (TWA APK signing + release) |

---

## Changelog

### v1.8.6
- Every exercise entry sent to the AI is now tagged all_time_pb:true when the app's own full-history tracking (the same logic behind the "PBs This Month" counter) has verified it's a genuine all-time best - the AI is told to trust that flag rather than judge PB status itself, in either direction (don't miss a real one, don't invent one that isn't there). This only settles the one narrow, objectively-computable question of "was this a PB" - the AI still reads and reasons over the full raw history itself for everything else (plateaus, trends, warning signs, deliberate quality-focus trade-offs), exactly as before

### v1.8.5
- v1.8.4's fix for bodyweight-exercise PBs relied on the AI correctly adding bodyweight to belt weight itself every time, which it still got wrong occasionally (e.g. missed a genuine PB on Dips where bodyweight had ticked up slightly). The app already computes this total correctly for its own "PBs This Month" tracker (`exLoadVal`) - that same pre-calculated total_system_load figure is now handed to the AI directly in its data for every bodyweight exercise, instead of asking it to derive it itself from two separate numbers. Removes the error entirely rather than just reducing how often it happens

### v1.8.4
- Fixed Active Recovery unit conversion for equipment that mixes unit systems on the same display (e.g. a Life Fitness console reporting distance in miles but pace/speed in km/h) - the app only looked at one field's unit label and applied that single system to both, so an already-correct kph speed reading got wrongly re-converted as if it were mph. Distance and speed are now each converted independently using their own detected unit, and the "Equipment units" override still works for the common case where the AI misreads a single shared unit. Existing sessions already saved with a wrong speed value can be fixed with "Re-analyse"
- Taught the Insights AI explicitly that for bodyweight exercises (Dips, Pull Ups, Chin Ups) the logged weight is only the added belt load, not total system load - it needs to add the athlete's bodyweight to it before judging progress or PBs. It was previously inferring this correctly most of the time but not always, and would undercount a session's true load when it missed the step

### v1.8.3
- Hold a screen wake lock for the duration of any Insights chat question or full report generation, so the screen doesn't auto-lock and the request doesn't get treated as backgrounded while you're just waiting on it - the most common real-world trigger for the connection-drop issue fixed in v1.8.1/v1.8.2. This can't help if you deliberately switch to another app (the lock releases the instant the tab is hidden, by design - the OS intentionally doesn't let web pages override that), but it should cover the far more common case of the phone timing out while sitting idle

### v1.8.2
- v1.8.1's fix only caught a connection failing before any response arrived. The more common case for a backgrounded report - a long-running stream that gets a 200 OK, then has its connection dropped mid-stream while reading the body - throws a different error ("network error") that the v1.8.1 check didn't recognise, so it still fell through to the raw message. Error detection now also matches on the error text itself, so this case gets the same friendly "Connection dropped... tap to try again" treatment

### v1.8.1
- The Insights chat and Generate Full Training Report would show a raw, confusing browser error (e.g. "Failed to fetch") when a request to Claude got cut off mid-flight - most commonly when the app was moved to the background during a request and the OS suspended the connection. Both now detect that specific case (no HTTP response ever came back) and show a clear "Connection dropped... tap to try again" message with an actual Try Again button, instead of a cryptic error. Nothing is lost either way - the chat keeps your typed question, and retrying the report no longer stacks a second report screen on top

### v1.8.0
- Added a "Generate Full Training Report" button in Insights - asks Claude to write a complete, structured report (Training Summary, Progressive Overload Analysis, Recovery Assessment, Technique Usage, Warning Signs, Recommendations) covering your full log at once, rather than one chat answer at a time. Export it as a standalone, nicely formatted HTML file you can keep, print or share
- Tightened the regular Insights chat responses - explicit "no preamble, no restating the question, no hedging" instruction and a ~250-word target unless the question genuinely needs a detailed breakdown, instead of just a vague "keep it focused" ask. Also taught it about Quality focus (Slow Negatives/Static Hold weight drops aren't regressions)
- Synced the Android package's own version label (`twa-manifest.json` / `build.gradle`) to 1.8.0, versionCode 4 - it had been sitting on 1.6.0 since the last native-relevant change. No web content changed; this only affects a future APK rebuild

### v1.7.15
- "vs Last Session" no longer flags a dropped weight as a decline when it's paired with a logged Slow Negatives or Static Hold note on that exercise - those techniques inherently mean handling less weight in exchange for more control, not regression. Shown as a neutral "Quality focus" note instead of a red ▼, and excluded from the Exercises Improved ratio rather than counted against it

### v1.7.14
- The v1.7.13 unit-conversion fix was correct for the default case, but the "Equipment units" toggle gave no indication of which option actually matched the AI's reading of the photo - picking the wrong one by hand (e.g. "KM" when the equipment was really in miles) silently produced an unconverted, wrong-looking result. The toggle now auto-selects whichever option the AI actually detected and shows a "Detected from photo: Miles/KM" hint, so a manual change reads as a deliberate override rather than a guess

### v1.7.13
- Fixed Active Recovery showing the wrong distance/speed units - e.g. a treadmill reporting miles getting labelled "km" with no actual conversion applied. The AI photo analysis previously reported bare numbers and the app assumed they were already in your preferred unit; it now also reads the unit labels printed on the equipment display itself (MPH/KPH, MI/KM) and converts from the real source unit instead of guessing. Re-analysing an existing session picks up the fix
- Added editing for Active Recovery sessions - date, note, equipment units and photo can now be changed after saving, the same as workouts. New "Edit Session" button on the recovery detail screen

### v1.7.12
- Bottom nav active-tab indicator redesigned to match the Material 3 pattern used by WhatsApp and most Android apps - a rounded pill-shaped background behind the selected icon, replacing the old flat underline dash beneath the label

### v1.7.11
- Fixed a real data-loss bug: a captured Active Recovery photo lived only in memory until you tapped "Save Session" - if the app got backgrounded or reloaded mid-flow (handing off to the camera, a device rotation), the photo was gone with no way to recover it. The photo is now written to storage the instant it's captured (and the date/note/equipment-units/AI analysis autosave as you go), so reopening "Log Recovery Session" after an interruption restores exactly where you left off, with a "Restored your unfinished entry" banner and a Discard option - same pattern as the Log Workout draft fix from a few versions back

### v1.7.10
- Fixed the v1.7.9 em-dash replacement itself: 106 of the ~111 conversions in index.html had silently dropped the space after the new hyphen ("stimulate growth -not to demonstrate it" instead of "growth - not to demonstrate it") - a tool-call quirk trimmed trailing whitespace on that particular edit, and my own verification pass was too narrow to catch it. Re-verified every single instance against the pre-change text this time rather than spot-checking, and confirmed all 111 (index.html) and 69 (README) are now correctly spaced with zero mismatches

### v1.7.9
- Replaced em dashes with plain hyphens throughout the app's copy (Mentzer quotes, guide cues, UI text) and this README/changelog. Left the placeholder "—" glyphs shown for empty fields (e.g. weight/reps not yet entered) untouched, since those are functional UI, not prose

### v1.7.8
- Made the Settings debug toggle (tap "Settings" 5 times) give visible confirmation either way - a toast on every toggle, and the debug row now shows "no Drive reconnect issues recorded" instead of nothing when there's no debug value stored. Previously, toggling it on with nothing recorded looked identical to the gesture not working at all

### v1.7.7
- Confirmed the v1.7.6 safe-area fix resolved the bottom white bar on Samsung Galaxy S26 Ultra
- Nudged the bottom nav icons down slightly to use up some of the extra safe-area buffer instead of leaving it all as empty space beneath them

### v1.7.6
- Increased the bottom safe-area floor from 20px to 34px - the white bar at the bottom of the installed app reappeared on newer Samsung hardware (confirmed on Galaxy S26 Ultra), where `env(safe-area-inset-bottom)` under-reports the actual gesture-bar height and the fixed floor was the only thing protecting against a gap. Not confirmed fixed yet - worth a look after updating

### v1.7.5
- Fixed a Google Drive reconnect debug line showing permanently in Settings with no way to hide it - it was writing to localStorage as a developer troubleshooting aid but rendered unconditionally rather than behind a debug toggle. Now gated behind the same hidden gesture as the Insights debug log (tap the "Settings" title 5 times), with a Clear button once revealed

### v1.7.4
- Extended the Rest-Pause note-parsing to all six Guide techniques - Slow Negatives ("4 sec negatives"), Forced Reps ("2 forced reps"), Static Holds ("8 sec hold"), Pre-Exhaustion, and Drop Sets are now all recognised from your session notes and shown as chips on the workout detail screen, same as Rest-Pause. A note can mention several at once (e.g. "2 sec negatives, 2 reps forced") and each gets its own chip. Added logging hints to the Forced Reps, Static Holds, and Pre-Exhaustion Guide entries so the syntax is discoverable

### v1.7.3
- Fixed PBs This Month and Exercises Improved not registering a rep increase at an unchanged weight - both only compared raw weight before, so months of climbing reps at the same weight (e.g. 117.5kg ×5 → ×6 → ×7 → ×8) never counted as progress. Now a same-weight session with more reps than ever counts as a PB, and "vs Last Session" shows a reps delta instead of "flat" when weight didn't change
- Fixed Edit Workout showing blank weight/reps/notes for any exercise with variations (e.g. Pec Deck / Dumbbell Flyes) - it was looking up saved values by the combined template name instead of whichever variant was actually logged, so editing a session with a variant exercise silently discarded its values unless you happened to re-enter them from memory

### v1.7.2
- "Press back again to exit" on the Android app - pressing back from Home no longer closes the app immediately; the first press shows a toast, and only a second press within 2 seconds actually exits. Implemented via the History API (no native Android code exists in this bubblewrap-generated project to hook into directly)

### v1.7.1
- Log Workout now autosaves as a draft while you fill it in - every weight, rep, note, belt/bar choice, and variation pick is silently persisted, so exiting by accident (Cancel, back button, closing the app) no longer loses your entries. Reopening the same workout type restores exactly where you left off, with a small "Restored your unfinished entry" banner and a Discard option. Clears automatically once you save

### v1.7.0
- Active Recovery moved out of Insights into a new "Workouts / Recovery" segmented tab at the top of History, instead of a 6th bottom-nav icon - keeps the nav at 5 icons (the iOS/Material practical cap) and pairs Recovery with the other session log it's structurally closest to. Insights is back to just Athlete Profile + AI chat, which decluttered it as intended
- Same interaction pattern as the Guide tab's Exercises/Techniques toggle, so it should feel immediately familiar

### v1.6.5
- History search made bigger (larger padding/font) and collapsible - defaults to a compact single-row pill (shows the active query and match count if you're mid-search), tap to expand into the full search field, matching the same collapse pattern already used by the mini-calendar and method sections
- Search now appears above the calendar instead of below it

### v1.6.4
- History search now matches full month/weekday names too - "August" and "Sunday" work alongside the short forms "Aug" and "Sun"

### v1.6.3
- History search now also matches dates - the raw date (e.g. "2026-08") and the displayed format (e.g. "9 aug", "sun") both work, alongside exercise/muscle/note search

### v1.6.2
- Search added to History - live filter by exercise name, muscle group, or note text (including per-exercise notes, so e.g. searching "rest-pause" surfaces every session where you used it), reusing the same search pattern as the Custom Workout exercise picker
- Search works alongside the existing A1/B1/etc. type filter; sections auto-expand while searching so matches in a collapsed section (e.g. Legacy) aren't hidden

### v1.6.1
- Fixed Rest-Pause not showing on the workout detail screen for common note phrasings - the parser only recognised `rest-pause: 22+6+3` (number after the phrase, joined with `+`/`&`); it now also catches the number written before the phrase (e.g. "1 rep rest-pause"), a single trailing number, and commas/`x` as separators, without matching unrelated numbers elsewhere in the note
- Notes field placeholder and the Rest-Pause guide entry now show the actual `rest-pause: 22+6+3` syntax so it's discoverable while logging

### v1.6.0
- History stats replaced with progression-based insight - PBs (personal bests) This Month and Improved vs Last replace the old frequency stats (This Month / Avg Gap / Longest Gap); both tiles drill down into a sheet listing the underlying exercises, tapping through to that exercise's full history chart
- History heatmap replaced with a collapsible mini-calendar - defaults to collapsed, with inline month navigation, Today link, and training days colour-coded red for Consolidated / grey for Legacy; tap a day to jump to that session, tap the month label to open the full calendar
- Active Recovery gets its own collapsible mini-calendar, same pattern as History - tap a day to open that recovery session's detail
- Consolidated Method now auto-expands on the History screen by default; Legacy stays collapsed
- Renamed PRs to PBs (personal bests) across History UI text
- Fixed stale version number in Settings - two hardcoded version strings (footer and About row) could drift out of sync; both now read from a single APP_VERSION constant
- Android APK version bumped to match

### v1.5.0
- Per-exercise history - tap any exercise name or pill to see its own progress chart, stats (current/change/low/high), and every logged session, matching the Strong/Hevy pattern of drilling into a single exercise
- Body weight history - tap the BW stat on the home screen for a range-filterable chart (1M/3M/6M/1Y/All) with a touch crosshair, same chart engine reused for exercise history
- Tap the "Next Workout" title on the home screen to jump straight to your last session of that same workout
- Full-screen photo lightbox on recovery entries, reworked with pinch-to-zoom, pan, and double-tap gestures matching standard app conventions
- Fixed "No previous data" and missing muscle-group subtitles for variant exercises (e.g. Pec Deck / Dumbbell Flyes) - history and muscle info now correctly combine across all variant names, including sessions logged before the variant picker existed
- Fixed recovery analysis reading the hourly calorie rate instead of total calories burned
- Fixed BW exercise weight display showing belt weight alone instead of the combined bodyweight + belt total
- Google Drive reconnect reworked: tries a fast silent reconnect first, falls back to the account picker only if needed, instead of always forcing a full re-authorization
- Equipment Units toggle added to the recovery log sheet

### v1.4.0
- Dark / Light / Auto theme toggle - Dark for the gym, Light for outdoors, Auto follows your phone's system setting
- Recent Sessions moved above Workouts on the home screen
- BW exercises with a belt now show the combined total (BW + belt) in the Last hint
- Google Drive reconnect handled with a full-screen branded overlay instead of a random flash
- Updated User Manual with Appearance section, reps validation note, and recovery stats conversion
- Hardcoded dark colours replaced with CSS variables so both themes render cleanly

### v1.3.0
- Metric / Imperial toggle in Settings - all weights convert between kg and lbs on the fly, data stored internally in kg
- Recovery stats (distance, speed) convert on the fly between miles/km and mph/kph based on your unit preference
- Recovery analysis prompts now report stats in your preferred units
- AI Insights sends workout data with the right unit field names so Claude responds correctly
- Branded splash screen on the TWA - Heavy Duty logo on red instead of the Chrome logo
- Restored the // separator in the athlete profile training years card
- Fixed recovery detail stats overflowing into one row - wraps into a 3-column grid now

### v1.2.0
- Equipment stats extraction on recovery photos - Claude reads distance, speed, heart rate and calories directly from equipment displays
- User Manual and About sections in Settings
- Reps validation - can't save a workout with missing reps
- Better outdoor readability - bumped contrast on secondary text colours
- Fixed exercise pills showing the wrong variation name after editing
- Fixed updateWorkout overwriting the logged variation with the template name
- Fixed DONE button in the numpad sheet not filling the width
- Fixed Google Drive auto-backup failing silently after token expiry
- Fixed Drive dirty flag not persisting across app close
- Fixed Static Holds YouTube link pointing to a deleted video

### v1.1.1
- Fixed Chrome autofill on all exercise form inputs - numpad buttons with hidden inputs and contenteditable for notes
- Fixed exercise history pills only showing the last word of exercise names
- Prompt caching on all Claude API calls

### v1.1.0
- Built-in workout editing with EDITED badge and AI REVIEW chip
- Mentzer's Verdict - Claude analyses workout modifications in real time
- Exercise variation selection at log time
- Full HD I / HD II / HIT Mentzer Way program attribution in the Guide
- Three-dot overflow menu on workout rows
- Settings auto-refresh after changes
- Exercise search now matches muscle groups
- Various bug fixes (exercise picker focus, AI verdict streaming, custom workout footer, autofill, badge overflow)

### v1.0.1
- HIT Recommendation text contrast fix
- Google Drive auto-backup popup and token expiry fixes
- Android back button now closes overlays before exiting
- Full-width Log Session button

### v1.0.0
- Initial release - workout tracking, active recovery, Google Drive backup, AI Insights, PWA + TWA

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
