## Harvey Lahti

**I build AI agent systems and automations that small businesses can actually trust: every task tracked, every result checked, and a person approving anything that sends, posts or spends.**

Based in Minneapolis. My background is research, outreach and business development (Halvar AI, Shared Capital Cooperative, MS Consulting), so I build for the business outcome first and the tech second.

### Featured work

**[AI Operations Hub](https://github.com/lahtiharvey7/AI-Operations-Hub)**: the control plane I use to run several AI agents (Claude, ChatGPT/Codex, Gemini and an always-on Hermes agent) as one accountable operation.
- Requests enter through a Kong API gateway with signed JWTs; every task, approval, budget and result is recorded in a PostgreSQL ledger with row-level security.
- Work runs as durable Temporal workflows behind a transactional outbox, so crashes resume instead of losing or duplicating work.
- Results count only after independent verification; test runs store an immutable, hashed report.
- Paid model calls and outside actions need a recorded approval for that exact run, plus a budget reservation.
- A React + TypeScript operations console shows agents, workflows, run stages and what needs attention.
- About 6,200 lines of control-plane Python, 460 lines of SQL, 9,900 lines of console TypeScript and 60+ automated tests, all run in CI.

**[Shorts Factory](https://github.com/lahtiharvey7/shorts-factory)**: commit a script and GitHub Actions turns it into a finished vertical video, with a local AI voice (Kokoro), word-timed captions (Whisper) and ffmpeg assembly. No paid APIs; finished videos land in Releases.

**[GitHub Radar](https://github.com/lahtiharvey7/github-radar)**: a weekly automated sweep of all of GitHub (rising repos, releases of tools I depend on, new free developer offers and dollar-paid bounties) that files itself as an issue digest. Runs every Monday on its own.

### How I work

- **Verified before claimed.** If I say something works, there is a test, a run log or a stored result behind it.
- **Humans approve consequences.** Automation handles the busywork; people sign off on anything customer-facing or costly.
- **Fail closed.** Missing credentials or config stops the system rather than guessing.

### Stack

Python · TypeScript · React · FastAPI · PostgreSQL · Temporal · Kong · Docker · n8n · GitHub Actions · OpenTelemetry · MCP · Claude, OpenAI, Gemini and Hermes agents

### Contact

lahti.harvey7@gmail.com · open to automation, AI operations and growth work, remote or in Minneapolis.
