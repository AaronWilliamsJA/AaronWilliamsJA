<div align="center">
  <a href="https://www.aaronwilliams.in">
    <picture>
      <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/map-mobile-dark.svg">
      <source media="(max-width: 600px)" srcset="./assets/map-mobile-light.svg">
      <source media="(prefers-color-scheme: dark)" srcset="./assets/map-wide-dark.svg">
      <img width="100%" src="./assets/map-wide-light.svg" alt="Aaron Williams JA, founder and lead developer at Build Right Studios. A city map with a GPS route through game servers, Madura Scripts, Discord bots, and web and desktop apps.">
    </picture>
  </a>
  <br><br>
</div>

I build game servers for FiveM and RedM, and the scripts, Discord bots and web tools that keep them running.

**[Portfolio](https://www.aaronwilliams.in)** &nbsp;&nbsp; **[Build Right Studios](https://buildrightstudios.com)** &nbsp;&nbsp; **[LinkedIn](https://www.linkedin.com/in/aaronwilliamsja/)** &nbsp;&nbsp; **[Email](mailto:aaronwilliams.ja@gmail.com)**

```lua
-- fxmanifest.lua
fx_version 'cerulean'
games      { 'gta5', 'rdr3' }

name       'Aaron Williams JA'
author     'Build Right Studios'
location   'Bangalore, India'
studying   'BCA Cybersecurity'

languages  { 'Lua', 'TypeScript', 'JavaScript', 'Python', 'SQL' }
frontend   { 'React', 'React Native', 'Astro', 'Tailwind CSS', 'Electron' }
backend    { 'Node.js', 'FastAPI', 'discord.js', 'Socket.io', 'LiveKit' }
data       { 'PostgreSQL', 'Supabase', 'MySQL', 'SQLite' }

open_to    { 'FiveM systems', 'Discord tooling', 'Real-time web apps' }
```

## Madura Scripts

My catalogue of 50+ FiveM resources. These are the main ones, with the frameworks each supports.

| Resource | What it does | Qbox | QBCore | ESX | Standalone |
|:--|:--|:-:|:-:|:-:|:-:|
| **Dispatch** | Alert rail and full dispatch panel, with a cd_dispatch-compatible API | ✓ | ✓ | ✓ | |
| **Garage** | Garages, impounds, walk-in interiors, persistent vehicles and built-in keys | ✓ | ✓ | ✓ | |
| **Crafting** | Benches drawn in the game world, with a queue, blueprints, durability and XP | ✓ | ✓ | ✓ | |
| **Shop** | Player-owned 24/7 stores with stock, staff and restock deliveries | ✓ | ✓ | ✓ | |
| **UI** | Interface kit that also stands in for ox_lib, ps-ui, bl_ui and qb-menu | ✓ | ✓ | ✓ | ✓ |
| **HUD** | Player and vehicle HUDs with a visual layout editor | ✓ | ✓ | ✓ | ✓ |
| **Admin Commands** | 127 commands with radius, all, job and multi-player targeting | ✓ | ✓ | ✓ | ✓ |
| **Siren System** | Sirens and lights synced through entity state bags | ✓ | ✓ | ✓ | ✓ |

<details>
<summary><b>More Madura resources</b></summary>
<br>

| Resource | What it does |
|:--|:--|
| **Waypoint** | 3D custom waypoints with live GPS routing |
| **MiniGames** | 30 standalone minigames behind one export API |
| **Notify** | Customisable standalone notifications |
| **Carry** | Carrying with consent dialogs, third-eye targeting and Discord logs |
| **OxLib Redesign** | "Mono Soft", a monochrome reskin of ox_lib v3.39.0 |
| **Vehicle Wipe** | Timed server-side wipe of empty vehicles, with warnings and an admin panel |
| **XP System** | Levelling with an XP ring HUD and an animated level-up card |
| **Rental V2, Taxi Job, DMV School** | Job and service systems for Qbox |

The rest covers a pause menu, loading screens, chat, scoreboards, a killfeed, safezones, hunting, ID cards and more.

</details>

## Game servers

| Server | Game | What I built |
|:--|:--|:--|
| **Nomix Roleplay** | GTA V | High-end, US-based roleplay with custom in-game screens and menus |
| **Helix Roleplay** | GTA V | Roleplay server |
| **Vagos Roleplay** | GTA V | Roleplay with its own custom scripts and UI tools |
| **Zamorin Roleplay** | Red Dead Redemption 2 | Roleplay server on RedM |
| **Vortex PvP** | GTA V | Deathmatch and room match modes, optimised for smooth gameplay |
| **Vampires PvP** | GTA V | Turf battles to capture and hold territory |
| **Ash FiveM Cinematics** | GTA V | Video production server with DLSS support and a built-in recorder |

## Bots and apps

| Project | What it does | Built with |
|:--|:--|:--|
| **Flawless Bot** | Protects Discord servers from nukes, raids and spam, and backs up their structure | discord.js, SQLite |
| **BRS Pager** | Pages a team on every device, with escalation, incidents, chat and voice | React, FastAPI, PostgreSQL, LiveKit, Electron |
| **Synapse News** | Streams live news across six channels with AI summaries | Node.js, Socket.io, SQLite FTS5, Gemini |
| **Yapp** | Turns voice notes into tasks and syncs them in real time | React Native, Supabase, Gemini, Deepgram |
| **VOX Assistant** | Push-to-talk speech-to-text that types into any Windows app | Python, faster-whisper, PySide6 |

<details>
<summary><b>More bots and sites</b></summary>
<br>

| Project | What it does | Built with |
|:--|:--|:--|
| **BRS Notify** | Posts Twitch, YouTube and Kick alerts to Discord | TypeScript, discord.js |
| **BRS Music Bot** | Plays music through slash commands | discord.js, Lavalink |
| **BRS Community Bot** | Runs the Build Right Studios community server | Node.js, discord.js |
| **[buildrightstudios.com](https://buildrightstudios.com)** | Studio site with case studies and Tebex sale alerts | Astro, Tailwind CSS |
| **[aaronwilliams.in](https://www.aaronwilliams.in)** | My portfolio | React, TanStack Start, Tailwind CSS |

</details>

## Open source

Most of my work is in private repositories. This is the code you can read.

- **[Qbox: boss menu fix](https://github.com/Qbox-project/qbx_management/pull/97)**, merged. The boss menu stayed broken after joining until the resource was restarted.
- **[JD_logsV3 Redesigned](https://github.com/AaronWilliamsJA/JD_logsV3-Redesigned)** sends joins, chat, deaths, explosions, txAdmin actions and custom events from a FiveM server to Discord.
- **[Madura WindowsLogger](https://github.com/AaronWilliamsJA/Madura_WindowsLogger)** watches a Windows folder and shows every file change live on a web page.

## Work with me

Need a FiveM system, a Discord bot or a real-time web app? Email [aaronwilliams.ja@gmail.com](mailto:aaronwilliams.ja@gmail.com).
