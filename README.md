# Omarchy Dotfiles

Personal configuration files for Arch Linux with Omarchy, managed by [dotbot](https://github.com/anishathalye/dotbot).

## What's Included

- **Shell**: Fish shell with Starship prompt (Catppuccin Powerline theme)
- **Window Manager**: Hyprland (selective file management — Omarchy owns most of `~/.config/hypr/`)
- **Terminal**: Foot terminal
- **AI Agents**: OpenCode, Pi Agent, OMP Agent, and agent skills
- **Dev Tools**: Tmux with Catppuccin theme + plugins, Lazygit, workmux

## Installation

```bash
# Clone the repository
git clone https://github.com/ahmed-rezk-dev/omarchy-dotfiles.git ~/projects/omarchy-dotfiles
cd ~/projects/omarchy-dotfiles

# Initialize submodules
git submodule update --init --recursive

# Run installer
./install
```

The installer creates symlinks from specific files to their locations in `~/.config/`.

## Safe Symlink Strategy

Unlike traditional dotfiles that symlink entire config directories, this repo **only symlinks files you control**:

### Files You Control (Symlinked)
- `fish/config.fish` → `~/.config/fish/config.fish`
- `fish/fish_plugins` → `~/.config/fish/fish_plugins`
- `starship/starship.toml` → `~/.config/starship.toml`
- `hyprland/hyprsunset.conf` → `~/.config/hypr/hyprsunset.conf`
- `hyprland/input.lua` → `~/.config/hypr/input.lua`
- `foot/foot.ini` → `~/.config/foot/foot.ini`
- `tmux/tmux.conf` → `~/.config/tmux/tmux.conf`
- `tmux/tmux.conf.local` → `~/.config/tmux/tmux.conf.local`
- `gitconfig` → `~/.config/git/config`
- `lazygit/config.yml` → `~/.config/lazygit/config.yml`

### Managed by Package Managers (NOT Symlinked)
- `~/.config/fish/functions/` — managed by Fisher (plugin functions)
- `~/.config/fish/conf.d/` — managed by Fisher (plugin hooks)
- `~/.config/fish/completions/` — managed by Fisher (plugin completions)
- `~/.config/fish/themes/` — managed by Fisher
- `~/.config/hypr/*.lua` — managed by Omarchy's theme system
- `~/.config/tmux/plugins/` — managed by tpm (tmux plugins)

This prevents conflicts when running `fisher update`, `omarchy update`, or `tpm update`.

## Structure

```
omarchy-dotfiles/
├── fish/              # Fish shell config (user files only)
│   ├── config.fish    # Your shell initialization
│   └── fish_plugins   # List of Fisher plugins
├── starship/          # Starship prompt theme
├── hyprland/          # Hyprland customizations (not full config)
├── foot/              # Foot terminal configuration
├── tmux/              # Tmux configuration with plugin submodules
├── workmux/           # Tmux workspace manager
├── lazygit/           # Lazygit configuration
├── gitconfig/         # Git configuration
├── opencode/          # OpenCode AI agent config
├── omp-agent/         # OMP agent configuration
├── pi-agent/          # Pi agent setup
├── pi-agent-skills/   # Pi agent skill definitions
├── agents/            # General agent configurations
├── .opencode/         # OpenCode local config
├── dotbot/            # Dotbot installer (submodule)
├── install            # Installation script
└── install.conf.yaml  # Dotbot configuration
```

## Updating

After making changes:

```bash
./install
```

To add new configurations, update `install.conf.yaml` with **file-level symlinks** (not directory-level for managed configs) and run the installer again.

## Tmux Plugins

Tmux plugins are managed as git submodules in `tmux/plugins/`:

- **tpm** - Tmux Plugin Manager
- **catppuccin-tmux** - Catppuccin theme
- **tmux-resurrect** - Session persistence
- **tmux-continuum** - Continuous session saving
- **tmux-sessionx** - Session management
- **vim-tmux-navigator** - Vim-style pane navigation
- **tmux-fzf** - FZF integration
- **tmux-floax** - Floating windows
- **fzf-tmux-script** - FZF scripts
- **tmux-online-status** - Network status

## Fish Plugins

Fish plugins are managed by Fisher. Add plugin names to `fish/fish_plugins`:

```
jorgebucaran/fisher
patrickf1/fzf.fish
jethrokuan/z
meaningful-ooo/sponge
franciscolourenco/done
```

After adding a plugin to the list, run:
```fish
fisher update
```

## Hyprland Notes

Omarchy manages the full Hyprland configuration through its theme system. This repo only tracks files you personally customize:

- `hyprsunset.conf` - Sunset/blue-light settings
- `input.lua` - Input device settings (natural scrolling, etc.)

To add more Hyprland customizations, add the specific `.lua` file to `hyprland/` and update `install.conf.yaml` with a file-level symlink.

## Notes

- This repository is for Arch Linux with Omarchy
- For macOS configuration, see [ahmed-rezk-dev/dotfiles](https://github.com/ahmed-rezk-dev/dotfiles)
- Uses file-level symlinks to avoid conflicts with package managers
- All changes are safe and reversible
