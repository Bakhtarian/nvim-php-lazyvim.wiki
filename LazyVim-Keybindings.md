# LazyVim Default Keybindings

This page documents the keybindings that come **for free from LazyVim itself** — LazyVim's core plugin set (`lazyvim.plugins`) plus the exact list of LazyVim "extras" this repo enables:

- `editor.telescope`, `editor.snacks_explorer`
- `lang.docker`, `lang.vue` (which transitively pulls in `lang.typescript`)
- `test.core`, `dap.core`
- `ui.treesitter-context`, `editor.illuminate`
- `ai.claudecode`

Nothing here is a custom binding added by this config, and nothing here is a plain Neovim builtin. For those, see:

- [Neovim-Keybindings.md](Neovim-Keybindings.md) — vanilla Neovim defaults
- [Custom-Keybindings.md](Custom-Keybindings.md) — bindings this repo adds on top of LazyVim

Unless a table says otherwise, `Mode` is Normal (`n`). All leader-prefixed maps use `<leader>` = `<space>` (LazyVim's default).

> Source files referenced throughout: `lua/lazyvim/config/keymaps.lua`, `lua/lazyvim/plugins/{init,editor,coding,ui,formatting,linting,util,treesitter}.lua`, `lua/lazyvim/plugins/lsp/init.lua`, and each extra's own file under `lua/lazyvim/plugins/extras/`.

---

## Non-leader keymaps (core editing, navigation, windows)

These come from `lua/lazyvim/config/keymaps.lua` unless noted otherwise.

### Better up/down (respects wrapped lines)

| Key | Mode | Description |
|---|---|---|
| `j` / `<Down>` | n, x | Move down one **display** line normally, or `count`+`j` when a count is given — so `dj`/`5j` still do what you expect on wrapped lines. |
| `k` / `<Up>` | n, x | Same idea, moving up. |

### Window navigation & resizing

| Key | Description |
|---|---|
| `<C-h>` / `<C-j>` / `<C-k>` / `<C-l>` | Jump to the window left/below/above/right of the current one. |
| `<C-Up>` / `<C-Down>` | Increase / decrease the current window's height by 2. |
| `<C-Left>` / `<C-Right>` | Decrease / increase the current window's width by 2. |

### Move lines

| Key | Mode | Description |
|---|---|---|
| `<A-j>` / `<A-k>` | n | Move the current line down/up (respects a count, e.g. `3<A-j>`), then re-indents it. |
| `<A-j>` / `<A-k>` | i | Same, from insert mode, keeping the cursor in place. |
| `<A-j>` / `<A-k>` | v | Move the selected block down/up and reselect it, reindented. |

### Buffers

| Key | Description |
|---|---|
| `<S-h>` / `[b` | Previous buffer. |
| `<S-l>` / `]b` | Next buffer. |
| `<leader>bb` / `` <leader>` `` | Switch to the alternate (`#`) buffer. |
| `<leader>bd` | Delete the current buffer without closing its window (via Snacks). |
| `<leader>bo` | Delete every buffer **except** the current one. |
| `<leader>bi` | Delete all buffers not currently visible in a window. |
| `<leader>bD` | Delete buffer *and* its window (plain `:bd`). |

`ui.lua`'s **bufferline** plugin re-registers `<S-h>`/`<S-l>`/`[b`/`]b` to cycle the fancy tab bar instead of plain `:bnext`/`:bprevious`, and adds more:

| Key | Description |
|---|---|
| `<leader>bp` | Toggle "pin" on the current buffer's tab. |
| `<leader>bP` | Delete all non-pinned buffers. |
| `<leader>br` | Delete all buffers to the right of the current one. |
| `<leader>bl` | Delete all buffers to the left of the current one. |
| `[B` / `]B` | Move the current buffer's tab left/right in the tabline. |
| `<leader>bj` | Pick a buffer to jump to by its tabline letter (BufferLinePick). |

### Search & escape

| Key | Mode | Description |
|---|---|---|
| `<esc>` | i, n, s | Clears search highlight and cancels an active snippet, then still sends `<esc>` — so one Escape both dismisses `/` highlighting and gets you out of insert/select mode. |
| `<leader>ur` | n | Force-redraws the screen, clears search highlight, and updates the diff view (handy after external file changes touch a diff buffer). |
| `n` / `N` | n, x, o | Repeat the last search in the same/opposite direction *relative to how it was originally typed* (so `?`-searches don't feel reversed), and `zv` opens any fold the match is inside. |

### Insert-mode undo points

| Key | Description |
|---|---|
| `,` `.` `;` | Each inserts an undo break-point (`<C-g>u`) before the character, so `u` after a sentence doesn't undo the whole thing at once. |

### Save, indenting, commenting

| Key | Mode | Description |
|---|---|---|
| `<C-s>` | i, x, n, s | Save the file (and drop back to Normal mode from insert). |
| `<leader>K` | n | Run `K` (keywordprg / man-page style lookup) as a plain `:normal! K`. |
| `<` / `>` | x | Indent/outdent the visual selection and reselect it, so you can repeat-indent without reselecting. |
| `gco` | n | Add a new comment on the line **below** and enter insert mode inside it. |
| `gcO` | n | Same, but **above** the current line. |

### Diagnostics

| Key | Description |
|---|---|
| `<leader>cd` | Show the diagnostic(s) on the current line in a floating window. |
| `]d` / `[d` | Jump to the next/previous diagnostic of any severity (opens a float on arrival). |
| `]e` / `[e` | Jump to the next/previous **error** only. |
| `]w` / `[w` | Jump to the next/previous **warning** only. |

### Quickfix & location list

| Key | Description |
|---|---|
| `<leader>xl` | Toggle the location list window open/closed. |
| `<leader>xq` | Toggle the quickfix window open/closed. |
| `[q` / `]q` | Previous/next quickfix entry. **Overridden** by `trouble.nvim` (see the `<leader>x` table below) to be Trouble-aware: if a Trouble list is open it steps through *that* instead of the raw quickfix list. |

### Formatting

| Key | Mode | Description |
|---|---|---|
| `<leader>cf` | n, x | Format the buffer (or selection) via LazyVim's formatter abstraction (conform.nvim + LSP fallback), forcing a format even if auto-format is disabled for the buffer. |
| `<leader>cF` | n, x | Format only the regions handled by *injected* languages (e.g. a ```` ```lua ```` fenced block inside Markdown), via conform.nvim (`formatting.lua`). |

### Terminal

| Key | Mode | Description |
|---|---|---|
| `<c-/>` / `<c-_>` | n, t | Toggle/focus a floating terminal rooted at the project root (Snacks terminal). In terminal mode this hides it. |
| `<leader>fT` | n | Open a floating terminal in the current working directory. |
| `<leader>ft` | n | Open a floating terminal rooted at the project root. |
| `<C-h>` / `<C-j>` / `<C-k>` / `<C-l>` | t | Inside a **floating** Snacks terminal, these move focus to the neighboring split just like the Normal-mode versions (from `util.lua`). |

### Windows & tabs

| Key | Description |
|---|---|
| `<leader>-` | Split window below. |
| `<leader>\|` | Split window right. |
| `<leader>wd` | Close the current window. |
| `<leader>wm` / `<leader>uZ` | Toggle "zoom" (maximize) the current window. |
| `<leader>uz` | Toggle Zen mode for the current window. |
| `<c-w><space>` | Enter a "Hydra" mode for window commands via which-key: press `<c-w>` combos repeatedly without re-pressing the prefix. |
| `<leader><tab><tab>` | New tab. |
| `<leader><tab>]` / `<leader><tab>[` | Next / previous tab. |
| `<leader><tab>f` / `<leader><tab>l` | First / last tab. |
| `<leader><tab>o` | Close all other tabs. |
| `<leader><tab>d` | Close current tab. |

### Misc

| Key | Description |
|---|---|
| `<leader>l` | Open the `:Lazy` plugin manager UI. |
| `<leader>L` | Show the LazyVim changelog. |
| `<leader>?` | Show all keymaps active in the current buffer (which-key). |
| `<leader>ui` | Inspect the highlight groups/treesitter captures under the cursor (`vim.show_pos`). |
| `<leader>uI` | Open the Treesitter node inspector for the current buffer. |
| `<localleader>r` | *(Lua files only)* Run the current Lua file/selection via `Snacks.debug.run()`. |
| `<leader>.` | Toggle a scratch buffer (Snacks). |
| `<leader>S` | Pick from previously used scratch buffers. |

---

## `<leader>f` — file / find

Populated by core LazyVim plus the **telescope** and **snacks_explorer** extras (this config uses Telescope as the picker backend, not the default fzf-lua/snacks picker).

| Key | Description |
|---|---|
| `<leader><space>` | Find files (from project root). |
| `<leader>ff` | Find files (from project root) — same as above, kept for discoverability under `<leader>f`. |
| `<leader>fF` | Find files, rooted at the current working directory instead of the project root. |
| `<leader>fg` | Find files via `git ls-files` (fast, respects `.gitignore`, only inside a git repo). |
| `<leader>fr` | Recently opened files (all projects). |
| `<leader>fR` | Recently opened files, filtered to the current working directory. |
| `<leader>fb` | Switch buffers (MRU-sorted), excluding the current one. |
| `<leader>fB` | Switch buffers (MRU-sorted), including the current one. |
| `<leader>fc` | Find/open a LazyVim or Neovim config file. |
| `<leader>fe` | Open the Snacks file explorer sidebar, rooted at the project root. |
| `<leader>fE` | Open the Snacks file explorer sidebar, rooted at the cwd. |
| `<leader>e` / `<leader>E` | Aliases for `<leader>fe` / `<leader>fE`. |
| `<leader>fn` | Create a new, unnamed buffer. |
| `<leader>ft` | Floating terminal, rooted at the project root. |
| `<leader>fT` | Floating terminal, rooted at the cwd. |

---

## `<leader>g` — git

| Key | Description |
|---|---|
| `<leader>gg` | Open **lazygit** in a floating window, rooted at the git root. |
| `<leader>gG` | Open **lazygit**, rooted at the cwd. |
| `<leader>gc` / `<leader>gl` | Browse git commits (Telescope `git_commits`). |
| `<leader>gL` | Git log for the cwd (Snacks picker). |
| `<leader>gb` | Git blame for the current line (Snacks picker). |
| `<leader>gf` | File history for the current file (Snacks picker). |
| `<leader>gs` | Git status (Telescope `git_status`) — stage/unstage files interactively. |
| `<leader>gS` | Git stash list. |
| `<leader>gB` | Open the current line/selection on the remote (GitHub/GitLab/…) in your browser. |
| `<leader>gY` | Same, but copy the URL to the `+` register instead of opening it. |

### `<leader>gh` — hunks (gitsigns, buffer-local once gitsigns attaches)

| Key | Mode | Description |
|---|---|---|
| `]h` / `[h` | n | Next/previous git hunk (or, inside a diff view, the next/previous diff change). |
| `]H` / `[H` | n | Jump straight to the last/first hunk in the buffer. |
| `<leader>ghs` | n, x | Stage the hunk under the cursor (or the selected range). |
| `<leader>ghr` | n, x | Reset (discard) the hunk under the cursor. |
| `<leader>ghS` | n | Stage the entire buffer. |
| `<leader>ghR` | n | Reset the entire buffer. |
| `<leader>ghu` | n | Undo the last stage-hunk. |
| `<leader>ghp` | n | Preview the hunk's diff inline. |
| `<leader>ghb` | n | Show a full blame for the current line. |
| `<leader>ghB` | n | Show blame for the whole buffer. |
| `<leader>ghd` | n | Diff the current buffer against the index. |
| `<leader>ghD` | n | Diff the current buffer against the previous commit (`~`). |
| `ih` | o, x | Text object: the current hunk (e.g. `dih` deletes it). |
| `<leader>uG` | n | Toggle the gitsigns sign column on/off. |

---

## `<leader>c` — code (LSP & code actions)

Core keys are wired up per-LSP-server in `lua/lazyvim/plugins/lsp/init.lua`'s `servers["*"].keys`, so they apply in any buffer with an attached LSP client.

| Key | Mode | Description |
|---|---|---|
| `gd` | n | Goto definition. **Overridden by the telescope extra** to open results (even a single one) in a Telescope picker with a reused window, instead of jumping directly. |
| `gr` | n | List references. **Overridden by telescope** to use `Telescope lsp_references`. |
| `gI` | n | Goto implementation. **Overridden by telescope** to use a Telescope picker. |
| `gy` | n | Goto type definition. **Overridden by telescope** to use a Telescope picker. |
| `gD` | n | Goto declaration (header/interface, distinct from definition). |
| `K` | n | Hover documentation for the symbol under the cursor. |
| `gK` | n | Signature help for the symbol under the cursor (if the server supports it). |
| `<c-k>` | i | Signature help while typing a call's arguments. |
| `]]` / `[[` | n | Jump to the next/previous reference of the symbol under the cursor (via `textDocument/documentHighlight`, uses Snacks' word-highlighting). **Disabled by the illuminate extra**, which supplies its own `]]`/`[[` instead — see the Illuminate section below. |
| `<a-n>` / `<a-p>` | n | Same as `]]`/`[[` but wraps around the buffer. |
| `<leader>ca` | n, x | Code action for the current position/selection. |
| `<leader>cA` | n | "Source action" — code actions scoped to the whole file rather than the cursor position (e.g. add all missing imports). |
| `<leader>co` | n | Organize imports (only shown when the server actually offers that source action). |
| `<leader>cc` | n, x | Run the code lens under the cursor. |
| `<leader>cC` | n | Refresh & display code lenses. |
| `<leader>cr` | n | Rename the symbol under the cursor (LSP rename, updates all references). |
| `<leader>cR` | n | Rename the **current file** and update any imports that reference it (needs `workspace/willRenameFiles` support). |
| `<leader>cl` | n | Show LSP info for the buffer (which servers are attached, capabilities, etc.) via a picker. |
| `<leader>cm` | n | Open the Mason UI (`:Mason`) to install/manage LSP servers, linters, formatters. |
| `<leader>cf` | n, x | Format buffer/selection (see the non-leader table above; grouped under `<leader>c` too). |
| `<leader>cF` | n, x | Format only injected-language regions. |
| `<leader>cs` | n | Symbols outline for the buffer (Trouble). |
| `<leader>cS` | n | LSP references/definitions/... in a Trouble list. |

### Vue / TypeScript extra additions (only active in `.vue`/`.ts`/`.js` buffers)

Enabling `lang.vue` transitively pulls in the `lang.typescript` extra (it's a dependency of `vue.lua`), which adds `vtsls`-specific keys on top of the generic LSP ones above:

| Key | Description |
|---|---|
| `gD` | Goto the *source* definition (jumps into `.d.ts`-backed source rather than the declaration file) — overrides the generic `gD` for TS/Vue buffers. |
| `gR` | List all file-level references to the current file (which files import it). |
| `<leader>cM` | Add all missing imports. |
| `<leader>cD` | Fix all auto-fixable diagnostics in the file. |
| `<leader>cV` | Pick which workspace TypeScript version the LSP should use. |

---

## `<leader>s` — search

From core `editor.lua` (search/replace, todo-comments) plus the **telescope** extra's search pickers.

| Key | Description |
|---|---|
| `<leader>sr` | Open **grug-far** for project-wide search & replace, pre-filtered to the current buffer's file extension. |
| `<leader>/` | Grep the whole project (root dir) live as you type. |
| `<leader>sg` | Same as `<leader>/` — grep (root dir). |
| `<leader>sG` | Grep, rooted at the cwd instead of the project root. |
| `<leader>sw` | Search for the word under the cursor (root dir). In visual mode, searches the selected text instead. |
| `<leader>sW` | Same as `<leader>sw` but rooted at the cwd. |
| `<leader>sb` | Fuzzy-find lines in the current buffer only. |
| `<leader>s"` | Browse registers. |
| `<leader>s/` | Search history. |
| `<leader>sa` | Browse autocommands. |
| `<leader>sc` | Command history. |
| `<leader>sC` | Browse all Ex commands. |
| `<leader>sd` | All diagnostics (workspace-wide). |
| `<leader>sD` | Diagnostics for the current buffer only. |
| `<leader>sh` | Search Neovim help tags. |
| `<leader>sH` | Search highlight groups. |
| `<leader>sj` | Browse the jumplist. |
| `<leader>sk` | Search keymaps. |
| `<leader>sl` | Browse the location list. |
| `<leader>sM` | Browse man pages. |
| `<leader>sm` | Jump to a mark. |
| `<leader>so` | Browse `vim` options and their current values. |
| `<leader>sq` | Browse the quickfix list. |
| `<leader>sR` | Resume the last picker where you left off. |
| `<leader>ss` | Goto a symbol in the current buffer (LSP document symbols). |
| `<leader>sS` | Goto a symbol anywhere in the workspace (LSP workspace symbols). |
| `<leader>st` | List TODO comments across the project. |
| `<leader>sT` | Same, filtered to `TODO`/`FIX`/`FIXME` tags only. |
| `<leader>:` | Command history (duplicate of `<leader>sc`, kept as a top-level shortcut). |
| `<leader>,` | Switch buffers (MRU-sorted) — top-level shortcut, same picker family as `<leader>fb`. |
| `<leader>uC` | Pick a colorscheme, with live preview as you move the selection. |

### Todo-comments navigation (not under `<leader>s`)

| Key | Description |
|---|---|
| `]t` / `[t` | Jump to the next/previous `TODO`/`HACK`/`BUG`/etc. comment in the buffer. |
| `<leader>xt` | Open all TODOs in a Trouble list. |
| `<leader>xT` | Same, filtered to `TODO`/`FIX`/`FIXME`. |

---

## `<leader>u` — UI toggles

| Key | Description |
|---|---|
| `<leader>uf` | Toggle auto-format for the current buffer. |
| `<leader>uF` | Toggle auto-format **globally** (all buffers). |
| `<leader>us` | Toggle spell checking. |
| `<leader>uw` | Toggle line wrap. |
| `<leader>uL` | Toggle relative line numbers. |
| `<leader>ud` | Toggle diagnostics on/off entirely. |
| `<leader>ul` | Toggle line numbers on/off. |
| `<leader>uc` | Toggle `conceallevel` (e.g. for Markdown link rendering). |
| `<leader>uA` | Toggle the tabline's visibility. |
| `<leader>uT` | Toggle Treesitter highlighting for the buffer. |
| `<leader>ub` | Toggle background (`dark`/`light`). |
| `<leader>uD` | Toggle "dim" mode (dims everything except the current paragraph/scope). |
| `<leader>ua` | Toggle animations. |
| `<leader>ug` | Toggle indent guides. |
| `<leader>uS` | Toggle smooth scrolling. |
| `<leader>uh` | Toggle LSP inlay hints *(only mapped if the running Neovim build supports `vim.lsp.inlay_hint`)*. |
| `<leader>uG` | Toggle the gitsigns sign column. |
| `<leader>ui` | Inspect the highlight/treesitter info under the cursor. |
| `<leader>uI` | Open the Treesitter tree inspector. |
| `<leader>un` | Dismiss all notifications. |
| `<leader>uz` | Toggle Zen mode. |
| `<leader>uZ` | Toggle window zoom (alias of `<leader>wm`). |
| `<leader>ut` | *(treesitter-context extra)* Toggle the sticky function/class header shown while scrolling. |
| `<leader>ux` | *(illuminate extra)* Toggle reference highlighting on/off. |

---

## `<leader>w` — windows

`<leader>w` is set up as a **proxy group** to `<C-w>` — i.e. every native `<C-w>` window command is also reachable as `<leader>w<key>` (so `<leader>wv` splits vertically, `<leader>wq` closes, etc., mirroring `<C-w>v`/`<C-w>q`). LazyVim adds a couple of named ones on top:

| Key | Description |
|---|---|
| `<leader>-` | Split window below. |
| `<leader>\|` | Split window right (technically under the top-level namespace, but conceptually a window command). |
| `<leader>wd` | Close the current window. |
| `<leader>wm` | Toggle zoom (maximize) the current window. |

---

## `<leader>q` — quit / session

From `util.lua`'s `persistence.nvim` integration.

| Key | Description |
|---|---|
| `<leader>qq` | Quit all (`:qa`). |
| `<leader>qs` | Restore the session for the current directory. |
| `<leader>qS` | Pick a session to restore from a list. |
| `<leader>ql` | Restore the most recently saved session (regardless of directory). |
| `<leader>qd` | Stop persistence from saving a session on exit for this run. |

---

## `<leader>x` — diagnostics / quickfix (Trouble)

From `folke/trouble.nvim` in `editor.lua`.

| Key | Description |
|---|---|
| `<leader>xx` | Toggle a workspace-wide diagnostics list. |
| `<leader>xX` | Toggle a diagnostics list scoped to the current buffer. |
| `<leader>xL` | Toggle the location list in Trouble's UI. |
| `<leader>xQ` | Toggle the quickfix list in Trouble's UI. |
| `<leader>xt` | Toggle a TODO-comments list. |
| `<leader>xT` | Same, filtered to `TODO`/`FIX`/`FIXME`. |
| `[q` / `]q` | Previous/next item — Trouble-aware: steps through the open Trouble list if one is open, otherwise falls back to the plain quickfix list. |
| `<leader>cs` / `<leader>cS` | Symbols / LSP results in Trouble (listed under `<leader>c` above, included here since they render through Trouble too). |

---

## `<leader>t` — test (from the `test.core` extra: neotest)

Neotest itself has no test **adapters** configured by this extra alone (those come from language-specific extras), but the keymaps and UI are wired up regardless — they'll simply report "no adapter found" until a language extra registers one.

| Key | Description |
|---|---|
| `<leader>ta` | Attach to a running/nearest test (streams its output live). |
| `<leader>tt` | Run all tests in the current file. |
| `<leader>tT` | Run every test file in the project. |
| `<leader>tr` | Run the nearest test to the cursor. |
| `<leader>tl` | Re-run the last test that was run. |
| `<leader>ts` | Toggle the test summary sidebar (tree of suites/results). |
| `<leader>to` | Open the output of the nearest test in a popup and focus it. |
| `<leader>tO` | Toggle a persistent output panel (like a terminal split) instead of a popup. |
| `<leader>tS` | Stop a running test. |
| `<leader>tw` | Toggle "watch" mode for the current file (re-runs its tests on save). |
| `<leader>td` | *(requires `dap.core` too, which this config also enables)* Debug the nearest test — runs it under the DAP debugger instead of plain execution. |

Trouble integration: when a test run reports failures, LazyVim auto-opens a Trouble quickfix list of them and auto-closes it once everything passes.

---

## `<leader>d` — debug (from the `dap.core` extra: nvim-dap)

Like neotest, `dap.core` wires up **all** these keys, but you need a language-specific debug adapter (installed via Mason / `mason-nvim-dap`) for them to actually do anything in a given filetype. The `lang.vue`→`lang.typescript` chain in this config does register a JS/TS debug adapter (`js-debug-adapter`) automatically.

| Key | Mode | Description |
|---|---|---|
| `<leader>db` | n | Toggle a breakpoint on the current line. |
| `<leader>dB` | n | Set a **conditional** breakpoint (prompts for the condition expression). |
| `<leader>dc` | n | Start debugging / continue to the next breakpoint. |
| `<leader>da` | n | Start debugging, prompting first for extra CLI args to pass the program. |
| `<leader>dC` | n | Run to the cursor's line. |
| `<leader>dg` | n | Move the "current line" pointer without executing (useful to skip code). |
| `<leader>di` | n | Step into the function call under the cursor. |
| `<leader>do` | n | Step out of the current function. |
| `<leader>dO` | n | Step over the current line. |
| `<leader>dj` / `<leader>dk` | n | Move down/up a frame in the call stack. |
| `<leader>dl` | n | Re-run the last debug configuration. |
| `<leader>dP` | n | Pause execution. |
| `<leader>dr` | n | Toggle the debugger's REPL. |
| `<leader>ds` | n | Show the active debug session picker. |
| `<leader>dt` | n | Terminate the debug session. |
| `<leader>dw` | n | Show variable-inspection "widgets" (hover) for the value under the cursor. |
| `<leader>du` | n | Toggle the nvim-dap-ui panels (scopes, stacks, watches, breakpoints, REPL). |
| `<leader>de` | n, x | Evaluate the expression under the cursor (or the selection) and show its value. |

### `<leader>dp` — profiler (unrelated to DAP, just shares the `d` prefix)

From core `keymaps.lua`/`util.lua` — Snacks' built-in Lua profiler, useful for diagnosing slow startup or slow plugin code (not language debugging).

| Key | Description |
|---|---|
| `<leader>dpp` | Toggle the Snacks profiler. |
| `<leader>dph` | Toggle profiler flame-graph highlights inline in code. |
| `<leader>dps` | Open a scratch buffer for ad-hoc profiling snippets. |

---

## `<leader>a` — AI (from the `ai.claudecode` extra)

Wraps your existing `claude` CLI session as an in-editor panel via `coder/claudecode.nvim` — this does **not** create a separate metered API connection, it drives the same `claude` binary/subscription you already use from a terminal.

| Key | Mode | Description |
|---|---|---|
| `<leader>ac` | n | Toggle the Claude Code panel open/closed. |
| `<leader>af` | n | Focus the Claude Code panel (open it if closed, then jump focus into it). |
| `<leader>ar` | n | Start Claude with `--resume` (pick a previous session to resume). |
| `<leader>aC` | n | Start Claude with `--continue` (continue the most recent session). |
| `<leader>ab` | n | Add the current buffer's file to Claude's context. |
| `<leader>as` | v | Send the visual selection to Claude. |
| `<leader>as` | n | *(in a file-tree buffer: NvimTree/neo-tree/oil)* Add the file/dir under the cursor to Claude's context. |
| `<leader>aa` | n | Accept the diff Claude is currently proposing. |
| `<leader>ad` | n | Deny/reject the diff Claude is currently proposing. |

---

## Extra-specific standalone keymaps

Bindings that don't fit cleanly under a `<leader>` group, organized by the extra that provides them.

### Telescope (`editor.telescope`)

Beyond the `<leader>f`/`<leader>g`/`<leader>s` pickers already listed above, Telescope's own popup window has these mappings while it's open:

| Key | Mode (inside picker) | Description |
|---|---|---|
| `<c-t>` / `<a-t>` | Insert | Send the current picker results into a Trouble list. |
| `<a-i>` | Insert | Re-run `find_files` ignoring `.gitignore`. |
| `<a-h>` | Insert | Re-run `find_files` including hidden files. |
| `<C-Down>` / `<C-Up>` | Insert | Cycle forward/backward through this prompt's history. |
| `<C-f>` / `<C-b>` | Insert | Scroll the preview pane down/up. |
| `q` | Normal (inside picker) | Close the picker. |
| `s` (Normal) / `<c-s>` (Insert) | inside picker | Jump to a result line using flash.nvim-style labels (only wired up because `flash.nvim` is present in core). |

### Snacks Explorer (`editor.snacks_explorer`)

Already listed under `<leader>f` (`<leader>fe`, `<leader>fE`, `<leader>e`, `<leader>E`) — opens a Neo-tree-style sidebar file explorer implemented by `snacks.nvim` rather than a separate plugin.

### Docker (`lang.docker`)

Adds Dockerfile/Compose LSP servers (`dockerls`, `docker_compose_language_service`), Dockerfile treesitter grammar, and `hadolint` linting — **no new keymaps**. You interact with it purely through the generic `<leader>c` LSP keys and the `]d`/`[d` diagnostic navigation already documented above.

### Test core (`test.core`)

See the `<leader>t` table above — this extra's entire surface is leader-prefixed.

### DAP core (`dap.core`)

See the `<leader>d` table above — likewise entirely leader-prefixed.

### Treesitter Context (`ui.treesitter-context`)

Only adds `<leader>ut` (listed above); the plugin itself is otherwise passive (a sticky header showing the enclosing function/class while you scroll).

### Illuminate (`editor.illuminate`)

Replaces LazyVim's default `Snacks.words`-based reference highlighting with `vim-illuminate` (which additionally understands plain regex matches, not just LSP/Treesitter).

| Key | Description |
|---|---|
| `]]` | Jump to the next highlighted reference of the word under the cursor. |
| `[[` | Jump to the previous highlighted reference. |
| `<leader>ux` | Toggle reference highlighting on/off. |

Note: this **replaces** the core LSP extra's own `]]`/`[[`/`<a-n>`/`<a-p>` (those are guarded by `Snacks.words.is_enabled()`, which the illuminate extra turns off) — with this extra active, `]]`/`[[` always route through vim-illuminate, and `<a-n>`/`<a-p>` are effectively unused.

### Claude Code (`ai.claudecode`)

See the `<leader>a` table above.

### Vue (`lang.vue`)

Enables `vue_ls`/`vtsls` LSP servers and Vue/CSS treesitter grammars for `.vue` files. It brings in the `lang.typescript` extra as a dependency, which is where the actual extra keymaps live — see the "Vue / TypeScript extra additions" table under `<leader>c` above (`gD`, `gR`, `<leader>cM`, `<leader>cD`, `<leader>cV`), plus a JS/TS debug adapter that plugs into the generic `<leader>d` DAP keys with no new bindings of its own.

---

*If a keymap you expected isn't here, check [Custom-Keybindings.md](Custom-Keybindings.md) — it may be something this repo's own `lua/plugins/*.lua` files added or remapped on top of LazyVim.*
