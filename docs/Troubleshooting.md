# Troubleshooting

| Problem | What to check |
| --- | --- |
| Essentials disables itself at startup | The console gives the reason. AxiomCore must be enabled and 0.1.44 or newer. |
| The Name Style menu has no colors | The player needs `axiomessentials.appearance` permissions. See [Name styles](Name-Styles.md#permissions). |
| No permission when setting a gradient | `axiomessentials.appearance.style.custom` is required. |
| Essentials is missing from the AXIOM menu | The player needs `homes.use` or `warps.use`, the module must be enabled, and `/homes` or `/warps` must be enabled in `commands/`. |
| A player is missing from the admin homes list | Offline players appear only if they have homes. Use **Create Home** for the others. |
| A paid warp cannot be visited | The owner must be online, and Vault needs an economy plugin. |
| The destination is not safe | The place needs something to stand on, room for the player and no harmful block. See [safe arrival](Teleports.md#safe-arrival). |
| `/back` has nowhere to go | Points expire after 10 minutes and are lost on restart. Death points need `axiomessentials.back.death`. |
| A player does not accept requests | They used `/tptoggle` or do not have `axiomessentials.tpa.use`. |
| `/rtp` finds no safe place | Try again. If it keeps failing, the world border may be closer than `rtp.min-radius`. |
| A player cannot see a kit | They need `axiomessentials.kits.kit.<name>`, or the kit access must be set to everyone. See [Kits](Kits.md#who-can-claim). |
| Respawning ignores the spawn | Use `/setspawn` first. A bed or respawn anchor comes first. |
| "Storage busy; retry shortly." | An earlier change is still being saved. Try again after a moment. |
| A list still shows old data after a change | Reopen the menu once the confirmation message appears. |
| "Essentials settings changed. Reopen the menu." | The configuration was reloaded while the menu was open. |
| Changed aliases do not work | Restart the server. |
