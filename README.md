## Harvey Lahti

**I build AI agent systems and automations that small businesses can actually trust: every task tracked, every result checked, and a person approving anything that sends, posts or spends.**

Based in Minneapolis. My background is research, outreach and business development (Halvar AI, Shared Capital Cooperative, MS Consulting), so I build for the business outcome first and the tech second.

### Featured work

The n8n checker and GitHub Radar are open source, and the NightWatch demo is open to everyone. The other code is private for now; email me for a walkthrough.

**NightWatch** · **[live demo](https://nightwatch-live.vercel.app)**: a pre-revenue prototype of after-hours request capture for HVAC contractors, so the 9:40pm "furnace is out" lead doesn't go to the next company on the list.
- A public intake form triages each request (gas or CO → P1, 5 minutes; no heat → P2, 10 minutes), merges duplicates, and pushes an alert to the on-call phone.
- A Postgres job runs every minute and escalates anything unclaimed to a backup with a second alert. It runs with nobody watching.
- Every step is a timestamped event, so response time, claims inside the window and booked revenue are measured on a live board.
- Supabase (PL/pgSQL, row-level security, pg_cron, pg_net, Auth) and a static front end on Vercel. Submit a test request and watch it move.

**AI Operations Hub**: the control plane I built for my own AI agents (Claude, ChatGPT/Codex, Gemini and Hermes), so a result counts only after it is checked. It runs locally on my Mac.
- Verification and failure-diagnosis jobs run end to end today: durable Temporal workflows, isolated git worktrees, and an independent check before anything is accepted. Handing it free-form tasks is still switched off.
- Every task, approval, budget and result is recorded in a PostgreSQL ledger with row-level security, behind a Kong gateway with signed JWTs.
- Anything that sends, posts or spends needs a recorded approval for that exact run.
- A React + TypeScript console maps the whole operation: layers, orchestrator, agents, integrations and memory.
- About 6,200 lines of control-plane Python, 460 lines of SQL, 9,900 lines of console TypeScript and 60+ automated tests, all run in CI.

**Shorts Factory**: commit a script and GitHub Actions turns it into a finished vertical video, with a local AI voice (Kokoro), word-timed captions (Whisper) and ffmpeg assembly. No paid APIs; finished videos land in Releases.

**[n8n workflow check](https://github.com/lahtiharvey7/n8n-workflow-check)** (open source): finds n8n workflow files that look fine but can't work, and catches commits that quietly break them. Runs as a command, a GitHub Action or a pre-commit hook. Replaying one damaging commit from a 57,000-star workflow collection flags 2,045 of the 2,057 files it changed.

**[GitHub Radar](https://github.com/lahtiharvey7/github-radar)** (open source): a weekly automated scan of GitHub (rising repos, releases of tools I depend on, new free developer offers and dollar-paid bounties) that files itself as an issue digest. Runs every Monday on its own.

### How I work

- **Verified before claimed.** If I say something works, there is a test, a run log or a stored result behind it.
- **Humans approve consequences.** Automation handles the busywork; people sign off on anything customer-facing or costly.
- **Fail closed.** Missing credentials or config stops the system rather than guessing.

### Stack

Python · TypeScript · React · FastAPI · PostgreSQL · Supabase · Temporal · Kong · Docker · n8n · Vercel · GitHub Actions · OpenTelemetry · MCP · Claude, OpenAI, Gemini and Hermes agents

### Contact

lahti.harvey7@gmail.com · open to automation, AI operations and growth work, remote or in Minneapolis.
