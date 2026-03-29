# Commands and Permissions

## Main Command
- `/jobs` or `/job`, `/ujob`, `/ujobs`, `/skill`
- **Permission:** Configured under `config.yml` (default `permission` is empty or `ujobs.command`)
- **Description:** Opens the main Jobs GUI menu to view your progression, global stats, leaderboards, and detailed skill breakdowns.

## Admin Commands
Admin subcommands are prefixed with the main command (e.g., `/ujobs <subcommand>`) and check for respective permissions.

| Command | Permission | Description |
|---|---|---|
| `/ujobs reload` | `ujobs.admin.reload` | Reloads all backend configuration from `config.yml` and `jobs.yml`. Evaluates changes globally. |
| `/ujobs info` | `ujobs.admin.info` | Displays active database connections, cached data count, loaded jobs, hooks (Vault, PlaceholderAPI, etc.), and server diagnostics. |
| `/ujobs addexp <player> <job> <amount>` | `ujobs.admin.addexp` | Forcibly awards a specific amount of job XP to a target player. |
| `/ujobs setlevel <player> <job> <level>` | `ujobs.admin.setlevel` | Forcibly sets a player's job index to a specific level, bypassing the `level_equation`. |

## Examples
- `/ujobs addexp UsainSrht hunter 5000`
- `/ujobs setlevel Notch farmer 100`
