# Flight

Players fly for free with `axiomessentials.fly.use`, or with **flight time**: a balance that goes down only while they are flying. Operators fly for free.

## For players

| Command | Effect |
| --- | --- |
| `/fly` | Turns flight on or off |
| `/fly time` | Shows your flight time |
| `/fly pay <player> <time>` | Sends your time to an online player |
| `/fly shop` | Buys flight time, if the shop is open |
| `/fly trails` | Chooses the particles behind you while you fly |
| `/flyspeed [1-10]` | Shows or changes your flight speed |

Times are written as `90s`, `10m`, `2h` or `1d`. A number alone is in seconds.

- The time left is shown while you fly. A title warns you when it is about to end.
- When flight ends in the air, the next fall within 30 seconds does no damage.
- Flight, time, speed and trail stay after a new login, a death or a server restart.
- Flight stops in worlds, areas and heights where it is not allowed, during a fight and, if you use flight time, while you are AFK. It comes back by itself afterwards, without using `/fly` again.

## For staff

| Command | Effect | Permission |
| --- | --- | --- |
| `/fly <player>` | Turns flight on or off for a player, without using time | `axiomessentials.fly.others` |
| `/fly time <player>` | Shows the time of a player | `axiomessentials.fly.manage` |
| `/fly give <player> <time>`, `take`, `set` | Changes the time of a player | `axiomessentials.fly.manage` |
| `/fly giveall <time>` | Gives time to every online player | `axiomessentials.fly.manage` |
| `/flyspeed <player> <1-10>` | Changes the speed of a player who has `axiomessentials.fly.speed` | `axiomessentials.fly.speed.others` |

They also work from the console, for example as a reward of another plugin. The player must be online.

## Limits

- **Worlds:** list them in `worlds.list`. With `only-listed: true`, flight works only in those worlds. In the worlds in `worlds.free`, everyone who can use `/fly` flies without using time.
- **Regions:** with WorldGuard, `/rg flag <region> axiom-fly deny` forbids flight in a region.
- **Fights:** by default a fight between players stops flight for 10 seconds. `combat.mobs-seconds` does the same for mobs.
- `axiomessentials.fly.bypass` ignores worlds, regions, height, fights and the speed limits of worlds.

## Speed

Speed 1 is the normal one. Players need `axiomessentials.fly.speed`, and can go up to `speed.max`. `axiomessentials.fly.speed.<number>` gives a different limit, for example `axiomessentials.fly.speed.6`. The highest one counts.

## Bonus time

- `bonus.first-join-seconds` gives time on the first join.
- `bonus.daily` gives time at the first login of each day. With `vip: 600`, players with `axiomessentials.fly.bonus.vip` receive 10 minutes. Only the highest bonus counts. Operators have every bonus.

## Shop

The shop is closed by default. Set your prices in `shop.offers`, then `shop.enabled: true`.

- `time` is the time the player receives.
- `price` is money, as `"100"`, or experience, as `"50 exp"`. Money needs Vault and an economy plugin.

## Trails

Each trail in `trails.choices` needs `axiomessentials.fly.trails.<name>`, for example `axiomessentials.fly.trails.flame`. Operators have all of them.

To sell a trail, add a price to it. While the shop is open, players without the permission see it in `/fly trails` and can buy it once:

```yaml
flame: {name: "<gold>Flames", icon: BLAZE_POWDER, type: FLAME, count: 2, price: "500"}
```

Trails are hidden while the player is invisible.

## Settings

In `modules/flight/config.yml`:

| Setting | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Turns the module on or off |
| `safe-landing` | `true` | No fall damage when flight ends in the air |
| `stop-when-afk` | `true` | Stops flight of AFK players who use flight time |
| `max-height` | `0` | Highest Y where players can fly; `0` for no limit |
| `time.max-seconds` | `0` | Highest balance; `0` for no limit |
| `time.count-on-ground` | `false` | Uses time on the ground too, while flight is on |
| `time.payable` | `true` | Allows `/fly pay` |
| `time.display` | `ACTION_BAR` | `ACTION_BAR`, `BOSS_BAR` or `NONE` |
| `time.warnings` | `60, 30, 10, 5, 4, 3, 2, 1` | Seconds left when a title warns the player |
| `combat.players-seconds`, `combat.mobs-seconds` | `10`, `0` | Seconds without flight after a fight |
| `speed.max` | `3` | Highest speed without a numbered permission |
| `speed.worlds` | none | Highest speed in a world |
| `visuals` | | Particles and sounds when flight starts or ends |

## Placeholders

With PlaceholderAPI: `%axiomessentials_fly%` is `true` or `false`, `%axiomessentials_fly_time%` is the time left, or `∞` for free flight, and `%axiomessentials_fly_speed%` is the speed.

## Saved data

Time, speed and trail are saved with the player, in the same file as the inventory. They are not shared between servers.
