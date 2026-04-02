# sessionmgmnt-tui

Minimal terminal UI for basic session management.

## Functionality 

Lets you quickly:

* Shutdown
* Reboot
* Suspend
* Exit Hyprland

## Requirements

* Bash
* systemd
* `hyprshutdown` (available [on the AUR](https://aur.archlinux.org/packages/hyprshutdown))


## Install

```bash
cp sessionmgmnt-tui ~/.local/bin/
chmod +x ~/.local/bin/sessionmgmnt-tui
```

## Integration into hyprland 

Assuming you use alacritty, you can integrate this into hyprland as follows:

```
$sessionmgment_script = alacritty --command bash ~/.local/bin/sessionmgmnt-tui
bind = $mainMod SHIFT, M, exec, $sessionmgment_script
```


