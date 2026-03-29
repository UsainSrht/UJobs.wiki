# Placeholders

UJobs is fully integrated with **PlaceholderAPI** out-of-the-box. Any placeholder starting with `%ujobs_...%` is available internally if you run PlaceholderAPI.

## Job Placeholders

- `%ujobs_job_name_<job>%`: Evaluates the **Plain-Text** string name of the Job (e.g., *Hunter*)
- `%ujobs_job_displayname_<job>%`: Evaluates the **MiniMessage** string name of the Job (e.g., `<red>Hunter</red>`)
- `%ujobs_job_legacydisplayname_<job>%`: Evaluates the **Legacy Section** string name of the Job (e.g., `&cHunter`)

## Player Stats Placeholders

*Replace `<job>` with the exact identifier defined in your `jobs.yml`.*

- `%ujobs_player_level_<job>%`: A player's current absolute level (e.g., `5`).
- `%ujobs_player_exp_<job>%`: A player's current accumulated experience point in the job (e.g., `1260.8`).
- `%ujobs_player_position_<job>%`: The player's leaderboard position in a specific job globally (e.g., `12`).
- `%ujobs_player_totalmoney_<job>%`: Total sum of money a player has uniquely gained via this specific job in their playtime (e.g., `14179.5`).

## Leaderboard Placeholders

- `%ujobs_leaderboard_name_<job>_<position>%`: Translates to the exact active player's name at the queried leaderboard position. (e.g., `UsainSrht` if he is \#1)
- `%ujobs_leaderboard_level_<job>_<position>%`: Calculates the current level of the player residing at that global leaderboard position. (e.g., `31`)
