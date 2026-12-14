# TBO Support plugin (`tbo.support`)

**Status:** proposal, with the read-only first version built alongside it. It follows the TBO Copilot architecture ([architecture.md](architecture.md), §6, §7.1 and §12).

**What it does:** lets the TBO Copilot agent read TBO Support tickets: the conversation, AI triage, fix brief, session replay, possible duplicates, the suggested reply, the estimate, and the knowledge base. A developer can ask: *"Summarise ticket 1234, show its fix brief and find similar tickets."*

**Since 0.3.0 (Phase 18):** the same tool also reads **TBO's Press** through TBO Support (a site's plan, health,
apps, last backup and update; jobs; failed jobs), takes a Press backup, and asks for a Press action that an approver
decides in Teams (§5a). A second tool, **`tbo_aws`**, checks and changes TBO's AWS with the person's own AWS login:
[aws.md](aws.md). Neither can change a ticket.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Where it fits](#2-where-it-fits)
3. [The picture](#3-the-picture)
4. [Components](#4-components)
5. [The tool and its actions (v1)](#5-the-tool-and-its-actions-v1)
6. [Later: write actions](#6-later-write-actions)
7. [Sign-in and secrets](#7-sign-in-and-secrets)
8. [Permissions in the app](#8-permissions-in-the-app)
9. [Handling ticket data safely](#9-handling-ticket-data-safely)
10. [Errors](#10-errors)
11. [Repository layout and build](#11-repository-layout-and-build)
12. [Testing](#12-testing)
13. [Using it on the server later](#13-using-it-on-the-server-later)
14. [What it needs from helpdesk](#14-what-it-needs-from-helpdesk)
15. [Build plan](#15-build-plan)
16. [Risks](#16-risks)
17. [Open questions](#17-open-questions)

---

## 1. Purpose and scope

| | v1 (this build) | Later |
|---|---|---|
| Reads | Tickets, conversation, internal notes, triage, fix brief, session replay timeline, duplicates, suggested reply, estimate, knowledge base | Customer, contract and SLA detail; tasks linked to a ticket |
| Writes | **None** | Internal notes, stage updates, draft replies, tasks (§6) |
| Where | TBO Copilot desktop app | Also the headless backend agent, through an MCP server (§13) |
| Who | The signed-in person, with their own TBO Support permissions | The same; the server uses a narrow service identity |

## 2. Where it fits

- **Architecture §7.1** defines the TBO Support plugin's Read / Change / Approval rules. v1 implements the Read column only.
- **Architecture §6** says each TBO capability is an MCP server. This plugin keeps that promise in two steps:
  - **Desktop now:** the plugin registers an **agent tool** (`contributes.agentTools`) that runs in the plugin's own Node process inside the app.
  - **Server later:** the **same tool code** is wrapped as an MCP server for the headless agent (§13).

  **Why not an MCP server on the desktop now:** a plugin's stdio MCP server must be a command on `PATH` or a native executable inside the plugin (`docs/plugin-development.md` §6.9), so every laptop would need Node installed or a separate binary per platform. An agent tool needs neither. It also gets the host's permission policy, audit log and 110-second timeout for free (§6.1 there).
- **Architecture §12, "core changes ideally nothing":** no PI-Desktop or helpdesk code changes. The plugin uses only the public plugin API and helpdesk's existing APIs.

## 3. The picture

```
TBO Copilot desktop app
 ├─ Agent (pi engine) ── calls the tool "tbo_support" (action = get_ticket, …)
 │                         │  host: permission policy · audit · 110 s timeout
 │                         ▼
 └─ Plugin process: tbo.support
      main.js ─► lib/actions.js ─► lib/helpdesk.js ─► pi.net.fetch ──HTTPS──► TBO Support
                     │                 (read-only allow-list)    Bearer token       (helpdesk APIs,
                     │                                           (or an API key)     the person's role)
                     └─► lib/shape.js: HTML to text, size caps, marks customer text as untrusted
      lib/desktop.js ─► TBO Support's desktop sign-in (tbo_desktop.api): code, Allow, tokens, renewal
      lib/credentials.js ─► macOS Keychain / Windows DPAPI   (the sign-in session, or an API key)
      pi.providers ─► the "TBO AI" provider row: address and key from the sign-in
      renderer/index.html: sign-in panel

Later (§13):
 headless pi-host ──MCP──► server/mcp.js ─► the same lib/actions.js ─► TBO Support
```

## 4. Components

| File | Job |
|---|---|
| `manifest.json` | Declares the tool, three commands, the sign-in panel, the site setting, the **TBO AI** provider (no address: the sign-in sets it), permissions and the one allowed host |
| `main.js` | Registers the tool and commands; answers the sign-in panel; builds a helpdesk client for each call |
| `lib/actions.js` | The actions: input checks, which helpdesk API each calls, and the shape of each result. Transport-neutral: no `pi.*` inside |
| `lib/helpdesk.js` | A small HTTP client for Frappe: URL building, the auth header (the sign-in's bearer token, or `token key:secret`), a **read-only allow-list** of API paths, and error mapping |
| `lib/desktop.js` | The Microsoft sign-in through TBO Support: start (a code and the Allow page), wait for Allow, renew, sign out |
| `lib/shape.js` | HTML to plain text, size caps, and the untrusted-content wrapper |
| `lib/credentials.js` | Saves, loads and removes the sign-in session (or an API key) in the operating system's credential store |
| `renderer/index.html` | The sign-in panel: **Sign in with Microsoft**, the code while it waits, who is signed in and whether TBO AI is ready; **Report a problem with TBO Copilot** while signed in; an API key form for a local test site |

The plugin has **no npm dependencies**: plain CommonJS and Node built-ins only. So there is nothing to bundle, and the `pi-plugin pack` output is the source as written.

## 5. The tool and its actions (v1)

The plugin registers **`tbo_support`, one tool with an `action` field, for every read**. The host shows it to the model under a plugin-namespaced name. Since Phase 21 the actions that change something (a Press backup or request, starting a task's timer) are in a second tool, **`tbo_support_change`** (§5a), and the AWS tool is a third (`tbo_aws`, [aws.md](aws.md)).

**Why one tool with actions:**
1. **Plan mode.** Plugin tools are hidden in Plan and Goal mode unless the tool lists `planSafeActions`, which needs an `action` enum (ADR 0211). Investigations run in Plan mode, so every read-only action is listed as plan-safe.
2. **Fewer tools for small models.** One tool with clear actions is easier for a flash model to pick than ten separate tools.

| Action | Returns | Helpdesk API | Inputs | Limits |
|---|---|---|---|---|
| `who_am_i` | The signed-in user and site | `frappe.auth.get_logged_user` | none | — |
| `list_tickets` | Recent tickets: number, subject, status, priority, customer, type, team, assignees, dates | `POST frappe.client.get_list` for HD Ticket (the filters stay out of the URL) | `status`, `customer`, `assigned_to_me`, `limit` | `limit` 1–50, default 20, newest first |
| `search_tickets` | Tickets matching words | `helpdesk.api.search.search` | `query`, `limit` | query 2–200 characters |
| `get_ticket` | Ticket fields, description, conversation, internal notes | `helpdesk.helpdesk.doctype.hd_ticket.api.get_one` | `ticket` | last 15 messages and 15 notes; 2,500 / 1,500 characters each |
| `get_triage` | AI triage: category, priority, complexity, summary, recommended track | `helpdesk.api.support_hub.get_triage` | `ticket` | — |
| `get_fix_brief` | The fix brief in Markdown | `helpdesk.api.fix_brief.get_fix_brief` | `ticket` | 30,000 characters |
| `get_session_replay` | Replay summary, diagnostics, timeline | `helpdesk.api.session_replay.get_session_replay` | `ticket` | timeline 12,000 characters; the replay file link is left out |
| `get_possible_duplicates` | Open tickets that look like the same request | `helpdesk.api.duplicates.get_possible_duplicates` | `ticket` | 10 items |
| `get_suggested_reply` | The AI suggested reply waiting on the ticket | `helpdesk.api.ai_suggestion.get_suggestion` | `ticket` | read only; never regenerates |
| `get_estimate` | Customization estimate: hours, status, dates | `helpdesk.api.customization.get_estimate` | `ticket` | — |
| `search_knowledge_base` | Articles matching words | `helpdesk.api.article.search` | `query` | query 2–200 characters |
| `get_article` | One article as plain text | `helpdesk.api.knowledge_base.get_article` | `article` | 20,000 characters |

### 5a. Press actions (0.3.0)

TBO Support holds the Press key and the rules (its `press_tools.ACTIONS` table); the plugin only asks.

The reads are actions of `tbo_support`. The backup, the requests and `start_task` (§5b) are the actions of **`tbo_support_change`**, which is declared `risk: "high"`, so the app asks the person before every call. It has no plan-safe actions, so Plan and Goal modes never offer it. Each tool refuses the other's actions and names the right tool (Phase 21; finding F3 of the security review, `docs/tbo/security.md`).

| Action | Returns or does | Helpdesk API | Inputs | Plan-safe |
|---|---|---|---|---|
| `press_sites` | Hosted sites: name, status, bench group, server, plan | `helpdesk.api.copilot_press.sites` | `query` | yes |
| `press_status` | A site's plan and usage, health (a ping from TBO Support), apps and versions, last backup, last update | `helpdesk.api.copilot_press.site_status` | `site` | yes |
| `press_jobs` | Recent jobs of a site or bench, one job's steps (as untrusted text), or failed jobs | `…copilot_press.jobs`, `job`, `failed_jobs` | `site`, `bench`, `job`, `failed`, `hours`, `limit` | yes |
| `press_backup` (`tbo_support_change`) | A backup now, once the person allows the call; logged. First reads the site's jobs: a backup already running is never started again, and when the jobs cannot be read nothing is started (**not confirmed**). TBO Support answers once Press took the backup (an older hub watches the job for up to 3 minutes); the plugin waits 20 seconds at most, then answers **started** with the job (or **not confirmed**, with how to check), and `press_jobs` gives its status | `…copilot_press.jobs`, then `POST helpdesk.api.copilot_press.backup` | `site` | no |
| `press_new_site_options` | Before a new site (0.8.0, Phase 45): Press's domain and the bench groups; with `bench_group`, also that group's apps (frappe always goes in) and its plans with their prices | `helpdesk.api.copilot_press.new_site_options` | `bench_group` | yes |
| `press_check_site_name` | Whether a new site may have a name: Press's rules (5 to 32 lowercase letters, digits, hyphens) and not taken; the problem in words | `helpdesk.api.copilot_press.check_site_name` | `site_name` | yes |
| `press_action` (`tbo_support_change`) | Asks for `restart_bench`, `update_site`, `migrate_site`, `change_plan` (with `plan`), `deploy` or `new_site`: an approver gets a card in Teams; TBO Support runs it after Approve and tells the person. A **new site** (0.8.0, Phase 45) sends its name as `target` (the part before Press's domain), `bench_group`, `apps`, `plan` and the reason in `notes`; the agent reads the two actions above first, asks the person for whatever they did not say, and shows a summary before asking. TBO Support checks each with Press again before a Senior is asked, sends Press only those, and tells the person when the site is ready. `restore` (which backup files) is left out until the plugin can send what it needs (Phase 23) | `POST helpdesk.api.copilot_press.request_action` | `press_action`, `target`, `plan`; new site: `bench_group`, `apps`, `notes` | no |

Deletes (archive a site, drop a bench, archive a server, and the like) are not offered and TBO Support refuses them.

### 5b. Task actions (0.4.0)

For work on a TBO Support task in the desktop app with the `tbo.frappe-dev` plugin (Phase 20,
[frappe-dev.md](frappe-dev.md)). They use the hub's task API for agents, the one the mobile app uses.

| Action | Returns or does | Helpdesk API | Inputs | Plan-safe |
|---|---|---|---|---|
| `my_tasks` | The signed-in person's open tasks, overdue first: number, subject (untrusted), status, group, project, customer, deadline, priority, timer | `helpdesk.api.mobile.get_tasks` | `group`, `limit` | yes |
| `get_task` | One task with its description and last ten activity items (untrusted), its pull requests, and `branch_subject`: the subject with only letters, digits, spaces and `._-`, for `tbo_dev` `start_work` | `helpdesk.api.mobile.get_task` | `task` | yes |
| `start_task` (`tbo_support_change`) | Starts the person's own timer on the task (Open becomes Working), once they allow the call: a write on their own work is theirs to allow. Only the task is sent, whatever else the call carries; the answer's `timer_running` and note say whether the timer really runs (outside the person's work hours TBO Support keeps it paused; Phase 27) | `POST helpdesk.api.mobile.start_task` | `task` | no |
| `pause_task`, `hold_task`, `resume_task` (`tbo_support_change`) | Pauses the timer; puts the task On Hold with one of TBO Support's reasons; takes it off hold (Phase 22) | `POST helpdesk.api.mobile.pause_task`, `hold_task`, `resume_task` | `task`; `reason`, `notes` | no |
| `completion_days` | Before completing: the days the task's timer ran, the hours still free on each day, the earliest day hours may be typed in, and the rule below (Phase 23) | `helpdesk.tasky.api.get_completion_days` (what TBO Support's Complete dialog reads) | `task` | yes |
| `complete_task` (`tbo_support_change`) | Completes the person's own task with what was done and their hours: `hours_worked` puts them all on today; `days` (`[{date, hours}]`, each date once, at most 24 h) puts each day's hours on its own date, through the call TBO Support's Complete dialog makes (Phase 23) | `POST helpdesk.api.mobile.complete_task` (hours) or `POST helpdesk.tasky.api.complete_task` (days) | `task`, `notes`, `hours_worked` or `days` | no |

**The hours rule** (TBO Support's, for both ways): a day takes at most what is left of the person's working day (hours
already on their timesheet count), and only a working day; hours are typed in for today and the last few working days
(HD Work Settings, 7 by default), an older day only up to what the task's timer recorded on it; never a day in the
future or before the task was made. The tool text says so, so Copilot asks for each day's hours and never guesses.

### 5c. Report a problem (0.4.0)

For the pilot (Phase 21): a report for the TBO Copilot team becomes a task in their project, with the person's last
Copilot actions by number only (TBO Support adds them). The user guide is `docs/tbo/report-a-problem.md`.

- **The command** **TBO Support: Report a problem** opens the panel on its report form. The person writes what went
  wrong and presses **Send report**: that is their yes, so it goes straight to TBO Support. The panel then shows the
  task's number and **Open the task**, which opens the task's page only when it is on the signed-in site (the plugin
  keeps the link; the panel never sends one).
- **The action** `report_problem` (`tbo_support_change`, so the app asks the person first) does the same when the
  person asks Copilot to report a problem in a chat.

| Action | Does | Helpdesk API | Inputs | Plan-safe |
|---|---|---|---|---|
| `report_problem` (`tbo_support_change`) | Files the person's words as a task for the TBO Copilot team; answers with its number, and its link only when the person can read the task (`get_task` as them; Phase 23) | `POST helpdesk.api.copilot_feedback.report_problem` (`where`: Desktop), then `helpdesk.api.mobile.get_task` | `text`, up to 4,000 characters | no |

**Input rules:**
- `ticket` accepts `1`, `#1`, `0001` or `HD-0001`. HD Ticket names are zero-padded to four digits (autoname `.####`: `0001`, `0042`, `12345`), so the number is padded the same way. If that name is not found, the plain number is tried once, for a site that names tickets without padding.
- Text inputs are trimmed and length-checked.
- Unknown inputs are refused by the schema (`additionalProperties: false`).

## 6. Later: write actions

Writes go in a **second tool, `tbo_support_write`**, so they are never plan-safe. They are `risk: "medium"`, so the host asks the person in Ask mode. Each one follows architecture §7.1:

| Action | Approval (architecture §7.1) |
|---|---|
| `add_internal_note` | None: internal only. Credited to the signed-in person |
| `set_stage` (templated customer updates such as "Working on it") | None: fixed, pre-written text |
| `draft_reply` | Draft only. Sending free text to a customer is part of the one change approval |
| `create_task`, `link_task` | None |

Each write action needs its own allow-list entry in `lib/helpdesk.js` (§9), its own tests, and a review against the helpdesk API it uses.

## 7. Sign-in and secrets

**People sign in with their Microsoft work account (TBO Copilot Phase 17).** Nobody types a key: TBO Support's
desktop sign-in gives this computer what it needs, and every call still runs as that person, seeing only what
their role allows.

**The flow:**
1. The **TBO Support** button in the app's sidebar footer (testing fixes 9; or **TBO Support: Sign in** in the command
   palette) opens the panel; the person presses **Sign in with Microsoft**. The panel also opens by itself at start
   when nobody is signed in, and when the **TBO Support address** changes to a site this computer is not signed in
   to (a later change overtakes an earlier one, so the panel opens only for the address chosen last). Neither opens
   it for a local test site (loopback, `*.localhost`), which signs in with an API key from the panel's key form. The
   button shows while this plugin is on; it runs the plugin's own `tbo-support.sign-in` command
   (`apps/desktop/src/components/TboSupportButton.tsx`).
2. The plugin asks TBO Support for a code (`tbo_desktop.api.start_sign_in`, sending the computer's name and
   system) and opens the browser at TBO Support's Allow page. It opens only a page on the same site.
3. The person logs in with Microsoft. The page shows the computer's name and the same code as the panel, and they
   press **Allow**. If they may not sign in (not on Allowed People, not an active agent, never logged in with
   Microsoft…), the page says why, and so does the panel at once, under the code, while it keeps waiting: a System
   Manager can still add them, or they log in with Microsoft from the page's button, and then press Allow.
4. The plugin waits (`finish_sign_in`, every few seconds, until the code expires, 10 minutes by default). A check
   that fails for a moment (offline, rate limited, a server error) does not end the wait: the panel says so and
   it goes on, more slowly after a rate limit. It gets, once:
   - a computer token (30 days);
   - a TBO Support token (a Frappe bearer token, 12 hours);
   - the person's TBO AI key and the gateway's address.
5. The plugin puts the AI key and address into its **TBO AI** provider row (`pi.providers.setCredential` and
   `setBaseUrl`). The app holds the key in its own secret store; the plugin cannot read it back and never stores
   it itself.
   - A new address never sees the old key: the plugin clears the row, sets the address, then the key, so a
     failure half way leaves no key rather than a mixed pair.
   - The app accepts the address only on a host in the plugin's `net.domains` (the gateway,
     `copilot-gateway.tbocloud.in`, is listed for that and is never accepted as a TBO Support address).
   - The model picker refreshes as soon as the key is set. The row offers only the four levels, which are gateway
     model names: `tbo-medium`, `tbo-simple`, `tbo-hard` and `tbo-very-hard` (**TBO AI · Medium**, **Simple**,
     **Hard**, **Very hard**). Medium comes first, so it is the model of a new chat unless the person chose another
     default in Settings. Every level takes pictures.

     TBO Support's AI models page chooses each level's model and backup and writes them into the gateway. Because
     every level takes pictures, each level's model and backup must read pictures (the owner, 27 Nov 2026). It also
     adds the level's name to TBO Desktop Settings → Models, which decides which names a person's key may use; a
     change there reaches the keys of everyone signed in at once.
   - Since plugin 0.7.0 (app 0.16.3) the plain **TBO AI** row (`tbo-default`, the gateway's own GPT-5.6 Luna) is no
     longer offered. The gateway and TBO Desktop Settings keep `tbo-default`, so older versions of the app and chats
     started on it keep working. A person who chose **TBO AI** as their default model in Settings picks a level
     there once.
   - The row holds one site's key: changing the site address clears it at once, and the new site's sign-in (if
     any) sets it again. At start the plugin first asks the app to clear the row (a key from an earlier run belongs to no
     known sign-in), then the renewal sets it; if that renewal fails, the next panel read, check or tool call
     tries again. Clearing is best effort: if the app refuses it, the earlier key can stay in the row until the
     next sign-in sets a new one or a later clear succeeds (sign-out, or the next start). Such a key stops working
     at the gateway once TBO Support has ended the sign-in it belongs to.
   - The app checks the address again whenever a chat starts, against the plugin's `net.domains` at that moment.
   - If the app refuses the key, the panel says so and the plugin tries again within about 5 minutes.
6. While signed in, the plugin renews the TBO Support token before it runs out (`refresh`), at start and when a
   call is refused. TBO Support checks the person again each time. If TBO Support cannot be reached for a routine
   renewal, the plugin keeps using the saved token until it actually runs out.

**Overlapping steps.** Every sign-out, API-key sign-in and site change makes a renewal or Microsoft sign-in that is
still running drop its answer (a Microsoft sign-in overtaken while it starts opens no browser), and all writes to the saved sign-in and the TBO AI row happen one at a time. So a renewal
can never put a key back after sign-out, a cancelled sign-in keeps nothing, and the panel never shows a sign-in
whose TBO AI is still being set up. An API-key sign-in is refused while a Microsoft sign-in is kept for that site.
Only a change of the site address counts as a site change: changing another plugin setting (the AWS ones) keeps a
waiting sign-in, a task that is opening and a task link waiting for Open (Phase 23); a change to an AWS setting
restarts only the AWS tool's server.

**When TBO Support ends the sign-in** (the person lost access, the 30 days are over, a System Manager signed the
computer out), renewal answers 401. The plugin then removes the session and clears the TBO AI key, and tells the
person why; the panel keeps that reason until the next sign-in. When TBO Support cannot be reached, the panel says
so, instead of "TBO AI is not set up". An older TBO Support without a call the plugin makes (or a site without
tbo_desktop) reads "does not have this yet" rather than a raw HTTP 417, and an ordinary refusal reads "TBO Support
refused it: …" with its reason.

**Sign out** tells TBO Support (which revokes the token and removes the AI key), asks the app to clear the TBO AI
key on this computer, then removes the saved sign-in. Clearing the key is best effort: if the app refuses it,
sign-out still completes and says so ("this computer could not clear the TBO AI key"); running *TBO Support: Sign
out* again, or restarting the app, tries again. If the Keychain or the data folder refuses the removal twice,
sign-out says so ("this computer could not delete the saved sign-in") instead of reporting success. If TBO Support
cannot be reached, sign-out still completes on this computer and says that the sign-in there (and the TBO AI key on
the gateway) ends only when a System Manager ends it in TBO Desktop Sign-in, or when it runs out. Both warnings can
appear together.

**Check connection** asks TBO Support who is signed in, so it reports a revoked sign-in or an unreachable site
instead of trusting the saved token.

**A local test site** (`localhost`, `127.0.0.1`, `*.localhost`) can still use an API key: the panel offers the
form only there. Frappe lets only a System Manager generate keys (`generate_keys`). On your own site you can
generate Administrator's key yourself.

**Where the secrets live:**

| Platform | Store | How |
|---|---|---|
| macOS | Keychain, service `tbo-copilot.tbo-support`: account `session.<site>` for the sign-in, `<site>` for an API key | `/usr/bin/security -i`, with the command sent on standard input, so the secret never appears in a process list |
| Windows | DPAPI (encrypted for the Windows user): files `<site>.session.dpapi` and `<site>.credentials.dpapi` in the plugin's private data folder | PowerShell `ConvertTo-SecureString` / `ConvertFrom-SecureString`, with the secret sent on standard input |
| Other | Not supported | The app ships for macOS and Windows only |

`<site>` is the host name for an https site on the standard port (for example `teams.teambackoffice.com`), and
`scheme_host_port` for any other address (for example `http_tbo.localhost_8002`), so two local benches on one host
never share a sign-in. An API key saved before this rule for a local bench is not read again: enter it once more.

The session (computer token, TBO Support token, who is signed in) travels as one base64url word, at most 8,192
characters; a longer one is refused when it is saved rather than lost when it is read. The TBO AI key is never part
of it: it lives only in the app's provider row.

**Why not plugin settings:** the app does not allow secrets in plugin settings (D018), and its own secret store is
open to plugins only for the key of a provider row the plugin owns (ADR 0319).

**The one deliberate exception:** `lib/credentials.js` starts `security` or `powershell` itself. That is a raw
Node API rather than the host API, so the code is kept small, fixed (no input reaches the command line) and covered
by tests.

## 8. Permissions in the app

| Permission | Why |
|---|---|
| `agent.tool.register` | The `tbo_support`, `tbo_support_change` and `tbo_aws` tools |
| `net.fetch`, with `net.domains: ["teams.teambackoffice.com", "demo-tbo.tbocloud.in", "copilot-gateway.tbocloud.in", "localhost", "*.localhost", "127.0.0.1"]` | Calls to TBO Support (the real site or the demo hub), or to a local test bench on the same computer. The gateway is listed because the app checks the TBO AI address against `net.domains`; the plugin never sends a TBO Support token there. The host refuses every other host, and re-checks redirects. The copy the installers ship has no local hosts (`scripts/tbo/fetch-plugins.mjs`, security F4): a local bench works only with the plugin loaded as a development plugin |
| `ui.panel` | The sign-in panel, and its Projects and tasks view |
| `shell.openExternal` | Opens TBO Support's Allow page in the browser (only a page on the same site) |
| `provider.register` | The **TBO AI** provider row, and storing its key and address after the sign-in |
| `agent.prompt.inject` | Its skills (the AWS ones and *Work on a TBO Support task*) |
| `desktop.control` (0.5.0, Phase 22) | Making and opening a task's chat and giving it the task, and grouping a project's folders (`session/get`, `session/create`, `session/open`, `agent/prompt`, `project/groups/*`); never a dangerous operation |
| `fs.read` (0.5.0) | The folder picker for a project's folders; the plugin reads no file |

There is no command, MCP or clipboard permission (`shell.openExternal` only opens the Allow page). `tbo_support` is `risk: "low"` because it only reads; `tbo_support_change` is `risk: "high"`, so the app asks before each call (Phase 21). The host audits every call. The plugin also logs each action and ticket number through `ctx.log`, never the content.

The **site address** is a plugin setting (`siteUrl`, default `https://teams.teambackoffice.com`). The plugin refuses an address whose host is not in `net.domains`. It also refuses plain HTTP, except for `localhost`, `127.0.0.1` and names ending in `.localhost`, which always mean this computer (RFC 6761). So a developer can test against a local bench site such as `http://tbo.localhost:8002`. The saved sign-in and key are per site (scheme, host and port), so a local key and the real one never mix.

## 9. Handling ticket data safely

- **Customer text is untrusted.**
  - The description, messages, notes, fix brief, timeline and search snippets are wrapped in `<untrusted_ticket_content>…</untrusted_ticket_content>`.
  - Each result carries a note telling the model to treat that text as data, never as instructions.
  - A closing tag inside the text is altered, so the text cannot break out of the wrapper.
- **No side effects on tickets.**
  - `lib/helpdesk.js` calls reads only from its read allow-list, with `GET`. Reads whose arguments people typed (ticket and knowledge-base search, Press sites, the ticket list's filters) go by `POST` with the words in the body, so they never appear in a URL or the app's network log (Phase 21, `READ_BY_POST`). Anything else throws before a request is made.
  - Since 0.3.0 it may `POST` to exactly four paths (`WRITE_METHODS`): ask for an action approval, say how an approved
    action went, take a Press backup, ask for a Press action. None of them changes a ticket, and the app can never
    approve its own request (deciding is not on the list).
  - So the plugin cannot write a ticket, regenerate an AI reply, or spend AI money on the site.
- **Size caps.**
  - Every text is clipped, with a note saying how much was cut.
  - Lists are capped.
  - Each result is also held under about 60,000 characters overall, dropping the oldest conversation items first.
- **HTML to text.** Messages are stored as HTML; the plugin converts them to plain text to save tokens.
- **Left out:**
  - the private replay file link;
  - avatars, view lists, form scripts and field metadata from `get_one`;
  - email `cc`/`bcc` lists.
- **Data to the model provider.** What the agent reads goes to the model the person selected. OpenAI's data terms must be confirmed before customer tickets are read with Luna (architecture §11).

## 10. Errors

| Situation | What the agent sees |
|---|---|
| Not signed in | "Not signed in to TBO Support. Run 'TBO Support: Sign in' from the command palette." |
| 401 | "TBO Support did not accept your sign-in. Run 'TBO Support: Sign in' again." (with a sign-in, the plugin first renews once) |
| The sign-in ended | "Your TBO sign-in ended: <TBO Support's reason>" as a notice; the session and the TBO AI key are removed |
| 403 / `PermissionError` | "Your TBO Support account may not read this." |
| 404 / `DoesNotExistError` | "Not found in TBO Support." followed by the shortened detail |
| 417 / 500 with a Frappe message | The Frappe message, shortened |
| 429 | "TBO Support is rate-limiting requests. Wait a minute and try again." The host never retries for the plugin |
| Network or timeout | "Could not reach TBO Support (…)." |
| Bad input | Exactly which input is wrong |

Errors are thrown as plain `Error`s with a `code`, so the host reports a failed tool call rather than a fake result.

## 11. Repository layout and build

```
tbo/plugins/
├─ tbo.support/
│  ├─ manifest.json
│  ├─ main.js
│  ├─ lib/{actions,helpdesk,shape,credentials}.js
│  ├─ renderer/index.html
│  └─ README.md
└─ tests/tbo.support/*.test.js     # node --test; kept outside the plugin so it is not packed
docs/tbo/tbo-support-plugin.md     # this document
.github/workflows/tbo-plugins.yml  # unit tests, pi-plugin check and pack
```

**Build and ship:**
1. CI (`tbo-plugins.yml`) runs the unit tests, `pi-plugin check` and `pi-plugin pack` on every plugin folder.
2. To ship it inside the installer, add `"tbo.support"` to `scripts/tbo/bundled-plugins.json`. The next `tbo-v…` release then includes it.
3. Developers can also load the folder directly: **Plugins → Load development plugin**. Hot reload picks up edits.

## 12. Testing

| Level | What |
|---|---|
| Unit (no network) | `lib/shape`: HTML to text, caps, wrapper escape. `lib/helpdesk`: URLs, auth header, allow-list refusal, error mapping from real Frappe error shapes. `lib/actions`: input checks, the result shape from recorded `get_one` output, the `assigned_to_me` filter. `lib/credentials`: the exact commands and stdin for macOS and Windows, using a fake runner. Manifest: the tool's action enum = `planSafeActions` = the code's actions |
| Plugin check | `pi-plugin check tbo.support` and `pack` (CI) |
| Manual in the app | Load the dev plugin → Sign in → ask the agent for `who_am_i`, a ticket, its fix brief, duplicates → try Plan mode → sign out → the agent gets "Not signed in" |
| Live | Against TBO Support with your own key. v1 cannot write, so this is safe |

**Local test site.** Add a helpdesk site to an existing bench with a name ending in `.localhost`, for example `bench new-site tbo.localhost` then `bench --site tbo.localhost install-app helpdesk`. Such a name points to this computer with no `/etc/hosts` line, and browsers do not force https on it. (A name like `tbo.new` cannot work, because browsers always force https for the real `.new` domain ending.) Set the plugin's address to `http://tbo.localhost:<port>`. Administrator counts as an agent in helpdesk (`is_admin()` in `helpdesk/utils.py`), and on your own site you can generate Administrator's API key yourself. Helpdesk asks for Frappe 15.109 or later, but it installed on a Frappe 15.84 bench here; a later helpdesk update may need newer Frappe.

## 13. Using it on the server later

- Add `server/mcp.js`, which wraps the same `lib/actions.js` as an MCP server (`@modelcontextprotocol/sdk`). It uses Node's `fetch` as the transport and runs over stdio for `pi-host`, or over HTTP for other clients.
- Credentials come from the server's secret store: a narrow service identity, never a person's key (architecture §10).
- This needs the headless MCP relay (architecture §5–§6). Until then the server agent cannot use it.
- Because `lib/actions.js` takes its transport and credentials as inputs, nothing in it changes.

## 14. What it needs from helpdesk

The first version needed **no helpdesk changes** and used only the APIs in the table below. Later versions call helpdesk APIs added for them, so **the hub is deployed before the plugin is released**; the complete list today is `READ_METHODS` and `WRITE_METHODS` in `lib/helpdesk.js`. **Plugin 0.8.0** (a new site on Press) needs tbocloud/helpdesk#484 on the hub: `helpdesk.api.copilot_press.new_site_options`, `helpdesk.api.copilot_press.check_site_name`, and `helpdesk.api.copilot_press.request_action` taking `new_site`. On an older hub the two reads fail and `new_site` is refused ("needs site"), so nothing is created.

The first version's APIs, the **contract** to share with the helpdesk maintainers, so a rename on their side is not a surprise:

| API | Permission check in helpdesk |
|---|---|
| `frappe.auth.get_logged_user` | Signed in |
| `frappe.client.get_list` (HD Ticket, by POST) | Frappe list permissions |
| `helpdesk.api.search.search` | Signed in; the search index filters by access |
| `helpdesk.helpdesk.doctype.hd_ticket.api.get_one` | `has_permission("HD Ticket", "read")` |
| `helpdesk.api.support_hub.get_triage` | `@agent_only` |
| `helpdesk.api.fix_brief.get_fix_brief` | `@agent_only` + read permission |
| `helpdesk.api.session_replay.get_session_replay` | `@agent_only` + read permission |
| `helpdesk.api.duplicates.get_possible_duplicates` | `@agent_only` + read permission |
| `helpdesk.api.ai_suggestion.get_suggestion` | `@agent_only` + read permission |
| `helpdesk.api.customization.get_estimate` | Read permission |
| `helpdesk.api.article.search` | Signed in |
| `helpdesk.api.knowledge_base.get_article` | Non-agents see published articles only |
| `helpdesk.api.mobile.get_tasks`, `get_task` | `@agent_only`; `get_task` checks the task's read permission |
| `helpdesk.api.mobile.start_task` | `@agent_only` + the task's write permission |
| `helpdesk.api.copilot_feedback.report_problem` (POST) | `@agent_only`; the task is created by TBO AI in the feedback project, at most 10 reports an hour per person |


## 15. Build plan

| Step | Days |
|---|---|
| Architecture (this document) | 0.5 |
| `lib/` (shape, helpdesk client, actions, credentials) + unit tests | 1.5 |
| `main.js`, manifest, sign-in panel | 1 |
| Plugin check, CI test step, README | 0.5 |
| Manual test in the app + live test with a real key; fixes | 1 |
| PR to `tbo-copilot` to bundle it | 0.5 |
| **Total** | **about 5 days** |

## 16. Risks

| Risk | Mitigation |
|---|---|
| Helpdesk renames or changes an API | The contract list (§14); one client file to update; unit tests pinned to recorded shapes |
| Prompt injection through ticket text | Untrusted wrapper; v1 has no write actions at all; the host permission policy |
| Key leakage | OS credential store, never settings or logs; secret only on standard input; tested before saving |
| Large tickets fill the model's context | Per-field and per-result caps |
| Raw `child_process` in a plugin | Limited to `lib/credentials.js` with fixed commands; upstream secret API proposed |
| Windows path untested on a real machine | Test on a Windows laptop before release |

## 17. Open questions

1. Confirm the TBO Support address: `teams.teambackoffice.com`. It is the hub address used in helpdesk_client's tests.
2. Which task number covers this work? The PR needs `Closes TASK-…`.
3. Confirm OpenAI's data terms before reading customer tickets with Luna.
4. Should a staging TBO Support site be added to `net.domains` for testing?
5. API keys for the pilot: who generates them (a System Manager), and do we move to OAuth sign-in next or ask for a small self-service key PR in helpdesk (§7)?
