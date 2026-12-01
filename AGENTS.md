# AGENTS.md

- chezmoi source is `~/github/dotfiles`; no `~/dotfiles` alias. Repo-only files go in `.chezmoiignore`.
- brew is the only CLI package manager on Linux and macOS; apt only bootstraps it (apt zoxide 0.4.3 on Ubuntu 22.04 recurses on `cd`). Windows: `winget.json` for GUI apps, `scoop.json` for Git and Nerd Fonts.
- `~/.config/zsh/local.zsh` is untracked, created once and may hold secrets; never read, expose or commit it.

## Decisions

- No comments in source files; rationale lives here.
- Zsh load order is load-bearing: plugins needed before `compinit` and ZLE load synchronously; syntax-highlighting and fzf-tab load last.
- Startup avoids forks: use zsh parameters (`$HOMEBREW_PREFIX`, `$OSTYPE`, `${commands[x]:A}`) over subprocesses. The OMZ git plugin stays out because it forked `git version`.
- `compinit -C` skips the `fpath` check (#12). `~/.zshenv` is managed and sets `skip_global_compinit` so Ubuntu's `/etc/zsh/zshrc` doesn't run a second, uncached `compinit`. `bin/check.sh` discards the first startup while zinit clones plugins (#11).
- WSL rebuilds PATH in `.zshenv` from an allowlist after dropping `/mnt/c/*`, because zsh scans every PATH directory at startup (1.8s down to 0.14s). Extend the allowlist for new Windows tools; PowerShell stays because scoop shims call bare `powershell.exe`.
- Codex runs its TUI with `--no-daemon`; the shared daemon gives herdr's SessionStart hook the wrong `HERDR_PANE_ID`.
- The Dock `run_once` script exits if `~/.local/state/dotfiles/macos-dock-initialized` exists, since `run_once` reruns on any script change and the Dock is hand-tuned later. Delete the marker to re-arrange.
- Go comes from brew. Don't export `GOROOT` or `GOPATH` (a shell `GOPATH` overrides `go env -w`); `GOPROXY` lives only in `env.zsh`.
- Nushell sources live in `dot_config/nushell/`. On WSL a nested chezmoi config copies them in file mode to the Windows home, because Windows can't follow symlinks into WSL; it keeps separate state so the outer apply isn't locked, and uses `executable_` plus `umask = 0` because drvfs reports mode 777. Nushell 0.117 ignores `NU_CONFIG_DIR` on Windows, so a `run_once` script sets `XDG_CONFIG_HOME`.
- Apple Music and Raycast are msstore IDs in `winget.json`, with no named package. Magpie comes from the `magpie` scoop bucket until winget has it.
- The gitlint hook passes `--contrib CC1,CT1` because `--contrib` replaces the list in `.gitlint`.
