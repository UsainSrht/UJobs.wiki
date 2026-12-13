# Developer API

Other plugins can **add jobs, actions and rewards**, change existing jobs, award XP, read player data and leaderboards, and react to events. UJobs works the same with or without addons, and an addon can come and go freely.

Everything in the packages `me.usainsrht.ujobs.api` (`UJobsAPI`, the events) and `me.usainsrht.ujobs.models` (`Job`, `Action`, `PlayerJobData`...) is meant for use by other plugins. Other classes are internal and may change.

## Setup

### Depend on UJobs

UJobs is not on a public Maven repository. Build it (`mvn install` puts it into your local repository) or use the jar directly, and mark it `provided` / `compileOnly`, since the server provides the real plugin:

```xml
<dependency>
    <groupId>me.usainsrht</groupId>
    <artifactId>UJobs</artifactId>
    <version>1.2.0</version>
    <scope>provided</scope>
</dependency>
```

### Load order

Your plugin must load **after** UJobs. In a Paper plugin (`paper-plugin.yml`):

```yaml
dependencies:
  server:
    UJobs:
      load: BEFORE
      required: true      # or false, and check "is UJobs enabled?" before touching the API
```

(With a classic `plugin.yml` use `depend: [UJobs]` or `softdepend: [UJobs]`.)

### Get the API

```java
UJobsAPI api = UJobsAPI.get();   // only valid while UJobs is enabled
```

## Quick start: an addon

```java
public final class MyAddon extends JavaPlugin implements Listener {

    private Action harvest;

    @Override
    public void onEnable() {
        UJobsAPI api = UJobsAPI.get();

        // 1. a new job. It is shown as long as THIS plugin is enabled.
        Job miner = Job.builder()
                .id("my_miner")                                  // see "Job ids" below
                .name(Component.text("Crystal Miner", NamedTextColor.AQUA))
                .icon(Material.AMETHYST_SHARD)
                .levelEquation("<next_level>*<next_level>*8")
                .build();
        api.registerJob(this, miner);

        // 2. your own action type, with the line the Info GUI shows
        harvest = Action.custom("my_harvest", "<gray>Harvest</gray> <value>");
        api.registerAction(harvest);

        // 3. what it pays
        api.addActionToJob(this, "my_miner", harvest, "crystal", new Job.ActionReward(2.5, 1.0)); // exp, money

        // 4. add a reward to an existing job (from jobs.yml or another addon)
        api.addActionToJob(this, "farmer", harvest, "carrot", new Job.ActionReward(1, 0));

        // 5. change an existing job (must be idempotent, see below)
        api.modifyJob(this, "farmer", job -> job.setLevelEquation("<next_level>*<next_level>*8"));

        getServer().getPluginManager().registerEvents(this, this);
    }

    // 6. fire your action from your own listeners
    @EventHandler
    public void onCrystal(CrystalHarvestEvent e) {
        UJobsAPI.get().processAction(e.getPlayer(), harvest, "crystal", 1);
    }
}
```

`processAction(player, action, value, amount)` pays **every job** that has that action and value, exactly like a built-in action: the reward is multiplied by `amount`, ignored gamemodes are respected, events are fired, boss bars shown, levels and leaderboards updated.

## What happens when an addon is not there

- Jobs it registered are **hidden**: not in the GUI, not earning, no placeholders. Rewards and modifications it added to other jobs are removed.
- Player **progress, money totals and leaderboard entries of its jobs are kept** in storage and `leaderboard.yml`, and come back untouched whenever the addon registers its jobs again, even much later.
- Everything is re-applied after `/jobs reload`.
- If the addon plugin is disabled at runtime, its contributions are removed right then.
- The "owner" is the `Plugin` you pass. The overloads without a `Plugin` guess the calling plugin from the call stack; pass `this` explicitly to be safe.
- A job from `jobs.yml` is never deleted by an addon. If an addon registers a job with the **same id** as a `jobs.yml` job, the addon's version is used. Removing, via the API, an action that is defined in `jobs.yml` only lasts until the next reload.

