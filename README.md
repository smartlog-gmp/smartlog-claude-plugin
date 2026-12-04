# smartlog

Claude Code plugin for the Smartlog MCP.

The server URL is `https://api.${INTEGRATOR}.${ENVIRONMENT}.app.smartlog.coffee/mcp`. `ENVIRONMENT` defaults to `acceptance`. Claude Code asks for `INTEGRATOR` when the plugin is enabled.

The OAuth client id is `mcp`. There is no client secret. Run `/mcp` and sign in against that integrator's Keycloak realm.

## Install

```bash
claude plugin marketplace add smartlog-gmp/smartlog-claude-plugin
claude plugin install smartlog@smartlog-claude
```

Or from a session, on Claude Code v2.1.275 or later:

```text
/plugin install smartlog --marketplace smartlog-gmp/smartlog-claude-plugin
```

## Keycloak

Each realm needs a public client named `mcp`:

- Standard flow on, client authentication off
- Optional client scope `offline_access`
- Valid redirect URI `http://localhost:*`

Claude Code sends `http://localhost:<port>/callback` and the port changes. `http://localhost:8787/callback` is the Cursor redirect and does not match.
