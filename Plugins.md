# Plugins Reference

This page documents every file under `lua/plugins/*.lua` — one section
per file, in alphabetical order (matching the repo's own file listing).
For each: what plugin(s) it configures, what problem it solves, the key
configuration decisions and the reasoning behind them (these files are
heavily commented with rationale — this page surfaces that reasoning
rather than restating the code line by line), and which keymaps/commands
it introduces. Full keymap explanations live on the keymap wiki pages
(`Neovim-Keybindings.md`, `LazyVim-Keybindings.md`,
`Custom-Keybindings.md`) — this page only names what exists so nothing is
silently omitted.

For the underlying resolution logic several of these plugins call into,
see [Utils.md](Utils.md). For the overall architecture and philosophy,
see [Architecture.md](Architecture.md).

## `colorscheme.lua`

Trivial, two-entry spec: sets `folke/tokyonight.nvim`'s `style` to
`"night"`, and tells LazyVim's own colorscheme option to use
`"tokyonight-night"`. No Docker-awareness, no PHP-specific behavior — it
exists purely as the config's visual identity, and is a good example of
the smallest possible file in `lua/plugins/`.

No keymaps or commands.

## `explorer.lua`

A one-line override on top of the `editor.snacks_explorer` LazyVim extra
imported in `lua/config/lazy.lua`: sets `explorer.hidden = true` on
`folke/snacks.nvim`'s options, so dotfiles (`.env`, `.gitignore`, and
similar) are shown by default in the file tree rather than hidden. The
comment notes this can still be toggled per-session with `<A-h>`
(hidden) / `<A-i>` (gitignored) while the explorer window has focus — a
LazyVim/snacks default, not something this config adds.

The rationale, implicit but consistent with the rest of the config: PHP
projects lean heavily on dotfiles that matter day-to-day (`.env`,
`.env.local`, `.nvim-php-docker.json` itself) — hiding them by default
would work against exactly the kind of file you need quick access to in
this workflow.

No keymaps or commands of its own (the toggles above are snacks/LazyVim
defaults).

## `frontend.lua`

