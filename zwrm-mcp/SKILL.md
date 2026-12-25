---
name: zwrm-mcp
description: |
  ZWRM's MCP gateway: register upstream MCP servers, compose virtual servers from curated tool selections, connect them to agents or local MCP clients, and manage per-user OAuth connections. Use this skill when the user wants to give an agent external tools, register an MCP server, create a virtual MCP server, connect an OAuth-backed integration (GitHub, Microsoft 365, …), or point Claude Code at ZWRM tools. Triggers on "MCP", "connector", "virtual server", "upstream", "tool access", "connect my account", or "OAuth integration".
allowed-tools:
  - Bash(zwrm *)
---

# zwrm mcp

The MCP gateway sits between agents and external MCP servers. **Upstreams** are the org's registered external servers; **virtual servers** are curated tool selections composed from upstreams; agents and local clients attach to virtual servers, never to upstreams directly.

## Register an upstream

Registering an upstream means handling its credential, so the same rule as
[zwrm-secrets](../zwrm-secrets/SKILL.md) applies: **reference an environment variable, never
write a literal token into the command.** If you don't have the value, ask the user to export
it first.

```bash
# Bearer/header auth
zwrm mcp upstream add linear https://mcp.linear.app/mcp --bearer-token "$LINEAR_API_KEY"

# Per-user OAuth: each member connects their own account
zwrm mcp upstream add ms365 https://gateway.example/ms365 --oauth

# Service-account OAuth (client_credentials)
zwrm mcp upstream add crm https://crm.example/mcp \
  --oauth-client-id "$CRM_CLIENT_ID" \
  --oauth-client-secret "$CRM_CLIENT_SECRET" \
  --oauth-token-url https://auth.example/token

zwrm mcp upstream sync linear      # refresh its tool catalog
zwrm mcp upstream tools linear
```

Prefer `--oauth` where the upstream supports it: each member signs in with their own account,
so there's no long-lived shared secret to store or rotate.

## Compose a virtual server

```bash
zwrm mcp server create dev-tools \
  --upstream "linear:list_issues,create_issue" \
  --upstream github \
  --description "Issue tracking + code review tools"
zwrm mcp server get dev-tools
```

## Give an agent tools

The short way: choose an agent's tools per integration, and which ask first. The platform keeps the virtual servers this needs.

```bash
zwrm agent tools set my-agent ms365 --all --ask-first send-mail   # everything; Send mail waits for a person
zwrm agent tools set my-agent hubspot --tools search-objects,get-object
zwrm agent tools list my-agent
zwrm agent tools remove my-agent hubspot
```

An agent may add tools to its own ask-first list but never take one off. Compose and attach servers by hand (below) for anything finer.

## Attach to an agent

An agent token needs `connectors:read` to list its own attachments and
`connectors:write` to attach, detach, or verify them. Copying connectors from a
different agent is human-only.

```bash
zwrm agent connectors attach my-agent dev-tools
zwrm agent connectors attach my-agent prod-tools --escalate   # human approves each use in autonomous runs
zwrm agent connectors verify my-agent dev-tools               # live initialize → tools/list test
zwrm agent connectors list my-agent
```

## Per-user OAuth connections

```bash
zwrm mcp connect ms365                     # connect YOUR account (opens browser)
zwrm mcp connect ms365 --agent my-agent    # authorize the AGENT's own identity
zwrm mcp upstream grants ms365             # who's connected
zwrm mcp disconnect ms365
```

## Use from a local MCP client

```bash
zwrm mcp install dev-tools                 # print Claude Code config (--client/--all for others)
zwrm mcp                                   # stdio MCP server exposing agent runs themselves
```

## Command reference

