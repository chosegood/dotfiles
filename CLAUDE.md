# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal dotfiles repository managed by [chezmoi](https://www.chezmoi.io/) for an Arch Linux system running Hyprland (Wayland). Chezmoi maps files in this repo to their destinations in `$HOME` using naming conventions: `dot_` → `.`, `executable_` → executable bit set, `symlink_` → symlink.

## Common chezmoi commands

```bash
# Apply changes from this repo to the home directory
chezmoi apply

# See what would change before applying
chezmoi diff

# Edit a managed file and apply in one step
chezmoi edit ~/.zshrc

# Add a new file to be managed
chezmoi add ~/.config/some/file

# Update all external git repos (nvim, tpm, Nordic theme)
chezmoi update
```

## Architecture

### External dependencies (`.chezmoiexternal.toml`)
Three git repos are pulled into `$HOME` outside of this repo's tracked files:
- `~/.config/nvim` — kickstart.nvim config (refreshes every 8h)
- `~/.tmux/plugins/tpm` — Tmux Plugin Manager (refreshes every 8h)
- `~/.themes/Nordic` — GTK Nordic theme (refreshes every 48h)

### Git submodules (`external/`)
Five Catppuccin color scheme repos are tracked as submodules and symlinked into application config dirs:
- `catppuccin-kitty`, `catppuccin-waybar`, `catppuccin-hyprland`, `catppuccin-swaync`, `catppuccin-btop`

Symlinks like `dot_config/kitty/symlink_themes` → `../../external/catppuccin-kitty/themes` wire these into place.

### No templates
This repo uses **static config files only** — there are no `.tmpl` files or chezmoi templating.

### Hyprland config is Lua, not hyprlang
As of Hyprland 0.55, `hyprlang` (the old `.conf` syntax) is deprecated. `dot_config/hypr/hyprland.lua` is the live config, written against the `hl.*` Lua API (`hl.monitor()`, `hl.config()`, `hl.on()`, `hl.exec_cmd()`, `hl.env()`, `hl.permission()`). It requires `dot_config/hypr/mocha.lua` for the Catppuccin Mocha color table used in border/decoration colors. `hyprlock.conf` and `hyprpaper.conf` still use plain config syntax since those are separate binaries unaffected by the hyprlang deprecation. When editing Hyprland behavior, check https://wiki.hypr.land/Configuring/ for the current Lua API rather than assuming old `.conf` directive names still apply.

### Key configs
| App | Location in repo | Purpose |
|-----|-----------------|---------|
| Hyprland | `dot_config/hypr/` | Primary Wayland compositor (Lua config, see above) |
| Zsh | `dot_zshrc`, `dot_env` | Shell + aliases |
| Kitty | `dot_config/kitty/` | Primary terminal |
| Waybar | `dot_config/waybar/` | Wayland status bar |
| Starship | `dot_config/starship.toml` | Shell prompt (Catppuccin Mocha) |
| Tmux | `dot_config/tmux/` | Terminal multiplexer |
| Dunst | `dot_config/dunst/dunstrc` | Notifications |
| Btop | `dot_config/btop/` | System monitor |
| Spotifyd | `dot_config/spotifyd/` + `dot_config/systemd/user/` | Spotify daemon |

Battery/song notification scripts live in `dot_local/bin/` as `executable_*` files.

## Initial setup (Arch Linux)

```bash
# Bootstrap
sudo localectl set-x11-keymap gb '' '' ctrl:nocaps
pacman -S base-devel git cargo sass
# install paru AUR helper, then:
paru -S alacritty bat chezmoi colordiff fzf neovim nodejs npm starship tmux zsh zsh-syntax-highlighting # + fonts

# Initialize dotfiles
chezmoi init https://github.com/chosegood/dotfiles.git

# Spotifyd credentials (rust-keyring)
secret-tool store --label=spotifyd application rust-keyring service spotifyd username <user> password <pass>
systemctl --user enable spotifyd.service --now
```
