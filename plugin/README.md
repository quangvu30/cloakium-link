# Cloakium Link plugins for agents

Two plugins let an AI agent (Claude Code, Codex, ChatGPT, Gemini CLI…) use **your own Chrome** through
the [Cloakium Link](https://cloakium.site) extension: read pages, click, type, take screenshots, inspect
network requests and console, across your Chrome profiles.

| Plugin | How it reaches your Chrome | Needs |
|---|---|---|
| [`cloakium-link`](cloakium-link/) | through Cloakium (`https://cloakium.site/api/v1/mcp`), from anywhere | a Cloakium account with a Cloakium Link plan |
| [`cloakium-link-local`](cloakium-link-local/) | a small hub on this computer (`127.0.0.1`), no Cloakium server | Node.js 20.10 or newer, the agent and Chrome on the same computer |

Each plugin bundles its MCP server and a skill that tells the agent how to work safely in a real,
logged-in browser. The marketplace files are at the root of this repository, so you add the repository
itself as a marketplace.

## Cloakium Link (through Cloakium)

### Before you start

1. A Cloakium account with an active Cloakium Link plan.
2. The Cloakium Link extension in each Chrome profile you want to use, signed in, with
   **Remote > Allow CLI agents** turned on.

The first time the agent uses a tool, your client opens a Cloakium page in the browser. Sign in and
approve the connection. You can see and revoke connected apps on the Link page of cloakium.site.

### Claude Code

```
/plugin marketplace add quangvu30/cloakium-link
/plugin install cloakium-link@cloakium
```

Then run `/mcp`, pick `cloakium-link` and authenticate.

### Codex CLI / ChatGPT desktop

```
codex plugin marketplace add quangvu30/cloakium-link
```

Install **Cloakium Link** from the plugin list in the ChatGPT desktop app (or Codex), then sign in
when asked.

### ChatGPT (web) and claude.ai

These apps use the MCP server as a connector; the skill is uploaded separately.

- **ChatGPT:** Settings > Apps & Connectors > Advanced > Developer mode, then create a connector
  with the URL `https://cloakium.site/api/v1/mcp` and OAuth authentication.
- **claude.ai / Claude Desktop:** Settings > Connectors > Add custom connector, URL
  `https://cloakium.site/api/v1/mcp`. To add the skill, zip the skill folder and upload it under
  Settings > Capabilities > Skills:

  ```
  cd plugin/cloakium-link/skills && zip -r cloakium-link.zip cloakium-link
  ```

### Headless agents (API key)

For CI or scripts without a browser to sign in, create an API key with the `link` scope on
cloakium.site and add the MCP server yourself, for example:

```
claude mcp add --transport http cloakium-link https://cloakium.site/api/v1/mcp \
  --header "Authorization: Bearer $CLOAKIUM_API_KEY"
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.cloakium-link]
url = "https://cloakium.site/api/v1/mcp"
bearer_token_env_var = "CLOAKIUM_API_KEY"
```

Keep the key in an environment variable; never commit it.

### Other agents

[`AGENTS.md`](AGENTS.md) has the same instructions as the skill, for Gemini CLI and other agents that read it.

## Cloakium Link Local (Chrome on this computer, no Cloakium server)

`cloakium-link-local` drives the Chrome profiles **on the same computer**, with no Cloakium account,
plan or server. Its MCP server (`server/link-local.mjs`) starts a small hub on `127.0.0.1`.

1. In each Chrome profile you want to use: Cloakium Link (0.8.0 or newer) > **Remote** >
   **CLI agents on this computer** > turn the switch on.
2. Install the plugin (below) and give the agent a task.
3. The first time, Chrome asks you to approve the connection with a 6-digit code. Click **Allow**
   when it matches the code the agent reports.

**Claude Code**

```
/plugin marketplace add quangvu30/cloakium-link
/plugin install cloakium-link-local@cloakium
```

**Codex CLI:** install **Cloakium Link Local** from the same marketplace. If the MCP server does
not start, add it yourself:

```
codex mcp add cloakium-link-local -- node /path/to/cloakium-link/plugin/cloakium-link-local/server/link-local.mjs
```

**Other agents:** any MCP client that runs stdio servers can use
`node /path/to/cloakium-link/plugin/cloakium-link-local/server/link-local.mjs`.

Troubleshooting: `node server/link-local.mjs doctor`. Other commands: `status`, `forget <profile>`,
`reset-key`, `stop`. If port 47321 is taken, set `CLOAKIUM_LINK_LOCAL_PORT` for the agent and the
same port in the extension (Remote > CLI agents on this computer > Advanced).

Once you approve a profile, any program running under your computer account can use it. Keep the
switch off when you do not need it; **Disconnect** in the side panel stops the agent at once.

## Privacy and terms

- Privacy policy: https://cloakium.site/policy#privacy
- Terms: https://cloakium.site/policy#terms

## License

The plugins are licensed under Apache-2.0 ([`LICENSE`](LICENSE), [`NOTICE`](NOTICE)). The Cloakium name
and logo are not covered by the license. `server/link-local.mjs` bundles `ws` (MIT, see
`server/THIRD_PARTY_NOTICES`).

## Development

Everything in this folder is generated from the Cloakium repository (`scripts/gen-agent-plugin.mjs`,
published with `scripts/publish-link.sh`). Edit the source there, not here.