### Job ids

Only **lowercase letters, digits and `. _ - /`** (the id is a storage key). Anything else is refused with a warning and the job is not registered. If your id contains `_`, PlaceholderAPI placeholders cannot address it, see [Placeholders](Placeholders).

### Modifiers must be idempotent

`modifyJob` re-runs on every reload (and whenever jobs are rebuilt). Write it so running it twice gives the same result: **set** values (`job.setLevelEquation(...)`), don't append to or multiply them.

## `UJobsAPI` reference

### Jobs

| Method | |
|---|---|
| `Collection<Job> getJobs()` | all currently active jobs |
| `Job getJob(String id)`, `Optional<Job> findJob(String id)`, `boolean hasJob(String id)` | lookup by id (exact, case sensitive) |
| `Job registerJob(Plugin owner, Job job)` / `registerJob(Job job)` | adds a job; `null` if the id is invalid or a listener cancelled `JobRegisterEvent` |
| `boolean unregisterJob(String id)` | removes it (cancellable via `JobUnregisterEvent`); an id that also exists in `jobs.yml` reverts to that version |
| `void modifyJob(Plugin owner, String id, Consumer<Job> modifier)` | see above. The job does not have to exist yet. |

### Actions

| Method | |
|---|---|
| `Action registerAction(Action action)` | registers an action type |
| `Action getAction(String name)`, `Collection<Action> getRegisteredActions()` | lookup |
| `void addActionToJob(Plugin owner, String jobId, Action action, String value, Job.ActionReward reward)` | a reward for `value` (stored in lower case). Replaces an existing one for the same action and value. The job does not have to exist yet. |
| `boolean removeActionFromJob(String jobId, Action action, String value)` | |
| `void processAction(Player player, Action action, String value, int amount)` | pays all jobs that have it |
| `void processAction(Player player, Action action, String value, Job job, int amount)` | pays one job |

