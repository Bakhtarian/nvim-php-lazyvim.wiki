# Custom Keybindings

This page documents **only the keymaps this repo itself adds, changes, or
removes** on top of stock Neovim and LazyVim. For everything else — `gd`,
`gr`, `K`, `<leader>ff`, `<leader>sg`, neotest's `<leader>tt`, DAP's
`<leader>db`/`<leader>dc`, etc. — see
[Neovim-Keybindings.md](Neovim-Keybindings.md) and
[LazyVim-Keybindings.md](LazyVim-Keybindings.md). Where a mapping below
*shadows* one of those defaults, it's called out explicitly so it doesn't
look like a bug when it behaves differently than the vanilla docs say.

Unless noted otherwise, "Mode" is Normal and there is no filetype
restriction.

## PhpStorm-style global navigation

Source: `lua/plugins/ide-keymaps.lua`. These are global — not PHP-specific
— aimed at reproducing PhpStorm muscle memory on top of Neovim/LSP
built-ins rather than inventing new behavior.

| Key | Mode | Description |
| --- | --- | --- |
| `Ctrl+B` | Normal | Go to definition (`vim.lsp.buf.definition`) |
| `Alt+Left` | Normal | Jump back through the jumplist (`<C-o>`) |
| `Alt+Right` | Normal | Jump forward through the jumplist (`<C-i>`) |
| `Ctrl+Space` | Insert | Show LSP signature help |
| `Ctrl+E` | Normal | Recent/open buffers, sorted by last use, as a plain (non-fuzzy) list |
| `Ctrl+P` | Normal | Global file search (Telescope, root-aware) |

**Why:** PhpStorm users reach for `Ctrl+B` (go to definition) and
`Alt+Left`/`Alt+Right` (navigation history) constantly; `Ctrl+E` mirrors
PhpStorm's "recent files"; `Ctrl+P` mirrors the VSCode/Sublime convention
for a global fuzzy-file-search key, standing in for PhpStorm's
"double-tap Shift" (Search Everywhere) — which has **no terminal
equivalent at all**: a bare Shift keypress sends no keycode in a terminal,
so there is nothing to bind or double-tap-detect.

**Gotchas / shadowed defaults — read this before you go looking for the
old behavior:**

- **`Ctrl+B` shadows Neovim's built-in "scroll one page backward"** (the
  counterpart to `Ctrl+F`, which is untouched). After this config loads,
  `Ctrl+B` no longer pages up in Normal mode — use `Ctrl+U` (half-page up)
  instead. It also specifically disables **noice.nvim's** own `Ctrl+B`
  binding (smooth scroll-back through LSP hover/doc windows) — that
  binding is defined via a plugin `keys` table, and lazy.nvim applies
  `keys=`-declared mappings *after* plain `vim.keymap.set` calls run at
  spec-load time, so a plain `vim.keymap.set("n", "<C-b>", ...)` here would
  have been silently overwritten by noice's own binding. Disabling
  noice's key and defining the replacement both had to go through the same
  `keys=` mechanism to actually stick — that's why this one specific
  mapping lives inside a `return { ... }` plugin spec instead of a bare
  `vim.keymap.set` at the top of the file, unlike the two below it.
- **`Ctrl+Space` (insert mode) shadows blink.cmp's own default binding**,
  which normally toggles the completion menu / docs. blink.cmp already
  auto-shows completions as you type regardless of this key, so handing
  the whole key over to signature help costs little — and it falls
  through to blink's original behavior (`fallback`) whenever there is no
  signature to show/hide, matching blink's own default `<C-k>` semantics.
  Also note: blink.cmp's signature-help *feature* is off by default
  (a separate master switch from the keymap) — this config turns it on;
  without that, the key would silently do nothing, with no error to debug.
- **`Ctrl+E` shadows Neovim's built-in "scroll window down one line."**
  That native behavior is gone in Normal mode; use the mouse wheel or
  `Ctrl+D`/`Ctrl+F` to scroll down instead.
- `Alt+Left`/`Alt+Right`/`Ctrl+P` don't shadow any Neovim or LazyVim
  default — those keys are unbound out of the box.
