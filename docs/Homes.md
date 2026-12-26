# Homes

`/sethome [name]` saves your position; the default name is `home`. `/home <name>` takes you there. `/home` or `/homes` opens the menu.

Names use 1 to 16 letters, numbers, `_` or `-`. Using `/sethome` with an existing name moves that home and keeps its icon, display name and style.

## Menu

Left-click a home to teleport, right-click it for its settings. In Dialog mode each home has separate visit and manage buttons.

| Setting | What it does | Permission |
| --- | --- | --- |
| Home Icon | Right-click uses the item in your main hand. Left-click asks for a Minecraft item ID in chat, for example `oak_planks`. `clear` restores the default. | `axiomessentials.homes.edit.icon` |
| Display Name | Up to 80 characters. The name used in commands stays the same. | `axiomessentials.homes.edit.name` |
| Name Style | See [Name styles](Name-Styles.md). | `axiomessentials.homes.edit.style` |
| Delete Home | Asks for confirmation. | Owner |

Players only see the settings they are allowed to use. The same edits are available with `/home edit`.

## Invites

Invite players to a home so they can visit it:

- `/home invite <home> <player>` lets an online player visit one of your homes. They get a message with a **Visit** button.
- `/home uninvite <home> <player>` removes the invite. It also works when the player is offline.
- `/home visit <player> <home>` takes you to a home you are invited to.
- `/home invites` lists the homes you can visit and the players invited to yours.

An invite lasts until you remove it or delete the home, and follows the home if you move it. Guests can only teleport: they cannot edit, move or delete the home.

## Teleport

The countdown is 3 seconds by default. Moving, taking damage or starting another teleport cancels it.

If the home has become unsafe, you land on the closest safe place. See [safe arrival](Teleports.md#safe-arrival).

## Limits

Players can save one home by default. The highest limit they qualify for applies, up to `max-limit` (210):

- `axiomessentials.homes.rank.<rank>` uses the value under `rank-limits`
- `axiomessentials.homes.amount.<number>` works only for numbers listed under `permission-limits`

Operators have no limit.

## Staff

With `axiomessentials.homes.manage`, `/homes manage <player>` opens the homes of a player who has at least one, even when offline.

The admin list shows every player with saved homes plus everyone online. From there staff can visit, move, customize, create or delete homes. For an offline player without homes, use **Create Home** and enter a known player name or UUID.
