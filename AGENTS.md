<!-- CARLTON-STD-v2.1:START — managed by rollout-carlton-std-v2_1.sh — do not edit inside -->
## THE CARLTON STANDARD v2.1 (effective Dec 4, 2026) — SUPERSEDES CONFLICTING TEXT BELOW (Standard §0.1)
Base: v2.0 signed Dec 1, 2026 (SHA-256 479477d997ab122cabb074ff49662374fa9095c7f7e8a15fd11397336beb24d6) + roadmap fixes + rulings R-11..R-16. "Do the Carlton" invokes it. Anything below this block that conflicts is stale and is declared, never followed.
- Build once at federal grade: engineer to the IL5 control baseline as a DESIGN TARGET with evidence. Only approved sentence: "Engineered to the IL5 control baseline; authorization not claimed." Never write compliant, ready, certified, authorized or approved for FedRAMP or any Impact Level.
- Handoff standard: 95/5. 90/10, (90%) and (10%) are retired. The 5% is typed confirmations (flag flips, production migrations, charges, federal-boundary spend), signatures, Carlton's own consent, legal decisions.
- R-11: claude-sonnet-4-6 is retired for NEW work as of Dec 1, 2026; the model string binds at T00 from a live check. Product runtime changes only by change record. Opus decides, Sonnet builds, Haiku sweeps; Opus never default.
- R-12: deployments under an approved change record proceed on Carlton's standing pre-authorization. Flag flips, production migrations, charges and federal-boundary spend still need his typed confirmation.
- R-13: parallel lanes each get their own worktree (internal disk), branch and lease; assembly on integration/<night>; main moves once. R-14: deletion only with proven restore inside a lane lease. R-15: batch prompt approval by hash. R-16: standing attestation XRAY-ATT-001 (BUILT / DECLARED-ABSENT / DEFERRED, cap 12 deferrals a night; eight external acts never unattended).
- Council: TEN lenses (Architect, Commander, Signal, Navigator, Herald, Voice, Closer, Anchor, Scout, Keeper); gate is all ten CLEAR; Anchor is private, never exported. Iron Law 33: spec and prompt need council pre-approval. Iron Laws 1-35 in force.
- Repos live at /Volumes/AlphaRepos/webproject/<repo>. ~/Desktop/webproject is dead. Worktrees on the internal disk only. us-east-1 only; no hard-coded region, account ID or partition.
- Proof not assertion: no completion claim without command output; no number (S#, GAP, LD, PAT, mig, CHG, A-check) minted without a live scan; no deletion without recorded permission; never edit or bypass the Iron Law 30 hook; never push main; targeted git add; signed commits. Keep-awake lock held for every sprint. Timestamps UTC in records, Eastern to Carlton.
- Confidentiality: Standard §20A.1 and Part V stay internal.
<!-- CARLTON-STD-v2.1:END -->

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

