**English** | [Русский](Установка)

## Before you start

- Dotfiles only affect your user account. It does not install system-level stuff, like NVIDIA drivers. You gotta do it yourself.
- You do NOT need to reinstall your system to use these dotfiles
- Hyprland config uses Lua. Which means, the requirement for dotfiles is **Hyprland 0.55+**. Ensure your distro's repositories provide it.
- Installation script replaces existing illogical-impulse / dots-hyprland dotfiles. It does backup your configuration, but consider making your own backup too, just in case.

## Supported distros

| Distro | Status | Notes |
|---|---|---|
| Arch Linux, EndeavourOS, CachyOS | Main target | Setup uses `yay`. It will be installed if it's missing. |
| Other Arch-based distros | Should work | No guarantees |
| Gentoo and derivatives | Community | Mainly amd64 |
| Fedora and derivatives (except atomic) | Community | Tested on Fedora 44 x86_64 |
| openSUSE, Debian, literally anything else | Unsupported | Wait for future updates |

## Install

```bash
git clone --recurse-submodules https://github.com/Vercixx/illogical-impulse.git ~/.cache/illogical-impulse
cd ~/.cache/illogical-impulse
./setup install
```

> [!IMPORTANT]
> Do not run the script as root or with `sudo`. Your session will be elevated automatically when superuser permissions are really needed.

The script is safe to run more than once. If a step fails, fix the issue and run `./setup install` again.

Run `./setup install -h` for additional arguments you might want to use.

## Starting Hyprland

You can start Hyprland from a TTY, from a display manager (login screen), or from ii-greeter.

> [!CAUTION]
> If your display manager lists a "uwsm-managed" Hyprland session, do NOT use it. It breaks things. Use regular Hyprland.

### From a TTY

There are scripts that start Hyprland when you log in on `tty1`. They are copied to your config, but not enabled. To enable one, add the line below to the **end** of your shell's startup file:

| Shell | File | Line |
|---|---|---|
| fish | `~/.config/fish/config.fish` | `source ~/.config/fish/auto-Hypr.fish` |
| zsh | `~/.zshrc` | `source ~/.config/zshrc.d/auto-Hypr.sh` |
| bash | `~/.bashrc` | `source ~/.config/zshrc.d/auto-Hypr.sh` |

> [!NOTE]
> `./setup.sh install` script overwrites `~/.config/fish/config.fish` on every run. For fish, put the line in a new file such as `~/.config/fish/conf.d/auto-hypr.fish` instead. Fish loads `conf.d` files even if `config.fish` doesn't source them.

### From a display manager or ii-greeter

A display manager (for example SDDM or GDM) shows a login screen after boot. It will find Hyprland automatically. Just pick it.

ii-greeter is a login screen made with the same shell and colors as your desktop. It runs on greetd. See [Configuration](Configuration).

## Moving from end-4's dots-hyprland

If you already use end-4's dots-hyprland, just run the setup as normal. Your installation will be upgraded automatically with all settings retained.

However, the updated onboarding won't start. If you want, you can trigger it manually using `Super` + `Shift` + `Alt` + `/`

## Manual install

Manual install takes a lot of time and is not recommended. If you still want it:

1. Clone with submodules: `git clone --recurse-submodules https://github.com/Vercixx/illogical-impulse.git`
2. Install the dependencies. On Arch they are the `depends` arrays in `sdata/dist-arch/*/PKGBUILD`. On other distros, find the equivalents of the packages in [sdata/deps-info.md](https://github.com/Vercixx/illogical-impulse/blob/main/sdata/deps-info.md).
3. Read `sdata/subcmd-install/2.setups.sh`. Run `./setup install-setups`, or run its commands by hand. Do not run the `.sh` file directly. It is meant to be loaded by `./setup`.
4. Copy the contents of `dots/` into your home folder, or run `./setup install-files`. Check what would be overwritten first.
5. Log into Hyprland again.