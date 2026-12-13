# Commands and Permissions

## Main command

The command is `/jobs` by default, with the aliases `/job`, `/ujob`, `/ujobs`, `/skill` and `/skills`. Name, aliases, description and permission come from the `command:` section of `config.yml`. **Changing them needs a server restart** (commands are registered once at startup).

```yaml
command:
  name: "jobs"
  #permission: "ujobs.command"   # omit it and everyone can use the command
  description: "main command for Jobs"
  aliases: [job, ujob, ujobs, skill, skills]
```

If you set `command.permission`, players without it neither see nor can run any `/jobs` command, including `/jobs bossbar`.

Everything below is written as `/jobs`, use whichever alias you like.

## Player commands

| Command | Permission | What it does |
|---|---|---|
| `/jobs` | `command.permission` if you set one, otherwise nobody needs one | Opens the main GUI. Only works for players, the console does nothing. |
| `/jobs bossbar` | same as above | Toggles your own `+xp` boss bar (the same as the button in the GUI). The choice is saved. |

## Admin commands

`<player>` must be an **online** player (name or selector such as `@p`; if a selector matches several players only the first one is used). `<job>` is a job id from `jobs.yml` and tab-completes.

| Command | Permission | What it does |
|---|---|---|
| `/jobs reload` | `ujobs.admin.reload` | Re-reads `config.yml` and `jobs.yml`, rebuilds the jobs (addon-registered jobs and rewards are re-applied) and the display name cache. |
| `/jobs info` | `ujobs.admin.info` | Prints version, configured and active storage, cached players, loaded jobs and whether Vault / PlaceholderAPI / Folia were detected. |
| `/jobs addexp <player> <job> <amount>` | `ujobs.admin.addexp` | Gives the player XP in the job, as if they earned it. Levels up when it is enough, fires [`PlayerJobExpGainEvent`](Developer-API#events), shows the boss bar. No money is given. `amount` is a number `>= 0`. |
| `/jobs setlevel <player> <job> <level>` | `ujobs.admin.setlevel` | Sets the player's level in the job and **resets the XP of that level to 0**. Does not run level-up commands/messages. The leaderboard is updated. `level` is a whole number `>= 0`. |
| `/jobs bossbar get <player>` | `ujobs.admin.bossbar` | Shows whether the player's XP boss bar is enabled. |
| `/jobs bossbar set <player> <true\|false>` | `ujobs.admin.bossbar` | Turns the XP boss bar of a player on or off. |

Examples:

```
/jobs addexp Notch hunter 5000
/jobs setlevel Notch farmer 30
/jobs bossbar set Notch false
```

> `addexp` and `setlevel` only work on online players because their data has to be loaded. For offline players use the [API](Developer-API) or edit the database.

## Permission nodes

UJobs does not register its permission nodes, so by default **only operators** have the admin nodes. Grant them with your permissions plugin (LuckPerms etc.):

| Node | Used for |
|---|---|
| `ujobs.admin.reload` | `/jobs reload` |
| `ujobs.admin.info` | `/jobs info` |
| `ujobs.admin.addexp` | `/jobs addexp` |
| `ujobs.admin.setlevel` | `/jobs setlevel` |
| `ujobs.admin.bossbar` | `/jobs bossbar get` / `set` |
| *(whatever you set in `command.permission`)* | Using `/jobs` at all (optional) |

There is deliberately **no permission to earn XP**: everybody who can play earns. To stop certain players from earning, use [`ignored_gamemodes`](Configuration#ignored_gamemodes) or the [API](Developer-API) (cancel `PlayerJobExpGainEvent`).

## The GUIs

`/jobs` opens a menu with one item per job. The three screens are connected:

| Screen | Shows | Move to |
|---|---|---|
| **Main** | Your level, XP progress bar, leaderboard position and total money per job. A button toggles your XP boss bar. | **Left click** a job: Leaderboard. **Right click** a job: Info. |
| **Leaderboard** | Top players of each job. | Left arrow: Main. Right arrow: Info. |
| **Info** | What every action pays in each job. | Left arrow: Leaderboard. Right arrow: Main. |

In the Leaderboard and Info screens click a job item to scroll its list: **left click** moves down by 1, **right click** up by 1, hold **shift** to move by 5.

Everything in the menus is cosmetic and configurable, see [Configuration](Configuration#guis).
