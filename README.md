# YanFlux plugins for Claude Code

[YanFlux](https://www.yanflux.com) builds, runs and analyzes fire simulations:
FDS physics on cloud GPUs. This repository is a Claude Code plugin marketplace.
Its one plugin, `yanflux`, lets Claude Code design, check, run and read YanFlux
simulations for you.

## Install

You need a YanFlux account and a personal access token with the **Read**,
**Author** and **Run** scopes (create one under **Billing & plan → API access**).

```sh
claude plugin marketplace add yanflux/claude-plugins
claude plugin install yanflux@yanflux
```

When the plugin is enabled, Claude Code asks for your **personal access
token** (`yfx_…`), which it keeps in your operating system's credential store.
Leave **YanFlux API URL** blank; it defaults to `https://api.yanflux.com`.

Run `/mcp` to check that the `yanflux` server is connected, then ask for a
simulation.

The full guide, including using the MCP server from other clients, is at
https://www.yanflux.com/docs/external-access.

## What's here

- `plugins/yanflux/`: the plugin, with the `yanflux` MCP server and the
  `fire-simulation` skill. See its [README](plugins/yanflux/README.md).
- `.claude-plugin/marketplace.json`: the marketplace listing.

The plugin is MIT licensed (see [LICENSE](LICENSE)). Every run an agent starts spends credits from your YanFlux account. The agent
asks before its first run and sets a credit limit on each one, and your token's
credit cap limits the total.

Questions or problems: service@yanflux.com.
