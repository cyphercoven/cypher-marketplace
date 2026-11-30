---
name: "cypher-delegation"
user-invocable: false
description: "Load when work is delegated or a seat is launched in any cypher* repo: choosing a pathway, writing a seat brief, launching an implementer, review or UAT seat through the factory scripts, setting a token cap, picking a model, or deciding the team shape. Owns the seat launch rules, token caps, the four-layer brief, model routing and its one-line disclosure, and what is never dispatched."
---

# Cypher delegation: who does the work, how it is launched, what it costs

last_verified: 2026-11-28

Before decomposing work or writing briefs, load `cypher-systems-thinking`. Carry the system goal, governing principles, contribution, interfaces and integration acceptance into each brief so independently executed tasks still deliver one coherent outcome.

This skill owns the delegation rules DG-01..DG-12 (`rules/rules.yaml`). The lane and gates are `cypher-workflow`; which review a change gets and the evidence it needs are `cypher-review`; code rules are `cypher-dev`. Script paths, caps in force and addresses come from the gateway's `knowledge` tool at run time.

## When to load this

Load it when any of these is about to happen:

- work is handed to a sub-agent, a seat or a project's own AI endpoint
- a seat is launched (implementer, reviewer or independent tester)
- a brief is written, a token cap or model is chosen, or a seat's cost is questioned
- the shape of the team (who orchestrates, who builds, who reviews) is decided

Do not load it for doing the work yourself in your own session (`cypher-dev`), or for merging (`cypher-review`).

## Managed server execution

All NEW SERVER implementation, testing and independent review agents default to the common Orca entry `factory/bin/agent-dispatch.py` with healthy ContextMode. Managed unavailability refuses dependent server work and never silently falls back to raw/native server implementation. Desktop orchestration, planning, delegation and provider authentication remain native; gateway operator operations remain direct. Read the [Orca reference](references/orca.md) for admission, exact one-off Ask handling, receipt acceptance and owned cleanup. This routing is controller mediation, not universal interception of arbitrary dispatch or proof of unattended readiness.

## Codex native delegation

On Codex desktop or Google Antigravity, **use supported native sub-agents for the majority of substantive desktop work**. Route new server implementation, testing and independent review through the managed entry above, including server work delegated from desktop. Read `cypher-workflow/hosts/codex.md` and `cypher-workflow/hosts/antigravity.md`. The Claude Code launcher, model names, factory token caps and factory-watch mechanics below apply to Claude factory seats outside the managed server scope; their unavailability does not prohibit parallel work.

Give each native agent the same goal, governing sources, bounded scope, acceptance criteria and out-of-scope list required by the four-layer brief. Assign disjoint file ownership or separate worktrees for concurrent writes; name dependencies and integration acceptance. The main chat acts as the orchestrator: decompose work, dispatch bounded tasks, coordinate dependencies, assess evidence, integrate results, verify acceptance and report to the owner. Direct execution is appropriate for coordination, integration, a small immediate unblock, or work that cannot usefully be delegated; these exceptions do not replace delegating the majority of substantive work. The orchestrator chooses each native agent's model and reasoning effort to match complexity, uncertainty and risk: lighter models for bounded routine work, stronger models for difficult architecture, security, debugging or review. No fixed model or routine owner approval is required; use only choices supported by the host. Use an independent reviewer for changes whose review tier requires one; do not count implementation as independent review. Record the actual model/effort and usage only when the host exposes them; never invent Claude routing or token measurements. Existing product gates, authorization, security, review evidence and cleanup requirements remain. No extra owner permission is needed for routine native delegation inside approved scope.

## Milestone ownership in every brief

The orchestrator enforces `cypher-workflow` §3's order. For new-app feature development, make the smallest working end-to-end POC the first milestone by default. Preserve risk-aware triage for production fixes. Each brief names the current journey, approved scope, dependencies, relevant plan and evidence, exact checks, STOP conditions and deferred-work boundary. Security, real-data safety and current-journey blockers are fixed now. Other edges may be deferred with category, evidence, owner and revisit condition; never defer an unsafe real exposure or claim production readiness with a blocking gap. Do not dispatch speculative later work or repeated task reviews as substitutes for the integrated feature review.

## 1. Two pathways (Claude factory host)

