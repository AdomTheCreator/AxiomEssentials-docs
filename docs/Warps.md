# Warps

Warps belong to a section. **Server** warps are created by staff; **player** warps belong to the player who created them. `/warps` opens the section selector.

Names use 1 to 32 letters, numbers, `_` or `-` and are unique within a section. `set`, `delete`, `list` and section names are reserved.

## Player warps

`/setpwarp <name>` creates a warp at your position, or moves it if it is already yours. `/mywarps` lists your own. Right-click one of your warps to open its settings:

| Setting | What it does | Permission |
| --- | --- | --- |
| Warp Icon | Right-click uses the item in your main hand. Left-click asks for a Minecraft item ID in chat. `clear` restores the default. | `axiomessentials.warps.edit.icon` |
| Display Name | Up to 80 characters. The name used in commands stays the same. | `axiomessentials.warps.edit.name` |
| Name Style | See [Name styles](Name-Styles.md). | `axiomessentials.warps.edit.style` |
| Visit Cost | `0` makes the warp free. | `axiomessentials.warps.edit.cost` |
| Welcome Message | Shown to visitors on arrival. | Owner |
| Update Location, Delete Warp | Move the warp to you, or remove it. | Owner |

Visits to a warp do not interrupt an owner who is editing it.

### Welcome messages

Up to 256 characters, with the placeholders `%name%`, `%player%` and `%visits%`. Colors, hex, gradients, rainbow and text decorations work. Since 0.1.66 click, hover and other interactive tags do not, including in messages saved earlier.

### Limits

Players can own one player warp by default. `axiomessentials.warps.rank.<rank>` uses the value under `sections.player.rank-limits`; `axiomessentials.warps.amount.<number>` grants that number directly. The highest applies.

## Paid visits

Paid visits need Vault and an economy plugin.

- The owner must be online to receive the payment. Owners visit their own warps for free.
- If the price changes before arrival, the visit is cancelled and the new price is not charged.
- If Vault or the economy is unavailable, nobody is teleported or charged.
- If the owner cannot be credited, a refund is attempted. An unconfirmed refund is reported to the visitor and in the server log; staff must check it by hand.

## Safe arrival

By default a warp needs something to stand on, room for the player and no harmful block such as lava or magma, both when it is created and when it is visited.

## Access per warp

Set `per-warp-permissions.enabled: true` to require `axiomessentials.warps.access.<warp-name>` for each warp. Owners and staff are exempt.

## Staff

`axiomessentials.warps.manage` allows creating server warps and editing, moving or deleting any warp. `/pwarp manage <player>` opens a player's warps, even when the player is offline.
