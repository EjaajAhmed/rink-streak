# DidTheyHockey

A live NHL streak game at [didtheyhockey.com](https://didtheyhockey.com). Pick one of the 32 teams, get shown players one at a time, and guess whether each one *ever* played a game for that team. One wrong answer ends the run.

- Casual and hardcore modes, with an era selector
- No login needed to play. Optional accounts save your streaks
- Each team has its own themed page at `/[team-slug]`

## How it was built

Built with Claude Code, one phase at a time. These files show how the agent was directed.

- [CLAUDE.md](./CLAUDE.md) holds the scope, principles and data rules
- [BUILD_PLAN.md](./BUILD_PLAN.md) is the original phased plan
- [docs/data_notes.md](./docs/data_notes.md) records the data decisions

Three rules shaped the code.

1. **One answer check.** `playedForTeam()` in `web/app/lib/players.ts` is the only place that decides whether a player played for a team.
2. **Seeded runs.** Player order comes from a seeded random generator, so a run can be replayed and checked.
3. **Data before UI.** The build runs checks on known players and refuses to ship a bad dataset.

## Stack

Next.js (App Router), React, TypeScript and Tailwind for the web app. Python (standard library only) for the data pipeline. Supabase for optional accounts. Hosted on Railway.

```
/etl       Python pipeline that builds web/public/players.json
/web       Next.js app
/supabase  Schema and row-level security for accounts
/docs      Data and setup notes
```

## Data

Two sources are combined offline into a static `players.json`, so the game never calls an API while you play.

- **NHL API** for 2011-12 onward
- **Hockey Databank CSVs** for 2010-11 and earlier

Each season belongs to exactly one source, so nothing is counted twice. Relocated franchises do not credit today's team, with one deliberate exception for the original Winnipeg Jets. The reasons are in [docs/data_notes.md](./docs/data_notes.md).

A GitHub Actions job rebuilds the dataset on the 1st of each month. It stops before committing if a known-player check fails, the player count collapses or an established team's pool comes back empty.

## Run it locally

```
bash etl/fetch_databank.sh
python3 etl/build_players.py
cd web
npm install
npm run dev
```

The dataset is already committed, so the first two commands are only needed to rebuild it. Add `--refresh` to the build command to pull the latest NHL data.

This is a fan project and is not affiliated with the NHL.
