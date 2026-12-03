# YanFlux for Claude Code

Lets Claude Code build, check, run and read YanFlux fire simulations through
the YanFlux MCP server (`https://api.yanflux.com/mcp`), with a
`fire-simulation` skill carrying the workflow and the fire-engineering design
notes.

## Install

1. In YanFlux, open **Billing & plan → API access** and create a personal
   access token with the **Read**, **Author** and **Run** scopes and a credit
   cap. Copy it; it is shown once.
2. Add the marketplace and install the plugin:

   ```sh
   claude plugin marketplace add yanflux/claude-plugins
   claude plugin install yanflux@yanflux
   ```

3. Claude Code asks for the token when the plugin is enabled and keeps it in
   your OS credential store. Leave the API URL blank; it defaults to
   `https://api.yanflux.com`.
4. Check the connection with `/mcp`, then ask for a simulation, or run
   `/yanflux:fire-simulation`.

Every run spends credits from your account. The agent asks before its first
run, sends a `max_credits` limit with each one, and the token's own cap limits
the total.

Full guide: https://www.yanflux.com/docs/external-access

## Contents

- `.mcp.json`: the `yanflux` HTTP MCP server, authenticated with your token.
- `skills/fire-simulation/SKILL.md`: the workflow and design checklist.
- `skills/fire-simulation/references/`: longer design notes on fire size, mesh
  resolution, openings, outputs, duration, and surfaces.
