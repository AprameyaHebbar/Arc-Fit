ARC FIT v4 — personal iPhone PWA test build

WHAT WORKS IN THIS BUILD
- Installable PWA shell and offline cache for the included files.
- First-run profile: age group, experience, training focus, location, schedule and session length.
- Starter weekly workout rotation and instant workout sessions.
- Live set logger: reps, optional load, set types (working/warm-up/drop/failure), completion checkboxes, add sets and remove exercises.
- Rest countdown timer.
- Exercise library with 30 entries, search and muscle-group filters, favourites, instructions and demo-search links.
- Custom exercise creation and custom routine builder.
- Workout history, workout details, session editing of name/notes and deletion.
- Training consistency chart, completed-set count and logged best-load list.
- Hydration and sleep-quality check-ins, recovery check-in, nutrition education.
- JSON backup export and import; reset app data.
- v3/v2 local browser records are migrated on first v4 open when present in localStorage.

UPDATE EXISTING GITHUB PAGES SITE
1. Extract this ZIP on iPhone Files.
2. Open the existing GitHub repository arc-fit.
3. Upload ALL files in this folder to the repository root, replacing same-named files; add the new photos if present.
4. Commit changes. Keep Pages on main / root.
5. Open the deployed site in Safari and refresh. If stale, close/reopen the installed PWA. Cache is arc-fit-v4.

IMPORTANT LIMITATIONS
- Local-only prototype: no login, server, cloud sync, multi-device sync, coach portal, Apple Health/Watch integration, push notifications, or production account security.
- Exercise media: four generated reference photos; the other exercise entries use representative reused photos. Video links open search results, not licensed embedded videos. Media must be individually reviewed and licensed before public release.
- Workout plan is a simple starter rotation, not an adaptive or medically validated training prescription. No AI coach, automatic load progression, or injury diagnosis.
- This version is for personal testing, not a public launch. Test data stays in this browser/device; export backups. Clearing browser data may erase records.
- Under-18 users should involve a parent/guardian and qualified coach. The app does not set weight-loss targets, calorie deficits or restrictive meal plans.


MUSCLE-GROUP FOCUS UPDATE
- Onboarding and profile settings now include a muscle-group focus selector.
- Default selected focus is Full-body balanced training.
- The schedule rotates three balanced full-body sessions according to the selected weekly training days, with Sunday recovery/mobility.
- Other emphasis choices still retain full-body movement coverage.