- PhpStorm's `Ctrl+Shift+F` ("Find in Path") is **not** custom to this
  repo — it's stock LazyVim's `<leader>sg` / `<leader>/` (root-aware
  ripgrep live-grep) and `<leader>sG` (same, scoped to cwd instead of
  project root). Mentioned here only because people go looking for it
  under the PhpStorm mapping and won't find a literal `Ctrl+Shift+F` bound
  anywhere in this repo.

PHP-specific refactor/scaffolding keys (`Alt+F6`, `Alt+Insert`) are *not*
in this file — they live in `lua/plugins/php-keymaps.lua` instead (below),
because they need `phpactor.nvim`, which only loads for PHP buffers.

## PHP refactoring & scaffolding

Source: `lua/plugins/php-keymaps.lua`. **Buffer-local, `ft = "php"` only.**
Native LSP navigation (`gd`, `gr`, `gi`, `gy`, `gD`, `K` — all LazyVim
defaults) already covers "step into" / "find usage" and is intentionally
not redefined here; everything in this table is refactor/scaffolding
flavored instead, under the `<leader>c` (code) group.

| Key | Mode | Filetype | Description |
| --- | --- | --- | --- |
| `<leader>cr` | Normal | php | Rename symbol (native LSP `vim.lsp.buf.rename`, updates all references) |
| `<leader>cm` | Normal | php | Move/rename class (Phpactor, updates references) |
| `<leader>cy` | Normal | php | Copy class |
| `<leader>cu` | Normal | php | Import class (add `use` statement) |
| `<leader>cU` | Normal | php | Import all missing classes |
| `<leader>ce` | Normal | php | Expand class alias to fully-qualified name (FQCN) |
| `<leader>cF` | Normal | php | Copy fully-qualified class name |
| `<leader>cg` | Normal | php | Generate getter/setter (Phpactor accessor generation) |
| `<leader>cv` | Normal | php | Change visibility |
| `<leader>ct` | Normal | php | Transform (implement contracts, add missing methods, ...) |
| `<leader>cx` | Normal + Visual | php | Phpactor context menu — extract method/expression when a visual selection is active |
| `<leader>cn` | Normal | php | New PHP class/interface/trait/enum, namespaced from `composer.json` |
| `Alt+Insert` | Normal | php | Same as `<leader>cn` (PhpStorm muscle memory for "New") |
| `Alt+F6` | Normal | php | Refactor menu: pick "Rename symbol" or "Move/rename class" from one key |

**Why Phpactor over LSP-native for most of these:** `<leader>cr` (rename)
is the one action native LSP already does well, so it stays a plain
`vim.lsp.buf.rename` call. Everything else (`cm`/`cy`/`cu`/`cU`/`ce`/`cF`/
`cg`/`cv`/`ct`/`cx`) routes through `gbprod/phpactor.nvim`'s RPC bridge to
the same Phpactor language server this config's LSP client already runs,
via `workspace/executeCommand`. This deliberately replaces the older,
now-deprecated `phpactor/phpactor` Vim RPC plugin approach (`:PhpactorMoveFile`
etc.) — that plugin was never actually installed in this config, so those
commands never worked at all; `phpactor.nvim` talks to the same server
over a supported, non-deprecated path.

**`<leader>cn` / `Alt+Insert`** call into `lua/util/php-class-create.lua`:
it prompts for a type (final class, abstract class, interface, trait, pure
enum, string-backed enum, int-backed enum), then a name, resolves the
correct namespace by parsing `composer.json`'s PSR-4 `autoload`/
`autoload-dev` mappings against the current directory, writes the new
file with a `declare(strict_types=1);` header and the right skeleton, and
drops you into insert mode inside the generated body.

**`Alt+F6`** exists because PhpStorm's own Alt+F6 opens a single refactor
menu covering both rename and move — this reproduces that one-key
workflow via `vim.ui.select` instead of making you remember two separate
keys (`<leader>cr` vs `<leader>cm`).

**Extract method/expression** are exposed only through `<leader>cx`'s
context menu because Phpactor doesn't expose them as standalone commands
of their own.

None of the keys in this table shadow a Neovim or LazyVim default — they
are all previously-unbound `<leader>c*` combinations, `Alt+F6`, or
`Alt+Insert`.

## PHP navigation glyphs (implements/overrides, Doctrine entity ↔ repository)

Two related but separately-implemented gutter-glyph features, both
**buffer-local to `ft = "php"`**, both recomputed on `BufEnter`/
`BufWritePost` (not live per keystroke — each recompute costs LSP round
trips) plus on `LspAttach` specifically for intelephense (FileType can
fire before intelephense has actually attached, since attach is async).

