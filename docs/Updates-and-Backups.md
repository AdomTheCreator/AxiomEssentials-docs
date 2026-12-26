# Updates and backups

## Before an update

1. Stop the server.
2. Copy `plugins/AxiomEssentials/`. With MySQL or MariaDB, also export the database.
3. Replace the JAR files and start the server.

Your settings are kept; missing ones are added. Data from older versions (Homes YAML files and a `data.db` in the plugin's main folder) is imported once and the originals are kept.

## Upgrade to 0.1.73

1. If another plugin already provides `/fly`, `/flyspeed`, `/heal`, `/feed` or `/afk`, disable one of the two. In Essentials, use the file with the same name in `commands/`.
2. Players become AFK after 5 minutes without activity, with a message to everyone. To change this, see [AFK settings](AFK.md#settings).
3. Only operators can fly until you give [flight time](Flight.md) or `axiomessentials.fly.use`.

## Upgrade to 0.1.71

If another plugin already provides `/kit` or `/kits`, disable one of the two. In Essentials, use `commands/kit.yml` and `commands/kits.yml`. There are no kits until you [create one](Kits.md#create-a-kit).

## Upgrade to 0.1.70

All players can invite others to their homes. To prevent it, remove `axiomessentials.homes.invite`. A table for invites is added to the database at startup.

## Upgrade to 0.1.69

1. If another plugin already provides `/rtp`, disable one of the two. In Essentials, use `commands/rtp.yml`.
2. Check the distances under `rtp` in `modules/teleports/config.yml`. All players can use `/rtp` unless you remove `axiomessentials.rtp.use`.
3. Teleports now use animated particles. To keep the previous circle, set `animation.enabled: false` for the countdown and the arrival. See [teleport animations](Configuration.md#teleport-animations).

## Upgrade to 0.1.68

If another plugin already provides `/tpa`, `/tpahere`, `/tpaccept`, `/tpdeny` or `/tptoggle`, disable one of the two. In Essentials, use the files in `commands/`. New settings are added to `modules/teleports/config.yml` at startup.

## Upgrade to 0.1.67

1. If another plugin already provides `/spawn`, `/setspawn` or `/back`, disable one of the two. In Essentials, use `teleports.enabled` in `modules.yml` or the files in `commands/`.
2. Run `/setspawn` to choose the spawn.
3. Give `axiomessentials.back.death` to players who may return to their death point. Operators already have it.

## Upgrade to 0.1.66

1. Update AxiomCore to **0.1.44** together with Essentials. Older versions are refused at startup.
2. Give name style permissions to non-operators. Players who only have `homes.edit.style` or `warps.edit.style` also need `axiomessentials.appearance.*` or single choices. See [Name styles](Name-Styles.md#permissions).
3. Give `axiomessentials.appearance.style.custom` to players who set gradients or hex colors with commands.
4. Tell warp owners that clickable welcome messages no longer work.

Saved styles, homes and warps are kept.
