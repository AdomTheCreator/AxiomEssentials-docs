# AFK

`/afk` marks you as AFK, or back if you already are. Any action also brings you back within a second. Everyone who can see you gets a message.

Players become AFK by themselves after 5 minutes without activity. While AFK, they see a title and do not have to sleep to skip the night. AFK does not protect from damage.

The check uses the activity recorded by the game. Being moved by water or by another machine may count as activity.

## Commands

| Command | Effect | Default |
| --- | --- | --- |
| `/afk` | Marks you as AFK or back | Everyone |
| `/afk time` | Shows your total AFK time | Everyone |
| `/afk top [page]` | Lists who has been AFK the longest, up to 100 players | Everyone |
| `/afk particles` | Chooses the [effects](#effects) shown around you while AFK | Everyone, but each choice needs a permission |
| `/afk time <player>` | Shows the total time of a player | Operators |
| `/afk info <player>` | Also shows sessions, the longest one and the current zone | Operators |
| `/afk toggle <player>` | Marks another player as AFK or back | Operators |
| `/afk gui` | Lists the AFK players, with actions for each one | Operators |
| `/afk zone ...` | Manages [AFK zones](#afk-zones) | Operators |
| `/afk reload` | Reloads the Axiom Essentials settings | Operators |

## Settings

In `modules/afk/config.yml`:

| Setting | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Turns the module on or off |
| `after-seconds` | `300` | Seconds without activity before a player is AFK; `0` to use only `/afk` |
| `broadcast` | `true` | Tells everyone; otherwise only the player gets the message |
| `title` | `true` | Shows a title to the player until they come back |
| `ignore-for-sleeping` | `true` | Ignores AFK players when skipping the night |
| `tab-list` | `false` | Adds the AFK tag to the player list |
| `zone-countdown` | `true` | Shows the time left to the next zone reward |
| `kick.after-seconds` | `0` | Seconds without activity before an AFK player is kicked; `0` to never kick |
| `kick.only-when-full` | `false` | Kicks only while the server has no free slots |
| `kick.warnings` | `60` to `1` | Seconds left when the player gets a warning |

Players with `axiomessentials.afk.kick-exempt`, and players in an AFK zone, are never kicked.

### Staff actions

Each entry in `staff-actions` is a button on the page of a player in `/afk gui`. Its command runs as the staff member who clicks, so they need the permission for that command. Use `%player%` for the name of the player.

## Effects

`/afk particles` opens a menu. The choices are saved with the player and used every time they are AFK.

| Option | Choices | Permission for each choice |
| --- | --- | --- |
| Particles | Colored dust, flames, souls, stars, sparks, snow, magic, totem, hearts, notes | `axiomessentials.afk.particles.<name>` |
| Shape | Halo, orbit, helix, vortex, sphere, wave, wings | `axiomessentials.afk.shapes.<name>` |
| Color, only for colored dust | Nine colors and a changing rainbow | `axiomessentials.afk.colors.<name>` |
| Amount and speed | Low, normal, high | None |
| Glow | An outline visible through walls | `axiomessentials.afk.effects.glow` |
| AFK time above your head | On or off | `axiomessentials.afk.effects.label` |

`<name>` is the name in the settings, for example `axiomessentials.afk.shapes.wings`. Players see only what they may use. Operators can use everything. The halo shape and the white color are the defaults, open to everyone.

**Preview** shows the particles only to you for 8 seconds. Use the third-person view to see them well.

### Change the choices

In `modules/afk/config.yml` you can add, change or remove entries:

```yaml
particles:
  default-shape: halo
  default-color: white
  choices:
    dust: {name: "<white>Colored dust", icon: REDSTONE, type: DUST, size: 0.8}
    hearts: {name: "<red>Hearts", icon: POPPY, type: HEART, amount: 0.25, every: 5}
  shapes:
    wings: {name: "<white>Wings", icon: ELYTRA, style: WINGS, count: 28, radius: 1.1, height: 1.3}
  colors:
    red: {name: "<#FF5555>Red", icon: RED_DYE, color: "#FF5555"}
    rainbow: {name: "<rainbow>Rainbow</rainbow>", icon: NETHER_STAR, color: RAINBOW}
```

- **Particles:** `type` is a particle of the game. `amount` multiplies the points of the shape, and `every: 5` draws one frame in five. `size` is only for `DUST`. Particles that need other data, such as `BLOCK`, are not shown.
- **Shapes:** `style` is `RING`, `HELIX`, `VORTEX`, `SPHERE`, `WAVE` or `WINGS`. `count` is the number of points, up to 64 after the player's amount. `radius` and `height` are in blocks, and `height` starts from the feet.
- **Colors:** a hex color or `RAINBOW`.

`particles.enabled`, `effects.glow` and `effects.label` turn a part off for everyone. `particles.interval-ticks` is the time between frames: a higher number draws fewer particles. `effects.label-height` moves the label.

To show particles, players must not be invisible. Each list shows up to 28 entries.

## AFK zones

A zone is a box that rewards the players who are AFK inside it.

1. Choose two opposite corners, in one of these ways:
   - stand in each corner and use `/afk zone pos1` and `/afk zone pos2`;
   - select them with WorldEdit;
   - write the coordinates in the next command.
2. Use `/afk zone add <name>` or `/afk zone add <name> x1 y1 z1 x2 y2 z2`. Corners saved with `pos1` and `pos2` come before the WorldEdit selection.
3. Open `modules/afk/zones.yml` and set the reward.
4. Use `/afk reload`.

```yaml
zones:
  lounge:
    world: world
    from: [0, 60, 0]
    to: [10, 70, 10]
    reward:
      every-seconds: 300
      money: 10
      commands: ["say %player% is resting"]
      items: ["diamond 1"]
```

- The time starts when the player is AFK inside the zone, and again from zero after they come back or leave.
- Money needs Vault and an economy plugin.
- **Commands run from the console, with full control of the server.** Let only people you trust edit this file.
- Items are written as in `/give`, followed by an optional amount. Items that do not fit fall at the player's feet.
- Where two zones overlap, only the first in alphabetical order counts.

`/afk zone list` shows the zones, `/afk zone players` who is inside them, and `/afk zone remove <name>` deletes one.

**Zones pay players for doing nothing, and one person can use several accounts.** Keep rewards small.

## Other plugins

All of these are optional.

- **WorldGuard:** the `afk-bypass` flag stops players in a region from becoming AFK by themselves. Use `/rg flag <region> afk-bypass allow`. `/afk` still works there.
- **PlaceholderAPI:** `%axiomessentials_afk%` is `true` or `false`, `%axiomessentials_afk_tag%` is the AFK tag or nothing, `%axiomessentials_afk_time%` is the length of the current session and `%axiomessentials_afk_total%` the total.
- **TAB:** add `%axiomessentials_afk_tag%` to the name format in TAB. This needs PlaceholderAPI. The `tab-list` setting is not used while TAB is installed.

## Saved times

Times are saved in the Axiom database every 30 seconds and when the server stops. After a crash, sessions still open and the last 30 seconds are lost.