### Implements/overrides glyphs — `lua/plugins/php-method-glyphs.lua`

A green **"I "** gutter glyph marks a method satisfying an abstract
requirement (an interface method, or an abstract parent method); a blue
**"O "** glyph marks a method overriding a concrete parent method.

| Key / Command | Mode | Filetype | Description |
| --- | --- | --- | --- |
| `<leader>ci` | Normal | php | On a glyphed line: jump to the interface/parent method it implements or overrides |
| `:PhpGlyphsDebug` | Ex command | php | Show what did/didn't resolve for the current buffer's implements/overrides *and* Doctrine glyphs (shared debug surface, see below) |

If the cursor isn't on a glyphed line, `<leader>ci` is a silent no-op with
an informational `vim.notify` rather than an error.

### Doctrine entity ↔ repository glyphs — `lua/plugins/php-doctrine-repository.lua`

A third gutter color, **"D "**, linking a Doctrine entity's
`#[ORM\Entity(repositoryClass: X::class)]` attribute line to its
repository class, and back.

| Key / Command | Mode | Filetype | Description |
| --- | --- | --- | --- |
| `<leader>cd` | Normal | php | On an entity's glyphed attribute line: jump to its repository. On a repository's class-declaration line: jump to the entity that declares it (or a picker, if more than one entity does) |
| `:PhpDoctrineRefresh` | Ex command | any | Clear the cached repository→entity reverse index — the next `<leader>cd` (or buffer open) rebuilds it |

**The load-bearing nuance here:** the entity→repository direction
(forward) is cheap and resolved per-buffer directly from that file's own
attribute. The **reverse** direction (repository→entity) requires a
workspace-wide scan — Doctrine doesn't put anything on a repository class
itself pointing back at its entity — so it's backed by a
**lazily-built, session-cached index that only gets built by the first
`<leader>cd` press inside a repository file**, not eagerly at startup and
not just from opening/viewing a repository file passively. This is a
deliberate design choice (see the comments in
`lua/plugins/php-doctrine-repository.lua`): the scan touches every entity
file in the project (~74 files in the reference project), so it's gated
behind an actual navigation attempt rather than firing on every
`BufEnter` of every PHP file, which would otherwise repeatedly re-trigger
recursive glyph recomputation across dozens of hidden buffers and risk
hitting Neovim's autocmd nesting limit (`E218`). Practically: **the first
`<leader>cd` you press on a repository file in a session will feel slower
than every subsequent one** — that's the index build, not a bug. A
repository file's own "D " glyph on its declaration line also won't
appear until that index exists (either from a prior `<leader>cd` in the
session, or the buffer being re-entered/saved afterward) — this is why
the repository-side glyph is deliberately never used to *trigger* the
first index build, only to display its result once something else has
already built it.

`:PhpGlyphsDebug`'s output includes a "Doctrine:" section covering both
directions (forward-glyph target, and reverse-index status/entries) —
Doctrine resolution deliberately shares this one debug command rather
than getting a second, parallel command to remember.

## Symfony console picker

Source: `lua/plugins/symfony.lua`.

| Key | Mode | Scope | Description |
| --- | --- | --- | --- |
| `<leader>sc` | Normal | global (works from any buffer under a project with `bin/console`) | Docker-aware `bin/console` command picker (Telescope) |
| `<CR>` | Insert + Normal, inside the picker | picker-local | Select a command, prompt for extra args, run it in a terminal split |

**Why:** the Symfony equivalent of Laravel's Artisan picker — Symfony has
no single all-in-one plugin the way `laravel.nvim` exists for Laravel, so
this is a small hand-rolled Telescope picker in `lua/util/symfony.lua`
instead.

**Docker-vs-local nuance:** command listing and execution both go through
`util/docker.lua`'s container resolution — if the buffer's project runs in
Docker, `bin/console list --format=json` and the chosen command both run
via `docker compose exec` inside the resolved service, using an explicit
in-container path for `bin/console` rather than relying on
`docker compose exec`'s default working directory. That default-cwd
shortcut was tried and abandoned: it matches the main checkout but is
**not guaranteed for a generated per-worktree overlay service**, which
failed identically whether or not the container was actually running.
If Docker resolution comes back ambiguous/fails, `list_commands` returns
an error surfaced via `vim.notify` rather than silently falling back to
a host-local `php bin/console` — this config's Docker resolution never
silently guesses wrong, it errors loudly instead (same philosophy as the
PHPStan/Xdebug integrations below).

