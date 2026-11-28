# homebrew-tap

Homebrew formulae and casks for makeinstall-dev's apps.

| Name | What it is | Install |
|---|---|---|
| [Markraw](https://markraw.makeinstall.dev) | Markdown viewer and editor for macOS (cask) | `brew install --cask makeinstall-dev/tap/markraw` |
| [woma](https://github.com/carlosrberto/woma) | Find, inspect and clean up git worktrees (formula) | `brew install makeinstall-dev/tap/woma` |

Markraw updates itself, so `brew upgrade` leaves it alone unless you run `brew upgrade --cask --greedy markraw`.

The files in `Formula/` and `Casks/` are written by each project's release script; don't edit them by hand.
