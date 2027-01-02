---
name: zwrm
description: |
  MicroVM orchestration via the ZWRM CLI. Use this skill whenever the user wants to deploy an app, manage VMs, manage Postgres databases, view logs, manage secrets, run coding agents, schedule agent runs, or connect MCP tools on ZWRM. Also use when they say "deploy", "launch", "scale", "spin up a VM", "start a database", "check status", or reference managing infrastructure on ZWRM. Do NOT trigger for local file operations, git commands, or code editing tasks unrelated to ZWRM.
allowed-tools:
  - Bash(zwrm *)
---

# ZWRM CLI

Deploy and manage lightweight Firecracker microVMs: apps, managed Postgres, persistent volumes, secrets, coding agents, and an MCP gateway — all through one CLI.

Generated from zwrm `v0.46.13`. `zwrm <command> --help` is always authoritative.

## Prerequisites

The `zwrm` binary must be installed and authenticated. Check with:

```bash
zwrm auth whoami
```

If not installed or not logged in, see [rules/install.md](rules/install.md). For security guidelines, see [rules/security.md](rules/security.md).

## Picking the right command

| Need | Command | Skill |
| --- | --- | --- |
| Deploy an application | `zwrm deploy` | [zwrm-deploy](../zwrm-deploy/SKILL.md) |
| Managed database | `zwrm postgres create` | [zwrm-postgres](../zwrm-postgres/SKILL.md) |
| Persistent storage | `zwrm volumes create` | [zwrm-volumes](../zwrm-volumes/SKILL.md) |
| Environment variables / API keys | `zwrm secrets set` | [zwrm-secrets](../zwrm-secrets/SKILL.md) |
| See VM output, get a shell | `zwrm logs` / `zwrm ssh` | [zwrm-logs](../zwrm-logs/SKILL.md) |
| Check what's running | `zwrm status` | [zwrm-status](../zwrm-status/SKILL.md) |
| Autonomous coding agent | `zwrm agent run` | [zwrm-agent](../zwrm-agent/SKILL.md) |
| Cron / event-driven agent runs | `zwrm schedules` / `zwrm triggers` | [zwrm-agent](../zwrm-agent/SKILL.md) |
| MCP tools for agents | `zwrm mcp` | [zwrm-mcp](../zwrm-mcp/SKILL.md) |

## Command map

```text
zwrm admin         Admin operations for the control plane
zwrm agent         Manage agents and their workspaces
zwrm apps          List, launch and inspect apps and manage access
zwrm audit         List, export, verify and stream audit logs
zwrm auth          Manage authentication
zwrm connectors    Call this chat's or run's connectors from a script on the agent's computer
zwrm credits       Credits: balance, plan terms, history, usage
zwrm deploy        Deploy an application
zwrm destroy       Destroy machines or entire application
zwrm files         Hand files to connector tools, and save files they return
zwrm host          Manage hosts in the cluster
zwrm init          Initialize a new zwrm.toml configuration
zwrm integrations  Connect external services and manage agent access
zwrm keys          Manage your own keys and subscriptions
zwrm knowledge     Manage knowledge bases, search documents and download versions
zwrm logs          View VM console logs
zwrm machines      Inspect health, metrics and restart history or control a machine
zwrm mcp           Run an MCP server over stdio or manage servers, upstreams and grants
zwrm models        Discover gateway models and agent runtimes
zwrm org           Manage organizations and org resources
zwrm passwords     Keep passwords and keys for connections, by zwrm or in a password manager
zwrm platform      Check the control plane and its SSH certificate authority
zwrm postgres      Manage PostgreSQL databases
zwrm privacy       Manage personal data requests, retention rules and legal holds
zwrm projects      Organise chats into projects and manage sharing
zwrm prompts       Save, share and edit prompts
zwrm rebuild       Build an app again from its last deploy and roll it out
zwrm routes        Manage application routes
zwrm safety        Manage policies, masking, credentials, alerts and pauses
zwrm scale         Scale application to desired number of machines
zwrm schedules     Manage scheduled agent runs (cron → agent runs)
zwrm secrets       Manage application secrets
zwrm sftp          Transfer files to/from a running VM via SFTP
zwrm share         Share an app with the organization
zwrm skills        Manage the skill library (validated bundles agents can enable)
zwrm ssh           SSH into a running VM or run a remote command on it
zwrm status        Show application and machine status
zwrm tasks         See and cancel the tasks agents asked other agents for
zwrm templates     Manage agent templates
zwrm transfer      Move an app to another organization
zwrm triggers      Manage inbound triggers (external events → agent runs)
zwrm unshare       Take a shared app back private
zwrm volumes       Manage persistent volumes
zwrm webhooks      Manage outbound webhooks and inspect or retry deliveries
```

