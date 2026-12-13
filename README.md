# Skippy

Architecture notes for a self-hosted home automation and AI operations platform, run by one engineer on two small servers.

> **This repository is documentation, not an installable product.** Skippy is tied to specific hardware,
> accounts and a single household, so its configuration is not published. What is published here is the
> design: the layers, how each one depends on the others, the decisions behind them and the failures that
> shaped them. The self-contained pieces that *can* be reused live in their own repositories, linked below.

## What it looks like

Real screens from the running system. Each one is published in its own repository, linked under
[Reusable pieces](#reusable-pieces).

<table>
<tr>
<td width="50%"><img src="docs/images/container-galaxy.jpg" alt="Containers on both hosts rendered as a galaxy with live telemetry"><br><sub><b>Containers.</b> Both hosts rendered as a galaxy with live CPU, memory and restart state (kittlerverse).</sub></td>
<td width="50%"><img src="docs/images/tv-home.jpg" alt="Skippy Central: Plex and YouTube home on the TV"><br><sub><b>TV.</b> Skippy Central: Plex and YouTube in one launcher, with a House screen for camera, solar power, lights and doors (skippy-tv 2.0).</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/images/cockpit-audit.jpg" alt="Session archive with a daily audit dashboard"><br><sub><b>AI operations.</b> Archive of every agent session across machines, with the nightly audit (cockpit).</sub></td>
<td width="50%"><img src="docs/images/groupie-now-playing.jpg" alt="Now playing screen with the band photo, play count and colour wash"><br><sub><b>Music.</b> Now playing screen for the TV: the album mosaic dives into the artist when a song starts, with real facts from open data (groupie).</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/images/dictation-jira.png" alt="Dictation app turning speech into Jira notes"><br><sub><b>Voice at work.</b> Speech in Portuguese, Spanish or English turned into polished text and Jira notes, with a language coach (bananaphone 4).</sub></td>
<td width="50%" align="center"><img src="docs/images/watch-face.jpg" width="300" alt="Wear OS watch face with weather and a day/night scene"><br><sub><b>Watch.</b> Wear OS face tied to real sun and weather; the same watch runs the voice client (aurora-sweep-watchface).</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/images/home-live-strip.jpg" alt="House home page: live room lights, solar and grid power, weather with hourly and five-day forecast and an animated rain radar"><br><sub><b>House home page.</b> The live strip of the start page every browser in the house opens: solar, load and grid power, one tile per room (tap to switch its lights; the highlighted room is where the phone is), and weather with hourly and five-day forecasts, the house's own ensemble rain probability and an animated radar loop. Red items elsewhere on the page hand off to a focused agent session in one click (<a href="docs/layers/06-ai-operations.md#the-house-home-page-a-status-board-that-hands-work-to-the-agent">details</a>).</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/images/kitchen-photo-frame-4k.jpg" alt="Kitchen TV at native 4K: family photo, street camera picture-in-picture, solar and house data card"><br><sub><b>Kitchen photo frame.</b> A Hisense VIDAA TV at native 4K: the family album with place and "years ago" captions, the street camera as picture-in-picture (blurred here), and solar output, house load and today's curve in one card. It opens by itself when the TV is switched on; Home gives the normal smart TV back (skippy-tv).</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/images/travel-photo-map.jpg" alt="Travel photo map: clusters of photos over Europe, and the same map zoomed into the streets of one city"><br><sub><b>Travel photo map.</b> Every published photo from past trips on one map, grouped into clusters that show a thumbnail, a count and a place name. Clicking a cluster flies into it and the labels step down a level on their own (destination, city, street); the gallery under the map shows only what is on screen, and album pages add one-tap filters per day. Positions come from the phone's GPS samples, matched to each photo by time.</sub></td>
</tr>
</table>

## What it is

Skippy is the name of the whole system and of the AI persona that talks to the house. It started as a Home
Assistant install and grew into six layers:

1. **Hardware**: an ARM single-board computer, a small x86 desktop, USB speakerphones used as voice satellites,
   a Zigbee radio, phones, a watch and TVs.
2. **Hosts and network**: two Linux hosts with hardware watchdogs, home DNS/DHCP with automatic failover,
   outbound-only tunnels for remote access, a VPN for everything else.
3. **Containers and sync**: about 80 containers split across the two hosts, plus a file-sync mesh that makes
   one working tree (`~/ai`) identical on the servers and the workstation.
4. **Automation**: Home Assistant (as a VM), Node-RED and Zigbee2MQTT for the house; n8n (65 active
   workflows) for every scheduled job, watchdog and alert.
5. **Voice**: two always-on rooms with a custom wake word, local intents first, a real-time speech model for
   conversation, and a native Android client for the phone and watch.
6. **AI operations**: CLI coding agents (Claude Code, Codex, Gemini) driven by a single skill engine, MCP
   servers for the house and services, CLI wrappers that make writes dry-run by default, and a session
   archive that feeds memory back into the next session.

```mermaid
flowchart TB
    subgraph L6["6 - AI operations"]
        SK["Skill engine<br/>(one dispatcher, many skills)"]
        AG["CLI agents<br/>Claude Code / Codex / Gemini"]
        MCP["MCP servers<br/>(house, flows, messaging, music)"]
        CLI["CLI wrappers<br/>dry-run by default"]
        CP["Cockpit<br/>session archive + memory"]
    end
    subgraph L5["5 - Voice"]
        SAT["Room satellites<br/>wake word + local intents"]
        LIVE["Real-time speech model<br/>conversation mode"]
        APP["Android / Wear OS client"]
    end
    subgraph L4["4 - Automation"]
        HA["Home Assistant (VM)<br/>+ Node-RED + Zigbee2MQTT"]
        N8N["n8n<br/>schedules, watchdogs, alerts"]
    end
    subgraph L3["3 - Containers and sync"]
        D1["Main host containers<br/>worker, n8n, media, tunnels"]
        D2["Secondary host containers<br/>console, DNS, feeds, cameras"]
        SYNC["File-sync mesh<br/>one ~/ai tree everywhere"]
    end
    subgraph L2["2 - Hosts and network"]
        H1["Main host<br/>ARM64, 8 GB"]
        H2["Secondary host<br/>x86, 16 GB, KVM"]
        NET["DNS/DHCP failover<br/>tunnels, VPN"]
    end
    subgraph L1["1 - Hardware"]
        HW["SBC, mini desktop, USB speakerphones,<br/>Zigbee radio, phone, watch, TVs"]
    end

    HW --> H1 & H2
    H1 --> D1
    H2 --> D2
    H2 --> HA
    NET --> D1 & D2 & HA
    D1 --> N8N
    SYNC --> D1 & D2
    HA --> SAT
    SAT --> LIVE
    APP --> LIVE
    LIVE -->|"background tasks"| AG
    N8N -->|"jobs run inside the worker"| AG
    SK --> AG
    AG --> MCP & CLI
    MCP --> HA & N8N
    CLI --> HA & N8N & NET
    AG -->|"session logs"| CP
    CP -->|"memory injected into next session"| SK
```

Each layer has its own page: what it is, what it depends on, what depends on it, the decisions and the traps.

| Layer | Page |
|---|---|
| 1. Hardware | [docs/layers/01-hardware.md](docs/layers/01-hardware.md) |
| 2. Hosts and network | [docs/layers/02-hosts-and-network.md](docs/layers/02-hosts-and-network.md) |
| 3. Containers and sync | [docs/layers/03-containers-and-sync.md](docs/layers/03-containers-and-sync.md) |
| 4. Automation | [docs/layers/04-automation.md](docs/layers/04-automation.md) |
| 5. Voice | [docs/layers/05-voice.md](docs/layers/05-voice.md) |
| 6. AI operations | [docs/layers/06-ai-operations.md](docs/layers/06-ai-operations.md) |

## Reusable pieces

These started as parts of Skippy and were extracted into standalone, documented repositories.

| Repository | Layer | What it solves |
|---|---|---|
| [cockpit](https://github.com/cascodigital/cockpit) | AI operations | Collects Claude Code, Codex and Gemini CLI session logs from several machines, indexes them for hybrid search, writes a nightly audit and distills memory files that are injected into the next session. |
| [whatsapp-mcp-server](https://github.com/cascodigital/whatsapp-mcp-server) | AI operations | Local WhatsApp message collector plus an MCP server, so agents can search and send messages without a cloud component. |
| [rolo](https://github.com/cascodigital/rolo) | AI operations | Turns a listening history into a taste profile and a deterministic validator that checks every claim an AI makes while building a playlist. |
| [groupie](https://github.com/cascodigital/groupie) | Automation / UI | Zune-inspired now playing screen for the TV: album mosaic that dives into the artist when a song starts, artist photos and live facts from open data. One HTML page. |
| [kitchen-cast](https://github.com/cascodigital/kitchen-cast) | Automation | Home Assistant + Chromecast kitchen display that switches from photo frame to album art when music starts. |
| [skippy-tv](https://github.com/cascodigital/skippy-tv) | Automation / UI | TV launcher that browses Plex and YouTube in one place, with a House screen from Home Assistant, a low-latency camera view and light controls; classic starship-bridge home for Fire TV and Hisense VIDAA. |
| [subtitle-auto-translator](https://github.com/cascodigital/subtitle-auto-translator) | Containers | Nightly batch job that extracts and translates subtitles for a media library, with a self-hosted fallback translator. One of the jobs the absence-of-signal watchdog tracks. |
| [hardmob-monitor](https://github.com/cascodigital/hardmob-monitor) | Containers | Small two-container service that turns a forum with no RSS into a token-protected feed. |
| [bananaphone](https://github.com/cascodigital/bananaphone) | AI operations | Desktop dictation that turns speech in three languages into polished text and Jira notes, with a language coach. |
| [kittlerverse](https://github.com/cascodigital/kittlerverse) | Containers | Both Docker hosts rendered as an interactive galaxy with live telemetry and controls. |
| [aurora-sweep-watchface](https://github.com/cascodigital/aurora-sweep-watchface) | Hardware / UI | Wear OS watch face tied to real sun, weather and season; the same watch runs the voice client tile. |

## Engineering highlights

- **Alerts on silence, not only on errors.** A deadman job checks that things which should have happened did
  happen (backup finished, nightly job ran, a watchdog rewrote its state file). A weekly "still alive" push
  covers the deadman itself. See [docs/case-studies/03-backup-deadman.md](docs/case-studies/03-backup-deadman.md).
- **"Running" is not "working".** A container reported `Up` for four days while its process was being killed
  by the OOM killer in a loop; a voice satellite had an open socket and a live microphone for 19 hours without
  hearing a single wake word. Both now have watchdogs that measure the output, not the process.
  See [case study 1](docs/case-studies/01-up-but-crash-looping.md) and [case study 4](docs/case-studies/04-deaf-satellite.md).
- **Measure before blaming.** A 68-second delay to start music was traced, with thread stack samples, to a stale
  IPv6 prefix the ISP router kept advertising. Fixed at the source: 6 seconds.
  See [case study 2](docs/case-studies/02-stale-ipv6-prefix.md).
- **Writes are dry-run by default.** Every CLI wrapper that changes state (Home Assistant, Node-RED, n8n, DNS)
  shows the diff first, and with `--apply` takes a backup, writes, re-reads, validates and prints the rollback
  command.
- **Failover that was proven by a real outage.** When the DNS/DHCP host went down, the watchdog on the other host
  declared it dead after 60 s and had emergency DHCP serving 17 clients 3 s later. Nobody had staged the test.
- **Native 4K on a TV whose browser is capped at 1080p.** The TV's web engine renders pages at 1280x720 and
  upscales, but its `<video>` element goes to the hardware video plane at full resolution. So the page never runs
  on the TV: a headless Chromium renders it at 3840x2160 on a mini desktop, the iGPU encodes it as live HLS, and the
  TV only plays video. It runs only while someone is watching, and a bridge over the TV's remote-control protocol
  opens it each time the TV is switched on.
- **Alerts that close themselves; the rest go to the agent in one click.** The daily digest checks each failed-job
  alert against the scheduler's API every hour and closes it when a newer successful run proves it recovered.
  Everything still red carries a button that opens a focused agent session on that item, which may close it only
  with measured evidence. See [the home page section](docs/layers/06-ai-operations.md#the-house-home-page-a-status-board-that-hands-work-to-the-agent).
- **Every scheduled job reports through one error path.** A lint over all n8n workflows checks that each one has
  the global error workflow and that every SSH step is followed by a check of its exit code or output marker.
  Zero findings is the expected result; anything else is a regression.

The rules behind these are collected in [docs/engineering-principles.md](docs/engineering-principles.md).

- **Labels that know where you are.** The travel photo map picks each cluster's label from what the whole screen
  is showing: when everything visible belongs to one destination it switches to cities, and when it is one city it
  switches to streets. One click is always one step closer, with no level picker. Photos without their own GPS
  inherit the nearest location sample from the same day (within six hours); days with no samples stay off the map
  instead of being guessed.

## Case studies

| # | Story | Lesson |
|---|---|---|
| 1 | [Up for four days, crashing all along](docs/case-studies/01-up-but-crash-looping.md) | Watch the output a service produces, not its container state. |
| 2 | [68 seconds to press play](docs/case-studies/02-stale-ipv6-prefix.md) | Sample the stuck threads before guessing; fix the cause, not each host. |
| 3 | [Five days without a backup](docs/case-studies/03-backup-deadman.md) | Alert on the absence of a success signal, over two independent channels. |
| 4 | [Nineteen hours deaf](docs/case-studies/04-deaf-satellite.md) | A healthy socket proves nothing about whether the thing is listening. |

## Author

Built and operated by André, a systems engineer working in IT since 2012 and founder of the managed services
company Casco Digital. More work at [github.com/cascodigital](https://github.com/cascodigital).

Dates in these documents are taken from the operating notes of the live system. Hostnames, addresses,
identifiers and credentials are deliberately left out.
