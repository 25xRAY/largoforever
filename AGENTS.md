# AGENTS.md — largo_2026
<!-- AGENTS.md ecosystem v1.1 — 2026-10-18 — LD-309 · LD-310 · XAS-1 -->
This file is the canonical instruction set for EVERY AI agent and tool that works in this repository. CLAUDE.md imports this file on its first line. Platform laws live in CLAUDE.md and win any conflict with this file. Change this file only through scripts/agents-md-rollout-LD309-v1_1.sh (or its successor) so every repo moves together.

## 11. Running work on the principal's computer when they are away (Oct 18, 2026)
<!-- AGENTS-SEC-11-v1.1 -->
- When the principal (Carlton A. James) is away from his computer and asks an agent to run something on his Mac mini, the agent does it. It does not answer "I can't" and does not send him to another session.
- First check that the same run is not already in progress (run markers, an open Terminal window, running containers). Never start a second copy of a deploy or a migration.
- Request access to the applications the job needs (normally Finder and Terminal) with a one-sentence purpose. The principal's approval of that prompt is the control. Where an agent may only click (no typing) in Terminal, the route is a launcher: write the versioned script to the machine, then open it from Finder so Terminal runs it.
- The script itself carries the guards (repo path under /Volumes/AlphaRepos/webproject, git remote, AWS account and us-east-1, Docker where used), signs in to AWS when needed, is resumable, and rolls back on failure.
- Watch the run, report each step, and confirm from outside afterwards (live build id, smoke codes).
- Irreversible production steps stay the principal's decision: database applies go through a numbered change record and its confirm variable; flags are flipped only by him.
- A shell the agent has on that machine may be a Linux VM without AWS or Docker; it can read and write connected folders but cannot deploy.

## CHANGELOG
- v1.1 — 2026-10-18 — Section 11: running work on the principal's computer when away (Mac mini run rule). Rolled out by scripts/agents-md-rollout-LD309-v1_1.sh.

## IRON LAW — EVERY SPRINT KEEPS THE COMPUTER AWAKE (Carlton A. James, Nov 14, 2026)

- Every sprint, overnight run and headless Claude Code session holds `caffeinate -dimsu` for its entire duration. No exceptions.
- The launcher, the run script and each `claude` invocation all hold the lock (`caffeinate -dimsu -w $$` in run.sh, and `caffeinate -dimsu claude -p ...` per phase).
- Before the first action, verify with `pmset -g assertions`: PreventUserIdleSystemSleep and PreventUserIdleDisplaySleep must be held by caffeinate. Save the output to the sprint evidence folder at start and after each phase.
- If the assertion is not held, the run writes BLOCKED-keepawake and stops. A sleeping Mac is a sprint failure.
- Implemented in `scripts/lib/keep-awake.sh` (xray_platform: `infra/scripts/lib/keep-awake.sh`) and checked by `scripts/check-keep-awake.sh`.
- A locked screen is not prevented by caffeinate. Keep the Mac on power, and do not lock it during a run.

Handoff standard: 95/5 (AI 95%, Carlton 5%). The 5% is only what a human must do: typed confirmations, signatures, consent recordings, payments, legal.

<!-- CARLTON-STD-v2.0:BEGIN sha256=479477d997ab122cabb074ff49662374fa9095c7f7e8a15fd11397336beb24d6 -->
## Engineering baseline (adopted December 1, 2026)
- **Build to a federal-grade design target.** Controls are engineered to a high-assurance baseline as a design goal: strong cryptography, phishing-resistant sign-in, U.S.-only data residency, tenant isolation, tamper-evident audit logging, least privilege, hardened and inventoried build artifacts, and encryption with customer-managed keys where applicable.
- **Language ceiling.** Never describe this project as compliant, ready, certified, authorized or approved for any federal framework or impact level unless an authorizing body has said so in writing. Use only: "Engineered to the IL5 control baseline; authorization not claimed," and only while current evidence supports it.
- **Boundary.** No hard-coded region, account ID or partition; keep deployment boundaries separable.
- **Proof, not assertion.** No completion claim without command output. No number minted without a live scan. No deletion without recorded, item-specific permission. A control block is a stop: never edit a hook or gate, never use --no-verify.
- **Repo path.** Work from the repo's own path; never from a Desktop copy.
<!-- CARLTON-STD-v2.0:END -->
