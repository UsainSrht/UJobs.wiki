# Storage

UJobs saves, per player and per job: **level**, **XP** inside the level, and **total money earned**; plus one setting per player: whether their `+xp` boss bar is off.

Choose the backend in `config.yml` (a restart is needed to change it):

```yaml
storage:
  type: pdc          # pdc, sqlite, mysql, postgresql
  pdc_fallback: true
```

| Backend | Where | Choose it when |
|---|---|---|
| `pdc` (default) | Inside each player's own data file (`<world>/playerdata/<uuid>.dat`, key `ujobs:jobs_data`) | A single server. Nothing to set up and backs up with the world. |
| `sqlite` | `plugins/UJobs/storage/ujobs.db` (path is `storage.sqlite.file`) | A single server where you want a queryable database file. |
| `mysql` | an external MySQL server | Several servers that must share player progress. |
| `postgresql` | an external PostgreSQL server | Same as MySQL. |

The database drivers and HikariCP are downloaded from Maven Central the first time UJobs starts with a database backend selected (the server needs internet access then). If they are missing or the database cannot be reached at startup, UJobs logs a **severe** error and **falls back to `pdc`** so players do not lose progress.

## When data is loaded and saved

- A player's data is loaded when they join (with a database it is already requested during login, so it is ready when they arrive).
- It is saved when they quit, on every world save, and on shutdown.
- Database saves only write what changed, in the background. The main thread never waits for the database.
- Offline players' data is read on demand where needed (for example to validate the leaderboard).

## Database tables

Created automatically. Names are fixed.

`ujobs_player_jobs`: one row per player and job

| Column | Type | |
|---|---|---|
| `uuid` | `VARCHAR(36)` | player UUID, part of the primary key |
| `job_id` | `VARCHAR(128)` | job id, part of the primary key |
| `job_level` | `INT` | |
| `job_exp` | `DOUBLE PRECISION` | XP inside the current level |
| `total_money` | `DOUBLE PRECISION` | |

`ujobs_player_settings`: one row for each player who **turned their boss bar off** (`uuid`, `progress_bossbar_disabled`). No row means "on".

## Connection settings

```yaml
storage:
  mysql:
    host: "localhost"
    port: 3306
    database: "ujobs"     # must already exist, UJobs creates the tables only
    username: "root"
    password: ""
    ssl: false
  postgresql: { host: ..., port: 5432, database: ..., username: ..., password: ..., ssl: false }
  pool:                    # HikariCP, the defaults are fine for most servers
    maximum_pool_size: 10
    minimum_idle: 2
    connection_timeout_ms: 10000
    max_lifetime_ms: 1800000
    idle_timeout_ms: 600000
    keepalive_time_ms: 0
```

## `pdc_fallback` and migrating to a database

With `pdc_fallback: true` (default) a database backend works together with the player-file data:

- **Reading:** if a player has no database row, UJobs reads their old PDC data and writes it into the database.
- **Writing:** UJobs also keeps the PDC copy up to date whenever something changed (and whenever the database failed), so there is always a recent copy in the player file.

That makes switching from `pdc` to a database painless: set `type: mysql`, keep `pdc_fallback: true`, restart. **Players migrate automatically the next time they join.** There is no bulk conversion, so a player who never comes back simply stays in their file, which is also where their level is read from for the leaderboard check until they return.

Set `pdc_fallback: false` for a strict database-only setup (the player file is no longer read or written).

## Several servers (a network)

Use `mysql` or `postgresql` on every server, pointing at the same database. Things to know:

- Player progress follows the player between servers: it is saved when they leave a server and loaded when they join the next.
- `leaderboard.yml` is **not** shared. Each server ranks from its own file. See [Leaderboards](Leaderboards#leaderboardyml).
- Job ids and rewards must match on all servers for the numbers to make sense: copy `jobs.yml` to each server.
- Don't run two servers with the same database in a setup where one player can be online on both at once.

## Backups

- `pdc`: back up the worlds' `playerdata` folders (the main world is usually enough) and `leaderboard.yml`.
- `sqlite`: back up `storage/ujobs.db` and `leaderboard.yml`.
- `mysql` / `postgresql`: dump the two tables (or the schema) and keep `leaderboard.yml` of each server.
