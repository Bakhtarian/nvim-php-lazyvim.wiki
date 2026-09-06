# Architecture

This page is the deep-dive into *how* nvim-php-lazyvim actually works under
the hood: how the config boots, why each LazyVim "extra" was imported, and
above all how the "Docker-aware resolution" pattern — the single idea this
whole config is built around — is implemented and reused across every tool
that needs to know which container owns the file you're editing.

Everything here is validated against three real, anonymized projects the
config is built against day to day:

- **Project A** — a Symfony monorepo: `backend/`, `website/`, `manager/`
  (and others) as separate git repos living under one umbrella directory,
  with a `.worktrees/<ticket>/` convention and a *generated* Docker Compose
  overlay per worktree.
- **Project B** — a Symfony microservices monorepo, one repo with a
  `services/<name>/` layout, and `_worktrees/<ticket>/` worktrees that each
  carry a full copy of `docker-compose.yml`.
- **Project C** — a Laravel project using plain sibling-directory worktrees
  (e.g. `Core-dev3442-<slug>` next to `Core`).

None of these three shapes is hardcoded anywhere in the config. Every piece
of resolution logic below is written as an ordered list of independent,
self-verifying checks, so it keeps working for a fourth project shape you
bring yourself — see [Configuration.md](Configuration.md) for how to extend
it.

## Bootstrap: lazy.nvim and `lua/config/lazy.lua`

`init.lua` does nothing but `require("config.lazy")`. That file
(`lua/config/lazy.lua`) is the standard LazyVim bootstrap: it clones
`lazy.nvim` into `stdpath("data")` on first run if it isn't there yet,
prepends it to the runtimepath, then calls `require("lazy").setup(...)`
with a `spec` table describing every plugin source to load, in order:

```lua
require("lazy").setup({
  spec = {
    { "LazyVim/LazyVim", import = "lazyvim.plugins" },
    { import = "lazyvim.plugins.extras.editor.telescope" },
    { import = "lazyvim.plugins.extras.editor.snacks_explorer" },
    { import = "lazyvim.plugins.extras.lang.docker" },
    { import = "lazyvim.plugins.extras.test.core" },
    { import = "lazyvim.plugins.extras.dap.core" },
    { import = "lazyvim.plugins.extras.ui.treesitter-context" },
    { import = "lazyvim.plugins.extras.editor.illuminate" },
    { import = "lazyvim.plugins.extras.ai.claudecode" },
    { import = "lazyvim.plugins.extras.lang.vue" },
    { import = "plugins" },
  },
  ...
})
```

The first import (`LazyVim/LazyVim`) pulls in the entire stock LazyVim
starter (its own defaults, keymaps, autocmds, and base plugin set). Every
line after it is either an official LazyVim "extra" this config opts into,
or the final `{ import = "plugins" }`, which loads every file under
`lua/plugins/*.lua` — this repo's own layer on top of stock LazyVim.

### Why each extra is imported

Each import in `lazy.lua` carries an inline comment explaining the
reasoning; here's the expanded version of each:

- **`editor.telescope`** — Telescope is the fuzzy picker used everywhere
  custom in this config: the project/worktree switcher
  ([`plugins/projects.lua`](Plugins.md#projectslua)), the Symfony console
  picker ([`plugins/symfony.lua`](Plugins.md#symfonylua)), and
  `laravel.nvim`'s own pickers. LazyVim can run with `snacks.picker`
  instead by default in newer versions, but this config's custom pickers
  are all written directly against Telescope's picker API
  (`telescope.pickers`, `telescope.finders`, etc.), so the extra is
  imported explicitly to guarantee it's present and configured as the
  active picker.
- **`editor.snacks_explorer`** — the file explorer LazyVim ships via
  `snacks.nvim`. Imported so [`plugins/explorer.lua`](Plugins.md#explorerlua)
  has something to layer its `hidden = true` override onto.
- **`lang.docker`** — Dockerfile/`docker-compose.yml` filetype support
  (syntax, LSP if configured). Since this entire config revolves around
  Docker Compose files as the anchor for service resolution, editing those
  files with real language support is a first-class need, not an
  afterthought.
- **`test.core`** — pulls in `neotest` and its core UI/keymaps
  (`<leader>tt` and friends). This config only adds the PHPUnit adapter
  wiring on top of it in `plugins/php.lua`; the actual test-runner UI is
  entirely stock LazyVim.
- **`dap.core`** — pulls in `nvim-dap` and `nvim-dap-ui`, the debug adapter
  protocol core LazyVim wires up generically. This config only adds the
  PHP/Xdebug adapter and a Docker-aware configuration on top
  (`plugins/php.lua`'s DAP section, and see
  [Docker-aware resolution](#docker-aware-resolution) below).
- **`ui.treesitter-context`** — a sticky header showing the enclosing
  function/class declaration while you scroll through a long method body.
  Called out specifically because long Symfony controller/service classes
  are exactly the case where losing sight of "which method am I even in"
  becomes a real problem.
- **`editor.illuminate`** — highlights other references to the symbol
  under the cursor. Paired with the sticky context header above: together
  they answer "where am I" and "what else touches this" without extra
  keypresses.
- **`ai.claudecode`** — Claude Code IDE integration. The comment is
  explicit that this rides your *existing* `claude` CLI/subscription, not
  a separately metered API key — worth calling out because it's easy to
  assume any AI extra bills per-token.
- **`lang.vue`** — Vue + TypeScript language support: `vue_ls`/`vtsls` LSP
  servers, treesitter grammars, and a JS debug adapter. Imported for the
  LSP and treesitter pieces only. The comment is explicit that this
  extra's own `linting.eslint` and `formatting.prettier` sibling extras
  are **deliberately not imported** — those are LSP-based ESLint and
  host-only Prettier, and neither can be resolved per-container the way a
  plain CLI invocation can (see
  [Reuse across tools](#reuse-across-tools-phpstanpint-vs-phpunit-vs-xdebug-vs-symfony-console-vs-eslintprettier)
  below). ESLint/Prettier are hand-rolled Docker-aware instead, in
  [`plugins/frontend.lua`](Plugins.md#frontendlua), following the exact
  same pattern as PHPStan/Pint in `plugins/php.lua`.

### Defaults, install, and performance settings

Below the `spec` table, `lazy.lua` sets three more things worth noting:

- `defaults.lazy = false` — this repo's *own* custom plugins
  (`lua/plugins/*.lua`) load eagerly at startup by default, not lazily.
  This matters concretely for at least one plugin
  ([`plugins/minimap.lua`](Plugins.md#minimaplua)), which explicitly sets
  `lazy = false` itself as a defensive measure against a `keys =` table
  implicitly overriding this default.
- `defaults.version = false` — always use the latest git commit of every
  plugin rather than pinning to tagged releases, since many plugins here
  have stale/broken tagged releases relative to their `main` branch.
- `performance.rtp.disabled_plugins` — a short list of built-in Vim
  runtime plugins (`gzip`, `tarPlugin`, `tohtml`, `tutor`, `zipPlugin`)
  disabled for a small startup-time win; unrelated to the Docker/PHP
  tooling but standard LazyVim starter hygiene.

## Docker-aware resolution

This is the architectural core of the entire config, implemented in
[`lua/util/docker.lua`](Utils.md#dockerlua) and its single public entry
point, `M.resolve(filepath)`.

### The problem it solves

In a multi-project, multi-worktree PHP setup, "run PHPStan" or "start a
debug session" is not one command — it depends entirely on:

1. Whether *this specific project* runs its PHP inside Docker Compose at
   all.
2. Which of possibly several Compose services in that project's
   `docker-compose.yml` is the one that actually runs the buffer's PHP
   code (a monorepo can have `client_api`, `manager_api`, `worker`, ...,
   all built from the same codebase).
3. Which worktree you're currently editing in, since a worktree can be
   backed by its own separate running container stack — running the
   *main checkout's* container against a worktree's file would silently
   lint/test/debug against the wrong code and the wrong dependencies.

A naive approach — assume host tools, or assume a fixed container name —
breaks the moment any of these three vary. This config's answer is a
single function, `docker.resolve(filepath)`, that every Docker-aware
feature calls, and that returns one of exactly three outcomes:

- a fully resolved `DockerInfo` table (service name, workdir, bind mount,
  compose file layers, ...) — "run it in this container, here's how",
- `nil` — no Docker Compose project was found anywhere above this file at
  all, so callers should fall back to running the tool locally on the
  host, or
- `false` — a Compose project *was* found nearby, but which service owns
  this file couldn't be pinned down. See
  [Fail loud, don't guess](#fail-loud-dont-guess) below: this is not the
  same as `nil`, and callers must not treat it as one.

### Walking up from the buffer, never from `getcwd()`

`resolve()` starts at `vim.fn.fnamemodify(filepath, ":p:h")` — the
buffer's own directory — and walks upward looking for
`docker-compose.yml` / `docker-compose.yaml` / `compose.yml` /
`compose.yaml`, up to 50 parent directories. It never consults
`vim.fn.getcwd()`.

This single decision is what makes worktrees "just work" for Project B's
convention without any special-casing: a `_worktrees/<ticket>/` directory
that carries its own full copy of `docker-compose.yml` is *found first*,
before the walk ever reaches the main checkout's copy further up the
tree — because the walk starts at the file, not at whatever directory
Neovim happened to be launched from.

### The four resolution fallbacks, in order

Once a compose root is found, `resolve()` tries to pin down the actual
**service** name via four independent strategies, tried strictly in this
order — the first one that produces a name Docker Compose actually
recognizes wins:

#### 1. `$PHP_DOCKER_SERVICE` environment variable

```lua
local env_service = os.getenv("PHP_DOCKER_SERVICE")
```

An explicit, session-wide override. If set, it is always trusted *and
still verified* against `docker compose config` (see
[Verification, never blind trust](#verification-never-blind-trust)
below) — if the named service turns out not to be valid in this compose
root, resolution fails loudly rather than silently ignoring the
override. This is the escape hatch of last resort: it works for exactly
one project/service pairing at a time (it's a single global env var),
so it's best suited to a single-project session, not the multi-project
day-to-day this config is designed for.

#### 2. Generated worktree overlay (Project A's convention)

Implemented in `project_a_worktree_override(root, bufdir)`. This matches
a buffer living under `.worktrees/<dir>/` where the repo root also has a
matching `.worktrees/compose.<ticket>.yml` file — the generated overlay
Project A's own `/wt` workflow produces per ticket.

The tricky part: `<dir>` (the worktree directory's own name) can carry a
role suffix beyond the bare ticket id, e.g. `mt-1203-backend` or
`mt-1203-client`, because a single ticket can spawn more than one
worktree for different roles. The resolver doesn't know the suffix
vocabulary in advance, so it tries dash-separated *prefixes* of the
directory name, **longest first**, against real generated overlay
files on disk:

```lua
local parts = vim.split(wt_dir, "-", { plain = true })
for i = #parts, 1, -1 do
  local ticket = table.concat(vim.list_slice(parts, 1, i), "-")
  local overlay = root .. "/.worktrees/compose." .. ticket .. ".yml"
  if vim.fn.filereadable(overlay) == 1 then
    local service = "proj_" .. ticket:gsub("^proj%-", ""):gsub("-", "_") .. "_api"
    return service, { overlay }
  end
end
```

So `mt-1203-backend` tries `mt-1203-backend` first (no matching overlay),
then falls back to `mt-1203` (matches) — the ticket id is whatever
longest-to-shortest prefix actually has a generated file on disk, not a
fixed number of dash-separated segments. The resolved service name
follows a fixed transform (`<ticket>` → `proj_<ticket_with_dashes_as_underscores>_api`),
and the overlay file becomes one of the `-f` compose file layers this
resolution keeps track of.

#### 3. `.nvim-php-docker.json` marker file

Implemented in `find_marker_service(root, bufdir)`. This searches for a
`.nvim-php-docker.json` file, walking from the buffer's own directory up
to (and including) the compose root — closest wins. This is the escape
hatch that exists specifically for Project A's *main checkout*: it has
several Compose services (`client_api`, `manager_api`, ...) that all
front the exact same `backend/` source directory, so no path-segment
naming convention can tell them apart — there is genuinely no way to
derive the right one from the file path alone, and this is the intended
place to say so explicitly. The full field reference for this file is
in [Configuration.md](Configuration.md#marker-file-field-reference).

#### 4. `services/<name>/...` → `<name>-service` path convention

Implemented in `guess_service(root, bufdir)`. This is Project B's
convention: monorepo services live at `services/<name>/...`, and the
matching compose service is named `<name>-service`. The resolver walks
the buffer's relative path from the segment *closest to the file* toward
the compose root, trying each path segment both as-is and with a
`-service` suffix appended, verifying each candidate against Compose
before accepting it:

```lua
for i = #segments, 1, -1 do
  for _, candidate in ipairs({ segments[i], segments[i] .. "-service" }) do
    local cfg = probe_service(root, nil, candidate, {})
    if cfg then
      return candidate, cfg
    end
  end
end
```

This is the only one of the four fallbacks that's a *heuristic* rather
than an explicit marker/override — and it's deliberately last in the
order, since strategies 1–3 are all unambiguous when present, while this
one can in principle produce a false positive if a path segment happens
to coincidentally match a real (but wrong) service name. In practice,
this is mitigated by the fact that every candidate still has to pass
verification.

### Verification, never blind trust

No matter which of the four strategies produces a candidate service
name, it is **always** run through `probe_service()`, which shells out to:

```
docker compose config --format json <candidate>
```

and checks that the JSON output actually contains a `services.<candidate>`
key. Nothing is used just because a heuristic produced it. This has two
purposes:

1. It catches every wrong guess before any real command runs against it —
   a typo'd marker, a stale env var, a heuristic segment that happens to
   look plausible but isn't real.
2. Naming the service **explicitly** on the `docker compose config`
   invocation sidesteps Compose **profile gating**. A plain
   `docker compose config --services` (no explicit name) only lists
   services whose profiles are currently active, which in a real-world
   compose file hides most services by default. Asking about one named
   service directly bypasses that filtering entirely.

### Fail loud, don't guess

This is the single most important design decision in the whole file, and
it's called out explicitly in the source comments as something learned
the hard way: **a previous version of this file silently fell back to
running the local/host tool whenever service detection failed.** That
produced results from the wrong PHP version, against the wrong
`phpstan.neon`/`.php-cs-fixer.dist.php`, with *no indication anything was
wrong* — PHPStan or PHPUnit would just run, produce plausible-looking
output, and that output would be quietly meaningless.

The fix is a third return value. `M.resolve()` returns:

- `DockerInfo` table — resolution succeeded, run it in this container.
- `nil` — no compose project was found anywhere near this file at all;
  it is legitimate to fall back to a local/host tool here, because
  Docker genuinely isn't in the picture for this file.
- `false` — a compose root **was** found, but the service inside it
  could not be pinned down. Callers **must not** fall back to a local
  tool in this case. An error notification has already been shown by
  `resolve()` itself; the caller's job is just to make the underlying
  command visibly fail too (see the `cmd = "false"` pattern below), not
  to paper over it with a plausible-but-wrong local run.

Every Docker-aware tool in this config follows this exact three-way
branch. For example, `plugins/php.lua`'s PHPStan linter definition:

```lua
if info == false then
  return { cmd = "false", args = {}, stdin = false, ignore_exitcode = true, parser = parser }
end
if info then
  -- build the `docker compose exec ...` command
end
-- info == nil: fall back to a bare local `phpstan` invocation
```

Using the real Unix `false` binary as the "cmd" when resolution failed
is a deliberate, minimal way to make the linter visibly produce no
useful diagnostics (since it always exits non-zero and prints nothing)
without needing bespoke error-surfacing machinery in every single tool
integration — the *notification* already told the user what's wrong;
the linter/formatter itself just needs to not silently pretend to have
worked.

### Reuse across tools: PHPStan/Pint vs PHPUnit vs Xdebug vs Symfony console vs ESLint/Prettier

Every one of these goes through `docker.resolve()` and the exact same
three-way branch, just adapted to how that particular tool is invoked:

| Tool | Where it's wired | What it does with the result |
| --- | --- | --- |
| PHPStan (nvim-lint) | `plugins/php.lua` | Builds `docker compose exec -T <service> php vendor/bin/phpstan analyse ...` when Docker, `false` when unresolved, bare `phpstan` locally when `nil` |
| PHP-CS-Fixer / Pint (conform.nvim) | `plugins/php.lua` | Same three-way branch; additionally auto-detects Pint vs. php-cs-fixer by checking for `pint.json` at the resolved mount source (see [Plugins.md](Plugins.md#phplua)) |
| PHPUnit (neotest-phpunit) | `plugins/php.lua` + [`bin/docker-phpunit-wrapper.sh`](Utils.md#a-note-on-bindocker-phpunit-wrappersh) | Passes resolution info as `NVIM_*` env vars into a POSIX shell wrapper, since `docker compose exec` won't forward the plugin's own env directly and the wrapper has to translate host↔container test paths and JUnit output |
| Xdebug (nvim-dap "Listen for Xdebug") | `plugins/php.lua` | `pathMappings` and `port` are **functions**, re-resolved fresh every time a debug session starts (not a static table computed once) — see below |
| Symfony console picker | `util/symfony.lua` / `plugins/symfony.lua` | Same resolution, then either `docker compose exec -T <service> php bin/console ...` (for the piped JSON listing) or the same without `-T` (for the interactive terminal run) |
| ESLint (nvim-lint) | `plugins/frontend.lua` | Identical shape to PHPStan: Docker branch runs `./node_modules/.bin/eslint` inside the container via `exec -T`, local branch prefers a local `./node_modules/.bin/eslint` over a global one |
| Prettier (conform.nvim) | `plugins/frontend.lua` | Identical shape to Pint/php-cs-fixer |

The reason `pathMappings` and the Xdebug `port` are functions rather than
static values deserves emphasis: nvim-dap resolves any function-valued
configuration field **at the moment a debug session actually starts**,
against whichever buffer is currently active. A static table computed
once at config-load time would be wrong the instant you switch from
editing a file in the main checkout to editing one inside a worktree with
a different bind-mount target — there is no single correct
`pathMappings` value for the whole Neovim session. Resolving it fresh
per-session-start, from `docker.resolve()` against the active buffer,
is what lets breakpoints correctly translate a container path like
`/srv/app/src/Foo.php` (Project B) back to its host equivalent, without
ever hardcoding a guess like `/var/www/html` that happens to be right
for one project and wrong for the others.

### One-shot CLI tools over LSP-based ones

A recurring, deliberate choice across this config: wherever Docker
awareness matters, the linter/formatter is a **one-shot CLI-based** tool
(`nvim-lint`, `conform.nvim`) rather than an LSP server. This is called
out explicitly in `plugins/frontend.lua`'s own header comment:

> Deliberately a one-shot CLI linter (nvim-lint) rather than LazyVim's
> stock LSP-based `linting.eslint` extra: an LSP is a long-lived process
> nvim talks to directly, which can't be resolved into "run inside
> whichever container owns this buffer" per invocation the way a plain
> command can.

An LSP server is a single long-lived process that Neovim starts once (per
project root) and keeps talking to indefinitely — there's no natural hook
to say "actually, run *this specific request* inside a different
container" on a per-buffer, per-invocation basis. A one-shot CLI
invocation, by contrast, is just an argv list built fresh every time it
runs, so it can trivially be prefixed with `docker compose exec -T
<service>` and pointed at whatever container `docker.resolve()` decided
owns *this* buffer *this* time. The trade-off is real and stated plainly:
you lose LSP-native inline quick-fixes/hover from ESLint itself (Vue/TS
type errors still get that, from `vtsls`/`vue_ls`), in exchange for
diagnostics that are always run in the correct environment.

## Project & worktree discovery (`lua/util/projects.lua`)

The second load-bearing piece of infrastructure, used by the
`<leader>fp` picker and `:WorktreeCreate`/`:Wt` commands. Full API
reference is in [Utils.md](Utils.md#projectslua); this section explains
the mechanism.

### Discovering projects: a bounded `find`, not a registry

`M.discover_projects()` shells out to:

```
find <root> -maxdepth 3 -name .git -type d \
  -not -path '*/.worktrees/*' -not -path '*/node_modules/*' -not -path '*/vendor/*'
```

against `M.root` (`~/projects`, resolved through `fs_realpath` up front —
`~/projects` is commonly itself a symlink, e.g. to `/projects`, and GNU
`find` refuses to descend into a bare symlink argument passed without a
trailing slash, so resolving it once here keeps every downstream `find`
call and path-prefix comparison working off the real, traversable path).

`-maxdepth 3` is not an arbitrary number: it's exactly the depth needed
to discover Project A's umbrella-directory shape
(`my_project/backend/.git`, `my_project/website/.git`, ...) as
independent entries, while also picking up a plain single-repo project
like Project B at a shallower depth. There is no special-casing for "this
is an umbrella project" anywhere — it's simply what a bounded `find`
naturally returns, and a fresh clone dropped anywhere under `~/projects`
is immediately visible with zero registration step.

### Discovering worktrees: ask git, don't guess a directory shape

`M.discover_worktrees(project_path)` runs:

```
git -C <project_path> worktree list --porcelain
```

and parses git's own authoritative output rather than guessing a
directory-naming convention. This is precisely why the same function
works, unmodified, across three genuinely different worktree layouts:
Project A's nested `.worktrees/<ticket>/`, Project B's nested
`_worktrees/<ticket>/`, and Project C's flat sibling
`Core-dev3442-<slug>` next to `Core`. Whatever convention created a
worktree, `git worktree list` already knows about it — there's nothing
for this config to detect independently.

### `main_repo_root`: `--git-common-dir`, not `--show-toplevel`

`M.main_repo_root(cwd)` deliberately uses:

```
git -C <cwd> rev-parse --path-format=absolute --git-common-dir
```

rather than `git rev-parse --show-toplevel`. The latter would report a
*worktree's own root* when run from inside one — not useful when you
want "the main checkout this worktree belongs to" (needed by
`:WorktreeCreate` to always create new worktrees relative to the primary
repo, regardless of which worktree you happen to be inside right now).
`--git-common-dir` always points at the one shared `.git` directory
regardless of which checkout you're standing in. `--path-format=absolute`
matters too: without it, `--git-common-dir` prints a path *relative to
`cwd`*, and resolving that against Neovim's own (possibly different) cwd
would silently produce a path in the wrong place entirely.

### Creating worktrees: convention-detection, not project-specific automation

`M.create_worktree(project_path, branch)` picks nested
`.worktrees/<branch>/` if that directory already exists in the target
repo (Project A's shape), otherwise falls back to a plain sibling
`../repo-branch` directory. It deliberately stops there — it does
**not** attempt to replicate Project A's own `make wt-hosts` /
`wt-migrate` / `wt-composer` / `wt-jwt` setup steps. Creating the git
worktree and opening it in Neovim is kept generic and project-agnostic;
any Docker/database/hosts-file setup specific to a project's own tooling
remains a manual step you run yourself afterward, outside this config.

## Philosophy

Three principles run through every file described above:

1. **Convention-detection over configuration.** There is no per-project
   config file anywhere in this repo. Every mechanism — Docker service
   resolution, worktree discovery, project discovery, Laravel vs. Symfony
   detection, Pint vs. php-cs-fixer detection — is an ordered set of
   checks against the filesystem or `git`'s own state, not a hand-written
   mapping the user has to keep in sync. Dropping a new repo under
   `~/projects`, or opening a file inside a new worktree, "just works"
   with zero registration step in the overwhelming majority of cases (see
   [Configuration.md](Configuration.md) for the minority that need the
   marker-file escape hatch).
2. **Docker-first correctness: never silently fall back to a wrong local
   tool.** The `nil`/`false` distinction in `docker.resolve()`, and every
   caller's discipline about respecting it, exists entirely to prevent
   the specific failure mode this config was rewritten to avoid: a tool
   running successfully, producing plausible output, against the wrong
   PHP version and the wrong dependency tree, with no indication anything
   was wrong. Silence is only acceptable when Docker genuinely isn't
   involved (`nil`); ambiguity is always reported (`false`).
3. **One-shot CLI tools over LSP-based ones, wherever Docker-awareness
   matters.** An LSP server's long-lived-process model has no natural
   seam for "resolve the target container fresh, per request." A CLI
   invocation, rebuilt from scratch every time it runs, does. This is why
   PHPStan/Pint/PHPUnit/ESLint/Prettier are all wired through
   `nvim-lint`/`conform.nvim` rather than their LSP-server equivalents,
   even where an LSP-based alternative exists and would offer richer
   in-buffer UX — Docker-awareness wins that trade-off in this config's
   design.

See [Plugins.md](Plugins.md) for a per-file tour of every plugin
definition that implements this, [Utils.md](Utils.md) for the full API
reference of the resolver modules themselves, and
[Configuration.md](Configuration.md) for how to adapt any of this to a
project shape of your own.
