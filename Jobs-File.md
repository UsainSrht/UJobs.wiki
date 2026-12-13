# Jobs (`jobs.yml`)

`plugins/UJobs/jobs.yml` defines the jobs: how they look, how fast players level, what they get on level up, and **which actions pay how much**. The default file ships 13 jobs (hunter, miner, farmer, husbandry, fisher, witcher, lumberjack, digger, gladiator, guardian, producer, trader, traveler) that you can edit, delete or extend. Apply changes with `/jobs reload`.

## Anatomy of a job

```yaml
jobs:
  hunter:                                   # the job id (see "Job ids" below)
    name: "<gradient:#FF0000:#A20000>Hunter"
    icon: NETHERITE_SWORD
    level_equation: "<next_level>*<next_level>*5"
    bossbar:
      title: "<yellow><level> <gray>level <job> <gray>+<gained_exp><symbol_exp> <exp>/<next_exp>"
      levelup: "<gradient:#5DFF00:#E8FF00:{phase}>You have reached <bold><level></bold>. level in <job> skill."
      overlay: NOTCHED_10
      color: RED
    levelup_commands:
      - "money give <player> <level>*10"
    levelup_message:
      chat: "<green>Congratulations <player>, <level>!"
      sound: entity.player.levelup
    actions:
      kill:
        zombie:
          exp: 2
          money: 0.1
        elder_guardian:
          exp: 20
          money: 5
```

