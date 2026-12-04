# Smartlog

Connect Claude to your Smartlog environment.

[www.smartlog.com](https://www.smartlog.com)

The server address is `https://api.<integrator>.production.app.smartlog.com/mcp`. Claude asks for your environment name when the plugin is enabled. The first connection opens a browser window so you can sign in.

## Install

From a terminal:

```bash
claude plugin marketplace add smartlog-gmp/smartlog-claude-plugin
claude plugin install smartlog@smartlog-claude --config INTEGRATOR=smartlog
```

Replace `smartlog` with your environment name, for example `abn-cleanroom-tech`.

From a Claude Code session, on version 2.1.275 or later:

```text
/plugin install smartlog --marketplace smartlog-gmp/smartlog-claude-plugin
```

The install dialog asks for **Integrator**. You can open it again with:

```text
/plugin configure smartlog@smartlog-claude
```

In the Claude desktop app, open the **Code** tab, then **Customize → Plugins → Smartlog → Settings**. Install the plugin for your user. A project-scoped install has no settings page. Enter **Integrator** and start a new session.

## Sign in

Run `/mcp` and sign in when the browser opens. If the connection still asks you to register a new application, remove the connector and add this plugin again. Do not leave the client identifier empty.

## Update

```bash
claude plugin update smartlog@smartlog-claude
```

Version `1.2.0` is the release that uses the wording in this page. An older install stays on its previous copy until you update.
