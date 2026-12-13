# Configuration (`config.yml`)

This page lists every option of `plugins/UJobs/config.yml`. Jobs are configured separately in [`jobs.yml`](Jobs-File).

- Almost all text uses **[MiniMessage](https://docs.advntr.dev/minimessage/format.html)**: `<red>`, `<gradient:#ff0000:#0000ff>`, `<hover:...>`, `<click:...>`...
- After editing run `/jobs reload`. Options that need a restart are marked **(restart)**.
- Tags like `<job>` or `<level>` are *placeholders filled in by UJobs* and only exist where this page says so.

## General

```yaml
progress_bossbars: true
```
Master switch for the `+xp` boss bar shown while players earn XP. Players can still switch their own off (`/jobs bossbar` or the GUI button) when this is `true`. When `false` nobody sees it.

### ignored_gamemodes
```yaml
ignored_gamemodes:
  - SPECTATOR
  #- CREATIVE
```
Players in these gamemodes earn nothing. Valid values: `SURVIVAL`, `CREATIVE`, `ADVENTURE`, `SPECTATOR`. Add `CREATIVE` to stop creative-mode farming.

```yaml
silktouch_blacklist:
  - DIAMOND_ORE
  - DEEPSLATE_DIAMOND_ORE
```
Blocks that do **not** count for the `break` action when mined with a Silk Touch tool, so nobody can mine the same ore again and again. Use material names (see the [Material list](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html)).

```yaml
symbols:
  money: '$'
  exp: xp
```
Text shown after money / XP amounts in GUIs and boss bars (`<symbol_money>`, `<symbol_exp>`...).

## Player display names

```yaml
player_displayname_format: "<displayname>"
player_displayname_cache_seconds: 30
```
How players are written everywhere (GUIs, chat announcements, placeholders, holograms), including offline players. Full guide: [Player Display Names](Player-Display-Names).

## Storage **(restart)**

```yaml
storage:
  type: pdc            # pdc, sqlite, mysql, postgresql
  pdc_fallback: true
  sqlite:
    file: "storage/ujobs.db"
  mysql:       { host: "localhost", port: 3306, database: "ujobs", username: "root", password: "", ssl: false }
  postgresql:  { host: "localhost", port: 5432, database: "ujobs", username: "postgres", password: "", ssl: false }
  pool:
    maximum_pool_size: 10
    minimum_idle: 2
    connection_timeout_ms: 10000
    max_lifetime_ms: 1800000
    idle_timeout_ms: 600000
    keepalive_time_ms: 0
```
Explained on the [Storage](Storage) page. `pool` tunes the HikariCP connection pool of the database backends and can normally be left alone.

## Leaderboard

```yaml
leaderboard:
  calculate_top: 100     # (restart) how many players are ranked per job
  list_in_lore: 10       # how many positions the leaderboard GUI item lists
  gui: ...
```
- `calculate_top`: only this many players per job are ranked. Players below the cut have no position (the GUIs show `100+` / `+100`). Bigger values cost a little more memory and a longer `leaderboard.yml`. **Changing it needs a restart.**
- `list_in_lore`: how many `<N_...>` lines the Leaderboard GUI can show (see below). Raise it together with the number of lines in the lore.

More in [Leaderboards](Leaderboards).

## GUIs

There are three screens, each with its own section, and they all use the same structure:

| Section | Screen | Items per job |
|---|---|---|
| `gui:` | Main (`/jobs`) | your own progress |
| `leaderboard.gui:` | Leaderboard | the top list |
| `expinfo:` / `expinfo.gui:` | Info | what each action pays |

```yaml
gui:
  title: "<gradient:#FF4600:#e93442>Stats ..."
  blank_material: ORANGE_STAINED_GLASS_PANE   # filler; remove, "" or AIR for no filler
  jobitem:
    name: "<job>"
    lore:
      - " <exp>/<next_exp> "
      - ...
  bossbar_toggle:
    enabled:  { material: LIME_DYE, name: "...", lore: [...] }
    disabled: { material: GRAY_DYE, name: "...", lore: [...] }
  navigation:               # the two arrows, shared by all three screens
    left:  { material: ARROW, name: "<yellow><-" }
    right: { material: ARROW, name: "<yellow>->" }
```
The item icon of every job is the `icon` of the job in `jobs.yml`. Jobs are laid out in the middle of the inventory, 7 per row; the inventory grows with the number of jobs.

> `gui_remove_empty_lines` and `gui.change_page_cooldown` exist in the default file but are **not read by the current version**. `messages.page_turn` is not used either.

### Placeholders for GUI text

**Main GUI** (`gui.jobitem.name` / `lore`):

| Tag | Value |
|---|---|
| `<job>` | The job's display name (with its colors) |
| `<level>`, `<next_level>` | Current level, level + 1 |
| `<exp>`, `<next_exp>` | XP now, XP needed to level up |
| `<progress>` | A progress bar made of `\|` characters |
| `<total_money>` | Total money earned in this job |
| `<position>` | Leaderboard position (`100+` when not ranked) |
| `<money_symbol>`, `<exp_symbol>` | The `symbols:` values |
| `<primary>`, `<secondary>` | The **first** and **last** color of the job name. Use them as color tags: `<primary>text`. They make GUIs match each job's theme automatically. |

**Leaderboard GUI** (`leaderboard.gui.jobitem`):

| Tag | Value |
|---|---|
| `<job>`, `<primary>`, `<secondary>` | As above |
| `<N_position>`, `<N_displayname>`, `<N_level>` | For `N` = 1 .. `list_in_lore`: the position number, the player's [display name](Player-Display-Names) and level of the N-th line of the **visible window** |
| `<min>`, `<max>` | First and last position currently shown (changes while scrolling) |
| `<position>`, `<level>`, `<exp>` | The **viewer's** own rank, level and XP in the job |

**Info GUI** (`expinfo.gui.jobitem`, list length `expinfo.list_in_lore`):

| Tag | Value |
|---|---|
| `<job>`, `<primary>`, `<secondary>` | As above |
| `<N_action_value>` | A readable line such as "Kill Zombie" (built from the `actions:` texts below) |
| `<N_exp>`, `<N_money>` | Reward of the N-th line |
| `<symbol_exp>`, `<symbol_money>`, `<min>`, `<max>` | Symbols and the scrolled window |

Item names get italic turned off automatically. Lines past the end of a list show `?`.

## Messages

```yaml
messages:
  reload: "<green>reloaded!"
  bossbar_enabled: "..."
  bossbar_disabled: "..."
  bossbar_get: "..."
  bossbar_set_other: "..."
  leaderboard_take_lead: { chat: "...", sound: entity.ravager.celebrate }
  ...
```

Each message can be a plain string **or** a section combining any of:

```yaml
some_message:
  chat: "one line"             # a string or a list of strings, one chat message per line
  action_bar: "<gold>text"
  title:
    title: "<red>Big"
    subtitle: "small"
    fade_in: 10                # ticks, defaults 10 / 70 / 20
    stay: 70
    fade_out: 20
  sound: entity.player.levelup  # see below
```
`title` also accepts a single string (title only) or a two-item list `[title, subtitle]`.

**Sounds** can be written as a key (`entity.player.levelup`), a comma string `key,volume,pitch,seed,source` (`entity.player.levelup,1,2`), a list of those, or a section with `name`, `volume`, `pitch`, `seed`, `source`.

| Message | Sent when | Tags |
|---|---|---|
| `reload` | after `/jobs reload` | none |
| `bossbar_enabled`, `bossbar_disabled` | you toggle your XP boss bar | none |
| `bossbar_get`, `bossbar_set_other` | admin `bossbar get` / `set` | `<player>` (name), `<displayname>`, `<state>` (`enabled`/`disabled`) |
| `leaderboard_take_someones_position` | **to the player** who passed someone | `<displayname>`, `<name>`, `<level>`, `<position>`, `<job>`, `<opponent_displayname>`, `<opponent_name>`, `<primary>`, `<secondary>` |
| `leaderboard_your_position_taken` | **to the player** who was passed (if online) | same |
| `leaderboard_take_lead` | **broadcast** when someone takes 1st place from another player | same |
| `leaderboard_get_in_top_10` | **broadcast** when someone reaches 10th place | same |

A message that is missing from the file is simply not sent. Details of when announcements fire: [Leaderboards](Leaderboards#announcements).

## Action texts

```yaml
actions:
  kill: "<gray>Kill</gray> <value>"
  break: "<gray>Break</gray> <value>"
  enchant: "<gray>Apply <value> enchant</gray>"
  ...
```
How an action is described in the Info GUI. `<value>` is replaced by the target: an entity name, an item/block name, or a *special value* (below). Add a line with the action's name for each custom action you use (addons can also ship their own default). Actions without a line show a generic `<action> <value>`.

## Special values

```yaml
special_values:
  1: "1 Level"
  win: "Full Village Raid"
  desert_pyramid: "Desert Temple"
  village/village_armorer: "Armorer Villager"
```
Pretty names for the targets of the **special** actions (`enchant`, `generate_loot`, `raid`) in the Info GUI. The key is the exact value used in `jobs.yml`. A value without an entry is shown as typed.

## Quick recipes

**A "no creative" server**
```yaml
ignored_gamemodes: [SPECTATOR, CREATIVE]
```

**Turn the XP boss bars off for everyone**
```yaml
progress_bossbars: false
```

**Only members of a rank can use the menu**
```yaml
command:
  permission: "ujobs.command"
```
