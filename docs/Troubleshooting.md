# Troubleshooting

| Problem | What to check |
| --- | --- |
| Essentials disables itself at startup | The console gives the reason. AxiomCore must be enabled and 0.1.44 or newer. |
| The Name Style menu has no colors | The player needs `axiomessentials.appearance` permissions. See [Name styles](Name-Styles.md#permissions). |
| No permission when setting a gradient | `axiomessentials.appearance.style.custom` is required. |
| Essentials is missing from the AXIOM menu | The player needs `homes.use` or `warps.use`, the module must be enabled, and `/homes` or `/warps` must be enabled in `commands/`. |
| A player is missing from the admin homes list | Offline players appear only if they have homes. Use **Create Home** for the others. |
| A paid warp cannot be visited | The owner must be online, and Vault needs an economy plugin. |
| The destination is not safe | The warp needs a solid floor and two free blocks. |
| "Storage busy; retry shortly." | An earlier change is still being saved. Try again after a moment. |
| A list still shows old data after a change | Reopen the menu once the confirmation message appears. |
| "Essentials settings changed. Reopen the menu." | The configuration was reloaded while the menu was open. |
| Changed aliases do not work | Restart the server. |
