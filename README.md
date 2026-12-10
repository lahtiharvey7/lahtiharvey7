## Harvey Lahti

**I build AI agent systems and automations that small businesses can actually trust: every task tracked, every result checked, and a person approving anything that sends, posts or spends.**

Based in Minneapolis. My background is research, outreach and business development (Halvar AI, Shared Capital Cooperative, MS Consulting), so I build for the business outcome first and the tech second.

### Featured work

**[NightWatch](https://github.com/lahtiharvey7/NightWatch-Automations)** · **[live demo](https://nightwatch-live.vercel.app)**: after-hours request capture for HVAC contractors, so the 9:40pm "furnace is out" lead doesn't go to the next company on the list.
- A public intake form triages each request (gas or CO → P1, 5 minutes; no heat → P2, 10 minutes), merges duplicates, and pushes an alert to the on-call phone.
- A Postgres job runs every minute and escalates anything unclaimed to a backup with a second alert. It runs with nobody watching.
- Every step is a timestamped event, so response time, claims inside the window and booked revenue are measured on a live board.
- Supabase (PL/pgSQL, row-level security, pg_cron, pg_net, Auth) and a static front end on Vercel. Submit a test request and watch it move.

**[AI Operations Hub](https://github.com/lahtiharvey7/AI-Operations-Hub)**: the system that runs my own business work: one orchestrator and 21 AI agents with defined roles (Claude, ChatGPT/Codex, Gemini, and Hermes, which works 24/7), under a control plane that proves the work is real.
- Tasks are planned into contracts, routed to the agent and model that fit, run as durable Temporal workflows in isolated worktrees, and checked by a *different* model or test suite before they count.
- Every task, approval, budget and result is recorded in a PostgreSQL ledger with row-level security, behind a Kong gateway with signed JWTs.
- Anything that sends, posts or spends needs a recorded approval for that exact run.
- A React + TypeScript console maps the whole operation: layers, orchestrator, agents, integrations and memory.
- About 6,200 lines of control-plane Python, 460 lines of SQL, 9,900 lines of console TypeScript and 60+ automated tests, all run in CI.

**[Shorts Factory](https://github.com/lahtiharvey7/shorts-factory)**: commit a script and GitHub Actions turns it into a finished vertical video, with a local AI voice (Kokoro), word-timed captions (Whisper) and ffmpeg assembly. No paid APIs; finished videos land in Releases.

**[GitHub Radar](https://github.com/lahtiharvey7/github-radar)**: a weekly automated sweep of all of GitHub (rising repos, releases of tools I depend on, new free developer offers and dollar-paid bounties) that files itself as an issue digest. Runs every Monday on its own.

### How I work

- **Verified before claimed.** If I say something works, there is a test, a run log or a stored result behind it.
- **Humans approve consequences.** Automation handles the busywork; people sign off on anything customer-facing or costly.
- **Fail closed.** Missing credentials or config stops the system rather than guessing.

### Stack

Python · TypeScript · React · FastAPI · PostgreSQL · Supabase · Temporal · Kong · Docker · n8n · Vercel · GitHub Actions · OpenTelemetry · MCP · Claude, OpenAI, Gemini and Hermes agents

### Contact

lahti.harvey7@gmail.com · open to automation, AI operations and growth work, remote or in Minneapolis.