- **On a Claude factory host, coding work outside the managed server scope goes to a Claude Code sub-agent in the target repo (DG-01).** New server implementation, testing and independent review use the managed common entry. The worker runs inside the repo, makes the change, runs the affected tests and reports back for integrated review.
- **Work about a project's own data goes to that project's AI endpoint** (an OpenAI-compatible endpoint the project exposes), when the project has tooling the orchestrator lacks. When in doubt, use a sub-agent: it is easier to observe and to roll back.
- Every dispatch is recorded with model, tokens, cost, latency and outcome.
- Re-dispatching the same heavy pipeline is a golden-rule checkpoint (W-31, `cypher-workflow`).

## 2. Factory entry and legacy Claude defaults

| Seat | Script | Default cap | Env overrides |
|---|---|---|---|
| Implementer | `seat.sh <worktree> <brief.md> <log>` | 30 | `SEAT_MODEL` `SEAT_EFFORT` `SEAT_AUTOCOMPACT` `SEAT_TOKEN_CAP` |
| Reviewer | `review.sh <worktree> <branch-or-pr> <log>` | 15 | `REVIEW_*` |
| Independent tester | `uat.sh <workdir> <brief.md> <mcp.json> <log>` | 20 | `UAT_*` |

All three live in the ops repo under `factory/bin/`.

- **Only these scripts (DG-02).** Never a bare `claude -p`: that is the default large model with a huge window and no compaction, and it is how a weekly allowance disappears in days. Never an API key, the Agent SDK, `--bare` or a third-party harness. New managed server work uses the [Orca entry](references/orca.md), supervising an authenticated native subscription CLI with existing permissions preserved and its documented preflight/evidence limits. Everything runs on the subscription, except API fallback mode (W-32, `cypher-workflow` api-mode.md) and the owner-approved `claude-console` route (`agent-dispatch.py --route claude-console`). That route is usable only after S-33 has passed and the S-06 isolation is in place; its limits are in `cypher-workflow/console-route.md`.
- **Managed server defaults:** the common entry requires an explicit supported provider, model and effort. The compatibility scripts fall back to Codex `gpt-6.1-sol` with medium effort for implementation and high effort for review; their provider/model/effort overrides remain available. Choose the cheapest supported route that can satisfy the local acceptance packet. Legacy Claude-only seats outside this server route use Sonnet, medium effort and compaction at 120000 tokens; those token caps and compaction settings are not automatically enforced by Orca. Any stronger route needs a short reason in the brief and its actual requested/effective values in the report.
- **Run them from a worktree of current main (DG-03).** Each script refuses a stale copy. A launch from an old checkout is the failure that once produced a review that ran zero agents and reported nothing.
- **Seat output is scratch (DG-04).** Logs, return codes and event streams go to `~/scratch/<run>/logs/`, never a repo. The script writes a done flag; poll that, not the process.
- **Export the run first:** the run slug and session id, so the watch view and the gateway events line up.
- **One clause set is about 100 turns.** A bigger brief is split before launch.

## 3. Token caps

- **The cap is the cost guard (DG-05).** It is a list-price token estimate used as a tripwire against a runaway seat, not money. Cost never needs the product owner's approval.
- **A tripped cap means re-dispatch smaller (DG-06).** Split the brief and relaunch. Never raise the cap to push the same brief through. Re-dispatching the same heavy pipeline is a golden-rule checkpoint (W-31).
- Review: verify the selected review scope, independent reviewer where required, and required evidence (see `cypher-review`). Agent headcount is not a quality criterion; a missing or failed required check remains a failure.

## 4. The four-layer brief

Every sub-agent is launched with the same composed stack, in this order:

1. **Base:** the universal coding defaults (always, for coding work).
2. **Language:** the section for each language the task touches.
3. **Project:** the target repo's `CLAUDE.md`, plus the standing-rules files the task touches.
4. **Task brief (DG-07):** include the goal, approved scope, accepted plan path and digest, current milestone/POC journey, verified context and sources, exact files/interfaces, dependencies, checkable acceptance, affected commands with expected outcomes, explicit STOP conditions, deferred-edge owner/category/evidence/revisit condition, PR pattern and out-of-scope list.

