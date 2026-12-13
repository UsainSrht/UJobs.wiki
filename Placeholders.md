# Placeholders

UJobs provides placeholders for **PlaceholderAPI** (`%ujobs_...%`) and for **MiniPlaceholders** (`<ujobs_...>`). Use whichever your holograms, scoreboards, tab lists and chat plugins support. Both are non-blocking: they read cached data, so they are safe to use in text that refreshes every tick.

Terms used below:

- `<job>`: a job id from `jobs.yml` (e.g. `hunter`) **or `weekly`**, meaning this week's featured job (see [Leaderboards](Leaderboards#the-weekly-job)).
- `<position>`: a leaderboard position, **starting at 1**.
- Names and display names of leaderboard players work for **offline players** too, see [Player Display Names](Player-Display-Names).

## PlaceholderAPI

Available when PlaceholderAPI is installed. Registered automatically, no `/papi ecloud download` needed.

### Job

| Placeholder | Result | Example |
|---|---|---|
| `%ujobs_job_name_<job>%` | Plain job name | `Hunter` |
| `%ujobs_job_displayname_<job>%` | Job name as MiniMessage text | `<gradient:#ff0000:#a20000>Hunter</gradient>` |
| `%ujobs_job_legacydisplayname_<job>%` | Job name with legacy `§` color codes | `§cHunter` |
| `%ujobs_weekly_job_name%` | Plain name of this week's job | `Miner` |
| `%ujobs_weekly_job_displayname%` | MiniMessage name of this week's job | |
| `%ujobs_weekly_job_legacydisplayname%` | Legacy name of this week's job | |

`weeklyjob_name`, `weeklyjob_displayname` and `weeklyjob_legacydisplayname` (without the underscore) are accepted as well.

### The player

The `level`, `exp`, `position` and `totalmoney` placeholders need the player to be **online** with their data loaded; for anybody else they stay unresolved. `displayname` and `legacydisplayname` also work for offline players.

| Placeholder | Result | Example |
|---|---|---|
| `%ujobs_player_level_<job>%` | Level in the job | `5` |
| `%ujobs_player_exp_<job>%` | XP inside the current level (formatted with thousands separators) | `1,260.8` |
| `%ujobs_player_position_<job>%` | Leaderboard position, `0` when not ranked | `12` |
| `%ujobs_player_totalmoney_<job>%` | Total money earned in the job | `14179.5` |
| `%ujobs_displayname%` | The player's formatted display name, MiniMessage | |
| `%ujobs_legacydisplayname%` | The same with legacy codes | |
| `%ujobs_bossbar%` | `true` / `false`: is their `+xp` boss bar on | `true` |
| `%ujobs_bossbar_<playername>%` | The same for another **online** player | `false` |

### Leaderboard

Works for any player on the leaderboard, online or offline. An empty position gives `?`.

| Placeholder | Result |
|---|---|
| `%ujobs_leaderboard_name_<job>_<position>%` | Plain player name: `UsainSrht` |
| `%ujobs_leaderboard_displayname_<job>_<position>%` | Formatted display name, MiniMessage |
| `%ujobs_leaderboard_legacydisplayname_<job>_<position>%` | Formatted display name, legacy `§` codes |
| `%ujobs_leaderboard_level_<job>_<position>%` | Their level: `31` |

> **Underscores in job ids.** PlaceholderAPI splits placeholders on `_`, so a job id that itself contains `_` (like `my_miner`) does not work with the `%ujobs_...%` placeholders. Use ids without `_` (`myminer`), or use the MiniPlaceholders versions below, which take arguments and have no such limit.

> **MiniMessage vs legacy.** The `displayname` placeholders return MiniMessage *text* (`<red>Name</red>`). That is right for plugins that parse MiniMessage after PlaceholderAPI. For plugins that only understand legacy colors use the `legacydisplayname` variants. Components with hover or click events cannot survive a trip through a plain string either way: use MiniPlaceholders for those.

## MiniPlaceholders

Available when MiniPlaceholders is installed. Arguments are separated by `:` and the result is a real formatted component (colors, gradients, hover events all kept).

| Tag | Result |
|---|---|
| `<ujobs_leaderboard_displayname:job:position>` | Formatted display name of the player at that position |
| `<ujobs_leaderboard_name:job:position>` | Plain player name |
| `<ujobs_leaderboard_level:job:position>` | Their level |
| `<ujobs_displayname:player>` | Formatted display name of a player given by **UUID**, or by name if the name is known to the server |

An empty position prints `?`. Wrong arguments (unknown job, not a number) leave the tag unresolved.

```
<ujobs_leaderboard_displayname:weekly:1>
<ujobs_leaderboard_name:hunter:3>
<ujobs_leaderboard_level:farmer:10>
<ujobs_displayname:069a79f4-44e9-4726-a5be-fca90e38aaf5>
```

### Example: a weekly leaderboard hologram

MiniMessage hologram text (works in FancyHolograms, and in any other hologram plugin that parses MiniPlaceholders tags):

```
<gradient:#ff9900:#ffcc00><bold>WEEKLY JOB TOP 3</bold></gradient>
<yellow>#1 <ujobs_leaderboard_displayname:weekly:1> <gray>- <white><ujobs_leaderboard_level:weekly:1>
<yellow>#2 <ujobs_leaderboard_displayname:weekly:2> <gray>- <white><ujobs_leaderboard_level:weekly:2>
<yellow>#3 <ujobs_leaderboard_displayname:weekly:3> <gray>- <white><ujobs_leaderboard_level:weekly:3>
```

The names are correct for offline players too, because they come from the cache and are loaded ahead of time. Set up the look of each name once, with [`player_displayname_format`](Player-Display-Names).

## Tags inside UJobs' own config

Inside `config.yml` and `jobs.yml` UJobs fills in its own tags (`<job>`, `<level>`, `<exp>`, `<primary>`, `<1_displayname>`...). Those are not PlaceholderAPI placeholders and are documented where they are used: [Configuration](Configuration#placeholders-for-gui-text), [Jobs File](Jobs-File#boss-bar). UJobs' own text does not parse `%placeholders%` of other plugins.