## Global flags

Available on every command:

```text
      --api-url string   Control plane API URL (default: https://zwrm.io)
      --config string    config file (default is $HOME/.zwrm/config.toml)
      --org string       Organization slug or ID (overrides env/config)
  -v, --verbose          Enable verbose output
```

## Authentication and orgs

```text
zwrm auth — Manage authentication

zwrm auth login — Login via browser or API token
      --token string   API token (for headless/SSH environments)

zwrm auth logout — Clear saved credentials

zwrm auth sessions — List or revoke sign-ins

zwrm auth sessions list — List your CLI and agent sign-ins
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm auth sessions revoke <session-id> — Revoke one sign-in
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm auth sessions revoke-all — Revoke all CLI sign-ins
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm auth token — Show current token info

zwrm auth tokens — Manage API tokens

zwrm auth tokens create — Create a new API token (optionally capability-scoped)
      --expiry string    Token expiry duration (e.g. '8760h' for 1 year, empty for no expiry)
      --integration      An app uses the token for many people: what it sends into a shared chat names nobody, not you
      --name string      Token name (e.g. 'github-actions')
      --org string       Organization id or slug the scoped token is bound to (default: your target org)
      --scopes strings   Capability set (comma-separated resource:action, e.g. apps:read,deploy,logs:read); empty = unrestricted token

zwrm auth tokens list — List API tokens

zwrm auth tokens revoke <token-id> — Revoke an API token

zwrm auth tokens update <token-id> — Change an API token
      --integration   An app uses the token for many people (--integration=false clears it)

zwrm auth whoami — Show current authenticated user

zwrm org — Manage organizations and org resources

zwrm org api-keys — List, issue and revoke organisation-owned API keys

zwrm org api-keys create — Create an organisation key and print its secret once
      --agents strings            agents (comma-separated)
      --data string               JSON object, @file or - for stdin. Use stdin or a file for secrets
      --expires-in-days int       expires in days
      --json                      Print compact JSON for scripts
      --knowledge-bases strings   knowledge bases (comma-separated)
      --name string               name
      --param stringArray         API query parameter key=value (repeatable)
      --scopes strings            completions, embeddings, knowledge:read, knowledge:write or sessions (comma-separated)

zwrm org api-keys list — List organisation-owned API keys, including revoked keys
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org api-keys revoke <id> — Revoke an organisation-owned API key
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm org create <name> — Create a new organization

zwrm org deletion — Manage deletion

zwrm org deletion cancel — Cancel pending workspace deletion
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm org deletion request — Request workspace deletion
      --confirmation-name string   confirmation name
      --data string                JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                       Print compact JSON for scripts
      --param stringArray          API query parameter key=value (repeatable)
      --yes                        Confirm this change

zwrm org deletion show — Show pending workspace deletion
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org departures — Members who left, and what they still own (org admins)

zwrm org departures delete <user-id> — Delete now what a member who left still owns privately
      --yes   confirm the deletion

zwrm org departures list — List members who left, with what they still own

zwrm org departures reassign <user-id> --to <member-user-id> — Hand what a member who left still owns to another member
      --to string   the member who takes over (user id)

zwrm org domains — Manage domains

zwrm org domains create — Register a custom domain
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --domain string       domain
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org domains delete <domain-id> — Remove a custom domain
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm org domains list — List custom domains
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org domains show <domain-id> — Inspect domain verification
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org domains verify <domain-id> — Check the DNS verification record
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org egress — Show or set where the organization's agents may connect

zwrm org egress clear — Remove the organization's network policy

zwrm org egress set — Replace the organization's network policy
      --allow stringArray        Allowed site, with its subdomains (repeatable)
      --allow-cidr stringArray   Allowed IP address or CIDR (repeatable)
      --allow-port ints          Limit --allow-cidr to these TCP ports
      --block stringArray        Blocked site, with its subdomains (repeatable)
      --block-cidr stringArray   Blocked IP address or CIDR (repeatable)
      --mode string              deny_all (allow list) or allow_all (block list)

zwrm org exports — Manage exports

zwrm org exports download <id> <n> — Download a workspace export part
  -o, --output string       New local file, or - for stdout
      --param stringArray   API query parameter key=value (repeatable)

zwrm org exports list — List workspace exports
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org exports show <id> — Show export progress and parts
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org exports start — Start a workspace export
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --language string     language
      --param stringArray   API query parameter key=value (repeatable)
      --private             Include private data
      --time-zone string    time zone

zwrm org gateway-usage — Show gateway usage
      --days string         days
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org groups — Manage groups

zwrm org groups create — Create a group
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --members strings     members (comma-separated)
      --monthly-units int   monthly units
      --name string         name
      --on-limit string     on limit
      --param stringArray   API query parameter key=value (repeatable)

zwrm org groups delete <group-id> — Delete a group
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm org groups list — List groups and members
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org groups take-back <group-id> — Resume local management of a group
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm org groups update <group-id> — Change group membership or budget
      --add strings         add (comma-separated)
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --members strings     Replace all members (comma-separated)
      --monthly-units int   monthly units
      --name string         name
      --on-limit string     on limit
      --param stringArray   API query parameter key=value (repeatable)
      --remove strings      remove (comma-separated)

zwrm org limits — Show your effective limits
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org list — List organizations

zwrm org llm-provider — Manage external OpenAI-compatible model providers
      --mine   Manage your own providers, for your own private chats and runs

zwrm org llm-provider add <name> — Register an external provider
      --allow-private        permit a private/internal address (host-admin only)
      --api-key string       bearer API key; "-" reads it from stdin (omit for keyless endpoints)
      --base-url string      OpenAI-compatible API root (required)
      --eu-resident          self-declare the endpoint as EU-resident (label only)
      --header stringArray   custom auth header "Name: value" (repeatable; e.g. Azure's api-key). Mutually exclusive with --api-key
      --model stringArray    model id served by the endpoint (repeatable; omit to discover)

zwrm org llm-provider disable <name> — Disable a provider's models

zwrm org llm-provider discover [name] — List the models an endpoint advertises, without registering it
      --api-key string       bearer API key; "-" reads it from stdin
      --base-url string      endpoint to probe (omit when naming a registered provider)
      --header stringArray   custom auth header "Name: value" (repeatable)

zwrm org llm-provider enable <name> — Enable a provider's models

zwrm org llm-provider list — List registered external providers

zwrm org llm-provider remove <name> — Remove a provider registration

zwrm org llm-provider show <name> — Show one provider and its models

zwrm org llm-provider sync <name> — Refresh the model list from the endpoint's /models listing

zwrm org llm-provider update <name> — Update a provider's URL, API key, or EU label
      --api-key string       new bearer API key; "-" reads it from stdin
      --base-url string      new OpenAI-compatible API root
      --clear-api-key        remove the stored credential (endpoint becomes keyless)
      --eu-resident          self-declared EU-resident label
      --header stringArray   replace the custom auth headers with "Name: value" (repeatable)

zwrm org member-secrets — List member secret metadata
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org members — Manage members

zwrm org members list — List workspace members
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org plan — Inspect plan usage and set a budget

zwrm org plan budget — Set both monthly_units (null to clear) and on_limit
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --monthly-units int   monthly units
      --on-limit string     fallback or block
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm org plan usage — Show plan consumption
      --groups              groups
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org secrets — Manage organization-wide secrets

zwrm org secrets add --from-file <path> — Add organization secrets from a file
      --from-file string   Path to .env file

zwrm org secrets agents <name> [--all | <agent>...] — Choose which agents get an organization secret
      --all   Give the secret to every agent

zwrm org secrets list — List organization secrets

zwrm org secrets set <name> [value] — Set an organization secret
      --agents strings   Give the secret only to these agents (ids or names)
      --all-agents       Give the secret to every agent of the organization
      --stdin            Read the secret value from standard input instead of argv

zwrm org secrets unset <name> — Remove an organization secret

zwrm org settings — Manage workspace defaults, model routing and sign-in restrictions

zwrm org settings set — Save workspace settings with PUT
      --agents-own-work                     agents own work
      --allowed-models strings              allowed models (comma-separated)
      --app-sign-in-methods strings         app sign in methods (comma-separated)
      --audit-retention-days int            audit retention days
      --brand-logo string                   brand logo
      --brand-name string                   brand name
      --builders-may-add-custom-tools       builders may add custom tools
      --correct-dictations                  correct dictations
      --data string                         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --default-agent-size string           default agent size
      --default-model string                default model
      --default-vm-size string              default vm size
      --ip-allowlist strings                ip allowlist (comma-separated)
      --json                                Print compact JSON for scripts
      --member-keys-allowed                 member keys allowed
      --param stringArray                   API query parameter key=value (repeatable)
      --require-eu-models                   require eu models
      --require-sso                         require sso
      --session-visibility-default string   session visibility default

zwrm org settings show — Show defaults, model routing, sign-in rules and workspace settings
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org settings update — Change settings, including model_routing via --data
      --agents-own-work                     agents own work
      --allowed-models strings              allowed models (comma-separated)
      --app-sign-in-methods strings         app sign in methods (comma-separated)
      --audit-retention-days int            audit retention days
      --brand-logo string                   brand logo
      --brand-name string                   brand name
      --builders-may-add-custom-tools       builders may add custom tools
      --correct-dictations                  correct dictations
      --data string                         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --default-agent-size string           default agent size
      --default-model string                default model
      --default-vm-size string              default vm size
      --ip-allowlist strings                ip allowlist (comma-separated)
      --json                                Print compact JSON for scripts
      --member-keys-allowed                 member keys allowed
      --param stringArray                   API query parameter key=value (repeatable)
      --require-eu-models                   require eu models
      --require-sso                         require sso
      --session-visibility-default string   session visibility default

zwrm org sso — Manage sso

zwrm org sso apps — Manage apps

zwrm org sso apps create <provider-id> — Register a trusted app and display its new secret
      --data string              JSON object, @file or - for stdin. Use stdin or a file for secrets
      --idp-client-id string     idp client id
      --json                     Print compact JSON for scripts
      --name string              name
      --param stringArray        API query parameter key=value (repeatable)
      --return-origins strings   return origins (comma-separated)

zwrm org sso apps list <provider-id> — List trusted SSO apps
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org sso apps revoke <provider-id> <app-id> — Revoke a trusted app
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm org sso apps rotate <provider-id> <app-id> — Rotate the trusted app secret
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm org sso apps update <provider-id> <app-id> — Change trusted return origins
      --data string              JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                     Print compact JSON for scripts
      --param stringArray        API query parameter key=value (repeatable)
      --return-origins strings   return origins (comma-separated)

zwrm org sso scim — Manage scim

zwrm org sso scim create <provider-id> — Issue a SCIM provisioning token
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org sso scim revoke <provider-id> — Revoke SCIM provisioning
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm org sso scim show <provider-id> — Inspect SCIM provisioning
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm org usage — Show monthly workspace usage
      --by string           function, model or group
      --format string       json or csv
      --json                Print compact JSON for scripts
      --lang string         lang
      --month string        YYYY-MM
      --param stringArray   API query parameter key=value (repeatable)
```

Resources belong to organizations. The org scope for an invocation resolves in this order: `--org` flag → `ZWRM_ORG_ID` env var → `org` in `zwrm.toml`. With no scope, reads span all orgs you belong to and new resources land in your personal org.

API tokens can be capability-scoped (`zwrm auth tokens create --scopes apps:read,deploy,logs:read`) — prefer scoped tokens for CI and automation.

## Operator commands

`zwrm host` (host listing, drain/undrain for maintenance) and `zwrm admin` (secrets-keyring rotation, credits, migrations) are cluster-operator commands. They require host-admin access and are not needed for normal app work; see `zwrm host --help` and `zwrm admin --help`.