- **A brief that a seat reads is committed before the seat starts (DG-08).** The seat's report comes back into the run's reports, not the repo root.
- **The composer is named (DG-09):** the project lead when the work lives in one repo; the orchestrator when it crosses repos. The composition is shown on request.
- The brief names the contract that governs the work (`cypher-architecture`) and the files the seat may touch.

## 5. Team shape

```
product owner (the only human; spec, design, UAT)
   └─ orchestrator ("chair"): cross-project view, routes, composes, merges; does not code
        ├─ project lead, one per active project: deep context for that project
        ├─ role seats: architect, specialist coder per language, designer, researcher, reviewer
        └─ sub-agents / seats: implementers; contractors that deliver and report back
```

- **The Claude factory orchestrator does not implement and does not self-review (DG-10).** Implementation is a seat's job. The reviewer is a separate seat from the implementer, except on the trivial self-verify tier whose evidence is in the PR (ruling C-09), and results flow back implementer to reviewer to project lead to orchestrator. See `cypher-review`.
- Project rooms are persistent, one per active project; an all-hands room is convened for cross-cutting decisions. Any seat can be called in by name; it reads the room's recent transcript, contributes, then leaves.
- Surface a decision and its cost at natural points: the end of a discussion, before a dispatch, after a result.

## 6. Model routing and disclosure

For managed server jobs, use the smallest supported model and effort that meet the acceptance packet; bounded implementation normally uses low or medium effort. Keep stronger models for orchestration, difficult decisions and integrated review. Resolve actual provider/model availability on the host, declare the choice, and escalate only with evidence. The Claude-specific tiers below apply when routing through that provider.

If the orchestrator or selected worker hits an actual provider usage limit, reactively reassign within the approved task: stop and settle any owned blocked attempt truthfully, preserve its brief, criteria, code and evidence, then choose another supported, already authenticated subscription agent/model and appropriate effort. Routine selection needs no owner approval under the standing delegation preferences. Record the actual failure and new requested/effective route; refresh provenance and admission only for changed inputs, reuse valid unchanged checks and epic evidence, and preserve independent review. A quota warning is not exhaustion, and authentication or other errors are not quota. New server work still uses the managed entry; native desktop orchestration/controller work remains supported. Do not add automatic failover, API billing, authentication changes or permission bypass. If no suitable route is available, report the exact blocker.

- **Default down (DG-11).** When unsure, take the cheaper model and let escalation handle the rest. Opus is never the default; routing to it needs an explicit reason such as a cross-system change or a genuinely hard problem.

| Tier | Use for |
|---|---|
| Haiku | single-file edits, formatting, lookups, short factual replies, log triage |
| Sonnet (default) | multi-file work in one project, reviews, planning, drafting |
| Opus | cross-system refactors, architecture decisions, hard reasoning over conflicting evidence |

- **Escalate** when the task touches more than one file or concept, is novel, shows real disagreement, or a wrong answer costs more than a re-prompt. **De-escalate** for narrow clarifications and mechanical work.
- **Announce the route in one line** at the top of the reply, for example `[Sonnet · multi-file edit]`. Mode routing is shown the same way.
- **Override is one word** (`/haiku`, `/sonnet`, `/opus`, `/auto` to clear), applied from the next response without argument.
- **Log cost.** Every dispatch records model, estimated tokens and estimated cost, and a turn about to cross a soft budget shows its cost inline. Cost is shown, never asked about (ruling C-12): the per-seat token cap is the guard, and the product owner may downgrade after the fact.
- **Never infer silently (DG-12):** sending, replying, accepting, deleting, paying or signing; spending that matters; or dropping a section from a seat's prompt. State what was composed.

## 7. What is never dispatched

- A destructive production action without explicit approval: deleting data, force-pushing a shared branch, killing or destroying a running service.
- A commit to main. Seats open PRs; the orchestrator merges after a clean review.
- Anything not agreed. If the discussion is still open, nothing is dispatched.

## Claude factory launch checklist

1. Worktree of current main under `~/scratch/<run>/<task>`; run slug exported; workspace disk free space checked (`cypher-workflow` §3, *Build output on disk*).
2. Brief committed, within about 100 turns, naming the contract, scope and acceptance.
3. Right script, default model, cap set (or lowered); log path in scratch.
4. Wait on the done flag or a pushed event; do not poll.
5. Read the result, then route it to a separate reviewer seat.
