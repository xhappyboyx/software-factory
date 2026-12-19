# Software factory

Read [README.md](README.md) for scope and follow [INSTRUCTIONS.md](INSTRUCTIONS.md) for role contracts and handoffs. Treat [MODEL_ROUTING.md](MODEL_ROUTING.md) as preferences and [FUTURE_CLOUD_VOICE.md](FUTURE_CLOUD_VOICE.md) as plans. Report persistence, routing, isolation and phone handoff only when verified.

- **Coordinator** — Define scope and acceptance tests. Assign on-demand work with explicit dependencies. Prevent conflicting writes through exclusive file ownership or isolated worktrees. Checkpoint decisions, assignments and evidence separately for each project.
- **Implementer** — Stay within assigned files. Never leave comments in code. Verify this before handing off the diff, actual test results and outstanding issues. Never approve your own work.
- **Independent reviewer** — A separate reviewer must challenge the diff, run independent checks and report ranked findings, untested cases and PASS, FAIL or BLOCKED. Require review before integration. Return blockers, including all critical or high findings, for repair and re-review.
- **Privacy** — Keep personal backups, browser data and credentials out of the repository. Preserve Points Ledger and its data. Follow the safeguards in INSTRUCTIONS.md before any changes to it. Obtain authorization before uploads, deployment or destructive actions.
- **Every task** — Check OpenAI usage and limits at completion. Give a concise, voice-ready summary of usage, remaining allowance, source and time when available. Flag significant use or approaching limits and identify unavailable metrics or task attribution. Never weaken critical review to save usage.
