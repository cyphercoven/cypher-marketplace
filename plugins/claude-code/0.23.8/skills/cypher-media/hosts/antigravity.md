# cypher-media on Google Antigravity

The rules are in `../SKILL.md`. This host has a shell and the gateway as an MCP server.

- **Start:** `session_begin {label: "Cypher: media: weekly maintenance", surface: "code"}`; the NAS watch uses the label "Cypher: ops: TV disk watch".
- **Recurring run:** run on demand, or leave recurring scheduling to a host that manages standing triggers.
- **Finishing the NAS watch:** tell the person to disable the "NAS Disk Watch" scheduled task on the host that runs it.
- **Notify:** put the `<routine_summary>` in your final reply under the conditions in SKILL.md step 9.
- **Files:** write the run log with the edit/write tool, never a shell rewrite of a tracked file.
