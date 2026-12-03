# dotfiles

Personal configuration files for macOS development environment.

## Overview

This repository contains configurations for:

- **Neovim** - Modern Vim-based editor with Lua configuration
- **AeroSpace** - macOS tiling window manager
- **opencode** - AI coding assistant configuration
- **Rex** - Terminal multiplexer configuration and pane navigation
- **Claude Code** - AI coding assistant settings, status line and skills
- **Zed** - Code editor settings and keymap

## Components

### Neovim

Located in `home/.config/nvim/` - A fully featured Neovim setup using:
- **Plugin Manager**: [lazy.nvim](https://github.com/folke/lazy.nvim)
- **Key Features**:
  - LSP support with autocomplete (nvim-cmp)
  - Fuzzy finder (Telescope)
  - Syntax highlighting (Treesitter)
  - File explorer (oil.nvim)
  - Git integration (gitsigns, fugitive, neogit)
  - AI assistance (Supermaven)
  - Status line (lualine)
  - Code formatting (conform.nvim)
  - Harpoon for quick file navigation
  - Tokyo Night color theme

See `home/.config/nvim/lua/user/plugins/` for the full list of configured plugins.

### AeroSpace

Located in `home/.config/aerospace/` - macOS tiling window manager configuration:
- Auto-starts at login
- **Keybindings** (examples):
  - `Alt+Shift+Enter` - Open new terminal
  - `Alt+1..0` - Switch to workspace
  - `Alt+Shift+1..0` - Move window to workspace
  - `Alt+h/j/k/l` - Focus window
  - `Alt+Shift+h/j/k/l` - Move window
- Mouse follows focus
- Auto-layout based on monitor orientation

See `home/.config/aerospace/aerospace.toml` for complete configuration.

### opencode

Located in `home/.config/opencode/` - Configuration for the [opencode](https://opencode.ai) AI coding assistant:
- MCP server configurations (Playwright, Pencil)
- Browser automation settings
- Tool integrations

### Rex

Located in `home/.config/rex/init.lua` - Lua configuration for [Rex](https://www.superlogical.com/rex/docs).

Press `Ctrl+A`, release it, then `h`, `j`, `k`, or `l` to focus the pane to the left, below, above, or right. Each move starts with `Ctrl+A`; `Escape` cancels the sequence. Press `Ctrl+A` twice to send a normal `Ctrl+A` to the terminal (for example, to move to the beginning of a shell command).

Press `Ctrl+A`, then `p` or `n` to switch to the previous or next tab.

After editing the file, run `rex config reload`. Default Rex shortcuts remain available. Session data in `~/Library/Application Support/` stays outside this repository.

The installer backs up an existing `~/.config/rex` directory to `rex.backup-<timestamp>` before linking the configuration.

### Claude Code

Located in `home/.claude/` - Configuration for [Claude Code](https://code.claude.com):
- `settings.json` - Model, language, permissions, plugins and status line settings
- `statusline-command.sh` - Status line with model, folder, git branch, context usage, cost and duration
- `skills/` - Personal skills (`find-docs`, `deploying-to-cloud`)

`~/.claude` also holds Claude Code's history, sessions and caches, so it stays a real directory and Stow links only the entries above.

The `autoMode` block in `settings.json` describes private projects, so a git clean filter (`.gitattributes`) strips it from commits while keeping it in the local file. The filter also sorts keys, since Claude Code reorders them when it saves settings. `install.sh` configures the filter; run it on a new machine before committing.

### Zed

Located in `home/.config/zed/` - Configuration for [Zed](https://zed.dev):
- `settings.json` - Editor settings (Vim mode, Tokyo Night theme, panel layout, formatting)
- `keymap.json` - Custom keybindings

`~/.config/zed` also holds Zed's local databases, conversations and temporary files, so it stays a real directory and Stow links only the configuration files above.

## Installation

1. Clone the repository:
```bash
git clone <repo-url> ~/.dotfiles
cd ~/.dotfiles
```

2. Run the install script:
```bash
./install.sh
```

This will install Homebrew, [GNU Stow](https://www.gnu.org/software/stow/) and [jq](https://jqlang.org) if needed, then create symlinks from `home/.config/` into `~/.config/` via Stow.
Entries in `~/.claude` and `~/.config/zed` are linked one by one; existing files are moved to `<name>.backup-<timestamp>` first.

3. Install Neovim plugins:
   - Launch Neovim, lazy.nvim will automatically install plugins

## Requirements

- macOS
- [Homebrew](https://brew.sh/)
- [Neovim](https://neovim.io/) (v0.9+)
- [AeroSpace](https://nikitabobko.github.io/AeroSpace/)
- [opencode](https://opencode.ai)
- [Rex](https://www.superlogical.com/rex/docs)
- [Claude Code](https://code.claude.com)
- [Zed](https://zed.dev)
- [jq](https://jqlang.org)
- Git

## License

Personal dotfiles - feel free to use as reference for your own setup.
