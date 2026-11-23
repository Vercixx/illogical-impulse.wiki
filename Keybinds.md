**English** | [Русский](Сочетания-клавиш)

Press `Super+/` at any time to open the cheatsheet. It will show all the available keybinds at the moment that **have a description**.

It should look like this:

![Yes this is a screenshot from README, I'm lazy af to take another shot](https://raw.githubusercontent.com/Vercixx/illogical-impulse/main/.github/assets/screenshots/cheatsheet.webp)

If the shell is not running, some keys fall back to standalone tools, so you're not locked down. `Super` opens `fuzzel`, `Super+V` opens `cliphist` in `fuzzel`, `Ctrl+Alt+Delete` opens `wlogout`, and the screenshot keys use `hyprshot` or `grim` with `slurp`.

Beware, that these tools might behave differently than ones provided by illogical-impulse.

## Add or change keybinds

Your custom keybinds live inside `~/.config/hypr/custom/keybinds.lua`. While it uses Lua, you can make custom binds without knowing it!

Here are some examples:

```lua
-- Binds that have a description will show in the cheatsheet.
-- Text before ":" in the description becomes the cheatsheet category.
hl.bind("SUPER + SHIFT + K", hl.dsp.exec_cmd("qalculate-qt"), { description = "My custom binds: Open calculator" })

-- To replace a default bind, first unbind the key combo, then bind it to your own action
hl.unbind("SUPER + W") -- This unbinds the "App: Browser" bind, freeing up the combo for your actions
hl.bind("SUPER + W", hl.dsp.exec_cmd("spotify-launcher"), { description = "App: Spotify" })
```

Binds without a `description` work, but won't show in the cheatsheet.

The Lua API is documented on the [Hyprland wiki](https://wiki.hypr.land/configuring/core/binds/). The default `keybinds.lua` has many more examples you can check out.

### Change the default apps

To change which app a keybind opens, set the variable in `~/.config/hypr/custom/variables.lua` instead of rebinding the key:

```lua
browser = "chromium"
terminal = "foot"
```

The variables you can change are: `terminal`, `fileManager`, `browser`, `codeEditor`, `officeSoftware`, `textEditor`, `volumeMixer`, `settingsApp` and `taskManager`.
