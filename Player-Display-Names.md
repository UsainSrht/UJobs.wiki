# Player Display Names

UJobs can write a player's name any way you like: with a rank prefix, a color, a gradient, a custom nickname. One option controls it everywhere:

```yaml
# config.yml
player_displayname_format: "<displayname>"
player_displayname_cache_seconds: 30
```

It works for **online and offline players** and is used in all of these places:

- the Leaderboard GUI (`<N_displayname>`),
- the leaderboard chat announcements (`<displayname>`, `<opponent_displayname>`),
- the admin messages and level-up message (`<displayname>`),
- the `leaderboard_displayname` / `displayname` [placeholders](Placeholders) for PlaceholderAPI and MiniPlaceholders, which is what you put in holograms.

`<name>` (plain player name) is always still available next to it.

## The format

The format is [MiniMessage](https://docs.advntr.dev/minimessage/format.html). Plain static text, colors, gradients and these tags work:

| Tag | Meaning |
|---|---|
| `<displayname>` | The player's server display name: what other plugins set with `player.displayName()` (nickname, prefix plugins). For an **offline** player this is the plain name, because the server does not keep it. |
| `<name>` | The plain player name. |
| `<uuid>` | The player's UUID, useful as an argument to another placeholder: `<some_tag:<uuid>>`. |
| `<scchatuser_displayname>` | The display name according to **SCChat**, loaded asynchronously. Works for offline players. If SCChat is not installed or fails, it falls back to `<displayname>`. |
| any [MiniPlaceholders](https://github.com/MiniPlaceholders/MiniPlaceholders) tag | If MiniPlaceholders is installed. For an **online** player, tags that need a player work (the player is the context). For an **offline** player only global tags resolve; a tag that needs an online player stays as plain text. |

An empty format means "just the plain name". A broken format logs a warning and falls back to the plain name.

### Examples

```yaml
# plain name, colored
player_displayname_format: "<gold><name>"

# whatever the server / chat plugin calls the player
player_displayname_format: "<displayname>"

# SCChat's chat display name (prefixes, colors...), for everyone, online or not
player_displayname_format: "<scchatuser_displayname>"

# SCChat's name, but always bold
player_displayname_format: "<bold><scchatuser_displayname></bold>"
```

## Is it slow?

No, and it never blocks the server. Producing a display name can be slow (SCChat loads the player's rank data from LuckPerms, which can mean a database query for offline players), so UJobs does the work in the background and **remembers the result**:

- Showing a name always returns instantly with what is cached.
- If it is not cached yet, the plain name is shown at that moment and the formatted name is loaded in the background. The next time it is shown, it is correct.
- A cached name older than `player_displayname_cache_seconds` is still shown, and refreshed in the background, so names follow rank or nickname changes within that time. Use `0` to refresh on every use.
- Names are loaded **ahead of time**: for the top of every leaderboard when the server starts and on `/jobs reload`, when a player joins, and before leaderboard announcements are sent. So holograms and GUIs normally show formatted names from the first display. The Leaderboard GUI also refreshes itself if it was opened before the names were ready.
- `/jobs reload` clears the cache and re-reads the format.

## Using it in a hologram

Put the placeholder in the hologram plugin's lines. For a hologram that needs no refresh logic of its own, MiniPlaceholders is the best fit, because the result keeps its colors and gradients:

```
<yellow>1. <ujobs_leaderboard_displayname:weekly:1> <gray>level <ujobs_leaderboard_level:weekly:1>
<yellow>2. <ujobs_leaderboard_displayname:weekly:2> <gray>level <ujobs_leaderboard_level:weekly:2>
<yellow>3. <ujobs_leaderboard_displayname:weekly:3> <gray>level <ujobs_leaderboard_level:weekly:3>
```
Replace `weekly` with a job id for a fixed job. See [Placeholders](Placeholders) for everything available, including PlaceholderAPI versions.

## For developers

The cache lives in `DisplayNameManager` (`UJobsPlugin#getDisplayNameManager()`): `get(UUID)` returns the cached component without blocking and starts a load if needed; `load(UUID)` / `preload(Collection<UUID>)` return futures. It is an internal class, not part of the stable [`UJobsAPI`](Developer-API).
