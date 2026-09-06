# nvim-php-lazyvim wiki

A [LazyVim](https://github.com/LazyVim/LazyVim)-based Neovim configuration
tailored for PHP/Symfony/Laravel development — Docker-aware tooling,
multi-project/worktree navigation, and PhpStorm-style ergonomics on top of
Neovim's own editing model.

Everything here is validated against three real, anonymized project shapes
(referred to throughout as **Project A**, **Project B**, and **Project C**)
rather than one single assumed layout — see [Architecture](Architecture.md)
for what each one looks like and why that matters.

## How the config works

- **[Architecture](Architecture.md)** — the deep dive: lazy.nvim bootstrap,
  every LazyVim extra this repo imports and why, and the central
  "Docker-aware resolution" mechanism the whole config is built around.
- **[Plugins](Plugins.md)** — what every file in `lua/plugins/` configures
  and the reasoning behind the key choices made in each.
- **[Utils](Utils.md)** — the public API of every module in `lua/util/`
  (the shared logic the plugin files build on) and who consumes it.
- **[Configuration](Configuration.md)** — a practical how-to for pointing
  this config at your own projects: the marker-file format, extending
  Docker resolution with a new convention, and adapting it to a project
  shape this repo doesn't already know about.

## Keybindings

Keymaps in this config come from three layers, each documented on its own
page so you know exactly which one you're looking at:

- **[Neovim Keybindings](Neovim-Keybindings.md)** — Neovim/Vim's own
  built-in defaults, independent of LazyVim or this repo.
- **[LazyVim Keybindings](LazyVim-Keybindings.md)** — everything LazyVim
  itself adds by default, scoped to exactly the extras this repo enables
  (telescope, snacks explorer, docker, test.core, dap.core,
  treesitter-context, illuminate, claudecode, vue).
- **[Custom Keybindings](Custom-Keybindings.md)** — everything this repo
  adds, changes, or overrides on top of the two above, with explicit call-outs
  wherever a custom mapping shadows a Neovim or LazyVim default.
