# Jobs Configuration (`jobs.yml`)

The `jobs.yml` file is the heart of **UJobs**. Here you define each job, how players earn experience and money, level equations, progression rewards, and actions.

## Job Example: Hunter
Here is a very straightforward example of a basic job.

```yaml
jobs:
  hunter:
    name: "<gradient:#FF0000:#A20000>Hunter"
    icon: NETHERITE_SWORD
    bossbar:
      title: "<yellow><level> <gray>level <job> <gradient:#6D6666:#938B8B:#777676>+<gained_exp><symbol_exp> <exp>/<next_exp>"
      levelup: "<gradient:#5DFF00:#E8FF00:{phase}>You have reached <bold><level></bold>. level in <job> skill."
      overlay: NOTCHED_10
      color: RED
    
    # Executes automatically when the player reaches a new level.
    # Supported variables: <player> (name), <level> (new level)
    # math equations available
    levelup_commands:
      - "money give <player> <level>*10"
      
    # Sends a sound, actionbar, chat or title upon level up
    levelup_message:
      sound: entity.player.levelup
      
    # The algebraic equation evaluated at level up to determine the XP requirement for the NEXT level
    level_equation: "<next_level>*<next_level>*5"
    
    # Actions for gaining experience and money.
    actions:
      kill:
        zombie:
          exp: 2
          money: 0.1
        skeleton:
          exp: 2
          money: 0.1
        elder_guardian:
          exp: 20
          money: 5
```

## Supported Actions

The `actions` node inside a job definition tells UJobs exactly what an action means. It evaluates actions from `listeners/job_actions`. Valid groups:

### Entity Actions
- `kill`
- `breed`
- `tame`

### Material / Block / Inventory
- `break` (Block Break)
- `place` (Block Place)
- `fish`
- `anvil_merge`
- `craft`
- `trade`
- `harvest` (Crops)
- `smelt`
- `tree_fall` (Requires Songoda's UltimateTimber or [UTimber](https://modrinth.com/plugin/utimber) hook)

### Special
- `enchant`
- `generate_loot`
- `raid`

### Important Rules
- You can combine multiple actions within a single job.
- You can award `exp` and `money` to items or block variants dynamically.
- Support negative XP or money penalties (just use a negative number, e.g., `money: -10`).