Vue/TypeScript linting (ESLint) and formatting (Prettier), Docker-aware
via [`util/docker.lua`](Utils.md#dockerlua) — the frontend mirror of what
`php.lua` does for PHPStan/Pint. Also extends the treesitter
`ensure_installed` list with `javascript`, `typescript`, and `tsx`
parsers, since the `lang.vue` LazyVim extra (imported in
`lua/config/lazy.lua`) only ensures `vue`/`css` grammars on its own.

**Why nvim-lint/conform.nvim instead of the stock `linting.eslint`/
`formatting.prettier` extras:** this is the file's own headline design
decision, called out explicitly in its top comment and mirrored from
`php.lua`'s PHPStan/Pint pattern. An LSP-based ESLint integration is a
long-lived process Neovim talks to directly — there's no seam to make a
*specific request* run inside a different container per invocation the
way a plain CLI command can be rebuilt fresh each time. So ESLint and
Prettier are both wired as one-shot CLI tools instead, going through the
exact same `docker.resolve()` three-way branch (`DockerInfo` /
`nil` / `false`) that PHPStan does — see
[Architecture.md's reuse table](Architecture.md#reuse-across-tools-phpstanpint-vs-phpunit-vs-xdebug-vs-symfony-console-vs-eslintprettier)
for the side-by-side comparison. The stated trade-off: no inline LSP
quick-fixes/hover from ESLint itself (`vtsls`/`vue_ls` still provide that
for type errors) — diagnostics only.

**ESLint specifics:** the linter definition function resolves Docker
context per-buffer, then either shells `./node_modules/.bin/eslint`
inside the resolved container via `docker compose exec -T`, or (locally)
prefers a project-local `./node_modules/.bin/eslint` binary over a global
`eslint` on `$PATH`. The stdin filename passed to ESLint is translated to
its container-side path when Docker is involved, so ESLint's own
config-resolution (which can depend on file path) sees the path it would
actually see if it were reading the file directly inside the container.
A `"No ESLint configuration found"` stderr message is caught and shown
once via `vim.notify_once` rather than repeated on every keystroke-driven
lint run.

**Prettier specifics:** identical shape to the Pint/php-cs-fixer
formatter definition in `php.lua` — `command`/`args`/`cwd` are all
functions re-resolving Docker context per invocation, `stdin = true`
(Prettier reads from stdin with `--stdin-filepath`).

No keymaps or commands — both run automatically on lint/format triggers
(save, or LazyVim's stock format-on-demand keymaps), not via a dedicated
binding.

## `gitsigns.lua`

Configures `lewis6991/gitsigns.nvim` with `current_line_blame = true` and
a custom `current_line_blame_formatter`. The formatter change is the
interesting part: gitsigns' default blame line includes the branch name
(`vim.b.gitsigns_head`), but the comment points out that's identical on
every single line of the buffer — it tells you nothing line-to-line — and
it's already always visible in the statusline anyway (lualine). The
custom formatter instead shows `author:date:commit-summary`, which
*does* vary meaningfully per line and is the actually-useful piece of
information current-line blame exists to surface.

No keymaps or commands — this only changes what the built-in blame
virtual text displays, not how it's triggered.

## `ide-keymaps.lua`

Global (not PHP-specific) PhpStorm-parity navigation keymaps, layered
onto existing nvim/LSP built-ins rather than reimplementing navigation
from scratch. This file is unusual among the plugin files in that it
mixes plain top-level `vim.keymap.set` calls with a returned lazy.nvim
spec — both are necessary, and the file's own header comment explains
why: some of these keys are already claimed by other plugins (`noice.nvim`
owns `Ctrl+B` for smooth doc-window scrollback; `blink.cmp` owns
`Ctrl+Space` for its completion-menu/doc toggle), and lazy.nvim applies
plugin-declared `keys =` entries *after* plain `vim.keymap.set` calls
made at spec-load time — so disabling the conflicting binding and
defining the replacement both have to go through that same `keys =`
mechanism to actually stick; a plain `vim.keymap.set` here would be
silently overwritten later.

What it adds:

- `Alt+Left` / `Alt+Right` — jump back/forward through the jumplist
  (`<C-o>`/`<C-i>` under the hood), set as plain top-level keymaps since
  nothing else claims these keys.
- `Ctrl+E` — a plain (non-fuzzy) `vim.ui.select` list of recently-used
  open buffers, sorted by `lastused`.
- `Ctrl+B` — go to definition, replacing `noice.nvim`'s scroll-back
  binding on that key (disabled via `{ "<c-b>", false, ... }` in the
  `noice.nvim` spec block, then redefined in the `nvim-lspconfig` spec
  block).
- `Ctrl+Space` (insert mode) — signature help, wired through
  `blink.cmp`'s own native `show_signature`/`hide_signature` actions
  (with `'fallback'` at the end matching blink's own default `<C-k>`
  behavior) rather than a raw `vim.lsp.buf.signature_help()` call, and
  with `opts.signature.enabled = true` set explicitly since blink.cmp's
  signature-help feature is off by default as a separate master switch —
  without that flag, the keymap would silently do nothing at all.
- `Ctrl+P` — global, root-aware file search via `LazyVim.pick.open("files")`.

The file's header comment also notes explicitly what it does *not*
attempt: PhpStorm's "double-tap Shift" (Search Everywhere) has no
terminal equivalent at all — a bare Shift keypress sends no keycode in a
terminal, so there's nothing for Neovim to even detect, let alone
double-tap-time — which is why that behavior lives on `Ctrl+P` instead
(the VSCode/Sublime convention for the same kind of search).

## `laravel.lua`

Two things: Blade syntax highlighting, and `adalessa/laravel.nvim` itself
(Artisan/routes/make pickers, Tinker, Eloquent completion), gated so it
only loads for an actual Laravel project.

**Blade highlighting:** `jwalton512/vim-blade`, eager-loaded. Neovim
already resolves `*.blade.php` to filetype `"blade"` on its own (builtin,
no config needed), but there is no treesitter grammar for Blade, and
`laravel.nvim` itself only uses `"blade"` as a lazy-load *trigger*, not a
highlighter — so without this plugin, a `.blade.php` file gets a correct
filetype and precisely zero syntax highlighting. This is explicitly the
same gap Twig has (see [`symfony.lua`](#symfonylua) below), fixed the
same way: a small legacy syntax plugin, eager-loaded rather than fought
into `ft=`-based lazy-loading.

**Laravel detection:** `in_laravel_project()` checks for an `artisan`
file at the current working directory. `laravel.nvim`'s spec sets
`cond = in_laravel_project`, so the plugin only actually activates for
genuine Laravel projects — a non-Laravel PHP project (Symfony, or plain
PHP) never even attempts to load it. This is the concrete implementation
of the README's "loads automatically for any project with an `artisan`
file — no config needed per project" claim.

Keymaps/commands this file adds (all Laravel-only, active only when
`laravel.nvim` has loaded):

- `<leader>ll` — Laravel picker
- `<leader>la` — Artisan picker
- `<leader>lr` — Routes picker
- `<leader>lm` — Make picker
- `<leader>lc` — Custom commands picker
- `<leader>lo` — Resources picker
- `<leader>lh` — Artisan docs
- `<leader>lt` — Code actions
- `<leader>lu` — Artisan hub
- `<leader>lp` — Command center
- `Ctrl+G` — View finder
- `gf` — go to resource under cursor when the cursor is actually on a
  resource reference (`Laravel.app("gf").cursorOnResource()`), falling
  through to plain `gf` otherwise — implemented as an `expr = true`
  mapping so the decision is made per-keypress rather than statically.

## `minimap.lua`

Configures `nvim-mini/mini.map` as a Sublime Text-style always-visible
minimap docked to the right edge, with a scrollbar-style box showing the
current viewport, plus integrations for search matches, diagnostics, and
gitsigns hunks.

The one non-obvious configuration choice, and the reason it's called out
in the file's own comment: this spec explicitly sets `lazy = false`, even
though `defaults.lazy = false` is already this config's global default
for custom plugins (set in `lua/config/lazy.lua`). The reason is that
this particular spec also declares a `keys =` table
(`<leader>um` to toggle the map) — and lazy.nvim treats the *presence* of
a `keys =` table as an implicit lazy-loading trigger, which would
override the global eager-load default silently. Without the explicit
`lazy = false` here, `config()` would run lazily (on first keypress of
`<leader>um`) rather than at startup, which would silently break the
auto-open-on-`VimEnter` behavior below it — the map would simply never
appear until you happened to press the toggle key once.

The auto-open itself: `mini.map` doesn't show itself by default even
after `setup()`, so a one-shot `VimEnter` autocmd calls `map.open()` once
at startup, making it behave like an always-on sidebar rather than an
opt-in feature.

Keymaps: `<leader>um` toggles the minimap open/closed.

## `php-doctrine-repository.lua`

Wiring for the Doctrine entity ↔ repository navigation glyph — the third
gutter glyph this config adds (`"D "`, linked to `DiagnosticHint`,
distinct from method-glyphs' green/blue). This file owns **only**
presentation: sign definition, the recompute autocmds, the `<leader>cd`
keymap, and `:PhpDoctrineRefresh`. All actual resolution logic lives in
[`util/php-doctrine-repository.lua`](Utils.md#php-doctrine-repositorylua) —
see that section for the forward/reverse resolution mechanism itself.

**The judgment call this file documents explicitly:** the underlying
design only specifies glyph placement on the *entity* side (the
`#[ORM\Entity(...)]` attribute line). A repository file has no attribute
of its own to anchor a glyph to — but leaving it with zero visual
indication would make half of this "PhpStorm-style navigation" feature
invisible from the repository side. The fix: a repository file that
appears as a key in the (already-built) reverse index also gets a `"D "`
glyph, placed on its own class declaration line.

**Why this doesn't force the reverse-index build on passive buffer
open:** the reverse index costs a real workspace scan (grep + per-file
LSP resolution across every file mentioning `repositoryClass` —
~74 files in the project this was built against). Rendering a repository
glyph only checks `reverse_index_if_built()` — which never triggers a
build — so opening some unrelated repository file for the first time in a
session shows no `D` glyph until the index has been built by some *other*
means (a `<leader>cd` press, which does call the building
`reverse_index()`). This is a deliberate reading of "lazily built on
first repository-file open": "open" is interpreted as "first attempted
navigation," not literally every `BufEnter`.

**`<leader>cd` behavior:** on an entity's glyphed attribute line, jumps
straight to the already-resolved repository target (no extra LSP round
trip — the location was computed at refresh time). On any other buffer,
it looks up the reverse index by the current buffer's own path, building
the index lazily on first use if it hasn't been built yet this session.
One match jumps directly; more than one shows a `vim.ui.select` picker
(mirroring `php-keymaps.lua`'s `Alt+F6` refactor menu); zero matches is a
silent no-op plus an informational notify, matching
`php-method-glyphs.lua`'s own `<leader>ci` UX for "nothing here."

Same `buflisted`-guard discipline as `php-method-glyphs.lua` (see below)
on the `FileType` autocmd, for the identical recursion-safety reason: the
reverse-index build itself `bufadd`/`bufload`s dozens of hidden PHP
buffers, and without the guard this very autocmd firing for each of them
would be redundant work at minimum.

Keymaps/commands:

- `<leader>cd` — navigate entity → repository, or repository → entity
  (picker if ambiguous)
- `:PhpDoctrineRefresh` — clear the cached reverse index

## `php-keymaps.lua`

PHP-buffer-local refactoring and scaffolding keymaps, all under the
`<leader>c*` prefix, wired onto a mix of native LSP actions and
`gbprod/phpactor.nvim`'s RPC bridge to the running Phpactor language
server. The file's own header comment is explicit that native LSP
navigation (`gd`, `gr`, `gi`, `gy`, `gD`, `K`) already covers "step
into"/"find usage" and is deliberately *not* redefined here — this file
is refactor-and-generate actions only.

A notable historical note preserved in the comments: several of these
Phpactor actions (move/copy class, import statements, etc.) used to be
exposed only through the now-deprecated `phpactor/phpactor` RPC Vim
plugin (`:PhpactorMoveFile` and friends) — a plugin that was never
actually installed in this config, so those commands never worked here
at all. `gbprod/phpactor.nvim` talks to the exact same running Phpactor
LSP server over `workspace/executeCommand` instead, which is the
currently-supported approach upstream recommends in place of that
deprecated RPC plugin.

Keymaps this file adds:

- `<leader>cr` — rename symbol (native `vim.lsp.buf.rename`, updates all
  references)
- `<leader>cm` — move/rename class (Phpactor, updates references)
- `<leader>cy` — copy class
- `<leader>cu` — import class (add `use` statement)
- `<leader>cU` — import all missing classes
- `<leader>ce` — expand class alias to fully-qualified name
- `<leader>cF` — copy fully-qualified class name
- `<leader>cg` — generate getter/setter
- `<leader>cv` — change visibility
- `<leader>ct` — transform (implement contracts, add missing methods, ...)
- `<leader>cx` (normal + visual) — Phpactor context menu (extract
  method/expression on a visual selection — Phpactor has no standalone
  command for these, only the context menu)
- `<leader>cn` — new PHP class/interface/trait/enum, via
  [`util/php-class-create.lua`](Utils.md#php-class-createlua)
- `Alt+Insert` — same as `<leader>cn` (PhpStorm muscle memory)
- `Alt+F6` — refactor menu: a `vim.ui.select` choosing between "Rename
  symbol" and "Move/rename class," combining two of the bindings above
  under PhpStorm's single conventional refactor-menu key

## `php.lua`

The largest and most consequential plugin file in the repo — it's the
core PHP LSP/lint/format/test/debug stack, and the primary place the
[Docker-aware resolution pattern](Architecture.md#docker-aware-resolution)
is put to work. It's organized as six distinct blocks:

**1. Treesitter** — adds `php` and `phpdoc` to `ensure_installed`.

**2. LSP: Intelephense + Phpactor.** Intelephense is the primary language
server (completion, hover, diagnostics, references); Phpactor is
deliberately scoped to *refactor engine only*, with its own LSP
capabilities explicitly nulled out in `on_attach` (`completionProvider`,
`hoverProvider`, `diagnosticProvider`, `signatureHelpProvider`,
`definitionProvider`, `referencesProvider`, `implementationProvider`,
`documentSymbolProvider` are all set to `nil`) to avoid duplicating or
conflicting with Intelephense.

Two Intelephense details worth calling out:

- **`on_new_config` per-project PHP version.** Phpactor already
  auto-detects a project's target PHP version from `composer.json` on
  its own; Intelephense does not — it just uses whatever
  `environment.phpVersion` is statically configured, applying the same
  value to *every* project regardless of what each one actually targets.
  `on_new_config` runs once per resolved project root, before that
  root's client starts, and overrides the version from that project's own
  `composer.json` via [`util/php-version.lua`](Utils.md#php-versionlua).
  The static `phpVersion = "8.5"` in `settings` is only the fallback for
  a project with no PHP constraint at all.
- Standard completion/diagnostics settings (`files.maxSize`,
  `format.enable`, `completion.fullyQualifyGlobalConstantsAndFunctions`,
  `phpdoc.useFullyQualifiedNames`), plus an optional
  `INTELEPHENSE_LICENCE_KEY` env var read into `init_options`.

Phpactor's `init_options` disable a long list of overlapping features —
most notably its **bundled PHPStan/Psalm/php-cs-fixer diagnostic
extensions**, all `enabled: true` by Phpactor's own defaults. The comment
explains exactly why these are turned off: Phpactor runs those tools
directly on the **host** (`%project_root%/vendor/bin/<tool>`), completely
bypassing this config's Docker-aware layer that PHPStan and Pint/
php-cs-fixer are already correctly wired through elsewhere (via
nvim-lint/conform.nvim) — at best redundant, at worst wrong-environment,
and it errors loudly on any project missing a host-local
`vendor/bin/<tool>` binary that only exists inside a container.

There's also a documented, unresolved rough edge: `diagnostic_ignore_codes`
is set to suppress `worse.missing_member` globally, described as
"belt-and-suspenders" because a user-level, *global* Phpactor config
file (`~/.config/phpactor/phpactor.json`, outside this repo's control)
re-asserts some of these enable flags after attach regardless of what
`init_options` sent — confirmed live by testing that a fresh `:lsp
restart` sends the correct `init_options` again, yet the diagnostic
reappears seconds later because some provider re-checks its own global
config independently. `diagnostic_ignore_codes` filters at the very end
of Phpactor's dispatch pipeline, after any provider has already run, so
it isn't vulnerable to that same override.

**3. Mason** — ensures `intelephense`, `phpactor`, and
`php-debug-adapter` are installed.

**4. `gbprod/phpactor.nvim`** — exposes Phpactor's refactor commands via
LSP `workspace/executeCommand`, reusing the Mason-managed `phpactor`
binary directly (`install.bin` pointed at Mason's own install path)
rather than maintaining a second copy, with `lspconfig.enabled = false`
since `nvim-lspconfig` above already owns the actual LSP client
connection.

**5. Linting: PHPStan**, wired through `mfussenegger/nvim-lint`. The
entire linter definition is a **function**, not a static table — re-run
fresh for the buffer being linted every single time, rather than being
fixed once at plugin-load time — following the same reasoning as every
other Docker-aware tool in this config: a static definition can't adapt
to "which container owns *this specific buffer*, right now." It follows
the exact `nil`/`DockerInfo`/`false` three-way branch documented in
[Architecture.md](Architecture.md#fail-loud-dont-guess): local `phpstan`
when `nil`, `docker compose exec -T <service> php vendor/bin/phpstan
analyse --error-format=json ...` when Docker-resolved, and `cmd = "false"`
(the literal Unix `false` binary, always exiting non-zero with no
output) when resolution came back `false` — deliberately **not** falling
back to a local run in that case. The JSON parser translates each
reported file's container path back to a local path via
`docker.to_local_path()` before matching it against the buffer actually
being linted.

**6. Formatting: php-cs-fixer or Pint**, wired through
`stevearc/conform.nvim`. Which tool a project actually uses is
*detected*, not assumed: `detect_tool()` checks for a `pint.json` file at
the resolved container's mount source, since Pint (Laravel's own CLI
wrapper around php-cs-fixer) uses a different binary and a different
config format (`pint.json` vs. `.php-cs-fixer.dist.php`) than plain
php-cs-fixer. Same three-way Docker branch as PHPStan; `command`, `args`,
and `cwd` are all functions, each independently calling
`docker.resolve()` for the buffer being formatted.

**7. Testing: Neotest + PHPUnit**, via `olimorris/neotest-phpunit`.
`phpunit_cmd` resolves Docker context and, when a Docker mount is
present, delegates to
[`bin/docker-phpunit-wrapper.sh`](Utils.md#a-note-on-bindocker-phpunit-wrappersh)
rather than building the invocation inline — the wrapper exists
specifically because `neotest-phpunit`'s own command-building assumes a
local `phpunit` process with a host test path and a host-readable
`--log-junit` output file, neither of which is true once PHPUnit runs
inside a container. When there's no Docker involvement, it still checks
for a Symfony `bin/phpunit` wrapper (symfony/phpunit-bridge) before
falling back to `vendor/bin/phpunit` directly, matching the same
preference order the wrapper script itself uses.

`env()` builds the environment passed to the test run. Locally, it's just
`XDEBUG_MODE`/`XDEBUG_TRIGGER` (set only if `vim.g.php_test_debug` is
armed — see the `<leader>tD` keymap below), since a locally-spawned `php`
process inherits this table directly. In the Docker branch, though, none
of `docker compose exec`'s target process sees the calling process's own
env automatically, so instead of setting `XDEBUG_*` directly, this passes
the entire resolved Docker context as `NVIM_*`-prefixed variables
(`NVIM_DOCKER_ROOT`, `NVIM_DOCKER_SERVICE`, `NVIM_MOUNT_SOURCE`,
`NVIM_MOUNT_TARGET`, `NVIM_DOCKER_BASE_COMPOSE_FILE`,
`NVIM_DOCKER_EXTRA_COMPOSE_FILE`, `NVIM_DOCKER_PROJECT_NAME`,
`NVIM_XDEBUG_TRIGGER`) for the wrapper script to read and re-issue itself
as explicit `-e` flags on the `docker compose exec` call it constructs. A
warning is shown if more than one extra compose overlay resolved for this
buffer, since the wrapper (being POSIX `sh`, no arrays) only forwards the
first one — every real project this was built against needs at most one.

**8. DAP: Xdebug.** Registers the `php` DAP adapter (Mason's
`php-debug-adapter`) and one configuration, `"Listen for Xdebug"`. Both
`pathMappings` and `port` are **function-valued** fields — resolved fresh
by nvim-dap every time a debug session actually *starts*, against
whichever buffer is currently active, rather than computed once at
config-load time. `pathMappings` maps the resolved bind mount's container
target back to its host source — no hardcoded guess like `/var/www/html`
(the comment notes explicitly this used to be wrong for at least two of
the three reference projects, whose containers use different working
directories entirely). `port` reads an optional `xdebug_port` from a
`.nvim-php-docker.json` marker (see
[Configuration.md](Configuration.md#xdebug_port)), falling back to
Xdebug's own default (`9003`) when unset.

Keymaps/commands this file adds:

- `<leader>tD` — toggle a sticky, session-wide Xdebug trigger flag for
  test runs (stays on until toggled off again; used in combination with
  the stock LazyVim/neotest/DAP keymaps `<leader>db`, `<leader>dc`,
  `<leader>tt` to actually step into a test — see `docs/keymaps.md` for
  the full walkthrough of that combined workflow)

## `php-method-glyphs.lua`

Wiring for the PhpStorm-style implements/overrides gutter glyphs — green
`"I "` for a method satisfying an interface or abstract-parent
requirement, blue `"O "` for one overriding a concrete parent method.
Like `php-doctrine-repository.lua`, this file owns only presentation
(sign definitions, recompute autocmds, the navigation keymap, and
`:PhpGlyphsDebug`); all resolution logic lives in
[`util/php-method-glyphs.lua`](Utils.md#php-method-glyphslua).

Sign colors are linked to Neovim's own built-in diagnostic highlight
groups (`DiagnosticOk`, `DiagnosticInfo`) rather than hardcoded hex
values, so the glyphs stay legible and theme-consistent regardless of
which colorscheme is active — a small but deliberate choice that shows up
again in the Doctrine glyph's `DiagnosticHint` color.

**Refresh triggers:** `BufEnter` and `BufWritePost` only — explicitly not
recomputed live per keystroke, since each recompute is a handful of real
LSP round trips (per the comment, this was a deliberate cost/frequency
trade-off in the underlying design). Additionally hooked to `LspAttach`
scoped specifically to the `intelephense` client name: `FileType` can
fire before Intelephense has actually finished attaching (attach is
async), so an immediate `refresh()` at `FileType` time would silently
find no client and produce zero glyphs with nothing to trigger a retry
until the user happens to leave and re-enter, or save, the buffer.
Scoping the `LspAttach` hook to `intelephense` specifically (rather than
any LSP attaching) also avoids a redundant refresh when Phpactor attaches
too — Phpactor has no useful `definitionProvider` for this purpose
anyway, since `php.lua` explicitly nulls it out.

**The `buflisted` recursion guard**, called out at length in the file's
own comment because the failure mode it prevents is genuinely subtle:
this feature's own `resolve_and_load()` helper (in the util module)
`bufadd`/`bufload`s a target file as a hidden, unlisted buffer purely to
run LSP requests against it. Without a guard, *that* buffer load fires
this very `FileType` autocmd, which would then recursively try to
compute glyphs for *that* file too — walking *its* interface/parent chain
and loading *more* files the same way. Multiplied across a real
inheritance-heavy PHP codebase, that recursion blows Neovim's autocmd
nesting limit (`E218`). The fix: skip the whole `FileType` callback
entirely whenever `vim.bo[event.buf].buflisted` is false. Since glyphs
are purely visual, there is genuinely nothing worth computing for a
buffer nobody will ever look at.

**`:PhpGlyphsDebug`** opens a scratch buffer split showing exactly what
resolved and what didn't for the current buffer — every glyph with its
target file/line, every failure with its recorded reason, and (sharing
this single debug surface deliberately, rather than introducing a second
parallel command) the Doctrine entity/repository resolution state for
the same buffer too.

Keymaps/commands:

- `<leader>ci` — jump to the interface/parent method declaration the
  glyph on the current line points to (silent no-op with an
  informational notify if the current line has no glyph)
- `:PhpGlyphsDebug` — show resolved/unresolved glyph state, including
  Doctrine glyph misses, for the current buffer

## `projects.lua`

The project/worktree switcher: `<leader>fp` opens a Telescope picker
listing every repo under `~/projects` *and* their worktrees, flattened
into one list. All discovery/creation logic lives in
[`util/projects.lua`](Utils.md#projectslua); this file is the Telescope
picker UI plus the `:WorktreeCreate` command definition.

The picker itself is built directly against Telescope's lower-level
picker API (`telescope.pickers`, `telescope.finders`,
`telescope.actions`) rather than a higher-level convenience wrapper, with
`previewer = false` and an explicit `layout_strategy = "vertical"` — the
comment explains this is because Telescope's default `horizontal`
strategy always computes a preview pane even when none is defined, and a
project/worktree *name* list has nothing meaningful to preview; the
explicit vertical layout keeps this a clean, properly-bordered centered
dialog regardless of terminal width. The exact same reasoning, and
largely the same code shape, appears again in
[`symfony.lua`](#symfonylua)'s console picker below.

`<CR>` opens the selected entry via `projects.open(path, {new_tab =
false})` (current tab); `Ctrl+T` does the same with `new_tab = true`.

`:WorktreeCreate {branch}` resolves the current tab's *main* repo root
(via `projects.main_repo_root`, not the current worktree's own root),
creates a new worktree of it for `{branch}`, and opens it — `!` (i.e.
`:WorktreeCreate! {branch}`) opens it in a new tab instead of the current
one. This bang-vs-no-bang convention deliberately mirrors the picker's
own `<CR>`/`Ctrl+T` split, described in the file's header as "the
Vimium-style f/F split, expressed as Telescope's own idiom" rather than
inventing a separate convention for the command-line form.

Keymaps/commands:

- `<leader>fp` — open the project/worktree picker
- `:WorktreeCreate {branch}` / `:WorktreeCreate! {branch}` — create and
  open a new worktree of the current tab's repo, current tab or new tab

(`:Wt {query}` is a related but separate command, defined in
`lua/config/autocmds.lua` rather than this file — it does a
directory-name-substring `:cd` across all of `~/projects`, distinct from
this file's `<leader>fp` picker and `:WorktreeCreate`; see
[Architecture.md](Architecture.md#project--worktree-discovery-luautilprojectslua)
and [Configuration.md](Configuration.md) for how it relates.)

## `symfony.lua`

Two independent pieces bundled in one file: Twig syntax highlighting, and
the `<leader>sc` Docker-aware `bin/console` picker.

**Twig highlighting** (`nelsyeung/twig.vim`) is eager-loaded rather than
lazy-loaded on `ft = "twig"` — and the file's comment explains in detail
*why* that specific lazy-load trigger doesn't work for this plugin: Neovim
already resolves a `.twig` file to filetype `"twig"` before this plugin
ever gets a chance to load. Once it does load, though, its own `ftdetect`
immediately *rewrites* that filetype to the compound value
`"html.twig.js.css"` — and lazy.nvim's `ft=` trigger, which is watching
for the plain value `"twig"`, never fires again for a file already open,
because the filetype it's actually watching for has already been
superseded by the time the plugin would otherwise load. Eager-loading
sidesteps the whole race entirely. (Note: `docs/architecture.md` and the
README describe this same reasoning as being about `ft=`-based
lazy-loading "not working for this class of plugin" in general — Blade in
`laravel.lua` gets the identical treatment for the analogous reason.)

**The `<leader>sc` console picker**, backed by
[`util/symfony.lua`](Utils.md#symfonylua): lists every `bin/console`
command (Docker-aware, resolved the same way as everything else),
presented via the same low-level Telescope picker pattern
`projects.lua` uses (`previewer = false`, explicit `vertical` layout,
same stated reasoning about avoiding an unwanted preview pane). Selecting
a command prompts for extra CLI args via `vim.ui.input`, then runs it
through `symfony.run_command()`, which opens a real `:terminal` split.

This file's header comment notes explicitly that it does **not**
consolidate all of this config's Symfony support the way `laravel.nvim`
does for Laravel — there is no single "symfony.nvim"-equivalent plugin
here. The console picker is the one piece that's genuinely
Symfony-specific and self-contained; entity/repository navigation lives
in `php-doctrine-repository.lua`, and general PHP refactoring/navigation
(which Symfony projects use identically to any other PHP project) lives
in `php-keymaps.lua` and `ide-keymaps.lua`.

Keymaps/commands:

- `<leader>sc` — open the `bin/console` command picker

## `visual-multi.lua`

Multi-cursor support via `mg979/vim-visual-multi` (Neovim has no built-in
equivalent). Only one binding is configured: `Alt+J`, mirroring
PhpStorm's "select next occurrence of word under cursor" — press once to
select the word under the cursor, press again to add the next occurrence
as an additional cursor.

The one implementation detail the file calls out: `vim-visual-multi` is a
legacy Vimscript plugin that reads its own configuration
(`g:VM_maps`) at **source time**, not through any lazy.nvim `opts`
mechanism — so the mapping table has to be set in the plugin spec's
`init` function (which lazy.nvim guarantees runs *before* the plugin is
sourced), not in `opts` (which would run too late, after the plugin has
already read `g:VM_maps` once and won't look again).

Keymaps:

- `Alt+J` (normal and visual mode) — select word under cursor / add next
  occurrence as another cursor

---

Between them, these fourteen files implement everything this config adds
on top of stock LazyVim: PHP language tooling (`php.lua`,
`php-keymaps.lua`, `ide-keymaps.lua`), the three gutter-glyph navigation
features (`php-method-glyphs.lua`, `php-doctrine-repository.lua`, and the
Symfony/Laravel console/picker integrations in `symfony.lua`/`laravel.lua`),
frontend tooling (`frontend.lua`), the project/worktree switcher
(`projects.lua`), and a handful of small, self-contained UX plugins
(`colorscheme.lua`, `explorer.lua`, `gitsigns.lua`, `minimap.lua`,
`visual-multi.lua`).
