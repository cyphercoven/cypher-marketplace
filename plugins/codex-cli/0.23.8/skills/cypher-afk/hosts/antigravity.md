- **Reports and queue:** a 09:00 morning report is a progress snapshot. Keep AFK on and continue remaining authorized runnable work in this session. Record an early empty or owner-blocked-only queue as queue status without an early morning report. This may end the current turn but never AFK; distinguish it from all authorized work being complete. Reports never start a successor or create a scheduler/wake mechanism.

# cypher-afk on Google Antigravity

The rules are in `../SKILL.md`. The IDE loads `rules/AGENTS.md` automatically; keep HANDOVER.md current by hand and rely on Antigravity's automatic conversation summary across context compaction.

- **Keep HANDOVER.md current after every task:** tick the item, update "Next (exact first action)", and add queue entries so compaction summaries keep the active state.
- **Owner return:** apply the main skill's next-local-morning response eligibility to daytime and overnight AFK. Before 05:00 turn-on uses that same-day morning; otherwise use the next day. Only an actual eligible owner response or an opening explicit off ends AFK.
- **Waiting:** use `factory_events` or `job_poll` through the gateway or reactive background-task notifications inside the session; no polling loops.
- **Surface:** pass `code` as the `surface` when you call the gateway's `session_begin`.
