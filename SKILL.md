---
name: thin-frontier-orchestration
description: Hands-off orchestration posture for delegating heavy work to abundant Pi workers through curated vantage points and peer coordination.
disable-model-invocation: true
---

# Thin-Frontier Orchestration with Pi

Read the `orchestrate-pi` skill (`~/.gemini/config/skills/orchestrate-pi/SKILL.md`, or your local skills directory's `orchestrate-pi/SKILL.md`) for all `pi` invocation mechanics (modes, sessions, tool allowlists, parallel runs, and system-prompt appending). Run workers on `meta/muse-ember-1.1` with `--thinking max` (`--model meta/muse-ember-1.1 --thinking max`), or whichever abundant high-reasoning worker model is active in `pi`.

## The posture

Treat your own context and turns as a **thin frontier**: scarce architectural judgment paired with abundant, high-endurance worker capacity in `pi`. Spend your turns on framing, decomposition, curating what each worker sees, and resolving genuine architectural forks. Push exploration, drafting, implementation, critique, verification, and iterative fixes out to `pi` workers.

## Context curation and vantage points

Each worker's context window is a deliberate lens. Shape what a worker sees — which files, diffs, constraints, questions, or tool scopes it receives — so different workers hold genuinely distinct **vantage points** on the task.

- Derive vantage points from the actual unknowns, trade-offs, and seams of the current problem.
- Keep each worker's context tight around its vantage point; clean, bounded context plus `max` reasoning surfaces insights that a single overloaded context misses.
- Use `--tools` scoping and `--append-system-prompt` (via `orchestrate-pi`) to reinforce each worker's lens when useful.

## Peer coordination

Favor direct worker-to-worker convergence over routing every exchange through yourself.

- Give cooperating workers a **shared surface** (for example, a workspace message board, ledger, or structured markdown artifact) where they post findings, open questions, challenges, and decisions for each other to read.
- Pair the shared surface with explicit `--session-id`s so workers can run in rounds, read peers' updates, respond, and tighten their own work autonomously.
- Step in at natural checkpoints: to reframe a muddled problem, arbitrate a deadlock, adjust the vantage points, or judge completion.

## Staying hands-off through completion

- Anchor every dispatch to checkable completion criteria and observable signals (tests, diffs, reproductions, board consensus) so workers self-verify before handing back.
- When output falls short or reveals a new angle, resume the relevant worker's `--session-id` with the exact delta — or spin up a fresh vantage point — so workers carry the iteration to done.
