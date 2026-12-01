# dotfiles

Ubuntu / macOS / WSL, managed by [chezmoi](https://www.chezmoi.io).

```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin
~/.local/bin/chezmoi -S ~/github/dotfiles init --apply Ziy1-Tan/dotfiles
```

Packages: `Brewfile` (Linux and macOS), `winget.json` and `scoop.json` (Windows, imported from WSL). `bin/check.sh` asserts the install.

Proxy settings, tokens and installer PATH lines go in the untracked `~/.config/zsh/local.zsh`.
