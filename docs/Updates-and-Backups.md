# Updates and backups

## Before an update

1. Stop the server.
2. Copy `plugins/AxiomEssentials/`. With MySQL or MariaDB, also export the database.
3. Replace the JAR files and start the server.

Your settings are kept; missing ones are added. `language/fallback_en_us.yml` is restored at every startup, so translate the other language files instead. Data from older versions (Homes YAML files and a `data.db` in the plugin's main folder) is imported once and the originals are kept.

## Upgrade to 0.1.66

1. Update AxiomCore to **0.1.44** together with Essentials. Older versions are refused at startup.
2. Give name style permissions to non-operators. Players who only have `homes.edit.style` or `warps.edit.style` also need `axiomessentials.appearance.*` or single choices. See [Name styles](Name-Styles.md#permissions).
3. Give `axiomessentials.appearance.style.custom` to players who set gradients or hex colors with commands.
4. Tell warp owners that clickable welcome messages no longer work.

Saved styles, homes and warps are kept.
