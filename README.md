# CU Lifting — next version

The rebuilt Cleary Baseball 2026-27 lifting app. Same program (every phase, lift, video and coach note) as `cleary-lifting`, with a new night-game design, focus-mode workouts, streaks, XP, weekly capsules, an optional player card, the season map, team pulse/feed/leaderboards and a Hall of Fame.

**Accounts are connected** (`sync.js`): same Cleary sign-in and database as `cleary-lifting`. Players already signed in on this phone stay signed in, their old logs come along, and the coach view reads the same summaries. Team boards and the feed show real teammates once they open this version.

**Switch-over plan:** connect to the same Supabase backend (log format is identical to the old app), add the push-sending function, then copy these files into `cleary-lifting` so players keep the same link and Home Screen icon.

Files: `data.js` program · `core.js` logic · `fx.js` sound/celebrations/share images · `map.js` season map · `app.js` screens · `sw.js` offline + push.
