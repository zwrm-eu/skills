---
name: zwrm-deploy
description: |
  Deploy applications to ZWRM microVMs. Use this skill when the user wants to deploy an app, initialize a project config, build and ship code, scale machines up or down, expose an app on a hostname, move an app between orgs, share an app with the organization or make it private, or tear down an application. Triggers on "deploy", "ship", "launch", "push to production", "scale up", "scale down", "destroy the app", "tear down", "custom domain", "initialize project", or "create zwrm.toml".
allowed-tools:
  - Bash(zwrm *)
---

# zwrm deploy

Build a Docker image and run it as Firecracker microVMs. Deployments are asynchronous — the CLI polls status while background workers build the image, convert it to ext4, and launch VMs behind the platform's reverse proxy.

## Quick start

```bash
# In the project directory (next to the Dockerfile)
zwrm init --name my-app     # writes zwrm.toml (in a git repo, also a GitHub Actions deploy workflow unless --no-workflow)
zwrm deploy                 # build + launch; streams progress, prints the app URL
zwrm status                 # confirm machines are running
```

Useful variants:

```bash
zwrm deploy --force-build            # bypass the build cache
zwrm deploy --context ./services/api # build from another directory
zwrm scale 3                         # scale an already-deployed app
zwrm destroy --machine <id>          # remove one machine
zwrm destroy --all                   # remove app + all machines (add -f to skip confirm)
```

## Configuration (zwrm.toml)

```toml
[app]
  name = "my-api"

[build]
  dockerfile = "Dockerfile"      # or: image = "ghcr.io/acme/api:latest"

[vm]
  size = "shared-cpu-1x"         # shared-cpu-1x/2x/4x, performance-1x/2x/4x/8x

[[services]]
  internal_port = 8080           # port your app listens on; the proxy routes to it

[env]
  NODE_ENV = "production"        # non-secret env; secrets go through `zwrm secrets`

[[volumes]]
  name = "data"
  size_mb = 10240
  mount_point = "/data"

[autostop]
  auto_stop = true               # scale-to-zero when idle
  idle_timeout = "5m"
  min_machines_running = 0       # 0 allows full scale-to-zero; auto-starts on request
```

## Routes (hostnames)

Apps get a default hostname via the platform proxy. Extra hostnames:

```bash
zwrm routes create --hostname api.example.com --port 8080
zwrm routes list
```

## Who can open the app

A new app asks everyone who opens it to sign in to zwrm: only its owner while it's private, the organization's members once it's shared. The app gets who is visiting in headers only zwrm can set, so it needs no login of its own:

