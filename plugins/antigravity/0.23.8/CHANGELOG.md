# Changelog

All notable changes to this plugin are recorded here. Format loosely
follows [Keep a Changelog](https://keepachangelog.com/); versions follow
semver, tracked in `plugin.src.yaml`.

## 0.23.8 — 2026-11-30

- Target Google Antigravity across the plugin-related skills, host guides and skill gate: add `hosts/antigravity.md` for `cypher-workflow`, `cypher-afk`, `cypher-handover`, `cypher-media`, `cypher-ops` and `cypher-spec`; name Antigravity explicitly in `cypher-workflow` immediate adoption and `plugin-maintenance.md`, `cypher-delegation` (`SKILL.md` and `references/orca.md`), `cypher-start` and `README.md`; and record `read_file` / `run_command` `SKILL.md` loads in `scripts/skill_gate.py` and `hooks/hooks.json`. Plane: none — Antigravity host guidance parity.

## 0.23.7 — 2026-11-29

- Add a research-informed custom facial-action reference standard with neutral/acting/technical evidence boundaries, matched sixteen-panel coverage and unchanged front-only Identity admission.

## 0.23.6 — 2026-11-29

- Route NeoTerra references and current Unreal MetaHuman work before generic custom-rig recipes; preserve exact overview approvals, openable parts, skin-mark placement and capture/delivery lessons.

## 0.23.5 — 2026-11-29

- Route Cypher plugin maintenance by installation source and expose the procedure through native session guidance and cloud onboarding.

## 0.23.4 — 2026-11-28

- Build a deterministic ChatGPT cloud skill payload with embedded source identity and checksum inventory alongside the existing native releases. Bind account-local app configuration privately before publishing; no personal app identifiers in the public marketplace.

## 0.23.1 — 2026-11-28

- Skill gate (SGCODEX, epic OPS-2056): a skill is now also recorded when a completed `Read` or single read-only shell `cat`/`sed -n`/`head`/`nl` (tools `Bash`, `exec_command`, `shell`, `local_shell`) reads this plugin's own `skills/<skill>/SKILL.md`, so Codex, which has no Skill tool, can clear `mcp__context__` calls. Refused: paths outside the plugin root (`..`, symlinks), pipes, chains, redirection, other files, errored responses. Deny text now reads "Load before this call (Skill tool, or read its SKILL.md)".

## 0.23.0 — 2026-11-28

- New `cypher-context` skill (S-35, epic OPS-2056): how to use the shared project context archive (`mcp__context__` tools): search it before re-reading or re-running, record decisions, next actions and test results with a task id before handing over, treat items as historical working context, never record secrets. Detail in `references/usage.md`. No MCP server added; the plugin still has the one `cypher-mcp` server.
- `skills/triggers.yaml` row `context-archive`: any `mcp__context__ctx_*` call requires `cypher-context`. It does not match the separate local Engine plugin's tools. Trigger cases added in `evals/triggers/cases.yaml` and skill cases in `evals/cypher-context/`.
- Loading is cooperative guidance (catalog description plus trigger), not forced; chats opened before the update are not upgraded.

## 0.22.1 — 2026-11-28

- Merge-refusal ladder (W-46, OPS-2314, owner 2026-11-28): when a merge is refused, assume our change is wrong, get seat evidence through `review.sh --checkpoint` (any repo), fix a broken check in its own PR, merge from the workspace that created the PR, and use `forgejo_pr_override` (`kind: agent`) only as the last rung. cypher-workflow §2 and cypher-review §4 carry it.
- The owner override is never used to get a merge through, and the owner is never asked to merge or sent an approval prompt for one.
- Read-only research agents (`web-fetch`, `claude-code-guide`) join `Plan` and `Explore` as ungated `Task`/`Agent` types in `transition_phase` (`READ_ONLY_AGENT_TYPES`), with a test.

## 0.22.0 — 2026-11-28

- Merges work from any session (OPS-2314 defect, owner 2026-11-27 21:55). The gateway's `forgejo_pr_merge` is the merge authority: it asks `improve_checkpoint.py merge-check` in the Coder workspace, where the review seat's evidence lives. `bind` registers the PR; the local hook defers merges with no local context to the gateway.
- The owner is the authority on what is allowed (W-44): merges can be overridden through the gateway's `forgejo_pr_override` (exact repo/PR/head, one-shot, expiring, kept gateway-side; the owner's needs her answer to the gateway's approval prompt); open gates are never overridden. The workspace honours no override files. merge-check reports the owner gate as open, clear or unknown whatever the tree state, checks `--base`, and runs from stdin when the gateway feeds it the release's bytes. Agents override tooling faults after a followed process instead of asking the owner.
- Away mode on hookless hosts arms a same-session continuation before a turn ends with work left (W-45).
- The `review` block is no longer part of the request digest; `review_dispatch_ready` admits a Lane A/B review seat that records epic-planning and plan itself.

## 0.21.3 — 2026-11-28

- Names the `claude-console` route as a standing, owner-approved exception to "never an API key" (run cyphermind-orca-trial S-05). It is separate from W-32. Covered in cypher-workflow §2, the new `skills/cypher-workflow/console-route.md` (full limits), cypher-delegation DG-02, orca.md step 2 and the handover standing rules.
  - Used only through `agent-dispatch.py --route claude-console`.
  - Credit only, £0 cash, auto-reload off.
  - Usable only after S-33 has passed and the S-06 isolation is in place: a separate OS user, a network namespace and a one-shot key per launch with none at rest.
  - Until S-25 lands, a run reads the S-07 allowance first and stops on cash, low credit or a key leak.

## 0.21.2 — 2026-11-28

- cypher-delegation `references/orca.md` step 4/5: managed Codex workers write inside their own worktree (owner ruling 2026-11-27, OPS-2324). Codex takes Orca's `own` choice plus exact `-a on-request -s workspace-write -c approvals_reviewer=user` arguments, network off, `/tmp` and `$TMPDIR` excluded; Orca's read-only `ask`, `auto_review` and `full-access` are not used for Codex. The worktree sandbox is a Codex packet's write scope; the checkpoint scope check catches out-of-scope files before merge.

## 0.21.1 — 2026-11-28

- cypher-animation: "Existing tools first" (owner rule 2026-11-27): look for an existing tool before building by hand, and the skill records every tool proven or failed. Adds the MetaHuman tool table (Poly Hammer Character DNA Pro, Control Rig and Assembly operators, proven headless on Blender 5.3.0), the hair rule (owner 2026-11-28: every incoming hair asset is built new on the MetaHuman head and exported as an Alembic groom, or, for the same character only, that character's earlier custom groom cut and restyled; existing MetaHuman grooms only for end-to-end testing before pilot assets), and two 5.3 gotchas (Nodes modifier inputs via `mod.properties.inputs`; `--factory-startup` disables user extensions). Run headless-workers; plane: none.

## 0.21.0 — 2026-11-27

- Seat attestation for review records (OPS-2314, run merge-checkpoint-path). `improve_checkpoint.py record` now refuses a feature-review or production-admission result unless it carries `attestation {seat_session, log, log_sha256}` naming a review seat's identity file: not a session bound to the context, not the implementer, outside the repo, hash and HEAD matching. Merge-hook decisions are unchanged. cypher-review §4 and the cypher-workflow §2 refusal paragraph name the Lane A/B path (`review.sh --checkpoint`, cypherops); checkpoints.md documents the field and its honest limit (role separation, not cryptographic authentication).

## 0.20.0 — 2026-11-27

- Orca workers get a per-packet scoped allowlist (owner ruling 2026-11-27, "scoped allowlist"). The host refused an orchestrator answering a worker's Ask. So cypherops `factory/bin/brief_allowlist.py` (cypherops !1245) turns each brief's `allow:` front-matter into the worker worktree's gitignored `.claude/settings.local.json` before dispatch:
  - exact write files and safe read dirs
  - read-only commands with no file-content leaks
  - the worker's own coordinator-only `orchestration send`
  - ContextMode `ctx_search` only
  
  Commits, `git -C`, web access, ContextMode's code-running tools and shell expansion characters are refused by a fail-closed guard that sits outside the worktree. An unanswered Ask means re-dispatch with a corrected brief, never a broad or heuristic auto-approval. See `cypher-delegation/references/orca.md` step 5. Plane: run/cyphermind-orca-trial.

## 0.19.2 — 2026-11-27

- New review rule R-10 (owner, 2026-11-27; evidence: !1227 became unmergeable after another session prepended a STATUS.md entry). cypher-review §4 and cypher-workflow §2: before any `forgejo_pr_merge`, fetch and run `cypherops/factory/bin/pr-fresh.sh <repo> <pr>`; behind or conflicting → merge origin/main into the branch (never rebase plus force-push), resolve, push, re-run only the affected checks; a STATUS.md conflict keeps both entries, newest first. Plane: none — Lane A quick fix.
- New workflow rule W-43 (owner, 2026-11-27): every done or closing report says `Session: can be archived` or `Session: keep open — <why>`; cypher-workflow §2 and the §5 closing checklist.

## 0.19.1 — 2026-11-17

- Link design, development, architecture, planning, spec and review to the canonical CypherUI specialist capability guidance, including evidence for library selection, lazy loading with kit loading states, and lifecycle verification.

## 0.19.0 — 2026-11-17

- Default new server implementation, testing and independent review to the existing common Orca entry with healthy ContextMode; refuse unavailable managed execution while retaining native desktop/controller authentication and direct gateway operations.
- Document exact admission, separate budgets, one-off Ask, typed review reuse and accepted receipt/settlement cleanup; preserve confinement limits, release-owned supported asset refresh and active-worker pins. Add offline command/matcher regressions and report usable owner journeys in the AFK morning snapshot. Source validation does not establish owner POC acceptance, production or unattended readiness.

## 0.18.0 — 2026-11-16

- Full workflow verification fixes complete initial acceptance coverage, immutable review/result binding and guarded hook startup/timeout handling. Valid subsequent deltas still reuse covered criteria. A corrected real Orca worker handoff now passes accepted receipt, settlement and cleanup within the readiness-based deadline; the orchestrator handles exact one-off approvals.

- Add an optional supervised Orca execution reference for native subscription workers inside the current workspace, toward one multi-agent entry point and CypherMind's foundation. Bind local acceptance/preflight to exact worktrees; preserve effective permissions, external deadlines, truthful completion evidence and owned cleanup. The initial trial demonstrated coding and live Context Mode use but stopped before its completion receipt; the corrected bounded handoff passed; default/unattended readiness and standalone Coder replacement are not claimed. Context Mode efficiency is assessed separately from Orca orchestration.

- Integrate the attributed improve planning skill and POC-first feature/refinement lifecycle. Automatic checkpoints bind executable plans, delta checks and independent review evidence to current inputs; epic planning and final production readiness assess systems fit and risk-triggered security. Reuse valid evidence instead of broad suites/reviews per commit. Coordinated factory enforcement and supported-host coverage are recorded with the approved poc-first-improve run. Publication and client adoption are verified separately.

## 0.17.0 — 2026-11-14

- New workflow rule W-36 (owner ruling, 2026-11-14; evidence: the workspace disk hit 100% and stopped two seats, 38 GB of it two cargo `target/` folders from one run). cypher-workflow §3 gains *Build output on disk*: keep only the known latest working build and the active build, delete a superseded build's output in the same step, check workspace free space before launching a seat or build (under 15%: clear this run's output first, never another run's unseen), run parallel builds that do not fit one after another; §5 closing checklist adds "no build output of this run left under `~/scratch/`". The cypher-delegation launch checklist points to it. Plane: none — owner ruling.

## 0.16.1 — 2026-11-12

- Clear the Claude plugin load warnings. `.claude-plugin/plugin.json` no longer carries `icon` (Claude's schema has no such key and stripped it; the icon is still found by location at `.claude-plugin/icon.png`), and `scripts/check_brand.py` now fails on any key outside the known set. The `cypher-legal` description is cut from 1384 to 990 characters with every practice area kept, and `scripts/check_skills.py` now fails any skill description over 1024 characters (Claude Code's limit; claude.ai stores it cut there). Plane: none — load-warning fix.

## 0.16.0 — 2026-11-12

- Owner standing rules (owner, 2026-11-12; evidence: mcp-sign-in AFK 2026-11-11/12, where each had to be repeated). cypher-workflow §2 gains *Owner standing rules*: (1) standing pre-approval — AFK on: anything that can be rolled back and cannot take down the house internet (gateway/utils restarts, Ansible applies, databases and migrations, live test data, test invites to the owner's catch-all domain); AFK off: deploy anything with no downtime for a live user-facing service; ask first only for irreversible deletes, house-internet changes (Flint WAN/DNS/DHCP, sw-core uplink) and, AFK off, user-facing downtime (W-22); (2) AFK never tells the owner to start a fresh session and the token cap means compact and carry on; (3) gateway down → assume another session is deploying, wait 2 minutes, then other sessions' notes, then break-glass, and leave another session's gateway change to it (W-33); (4) a refusal blocks only that action (W-34); (5) asking for something already covered is a rule break (W-35). §0, §1 B-lane, migrations and §4 point at it. cypher-afk §2–§5 and edge cases follow; `afk.py classify` now queues only gates, irreversible deletes and house-internet changes (kinds `gate|destroy|internet`), and the Stop hook blocks at the token cap with "compact and carry on in this same session" instead of allowing the stop. cypher-handover, cypher-ops and the claude-ai/cowork/claude-code host files carry the AFK exception. Rules AF-02..04 updated; W-32 restored to rules.yaml. Plane: none — owner standing-rules change.

## 0.15.7 — 2026-11-11

- Release workflow also cuts an idempotent Forgejo source release `v<version>`, so the gateway's skill-rules loader (cypher-mcp `skill_rules_refresh`, reads the latest Forgejo release's `skills/triggers.yaml`) finds one instead of 404ing and staying on its vendored rules. Plane: none — follow-up fix to cypher-mcp #146 deploy.

## 0.15.6 — 2026-11-10

- Antigravity bundle and marketplace publication: quote `argument-hint` values in `cypher-admin` and `cypher-legal` `SKILL.md` frontmatter (and enforce in `scripts/check_skills.py`) so strict YAML parsers load all 23 skills; write an Antigravity-native `plugin.json` (`displayName`, relative `logo`) and bundle `rules/AGENTS.md` (the `cypher-workflow` autoload rule) in `dist/<version>/antigravity/`; publish `plugins/antigravity/<version>/` to `cypher-marketplace` alongside `claude-code` and `codex-cli` and verify it in `scripts/publish-github.sh`. Plane: none — Antigravity bundle publication.

## 0.15.5 — 2026-11-09

- cypher-workflow: API fallback mode (W-32, owner 2026-11-09). New `api-mode.md`: the API key is a fallback only when subscription usage is exhausted and the credit ledger covers the whole task; reduced workflow keeps TDD, security and owner gates, skips full/UX review, seats, previews, UAT builds and wide docs, and logs each skip on one OPS "API mode reconcile" ticket for a reconcile session on Max. SKILL.md standing rule and cypher-handover paste line name the exception. Switch: `factory/bin/api-mode.sh on|off` in the workspace (cypherops). Written in API mode itself: full review deferred to the reconcile ticket.

## 0.15.4 — 2026-11-08

- cypher-design: kit examples are reviewed live at /components on the preview server, not captured as boards; board capture applies only to stories in repos that still have them (§1, checklist). Fixtures rule now matches cypher-dev: shared data from the shared fixtures, component-specific sample data may stay in that component's `.examples.ts`. Remaining "story" wording in §Canvases and the bad-data rule changed to "example". Plane: none — preview-paths M6 backlog.

## 0.15.3 — 2026-11-08

- cypher-design: the examples system replaces stories (factual correction; owner, 2026-11-07). SKILL.md, component-first.md, design-stage.md, ux-review.md and canvas-layout.md now say kit components are shown through per-component `src/primitives/<dir>/<name>.examples.ts` files rendered by `src/views/kit-workspace` at /components on the preview server (cypherui `docs/agent/component-examples.md`); app screens follow the examples pattern and any remaining stories are being removed. The example rules replace the story rules (control names must be manifest attributes, no `cu-` prefix, coverage hard zero). All other rules unchanged. cypher-dev typescript reference: primitives have an examples file, not a story. Plane: none — preview-paths M6 backlog.

## 0.15.2 — 2026-11-07

- cypher-workflow: new golden rule (W-31), directly under the intro: before starting, and whenever a step is about to repeat, look for the path that gives the same quality in less time or fewer tokens (live previews, HMR, affected-only tests, scoped review); heavy builds, pinned releases, full review and UAT stay once at the end; no corner is cut; after a second loop round, name the cheaper path considered. cypher-delegation cross-references it at §1 and §3. Refs OPS-1745.

## 0.15.1 — 2026-11-07

- cypher-afk: the hook no longer needs a system timezone database (release run 106: `ZoneInfoNotFoundError` in `overnight_until` on a runner without tzdata; Windows has none either). One helper, `_utc_offset`, tries `zoneinfo`; if the zone is missing, Europe/London uses the fixed UK rule (BST = UTC+1 from 01:00 UTC on the last Sunday of March to 01:00 UTC on the last Sunday of October) and any other zone counts as UTC. The hook never raises on this path. Tests simulate missing tzdata across winter, summer and both changeover edges.

## 0.15.0 — 2026-11-06

- cypher-afk (AF-01): evening AFK holds until morning. AFK turned on 18:00-04:59 owner-local (`$CYPHER_OWNER_TZ`, else a non-UTC `$TZ`, else Europe/London) records `AFK: on since <t> until <next 07:00 owner-local> session <id>`; before `until` only an explicit off opening the message ("afk off", "I'm back", "back", "stop afk", "turn afk off") ends it, so status checks and quick instructions during the evening never do (instructions join the AFK queue). Other times and the time after `until` behave as before. `afk.py`: `is_explicit_off`, `overnight_until`, `hold_active`; SKILL.md §1, the claude-ai, cowork and claude-code host files, AF-01 text and RULES-AUDIT updated. Owner request 2026-11-06.
- cypher-afk (AF-03, from 0.14.1): away mode may set one same-session check-in at a long job's expected finish on hosts without hooks (claude.ai chat, Cowork); Codex has no scheduler, so the queue waits for the owner; Claude Code is unchanged (hooks). Never a successor session (H-06 unchanged). Owner ruling 2026-11-06 22:55 UK: "why would away mode be no scheduled tasks? that defeats the point of it?". cypher-media claude-ai host file: chat does have scheduled tasks (`create_trigger`, and `update_trigger {enabled: false}` to disable). cypher-workflow host files unchanged.
- cypher-secrets: one naming rule for every vault item, `<brand-or-service>-<purpose>` in lowercase (cypherops ADR-0082, suite-tidy S-92). Removed "nothing is ever renamed"; a rename is now allowed only alias-first (new title, switch consumers, 14 days unread, retire) and never on an agent's own initiative.
- cypher-secrets: replaced the stale "titles without a project prefix are the suite's territory" sentence; unprefixed titles are pre-rule suite items awaiting the j3 renames, and no new unprefixed title is created, suite or not.

- Skill references corrected (owner 2026-11-06 23:15): `/cypher-admin` routes every skill folder (dev, docs, architecture, systems-thinking, delegation, animation, scheduled-tasks added); cypher-design no longer names the retired `cypher-mirror` skill. `scripts/check_skills.py` now fails on a `cypher-<name>` reference with no `skills/<name>/`, an unrouted skill, or a `plugin.src.yaml` skill list that differs from the folders.

## 0.14.0 — 2026-11-06

needs-setup: true
answers_version: 2

- Retired the design-system mirror (owner ask, 2026-11-06; previews move to paths on the preview service, suite-tidy S-31/S-61, CypherMind `/mind` is the model). Removed the `cypher-mirror` skill, its evals, its `/cypher-admin mirror` route, its `mirror-merge` trigger row (`will_mirror` merges no longer prompt a skill load) and its row in the project-instructions template. Rewrote the mirror, `ds:sync`, `ds:review` and `ds:status` steps out of cypher-workflow, cypher-design, cypher-review, cypher-handover and cypher-afk; the kit semver bump definitions (patch, minor, major) stay in `cypher-design/kit-versions.md`, without the render consequences. The publish procedure for previews is slice 2, pending. The last design-system publish stays as history: kit 1.13.0, Design System artifact version 101. The generic `result_contains` hook mechanism stays. Earlier entries below describe the mirror as it was.

## 0.13.11 — 2026-11-06

- cypher-workflow, cypher-review: when the host's permission check refuses a merge (Claude Code's auto-mode reads a PR without an approving Forgejo review as "merge without review"), do not retry or self-approve — collect every ready merge into one end-of-turn ask, and the owner's "merge them" reply is the go-ahead; pointers added in cypher-review §4 and the claude-code and cowork host files.

## 0.13.10 — 2026-11-06

- cypher-design: optimistic rendering with async actions is the default — show the change at once, persist in the background, roll back (and say so) only when persistence fails; demo and preview pages keep that state in session memory, so navigation keeps it and a full refresh resets it.

## 0.13.9 — 2026-11-06

- cypher-workflow: merging never needs the owner's approval once the review tier is clean, except a merge that is the step of a UAT gate not already pre-approved in chat; review evidence goes on the PR first, and a host permission refusal is reported in one line, never retried or routed around. A minor kit bump re-renders the Design System kit and the touched canvases without asking, matching cypher-mirror.

## 0.13.8 — 2026-11-06

- Refine independent UX evidence for causal baseline comparison, real scrolling and asynchronous assigned content, and observable input readiness. Protect source edits from redacted gateway views; shared kit fixes and owner exception authority remain unchanged.

## 0.13.7 — 2026-11-06

needs-setup: true
answers_version: 2

- Follow the approved milestone order: deliver the current working end-to-end prototype first, then iterate. Record non-security, non-journey-blocking bugs for the planned end stage; do not drift into speculative later work or recursive micro-reviews. The orchestrator owns milestone acceptance in delegated briefs. Existing gates, contract-first work, required security/review checks and model choice remain.
- Generated instructions point to the canonical workflow/delegation rules. Setup answers are unchanged; re-rendering refreshes those pointers.

## 0.13.6 — 2026-11-05

- Refine component composition and independent UX evidence guidance using recurring review findings, including dock geometry, draft preservation, source editing and real input verification. Shared kit defaults and tests remain the home for enforceable behavior.

## 0.13.5 — 2026-11-04

- Add kit-first reusable UX guardrails and an independent complete-flow UX readiness check, separate from code review and owner approval. Mechanically enforceable defaults/APIs/compositions receive regression evidence; judgement stays in guidance, with minimum useful copy and explicit owner exception authority. Product Design audit capability is optional when the documented independent native-browser path is available. Documentation titles use underlying Title Case independently of visual uppercase treatment.

## 0.13.4 — 2026-11-04

needs-setup: true
answers_version: 2

- Explicitly request native Codex subagents for the majority of substantive work. The main chat orchestrates and chooses model/effort according to complexity, uncertainty and risk; narrow direct-work exceptions preserve the majority requirement. Claude factory launch/model/cap rules remain host-specific.
- Interim questions and steering do not end active authorised work. Continue outstanding and independent work within existing approval/safety boundaries; never imply continuation after a final response without an actual supported runner. Generated instructions point to canonical workflow/delegation guidance. Setup questions are unchanged; re-rendering instructions refreshes these pointers.

## 0.13.3 — 2026-11-04

- Codex uses supported native sub-agents for useful independent parallel work. Claude factory launch/model/cap controls apply to Claude seats; unavailable factory scripts do not impose serial execution. Main-agent coordination, bounded briefs, disjoint write ownership, independent review and existing gates remain. The temporary serial-only AGENTS adaptation is superseded; explicit owner restrictions and host security policy remain. No cache edits or unsupported launcher substitution.

## 0.13.2 — 2026-11-04

- Define the design-stage interaction boundary: complete local flows composed from real shared kit components, one shared structured JavaScript console logger for future-backend requests, explicit outcome examples, and candidate action/payload contracts refined alongside design. Interaction assertions establish emitted intent only. No provisional databases, services, inference integrations or backend substitutes; kit-only reuse and explicit owner approval for exceptions remain.

## 0.13.1 — 2026-11-04

- Every plugin or skill change includes immediate adoption: publish, update supported in-scope clients, verify installed content, and read/reload changed skills for current use. Record publication, installation and active loading separately, with precise manual-client exceptions. Codex host guidance includes the supported marketplace refresh/install/readback procedure; no cache editing or blanket client restart is implied.

## 0.13.0 — 2026-11-04

- Add `cypher-systems-thinking`: require every component and work item to contribute to system goals, ground plans in documented architectural principles and accepted ADRs, consider whole-system effects, and verify integrated outcomes. Workflow and relevant planning, implementation, review and handover skills route to it; existing gates and authorization remain.

- Hook routing now covers planning/spec files, architecture/contracts, app UI, legal tools and Blender commands. Command triggers understand gateway execution and PowerShell. The installed skill gate reads a generated, drift-checked JSON table using only the Python standard library, avoiding an uninstalled PyYAML dependency.

## 0.12.4 — 2026-11-04

- The workflow skill requires a full pass across approved acceptance scenarios before local fix loops, one findings list, dependency-based fix batches and consolidated verification. Progress is measured by working user journeys and remaining blockers; active incidents and unsafe checks retain a narrow interruption exception. Rule W-29.

## 0.12.3 — 2026-11-03

- The design skill requires a component-first source map and review before screen composition: documented card headers/actions and sunken surfaces, typography/spacing hierarchy, tab-scoped navigation, aligned trees, editor/graph/board interactions and pinned session composers. Native visual/interaction evidence supplements the audits. App-specific requirements remain in the app brief. Refs cyphermind-orca review-v3.

## 0.12.2 — 2026-11-01

- A tested merge to source main automatically builds and publishes a version-bump PR to the public GitHub marketplace and merges its exact head. No manual tag, approval, Forgejo marketplace or sync-back is required. Published versions are immutable; verified retries and documentation-only merges do not replace them. Failed checks/builds stop publication. Claude ingestion will be verified by the owner after her usage resets (OPS-1690).

## 0.12.1 — 2026-11-01

- Marketplace releases use a merged GitHub version-bump PR, then return its exact merge to Forgejo. Releases serialize, validate published versions, and refuse divergent histories. Published through GitHub PR #1. Provider ingestion remains a separate verification (OPS-1690).

## 0.12.0 — 2026-11-01

- `cypher-animation` (new, model-invocable): headless Blender character work on 5.2 LTS. It covers rigging (UniRig, and Rigify including the cat), shape keys and GNM mouths, Rhubarb lip-sync with coarticulation, animation craft with cited realism numbers, mocap with licence checks, animals, rendering and verification. It also records the 4.2→5.x API facts probed on our builds. Material is adapted, with attribution, from four MIT skill repos.

## 0.11.1 — 2026-11-01

- `cypher-workflow` gains "Do it properly, first time — for all work": the first fix is the proper fix (root cause and the established technique named before any change), no guessing, two strikes then stop and diagnose, and never announcing "the proper fix" after the fact. Rules W-27 and W-28. Brings the owner's 2026-11-01 update to the account skill into the plugin, so a regenerated pointer does not drop it.

## 0.11.0 — 2026-10-31 (OPS-1012 p1)

- Fix (incident 2026-10-31): 0.10.0 bundles did not contain `scripts/skill_gate.py` or `scripts/afk.py`, so the PreToolUse hook failed and blocked every Bash and MCP call. The release now derives the files a bundle ships from its hook and MCP config (every `${CLAUDE_PLUGIN_ROOT}/…` path, plus each script's local imports and data files); the release gate fails on any referenced path missing from a bundle or the Claude desktop zip; every hook command checks its script exists and exits 0 if not.
- Migration: the connector rename changes the tool prefix. A permission allowlist that names `mcp__cypherops-mcp__*` (formerly the connector's tool prefix) must be changed to `mcp__cypher-mcp__*`, or those calls ask for approval again.
- Fix (review p1b): scripts that skills run now ship. A script named in skill text (`scripts/<x>.py` or `${CLAUDE_PLUGIN_ROOT}/scripts/<x>.py`) is a release root, so `scripts/setup_render.py`, `scripts/render_template.py` and the `templates/` files they read are in every bundle and `/cypher-admin setup` works on an installed copy. Skills name those scripts as `${CLAUDE_PLUGIN_ROOT}/scripts/...`, not cwd-relative.
- Fix (review p1b): the release gate resolves a script's data-file dependencies against the repo, so a data file missing from a bundle (for example `CHANGELOG.md`, `skills/triggers.yaml`) is an error, and the planned copy set must be a subset of the bundle. A test fails if a shipped script builds a path the dependency scan cannot see (`os.path.join`, an f-string path, `importlib`).
- Fix (review p1b): hooks no longer use `sh -c`, which failed on Windows hosts without Git Bash (PowerShell). Every hook command is a python-only launcher that exits 0 when its script is missing, passes through the script's exit code (2 still blocks), stdout and arguments, and works when the plugin root contains a space.
- One `/cypher-admin <sub-command>` command replaces the per-skill commands (`setup`, `start`, `afk`, `spec`, `design`, `deploy`, `build-app`, `handover`, `troubleshoot`, `mirror`, `media`, `secrets`, `ops`, `review`, `workflow`, `help`). Every `cypher-*` skill keeps its name and stays model-invocable but is hidden from the `/` menu (`user-invocable: false`). `/cypher-afk` is not a command (the skill is hidden, and the host may never deliver it): away mode starts from "going afk", "afk", "going to bed", "I'm away" or `/cypher-admin afk`, and the trigger no longer accepts `/cypher-afk`.
- The connector is now `cypher-mcp` (formerly `cypherops-mcp`; OPS-1012 p2): the MCP server key in every bundle's config, every person-facing mention, the `make scan` rule (`cypher-mcp` required, `cypherops-mcp` and `cypherbitch` forbidden outside a "formerly" note here) and the trigger-glob proof (`mcp__cypher-mcp__vault_list`). Migration: anyone who signed in to `cypherops-mcp` signs in once more to `cypher-mcp`; on Codex that is `codex mcp login cypher-mcp --oauth-client-registration auto`. The gateway URL is unchanged.
- One `/cypher-legal [area] [question]` command and skill replaces the eleven `law-*` skills; each area (and the shared research method) is now a reference file under `skills/cypher-legal/references/`. `VERIFIED.md` and `verification.json` moved with it.
needs-setup: true
answers_version: 2

(The templates now name `/cypher-admin setup` instead of the old per-skill commands. The questions are unchanged, so `answers_version` stays at 2 and no install is asked to re-run setup; a re-run only refreshes the command names in the saved instructions.)

## 0.10.1 — 2026-10-31 (OPS-1404)

- `cypher-workflow` gains the standing rule *Data lives in a database* (rules W-25, W-26): user and app data (people, profiles, roles, permissions, settings) change without a PR, build or deploy, and every data operation writes a same-transaction audit row it can be reverted from.

## 0.10.0 — unreleased (cypher-plugin-providers epics J–N, OPS-1012)

needs-setup: true
answers_version: 2

(`templates/hosts.yaml` gains release-only `bundle:` / `catalogue:` fields; the setup answers are unchanged, so `answers_version` stays at 2 and no install is asked to re-run setup.)

- The plugin is the only source of every cypher skill: repo copies are generated pointers and `make check-skill-sources` fails on drift (S-58). `cypher-workflow` catches up with the live rules (clean-check, the ask goes last, file-edit table, suggest a fresh session) (S-59). Host-only steps live in `skills/<skill>/hosts/<host>.md` and `make check-skills` keeps them out of skill bodies (S-60). `cypher-troubleshoot` absorbs the error-triage routine (S-61).
- `cypher-dev` states the language choice (Rust back end, TypeScript UI, Python by exception — ADR-0078) and loads `references/{rust,typescript,python}.md` per language (S-69).
- New skills: `cypher-ops` (with seven references: stacks, runbooks, sidecars, capability bundles, image tags, Cloudflare/mTLS, pages deploy) and `cypher-media` (media-stack maintenance and the NAS check), with infra facts behind `knowledge` topics (S-62, S-63); `cypher-architecture`, `cypher-review`, `cypher-delegation` and `cypher-handover` (S-64..S-67). The rules audit now reads 69 sources: 159 rules, 0 unowned, 12 conflicts awaiting the owner's ruling (S-68).
- `make release VERSION=x` / `make release-dry` build one bundle per host into `dist/<version>/<host>/`; any failing validator or scan stops the release; `make rollback` plans the previous version for every catalogue (S-74, S-75, S-80).
- Skills load themselves: `skills/triggers.yaml` maps file types and tool calls to the skill they need; on Claude Code a PreToolUse hook refuses the call until that skill (and language reference) is loaded, and SessionStart (startup/resume/clear/compact) loads `cypher-workflow`. Every trigger row has a should-load and a should-not eval (S-52..S-54, S-57).
- `make publish` copies a built release into the private marketplace repo (Claude Code and Codex catalogues, a zip for Claude desktop); `.forgejo/workflows/release.yaml` publishes on a `v*` tag only; the monthly host check also watches each host's catalogue format (S-76, S-77, S-81).
- `cypher-afk` (away mode): "going to bed", "going afk", "afk", "I'm away" or `/cypher-afk` turn it on; gates and ask-first actions are queued for one morning report instead of asked; on Claude Code, PreCompact/SessionStart(compact) hooks carry HANDOVER.md across compaction and a Stop hook keeps the session working while runnable tasks remain, within a token cap; a new message from the owner turns it off (S-82..S-87).
- Rule conflicts C-09..C-12 ruled by the owner on 2026-10-30 (S-51).

## 0.9.1 — 2026-10-28

- Clarifies automatic loading of law-research for primary-authority and case-citation verification, including requests that need further details. Responds to two observed routing misses; evaluation prompts and graders are unchanged.

## 0.9.0 — 2026-10-28

- Adds eleven law skills for research, education, family, housing, benefits, employment, criminal law, substances, corporate law, small business and fraud/AML. Each requires primary sources, jurisdiction/event dates, commencement checks, explicit uncertainty and a free-advice signpost.
- Includes live locator provenance and 55 routing fixtures. Offline validation is distinct from the model evaluation; no 1.0 routing score or current-in-force guarantee is claimed.

## 0.8.1 — 2026-10-26

- `skills/cypher-scheduled-tasks` (new) — the product owner's standing approval to create, update, disable and delete
  scheduled tasks, the lifecycle (keep / disable / delete; handover tasks never deleted), a fallback for every refusal
  (refused delete → disable + sweep log; device-bound prompt; non-auto permission mode; repeating approval prompt) and
  an end-of-session sweep. Evals: 3 should-load, 2 should-not.
- `skills/cypher-workflow` — §2 lists scheduled tasks as never-asked, §5 sweep points at the new skill; typo fix.

## 0.8.0 — 2026-10-26

needs-setup: true
answers_version: 2

Update prompts and per-host README (cypher-plugin-providers tE, S-21, S-22):

- `scripts/update_prompt.py` (+ tests) — pure comparison of the saved `answers_version` with the newest `needs-setup`
  CHANGELOG entry that carries an `answers_version: N` line; says "Your Cypher instructions changed — run /cypher-setup"
  once per required version, remembered in a small local state file.
- `hooks/hooks.json` — SessionStart hook (Claude Code, Cowork, Codex) running it; `cypher-start` does the same check on
  every other host and records `answers_version` for the hook.
- README: Install / Update / First run for every host in `hosts.yaml`; `make check-readme` (in `make check`) enforces it.
- Releases flagged `needs-setup: true` now also carry `answers_version: N` (the template version that release needs).
- `skills/cypher-design` — ported the 2026-10-25/26 live-source drift (S-44, S-45): canvas page/row layout, post-its and flow rows, icon tiers, avatars and first names, forms/tables/list leads, casing, extensions page, Servers on Today, render budget, checklist items; canvas layout and spacing/forms rules moved to `canvas-layout.md` / `spacing-and-forms.md` to keep SKILL.md ≤300 lines.


Skills by job (cypher-plugin-providers tI2b, S-45..S-50):

- New `cypher-dev` (D-01..D-14: coding defaults, functional core, affected tests, commit identity, no `--no-verify`,
  kit-only UI) and `cypher-docs` (DOC-01..DOC-04: STATUS, ADRs, docs split, vision docs). Both in the skills list.
- `cypher-design` trimmed to 299 lines (render budget is a pointer to `cypher-workflow` §3).
- `make check-skills` (every skill <=300 lines, one trigger section) and `make check-evals` in `make check`;
  `evals/<skill>/*/case.yaml` (3 should-load, 2 should-not per skill); `make evals` runs `claude plugin eval` live,
  and the Forgejo `evals` job runs only when `CLAUDE_CODE_OAUTH_TOKEN` is set.
- `templates/hosts.yaml` — `autoload` line for Codex, Antigravity, Copilot and Cursor: load `cypher-workflow` first.
- `templates/project-instructions.md` — identity, working style and skill pointers only (the standing rules live in
  their skills); `rules_audit.py --template` reports 0 rule lines. Re-run `/cypher-setup` to refresh the project text.
- `rules/rules.yaml` — D-* and DOC-* owned; `--check` reports 0 unowned, 0 duplicates, 0 deferred.
- `make check-version` also requires `answers_version: N` when `templates/` changes.
- `make evals` fails on any miss locally; CI runs it at a 95% pass threshold, non-blocking until its first green run.
- The previous-name rule now reads: never call the owner by a previous name or write one; stored historical records keep it.
- Review fixes (PR !2): CI `check` job installs `nodejs npm` for `check-brand`; transcripts expect `answers_version: 2` and
  `test_transcripts` checks them against `templates/variables.yaml`; `cypher-setup` finds the host (step 4) before saving
  (step 5); no plugin text points an agent at a vault item or file for previous names (they live in the owner's people record).

## 0.6.1 — 2026-10-25

needs-setup: true
answers_version: 1

Owner rulings C-01..C-08 applied (cypher-plugin-providers tI2a, S-44, S-51):

- `cypher-secrets` — the agent creates and updates vault items itself (`vault_create`/`vault_update`/`vault_rotate`), never
  prints a value, and delete is ask-first; never ask the owner to run a command (C-01, C-07).
- `cypher-workflow` — scratch/worktree line points to the workspace block; Migrations paragraph (quoted downtime window);
  board comments point to `cypher-design`.
- `cypher-design` — comment logging, factory seats / `ds:watch`, image generation by construction (UI-02..UI-04).
- `rules/rules.yaml`, `tools/rules_audit.py` — rulings recorded as approved (C-08 amended), duplicates become pointers /
  out-of-git proposals, unowned rules awaiting `cypher-dev` / `cypher-docs` are `deferred`; `sources/PROPOSED-out-of-git.md`.
- `skills/SOURCES.md` — re-diffed against the live skills: no upstream change.

## 0.6.0 — 2026-10-25

needs-setup: true
answers_version: 1

`/cypher-setup` (cypher-plugin-providers tD2, S-15..S-19, S-25, S-40):

- `skills/cypher-setup` — up to eight short questions with prefills, saves to the settings record (`settings_set`,
  `answers_version`), renders the instructions, names the host's paste location, writes the file after a confirm on
  Claude Code / Codex / Antigravity. Re-run first asks "keep previous answers, or run the full setup?".
- `scripts/setup_render.py` — the pure core (questions + prefills, keep/full mode, record mapping, render, host lookup,
  write plan with diff); `tests/test_setup_render.py`.
- `templates/variables.yaml` gains `version: 1` and the `providers` question (8 questions now).
- `cypher-start` offers `/cypher-setup` when there is no settings record. Scripted transcripts in `tests/transcripts/`.

House brand from cypherui (cypher-plugin-providers tB, S-08/S-09):

- `make brand` installs the pinned `@cyphercoven/cypher-brand` 0.3.0 (`brand/`, lockfile committed) and
  copies the house app-icon + wordmark into `assets/house/` with its own `cypher-brand sync`; the 1024 px
  app-icon is also `.claude-plugin/icon.png` (square PNG for Claude's plugin directory).
- Every manifest now carries display name "Cypher" and the house icon; `plugin.src.yaml` gains a `brand:` block.
- `make check-brand` (in `make check`): icon sha vs the package, names, pin, PNG size rules, wordmark shipped.

## 0.5.0 — 2026-10-25

needs-setup: true
answers_version: 1

Project-instructions template and per-host paste locations (cypher-plugin-providers tD1, S-14/S-18/S-20):

- `templates/project-instructions.md` — the suite's project instructions with every personal fact
  as a `{{variable}}`; `templates/variables.yaml` declares each (question, type, default source).
- `make render-template FIXTURE=<name>` (or `FIXTURE_FILE=<path>` for a fixture outside the repo);
  non-personal `fixtures/example.yaml` + `fixtures/example-expected.md` drive the tests.
- `templates/hosts.yaml` — where to paste instructions on each of ten hosts, doc URL, check date,
  and file-write target for CLI hosts; `scripts/check_hosts.py --dry-run` compares stored doc-section hashes;
  `docs/hosts-check-task.md` holds the monthly task prompt.

- Rules audit (S-43): `tools/rules_audit.py`, `rules/rules.yaml` (65 rules, 8 conflicts) and the generated `RULES-AUDIT.md`; `scan` now covers them. `--check` is expected to fail until S-44.

## 0.4.1 — 2026-10-25

- Author is `cypherwitch` (all lowercase) on every host's manifest.

## 0.4.0 — 2026-10-25

The five Cypher workflow skills move in as the single source (cypher-plugin-providers tF, S-23/S-24):

- `cypher-workflow`, `cypher-spec`, `cypher-design`, `cypher-mirror` and
  `cypher-secrets` now ship from `skills/`, listed in `plugin.src.yaml`.
  `skills/SOURCES.md` records each source `SKILL.md` sha256.
- Every infra or personal fact the scan rejects is replaced by a
  `knowledge {topic}` call (`workflow-ops`, `factory-run`, `design-mirror`,
  `design-fixtures`, `credentials`); the pages live in the gateway repo.
- `make scan` accepts the sha256 column of `skills/SOURCES.md` only.

## 0.3.0 — 2026-10-25

Every host's manifest, stricter checks (cypher-plugin-providers tA, S-03..S-07):

- `make manifests` now also writes `.codex-plugin/plugin.json`,
  `.cursor-plugin/plugin.json` and `mcp_config.json` (Antigravity). Root
  `plugin.json` / `mcp.json` (Agent Plugins 1.0) stay separate from Claude's
  `.mcp.json`. The `$comment` markers and the Codex `extensions` block are
  gone — both Agent Plugins schemas and `claude plugin validate --strict`
  reject unknown keys.
- `make check-mcp` checks all three host MCP files per dialect, requires
  OAuth/DCR, forbids client credentials.
- New `make validate` (strict Claude validation + vendored Agent Plugins
  1.0.0 schemas) is part of `make check` and CI.
- `make scan` fails on personal names, pronoun phrases, a personal handle,
  and names on an externally supplied previous-name list.
- `make check-version` requires `needs-setup: true` when `templates/` changes.
- Plugin author is now "Cypher" (was a personal name).

## 0.2.1 — 2026-10-11

Fix `scripts/scan.py`'s hostname rule false-positiving on dotted JS property
access (`el.addEventListener`) (cypher-plugin tM, OPS-760):

- A dotted token is now only considered a hostname candidate when its last
  label is a real TLD (`com net org io dev work tv me app local internal
  lan home arpa`); `el.addEventListener`/`document.getElementById`-style
  property access never reaches the allow-list check.
- Dropped the suffix allow-list glob for subdomains of the one allowed app
  domain — only that exact domain is allowed now, so an arbitrary subdomain
  of it is correctly flagged.
  Dropped `ALLOWED_DOTTED_IDENTIFIERS` (`com.openai`) as dead code under the
  new TLD gate (`openai` is not a valid TLD, so it's filtered before the
  allow-list check regardless).
- Reverted `skills/cypher-build-app/template/main.js`'s bracket-notation
  workaround (`el["addEventListener"]`) back to normal dot-notation JS, now
  that the scanner doesn't need it.
- New fixtures/tests: dotted JS passes, a disallowed app-domain subdomain
  fails, an explicit private-range IPv4 literal fails.

## 0.2.0 — 2026-10-11

Real content for the four skills (S-32, S-33, S-34, S-35, S-18, S-37):

- `cypher-start` — calls `onboarding`, answers who the person is signed
  in as, their role, what they can do, and what they're waiting for
  (no role → "ask a Cypher admin to give you a role in CypherOps"), in ≤ 10 lines.
- `cypher-troubleshoot` — for "what's broken" questions, calls `status`
  then `obs_errors {since}` then whatever object tools this person
  holds, reports only what they can reach, never guesses a host, and
  gives one likely cause plus one next action.
- `cypher-build-app` — builds a small web app from `cypherui` kit `cu-*`
  elements only (raw HTML confined to prose/markdown and alert
  descriptions), fetching the kit's `llms.txt`/`custom-elements.json`
  and channel address from `knowledge {topic: "cypherui"}` at run time
  (falling back to `onboarding` while that topic is still landing), with
  a minimal `template/index.html` + `template/main.js` starting point
  that carries no hardcoded channel address.
- `cypher-deploy` — Builder/Owner only; plans a guest-in-own-pool deploy
  and a CypherAuth-fronted publish on a name the person owns, shows the
  plan, waits for confirmation, then acts via `pve_*`; includes a
  symmetric plan-first teardown.
- README gets a "What you get" section naming all four skills.
- `make scan` continues to cover `skills/**` (S-37); the new skill
  bodies and app template carry no real channel address, pool name, or
  host beyond the one gateway URL.

## 0.1.0 — 2026-10-11

Initial scaffold (S-24, S-25, S-26, S-30, S-37):

- `plugin.src.yaml` as the single source of truth, generating
  `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`,
  `.mcp.json`, root `plugin.json` + `mcp.json`, and
  `.agents/plugins/marketplace.json` via `make manifests`.
- One MCP server, `cypher-mcp` (formerly `cypherops-mcp`), streamable HTTP, OAuth via dynamic
  client registration — no headers, no bearer, no static token.
- `make check`: manifest-drift check, `check-mcp`, `scan`, `check-version`,
  each with a fixture under `tests/` proving it fails on bad input.
- Four placeholder skills (`cypher-start`, `cypher-troubleshoot`,
  `cypher-build-app`, `cypher-deploy`) — intent only, no infra facts; real
  content lands in a later task.
- Forgejo Actions workflow running `make check` on push and PR.
