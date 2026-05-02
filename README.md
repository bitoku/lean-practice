# Lean 4 + Neovim Setup

Development environment for Lean 4 theorem proving with Neovim.

## Prerequisites

- macOS (Apple Silicon)
- Neovim >= 0.12

## What's Installed

### Lean Toolchain

[elan](https://github.com/leanprover/elan) manages the Lean toolchain (similar to rustup for Rust).

- **Lean 4.29.1** (stable)
- **Lake 5.0.0** (build system)
- Toolchain location: `~/.elan/`
- PATH configured in `~/.zprofile` and `~/.profile`

### Neovim Plugin: lean.nvim

[lean.nvim](https://github.com/Julian/lean.nvim) is added to the lazy.nvim plugin spec in `~/.config/nvim/init.lua`. It provides:

- **LSP** — auto-connects to the Lean language server, providing diagnostics, go-to-definition, hover, rename, and code actions
- **Infoview** — displays goal state and tactic information in a side window
- **Syntax highlighting** — via Treesitter (`lean` parser added to `ensure_installed`)

## Key Bindings

| Key | Action |
|-----|--------|
| `<LocalLeader>i` | Toggle infoview window |
| `<LocalLeader>p` | Pause/unpause infoview |
| `gd` | Go to definition |
| `gr` | Go to references |
| `K` | Hover documentation |
| `<leader>rn` | Rename symbol |
| `<leader>ca` | Code action |

`<LocalLeader>` is set to `<Space>`.

## Quick Start

```sh
# Create a new Lean project
lake init my_project

# Open a Lean file
nvim my_project/Main.lean
```

On first open, lazy.nvim will install `lean.nvim` and the Treesitter lean parser automatically.
