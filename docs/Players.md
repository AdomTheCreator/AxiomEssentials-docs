# Healing

## Heal and feed

Only operators can use these commands by default.

| Command | Effect |
| --- | --- |
| `/heal [player]` | Restores health, hunger and air, puts out fire and removes harmful potion effects |
| `/feed [player]` | Restores hunger |

Without a name they act on you. With a name they act on an online player, also from the console.

To let players use a command on themselves, give them `axiomessentials.heal.use` or `axiomessentials.feed.use`. They wait 60 seconds between two uses of `/heal` or `/feed`. Staff with the `.others` permission do not wait. The wait restarts from zero when the server restarts.

## Settings

In `modules/players/config.yml`:

| Setting | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Turns the module on or off |
| `heal.cooldown-seconds`, `feed.cooldown-seconds` | `60` | Wait between two uses on yourself |
