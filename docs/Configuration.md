# Configuration

Files are in `plugins/AxiomEssentials/`:

| File | Contents |
| --- | --- |
| `config.yml` | Database, language, message prefix, plugin name, startup logging |
| `modules.yml` | Turn Homes or Warps on and off |
| `modules/homes/config.yml` | Home limits, countdown, effects, disabled worlds |
| `modules/warps/config.yml` | Sections, warp limits, countdown, effects, safe arrival, access per warp |
| `modules/homes/menus/`, `modules/warps/menus/` | Menu layouts and icons |
| `menus/appearance.yml` | Name Style menu |
| `commands/` | Enable a command, change its aliases or permission |
| `language/` | Messages in English and Italian |

## Edit in game

With `axiomessentials.admin`, open **Module Settings** in the Essentials admin menu. Changes are saved and reloaded immediately. Database settings and recognizable credentials are not shown there.

When editing a list, enter YAML such as `[world, nether]`.

## Reload or restart

`/axiomessentials reload` applies configuration, modules, menus, languages and the `enabled` setting of commands.

Restart the server after changing command aliases or permissions, the database connection, or the plugin JAR.

## Common settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `cooldown-seconds` | `3` | Countdown before teleport, 0 to 300 |
| `cancel-on-move`, `cancel-on-damage` | `true` | What cancels the countdown |
| `movement-tolerance` | `0.15` | Blocks a player can move during the countdown |
| `disabled-worlds` | `[]` | Worlds where homes or warps cannot be created |
| `cooldown-display` | Title on | Title, boss bar and chat message |
| `visuals` | On | Sounds, particles and darkness |

Homes and Warps have separate values.

## Menu mode

Menus use chests or native Minecraft dialogs. The default and whether players can switch are set in `plugins/AxiomCore/config.yml` (`interface.default`, `interface.allow-manual-switch`). Each player's choice is shared across Axiom plugins.

## Custom items

Menu icons accept `source: vanilla` with a `material` and optional `custom-model-data`, or `source: nexo` / `source: craftengine` with an `id`.

## Database

SQLite stores data in `database/data.db`. For MySQL or MariaDB:

1. Create the database and a dedicated user.
2. Set `database.type` to `MYSQL` or `MARIADB` and fill in `database.mysql`.
3. Restart the server.

Existing tables on MySQL or MariaDB must use InnoDB.

Changing the type does not copy existing data. `/axiomessentials database migrate` is suspended and changes nothing; use a verified offline migration.
