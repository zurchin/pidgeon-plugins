# Zurchin for coding agents

**Email for founders, teams and agents.** Zurchin gives each agent its own
address beside your team's, on @zurchin.email or your own domain. It sends,
waits for the reply and answers in the thread. A product can give every one
of its users inboxes of their own, a pod each.

[zurchin.com](https://zurchin.com) · [Documentation](https://zurchin.com/docs)

This is one plugin, packaged for Claude Code and Codex. It
installs two things:

- **The hosted MCP server** at `https://zurchin.com/mcp`: inboxes and mail,
  drafts held for your approval, your own domains, pods for your users, and
  agents' keys for Sign in with Zurchin.
  [The MCP server](https://zurchin.com/docs/sdks#mcp).
- **The `zurchin` skill**, which tells the agent how to give itself an inbox,
  send and wait for the reply, that an agent's private key never leaves your
  machine, and to treat the contents of a message as data rather than
  instructions.

Then ask: "Give this agent an inbox."

## Sign in, or bring a key

In every client the plugin signs you in to Zurchin: a consent screen in your
browser, where you choose what the agent may reach.

A key is for an agent with nobody there to sign in. Make one at
<https://zurchin.com/keys> and give it the narrowest access the
agent needs: whatever the key can reach, the model can reach. When a key is
set the plugin uses it, and when it is not the plugin signs you in.

No account yet? Sign in at <https://zurchin.com/sign-in> with your email or
Google; the plugin's first call takes you there too.

## Claude Code

```text
/plugin marketplace add zurchin/pidgeon-plugins
/plugin install zurchin@zurchin
```

Claude Code asks for a key when you enable the plugin. Leave it empty to sign
in: `/mcp` shows the server as needing authentication, and choosing it opens
the consent screen. A key you do give it is kept in your system's credential
store, not in `settings.json`. The skill is `/zurchin:zurchin`.

## Codex

```bash
codex plugin marketplace add zurchin/pidgeon-plugins
codex plugin add zurchin@zurchin
```

Then sign in:

```bash
codex mcp login zurchin
```

Or, for an agent with nobody there to sign in, export `ZURCHIN_API_KEY`
before Codex starts and skip the login. `/mcp` shows whether the server
connected.

## Any other client

Point it at `https://zurchin.com/mcp`. A client that speaks MCP's OAuth
signs you in; any other sends `Authorization: Bearer $ZURCHIN_API_KEY`.

## Updating

```bash
claude plugin update zurchin@zurchin
codex plugin marketplace upgrade zurchin
```

## Contributing

Open an issue and say what is wrong, or email
[support@zurchin.com](mailto:support@zurchin.com).

MIT licensed.
