# cypher-ops on Google Antigravity

The rules are in `../SKILL.md`. This host has a shell and the gateway as an MCP server.

- **Where you work:** your own worktree of cypherops on a task branch from `origin/main`; the shared checkout is read-only.
- **Files:** use the edit/write tool (or gateway `workspace_edit` / `workspace_write`); never a shell rewrite of a tracked file.
- **Reaching guests:** the gateway tools named in §3, with secrets only through the `secrets:` list.
- **Waiting for an idle service:** chain the check on the machine and read its result, or state what is left to restart and the idle check to run.
- **Done:** run `clean-check.sh` from a current-main worktree and report its last line.
