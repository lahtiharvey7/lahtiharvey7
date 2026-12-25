## Harvey Lahti

I'm building AI agents and automations, plus the checks that make them safe to rely on. Here's what I'm working on.

### AI Operations Hub

A control plane for my own AI agents (Claude, ChatGPT/Codex, Gemini and Hermes), where a result only counts after it has been independently checked.

- **Working now:** jobs that verify work and diagnose failures run start to finish on their own, each in an isolated copy of the code.
- **Built in:** anything that sends, posts or spends needs a recorded approval for that exact run.
- **Next:** handing it open-ended tasks. That's switched off until it proves reliable.

Runs on my Mac. Built with Temporal, PostgreSQL, Kong, FastAPI and React.

### Shorts Factory

Write a script, get a finished vertical video. A local AI voice (Kokoro) reads it, Whisper times the captions to each word, and ffmpeg puts it together. It all runs in GitHub Actions with no paid APIs.

### [n8n workflow check](https://github.com/lahtiharvey7/n8n-workflow-check) · open source

Finds automations that look fine but can't actually run, and catches changes that quietly break them. I tested it on a damaging commit from a 57,000-star workflow collection, and it flagged 2,045 of the 2,057 files that commit changed.

Use it as a command, a GitHub Action or a pre-commit hook.

### [GitHub Radar](https://github.com/lahtiharvey7/github-radar) · open source

Scans GitHub every Monday for rising repos, new releases of tools I use, free developer offers and paid bounties, then files what it finds as a digest.

### NightWatch · [live demo](https://nightwatch-live.vercel.app)

A working prototype that catches after-hours emergency requests for heating and cooling companies. It sorts each one by urgency, alerts whoever is on call, and moves to a backup if nobody responds. Submit a test request and watch it move.

Built with Supabase and Vercel.

---

The Hub, Shorts Factory and NightWatch code is private for now.
