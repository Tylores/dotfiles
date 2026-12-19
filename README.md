# Core Architecture & Development Workflows

This repository manages a terminal-centric engineering environment. The architecture deliberately avoids heavy, background-orchestrated abstraction layers in favor of explicit, file-based configurations and crisp tool boundaries.

## System Ecosystem & Package Layout
The workspace is fully modularized and symlinked to the `$HOME` root using **GNU Stow**. 

```text
~/dotfiles/
├── bootstrap          # Central dependency installer & stow loop
├── git/               # Git configs, aliases, and global ignores
├── nvim/              # Neovim lua configuration (IDE layer)
├── tmux/              # Tmux session management and window rules
├── shell/             # Zsh core profile configurations
├── bin/               # Custom local scripts (stowed to ~/.local/bin)
└── botfiles/          # AI Agent operational skill playbooks
```

## Bootstrap

```shell
git clone git@github.com:Tylores/dotfiles.git ~/dotfiles
cd ~/dotfiles && ./bootstrap
```

Bootstrap also refreshes Copilot/Claude rule and skill mappings from `botfiles/.gemini/config/rules/*.md` and `botfiles/.gemini/config/skills/*/` so agent instruction links stay aligned with the current set.

## Safety & Conflict Handling

The `bootstrap` script runs non-destructive safety checks before stowing packages:
* **Symlink Tree Safety**: If a parent directory is already stowed, files under it are skipped to prevent modifying files within the dotfiles repository itself.

## Workflow Guides & Reference Manuals

Deep-dives and keyboard guides for the principal layers of the development stack are available here:
- **Tmux & Session Picker Guide**: [tmux/README.md](file:///home/tylor/dotfiles/tmux/README.md) details how the `scry` multi-window session engine is architected.
- **Neovim & Motion Guide**: [nvim/README.md](file:///home/tylor/dotfiles/nvim/README.md) hosts the keybind cheat sheets for class/function jumps, page scrolling, and LSP actions.

## WSL cleanup before VHD compaction

Use `dev-clean` to prune common development caches in `~/dev` (or a custom directory), run conservative Docker cleanup by default, and trim reclaimable filesystem sectors.

```shell
dev-clean
```

Use `--dry-run` to preview deletions, `--no-docker` to skip Docker pruning, and `--docker-aggressive` for full unused Docker data cleanup (includes volumes).

## Container Workflow

### build and run

```shell
gh repo read-file -R Tylores/dotfiles Dockerfile -o .
wslc build -t pde:latest .
wslc run -it -v /var/run/docker.sock:/var/run/docker.sock --name dev-box --net=host pde:latest
```

### stop

```shell
wslc stop dev-box
```

### start and connect

```shell
wslc start dev-box
wslc exec -it dev-box /bin/zsh
```
