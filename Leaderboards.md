# Leaderboards

Every job has its own leaderboard. You see it in the Leaderboard GUI, in chat announcements, in [placeholders](Placeholders) (holograms, scoreboards), and through the [API](Developer-API).

## How ranking works

- Players are ranked by **level** in the job, highest first. XP inside a level does not matter.
- On a tie the player who **reached the level first** stays ahead. A player who reaches the same level later is placed below.
- Only the top `leaderboard.calculate_top` players (default 100) are ranked. Everybody else has no position (the GUI shows `100+`). Players enter the list when they level up high enough.
- The leaderboard updates **live** at the moment of a level up (and after `/jobs setlevel`).
- Positions shown to players start at **1**. (In the API, positions are 0-based, see [Developer API](Developer-API#leaderboard).)

Offline players stay on the leaderboard with the level they had when they left.

## The weekly job

`weekly` is a special job id that always points to **the job of the current week**. The featured job changes automatically every calendar week, cycling through all loaded jobs.

It is only a pointer: the weekly job's leaderboard is that job's normal, all-time leaderboard (nothing is reset each week). You can use `weekly` instead of a job id in the [placeholders](Placeholders), so a hologram always shows this week's featured job without you editing anything:

```
%ujobs_leaderboard_displayname_weekly_1%     (PlaceholderAPI)
<ujobs_leaderboard_displayname:weekly:1>      (MiniPlaceholders)
```

The weekly job's name: `%ujobs_weekly_job_displayname%`. Which job comes in which week depends on how many jobs are loaded and their internal order, so adding or removing a job shifts the schedule.

## Announcements

When a player's level up improves their rank, UJobs sends the [messages](Configuration#messages) below. Nothing is sent when the position does not improve.

| Message | Who gets it | When |
|---|---|---|
| `leaderboard_take_someones_position` | the player who overtook | they pushed another player down |
| `leaderboard_your_position_taken` | the player who was overtaken (if online) | same moment |
| `leaderboard_take_lead` | everyone | a player takes **1st place** from another player |
| `leaderboard_get_in_top_10` | everyone | a player reaches **10th place** |

The names in these messages use the [player display name format](Player-Display-Names). UJobs waits (briefly, asynchronously) until the names are loaded before sending, so offline opponents are shown correctly too. Delete a message from `config.yml` to turn that announcement off.

## `leaderboard.yml`

The ranking is saved to `plugins/UJobs/leaderboard.yml`:

```yaml
leaderboard:
  hunter:
    069a79f4-44e9-4726-a5be-fca90e38aaf5:
      position: 0
      level: 31
```

- It is **generated and rewritten by the plugin** (saved after changes, on world saves, and on shutdown). Don't edit it while the server runs.
- It is **per server**. On a network with a shared database, every server keeps its own leaderboard file, so leaderboards are not network-wide.
- If you delete it, the ranking restarts from the data of players who are online. Offline players reappear when they next level up. Keep it in your backups.
- Entries of jobs that are currently missing (an addon that is not installed right now) are kept untouched and come back when the job returns.

## Self-repair at startup

At every start UJobs checks the saved leaderboard in the background:

- Entries of players the server never knew (unknown UUIDs) are removed (a warning is logged per player).
- With a database backend the levels are compared with the database and corrected.
- With the PDC backend the saved levels are trusted, because offline players' data cannot be read from the player files at runtime.

## Reading the leaderboard from other plugins

Use [placeholders](Placeholders) for text or the [API](Developer-API#leaderboard) for code. There is also the cancellable `PlayerJobLeaderboardUpdateEvent`, fired before a ranking change is applied.
