# Installation

## Requirements

| | |
|---|---|
| Server | **Paper** or **Folia**, Minecraft 1.21 or newer. Spigot and CraftBukkit are **not** supported (UJobs is a Paper plugin). |
| Java | 21 (Minecraft 1.21.x). Minecraft 26.x servers need Java 25, which they require anyway. |
| Internet on first start | Only when you use SQLite/MySQL/PostgreSQL: the database drivers and HikariCP are downloaded from Maven Central the first time the plugin loads. |

## Install

1. Download the jar from [Modrinth](https://modrinth.com/plugin/ujobs) (or build it, see below).
2. Put it into `plugins/` and start the server.
3. Edit `plugins/UJobs/config.yml` and `plugins/UJobs/jobs.yml`.
4. Apply changes with `/jobs reload`.

Players can use `/jobs` right away.

## Optional plugins

UJobs works alone. These add features when present (all are soft dependencies, UJobs loads after them):

| Plugin | What it enables |
|---|---|
| **Vault** + an economy plugin | Money rewards. Without a Vault economy, `money:` values are ignored and no money is paid or counted. |
| **PlaceholderAPI** | `%ujobs_...%` [placeholders](Placeholders#placeholderapi). |
| **MiniPlaceholders** | `<ujobs_...>` [placeholders](Placeholders#miniplaceholders) and MiniPlaceholders tags inside `player_displayname_format`. |
| **SCChat** | The `<scchatuser_displayname>` tag of [Player Display Names](Player-Display-Names). |
| **[UTimber](https://modrinth.com/plugin/utimber)** | Every log of a felled tree counts as a `break` action. |

FancyHolograms, DecentHolograms, HolographicDisplays, Citizens and FancyNpcs are listed as soft dependencies only so UJobs loads after them. UJobs has no hologram or NPC feature of its own: you show leaderboards by using [placeholders](Placeholders) in the hologram plugin of your choice.

## Files UJobs creates

In `plugins/UJobs/`:

| File | Purpose |
|---|---|
| `config.yml` | General settings, GUIs, messages. See [Configuration](Configuration). |
| `jobs.yml` | Your jobs. See [Jobs File](Jobs-File). |
| `leaderboard.yml` | The saved leaderboard. **Generated, do not edit while the server runs.** See [Leaderboards](Leaderboards). |
| `storage/ujobs.db` | Only with the `sqlite` backend. |

Player progress is **not** in these files: by default it lives in each player's own data (PDC), see [Storage](Storage).

## Folia

Folia is supported. All player-related work runs on the player's region thread, database and name lookups run on their own threads. `/jobs info` shows `Folia detected: yes/no`.

## Updating

- Replace the jar and restart. Player data and `leaderboard.yml` are kept.
- UJobs never overwrites your `config.yml` or `jobs.yml`. New options of a new version are **not** added to your existing file automatically: compare with the default files in the jar (or this wiki) and copy what you want. Missing options fall back to built-in defaults where one exists.
- `/jobs reload` re-reads `config.yml` and `jobs.yml`, but not the **storage** settings: changing the storage backend needs a restart.

## Building from source

```bash
mvn clean package
```

Needs JDK 21 and Maven 3.9+. The jar is in `target/`. The jar is compiled against the 1.21 API. To check that it still compiles against Minecraft 26.x run `mvn clean compile -Ppaper-26` on JDK 25.
