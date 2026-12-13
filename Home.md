# UJobs

**UJobs** is a jobs / skills plugin for **Paper and Folia** servers (Minecraft 1.21+, also loads on 26.x).

Unlike classic jobs plugins nobody has to *join* a job. Every player progresses in **every** job at the same time just by playing: mining ranks up the miner, fighting ranks up the hunter, fishing ranks up the fisher, and so on. Each job has its own level, XP, money earnings and leaderboard.

## What you get

- **Passive progression** in every configured job, no join/leave commands.
- **XP and money rewards** per action and per target (a zombie, a wheat crop, a desert temple chest...), including negative values as penalties. Money is paid through Vault.
- **14 built-in action types**: kill, breed, tame, break, place, fish, craft, trade, harvest, smelt, enchant, loot chests, raids...
- **GUIs** (`/jobs`): your progress, a leaderboard per job, and an "what pays what" info view.
- **Leaderboards** per job, with in-chat announcements when someone takes a position.
- **A weekly job** that rotates automatically, handy for events and holograms.
- **Boss bars** that show `+xp` while you play and a level-up animation.
- **Fully customisable text** with [MiniMessage](https://docs.advntr.dev/minimessage/format.html): gradients, hover, click, sounds, titles, action bars.
- **[Player display names](Player-Display-Names)** everywhere (chat, GUIs, holograms, placeholders), also for offline players, with optional SCChat support.
- **Storage** in player data (PDC), SQLite, MySQL or PostgreSQL.
- **PlaceholderAPI and MiniPlaceholders** placeholders.
- **[Developer API](Developer-API)** to add jobs, actions and rewards from your own plugin, plus events.

## Where to go next

| I am a... | Start here |
|---|---|
| Server owner installing UJobs | [Installation](Installation), then [Configuration](Configuration) and [Jobs File](Jobs-File) |
| Admin running the server | [Commands and Permissions](Commands-and-Permissions), [Leaderboards](Leaderboards), [Storage](Storage), [Troubleshooting](Troubleshooting) |
| Building holograms / scoreboards / tab lists | [Placeholders](Placeholders), [Player Display Names](Player-Display-Names) |
| Plugin developer | [Developer API](Developer-API) |

## All pages

- [Installation](Installation): requirements, optional plugins, files, upgrading
- [Commands and Permissions](Commands-and-Permissions)
- [Configuration](Configuration): every `config.yml` option
- [Jobs File](Jobs-File): every `jobs.yml` option, all actions and their values
- [Leaderboards](Leaderboards): how ranking works, the weekly job, announcements
- [Player Display Names](Player-Display-Names): the `player_displayname_format` option
- [Placeholders](Placeholders): PlaceholderAPI, MiniPlaceholders, and the tags usable inside the config
- [Storage](Storage): backends, migration, multi-server
- [Developer API](Developer-API): API, events, threading rules
- [Troubleshooting](Troubleshooting)

## Links

- Download: [Modrinth](https://modrinth.com/plugin/ujobs)
- Source and issues: [GitHub](https://github.com/UsainSrht/UJobs)