```text
zwrm mcp — Run an MCP server over stdio or manage servers, upstreams and grants

zwrm mcp agent-connectors — List agent connections in the workspace
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm mcp callback-url — Show the callback URL for OAuth configuration
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm mcp connect <upstream> — Connect your account (or an agent's) to a per-user OAuth upstream
      --agent string   Authorize this agent (id or instance) instead of yourself

zwrm mcp disconnect <upstream> — Disconnect your account (or an agent's) from a per-user OAuth upstream
      --agent string   Disconnect this agent (id or instance) instead of yourself

zwrm mcp discover-scopes — Discover a server's OAuth scopes
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --url string          url

zwrm mcp grants — List grants across upstreams
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm mcp install <server> — Print client config to connect to a virtual server
      --all             Print config for every supported client
      --client string   Target client (default claude-code)

zwrm mcp registry — Browse the MCP server registry
      --cursor string       cursor
      --json                Print compact JSON for scripts
      --limit string        limit
      --param stringArray   API query parameter key=value (repeatable)

zwrm mcp server — Manage virtual MCP servers (curated tool compositions)

zwrm mcp server add-upstream <server> — Add upstreams to an existing virtual server
      --replace                Overwrite the tool selection of an upstream already in the composition
      --upstream stringArray   Upstream selection "name" or "name:tool1,tool2" (repeatable)

zwrm mcp server create <name> — Create a virtual server from upstream tool selections
      --description string     Description (served as MCP instructions)
      --share                  Share it with the organization at once (default: private to you; its upstreams must be shared)
      --upstream stringArray   Upstream selection "name" or "name:tool1,tool2" (repeatable)

zwrm mcp server get <name> — Show a virtual server and its exposed tools

zwrm mcp server list — List virtual servers

zwrm mcp server remove-upstream <server> <upstream>... — Remove upstreams from a virtual server

zwrm mcp server rm <name> — Remove a virtual server

zwrm mcp server share <name> — Share the server with the organization

zwrm mcp server unshare <name> — Take the server back private

zwrm mcp upstream — Manage the org's registered upstream MCP servers

zwrm mcp upstream add <name> <url> — Register an upstream MCP server
      --allow-private                 Allow private/internal addresses (host-admin only)
      --bearer-password string        Name of a stored password to send as the bearer token
      --bearer-token string           Bearer token sent to the upstream
      --header stringArray            Custom auth header "Name: value" (repeatable)
      --header-password stringArray   Header with a stored password as its value, "Name=password" (repeatable)
      --identity-policy string        Whose account a member's agent chat uses with --oauth: user (default), user_then_agent, or agent (your own connection, or the operator role)
      --oauth                         Per-user OAuth sign-in (each member connects their own account)
      --oauth-client-id string        OAuth client ID (client_credentials flow, or a pre-registered app with --oauth)
      --oauth-client-secret string    OAuth client secret (client_credentials flow, or a pre-registered app with --oauth)
      --oauth-issuer string           Pin the authorization server for --oauth (e.g. https://login.microsoftonline.com/<tenant>/v2.0); requires --oauth-client-id
      --oauth-scope string            Optional space-separated OAuth scopes
      --oauth-token-url string        OAuth token endpoint URL (client_credentials flow)
      --share                         Share it with the organization at once (default: private to you)
      --transport string              Upstream transport: streamable-http (default) or sse

zwrm mcp upstream agent-credentials <name> — Set the app credentials an agent acts as on a per-user OAuth upstream
      --agent string           The agent (id or name) whose own account they are
      --clear                  Remove the app credentials
      --client-id string       The app's client ID
      --client-secret string   The app's client secret
      --scope string           Scope to request (optional)
      --token-url string       The OAuth token URL (Front: the AI agent's OAuth URL)

zwrm mcp upstream flow <name> <state> — Check an OAuth grant flow
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm mcp upstream grants <name> — List connected accounts on a per-user OAuth upstream

zwrm mcp upstream list — List registered upstreams

zwrm mcp upstream rm <name> — Remove an upstream
      --force   Remove even when virtual servers reference this upstream

zwrm mcp upstream share <name> — Share the upstream with the organization

zwrm mcp upstream show <name> — Inspect one upstream
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm mcp upstream sync <name> — Re-sync an upstream's tool catalog

zwrm mcp upstream tools <name> — List an upstream's synced tool catalog

zwrm mcp upstream unshare <name> — Take the upstream back private

zwrm mcp upstream update <name> — Change an upstream's settings
      --calls-per-minute int     most tool calls a minute it takes, the whole organization together; 0 for the default
      --identity-policy string   user, user_then_agent, or agent

zwrm mcp wordpress — Manage wordpress

zwrm mcp wordpress add <name> — Connect a WordPress site. Supply credentials through --data -
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --name string         name
      --param stringArray   API query parameter key=value (repeatable)
      --site-id string      site id
      --site-url string     site url

zwrm mcp wordpress list <name> — List WordPress sites for an upstream
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm mcp wordpress remove <name> <id> — Remove a WordPress site
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm mcp wordpress update <name> <id> — Rename a WordPress site
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --name string         name
      --param stringArray   API query parameter key=value (repeatable)
```

## Tips

- **Curate tools per virtual server** (`name:tool1,tool2`) — smaller tool sets make agents faster and safer than exposing whole upstreams.
- **`--escalate` on attach** pauses normal connector tool calls for human approval during autonomous runs. It is an orchestration safeguard, not a sandbox boundary against arbitrary code already executing inside the agent VM; narrow write scopes or separate lower-trust agents into another org.
- **`verify` before debugging an agent** — it tests the full path (gateway → upstream → auth) in one shot.
- On a per-user OAuth upstream, tool calls run under whoever's grant applies (the caller's, or the agent's own via `--agent` connect).

## See also

- [zwrm-agent](../zwrm-agent/SKILL.md) — the agents these connectors serve