| Header | |
|---|---|
| `X-Zwrm-User-Id`, `X-Zwrm-User-Email`, `X-Zwrm-User-Name` | the member (or a guest's address) |
| `X-Zwrm-Role` | `owner`, `admin`, `operator` or `member` |
| `X-Zwrm-Visitor` | `member`, `guest`, `key`, `agent`, `connector` or `public` |

```bash
zwrm apps access                              # who can open it
zwrm apps access --public-path /webhooks/*    # a path outside services call
zwrm apps access --public                     # anyone with the link
curl -H "X-Zwrm-Pass: $(zwrm apps pass my-app)" https://my-app.zwrm.io/api   # call it yourself, 15 minutes
zwrm apps keys create --name ci               # a machine's key (people only)
```

Plan for who calls it before you deploy: a webhook receiver needs a public path, a public website or an MCP server that outside clients (Claude.ai, ChatGPT) call directly needs to be public or to accept an access key, and a frontend in one app can't call another app's API with the visitor's sign-in. Deleting an app and deploying it again makes a new app, which asks visitors to sign in.

Opening an app to everyone takes a person an admin allows to (admins, unless they changed it). From an agent it waits until such a person approves it in the dashboard. Guests (by email, or with a shared password) are set in the dashboard. A connector the organization built as an app keeps working: the platform lets its own calls through.

## Command reference

```text
zwrm init — Initialize a new zwrm.toml configuration
      --dockerfile string   Dockerfile path (default: Dockerfile)
      --name string         Application name
      --no-prompt           Don't prompt for input, use defaults
      --no-workflow         Don't create a GitHub Actions deploy workflow in a git repository

zwrm deploy — Deploy an application
      --app string       Application name (default: from zwrm.toml)
      --context string   Build context directory (default: current directory)
      --force-build      Force rebuild, bypass cache
      --share            Share the app with the organization when deploy creates it (it is private to you otherwise)

zwrm scale <count> — Scale application to desired number of machines
      --app string      Application name
      --app-id string   Application ID

zwrm destroy — Destroy machines or entire application
      --all              Also destroy the app itself
      --app string       Application name
      --app-id string    Application ID
  -f, --force            Skip confirmation prompt
      --machine string   Destroy specific machine by ID

zwrm transfer — Move an app to another organization
      --app string      App name (defaults to zwrm.toml in the current directory)
      --app-id string   App ID (alternative to --app)
      --to-org string   Destination organization slug or ID

zwrm share — Share an app with the organization
      --app string      Application name (default: from zwrm.toml)
      --app-id string   Application ID

zwrm unshare — Take a shared app back private
      --app string      Application name (default: from zwrm.toml)
      --app-id string   Application ID

zwrm routes — Manage application routes

zwrm routes create — Create a route for an application
      --app string        Application name (default: from zwrm.toml)
      --hostname string   Hostname for the route (required)
      --port int          Target port (default: from app config or 8080)

zwrm routes delete <route-id> — Delete a route
      --app string   Application name (default: from zwrm.toml)
  -f, --force        Skip confirmation

zwrm routes list — List routes for an application
      --app string   Application name (default: from zwrm.toml)

zwrm routes show <route-id> — Show a route
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm apps — List, launch and inspect apps and manage access

zwrm apps access [app] — Show or change who can open an app
      --members               ask everyone to sign in (the default for new apps)
      --no-public-paths       remove every public path
      --only-owner            keep your private app to yourself: remove every member it's opened to
      --open-to strings       members of your workspace (email or user id) who may also open your private app (replaces the list)
      --public                let anyone with the link open it
      --public-path strings   a path anyone may reach on a signed-in app, e.g. /webhooks/* (replaces the list)

zwrm apps decide <app-id> — Respond to a pending access request
      --data string           JSON object, @file or - for stdin. Use stdin or a file for secrets
      --decision string       approve or decline
      --json                  Print compact JSON for scripts
      --param stringArray     API query parameter key=value (repeatable)
      --requested-at string   Timestamp from apps access
      --yes                   Confirm this change

zwrm apps deploy-secrets <app-id> — Roll out staged application secrets
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm apps guests <app-id> — Replace the guest email list
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --emails strings      emails (comma-separated)
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm apps health <app-id> — Inspect application health
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm apps keys — Machines' keys to an app

zwrm apps keys create [app] — Make a key; it's shown once
      --days int      how many days it lasts (default 365, or less if your workspace limits keys)
      --name string   what the key is for (required)

zwrm apps keys list [app] — List an app's keys

zwrm apps keys revoke <app> <key-id> — Revoke a key

zwrm apps launch [app] — Open an app route in your browser or print its URL
      --hostname string   Choose a route when the app has several
      --json              Print the URL as JSON without opening a browser
      --print             Print the URL without opening a browser

zwrm apps list — List accessible applications
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm apps metrics <app-id> — Show machine metrics for an application
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)

zwrm apps pass [app] — Print a 15-minute pass to call an app that asks visitors to sign in

zwrm apps password — Manage password

zwrm apps password clear <app-id> — Remove the guest password
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change

zwrm apps password set <app-id> — Set a guest password from a JSON object with password on stdin or in a file
      --data string         JSON object, @file or - for stdin. Use stdin or a file for secrets
      --json                Print compact JSON for scripts
      --param stringArray   API query parameter key=value (repeatable)
      --yes                 Confirm this change
```

## Tips

- **Deployments are async.** If you disconnect mid-deploy, `zwrm status` shows where it landed.
- **Build caching is content-addressed** — unchanged Dockerfile + context = no rebuild. `--force-build` bypasses it.
- **Scale-to-zero**: with `[autostop]` configured, idle machines stop and the proxy wakes them on the next request.
- **CI deploys**: `zwrm init` scaffolds a GitHub Actions workflow using the `zwrm-eu/deploy-action` action; give it a scoped token (`zwrm auth tokens create --scopes apps:read,deploy`).
- `zwrm transfer --to-org <org>` moves an app (machines, volumes, secrets) to another organization.
- **A new app is private to whoever creates it** until they share it with the organization. One an agent creates is the member's it works for (in their private chat, or their own run), and shared when it works for no one in particular (a shared chat, or a run nobody owns). Sharing is for people, from the dashboard or with `zwrm share` (`zwrm unshare` takes it back) on their own login. From an agent's login, don't pass `--share`: it is refused for an agent working for a member and fails the whole deploy. Ask the user to share it.
- **"An app named X exists, but this login can't see it"**: the name is taken by another member's private app, an app in another organization, or (from a shared chat) the user's own private app. Ask its owner to share it, or the user to continue in their private chat; never deploy under another name without asking.

## See also

- [zwrm-status](../zwrm-status/SKILL.md) — check deployment and machine status
- [zwrm-secrets](../zwrm-secrets/SKILL.md) — set secrets before deploying
- [zwrm-logs](../zwrm-logs/SKILL.md) — view VM output after deployment
- [zwrm-volumes](../zwrm-volumes/SKILL.md) — persistent storage for apps