## Testing & Xdebug

Source: `lua/plugins/php.lua`.

| Key | Mode | Filetype | Description |
| --- | --- | --- | --- |
| `<leader>tD` | Normal | any (global toggle, not buffer-local) | Toggle a sticky, session-wide flag that arms Xdebug for the *next* test run(s) |

`<leader>tt` and friends (neotest) and `<leader>db`/`<leader>dc`/etc.
(nvim-dap) are **stock LazyVim keymaps, not custom to this repo** — they
are not documented here — but `<leader>tD` only makes sense alongside
them, so the intended workflow is:

1. `<leader>db` — set a breakpoint
2. `<leader>dc` — start listening for Xdebug (pick the debug config — see
   the callout below, this matters)
3. `<leader>tD` — arm the Xdebug trigger (toggles ON; stays on until
   toggled back off — it's sticky, not one-shot)
4. `<leader>tt` — run the test

**Why `<leader>tD` has to exist at all:** a normal `docker compose exec`
does **not** forward host environment variables into the container. Without
this toggle, a breakpoint set via nvim-dap's "Listen for Xdebug" config is
never reached even though the DAP session itself starts up fine — there's
nothing telling Xdebug inside the container to actually activate for that
particular test run. Toggling `<leader>tD` on sets `XDEBUG_MODE=debug` /
`XDEBUG_TRIGGER=1` for the *local* (non-Docker) run path directly; for the
Docker path, those get forwarded as `NVIM_`-prefixed env vars that
`bin/docker-phpunit-wrapper.sh` reads back and re-issues as `-e` flags on
the `docker compose exec` call, since the wrapper's own env isn't
forwarded into the container either. Either way, whether the Xdebug PHP
extension is actually installed and `xdebug.client_host` can actually
reach this host from inside the container remains that project's own
container image configuration — outside this repo's control.

**Load-bearing gotcha called out in the source comments:** `<leader>dc`
(stock LazyVim/nvim-dap, not custom here) offers a choice between **two**
similarly-named debug configs. Pick **"Listen for Xdebug"** — that's this
config's own entry, defined in `lua/plugins/php.lua`. It is Docker-aware:
its `pathMappings` translates the container's file paths back to this
host via `lua/util/docker.lua`'s bind-mount discovery, and its `port`
reads an optional `"xdebug_port"` from a project's `.nvim-php-docker.json`
marker file, falling back to Xdebug's own default (`9003`) when unset.
The *other* entry, **"PHP: Listen for Xdebug"**, is
`mason-nvim-dap.nvim`'s auto-registered generic default — same port, but
**no path translation**. Picking that one for a Dockerized project means
a breakpoint *appears* to connect (the DAP session starts) but **never
visibly stops**, because the container's file paths don't map back to
files nvim has open. There is no keymap difference between the two —
they only differ in the picker list `<leader>dc` shows — which is exactly
why this trips people up.

## Docker/project/worktree navigation

Source: `lua/plugins/projects.lua` (keymap + `:WorktreeCreate`) and
`lua/config/autocmds.lua` (`:Wt`).

| Key / Command | Mode | Scope | Description |
| --- | --- | --- | --- |
| `<leader>fp` | Normal | global | Telescope picker listing every repo under `~/projects`, flattened together with each repo's own worktrees |
| `<CR>` | Insert + Normal, inside the picker | picker-local | Open the selected project/worktree in the **current** tab |
| `Ctrl+T` | Insert + Normal, inside the picker | picker-local | Open the selected project/worktree in a **new** tab |
| `:WorktreeCreate {branch}` | Ex command | global | Create a git worktree of the current tab's repo for `{branch}` and open it in the current tab |
| `:WorktreeCreate! {branch}` | Ex command | global | Same, but opens the new worktree in a new tab |
| `:Wt {query}` | Ex command | global | `:cd` the **whole session** into the first worktree under `~/projects` whose directory name substring-matches `{query}` (case-insensitive); prompts with `vim.ui.select` if more than one matches |

**Why `<leader>fp` exists:** switching between multiple repos and their
worktrees (a common pattern with per-ticket worktrees) had no built-in
Telescope source — `lua/util/projects.lua` implements the discovery logic
(both "sibling directory" worktree conventions and "nested under
`.worktrees`/`_worktrees`" conventions, since different projects in the
reference setup use different layouts) and this picker just presents it.

**Why `Ctrl+T` specifically inside this picker:** it's scoped to the
Telescope prompt buffer only — it does **not** shadow a global `Ctrl+T`
binding (Neovim's default `Ctrl+T` is "pop the tag stack," but that
mapping only applies outside of an active Telescope prompt; inside the
picker, Telescope owns the keymap namespace and `Ctrl+T` here is this
config's own addition to it for "open in new tab").

**`:Wt` is a real whole-session `:cd`** (not `:lcd`/`:tcd`), so the file
explorer, Telescope's root-aware pickers, and any `:terminal` all follow
the move. It deliberately doesn't affect Docker/LSP project-root
resolution — `lua/util/docker.lua`'s resolution was never cwd-based to
begin with, so `:Wt` is purely a navigation convenience layered on top,
not something either of those subsystems depend on.

## Laravel

Source: `lua/plugins/laravel.lua`. **Only loads for actual Laravel
projects** — gated on an `artisan` file existing at the cwd (everything
else is presumed Symfony or plain PHP). Filetype trigger: `php`, `blade`
(plus eager-loading on `BufEnter composer.json`).

| Key | Mode | Description |
| --- | --- | --- |
| `<leader>ll` | Normal | Laravel picker |
| `<leader>la` | Normal | Artisan picker |
| `<leader>lr` | Normal | Routes picker |
| `<leader>lm` | Normal | Make picker |
| `<leader>lc` | Normal | Custom commands picker |
| `<leader>lo` | Normal | Resources picker |
| `<leader>lh` | Normal | Open Artisan documentation |
| `<leader>lt` | Normal | Code actions |
| `<leader>lu` | Normal | Artisan hub |
| `<leader>lp` | Normal | Command center |
| `Ctrl+G` | Normal | View finder |
| `gf` | Normal | Go to the Laravel resource under the cursor |

**`gf` is a conditional override, not a blanket one:** it's an
`expr`-mode mapping that checks `Laravel.app("gf").cursorOnResource()`
first. When the cursor is on something `laravel.nvim` recognizes as a
resource reference (a view name string, a route name, etc.), it runs
Laravel's own `gf` resource-jump command instead; otherwise it falls
through to vanilla `gf` (go to file under cursor) unchanged. So `gf`'s
normal behavior is preserved everywhere it isn't a recognized Laravel
resource reference — this is intentionally *not* a hard shadow of the
builtin.

All the `<leader>l*` pickers use Telescope as their provider (set via this
plugin's `opts.features.pickers.provider = "telescope"`), matching the
Telescope-based UI used everywhere else in this config (project picker,
Symfony console picker, etc.).

## Frontend / Vue

Source: `lua/plugins/frontend.lua`. **This file defines no keymaps at
all.** It wires Docker-aware ESLint (via `nvim-lint`, one-shot CLI rather
than an LSP-based linter) and Docker-aware Prettier (via `conform.nvim`)
for `javascript`/`javascriptreact`/`typescript`/`typescriptreact`/`vue`
buffers — both triggered automatically (on lint / on save), the same
Docker-resolution pattern PHPStan and Pint use in `lua/plugins/php.lua`,
just with nothing bound to a key to invoke them directly. Vue/TS LSP
navigation itself (`vtsls`/`vue_ls`, enabled via LazyVim's `lang.vue`
extra) is stock LazyVim, not custom to this repo.

## Git

Source: `lua/plugins/gitsigns.lua`. **This file defines no custom
keymaps either** — gitsigns' hunk-navigation/stage/preview keymaps
(`]h`, `[h`, `<leader>ghs`, etc.) are all stock LazyVim defaults, untouched
here. The only customization in this file is non-keymap: it turns on
`current_line_blame` and replaces the default blame line formatter, which
used to always show the current branch name (`vim.b.gitsigns_head`) —
identical on every line in a buffer and therefore useless as per-line
information, and redundant besides since lualine's statusline already
shows the branch. The replacement formatter shows `author:date:commit
summary` instead, which actually varies line-to-line.

## UI

| Key | Mode | Source | Description |
| --- | --- | --- | --- |
| `<leader>um` | Normal | `lua/plugins/minimap.lua` | Toggle the Sublime-style minimap (mini.map) |

**Why `<leader>um` is defined the way it is:** `mini.map` is set `lazy =
false` explicitly, *despite* also declaring a `keys` table — normally a
plugin with only a `keys` table would be lazy-loaded on first keypress,
which here would delay `config()` running past `VimEnter` and silently
break the plugin's auto-open-at-startup behavior (mini.map doesn't
auto-show itself; this config opens it once at startup via a `VimEnter`
autocmd so it behaves like an always-on sidebar, and `<leader>um` is
purely the on/off toggle on top of that).

**Explorer note (not a custom keymap):** `lua/plugins/explorer.lua` sets
`hidden = true` on `snacks.nvim`'s explorer (dotfiles like `.env`/
`.gitignore` shown by default). The explorer's own `Alt+H` (toggle
hidden) / `Alt+I` (toggle gitignored) session-local toggles are
**snacks.nvim's own stock bindings**, not something this repo defines —
they're only worth mentioning here because the `hidden = true` default
they toggle *is* this repo's choice.

