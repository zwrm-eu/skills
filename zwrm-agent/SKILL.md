---
name: zwrm-agent
description: |
  Coding agents on ZWRM: interactive agent workspaces, autonomous agent runs, cron schedules, inbound triggers, agent memory, and skills. Use this skill when the user wants a cloud dev VM with Claude Code or Codex, wants to start or continue an autonomous agent run, schedule recurring agent work, route external events to an agent, or curate an agent's memory/skills/instructions. Triggers on "agent", "agent run", "run Claude on", "schedule a run", "cron agent", "trigger", "webhook to agent", "agent memory", or "coding agent VM".
allowed-tools:
  - Bash(zwrm *)
---

# zwrm agent

Agents are named, org-scoped identities with defaults (model, effort, VM size, instructions), their own secrets, memory, skills, and MCP connectors. Use them two ways:

- **Interactive workspace**: `zwrm agent connect <name>` attaches you to a persistent dev VM and opens its configured runtime; `zwrm agent ssh <name>` opens a raw shell instead.
- **Autonomous runs**: `zwrm agent run` executes a prompt headlessly on a fresh VM and reports the result.

## Interactive workspaces

```bash
zwrm agent create my-project --runtime zwrm  # or claude / codex; does not boot a VM
zwrm agent connect my-project               # open the configured agent process
zwrm agent ssh my-project                   # raw shell, without launching the agent
zwrm agent list
zwrm agent resize my-project --volume 20GB
zwrm agent destroy my-project        # stop the VM, KEEP the volume
zwrm agent delete my-project         # remove VM + volume + record (-f to skip confirm)
```

In a terminal, `connect` and `ssh` preflight the name and can offer to create a missing agent after confirmation. In scripts, a missing name is an error; call `create` explicitly.

## Autonomous runs

```bash
zwrm agent run --agent my-project --prompt "Fix the failing CI on main"
zwrm agent run list --status running
zwrm agent run status <run-id>              # status + transcript
zwrm agent run continue <run-id> --prompt "Now add tests for that fix"
zwrm agent run cancel <run-id>
```

- Run VMs are ephemeral; the agent's identity (memory, secrets, connectors) persists across runs.
- `--session my-key` keeps a keyed workspace between runs so context and checkout survive; empty means a fresh workspace each run.
- Per-run overrides: `--model`, `--effort`, `--size`, `--timeout`.
- The zwrm runtime defaults to `auto`, with outage-aware routing across healthy compatible providers; use a concrete catalog alias when exact model identity matters.

## Agent configuration

```bash
zwrm agent update my-project --model opus --effort high \
  --instructions "Prefer small PRs. Never force-push." \
  --size performance-2x
zwrm agent update my-project --name "Hedi" --avatar owl   # what people see; the handle never changes
zwrm agent budget my-project --daily-usd 20 --max-runs 50
zwrm agent logs my-project

# Secrets: pipe the value in, never type it into the command
printf '%s' "$GITHUB_TOKEN" | zwrm agent secrets set GITHUB_TOKEN --stdin --instance my-project
```

Never write a literal token into a `zwrm` command. If you don't have the value, ask the user
to export it (then reference `"$VAR"`) or to run the `--stdin` form themselves — see
[zwrm-secrets](../zwrm-secrets/SKILL.md).

`--allowed-scopes` on `update` constrains what the agent's boot token may do against the platform API (e.g. `apps:read,deploy,logs:read`).

## Memory and skills

```bash
zwrm agent memory list my-project
zwrm agent memory save my-project deploy-rules --description "Release process" --file notes.md
zwrm skills list                                  # org skill library
zwrm agent skills enable my-project <skill>       # live-syncs running workspaces
```

## Schedules (cron → runs)

```bash
zwrm schedules create nightly-triage --agent my-project \
  --cron "0 6 * * *" --prompt "Triage new GitHub issues; comment on each"
zwrm schedules list
zwrm schedules get <schedule-id>      # the whole schedule, its prompt included
zwrm schedules update <schedule-id> --cron "0 6 * * 1-5"
zwrm schedules firings <schedule-id>
zwrm schedules pause <schedule-id>
```

