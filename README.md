# A config for Hyprland + Noctalia

This is my config for Hyprland + Noctalia.

It is very tailored to my personal needs, so you probably don't want to use it directly, but there are some cool features that you may want to copy into your own config:

- `SUPER + ALT + <number>`: swap the current workspace with workspace \<number\> (this is so handy!)
- `Numpad 9`: open the next empty workspace (on all monitors)
- `SHIFT + Numpad 9`: create a new empty workspace by shifting all following ones to the right

# Keybinds

## General

- `SUPER` (tap): toggle launcher
- `SUPER + V`: toggle clipboard history
- `SUPER + L`: lock session
- `CTRL + ALT + Delete`: session menu
- `SUPER + .`: emoji picker
- `SUPER + A`: paste 2FA code (pass-otp)
- `SUPER + M`: screen mirror

## Workspaces

- `SUPER + <number>`: switch to workspace \<number\>
- `SUPER + SHIFT + <number>`: move focused window to workspace \<number\>
- `SUPER + CTRL + <number>`: move focused window to workspace \<number\> without following
- `SUPER + ALT + <number>`: swap the current workspace with workspace \<number\>
- `SUPER + CTRL + Left/Right`: switch to the previous/next workspace
- `SUPER + CTRL + SHIFT + Left/Right`: move focused window to the previous/next workspace

- `SUPER + S`: toggle special workspace
- `SUPER + SHIFT + S`: move focused window to special workspace
- `SUPER + CTRL + S`: move focused window to special workspace without following

## Windows

- `SUPER + Q`: close focused window
- `SUPER + D`: toggle maximize for focused window
- `SUPER + F`: toggle fullscreen for focused window
- `SUPER + Space`: toggle floating for focused window
- `SUPER + Arrow keys`: move focus in direction
- `SUPER + SHIFT + Arrow keys`: move focused window in direction
- `SUPER + Left/Middle mouse button`: drag window
- `SUPER + Right mouse button`: resize window

## Numpad

- `SUPER + KP_Delete (Numpad ,)`: open NixOS Search
- `SUPER + KP_Insert (Numpad 0)`: open NixOS config (`code ~/nixos-config`)
- `KP_Up (Numpad 8)`: toggle light/dark theme
- `KP_Down (Numpad 2)`: open notes (Git Conventional Commits)
- `KP_Prior (Numpad 9)`: open next empty workspace (on all monitors)
- `SHIFT + KP_Prior (Numpad 9)`: create a new empty workspace by shifting all following ones to the right

Desktop only:

- `KP_Home (Numpad 7)`: swap workspaces between the two most recently focused monitors (the cursor moves along)
- `KP_Left (Numpad 4)`: previous track
- `KP_Begin (Numpad 5)`: play/pause
- `KP_Right (Numpad 6)`: next track

## Apps

- `SUPER + E`: Dolphin
- `SUPER + B`: Firefox
- `SUPER + C`: VS Code
- `SUPER + T`: Vesktop (Discord)
- `SUPER + O`: Obsidian
- `SUPER + Return`: kitty
- `CTRL + SHIFT + Escape`: System Monitor

## Zoom

- `SUPER + '+'`: zoom in
- `SUPER + '-'`: zoom out
- `SUPER + Escape`: reset zoom

## Special keys

- `Print`: screenshot (annotate)
- `SHIFT + Print`: screenshot of a region
- `CTRL + Print`: screenshot of the whole screen
- Default keys like Volume Up, Volume Down, Brightness, Media, etc.

# Credits

Some parts are copied from [end_4's Hyprland dotfiles](https://github.com/end-4/dots-hyprland).
