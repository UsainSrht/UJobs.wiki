# Troubleshooting

Run `/jobs info` first: it shows the version, the active storage, loaded jobs, and whether Vault and PlaceholderAPI were detected.

## Players do not earn XP

Check, in this order:

1. **Is the action in a job?** XP only comes from actions listed under `actions:` in `jobs.yml`. See [Jobs File](Jobs-File#actions).
2. **Is the target spelled like the game names it?** Lower-case Bukkit names: `zombie`, `diamond_ore`, `sweet_berries`. A wrong name is silently ignored. Crops and other growing blocks need the growth stage: `wheat7`, not `wheat` (for `break` and `place`).
3. **Gamemode.** Players in a gamemode from [`ignored_gamemodes`](Configuration#ignored_gamemodes) (default: spectator) earn nothing.
4. **Silk Touch.** Blocks in `silktouch_blacklist` don't pay when mined with Silk Touch.
5. **Is the data loaded?** Right after joining, a database backend may need a moment. Players with failed data loads earn nothing (look for `Failed to load player data` in the log).
6. **Kills with bows and other projectiles** are not counted by this version, only melee kills.
7. **`anvil_merge`** is not functional yet.
8. **Another plugin cancels the event.** UJobs listens at the last stage (MONITOR) and ignores cancelled events, so protection plugins that cancel block breaks, trading and similar will also stop the reward.

## Players earn XP but no money

- Money needs **Vault and an economy plugin**. `/jobs info` must say `Vault hooked: yes`. UJobs looks for the economy once when it starts; if your economy plugin loads *after* UJobs, restart after making the economy load first.
- Only positive `money` values pay. Negative values are ignored.
- A reward with `money: 0` pays nothing, of course.

## Placeholders do not show

- **PlaceholderAPI**: `/jobs info` must say `PlaceholderAPI hooked: yes`. Test with `/papi parse me %ujobs_player_level_hunter%`.
- Job ids that contain `_` do not work in `%ujobs_...%` placeholders, see [Placeholders](Placeholders). Use ids without underscores or the MiniPlaceholders versions.
- `%ujobs_player_...%` only resolves for **online** players.
- **MiniPlaceholders**: use the tag with `:` arguments, e.g. `<ujobs_leaderboard_displayname:weekly:1>`, and check that your hologram/chat plugin really parses MiniPlaceholders tags in that text.
- A tag that still shows up unchanged means the placeholder returned nothing: check the job id and the position number (positions start at 1).

## Names look wrong or plain

- A name shown **once** in plain form, then correct, is normal: it was not cached yet (see [Player Display Names](Player-Display-Names#is-it-slow)).
- If it **never** becomes formatted: check `player_displayname_format` (a broken format logs `Invalid player_displayname_format` and falls back to the plain name), and that SCChat/MiniPlaceholders are installed if the format uses their tags.
- The format is read at startup and on `/jobs reload`.
- A `?` instead of a name means the position is empty, or the player was never seen by the server.

## The leaderboard is wrong or empty

- It only contains players who **leveled up** since the leaderboard exists, or who were on it before. Level-0 players are not ranked.
- Deleting `leaderboard.yml` loses the ranking of offline players until they level up again. See [Leaderboards](Leaderboards#leaderboardyml).
- After a database migration it fills up as players come back.
- The log says `Leaderboard validation: Removed player with unknown name/never joined` when entries of unknown players are cleaned.

## Database problems

- *"Database libraries are missing from classpath. Falling back to pdc storage."* The server could not download the JDBC drivers. Check the server's internet access, then restart.
- *"Failed to initialize storage backend ..., falling back to pdc"* The database could not be reached (host, port, name, password, firewall, SSL). The error above that line says why. While in fallback, progress is saved in the player files and the database backend is retried at the next restart.
- `/jobs info` shows the configured and the **active** storage, so you can see if a fallback happened.

## Changes in the config have no effect

`/jobs reload` re-reads `config.yml` and `jobs.yml`. These need a **restart**:

- the `storage` section,
- `command.*` (name, aliases, permission),
- `leaderboard.calculate_top`.

Also remember: UJobs never rewrites your config. Options added in a newer version are not in your old file; see the defaults in [Configuration](Configuration).

## Still stuck?

Open an issue on [GitHub](https://github.com/UsainSrht/UJobs/issues) with your UJobs and server version, the output of `/jobs info`, and the relevant part of the log.
