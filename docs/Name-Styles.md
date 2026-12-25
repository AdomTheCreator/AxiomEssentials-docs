# Name styles

The **Name Style** menu is shared by homes and warps. Choose one color, combine it with bold and italic, check the preview and press **Apply**. **Reset** removes the style.

A gradient, hex color or other style the menu cannot edit is kept until you choose another color or press Reset.

## Permissions

`axiomessentials.homes.edit.style` and `axiomessentials.warps.edit.style` open the menu. Each choice also needs its own permission:

| Permission | Allows |
| --- | --- |
| `axiomessentials.appearance.color.<color>` | One color |
| `axiomessentials.appearance.style.rainbow` | Rainbow |
| `axiomessentials.appearance.style.bold` | Bold |
| `axiomessentials.appearance.style.italic` | Italic |
| `axiomessentials.appearance.style.custom` | Any MiniMessage style through commands, including gradients and hex |
| `axiomessentials.appearance.*` | All of the above |

Colors: `white`, `gray`, `dark_gray`, `black`, `dark_red`, `red`, `gold`, `yellow`, `dark_green`, `green`, `aqua`, `dark_aqua`, `blue`, `dark_blue`, `dark_purple`, `light_purple`.

All are granted to operators by default. `axiomessentials.homes.manage` and `axiomessentials.warps.manage` include `axiomessentials.appearance.*`.

A player without permission for a color can still keep one that staff applied.

## Commands

```text
/home edit base style <red><bold>
/pwarp edit shop style <gradient:gold:yellow>
/home edit base style clear
```

A style can be up to 120 characters.
