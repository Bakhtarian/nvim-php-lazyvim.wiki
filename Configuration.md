# Configuration Guide

A practical how-to for adapting nvim-php-lazyvim to your own project(s).
This config runs against three genuinely different real-world project
shapes at once — a Symfony umbrella-directory monorepo (Project A), a
Symfony microservices monorepo (Project B), and a Laravel project with
sibling worktrees (Project C) — **with no per-project config file to
edit**. This page explains what's structural (the rare thing you might
actually change) versus what "just works" via convention detection
(the common case), and how to extend the config when your own setup
needs something none of the built-in conventions cover.

For the mechanism behind everything described here, see
[Architecture.md](Architecture.md). For the API-level reference of the
functions mentioned below, see [Utils.md](Utils.md).

## The one structural thing: `~/projects`

Two places in the config hardcode the assumption that every project you
work on lives under `~/projects`:

- [`lua/util/projects.lua`](Utils.md#projectslua)'s `M.root`:

  ```lua
  M.root = vim.uv.fs_realpath(vim.fn.expand("~/projects")) or vim.fn.expand("~/projects")
  ```

- [`lua/config/autocmds.lua`](Plugins.md)'s `:Wt` command, which
  independently expands `vim.fn.expand("~/projects")` for its own
  worktree search (it doesn't call into `util/projects.lua` — it
  reimplements a lighter-weight directory walk for the `:Wt` fuzzy-`:cd`
  use case specifically).

If your projects live somewhere else, **these are the two lines to
change** — nothing else in the config needs to know. Discovery, worktree
conventions, and Docker resolution are all written independently of this
path and adapt automatically once it points somewhere real.

Both `~/projects` locations expect either:

- repos directly inside it (a flat, single-repo-per-directory layout,
  Project B's shape), or
- one umbrella directory containing several separate repos as
  subdirectories one level deeper (Project A's shape:
  `my_project/backend/`, `my_project/website/`, `my_project/manager/`,
  each its own `.git` checkout).

## Adding a new project: usually nothing to do

Drop a new git repo (or umbrella directory of repos) anywhere under
`~/projects`, and it's immediately visible in the `<leader>fp` picker and
`:Wt` — `discover_projects()` just scans for `.git` directories up to 3
levels deep. Nothing to register, no file to edit.

If the new project has a `docker-compose.yml` anywhere above the files
you're editing, PHPStan, Pint/php-cs-fixer, PHPUnit, Xdebug, and the
Symfony console picker all resolve the right container automatically —
see [the four resolution fallbacks](Architecture.md#the-four-resolution-fallbacks-in-order)
for the exact order they're tried in, and the section below for when you
need to help them along with a marker file.

If it's a Laravel project (has an `artisan` file at its root),
`laravel.nvim` loads for it on its own — see
[`plugins/laravel.lua`](Plugins.md#laravellua)'s `in_laravel_project()`
check. Nothing needed for Symfony either — every Symfony-specific feature
(the console picker, Doctrine entity/repository navigation) either checks
for the relevant file itself (`bin/console`) or works identically
regardless of framework.

## Worktree conventions: detected, not configured

**Discovering** worktrees never needs any configuration at all, no
matter which of the three real conventions produced them:

- Project A's nested `.worktrees/<ticket>/` (sometimes at the umbrella
  level, sometimes inside an individual repo — both work identically)
- Project B's nested `_worktrees/<ticket>/`, each carrying its own full
  `docker-compose.yml`
- Project C's flat sibling directories (`Core-dev3442-<slug>` next to
  `Core`)

This works because `discover_worktrees()` runs `git worktree list
--porcelain` and trusts git's own authoritative answer — it never
inspects directory names to guess which convention produced a worktree.
See [Architecture.md](Architecture.md#discovering-worktrees-ask-git-dont-guess-a-directory-shape)
for why this specific choice is what makes all three conventions work
without any special-casing.

**Creating** a new worktree via `:WorktreeCreate {branch}` does need one
decision made, since there's no way to "discover" a convention that
doesn't exist yet: [`util/projects.lua`](Utils.md#projectslua)'s
`M.create_worktree()` picks nested `.worktrees/<branch>/` if that
directory already exists in the target repo, otherwise falls back to a
plain sibling `../repo-branch` directory.

### Extending worktree creation conventions

If you want a **third** creation convention — say, always creating inside
a fixed `_worktrees/` directory regardless of whether it exists yet, to
match Project B's convention for new projects that don't have one yet —
`M.create_worktree()` in `lua/util/projects.lua` is the one function to
extend. Nothing else needs to change: discovery, Docker resolution, and
the picker all operate on whatever `git worktree list` reports
afterward, regardless of which convention produced it.

```lua
function M.create_worktree(project_path, branch)
  ...
  local nested = project_path .. "/.worktrees"
  local target
  if vim.fn.isdirectory(nested) == 1 then
    target = nested .. "/" .. branch
  else
    -- add your own convention check here, before the sibling-directory fallback
    local repo_name = vim.fn.fnamemodify(project_path, ":t")
    target = vim.fn.fnamemodify(project_path, ":h") .. "/" .. repo_name .. "-" .. branch
  end
  ...
end
```

Note what this function deliberately does **not** do: run any
project-specific setup after creating the worktree (hosts file entries,
database migrations, Composer install, JWT key generation — whatever a
particular project's own `make wt-*` targets might do). That stays a
manual step you run yourself after `:WorktreeCreate` finishes — keeping
this function generic is what lets it work identically for every project
shape without per-project scripting living inside this config.

## Docker resolution: four fallbacks, extend if you need a fifth

[`util/docker.lua`](Utils.md#dockerlua)'s resolution order — env var →
generated worktree overlay → marker file → `services/<name>` convention —
is written as an ordered list of independent checks, each of which simply
returns nothing if it doesn't apply to the current buffer. There are two
ways to extend this for a project shape none of the four already covers,
depending on how much automation you want:

### Quick, per-project override: the marker file

Drop a `.nvim-php-docker.json` file anywhere from the buffer's own
directory up to the compose root — checked (in that closest-wins order)
*before* the path-convention fallback runs, so it always takes priority
over a heuristic guess. This is the escape hatch for "none of the
automatic conventions apply here," and it needs **no code changes at
all** — just a JSON file dropped next to your project.

### Marker file field reference

```json
{
  "service": "app",
  "compose_files": ["docker/dev.override.yml"],
  "project_prefix": "core",
  "xdebug_port": 9004
}
```

#### `service` (required)

The only mandatory field. The exact Docker Compose service name to trust
for every file at or below this marker's directory. This exists
specifically for repos like Project A's main checkout, where several
compose services (`client_api`, `manager_api`, ...) all front the exact
same `backend/` source directory — no path-segment convention can pick
the one that actually runs PHP in that situation, so naming it explicitly
is the only option.

#### `compose_files` (optional)

An array of extra `-f` overlay compose files to layer on top of the base
compose file, needed when the target service only exists once that
overlay is applied — for example, a custom per-worktree environment set
up outside a ticket-numbered generated-overlay workflow, which the
built-in generated-overlay fallback (see below) has no way to discover on
its own. Entries are resolved relative to the compose root unless already
absolute.

#### `project_prefix` (optional)

For a project whose own tooling computes its Docker Compose **project
name** (the `-p` flag) dynamically per worktree, rather than a fixed name
or Compose's own directory-basename default. When set, every Docker-aware
command gets an explicit `docker compose -p <prefix>-<slug>`, where
`<slug>` is the current git branch, slugified via
[`resolve_project_name`](Utils.md#resolve_project_name-and-project_prefix)
the same way a project's own worktree-aware compose wrapper script would
compute its `STACK_ID`. Without this, plain `docker compose` falls back
to its own default project-name resolution and can silently target the
wrong (or no) container instead of a specific worktree's actual running
stack.

**When you need this:** if your project's Docker Compose setup names its
running stack per-worktree (rather than one fixed name for the whole
repo), and you're seeing commands succeed against what turns out to be
the wrong stack (or no stack at all), this is very likely the field
you're missing.

#### `xdebug_port` (optional)

For debugging more than one project at once. Xdebug's own default
`client_port` (`9003`) is shared by every project until each is given a
distinct one. Setting `xdebug_port` here only changes which port
[`plugins/php.lua`](Plugins.md#phplua)'s `"Listen for Xdebug"` DAP
configuration listens on — via its function-valued `port` field, resolved
fresh per buffer the same way `pathMappings` already is. It does **not**
reconfigure the container: the container's own `xdebug.client_port` ini
setting must be changed to match this value yourself, since this repo has
no way to reach into a container's PHP configuration for you.

**Workflow for debugging two projects simultaneously:** give each
project's marker a distinct `xdebug_port`, change each container's own
`xdebug.client_port` to match its marker's value, then start separate
"Listen for Xdebug" DAP sessions — each will listen on its own project's
port and won't collide with the other's breakpoints.

### A genuinely new convention worth automating

If you have a convention that's common enough across your own projects
that a marker file per-project would be repetitive — the kind of thing
Project A's generated-worktree-overlay detection or Project B's
`services/<name>` mapping already are for their respective projects — add
a new resolution step directly to `lua/util/docker.lua`, following the
same shape as the four existing ones:

1. Write a local function that takes `(root, bufdir)` and returns a
   candidate service name (plus any extra compose files, if relevant), or
   `nil` if the convention doesn't apply to this buffer at all.
2. Wire it into `M.resolve()`'s fallback chain, in whichever priority
   position makes sense relative to the existing four.
3. **Always verify the candidate against `docker compose config` before
   trusting it** — every existing fallback does this via the shared
   `probe_service()` helper, and skipping it is exactly the "guess and
   use blindly" failure mode the whole file exists to avoid (see
   [Architecture.md's "fail loud" section](Architecture.md#fail-loud-dont-guess)).
4. Return `nil` (not a guess) when the convention doesn't apply — never
   return a plausible-looking name you haven't verified.

The existing `project_a_worktree_override()` function in `docker.lua` is
the clearest template to copy: it takes `(root, bufdir)`, returns
`nil` immediately if the buffer doesn't match its pattern, and only ever
returns a name after locating a real file on disk that confirms the
pattern actually applies here.

## What to add for a Laravel vs. Symfony project

Nothing — both are already fully handled, with zero project-type
configuration anywhere:

- `laravel.nvim` (Artisan/routes/make pickers, Blade support) gates
  itself on an `artisan` file existing at the project root.
- Everything else — PHPStan, Pint-vs-php-cs-fixer detection, PHPUnit
  vs. Symfony's `bin/phpunit` wrapper, the Symfony console picker —
  either checks for the relevant file itself (`pint.json`, `bin/phpunit`,
  `bin/console`) or works identically for both frameworks without caring
  which one it is.

## Extending for a project shape entirely

If your project doesn't fit any of the patterns above at all — a
completely different worktree layout, a Docker setup that isn't Compose,
a monorepo structure unlike either Project A's or Project B's — the
general principle to follow, consistent across this entire config, is:

1. **Prefer detection over configuration wherever the filesystem or
   `git` itself can tell you the answer.** `discover_projects()`,
   `discover_worktrees()`, and `in_laravel_project()` all work this way —
   they ask the filesystem/git a question and trust the authoritative
   answer, rather than requiring you to declare anything.
2. **Where detection genuinely can't be automatic** (Project A's
   multiple-services-one-directory case is the canonical example — there
   is no filesystem signal that distinguishes which Compose service
   "owns" a shared source directory), add an explicit, minimal
   per-project override — the `.nvim-php-docker.json` marker file is
   this config's answer, and it's deliberately a two-field-minimum JSON
   file, not a general-purpose config language.
3. **Verify before trusting, always.** Every Docker service candidate —
   however it was produced — is checked against
   `docker compose config` before anything runs against it. Extend this
   discipline to any new resolution logic you add: a heuristic that
   *looks* plausible but hasn't been checked against reality is exactly
   the failure mode [`docker.lua`](Utils.md#dockerlua) was rewritten to
   eliminate.
4. **Fail loud on ambiguity, never fall back to a silently-wrong local
   tool.** If your new logic can't determine an answer with confidence,
   return `nil`/`false` (matching the existing convention: `nil` for "not
   applicable here," `false` for "applicable but unresolved") rather than
   guessing — and let the caller's existing `nil`/`false`/`DockerInfo`
   branch handle it the same way it already handles every other
   resolution path.

See [Architecture.md](Architecture.md#philosophy) for the fuller
statement of these three principles, and [Utils.md](Utils.md) for the
exact function signatures and cache-invalidation behavior
(`:PhpDockerRefresh`, `:PhpDoctrineRefresh`) you'll want to be aware of
while testing changes to any of this.
