# Kits

A kit is a set of items that players can claim, once or again after a cooldown. It can cost money or experience, wear armor, run commands and show effects.

## Claim a kit

- `/kit <name>` claims a kit.
- `/kit` or `/kits` opens the list of your kits. Click one to see its items, then **Claim**.
- `/kit preview <name>` opens the page of one kit.

Armor and the off-hand item are worn if those slots are free; otherwise they go into the inventory. If there is not enough space, nothing is given or charged and the cooldown does not start.

## Create a kit

You need `axiomessentials.kits.manage`.

1. Open `/kits` and click **New kit**, or use `/kit create <name>`. Names have 1 to 16 letters, numbers, `-` or `_`.
2. Arrange the items in the chest and click **Save**.
3. Set the other options in the editor that opens.

### The item chest

The chest only uses copies, so your own items never leave your inventory.

| Action | Effect |
| --- | --- |
| Shift-click an item in your inventory | Adds a copy to the first free slot |
| Pick up an item and click a slot | Puts a copy there; right-click adds one at a time |
| Left-click a slot with an empty hand | Removes the item |
| Right-click a slot with an empty hand | Takes one off |
| Blue slots | Helmet, chestplate, leggings, boots and off hand |
| **Copy my inventory** | Replaces everything with your inventory, armor and off hand |

Closing without **Save** discards the changes. The item chest is also used when your menus are in Dialog mode.

## Edit a kit

`/kit edit <name>`, or **Edit kit** on its page. Changes apply immediately, also to players who are already waiting.

| Option | Value |
| --- | --- |
| Items | Opens the item chest |
| Icon | Click while holding an item; with an empty hand the first item is used |
| Displayed name | Text with [MiniMessage](https://docs.advntr.dev/minimessage/format.html) colors |
| Description | Text with MiniMessage colors; separate lines with `\|` |
| Cooldown | `30s`, `10m`, `12h`, `7d`, `0` for none, or `once` |
| Claim limit | How many times each player can claim it; `0` for no limit |
| Price | `100` for money, `50 exp` for experience points, `0` for free |
| Access | Players with permission, or everyone |
| First join | Gives the kit to new players, free of charge |
| Effects | Sound, title and subtitle, firework, announcement in chat |
| Console commands | Commands run when a player receives the kit |
| Category | Groups kits in the list; see [Categories](#categories) |
| Levels | Better versions of the kit; see [Levels](#levels) |
| Get a voucher | Gives you a [voucher](#vouchers) for this kit |
| Delete kit | Asks for confirmation; it cannot be undone |

Prices in money need Vault and an economy plugin.

Titles and commands can use `%player%` and `%kit%`. Do not add the slash to commands.

**Console commands have full control of the server.** Editing them needs `axiomessentials.kits.commands`, which `kits.manage` does not include. Give it only to people you would give console access to.

## Levels

A kit can have up to 28 levels. Each level has its own items, icon, texts, cooldown, claim limit, price, effects and commands. Access, category and first join belong to the whole kit.

1. In the kit editor, click **Levels**, then **Add level**. The new level is a copy of the last one.
2. Change what makes it better.
3. Set its **Upgrade price**. Until then, players can see the level but cannot buy it. Use `0` for a free upgrade and `none` to stop selling it.

Players start at level 1 and pay the upgrade price once for each level, on the kit's page. `/kit <name>` always gives the level they have reached. Each level has its own cooldown and claim count, so a player can claim right after an upgrade.

Only the last level can be deleted. Players who had it go down to the level below. If you add that level again, they have it again. Deleting the kit deletes all its levels.

In staff commands and vouchers, `starter` means the level the player has reached and `starter/2` means exactly level 2.

- `/kit level <kit> <player> <level>` sets the level of an online player for free.
- `/kit edit starter/2` opens level 2.

## Vouchers

A voucher is an item that gives one or more kits to whoever right-clicks it. It ignores permission, price, cooldown and limits, and does not start the cooldown.

- **Get a voucher** in the editor gives you one for the kit or level you are editing.
- `/kit voucher <kit> <player> [amount]` gives up to 64 vouchers to an online player, also from the console. Separate several kits with commas: `/kit voucher starter,daily/2 Steve 3`.

If there is not enough space for all the items, the voucher is kept. Vouchers of a deleted kit stop working, even if a new kit has the same name. Players can trade vouchers like any other item.

## Categories

Set **Category** in the kit editor to a name with 1 to 16 letters, numbers, `-` or `_`. Kits with the same category are grouped in one entry of `/kits`. Categories appear before the other kits.

Open a category to change its displayed name or its icon. A category disappears when no kit uses it.

## Give or reset a kit

These commands also work from the console, for online players:

- `/kit give <kit> <player>` gives the kit without checking permission, price or limits, and does not start the cooldown. Items that do not fit are dropped at the player's feet.
- `/kit reset <kit> <player>` clears the player's cooldown and claim count for every level. It does not change the level.

## Who can claim

A new kit needs the permission `axiomessentials.kits.kit.<name>`, with the name in lowercase. Only operators have it by default. To open the kit to all players without a permissions plugin, set its access to **everyone**.

## Settings

In `modules/kits/config.yml`:

| Setting | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Turns the module on or off |
| `default-cooldown` | `1d` | Cooldown of new kits |
| `visuals.sounds.enabled` | `true` | Plays a sound when a kit is received |
| `visuals.sounds.claim` | `minecraft:entity.item.pickup` | Sound of kits without their own |

## Storage

Kits are saved in `modules/kits/kits.yml`. Use the in-game editor rather than changing the file by hand: if one kit cannot be read, the whole file is rejected and the console gives the reason.

Claims and levels are saved in the player data of the server world, together with the inventory. They are not shared between servers, even with a shared MySQL database. To let everyone claim a kit again, delete it and create it with the same name.
