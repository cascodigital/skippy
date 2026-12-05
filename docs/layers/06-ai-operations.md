# Layer 6: AI operations

**What it is.** The layer where CLI coding agents (Claude Code, Codex CLI, Gemini CLI) operate the rest of the
system: they read state, change configuration, run jobs and answer questions. It has five parts.

| Part | What it does |
|---|---|
| Skill engine | One shell file (`invoke_with_skill`), identical in bash and zsh, that starts any of 26 domain skills on the chosen backend with the right model, effort level and injected rules. |
| Rules | A global rules file plus a technical rules file, injected into every skill that does technical work. The technical rules are the source of [engineering-principles.md](../engineering-principles.md). |
| CLI wrappers | Small commands for Home Assistant, Node-RED, n8n and DNS/DHCP. Reads are direct; writes are dry-run unless `--apply`. Agents are told to use these before MCP tools or raw API calls. |
| MCP servers | Servers for Home Assistant, Node-RED, n8n, WhatsApp ([whatsapp-mcp-server](https://github.com/cascodigital/whatsapp-mcp-server)), YouTube Music and others, built automatically per host architecture. |
| Memory | [cockpit](https://github.com/cascodigital/cockpit) collects every session from every machine, indexes it, writes a nightly audit and distills memory files that the next session loads. |

**Depends on.** Every layer below. The agents run in two containers: the console on the secondary host
(interactive, used from a browser or the phone) and the worker on the main host (non-interactive jobs triggered by
n8n, such as voice tasks, the nightly git sync and dashboard builds).

**What depends on it.** The voice layer's background tasks, several n8n jobs, and day-to-day operation of the house
and servers.

```mermaid
flowchart LR
    U["Shortcut<br/>(e.g. skippy, skrolo)"] --> E["Skill engine"]
    E -->|"model + effort per skill"| B{"Backend"}
    B --> CC["Claude Code"]
    B --> CX["Codex CLI"]
    B --> GM["Gemini CLI"]
    R["Global + technical rules"] --> E
    CC & CX & GM --> W["CLI wrappers<br/>(dry-run default)"]
    CC & CX & GM --> M["MCP servers"]
    CC & CX & GM -->|"session logs"| CP["Cockpit"]
    CP -->|"nightly audit<br/>memory files"| R
    E -->|"skill activation log"| CP
```

## The house home page: a status board that hands work to the agent

One static page is the start screen of every browser in the house. A generator on the main host rebuilds it
every hour; the live parts go through a reverse proxy that exposes only a handful of fixed Home Assistant
endpoints.

- **Daily digest instead of e-mail.** Every automated e-mail from n8n is captured by a local SMTP sink and folded
  into one daily digest page, with alerts grouped by subject and their error line.
- **Alerts that close themselves.** Every hour a small CLI checks each "workflow failed" alert against the n8n
  API. If the workflow's latest execution is a success newer than the alert, the alert is marked as recovered,
  with that timestamp as evidence. Workflows that do not store successful runs are only closed when they are
  active and have had no new error for six hours, and the note says exactly that. Alerts from outside n8n are
  never closed automatically.
- **One click hands the problem to the agent.** Every red item (digest alert, site down, failing health check,
  cleanup candidate) has a button that opens the web terminal with a focused agent session. The item travels as
  arguments; the agent checks live state, answers in three lines separating measurement from hypothesis, and may
  mark an alert resolved only with measured evidence. A search with no matching site becomes a question to the
  agent.
- **Open items do not disappear overnight.** Unresolved alerts from previous days stay in a card above the
  digest, and the day selector shows open/total instead of a fixed count.
- **Live strip.** Tasks from the Home Assistant to-do list with a two-step "done", the day's calendar, current
  weather with hourly and five-day forecasts, the rain probability from the house's own ensemble model, and an
  animated radar loop.
- **House now.** Solar output, house load and grid import/export, plus one tile per room showing lights on;
  the room the phone is in (BLE presence) is highlighted. Tapping a room switches its lights. TV backlight
  entities are excluded on purpose: they belong to the TV, not to the room.

Decisions behind it:

- The proxy builds every request body itself (a fixed template, a fixed service, IDs checked against a regular
  expression), so the browser cannot choose an entity or a service. The Home Assistant token is dedicated to the
  page and can be revoked on its own.
- Values typed into the terminal on the agent's behalf are reduced to a safe character set; free text travels
  base64-encoded.
- The marks live in a separate file. The digest HTML is never rewritten, so a wrong mark is undone by deleting one
  line.

## Decisions

- **One skill engine, one source.** The dispatcher used to be copied into three shell rc files, and the copies had
  drifted: one offered a menu option whose binary did not exist (exit 127), and the activation log was implemented
  two different ways. It is now one file, written to run unchanged in bash and zsh, and a `skcheck` command
  verifies that every skill has a shortcut and that the engine was loaded from the single source.
- **Skills are plain folders.** Each skill is a `SKILL.md` with its references and scripts, in the synced tree, so
  the same skill is available to every backend on every machine.
- **Deterministic gates around the model.** Where a model's claim can be checked, a script checks it. The music
  curator ([rolo](https://github.com/cascodigital/rolo)) validates every track against the listening history before
  and after a playlist is created; [kitchen-cast](https://github.com/cascodigital/kitchen-cast) accepts an AI
  playlist only after that independent delivery check passes.
- **CLI wrappers before MCP.** Wrappers are cheaper in context, scriptable, and carry the safety behaviour:
  backup, write, re-read, validate, and print the rollback. The DNS reservation wrapper runs the DNS server's own
  config test after writing and restores the backup by itself if the test fails.
- **MCP servers build themselves, with rollback.** MCP sources sync between the two servers. An hourly job on each
  host rebuilds a server's environment when its manifest, the host architecture or the runtime version changes.
  The old environment is kept until the new one connects; if it does not, the old one comes back. This was tested
  with a deliberately missing dependency: both hosts reported the build failure and the server stayed connected.
- **Broad access, narrow confirmation.** Agents have a full shell on the hosts by design. What requires
  confirmation is the action: edge devices (a camera, a lamp, a satellite) may be restarted directly; Home Assistant
  core, a host, Docker or a central service only after a warning and an explicit yes. Hot reloads are preferred over
  restarts.

## Traps learned

- **Unpinned SDK majors break servers silently.** `pip install mcp` started pulling 2.x, which removed an API
  servers written for 1.x import. The upper bound `mcp<2` now lives in each server's own manifest.
- **Environment drift between where an agent runs.** The same agent can run in a container on one host or bare
  metal on the laptop, and each leaves the network with a different source address. An SSH key restricted by source
  address was once diagnosed as "broken" because the agent assumed where it was running. The first step of any
  network task is now to measure the environment (`hostname`, `/.dockerenv`, `$SSH_CLIENT`), not assume it.
- **Long scripts get pasted, not read.** Safety therefore has to be structural: audit and action never in the same
  script, state-changing scripts short and dry-run by default, the gate variable initialised to false on its own
  line, and the part that needs reading printed last, right next to the action.
- **Memory needs a contradiction rule.** The long-term memory file changes only when new evidence contradicts it,
  and its size limit is enforced by code; a rolling 30-day file holds the rest.
