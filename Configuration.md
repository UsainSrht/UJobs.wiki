# Configuration

UJobs configuration controls database backends (PDC, SQLite, MySQL, PostgreSQL), boss bars, leaderboards, and UI formatting. The main configuration file `config.yml` is extensively commented out of the box.

## Storage Backends setup
In `config.yml`, under `storage:`, modify `type:` to choose between basic (`pdc`) and dedicated databases (`mysql`, `postgresql`, `sqlite`).

- **PDC (Persistent Data Container)**: Saves data directly into each player's world data file on the server. This is the simplest and most robust for single servers without requiring any external database.
- **SQLite**: A local flat-file database that creates an independent `.db` file in the plugin directory.
- **MySQL / PostgreSQL**: External remote databases. Essential for sharing player job progress across multiple networked servers (e.g., a proxy network).

With `pdc_fallback: true` enabled, if a database row is missing during query, UJobs gracefully reads the existing stats from the player's PDC in the world instead, and then saves it to the DB. This allows seamless database migration without data-loss from old methods!

```yaml
storage:
  type: pdc
  pdc_fallback: true
```
> **Tip:** If you have multiple servers running (e.g. BungeeCord networks), use `mysql` or `postgresql` to share player job progression across your entire network.

## Leaderboard Integration & Formats
Adjust calculation frequency, caching, and chat/action/GUI features straight from `config.yml`. Leaderboards are highly customizable:

```yaml
leaderboard:
  calculate_top: 100
  list_in_lore: 10
  leaderboard_take_lead:
    chat: "<displayname> <gray>reached <primary><level> <gray>level in <job> skill and took <secondary><bold>1st</bold><gray> place from <opponent_displayname><gray>."
    sound: entity.ravager.celebrate
```

## MiniMessage Format
You can customize virtually every string, GUI label, or hologram line within `config.yml`. The plugin fully embraces **MiniMessage** standard format. So you can use gradients, hover actions, colors natively! E.g. `<gradient:#FF0000:#A20000>Hunter</gradient>` or `<gold>Welcome!`
