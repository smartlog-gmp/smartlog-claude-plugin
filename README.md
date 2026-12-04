# smartlog

Claude Code plugin for the Smartlog MCP.

The server URL is `https://api.${INTEGRATOR}.production.app.smartlog.com/mcp`. Claude Code asks for `INTEGRATOR` when the plugin is enabled. Run `/mcp` and sign in.

## Install

```bash
claude plugin marketplace add smartlog-gmp/smartlog-claude-plugin
claude plugin install smartlog@smartlog-claude
```

Or from a session, on Claude Code v2.1.275 or later:

```text
/plugin install smartlog --marketplace smartlog-gmp/smartlog-claude-plugin
```