Creating actions: `Action.of("name")` / `Action.custom("name")` return the registered action of that name, creating it if needed. `Action.custom("name", "<gray>Text</gray> <value>")` also sets the MiniMessage line used in the Info GUI (a `actions.<name>` entry in the server's `config.yml` always wins, so owners can re-word it). The built-in actions are the enums in `BuiltInActions` (`Entity.KILL`, `Material.BREAK`, `Special.RAID`...). Implement `EntityAction`, `MaterialAction` or `SpecialAction` if you need the Info GUI to render the value as an entity, an item or a text key.

### Players

| Method | |
|---|---|
| `CompletableFuture<PlayerJobData> getPlayerData(UUID)` | loads (or returns cached) data of a player, async |
| `PlayerJobData getCachedPlayerData(UUID)` | `null` unless the data is loaded (online players) |
| `void addExp(Player, Job \| String jobId, double exp)` | gives XP like an action would (positive values only). Safe to call from any thread: it hops to the player's thread. |
| `void setLevel(Player, Job \| String jobId, int level)` | sets the level and resets XP of that level to 0 |
| `boolean isProgressBossBarEnabled(UUID)` | cached data only, `true` if unknown |
| `boolean setProgressBossBarEnabled(Player, boolean)` | `false` when the data is not loaded |

`PlayerJobData#getJobStats(jobId)` returns the mutable `JobStats` (`level`, `exp`, `totalMoney`; **a `JobStats` is created on first access**). When you change stats, `synchronized (stats) { ... }` as UJobs does, because rewards can arrive from several threads.

### Leaderboard

`api.getLeaderboardManager()`:

| Method | |
|---|---|
| `UUID getPlayerByPosition(int position, Job job)` | **0-based** (0 = first place), `null` when empty or out of range |
| `int getPosition(UUID, Job)` | **0-based**, `-1` when not ranked |
| `int getLevel(UUID, Job)` | level on the leaderboard, `-1` if not ranked |
| `UUID[] getTopPlayersSnapshot(Job)` | a copy of the ranked list (length = `calculate_top`, `null` for empty slots) |
| `String getPlayerName(UUID)` | cached name, never blocks for known players |
| `void checkLeaderboardChange(UUID, Job, int level)` | tell the leaderboard a player's level changed. Called by UJobs for you; only needed if you change levels by hand. |

(The GUI and placeholders show positions starting at 1; the API starts at 0.)

For text meant for people use the display name cache instead of the raw name: `UJobsPlugin.getInstance().getDisplayNameManager().get(uuid)` returns a `Component` without blocking, see [Player Display Names](Player-Display-Names#for-developers). It is not part of `UJobsAPI`.

### `Job`

`Job.builder()` accepts `id`, `name`, `icon`, `levelEquation`, `levelUpMessage`, `levelUpCommands` and `bossBarConfig`; only the id is required (`name` defaults to the id, `icon` to `STONE`). A `Job` has getters for all of these plus `getActions()`, `getInfoLines()`, `getFirstColor()` / `getLastColor()`, `calculateExpForLevel(int)`, and setters for the fields above. Mutate **registered** jobs only through `modifyJob`, so changes survive reloads.

## Events

All events are in `me.usainsrht.ujobs.api.events` and extend `JobEvent`. They are all **cancellable**.

| Event | Fired | Useful fields |
|---|---|---|
| `PlayerJobExpGainEvent` | before XP and money from an action (or `addExp`) are applied | `getPlayer()`, `getJob()`, `getAction()` and `getActionValue()` (both `null` for `/jobs addexp` and the API), `getExp()` / `getMoney()` (**per unit**, settable), `getAmount()` (settable), `getTotalExp()`, `getTotalMoney()`. Cancel to deny the reward. |
| `PlayerJobLevelUpEvent` | when XP crosses the needed amount, before the level changes | `getFromLevel()`, `getToLevel()` (settable, e.g. skip levels), `getCommands()` and `getMessage()` (settable: change what runs/is shown). **Cancelling** keeps the player on the current level with their XP capped to the amount needed. |
| `PlayerJobLeaderboardUpdateEvent` | before a level change alters the ranking of the top list | `getPlayerUuid()`, `getJob()`, `getOldPosition()` (`-1` if unranked), `getNewPosition()` (**0-based**), `getLevel()`. Fired on the global/main thread. Cancel to skip the update. |
| `JobRegisterEvent` | before a job is added through the API | `getJob()` |
| `JobUnregisterEvent` | before a job is removed through the API | `getJob()` |

Example:

```java
@EventHandler
public void onGain(PlayerJobExpGainEvent e) {
    if (e.getPlayer().hasPermission("myserver.vip")) {
        e.setExp(e.getExp() * 1.5);        // +50% XP for VIPs, money stays the same
    }
}

@EventHandler
public void onLevel(PlayerJobLevelUpEvent e) {
    if (e.getToLevel() == 50) {
        e.getCommands().add("broadcast <player> hit 50 in " + e.getJob().getId());
    }
}
```

### Threading

UJobs is Folia-safe, so events do **not** always fire on the main thread:

- `PlayerJobExpGainEvent` and `PlayerJobLevelUpEvent` fire on the thread that earned the reward, normally the player's own region thread. `event.isAsynchronous()` is `true` when the firing thread is not the server's primary thread (for example when a plugin calls `addExp` from an async task). Keep handlers **fast and non-blocking**; no locks are held while they run.
- `PlayerJobLeaderboardUpdateEvent` fires on the global thread, `JobRegisterEvent` / `JobUnregisterEvent` on the thread that made the call.
- Don't touch other players or worlds from a handler on Folia without scheduling onto their region.

## Pitfalls

- Call `processAction` for a **loaded** player: players whose data is not loaded yet (just joining) earn nothing.
- The `value` is matched case-insensitively. The built-in actions use Bukkit enum names in lower case.
- Keep your `Action` instances: registering the same name twice returns the same action, which is what you want.
- Never hold on to a `Job` instance across reloads for identity checks of its *contents*: UJobs keeps the same instance for `jobs.yml` jobs and updates it in place, but the contents change.
