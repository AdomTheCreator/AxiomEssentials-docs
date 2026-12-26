# Commands and permissions

## Homes

| Command | Description | Permission |
| --- | --- | --- |
| `/home`, `/homes` | Open your homes | `axiomessentials.homes.use` |
| `/home <name>` | Teleport to a home | `axiomessentials.homes.teleport` |
| `/sethome [name]` | Create or move a home | `axiomessentials.homes.set` |
| `/home edit <home> icon [clear]` | Use the held item as icon, or restore the default | `axiomessentials.homes.edit.icon` |
| `/home edit <home> name <text\|clear>` | Change the display name | `axiomessentials.homes.edit.name` |
| `/home edit <home> style <MiniMessage\|clear>` | Change the [name style](Name-Styles.md) | `axiomessentials.homes.edit.style` |
| `/home invite <home> <player>` | Let a player [visit your home](Homes.md#invites) | `axiomessentials.homes.invite` |
| `/home uninvite <home> <player>` | Remove an invite | `axiomessentials.homes.use` |
| `/home visit <player> <home>` | Teleport to a home you are invited to | `axiomessentials.homes.teleport` |
| `/home invites` | List your invites and guests | `axiomessentials.homes.use` |
| `/homes manage <player>` | Open a player's homes | `axiomessentials.homes.manage` |

## Warps

| Command | Description | Permission |
| --- | --- | --- |
| `/warps` | Open the section selector | `axiomessentials.warps.use` |
| `/warp`, `/warp server`, `/warp player` | Open a warp list; `/warp` alone opens server warps | `axiomessentials.warps.use` |
| `/warp <name>` | Visit a server warp | `axiomessentials.warps.use` |
| `/pwarp`, `/pwarp <name>` | Open player warps, or visit one | `axiomessentials.warps.use` |
| `/mywarps` | Open your own warps (alias `/mywarp`) | `axiomessentials.warps.use` |
| `/setpwarp <name>`, `/delpwarp <name>` | Create, move or delete your warp | `axiomessentials.warps.create` to create |
| `/pwarp welcome <name> <text\|clear>` | Change the welcome message | Owner |
| `/pwarp edit <name> icon [clear]` | Change the icon | `axiomessentials.warps.edit.icon` |
| `/pwarp edit <name> name <text\|clear>` | Change the display name | `axiomessentials.warps.edit.name` |
| `/pwarp edit <name> style <MiniMessage\|clear>` | Change the [name style](Name-Styles.md) | `axiomessentials.warps.edit.style` |
| `/pwarp edit <name> cost <amount>` | Change the visit cost; `0` is free | `axiomessentials.warps.edit.cost` |
| `/setwarp <name>`, `/delwarp <name>` | Create, move or delete a server warp | `axiomessentials.warps.manage` |
| `/pwarp manage <player>` | Open a player's warps | `axiomessentials.warps.manage` |

## Spawn, back, requests and random teleport

| Command | Description | Permission |
| --- | --- | --- |
| `/spawn` | Teleport to the spawn | `axiomessentials.spawn.use` |
| `/setspawn` | Set the spawn at your position | `axiomessentials.spawn.set` |
| `/back` | Return to your last position | `axiomessentials.back.use` |
| `/back death` | Return to your last death point | `axiomessentials.back.death` |
| `/tpa <player>` | Ask to teleport to a player | `axiomessentials.tpa.use` |
| `/tpahere <player>` | Ask a player to teleport to you | `axiomessentials.tpa.here` |
| `/tpaccept [player]` | Accept a request | `axiomessentials.tpa.use` |
| `/tpdeny [player]` | Deny a request | `axiomessentials.tpa.use` |
| `/tptoggle [tpa\|tpahere]` | Stop or allow all requests to you, or one kind | `axiomessentials.tpa.use` |
| `/rtp` | Teleport to a random safe place | `axiomessentials.rtp.use` |
| `/kit <name>` | Claim a [kit](Kits.md) | `axiomessentials.kits.use` and the kit's own permission |
| `/kit`, `/kits` | Open your kits | `axiomessentials.kits.use` |
| `/kit preview <name>` | Open the page of one kit | `axiomessentials.kits.use` and the kit's own permission |
| `/kit create <name>` | Create a kit in a chest | `axiomessentials.kits.manage` |
| `/kit edit <name>` | Edit or delete a kit | `axiomessentials.kits.manage` |
| `/kit give <kit> <player>` | Give a kit for free | `axiomessentials.kits.manage` |
| `/kit reset <kit> <player>` | Clear cooldown and claim count | `axiomessentials.kits.manage` |
| `/kit level <kit> <player> <level>` | Set the kit level of a player | `axiomessentials.kits.manage` |
| `/kit voucher <kit> <player> [amount]` | Give [vouchers](Kits.md#vouchers) | `axiomessentials.kits.manage` |
| `/fly`, `/fly time` | [Fly with flight time](Flight.md); `axiomessentials.fly.use` flies for free | `axiomessentials.fly.time` |
| `/fly pay <player> <time>`, `/fly shop`, `/fly trails` | Send time, buy it, choose a trail | `axiomessentials.fly.pay`, `axiomessentials.fly.shop`, `axiomessentials.fly.trails` |
| `/flyspeed [1-10]` | Flight speed | `axiomessentials.fly.speed` |
| `/fly <player>`, `/flyspeed <player> <1-10>` | Flight and speed of a player | `axiomessentials.fly.others`, `axiomessentials.fly.speed.others` |
| `/fly give`, `take`, `set`, `giveall`, `/fly time <player>` | Flight time of players | `axiomessentials.fly.manage` |
| `/heal`, `/feed` | [Heal or feed yourself](Players.md) | `axiomessentials.heal.use`, `axiomessentials.feed.use` |
| `/heal <player>`, `/feed <player>` | Do it for a player | `axiomessentials.heal.others`, `axiomessentials.feed.others` |
| `/afk`, `/afk time` | Mark yourself as [AFK](AFK.md) or back, see your total time | `axiomessentials.afk.use` |
| `/afk top [page]` | Longest AFK times | `axiomessentials.afk.top` |
| `/afk particles` | Choose your AFK particles, shape, color and effects | `axiomessentials.afk.particles`, and [one for each choice](AFK.md#effects) |
| `/afk time <player>`, `/afk info <player>` | AFK times of a player | `axiomessentials.afk.info` |
| `/afk toggle <player>` | Mark another player as AFK or back | `axiomessentials.afk.others` |
| `/afk gui` | AFK players and staff actions | `axiomessentials.afk.staff` |
| `/afk zone ...` | Manage [AFK zones](AFK.md#afk-zones) | `axiomessentials.afk.zone.manage` |
| `/afk reload` | Reload the settings | `axiomessentials.admin` |

## Administration

The short alias is `/aess`.

| Command | Description | Permission |
| --- | --- | --- |
| `/axiomessentials help` | List commands | `axiomessentials.command` |
| `/axiomessentials status` | Show Essentials and Core versions | `axiomessentials.command` |
| `/axiomessentials reload` | Reload configuration, modules and menus | `axiomessentials.admin` |
| `/axiomessentials menu [chest\|ui]` | Show or change your own menu mode | `axiomessentials.admin` |

## Default permissions

| Default | Permissions |
| --- | --- |
| Everyone | `axiomessentials.afk.top`, `axiomessentials.afk.particles`, `axiomessentials.command`, `axiomessentials.homes.use`, `axiomessentials.homes.set`, `axiomessentials.homes.teleport`, `axiomessentials.homes.invite`, `axiomessentials.warps.use`, `axiomessentials.warps.create`, `axiomessentials.spawn.use`, `axiomessentials.back.use`, `axiomessentials.tpa.use`, `axiomessentials.tpa.here`, `axiomessentials.rtp.use`, `axiomessentials.kits.use`, `axiomessentials.afk.use`, `axiomessentials.fly.time`, `axiomessentials.fly.pay`, `axiomessentials.fly.shop`, `axiomessentials.fly.trails` |
| Operators | `axiomessentials.afk.staff`, `axiomessentials.afk.info`, `axiomessentials.afk.others`, `axiomessentials.afk.zone.manage`, `axiomessentials.admin`, `axiomessentials.spawn.set`, `axiomessentials.back.death`, `axiomessentials.homes.manage`, `axiomessentials.warps.manage`, `axiomessentials.kits.manage`, `axiomessentials.kits.commands`, `axiomessentials.kits.kit.<name>`, `axiomessentials.fly.use`, `axiomessentials.fly.others`, `axiomessentials.fly.manage`, `axiomessentials.fly.bypass`, `axiomessentials.fly.speed`, `axiomessentials.fly.speed.others`, `axiomessentials.fly.trails.<name>`, `axiomessentials.heal.use`, `axiomessentials.heal.others`, `axiomessentials.feed.use`, `axiomessentials.feed.others`, `axiomessentials.afk.kick-exempt`, `axiomessentials.homes.edit.style`, `axiomessentials.warps.edit.style`, `axiomessentials.appearance.*` |
| Nobody | `axiomessentials.homes.edit.icon`, `axiomessentials.homes.edit.name`, `axiomessentials.warps.edit.icon`, `axiomessentials.warps.edit.name`, `axiomessentials.warps.edit.cost` |

In the staff menus, `homes.manage` and `warps.manage` allow every edit without the single `edit` permissions.

Permissions for limits are described in [Homes](Homes.md#limits) and [Warps](Warps.md#limits).

## AXIOM menu

The Essentials entry appears to players who can use homes or warps. Players open their own homes and the warp sections; staff with `manage` open the staff lists.
