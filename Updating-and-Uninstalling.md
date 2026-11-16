**English** | [Русский](Обновление-и-удаление)

## Updating

As of now, there's currently no updater for the dotfiles. To update them, you simply re-run the setup:

```bash
cd ~/.cache/illogical-impulse # replace if it differs
git stash
git pull
./setup install
```

- Your local changes made to the repository are stashed using `git stash`, if you had any. You can put them back in using `git stash pop`.
- Setup is safe to run as much as you want. You can skip time by skipping commands that copy something that hasn't changed since last install.
- Dependencies can change between versions, so let step 1 run. If you are sure nothing changed, `--skip-alldeps` makes the update faster.
- If ii-greeter is installed, the script updates it too. Make sure to check Settings app later to update it.

### After a system upgrade

The `illogical-impulse-*` packages on Arch are built locally. A plain `sudo pacman -Syu` does not rebuild them. If the shell breaks after a system upgrade, pull changes in a repository and reinstall the dependencies:

```bash
cd ~/.cache/illogical-impulse
git stash && git pull
./setup install-deps
```

### Backups

On each run, setup offers to copy clashing files to `~/ii-original-dots-backup`. It looks at the top level of `~/.config` and `~/.local/share` and copies every file or folder that the repo also has, for example your whole `~/.config/kitty`.

### First run vs later runs

The script remembers that it ran before through `~/.config/illogical-impulse/installed_true`. This only changes how `hypridle.conf` and `hyprlock.conf` are updated. To make the next install act like the first one, run `./setup resetfirstrun` or pass `--firstrun`.

> This is not the shell's onboarding. To see onboarding again, press `Shift+Super+Alt+/`.

## Uninstalling

> [!CAUTION]
> Uninstall cannot undo everything, and it is not well tested. Use at your own risk

```bash
cd ~/.cache/illogical-impulse
./setup uninstall
```

It undoes the install steps in reverse order:

1. **Files.** It shows the list from `installed_listfile`. You can view it (`v`), edit it in your editor (`e`) to remove lines you want to keep, quit (`q`), or delete the files (`y`). Files inside your home folder are deleted without more questions. Files outside it are asked about one by one. Then it offers to remove folders that are now empty.
2. **Groups and modules.** It removes you from the `video`, `i2c` and `input` groups and deletes `/etc/modules-load.d/i2c-dev.conf`. Each command comes with a warning. Skip any you are not sure about.
3. **Packages.** On Arch it removes the `illogical-impulse-*` packages and `plasma-browser-integration` with `yay -Rns`. On Gentoo it unmerges the metapackages and removes the `ii-dots` overlay and its Portage files. It does not run `emerge --depclean`. On Fedora it offers to undo the recorded DNF transactions. Other distros skip this step.

If you made a backup during install, it is in `~/ii-original-dots-backup`. Feel free to copy it back into your home's root.

Uninstall doesn't remove everything by design. Remove these by hand if you really insist:

- The Python virtual environment in `~/.local/state/quickshell/.venv`.
- Shell state and cache in `~/.local/state/quickshell/` and `~/.cache/quickshell/`, and the config folder `~/.config/illogical-impulse/`.
- The repo clone itself.
- Enabled services: the `ydotool` user service and `bluetooth`.
- Desktop settings made with `gsettings` (font and dark mode) and the KDE widget style.
- ii-greeter, if you installed it. Remove it first with **Uninstall greeter** in Settings → System → Advanced, or run `sudo ~/.config/quickshell/ii-greeter/install.sh uninstall`. This restores your previous greetd config. Then disable greetd and enable your old display manager if you had one.
- Fedora only: `/etc/modules-load.d/uinput.conf` and `/etc/udev/rules.d/99-uinput.rules`.
