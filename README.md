# Soundless Synth

A playful “silent music” sequencer that lets users compose looped tracks using only visual beats: drag-and-drop shapes onto a grid timeline, assign each shape a color, intensity, and motion style, and watch the composition animate in sync as it plays. Include simple controls (play/pause, tempo, loop length, per-track mute/solo) plus a shareable preset system that saves projects to localStorage and exports/imports JSON. The app focuses on clean component boundaries: a sequencer grid editor, a transport/tempo bar, a track list, and an animation preview stage with a few built-in visual instrument presets.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