## Multi-cursor

Source: `lua/plugins/visual-multi.lua`.

| Key | Mode | Description |
| --- | --- | --- |
| `Alt+J` | Normal + Visual | Select the word under the cursor; press again to add the next occurrence of it as another cursor |

**Why:** Neovim has no built-in multi-cursor support at all, so this pulls
in `mg979/vim-visual-multi` and remaps its "Find Under" / "Find Subword
Under" actions onto `Alt+J`, mirroring PhpStorm's "select next occurrence"
gesture. Implementation note (not a keymap-behavior issue, but explains
why this lives in `init` rather than `opts`): `vim-visual-multi` is a
legacy Vimscript plugin that reads its own `g:VM_maps` global config table
at *source* time, so it has to be set in the plugin spec's `init`
function — which lazy.nvim guarantees runs before the plugin loads —
rather than `opts`, which would run too late.

## General (`lua/config/keymaps.lua`)

**This file is effectively empty** in the current repo — it contains only
the standard LazyVim scaffold comment and defines no keymaps of its own.
Every custom keymap in this config lives in the plugin files documented
above instead (most PHP-specific ones need `phpactor.nvim`/LSP clients
that are only available from within a plugin spec's `opts`/`config`, and
the IDE-navigation ones need `keys=`-table ordering to reliably beat
other plugins' own default bindings — see the `Ctrl+B` gotcha above).

## Commands (not bound to a key)

A few custom Ex commands exist alongside the keymaps above and are easy
to miss since they're invoked by name rather than a keybinding:

| Command | Source | Description |
| --- | --- | --- |
| `:IntelephenseClearCache` | `lua/config/autocmds.lua` | Deletes intelephense's on-disk caches (`stdpath("data")/intelephense` and `/tmp/intelephense`) and restarts its client(s). Fixes a *silent* startup crash: a stale or version-incompatible cache can make intelephense hang during `initialize` with no stdout/stderr/LSP error at all — `gr`/`gd`/completion just quietly stop working, and `:LspInfo` shows no attached client (or one that never attaches) |
| `:PhpDockerRefresh` | `lua/util/docker.lua` | Clears the cached Docker Compose service resolution, forcing the next PHPStan/Pint/PHPUnit/console-picker/Xdebug invocation to re-resolve which container owns the current buffer |
| `:PhpGlyphsDebug` | `lua/plugins/php-method-glyphs.lua` | See [PHP navigation glyphs](#php-navigation-glyphs-implementsoverrides-doctrine-entity--repository) above |
| `:PhpDoctrineRefresh` | `lua/plugins/php-doctrine-repository.lua` | See [PHP navigation glyphs](#php-navigation-glyphs-implementsoverrides-doctrine-entity--repository) above |
| `:WorktreeCreate {branch}` / `:WorktreeCreate! {branch}` | `lua/plugins/projects.lua` | See [Docker/project/worktree navigation](#dockerprojectworktree-navigation) above |
| `:Wt {query}` | `lua/config/autocmds.lua` | See [Docker/project/worktree navigation](#dockerprojectworktree-navigation) above |