| Key | Required | Meaning |
|---|---|---|
| *(id)* | yes | The key under `jobs:`. See [Job ids](#job-ids). |
| `name` | no (defaults to the id) | MiniMessage display name. **The first and last color of the name become the job's `<primary>` / `<secondary>` colors** in GUIs and messages, so use a gradient or two colors for a themed look. |
| `icon` | no (`STONE`) | Material shown in the GUIs. An unknown material logs a warning and uses `STONE`. |
| `level_equation` | no | XP needed for the next level, see [Levels](#levels-and-the-level-equation). |
| `bossbar` | no | The `+xp` boss bar, see [Boss bar](#boss-bar). |
| `levelup_commands` | no | Console commands on level up. |
| `levelup_message` | no | What the player sees on level up. |
| `actions` | no | What earns XP and money. A job without actions can still be used through the [API](Developer-API). |

If a job fails to load (broken YAML structure) the plugin logs `Failed to load job: <id>` and the other jobs still load.

### Job ids

The id is what you type in commands and what is used as the storage key. Use **lowercase letters, digits and `. _ - /`**. Anything else is not a valid storage key and the job's progress **would not be saved**.

> **Tip:** avoid `_` in ids you want to use in PlaceholderAPI placeholders (`%ujobs_player_level_<job>%`), because PlaceholderAPI splits on underscores. Ids with `_` work everywhere else, and in [MiniPlaceholders](Placeholders#miniplaceholders) too. `weekly` is reserved as a placeholder keyword.

Removing a job from the file hides it (GUI, earning, placeholders) but **keeps** all player progress and leaderboard entries. If you add the id back later everything is restored.

The order of jobs in the GUIs is not guaranteed to follow the order in the file. The GUIs are laid out for up to 21 jobs (rows of 7).

## Levels and the level equation

Everyone starts at **level 0**. `level_equation` gives the XP needed to go from the *current* level to the next one:

| Tag | Value |
|---|---|
| `<level>` | the player's current level |
| `<next_level>` | current level + 1 |

Supported math: `+ - * / ^`, parentheses, `sqrt()`, `sin()`, `cos()`, `tan()` (degrees). The result is rounded down to a whole number.

| Equation | Level 0→1 | 1→2 | 9→10 | Feels like |
|---|---|---|---|---|
| `<next_level>*<next_level>*5` (default) | 5 | 20 | 500 | steady |
| `100+<level>*50` | 100 | 150 | 550 | linear |
| `10*1.5^<level>` | 10 | 15 | 384 | exponential |
| `sqrt(<next_level>)*200` | 200 | 282 | 632 | very flat |

Leftover XP carries over to the next level. If the equation cannot be evaluated UJobs falls back to `(level+1)² × 5`. There is no level cap.

## Boss bar

Shown for 3 seconds each time XP is earned (if both `progress_bossbars` and the player's own setting allow it). It fills as the player nears the next level.

| Key | Default | Notes |
|---|---|---|
| `title` | yellow level + job + gain | Tags: `<level>`, `<job>`, `<gained_exp>`, `<exp>`, `<next_exp>`, `<symbol_exp>` |
| `levelup` | green gradient message | Shown for 3 seconds on level up. Tags: `<job>`, `<level>`, and `{phase}` which UJobs replaces with a new random number each tick, so `<gradient:#5DFF00:#E8FF00:{phase}>` **animates** the gradient. |
| `color` | `BLUE` | `PINK`, `BLUE`, `RED`, `GREEN`, `YELLOW`, `PURPLE`, `WHITE` |
| `overlay` | `NOTCHED_10` | `PROGRESS`, `NOTCHED_6`, `NOTCHED_10`, `NOTCHED_12`, `NOTCHED_20` |

An unknown `color` / `overlay` silently falls back to the default.

## Level-up rewards

### `levelup_commands`

Run by the **console** each time the player levels up.

- `<player>` is the player's name, `<level>` the new level.
- **Math is evaluated**: any arithmetic such as `<level>*10` or `(<level>+1)*2.5` is calculated before the command runs, so rewards can scale with the level. Whole results are written without `.0`.
- Write commands without the leading `/`.

```yaml
levelup_commands:
  - "eco give <player> <level>*100"
  - "give <player> diamond 1"
```

### `levelup_message`

A plain string (sent in chat) or a section with `chat`, `action_bar`, `title`, `sound`, exactly like the [messages in config.yml](Configuration#messages). Tags: `<player>`, `<displayname>`, `<level>`.

```yaml
levelup_message:
  title:
    title: "<gold>Level up!"
    subtitle: "<gray>Level <level>"
  chat: ["<displayname> <gray>reached level <yellow><level>"]
  sound: [entity.player.levelup, "entity.experience_orb.pickup,1,2"]
```

## Actions

```yaml
actions:
  <action>:
    <target>:
      exp: <number>
      money: <number>
```

- `<action>` is one of the [actions below](#built-in-actions). An unknown name is accepted as a *custom action* that only an addon plugin can trigger.
- `<target>` is what the action happened to. Matching is **case-insensitive**: `ZOMBIE` and `zombie` are the same.
- Rewards are multiplied by the amount: crafting 4 planks pays `4 × exp`.
- If several jobs list the same action and target, **all of them pay** (that is how one kill can level a hunter and a gladiator).
- Players in an [ignored gamemode](Configuration#ignored_gamemodes), and players whose data is not loaded yet, earn nothing.
- `exp` can be negative, which lowers the *current* XP of the level (it can go below 0, but never removes a level). **`money` only pays when it is positive**: a negative `money` is ignored, there are no money penalties. Money needs Vault and an economy; without them it is skipped.

### Built-in actions

| Action | Target (the `<target>` key) | Counts when |
|---|---|---|
| `kill` | entity type: `zombie`, `ender_dragon`, `cow`... | the player's own **melee hit** kills it. Kills with arrows, tridents or other projectiles are not counted by the current version. |
| `breed` | entity type of the baby: `cow`, `sheep`... | the player breeds two animals. |
| `tame` | entity type: `wolf`, `cat`, `horse`... | the player tames it. |
| `break` | block material: `stone`, `diamond_ore`... | the player breaks it. **Ageable blocks have their growth stage appended**: fully grown wheat is `wheat7`, a seedling `wheat0`, beetroot `beetroots3`, nether wart `nether_wart3`, sugar cane `sugar_cane0`... With [UTimber](https://modrinth.com/plugin/utimber), every log of a felled tree counts as a `break` of its log type. Blocks in `silktouch_blacklist` are skipped for Silk Touch tools. |
| `place` | block material, same format as `break` (`wheat0` when planting) | the player places it. |
| `fish` | the caught item: `cod`, `salmon`, `enchanted_book`... | the player reels in an item. |
| `craft` | the crafted item: `bread`, `iron_pickaxe`... | the player takes the result of a crafting recipe. Shift-clicking counts the number of items that actually fit in the inventory. |
| `smelt` | the smelted item: `iron_ingot`... | the player takes it out of a furnace, smoker or blast furnace. Counted per item taken. |
| `harvest` | the harvested item: `sweet_berries`, `glow_berries`... | the player harvests a block without breaking it (berry bushes, cave vines). Counted per item. |
| `trade` | an item of the trade: `emerald`, `bread`... | the player completes a villager trade. **Both** the result item and the first ingredient of the trade are looked up, so a trade of emeralds for bread can pay for `bread` *and* `emerald`. |
| `enchant` | the XP level cost: `1` ... `30` | the player enchants an item at an enchanting table. The target is the level cost of the option they picked (1 to 30). |
| `generate_loot` | loot table key without `chests/`: `desert_pyramid`, `simple_dungeon`, `village/village_armorer`, `trial_chambers/reward` | the player opens a structure chest for the first time (the moment its loot is generated). Names for the GUI are in `special_values` of `config.yml`. |
| `raid` | `win` or `wave` | for every player who took part: `win` when the raid **finishes** (UJobs does not check whether it was won), `wave` each time a new wave spawns. |
| `anvil_merge` | *(planned)* | **Not functional in the current version**: the action is accepted in the file but nothing triggers it yet. |

> Targets are the **Bukkit enum names** in lowercase. Use [EntityType](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/EntityType.html) for entities and [Material](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html) for blocks and items. A target that is not valid is never matched, so a typo simply never pays.

### Examples

```yaml
actions:
  break:
    diamond_ore:      { exp: 8, money: 2 }
    deepslate_diamond_ore: { exp: 8, money: 2 }
  kill:
    wither:           { exp: 50, money: 5 }
  generate_loot:
    ancient_city:     { exp: 20, money: 15 }
```
(The one-line `{ exp: 8, money: 2 }` form is ordinary YAML and works the same as the multi-line form.)

A farmer that pays for planting seeds **and** for harvesting mature crops, but not for breaking seedlings:
```yaml
farmer:
  actions:
    break:
      wheat7:   { exp: 1, money: 0.01 }    # fully grown only
    place:
      wheat0:   { exp: 0.2 }               # planting
```

## Creating a new job step by step

1. Copy a job block in `jobs.yml`, give it a new id (`jobs: > mymine:`).
2. Set `name`, `icon`, and a `level_equation`.
3. Add the actions you want it to reward, with `exp` and `money`.
4. `/jobs reload`. The job appears in the GUI immediately, players start at level 0, and it gets its own leaderboard.

## Addon jobs

Other plugins can register jobs and rewards through the [API](Developer-API). Those do not appear in `jobs.yml`. If an addon registers a job with the same id as one in your `jobs.yml`, the addon's version wins.
