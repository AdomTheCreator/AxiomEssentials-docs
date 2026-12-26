# Configuration

Files are in `plugins/AxiomEssentials/`:

| File | Contents |
| --- | --- |
| `config.yml` | Database, language, message prefix, plugin name, startup logging |
| `modules.yml` | Turn Homes, Warps, Teleports, Kits, Players, AFK or Flight on and off |
| `modules/homes/config.yml` | Home limits, countdown, effects, disabled worlds |
| `modules/warps/config.yml` | Sections, warp limits, countdown, effects, safe arrival, access per warp |
| `modules/teleports/config.yml` | [Spawn, back, requests, random teleport](Teleports.md#settings), countdown and effects |
| `modules/teleports/spawn.yml` | Position saved by `/setspawn` |
| `modules/kits/config.yml` | [Kit settings](Kits.md#settings) |
| `modules/kits/kits.yml` | Kits created in game |
| `modules/flight/config.yml` | [Flight time, limits, speed, shop and trails](Flight.md#settings) |
| `modules/players/config.yml` | [Heal and feed cooldowns](Players.md#settings) |
| `modules/afk/config.yml` | [AFK times, kicks, particles and staff actions](AFK.md#settings) |
| `modules/afk/zones.yml` | [AFK zones and rewards](AFK.md#afk-zones) |
| `modules/homes/menus/`, `modules/warps/menus/`, `modules/kits/menus/` | Menu layouts and icons |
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
| `visuals` | On | Sounds, darkness and [teleport animations](#teleport-animations) |

Homes, Warps and Teleports have separate values.

## Teleport animations

Particles move around the player during the countdown and again on arrival. Homes, Warps and Teleports use the same settings, each in its own `config.yml`:

```yaml
visuals:
  teleport:
    particles:            # countdown
      type: END_ROD
      count: 8
      radius: 0.55
      height: 0.9
      animation:
        enabled: true
        interval-ticks: 2
        style: HELIX
    arrival:
      particles:          # arrival
        type: END_ROD
        count: 24
        radius: 0.9
        height: 0.9
        animation:
          enabled: true
          interval-ticks: 2
          style: WAVE
```

| `animation.style` | Shape |
| --- | --- |
| `RING` | A flat circle that turns |
| `HELIX` | Two strands that climb around the player |
| `VORTEX` | A wide circle at the feet that closes above the head |
| `SPHERE` | A turning ball around the player |
| `WAVE` | A circle that spreads along the ground |

![The five animations at the start, middle and end of the countdown and on arrival](images/teleport-animations.png)

| Setting | Meaning |
| --- | --- |
| `type` | Minecraft particle, such as `END_ROD` or `PORTAL`. Particles that need extra data are not shown |
| `count` | Particles in each frame, up to 64 in the countdown and 128 on arrival |
| `radius` | Size of the shape in blocks |
| `height` | Center of the shape above the feet |
| `animation.enabled` | `false` shows a plain circle |
| `animation.interval-ticks` | Ticks between frames |

Set `visuals.teleport.particles.enabled: false` to hide the countdown particles, or `visuals.teleport.enabled: false` to turn off all teleport effects. The departure and arrival sounds are `visuals.sounds.teleport` and `visuals.sounds.teleport-arrive`.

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
