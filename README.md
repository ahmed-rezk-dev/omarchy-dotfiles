# Omarchy Dotfiles

Personal configuration files for Arch Linux with Omarchy, managed by [dotbot](https://github.com/anishathalye/dotbot).

## What's Included

- **Shell**: Fish shell with Starship prompt (Catppuccin Powerline theme)
- **Window Manager**: Hyprland with custom Lua configs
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

The installer will symlink all configuration files to their proper locations in `~/.config/`.

## Structure

```
omarchy-dotfiles/
├── fish/           # Fish shell configuration
├── hyprland/       # Hyprland window manager configs
├── foot/           # Foot terminal configuration
├── starship/       # Starship prompt theme
├── tmux/           # Tmux configuration with plugins
├── workmux/        # Tmux workspace manager
├── lazygit/        # Lazygit configuration
├── gitconfig/      # Git configuration
├── opencode/       # OpenCode AI agent config
├── omp-agent/      # OMP agent configuration
├── pi-agent/       # Pi agent setup
├── pi-agent-skills/# Pi agent skill definitions
├── agents/         # General agent configurations
├── .opencode/      # OpenCode local config
├── dotbot/         # Dotbot installer (submodule)
├── install         # Installation script
└── install.conf.yaml # Dotbot configuration
```

## Updating

After making changes:

```bash
./install
```

To add new configurations, update `install.conf.yaml` and run the installer again.

## Tmux Plugins

Tmux plugins are managed as git submodules. The following plugins are included:

- **tpm** - Tmux Plugin Manager
- **catppuccin-tmux** - Catppuccin theme
- **tmux-resurrect** - Session persistence
- **tmux-continuum** - Continuous session saving
- **tmux-sessionx** - Session management
- **vim-tmux-navigator** - Vim-style pane navigation
- And more...

## Notes

- This repository is for Arch Linux with Omarchy
- For macOS configuration, see [ahmed-rezk-dev/dotfiles](https://github.com/ahmed-rezk-dev/dotfiles)
- Configuration files are symlinked, not copied
