# Spawn, back, requests and random teleport

These commands belong to the **Teleports** module. Turn it on or off with `teleports.enabled` in `modules.yml`.

## Spawn

`/setspawn` saves your position as the server spawn. `/spawn` takes players there.

Once a spawn is set, it is also used for:

- players who join for the first time (`spawn.on-first-join`)
- players who respawn without a bed or respawn anchor (`spawn.on-respawn`)

Until `/setspawn` is used, joining and respawning stay as they are in Minecraft.

## Back

`/back` returns to the most recent of these points:

- where you were before the last home, warp, spawn or back teleport
- where you last died, with `axiomessentials.back.death`

`/back death` goes to the death point even if you have teleported since. Each point works once and expires after 10 minutes. Using `/back` saves the position you leave, so using it twice brings you back again.

Points are kept in memory and are lost when the server restarts. Teleports by other plugins and `/tp` are not remembered.

## Teleport requests

- `/tpa <player>` asks to teleport to a player.
- `/tpahere <player>` asks a player to teleport to you.

The receiver clicks **Accept** or **Deny** in chat, or uses `/tpaccept [player]` and `/tpdeny [player]`. Without a name, the latest request is answered.

A request expires after 60 seconds. Each player has one sent request at a time: a new one replaces it. The player who moves gets the countdown and arrives where the other player is at that moment.

`/tptoggle` chooses which requests you receive:

- `/tptoggle` stops both kinds, or allows both when both are stopped.
- `/tptoggle tpa` stops or allows players asking to come to you.
- `/tptoggle tpahere` stops or allows players asking you to go to them.

Stopping a kind also drops the requests of that kind you have not answered. The choice is saved with the player.

## Random teleport

`/rtp` takes you to a random safe place on land in your current world, between 500 and 5000 blocks from the world spawn and inside the world border. In the Nether it looks for a place below the roof.

The terrain around the place is generated first, then the countdown starts and the teleport is immediate. You can move while the terrain is prepared, but not during the countdown. Players are served one at a time.

If you cancel the countdown, the place is kept: use `/rtp` again to go there without waiting for new terrain. If you started another teleport or changed world in the meantime, a message tells you when the place is ready.

You can use `/rtp` again 60 seconds after arriving. The End is disabled by default.

Generating terrain is heavy work. On a small server, lower `rtp.pregenerate-chunks` or generate the area in advance.

## Countdown

Homes, warps, spawn, back, requests and random teleport share one countdown: starting a teleport replaces the one in progress. Each module keeps its own duration, title, boss bar and effects. The arrival is loaded during the countdown.

To change the particles, see [teleport animations](Configuration.md#teleport-animations).

## Safe arrival

Homes, spawn, back and requests check the arrival. If it is blocked, over a drop, or on something harmful such as lava, the player lands on the closest safe place within 3 blocks sideways and 4 up or down. If there is none, the teleport is refused. Players in Creative or Spectator skip the check.

Set `safe-destination.check-on-teleport: false` in the module configuration to turn it off. [Warps](Warps.md#safe-arrival) refuse an unsafe arrival instead of moving it.

## Settings

In `modules/teleports/config.yml`:

| Setting | Default | Meaning |
| --- | --- | --- |
| `spawn.on-first-join` | `true` | Send new players to the spawn |
| `spawn.on-respawn` | `true` | Respawn at the spawn without a bed or anchor |
| `back.expire-seconds` | `600` | How long a point lasts; `0` keeps it until the restart |
| `back.disabled-worlds` | `[]` | Worlds players cannot return to |
| `requests.expire-seconds` | `60` | Time to answer a request, from 5 to 3600 |
| `requests.cooldown-seconds` | `10` | Wait before sending another request; `0` disables it |
| `rtp.min-radius` | `500` | Closest distance from the world spawn |
| `rtp.max-radius` | `5000` | Farthest distance from the world spawn |
| `rtp.cooldown-seconds` | `60` | Wait before using `/rtp` again; `0` disables it |
| `rtp.disabled-worlds` | `[world_the_end]` | Worlds where `/rtp` is off |
| `rtp.pregenerate-chunks` | `4` | Chunks generated on each side of the place, from 0 to 10 |
| `rtp.worlds.<world>` | none | `min-radius` and `max-radius` for one world |

The countdown and effects use the [common settings](Configuration.md#common-settings).