Change a schedule with `update`, after reading it with `get`: `list` leaves out the prompt, and `--prompt` replaces the whole text. Deleting and recreating it gives it a new id and drops its session key, tags and firing log.

## Triggers (external events → runs)

Triggers give you a webhook URL; each delivery starts a run:

```bash
zwrm triggers create sentry-alerts --default-agent my-project \
  --instruction "Investigate this Sentry alert and open an issue if real"
zwrm triggers get <trigger-id>        # instruction, template, match and routes
zwrm triggers update <trigger-id> --instruction "Investigate and link the related issue"
zwrm triggers deliveries <trigger-id>
```

Read a trigger with `get` before `update`: `list` leaves out the instruction, and `--instruction` replaces the whole text.

`--match` gates deliveries, `--routes` picks agents per payload, `--session-key-path` keys workspace continuity on a payload field, `--secret` imports a provider-minted signing secret (Linear, Shopify, Sentry, Front).

Change a trigger with `update`. A recreated trigger gets a new hook URL and secret, so the sender keeps posting to the old one.

## Command reference

```text
zwrm agent — Manage agents and their workspaces

zwrm agent activity — Show recent agent activity
      --hours string        hours
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent asana — Manage asana

zwrm agent asana delete <agent-id> — End an agent's sign-in to its Asana user
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm agent asana list — List the agents that are Asana users
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent asana show <agent-id> — Show the Asana user an agent is
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent budget [instance] — Show or set an agent's daily spend/run caps
      --daily-usd float   Daily spend cap in USD (0 = unlimited)
      --max-runs int      Daily run-count cap (0 = unlimited)

zwrm agent chat — Find, share, organise and export chats

zwrm agent chat account <agent> <chat> <connection> <speaker|owner|agent> — Choose whose account a shared chat's calls to a connection use

zwrm agent chat export <agent> <chat>... — Save chats as Markdown or JSON, several as a zip
      --format string   md or json (default "md")
  -o, --output string   file to write, - for the terminal (default: the chat's name)

zwrm agent chat knowledge — Choose the knowledge bases available in a chat

zwrm agent chat knowledge attach <agent-id> <workspace-ref> <kb> — Select a knowledge base for a chat
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent chat knowledge detach <agent-id> <workspace-ref> <kb> — Remove a knowledge base from a chat
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm agent chat knowledge list <agent-id> <workspace-ref> — Show the knowledge selected for a chat
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent chat list — List chats across agents
      --agent string           agent
      --cursor string          cursor
      --json                   Print compact JSON for scripts
      --limit string           limit
      --param stringArray      API query parameter key=value (repeatable)
      --scope string           scope
      --updated-since string   updated since

zwrm agent chat project <workspace-id> — Assign a project. Send a null project_id in --data to remove it
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --project-id string   project id

zwrm agent chat search — Find matching conversations
      --agent string        agent
      --json                Print compact JSON for scripts
      --limit string        limit
      --param stringArray   API query parameter key=value (repeatable)
      --q string            Search text

zwrm agent chat share <agent> <chat> — Share a chat (its key or workspace id) with the organization, or with chosen members or groups
      --group stringArray   Share with whoever is in this group (name or id; repeatable), instead of the whole organization
      --knowledge           Let the shared chat search your own private and chosen-members knowledge bases
      --memories            Bring your own memories into the shared chat
      --skills              Bring your own skills into the shared chat
      --with strings        Share with only these members (email or user id), instead of the whole organization

zwrm agent chat sign-ins <agent> <chat> <on|off> — Let a shared chat use your own sign-ins during your turns

zwrm agent chat unshare <agent> <chat> — Take a shared chat back private

zwrm agent connect <agent-ref> — Open an agent's configured process

zwrm agent connectors — Manage an agent's MCP connectors (gateway virtual servers)

zwrm agent connectors attach <agent> <server> — Attach a virtual server to an agent
      --disabled   Attach without enabling (no tools until re-enabled)
      --escalate   Pause this connector's tools for a human during autonomous runs

zwrm agent connectors copy <agent> --from <source-agent> — Copy another agent's connectors (with their enabled/escalate flags)
      --from string   Source agent (id or name) to copy connectors from

zwrm agent connectors detach <agent> <server> — Detach a virtual server from an agent

zwrm agent connectors list <agent> — List the virtual servers attached to an agent

zwrm agent connectors verify <agent> <server> — Live-test a connector (initialize → tools/list against its upstream)

zwrm agent create [handle] — Create an agent definition without booting a VM
      --allowed-scopes strings   Boot-token capabilities (comma-separated resource:action); empty = the platform default set. A scoped login can only grant capabilities it holds itself
      --avatar string            Bird avatar: zwrm, woodpecker, eagle, owl, toucan, cardinal, hummingbird, duck, parrot, heron (default: one the client picks)
      --locale string            With --preset: language of the instructions and routines, en or de (default en)
      --name string              Display name people see, up to 40 characters (default: the handle, or the preset's name)
      --no-computer              Give its chats no computer (zwrm runtime only): they start at once, but have no shell, terminal or browser, and read files but make none except images. Applies to new chats, runs and routines
      --preset string            Start from a preset (see 'zwrm agent presets'), e.g. finance
      --routines strings         With --preset: routine ids to schedule (default the preset's default routines; pass "" for none)
      --runtime string           Agent runtime: zwrm, claude, or codex (with --preset, replaces the preset's)
      --size string              VM size preset (default: performance-2x, or shared-cpu-4x on plans limited to shared sizes such as trials)
      --template string          Agent template (name, ID or github.com/user/repo)
      --timezone string          With --preset: IANA time zone the routines' times are in (default Europe/Berlin)

zwrm agent deep-research <agent-id> — Show deep research availability
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent delete [instance] — Delete an agent entirely (VM, volume, and record)
  -f, --force   Skip confirmation prompt

zwrm agent delete-volume <agent-id> — Delete an agent's persistent volume
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm agent destroy [instance] — Destroy a running agent VM (preserves volume)

zwrm agent egress [instance] — Show or set where an agent may connect

zwrm agent egress clear [instance] — Remove an agent's own network policy

zwrm agent egress set [instance] — Replace an agent's own network policy
      --allow stringArray        Allowed site, with its subdomains (repeatable)
      --allow-cidr stringArray   Allowed IP address or CIDR (repeatable)
      --allow-port ints          Limit --allow-cidr to these TCP ports
      --block stringArray        Blocked site, with its subdomains (repeatable)
      --block-cidr stringArray   Blocked IP address or CIDR (repeatable)
      --mode string              deny_all (allow list) or allow_all (block list)

zwrm agent files — Browse, transfer and remove files in an agent workspace
      --workspace string   Workspace id or key (default "default")

zwrm agent files get <agent-id> <path> — Download a file from the workspace
  -o, --output string       New local file, or - for stdout
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent files ls <instance> [path] — List a workspace directory

zwrm agent files put <agent-id> <path> — Upload a local file into the workspace
      --file string         Local file to upload, or - for stdin
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent files rm <instance> <path> — Remove a workspace file
  -r, --recursive   Remove a directory and its contents

zwrm agent goals <agent> — What an agent looks after

zwrm agent instructions — See how an agent's instructions changed, and bring an earlier version back

zwrm agent instructions diff <agent> <version> — Show what a version changed
      --from int   Version to compare with (default: the one before)

zwrm agent instructions history <agent> — List the versions, newest first

zwrm agent instructions restore <agent> <version> — Use an earlier version's text again, as a new version

zwrm agent instructions show <agent> <version> — Print one version

zwrm agent knowledge — Choose the knowledge bases available to an agent

zwrm agent knowledge attach <agent-id> <kb> — Give an agent access to a knowledge base
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent knowledge detach <agent-id> <kb> — Detach a knowledge base from an agent
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm agent knowledge list <agent-id> — List knowledge bases assigned to an agent
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent list — List agents across all organizations

zwrm agent logins — Keep the website logins an agent signs in with

zwrm agent logins create <agent-id> — Give an agent a login for a website. Pass the password as {"password":...} through --data @file or -, so it stays out of your shell history
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --sites strings       Where it may be used (comma-separated)
      --username string     username

zwrm agent logins delete <agent-id> <login-id> — Delete an agent's login
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm agent logins list <agent-id> — List the website logins an agent uses. Never their passwords
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent logs [instance] — Show activity logs for an agent
      --limit int   Maximum number of log entries (default 50)

zwrm agent mail — An agent's own email addresses

zwrm agent mail access <agent> — Show or set who can email an agent, and whom it may email
      --anyone string           Anyone else: off, read or read_write
      --ask-outside             Outlook only: ask a person first before an email goes to anyone outside your company (--ask-outside=false switches it off)
      --clear-contacts          Empty the contacts
      --company string          People in your company: off, read or read_write
      --contacts strings        Replace the contacts: domains and addresses, comma-separated
      --contacts-level string   Your contacts: off, read or read_write
      --mailbox string          Only this mailbox: gmail or outlook

zwrm agent mail google — Manage google

zwrm agent mail google create <agent-id> — Create an agent mailbox
      --contacts strings    contacts (comma-separated)
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent mail google delete <agent-id> — Remove an agent mailbox
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm agent mail google show <agent-id> — Inspect a Google mailbox
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent mail google update <agent-id> — Change mailbox access and contacts
      --contacts strings    contacts (comma-separated)
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent memory — Curate an agent's durable memory entries
      --mine           Act on your own memories on the agent
      --owner string   Act on this member's own memories (org admins: show and delete)

zwrm agent memory copy <agent> <memory-id> — Copy a memory you can see into the agent's memories or your own on it
      --to string   Where the copy goes: own (yours) or agent (the agent's, operators only) (default "own")

zwrm agent memory delete <agent> <slug> — Delete a memory entry

zwrm agent memory list <agent> — List the agent's memory entries

zwrm agent memory save <agent> <slug> — Create or replace a memory entry (body from --body, --file, or stdin)
      --body string          Entry body (markdown)
      --description string   One-line summary shown in the recall index (required)
      --file string          Read the body from a file
      --kind string          Optional category: user | project | reference | feedback

zwrm agent memory share <agent> <slug> — Share a memory entry with the organization: every member and agent can look it up

zwrm agent memory shared — List the memories members shared with the organization
      --query string   Words to look for in the slug, description or body

zwrm agent memory show <agent> <slug> — Print one memory entry's body

zwrm agent memory unshare <agent> <slug> — Take a shared memory entry back

zwrm agent presets — List the presets an agent can start from
      --locale string   Language: en or de (default en)

zwrm agent resize [instance] — Resize an agent's persistent volume
      --volume string   New volume size (e.g., 20GB, 500MB)

zwrm agent run — Start an agent run (a prompt on one of your agents)
      --agent string       Run on this agent (instance name or agent ID) (required)
      --effort string      Reasoning effort: low|medium|high|xhigh|max (default: agent default)
      --model string       Model, runtime-specific: opus/sonnet/haiku/fable for claude, auto [the zwrm default] or a catalog alias for zwrm, catalog aliases for codex (default: agent default)
      --prompt string      Task prompt for the agent (required)
      --session string     Session continuity key: same key = continue that workspace's context; empty = fresh workspace per run
      --size string        VM size preset for this run's VM, e.g. performance-2x (default: agent default)
      --timeout duration   Hard run timeout, e.g. 30m (0 = server default)

zwrm agent run cancel <run-id> — Cancel an agent run

zwrm agent run continue <run-id> — Continue a finished run's conversation with a follow-up run
      --effort string      Reasoning effort (default: the run being continued)
      --model string       Model, runtime-specific: opus/sonnet/haiku/fable for claude, auto or a catalog alias for zwrm, catalog aliases for codex (default: the run being continued)
      --prompt string      Follow-up prompt (required)
      --size string        VM size preset (default: the run being continued)
      --timeout duration   Hard run timeout, e.g. 30m (0 = server default)

zwrm agent run list — List agent runs
      --status string   Filter by status (queued, running, completed, failed, ...)

zwrm agent run status <run-id> — Show an agent run's status and result

zwrm agent secrets — Manage secrets for an agent instance

zwrm agent secrets add --from-file <path> — Add secrets from a file
      --from-file string   Path to .env file
      --instance string    Agent instance name (default "default")

zwrm agent secrets list — List secrets for an agent
      --instance string   Agent instance name (default "default")

zwrm agent secrets set <name> [value] — Set a secret for an agent
      --instance string   Agent instance name (default "default")
      --stdin             Read the secret value from standard input instead of argv

zwrm agent secrets unset <name> — Remove a secret from an agent
      --instance string   Agent instance name (default "default")

zwrm agent sessions — Start sessions, send messages, follow events and respond to permission requests

zwrm agent sessions citations <agent-id> <session-id> — Resolve session citations
      --json                Print compact JSON for scripts
      --n string            Comma-separated citation numbers
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent sessions command <agent-id> <session-id> — Invoke a session command
      --arguments string    arguments
      --command string      command
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --model string        model
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent sessions commands <agent-id> <session-id> — List available session commands
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent sessions compact <agent-id> <session-id> — Compact a conversation
      --data string           JSON object, @file or - for stdin. Use stdin or a file for secrets
      --instructions string   instructions
      --json                  Print compact JSON for scripts
      --param stringArray     API query parameter key=value (repeatable)

zwrm agent sessions create <agent-id> — Start or resume an interactive session
      --append-system-prompt string   append system prompt
      --cwd string                    cwd
      --data string                   JSON object, @file or - for stdin. Use stdin or a file for secrets
      --effort string                 effort
      --fresh                         fresh
      --json                          Print compact JSON for scripts
      --model string                  model
      --notify                        notify
      --param stringArray             API query parameter key=value (repeatable)
      --permission-mode string        permission mode
      --resume-session-id string      resume session id
      --session-key string            session key
      --visibility string             visibility

zwrm agent sessions end <agent-id> <session-id> — End an interactive session
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm agent sessions events <agent-id> <session-id> — Read the timeline or follow live events
      --after-seq string    after seq
      --before-seq string   before seq
      --follow              Follow the live event stream (SSE)
      --json                Print compact JSON for scripts
      --last-turns string   last turns
      --lean                lean
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent sessions interrupt <agent-id> <session-id> — Interrupt the current turn
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent sessions list <agent-id> — List interactive agent sessions
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --scope string        scope

zwrm agent sessions mode <agent-id> <session-id> — Change the permission mode
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --mode string         mode
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent sessions model <agent-id> <session-id> — Change the model or effort
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --effort string       effort
      --json                Print compact JSON for scripts
      --model string        model
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent sessions permission <agent-id> <session-id> <request-id> — Answer a permission request
      --always              always
      --behavior string     allow or deny
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --message string      message
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent sessions send <agent-id> <session-id> — Send a message using your local time zone, optionally with attachments in --data
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --deep-research       deep research
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --text string         text
      --time-zone string    time zone

zwrm agent sessions shell <agent-id> <session-id> — Run a command in the session workspace
      --command string      command
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent sessions show <agent-id> <session-id> — Inspect a session
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent sessions todos <agent-id> <session-id> — Show session tasks
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent share <agent> — Share an agent with the organization, or with chosen members or groups
      --group stringArray   Share with whoever is in this group (name or id; repeatable), instead of the whole organization
      --with strings        Share with only these members (email or user id), instead of the whole organization
      --yes                 Share it even though some of its connectors act as one account for everyone who has it

zwrm agent skills — Manage an agent's enabled skills
      --mine   Switch the skill only for your own private chats with the agent, and chats you share with --skills

zwrm agent skills disable <agent> <skill> — Toggle a skill for an agent (live-syncs running workspaces)

zwrm agent skills enable <agent> <skill> — Toggle a skill for an agent (live-syncs running workspaces)

zwrm agent skills list <agent> — List the agent's skill states

zwrm agent ssh <agent-ref> — Open a raw shell in an agent's workspace VM

zwrm agent templates — Browse the agent template gallery
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent tools — Choose an agent's tools per integration, and which ask first

zwrm agent tools list <agent> — Show an agent's tools per integration

zwrm agent tools remove <agent> <integration> — Take an integration's tools away from an agent

zwrm agent tools set <agent> <integration> — Set what an agent may use of an integration
      --all                 Every tool the integration has
      --ask-first strings   Tools that wait for a person's approval, comma-separated
      --tools strings       Tool names, comma-separated
      --used-alone          Use this key for autonomous work too

zwrm agent unshare <agent> — Take a shared agent back private

zwrm agent update <instance-or-id> — Update an agent's name, avatar, runtime and defaults (size, model, effort, instructions, budget, TTL, snapshot window, scopes)
      --allowed-scopes strings   Boot-token capabilities (comma-separated resource:action, e.g. apps:read,deploy,secrets:read,secrets:write,postgres:read,postgres:write,postgres:connect,volumes:read,volumes:write,routes:write,logs:read,skills:read,skills:write,memories:read,memories:write,schedules:read,schedules:write,agents:read,agents:write,triggers:read,triggers:write,tasks:read,tasks:write,mcp:read,mcp:write,connectors:read,connectors:write,sessions:shell,ssh,scale,destroy,identity,embeddings,knowledge:read,knowledge:write); empty resets to default, which excludes the opt-in sessions:shell, postgres:connect, destroy, embeddings, knowledge:read and knowledge:write
      --avatar string            Bird avatar: zwrm, woodpecker, eagle, owl, toucan, cardinal, hummingbird, duck, parrot, heron; "" lets the client pick
      --cold-after string        How long a paused chat keeps its snapshot for a fast resume, e.g. 12h (1h to 48h); "default" or 0 uses the platform's setting
      --daily-budget float       Daily spend cap in USD (0 = unlimited)
      --description string       What to ask this agent for, read by other agents (up to 400 characters; "" clears it)
      --disable-boot-token       Remove the boot token: revokes a live token now and mints no in-VM zwrm credential at later boots; --disable-boot-token=false restores it
      --effort string            Default reasoning effort: low|medium|high|xhigh|max
      --instructions string      Per-agent system-prompt append
      --max-runs-per-day int     Daily run cap (0 = unlimited)
      --model string             Default model (runtime-specific: opus/sonnet/haiku/fable for claude, auto [the zwrm default] or a catalog alias for zwrm, catalog aliases for codex)
      --name string              Display name people see, up to 40 characters; "" clears it (the handle shows)
      --no-computer              Give its chats no computer (zwrm runtime only): they start at once, but have no shell, terminal or browser, and read files but make none except images. Applies to new chats, runs and routines; --no-computer=false gives it back
      --reviewed                 Mark an agent another agent made as reviewed, so other agents may ask it for tasks
      --role string              Role other agents read before asking this one for a task, e.g. "Finance agent" (up to 60 characters; "" clears it)
      --runtime string           Switch the agent's runtime: zwrm, claude, or codex. Ends every chat session and terminal on it, stops its VMs and cancels its runs in progress
      --size string              VM size preset (e.g. performance-2x)
      --workspace-ttl duration   Keyed-workspace TTL, e.g. 168h (default 7 days; 0 = never expire)
      --yes                      With --runtime, switch without asking

zwrm agent vaults — Manage vaults

zwrm agent vaults create <agent-id> — Give an agent a vault of a connected password manager, with every login in it
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --source-id string    From passwords sources list
      --vault string        From passwords sources vaults

zwrm agent vaults delete <agent-id> <vault-id> — Take a vault from an agent
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm agent vaults list <agent-id> — List the password manager vaults an agent signs in to websites with, and the logins in them. Never their passwords
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent visitor-tools <agent-id> — List tools available for visitors
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent visitors <agent> — Show or set whether people outside your organization can talk to an agent
      --close                Close it: conversations going on end
      --daily-budget float   What the agent may spend a day in USD, for visitors and your own chats together
      --keep duration        How long after it was last used a visitor's conversation is deleted, in whole hours, e.g. 48h (default 7 days, at most 90)
      --open                 Open the agent to visitors
      --tools strings        The only tools the agent has (comma-separated; replaces the list)

zwrm agent voice — Inspect voice settings and try a voice sample

zwrm agent voice preview <agent-id> — Generate a billed voice sample as base64 WAV
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --locale string       locale
      --param stringArray   API query parameter key=value (repeatable)
      --voice-id string     voice id

zwrm agent voice set <agent-id> — Replace the agent's voice settings
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --enabled             enabled
      --json                Print compact JSON for scripts
      --locale string       locale
      --param stringArray   API query parameter key=value (repeatable)
      --voice-id string     voice id

zwrm agent voice show <agent-id> — Show voice settings and the available catalogue
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent workspaces — Inspect, warm and manage an agent's workspaces

zwrm agent workspaces delete <agent-id> <workspace-id> — Delete a workspace
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm agent workspaces list <agent-id> — List an agent's workspaces
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --scope string        mine or org

zwrm agent workspaces show <agent-id> <workspace-ref> — Inspect a workspace by ID or key
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm agent workspaces update <agent-id> <workspace-ref> — Update sharing or metadata for a workspace
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --groups strings      groups (comma-separated)
      --json                Print compact JSON for scripts
      --members strings     members (comma-separated)
      --owner-knowledge     owner knowledge
      --owner-memories      owner memories
      --owner-skills        owner skills
      --param stringArray   API query parameter key=value (repeatable)
      --use-my-sign-ins     use my sign ins
      --visibility string   visibility

zwrm agent workspaces warm <agent-id> — Warm a workspace before a session
      --data string          JSON object, @file or - for stdin. Use stdin or a file for secrets
      --hold-seconds int     hold seconds
      --json                 Print compact JSON for scripts
      --param stringArray    API query parameter key=value (repeatable)
      --session-key string   session key
      --visibility string    visibility

zwrm schedules — Manage scheduled agent runs (cron → agent runs)

zwrm schedules activity — Show automation activity in a time range
      --bucket string       bucket
      --from string         RFC3339 start
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --to string           RFC3339 end
      --tz string           tz

zwrm schedules create <name> — Create a scheduled run
      --agent string           Agent to run (id or name) — required
      --cron string            Standard 5-field cron in UTC (e.g. '0 9 * * 1-5'), with CRON_TZ=<zone> in front for a time zone, or @hourly/@daily/@weekly/@monthly — required
      --metadata stringArray   Tag the schedule with key=value (repeatable), e.g. --metadata creator=alice
      --paused                 Create the schedule disabled
      --prompt string          The prompt for each run — required
      --session-key string     Workspace continuity key (blank = fresh workspace per run)
      --share                  Share it with the organization at once (it is private to you otherwise, unless --session-key names a shared chat)

zwrm schedules delete <schedule-id> — Delete a schedule (and its firing log)

zwrm schedules firings <schedule-id> — Show a schedule's firing log (every due firing, any outcome)
      --limit int   Max firings to show (default 50)

zwrm schedules get <schedule-id> — Show a schedule, its prompt included
      --json   Output raw JSON

zwrm schedules list — List scheduled runs
      --agent string           Only schedules for this agent (id or name)
      --metadata stringArray   Only schedules tagged with this key=value (repeatable, ANDed)

zwrm schedules pause <schedule-id> — Pause or resume a schedule (resume never catch-up-fires)

zwrm schedules resume <schedule-id> — Pause or resume a schedule (resume never catch-up-fires)

zwrm schedules share <schedule-id> — Share a schedule of yours with the organization

zwrm schedules unshare <schedule-id> — Make a schedule private to you again

zwrm schedules update <schedule-id> — Change a schedule in place (keeps its id, session key, tags and firing log)
      --clear-metadata         Remove all tags
      --cron string            New 5-field cron in UTC (e.g. '0 9 * * 1-5') or @hourly/@daily/@weekly/@monthly
      --metadata stringArray   Replace all tags with these key=value pairs (repeatable)
      --name string            New name
      --prompt string          New prompt for each run
      --session-key string     New workspace continuity key ("" = fresh workspace per run)
      --visibility string      Who sees it: "private" (you and the org's admins) or "org"; needed when a new --session-key changes it

zwrm triggers — Manage inbound triggers (external events → agent runs)

zwrm triggers create <name> — Create an inbound trigger
      --default-agent string      Catch-all agent (id or name) when no route matches
      --front-answers string      Who a Front trigger answers: members (default; only members who connected their own Front account) or everyone (anyone else as the AI agent)
      --front-connection string   A Front AI agent's trigger (implies --provider front): the org's Front connection, whose members' sign-ins it uses; --default-agent answers as its own Front AI agent there, whose credentials may follow the trigger
      --instruction string        The agent's task for each delivery
      --match string              Match-condition gate as JSON: [{path,op,value?}]
      --message-template string   Render {dot.path} tokens over the body (blank = raw body)
      --no-secret                 Create a slug-gated trigger with no secret
      --provider string           Event source: webhook (default) or front
      --rate-per-day int          Daily delivery cap (0 = unlimited)
      --routes string             Routing rules as JSON: [{agent_id,when?}]
      --secret string             Import a provider-minted signing secret (Linear, Shopify, Sentry, Front) instead of generating one
      --session-key-path string   Dot-path whose value keys session continuity (blank = one-shot)
      --share                     Share it with the organization at once (it is private to you otherwise: its deliveries and runs are yours)

zwrm triggers delete <trigger-id> — Delete a trigger (and its delivery log)

zwrm triggers deliveries <trigger-id> — Show a trigger's delivery log
      --limit int   Max deliveries to show (default 50)

zwrm triggers get <trigger-id> — Show a trigger, its instruction and routing included
      --json   Output raw JSON

zwrm triggers list — List inbound triggers

zwrm triggers pause <trigger-id> — Pause or resume a trigger

zwrm triggers resume <trigger-id> — Pause or resume a trigger

zwrm triggers share <trigger-id> — Share a trigger of yours with the organization

zwrm triggers unshare <trigger-id> — Make a trigger private to you again

zwrm triggers update <trigger-id> — Change a trigger in place (keeps its hook URL, secret and delivery log)
      --clear-default-agent       Remove the catch-all agent
      --default-agent string      New catch-all agent (id or name) when no route matches
      --front-answers string      Who a Front trigger answers: members or everyone
      --instruction string        New task for the agent on each delivery
      --match string              Replace the match-condition gate, as JSON: [{path,op,value?}] ("" = remove it)
      --message-template string   Render {dot.path} tokens over the body ("" = raw body)
      --name string               New name
      --rate-per-day int          Daily delivery cap (0 = unlimited)
      --routes string             Replace the routing rules, as JSON: [{agent_id,when?}] ("" = remove them)
      --session-key-path string   Dot-path whose value keys session continuity ("" = one-shot)

zwrm skills — Manage the skill library (validated bundles agents can enable)

zwrm skills create <slug> — Create a skill, yours and private unless --share (upload a bundle to activate it)
      --description string   When-to-use description shown to agents and humans
      --name string          Display name (default: the slug)
      --share                Share it with the organization right away

zwrm skills delete <skill> — Delete a skill (removes it from agents and live workspaces)

zwrm skills list — List the skill library

zwrm skills share <skill> — Share a skill with the organization, or with chosen members or groups
      --group stringArray   Share with whoever is in this group (name or id; repeatable), instead of the whole organization
      --with strings        Share with only these members (email or user id), instead of the whole organization

zwrm skills unshare <skill> — Take a shared skill back: only you can use it again

zwrm skills upload <skill> <bundle.zip> — Upload a bundle as the skill's next version

zwrm templates — Manage agent templates

zwrm templates create <name> — Create a new agent template
      --context string       Docker build context directory (default: current directory)
      --description string   Human-readable description of the template
      --dockerfile string    Path to the Dockerfile for the template

zwrm templates delete <name> — Delete a template
  -f, --force   Skip confirmation prompt

zwrm templates list — List available agent templates

zwrm templates rebuild <name> — Build a template's image again

zwrm templates show <id> — Read a template
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
```

## Tips

- **Workspace vs run**: `destroy` keeps the volume (reattach later); `delete` is permanent.
- **Session keys** are the continuity primitive — same `--session` (or schedule `--session-key`, or trigger `--session-key-path` value) = same workspace.
- **Budgets are guardrails** for schedules and triggers — set them before wiring an agent to external events.
- MCP connectors for agents (`zwrm agent connectors`) are covered in [zwrm-mcp](../zwrm-mcp/SKILL.md).

## See also

- [zwrm-mcp](../zwrm-mcp/SKILL.md) — give agents external tools
- [zwrm-secrets](../zwrm-secrets/SKILL.md) — agent secret namespace
