# Utils Reference

This page documents every module under `lua/util/*.lua` — the logic layer
this config's plugins are built on top of. Each section covers a module's
public API (the functions it puts on its `M` table), the problem it
solves, and which plugin file(s) consume it. For the *mechanism and design
reasoning* behind Docker resolution and project discovery in particular,
see [Architecture.md](Architecture.md#docker-aware-resolution) — this page
is the API reference; that page is the narrative explanation.

## `docker.lua`

**Consumed by:** [`plugins/php.lua`](Plugins.md#phplua) (PHPStan, Pint/
php-cs-fixer, PHPUnit, Xdebug DAP config), [`plugins/frontend.lua`](Plugins.md#frontendlua)
(ESLint, Prettier), [`util/symfony.lua`](#symfonylua) (and transitively
[`plugins/symfony.lua`](Plugins.md#symfonylua)).

This is the most important module in the whole config — everything
Docker-aware routes through it. Its full design reasoning (the four
fallback strategies, the "fail loud" philosophy, why resolution walks up
from the buffer instead of `getcwd()`) is covered in depth in
[Architecture.md](Architecture.md#docker-aware-resolution). This section
is the API-level reference.

### Public API

```lua
M.resolve(filepath) -> DockerInfo | nil | false
M.to_container_path(info, local_path) -> string
M.to_local_path(info, container_path) -> string
M.compose_flags(info) -> string[]
M.realpath(path) -> string
M.clear_cache()
```

#### `M.resolve(filepath)`

The single entry point. Given the absolute path of a buffer, returns:

- a `DockerInfo` table on success,
- `nil` if no `docker-compose.yml`/`compose.yml` (or `.yaml` variants) was
  found anywhere above the file — callers should fall back to a local/host
  tool,
- `false` if a compose project was found nearby but the owning service
  couldn't be determined — callers must **not** fall back to a local
  tool; an error has already been shown via `vim.notify`.

Results are cached per `root|bufdir` key in a module-local
`resolve_cache` table, cleared automatically on `DirChanged` and manually
via `:PhpDockerRefresh` (see [Utils.md `M.clear_cache()`](#mclear_cache)
below).

The returned `DockerInfo` shape:

```lua
---@class DockerInfo
---@field root string             directory containing the base compose file
---@field base_file string        the base compose file's name (e.g. "compose.yml")
---@field service string          compose service name
---@field workdir string          the service's working directory inside the container
---@field mount {source:string, target:string}|nil  bind mount covering workdir
---@field compose_files string[]  extra `-f <file>` overlay layers, absolute paths
---@field project_name string|nil  explicit `-p <name>` override
---@field xdebug_port number|nil  explicit Xdebug client_port override
```

**Resolution order** (first verified match wins — see
[Architecture.md](Architecture.md#the-four-resolution-fallbacks-in-order)
for the full walkthrough of each):

1. `$PHP_DOCKER_SERVICE` env var override.
2. Project A-style generated worktree overlay
   (`.worktrees/compose.<ticket>.yml`).
3. `.nvim-php-docker.json` marker file, searched upward from the buffer's
   directory.
4. `services/<name>/` → `<name>-service` path convention.

Every candidate — regardless of which strategy produced it — is verified
against `docker compose config --format json <candidate>` before being
trusted (`probe_service`, a local helper). Naming the service explicitly
this way also sidesteps Compose *profile* gating, which otherwise hides
most services from a bare `docker compose config --services`.

**Working directory / bind mount inference** (`primary_mount`, a local
helper): if the compose file declares `working_dir:` explicitly, the
matching bind mount is the one whose `target` prefixes it. If no
`working_dir:` is declared at all (common — many projects leave it to the
image's own Dockerfile `WORKDIR`, which `docker compose config` does not
surface), the resolver falls back to the sole directory bind mount when
there's exactly one unambiguous candidate. If neither condition is met, a
warning is shown and `workdir` comes back `nil` — path translation for
that service will be unreliable, and the warning says so.

#### `M.to_container_path(info, local_path)` / `M.to_local_path(info, container_path)`

Translate an absolute path between host and container using the resolved
`info.mount`. Both are prefix-based string translations guarded by
`vim.startswith`. If there's no mount info, the input path is returned
unchanged — a deliberately "sane failure mode": the container-side
command will fail loudly with a file-not-found rather than silently
touching the wrong file.

Both go through the module's internal `realpath()` first (see
[Symlink normalization](#symlink-normalization-and-marker-file-format)
below) — comparing raw, non-realpath'd strings across the two path
"routes" a buffer name and a `docker compose config` bind-mount `source`
arrive by would silently fail to match whenever a symlink sits between
`~/projects` and its real target.

#### `M.compose_flags(info)`

Builds the `-p <name>` (when `info.project_name` is set — see
[`project_prefix`](Configuration.md#project_prefix)) and `-f <file>` flag
list for callers constructing a raw `docker compose ...` invocation
themselves (`util/symfony.lua` uses this directly). Internally reuses the
same `compose_file_flags()` logic `resolve()` uses to build its own
verification commands — the base compose file must always be listed
explicitly alongside any overlay, since passing *any* `-f` flag disables
Compose's default-file auto-discovery entirely.

#### `M.realpath(path)`

Public wrapper around the internal symlink-resolution helper, exposed for
callers (e.g. `bin/docker-phpunit-wrapper.sh`'s Lua-side caller in
`plugins/php.lua`) that need to compare a path against `docker.lua`'s own
internally-normalized paths using the identical normalization.

#### `M.clear_cache()`

Empties `resolve_cache`. Bound to the `:PhpDockerRefresh` user command
(defined at the bottom of `docker.lua` itself) and to the `DirChanged`
autocmd, so a manual `:cd`/`:Wt` invalidates stale resolution results
automatically.

### Symlink normalization and marker-file format

A private `realpath()` helper (backing `to_container_path`/
`to_local_path`/`M.realpath`) resolves symlinks via `vim.uv.fs_realpath`.
This exists because local paths reach this module through more than one
route — a Neovim buffer name, versus a bind-mount `source` reported by
`docker compose config` — and those two routes don't always agree on
which side of a symlink they're phrased from (the canonical example
throughout this repo: `~/projects` symlinked to `/projects`). Comparing
raw strings across those routes silently fails the moment a symlink is
involved, so every path that will ever be compared or prefix-stripped is
funneled through this first.

**Marker file format** (`.nvim-php-docker.json`, read by the private
`find_marker_service()`):

```json
{
  "service": "app",
  "compose_files": ["docker/dev.override.yml"],
  "project_prefix": "core",
  "xdebug_port": 9004
}
```

- **`service`** (required) — the only mandatory field. The compose
  service name to trust for every file at or below this marker's
  directory.
- **`compose_files`** (optional) — extra `-f` overlay layers needed
  *specifically* for a service that only exists once that overlay is
  applied (a custom, non-`/wt`-generated per-worktree environment).
  Entries are resolved relative to the compose root unless already
  absolute.
- **`project_prefix`** (optional) — see
  [`resolve_project_name`](#resolve_project_name-and-project_prefix)
  below.
- **`xdebug_port`** (optional) — an override for the DAP "Listen for
  Xdebug" configuration's port, read by `plugins/php.lua`'s
  function-valued `port` field. See
  [Configuration.md](Configuration.md#xdebug_port) for the full workflow.

The marker is searched for starting at the buffer's own directory and
walking upward to (and including) the compose root — **closest wins**,
so a more specific marker deeper in the tree can override one set nearer
the root.

### `resolve_project_name` and `project_prefix`

For a project whose own tooling computes its Docker Compose *project
name* dynamically per worktree (rather than a fixed name, or Compose's
own directory-basename default), a marker's `project_prefix` field
triggers `resolve_project_name(root, prefix)`:

```lua
local function resolve_project_name(root, prefix)
  local result = run({ "git", "rev-parse", "--abbrev-ref", "HEAD" }, root)
  ...
  local branch = vim.trim(result.stdout or "")
  ...
  return prefix .. "-" .. slugify_branch(branch)
end
```

This produces `<prefix>-<slugified current branch>`, matching the exact
algorithm a project's own per-worktree Compose wrapper script would use to
compute its `STACK_ID`. The slugification (`slugify_branch`) lowercases
the branch name, strips a leading `feature/`, `feat/`, `fix/`, or
`chore/` prefix, collapses runs of non-alphanumeric characters to a
single `-`, trims leading/trailing dashes, and caps the result at 30
characters.

This is deliberately a **best-effort convenience**, not a "fail loud"
path like service resolution: if `root` isn't a git checkout, or the
branch can't be determined (`rev-parse` fails, or resolves to a detached
`HEAD`), `resolve_project_name` simply returns `nil` and the caller
proceeds without a `-p` override — falling back to Compose's own default
project-name resolution. Without a correct `project_prefix`, though, that
default resolution can silently target the wrong (or no) container
instead of a specific worktree's actual running stack, which is why the
marker field exists at all.

### Worktree overlay detection (Project A)

`project_a_worktree_override(root, bufdir)` implements fallback #2 (see
[Architecture.md](Architecture.md#2-generated-worktree-overlay-project-as-convention)
for the full explanation of the longest-prefix-first ticket-matching
algorithm). Its output feeds directly into `resolve()`'s
`candidate_service`/`candidate_files` pair, exactly like the marker-file
fallback's output does — both are "found a candidate before ever reaching
the path-convention guess," just from different sources.

### Service verification against `docker compose config`

`probe_service(root, base_file, candidate, compose_files)` is the single
choke point every candidate service name passes through, regardless of
which fallback produced it:

```lua
local cmd = { "docker", "compose" }
vim.list_extend(cmd, compose_file_flags(base_file, compose_files))
vim.list_extend(cmd, { "config", "--format", "json", candidate })
local result = run(cmd, root)
```

A non-zero exit, or JSON output missing `.services.<candidate>`, is
treated as "not a real service" — the candidate is rejected and
resolution either moves to the next candidate or fails loudly, depending
on which stage of `M.resolve()` produced it (see
[Architecture.md's "fail loud" section](Architecture.md#fail-loud-dont-guess)).

## `projects.lua`

**Consumed by:** [`plugins/projects.lua`](Plugins.md#projectslua) (the
`<leader>fp` picker and `:WorktreeCreate`), and
[`config/autocmds.lua`](Plugins.md) (`:Wt`, which reimplements its own
directory-walking rather than calling into this module — see the note in
[Configuration.md](Configuration.md#the-one-thing-thats-structural-projects)).

### Public API

```lua
M.root                                  -- ~/projects, realpath'd
M.discover_projects() -> ProjectEntry[]
M.discover_worktrees(project_path) -> ProjectEntry[]
M.main_repo_root(cwd) -> string|nil
M.create_worktree(project_path, branch) -> string|nil, string|nil
M.open(path, opts)
```

`ProjectEntry` is `{ name: string, path: string, is_worktree: boolean }`.

#### `M.root`

`vim.uv.fs_realpath(vim.fn.expand("~/projects"))`, falling back to the
unresolved path if `fs_realpath` fails. Resolved once, at module load
time, because `~/projects` is itself commonly a symlink and GNU `find`
refuses to descend into a bare symlink argument (no trailing slash) —
resolving once here keeps every downstream `find` invocation and
path-prefix computation working off the real, traversable path. This is
the one line to change if your projects don't live under `~/projects` —
see [Configuration.md](Configuration.md#the-one-thing-thats-structural-projects).

#### `M.discover_projects()`

Runs a bounded `find M.root -maxdepth 3 -name .git -type d` (excluding
`.worktrees`, `node_modules`, `vendor` paths), strips the trailing
`/.git`, and returns one `ProjectEntry` per repo found, sorted by name. A
non-zero `find` exit code (e.g. one permission-denied subdirectory) only
produces a warning notification — it never drops the results `find` *was*
able to produce. See
[Architecture.md](Architecture.md#discovering-projects-a-bounded-find-not-a-registry)
for why `-maxdepth 3` specifically is what makes Project A's umbrella
layout show up as independent entries with no special-casing.

#### `M.discover_worktrees(project_path)`

Runs `git -C <project_path> worktree list --porcelain` and parses git's
own authoritative worktree list — never a directory-naming guess. Each
worktree is realpath'd and compared against the realpath'd project root
to exclude the primary checkout itself (which `discover_projects()`
already surfaced). Display names are `"<project_name> > <worktree dir
basename>"`.

#### `M.main_repo_root(cwd)`

Runs `git -C <cwd> rev-parse --path-format=absolute --git-common-dir`.
Unlike `--show-toplevel` (which reports a *worktree's own* root from
inside one), `--git-common-dir` always points at the shared `.git`
regardless of which checkout `cwd` is inside — see
[Architecture.md](Architecture.md#main_repo_root---git-common-dir-not---show-toplevel)
for why `--path-format=absolute` specifically is required (without it,
the printed path is relative to `cwd`, and resolving that against
Neovim's own, possibly-different cwd silently breaks).

#### `M.create_worktree(project_path, branch)`

Picks `<project_path>/.worktrees/<branch>` if that directory already
exists in the repo (Project A's convention), otherwise a sibling
`<parent>/<repo_name>-<branch>` directory. Reuses `branch` if it already
exists as a local ref (checked via `git rev-parse --verify --quiet`),
otherwise creates it fresh off `HEAD` via `git worktree add -b`. Returns
`nil, error_message` on any failure (target already exists, `git
worktree add` itself fails, etc.).

Deliberately does **not** attempt project-specific setup (Docker/DB/hosts
config) — see
[Architecture.md](Architecture.md#creating-worktrees-convention-detection-not-project-specific-automation).
If you want a third worktree-creation convention beyond the two above,
this is the one function to extend — see
[Configuration.md](Configuration.md#extending-worktree-creation-conventions).

#### `M.open(path, opts)`

Opens `path` for editing: `opts.new_tab` creates a fresh tabpage first;
either way, `tcd` switches that tab's directory to `path`, sets
`vim.t.project_name`, and opens `LazyVim.pick.open("files", { cwd = path
})`. Uses `:tcd` (tab-scoped) rather than `:cd` (session-wide) or `:lcd`
(window-scoped) — each opened project/worktree gets its own independent
tab-local cwd, so switching tabs is how you switch "which project am I
in" without one selection stomping another tab's directory.

## `symfony.lua`

**Consumed by:** [`plugins/symfony.lua`](Plugins.md#symfonylua) (the
`<leader>sc` console picker).

### Public API

```lua
M.list_commands(bufname) -> {name, description}[]|nil, string|nil
M.run_command(bufname, name, extra_args)
```

Both functions locate `bin/console` by walking upward from `bufname` (or
`getcwd()` if `bufname` is empty), then call
[`docker.resolve()`](#dockerlua) against that discovered `bin/console`
path — the exact same container-resolution logic every other Docker-aware
tool in this config uses.

#### `M.list_commands(bufname)`

Runs `bin/console list --format=json`, either directly on the host (when
`docker.resolve()` returns `nil`) or via `docker compose exec -T
<service> php <container-path-to-bin/console> list --format=json` (when
it returns a `DockerInfo`). Returns `nil, error` if resolution came back
`false` (surfacing the same "docker service could not be resolved"
message `docker.lua` already notified about) or if the `bin/console`
invocation itself fails.

Two implementation details worth calling out because both were bugs this
module used to have, per its own comments:

- The command passes an explicit container path to `bin/console`
  (`docker.to_container_path(info, root .. "/bin/console")`) rather than
  relying on `docker compose exec`'s default working directory. A bare
  `bin/console` only works if `exec`'s default cwd (the image's
  `WORKDIR`) happens to match `root` — true for a main checkout, but not
  guaranteed for a generated per-worktree overlay service.
- The command's own `cwd` is set to `info.root` (the *compose root*), not
  `root` (`bin/console`'s own directory, which can be a subdirectory in a
  multi-app monorepo) — because the base compose filename passed to `-f`
  is resolved relative to cwd, and passing any `-f` flag (needed for
  worktree/marker overlays) disables Compose's directory-walking
  auto-discovery that would otherwise have silently papered over the
  wrong cwd.

Parsing note: `bin/console list --format=json`'s `"commands"` key is a
JSON **array**, not an object keyed by command name — iterating it with
Lua's `pairs()` instead of `ipairs()` would silently produce numeric
indices as "names" instead of real command names.

#### `M.run_command(bufname, name, extra_args)`

Runs `bin/console <name> <extra_args>` inside a `:terminal` split
(`botright new | resize 15` followed by `termopen`), Docker-aware the
same way. Unlike `list_commands`, this omits `-T` from the `docker
compose exec` invocation — this runs inside a real interactive terminal
buffer, so it should get a pty like any other interactive command running
there, whereas the piped JSON listing in `list_commands` explicitly
wants no pty.

## `php-class-create.lua`

**Consumed by:** [`plugins/php-keymaps.lua`](Plugins.md#php-keymapslua)
(`<leader>cn` and `Alt+Insert`).

### Public API

```lua
M.create()
```

The only exported function. Prompts (via `vim.ui.select` then
`vim.ui.input`) for a PHP type kind — final class, abstract class,
interface, trait, or enum (pure, or backed by `string`/`int`) — and a
name, then creates a correctly-namespaced skeleton file next to the
current buffer.

Namespace resolution works by parsing `composer.json`'s PSR-4 mappings
(`autoload` and `autoload-dev` sections both considered) into a
`namespace prefix -> absolute directory` table, then finding the
**longest-matching directory prefix** for the file's target directory —
the longest match wins so a nested PSR-4 mapping under a broader one is
preferred correctly. If no `composer.json` is found walking up from the
current buffer (or cwd), the whole operation aborts with a notification;
if one is found but declares no PSR-4 mappings, the class is still
created, just without a `namespace` line.

The generated skeleton always starts with `<?php`, a blank line,
`declare(strict_types=1);`, a blank line, then (if a namespace was
resolvable) the `namespace ...;` line, then the type declaration body
(e.g. `final class Foo\n{\n}\n`). The cursor is placed inside the empty
body and insert mode is started automatically.

## `php-doctrine-repository.lua`

**Consumed by:**
[`plugins/php-doctrine-repository.lua`](Plugins.md#php-doctrine-repositorylua)
(the `D ` gutter glyph, `<leader>cd`, and `:PhpDoctrineRefresh`).

This module is pure resolution logic — no signs, no autocmds, no
notifications. All of that presentation-layer wiring belongs to the
plugin file that consumes it.

### Public API

```lua
M.compute_forward(bufnr) -> PhpDoctrineForward|nil, string|nil
M.reverse_index(bufname) -> table<string, entry[]>|nil
M.reverse_index_if_built() -> table<string, entry[]>|nil
M.clear_reverse_cache()
```

#### `M.compute_forward(bufnr)`

Parses the buffer's class declaration (via treesitter) for a
`#[ORM\Entity(repositoryClass: X::class)]` (or bare `#[Entity(...)]`)
attribute — matched by the attribute name's **last path segment** being
`Entity`, so it handles both the aliased `ORM\Entity` form and a bare
direct `Entity` import without needing to pre-resolve which import an
unqualified name actually refers to. If found, `X`'s class-name token is
resolved via a single, free `textDocument/definition` request against
Intelephense — no recursion needed, since the LSP response's own range
already covers the target's declaration line directly.

Returns `nil, nil` if the class isn't an entity at all (nothing to
glyph — not a failure). Returns `nil, reason` if a `repositoryClass`
attribute *was* found but couldn't resolve (no Intelephense client
attached, LSP request failed, or no location returned) — this distinction
lets the plugin layer's `:PhpGlyphsDebug` surface *why* a glyph is
missing rather than just noting its absence.

#### `M.reverse_index(bufname)` / `M.reverse_index_if_built()`

The reverse direction: given a repository file, which entity/entities
declare it as their `repositoryClass`. Built lazily by grepping the
project (rooted at the nearest `composer.json`, via `vim.fs.root`) for
every file that textually mentions `repositoryClass` (a cheap pre-filter;
the actual attribute parse happens per-candidate afterward), then
forward-resolving each candidate exactly as `compute_forward` would. Each
candidate file is loaded as a **hidden, unlisted** buffer via
`bufadd`/`bufload` (never displayed) purely so it can attach its own
Intelephense client and answer a `textDocument/definition` request —
`buflisted` is set to `false` *before* `bufload()`, not after, because
`bufload()` is what fires `FileType`, and the method-glyphs plugin's own
`FileType` autocmd guards specifically on `buflisted` to avoid a
cascading recursive scan (see
[`php-method-glyphs.lua`](Plugins.md#php-method-glyphslua)'s matching
comment).

The distinction between the two functions matters: `M.reverse_index()`
**builds** the index on first call if it isn't cached yet (this is the
intentional "first repository-file open" trigger the design targets, but
deliberately fired by an actual `<leader>cd` navigation attempt, not
passive `BufEnter`). `M.reverse_index_if_built()` **never** triggers a
build — it's for the passive glyph-render path (opening some other
repository file) that should only show a glyph if the index already
happens to exist from some earlier navigation this session, never pay the
~74-file scan cost just from opening an unrelated buffer.

Once built, the index is session-cached in a module-local
`reverse_cache` and never auto-invalidated.

#### `M.clear_reverse_cache()`

Drops `reverse_cache` to `nil`, forcing the next `M.reverse_index()` call
to rebuild from scratch. Bound to `:PhpDoctrineRefresh`.

## `php-method-glyphs.lua`

**Consumed by:**
[`plugins/php-method-glyphs.lua`](Plugins.md#php-method-glyphslua) (the
`I `/`O ` gutter glyphs, `<leader>ci`, and `:PhpGlyphsDebug`).

Also pure resolution logic, same separation-of-concerns principle as
`php-doctrine-repository.lua` above.

### Public API

```lua
M.compute(bufnr) -> PhpMethodGlyph[], {name, reason}[]
```

The single exported function. Pipeline:

1. Treesitter finds the buffer's class/interface/trait/enum declaration.
2. Every named supertype in its `implements`/`extends` clauses, and every
   trait named in a `use TraitName;` statement, is resolved via a free
   `textDocument/definition` request against Intelephense (deliberately
   **not** Intelephense's premium find-implementations/type-hierarchy
   capabilities).
3. Each resolved file is loaded as a hidden, unlisted buffer (same
   `buflisted`-before-`bufload` discipline as the Doctrine module above,
   for the same recursion-guard reason) and walked the same way,
   recursively, via the internal `collect()` helper — which folds every
   method a declaration "provides" (declared directly, via a used trait,
   or via extends/implements) into a `name -> {abstract, file, line}` map,
   first-write-wins (callers walk outward from their starting point, so
   the first write is always the nearest one).
4. The original class's own methods are matched against that map: a
   match against an `abstract` entry means "implements," a match against
   a concrete entry means "overrides."
5. Methods satisfied only via an inherited trait (not redeclared directly
   in the class body) get their glyph placed on the `use TraitName;` line
   instead of a method line — and if a single `use` line satisfies more
   than one requirement with conflicting kinds, "overrides" wins as the
   more specific, more useful fact.

Returns two values: the glyph list, and a `failures` list of `{name,
reason}` for every supertype/trait that failed to resolve. Resolution
failures here are swallowed **silently, one supertype at a time** —
explicitly the opposite of `docker.lua`'s "fail loud" philosophy, because
a missed glyph is purely cosmetic (one method just doesn't get a glyph it
arguably deserves), never a case of *wrong output presented as correct*.
Every failure is still recorded, though, so `:PhpGlyphsDebug` can show
exactly what did and didn't resolve on demand, without being noisy by
default.

Two separate maps are built and kept apart deliberately during
`M.compute()`: a `trait_map` (what a class *has* via its traits — a
contribution) and a `requirement_map` (what it's *required* to satisfy,
via extends/implements) — each with its own `visited` set, so a
supertype file reachable via both a trait chain and an inheritance chain
gets folded into both maps rather than the second walk being a silent
no-op because the first one already marked that path visited.

## `php-version.lua`

**Consumed by:** [`plugins/php.lua`](Plugins.md#phplua) (Intelephense's
`on_new_config` hook).

### Public API

```lua
M.resolve(root) -> string|nil
```

Resolves the PHP version a project's `composer.json` targets, mirroring
Phpactor's own built-in detection priority: an explicit
`config.platform.php` pin is trusted first (it's a concrete version, not
a range), falling back to the lowest version mentioned in
`require.php`'s constraint string if no platform pin exists. Returns
`nil` if `composer.json` is missing, unparseable, or declares no PHP
constraint at all — callers fall back to a sane static default in that
case.

The **lowest** version in a constraint like `"^8.1 || ^8.2"` is
deliberately chosen — not the highest. The point of this whole module is
catching syntax the project's *minimum supported* PHP version doesn't
allow (e.g. flagging readonly properties on a project that must still run
on an older PHP release still in its support matrix), not guessing at the
newest version a developer might happen to have installed locally.

This module exists because Phpactor already does this kind of detection
on its own, but Intelephense does not — it just uses whatever
`environment.phpVersion` is statically configured, which would otherwise
apply one hardcoded PHP version to every project regardless of what each
one actually targets (a real problem the moment two projects on the same
machine target genuinely different versions, e.g. Project A on 8.2 versus
Project B on 8.5).

## A note on `bin/docker-phpunit-wrapper.sh`

Not a Lua util module, but worth documenting here since it's the runtime
counterpart to `docker.lua`'s resolution for the PHPUnit/neotest
integration specifically. `neotest-phpunit` builds its invocation
assuming a **local** `phpunit`: an absolute host test path, and a
`--log-junit=<host path>` argument it reads back after the process exits.
Neither is valid once PHPUnit needs to run inside a container — the host
test path doesn't exist in the container's filesystem, and the
container's own `--log-junit` output lands in its own filesystem,
invisible to the host.

`plugins/php.lua` passes `docker.resolve()`'s result into this POSIX
shell script as a set of `NVIM_*` environment variables
(`NVIM_DOCKER_ROOT`, `NVIM_DOCKER_SERVICE`, `NVIM_MOUNT_SOURCE`,
`NVIM_MOUNT_TARGET`, `NVIM_DOCKER_BASE_COMPOSE_FILE`,
`NVIM_DOCKER_EXTRA_COMPOSE_FILE`, `NVIM_DOCKER_PROJECT_NAME`,
`NVIM_XDEBUG_TRIGGER`) because `docker compose exec` does not forward the
calling process's own environment into the container by itself. The
script then: translates the host test path argument to its container
equivalent via the mount prefix (canonicalizing with `readlink -f` first,
matching `docker.lua`'s own `realpath()` normalization so a symlink like
`~/projects` → `/projects` doesn't make an identical path look like a
mismatch); reroutes `--log-junit` through a path inside the bind mount;
copies the resulting JUnit XML back out to the host path neotest actually
expects once the container process exits; and rewrites that file's
container-side path attributes back to host paths with `sed`, since
neotest-phpunit matches JUnit `file="..."` attributes verbatim against
IDs it built from the buffer's own (host) name.

All non-path arguments (PHPUnit filter expressions, which may contain
spaces) are passed through untouched using `set --` array manipulation
rather than string concatenation, specifically so embedded spaces in a
`--filter` expression can never get corrupted by a join/re-split round
trip.
