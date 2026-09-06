# Neovim Built-in Keybindings

This page documents **Neovim's own default keybindings** — the ones baked into any stock Neovim install, with zero plugins and zero custom config. None of this is specific to this repository or to LazyVim; it's the vocabulary that every Vim/Neovim workflow is built on top of.

For LazyVim's own default keymaps layered on top of this, see [LazyVim-Keybindings.md](LazyVim-Keybindings.md). For this repository's custom keymaps (PHP/Symfony/Laravel-specific bindings and overrides), see [Custom-Keybindings.md](Custom-Keybindings.md).

A note on option changes: this repo's `lua/config/options.lua` sets `signcolumn = "yes:2"` (a permanently-reserved 2-character-wide sign gutter, vs. vanilla Neovim's default of `signcolumn = "no"`) and force-enables legacy `:syntax enable` alongside Treesitter. Neither changes any key behavior described below, but if you're used to vanilla Neovim's gutter width, expect an extra fixed column on every buffer. Where a specific section below is affected by a real default-option change, it's called out inline.

## Modes

Neovim is a modal editor — nearly every key means something different depending on which mode you're in. Knowing how to get in and out of each mode is the first prerequisite for everything else on this page.

| Key(s) | Mode entered | Notes |
|---|---|---|
| `<Esc>` or `<C-[>` | Normal (from almost anywhere) | The universal "get me back to safety" key; `<C-[>` works even on keyboards/terminals that mishandle `<Esc>` |
| `i`, `a`, `I`, `A`, `o`, `O` | Insert | See the Insert Mode section below for the differences between these |
| `v` | Visual (charwise) | Select an arbitrary span of text character by character |
| `V` | Visual Line | Select whole lines at a time |
| `<C-v>` (or `<C-q>` in some terminal setups) | Visual Block | Select a rectangular column across multiple lines |
| `:` | Command-line | Type an Ex command; `<CR>` executes it, `<Esc>` cancels |
| `/` or `?` | Command-line (search) | Forward/backward search prompt; `<CR>` executes, `<Esc>` cancels |
| `R` | Replace | Typing overwrites existing characters instead of inserting; `<Esc>` returns to Normal |
| `gR` | Virtual Replace | Like Replace, but respects tab/multibyte width instead of overwriting byte-for-byte |
| `<C-\><C-n>` | Normal (from Terminal mode) | The only way out of a `:terminal` buffer's insert-like Terminal mode back to Neovim's Normal mode |
| `i` (inside a `:terminal` buffer) | Terminal mode | Enters the embedded terminal's own input mode — keys go to the shell, not to Neovim |

## Basic Motions

Motions are the core unit of composability in Vim: almost every motion below can be combined with an operator (`d`, `c`, `y`, etc.) to act on exactly the text the motion describes, which is what makes learning them worth it beyond bare cursor movement.

| Key(s) | Moves to | Why it's useful |
|---|---|---|
| `h` `j` `k` `l` | left / down / up / right | Stay on the home row instead of reaching for arrow keys; composable with counts (`5j`) and operators (`d2j`) |
| `w` / `W` | start of next word / WORD | `w` stops at punctuation boundaries (`foo.bar` is 3 words); `W` treats whitespace-separated chunks as one unit, ignoring punctuation |
| `b` / `B` | start of previous word / WORD | The backward counterpart of `w`/`W` |
| `e` / `E` | end of current/next word / WORD | Lands on the last character of a word, useful for `ce`/`de` to change/delete to word-end without overshooting |
| `ge` / `gE` | end of previous word / WORD | The backward counterpart of `e`/`E` — easy to forget, genuinely useful |
| `0` | first column of line | Absolute column 0, ignoring indentation |
| `^` | first non-blank character | What you actually want most of the time on indented code — jumps past leading whitespace |
| `$` | end of line | With a count, `3$` goes to the end of the 3rd line down |
| `g_` | last non-blank character | The end-of-line counterpart to `^`; skips trailing whitespace |
| `f{char}` / `F{char}` | next/previous occurrence of `{char}` on the line | Fast, precise intra-line jumps; cursor lands ON the character |
| `t{char}` / `T{char}` | just before/after next/previous `{char}` | Like `f`/`F` but stops one short — ideal as the boundary for a `d`/`c` motion (`dt,` deletes up to but not including a comma) |
| `;` / `,` | repeat last `f`/`F`/`t`/`T` forward/backward | Lets you chase repeated characters without re-typing the search |
| `%` | matching bracket/paren/brace | Jumps between `()`, `{}`, `[]` pairs; with the built-in `matchit`/`matchparen` machinery this also understands language keyword pairs (e.g. `if`/`endif`) in supported filetypes |
| `gg` | first line of file | Combine with a count (`5gg`) to jump to a specific line, same as `5G` |
| `G` | last line of file | The single fastest way to the bottom of a buffer |
| `{count}G` | line `{count}` | e.g. `42G` jumps straight to line 42 — faster than scrolling when you already know the line number |
| `H` / `M` / `L` | top / middle / bottom of visible window | Jump within what's currently on screen without scrolling — distinct from `gg`/`G` which operate on the whole buffer |
| `{` / `}` | previous/next blank-line paragraph boundary | Jumps by paragraph, which in code usually means jumping between logical blocks |
| `(` / `)` | previous/next sentence | Sentence-based, not paragraph-based; less commonly used in code but handy in comments/docs |
| `zz` | redraw with cursor line centered | Recenters the viewport on the cursor without moving the cursor itself |
| `zt` | redraw with cursor line at top | Same idea, cursor line pinned to the top of the window |
| `zb` | redraw with cursor line at bottom | Same idea, cursor line pinned to the bottom of the window |

## Scrolling

These move the *viewport*, and only move the cursor incidentally (or not at all, for `<C-e>`/`<C-y>`) — distinct from `H`/`M`/`L` above, which move the cursor within a fixed viewport.

| Key(s) | Effect |
|---|---|
| `<C-e>` | Scroll the window down one line, cursor stays put if possible |
| `<C-y>` | Scroll the window up one line, cursor stays put if possible |
| `<C-d>` | Scroll down half a screen (and moves the cursor) |
| `<C-u>` | Scroll up half a screen (and moves the cursor) |
| `<C-f>` | Scroll forward a full screen (page down) |
| `<C-b>` | Scroll backward a full screen (page up) |

## Editing & Operators

Vim's edit commands are built from **operator + motion/text-object** pairs: `d` (delete), `c` (change — delete then enter Insert), and `y` (yank/copy) each combine with anything in the motions list above, or with a text object, to act on exactly that span. Doubling an operator (`dd`, `cc`, `yy`) applies it to the whole line.

**Operators with text objects** — text objects come in `i` (inner, excludes the delimiter) and `a` (a, includes the delimiter) variants:

| Text object | Selects |
|---|---|
| `iw` / `aw` | inner word / a word plus trailing whitespace |
| `ip` / `ap` | inner paragraph / a paragraph plus trailing blank line |
| `i"` / `a"` (also `i'`, `` i` ``) | inside quotes / including the quotes |
| `i(` / `a(` (also `ib`/`ab`, and `i)`/`a)`) | inside parens / including the parens |
| `i{` / `a{` (also `iB`/`aB`) | inside braces / including the braces |
| `i[` / `a[` | inside brackets / including the brackets |
| `it` / `at` | inside an HTML/XML/JSX tag / including the tag itself |

Examples: `diw` deletes just the word under the cursor; `ci"` clears the contents of a string and drops you into Insert; `dat` deletes an entire HTML tag including its own tags; `yap` copies a whole paragraph including its trailing blank line.

**Other core editing commands:**

| Key(s) | Effect |
|---|---|
| `p` / `P` | Paste after / before the cursor (or below/above the line, for linewise yanks) |
| `x` / `X` | Delete the character under / before the cursor — a lightweight alternative to `dl`/`dh` |
| `r{char}` | Replace exactly one character under the cursor without entering Insert mode |
| `R` | Enter Replace mode (see Modes above) — types overwrite in place until `<Esc>` |
| `~` | Toggle the case of the character under the cursor and advance |
| `J` | Join the current line with the next, inserting a single space at the seam |
| `gJ` | Join lines without inserting a space — preserves exact formatting |
| `u` | Undo the last change |
| `<C-r>` | Redo (redo what `u` just undid) |
| `.` | Repeat the last change — arguably Vim's highest-leverage single key; replays the last insert, delete, or operator+motion exactly |
| `>>` / `<<` | Indent / unindent the current line by one `shiftwidth`; prefix with a count (`3>>`) to affect that many lines |
| `==` | Auto-indent the current line according to the buffer's indent rules; `count==` for multiple lines, `=%` to reindent to a matching bracket |

## Insert Mode

Multiple keys enter Insert mode, and each puts the cursor in a different place — picking the right one instead of always using `i` plus manual cursor movement is a real efficiency habit.

| Key(s) | Effect |
|---|---|
| `i` | Insert before the cursor |
| `a` | Insert (append) after the cursor |
| `I` | Insert at the first non-blank character of the line (like `^` then `i`) |
| `A` | Insert (append) at the end of the line (like `$` then `a`) |
| `o` | Open a new line below and insert |
| `O` | Open a new line above and insert |

**Useful keys while already inside Insert mode:**

| Key(s) | Effect |
|---|---|
| `<C-w>` | Delete the word before the cursor without leaving Insert mode |
| `<C-u>` | Delete everything typed so far back to the start of the insertion, on the current line |
| `<C-o>` | Execute exactly one Normal-mode command, then return to Insert mode automatically — handy for a quick `<C-o>zz` without a full mode round-trip |
| `<C-r>{register}` | Insert the contents of a register directly (e.g. `<C-r>"` pastes the unnamed register, `<C-r>%` inserts the current filename) |

## Visual Mode

Visual mode selects text first, then applies a command (usually an operator) to the whole selection — the inverse order from Normal mode's operator-then-motion.

| Key(s) | Effect |
|---|---|
| `v` | Enter charwise Visual mode |
| `V` | Enter linewise Visual mode |
| `<C-v>` | Enter blockwise Visual mode — select a rectangular column, useful for editing a vertical slice across many lines at once (e.g. adding a prefix to every line) |
| `o` | While in Visual mode, jump to the opposite end of the selection — lets you adjust the anchor point without restarting the selection |
| `gv` | Reselect the last Visual selection — reselects the same span even after leaving Visual mode, e.g. to reformat the same block twice |
| any operator (`d`, `c`, `y`, `>`, `<`, `=`, `~`, `u`, `U`, `J`, `r`) | Applies that operator to the current selection instead of a motion |

## Search & Replace

| Key(s) | Effect |
|---|---|
| `/{pattern}` | Search forward for `{pattern}`; `<CR>` to jump, supports full Vim regex |
| `?{pattern}` | Search backward for `{pattern}` |
| `n` | Repeat the last search in the same direction it was originally issued |
| `N` | Repeat the last search in the opposite direction |
| `*` | Search forward for the whole word under the cursor — instant "find next usage" with no typing |
| `#` | Search backward for the whole word under the cursor |
| `:s/{pat}/{repl}/` | Substitute the first match on the current line |
| `:%s/{pat}/{repl}/` | Substitute across the whole buffer (`%` = all lines) |
| `:%s/{pat}/{repl}/g` | The `g` flag replaces **every** match per line, not just the first |
| `:%s/{pat}/{repl}/c` | The `c` flag asks for confirmation (`y`/`n`/`a`/`q`/`l`) before each substitution |
| `:%s/{pat}/{repl}/gc` | Combine both — replace every match per line, confirming each one individually |
| `:g/{pat}/{cmd}` | Run `{cmd}` on every line matching `{pat}` — e.g. `:g/TODO/d` deletes every line containing "TODO" |
| `:v/{pat}/{cmd}` (or `:g!/{pat}/{cmd}`) | Run `{cmd}` on every line **not** matching `{pat}` — the inverse of `:g` |

## Marks & Jumps

Marks let you bookmark specific positions; jumps let you retrace navigation history — both operate independently of search.

| Key(s) | Effect |
|---|---|
| `m{a-zA-Z}` | Set a mark at the cursor position; lowercase marks are buffer-local, uppercase marks are global across files |
| `` '{mark} `` | Jump to the line of `{mark}` (first non-blank column) |
| `` `{mark} `` | Jump to the exact position (line and column) of `{mark}` — more precise than the line-only `'` form |
| `` `` `` | Jump back to the position before the last jump — toggles between two points |
| `<C-o>` | Go back one step in the jump list (older position) |
| `<C-i>` (or `<Tab>`) | Go forward one step in the jump list (newer position) — the redo counterpart to `<C-o>` |

## Registers

Every delete, change, and yank goes into a register, and you can target a specific one instead of the implicit unnamed register by prefixing an operator with `"{register}`.

| Usage | Effect |
|---|---|
| `"{x}` before an operator | Route the next yank/delete/paste through register `x` instead of the unnamed register, e.g. `"ayy` yanks a line into register `a` |
| `"a`–`"z` | Named registers — persist until overwritten, and appending with an uppercase letter (`"A`) appends instead of replacing |
| `"0` | The yank register — always holds the most recent **yank** specifically, unaffected by subsequent deletes, so it survives an intervening `dd` |
| `"1`–`"9` | Numbered delete history — `"1` holds the most recent delete/change, each older delete shifts down the stack |
| `"_` | The black hole register — deletes routed here vanish instead of clobbering the unnamed register, e.g. `"_ddp` deletes a line without overwriting what you're about to paste |
| `"+` | The system clipboard register (requires `+clipboard` support, e.g. via `xclip`/`wl-clipboard` on Linux) |
| `"*` | The X11 primary selection register (Linux/X11-specific "select to copy" buffer) |
| `".` | Read-only register holding the last inserted text |
| `:reg` (or `:registers`) | List the contents of every active register — the fastest way to see what's actually sitting where before you paste |

## Folds

| Key(s) | Effect |
|---|---|
| `za` | Toggle the fold under the cursor open/closed |
| `zo` | Open the fold under the cursor |
| `zc` | Close the fold under the cursor |
| `zR` | Open (unfold) every fold in the buffer |
| `zM` | Close (fold) every fold in the buffer |
| `zj` | Move to the start of the next fold |
| `zk` | Move to the end of the previous fold |

Vanilla Neovim's default `foldmethod` is `manual` (nothing folds until you define folds yourself); if folds appear automatically based on indentation or syntax when you open a file here, that's a plugin (e.g. Treesitter/nvim-ufo-style folding), not stock Neovim behavior — see the plugins page for that.

## Windows

The `<C-w>` prefix is the gateway to all window-management commands — split, close, resize, and move focus between panes within the current tab.

| Key(s) | Effect |
|---|---|
| `<C-w>s` (or `<C-w>S`, `:split`) | Split the current window horizontally |
| `<C-w>v` (or `:vsplit`) | Split the current window vertically |
| `<C-w>w` | Cycle focus to the next window |
| `<C-w>q` | Close the current window (buffer stays open elsewhere if shown in another window) |
| `<C-w>o` | Close every window except the current one ("only") |
| `<C-w>=` | Equalize the width/height of all windows |
| `<C-w>h` / `<C-w>j` / `<C-w>k` / `<C-w>l` | Move focus to the window left/below/above/right |
| `<C-w>+` / `<C-w>-` | Increase / decrease the current window's height |
| `<C-w><` / `<C-w>>` | Decrease / increase the current window's width |

## Buffers & Tabs

These are the underlying primitives; in day-to-day use with this config you'll typically reach for a fuzzy-finder picker (see the LazyVim/plugins pages) instead of typing these directly, but they're worth knowing since they still work everywhere and are what pickers wrap around.

| Key(s)/Command | Effect |
|---|---|
| `:bn` (`:bnext`) | Switch to the next buffer in the buffer list |
| `:bp` (`:bprevious`) | Switch to the previous buffer in the buffer list |
| `:bd` (`:bdelete`) | Delete (close) a buffer from the buffer list |
| `:tabnew` | Open a new tab page |
| `:tabnext` (`gt`) | Switch to the next tab page |
| `:tabprevious` (`gT`) | Switch to the previous tab page |
| `:tabclose` | Close the current tab page |

Note: Neovim tabs are a different concept than tabs in most GUI editors — a Neovim "tab" is just an independent arrangement of window splits, not a place to keep one file each.

## Command-line Mode Essentials

| Key(s)/Command | Effect |
|---|---|
| `:w` | Write (save) the current buffer |
| `:q` | Quit the current window (fails if there are unsaved changes) |
| `:wq` (or `:x`) | Write then quit; `:x` only writes if the buffer was actually modified |
| `:qa` (`:qall`) | Quit every window/tab — add `!` (`:qa!`) to discard unsaved changes |
| `<C-r>"` (in command-line mode) | Insert the contents of the unnamed register into the command line — handy for building a `:s` command from something you just yanked |
| `<C-r><C-w>` (in command-line mode) | Insert the word currently under the cursor into the command line — a fast way to seed `:%s/<word under cursor>/` |
| `<C-p>` / `<C-n>` (in command-line mode) | Step backward/forward through command-line history matching what you've typed so far |
| `q:` | Open the command-line window — an editable, scrollable buffer of command history you can search and re-run from |

## Undo/Redo Tree Basics

Neovim's undo model is a **tree**, not a linear stack — undoing, then making a new change, doesn't destroy the old branch; it's still reachable.

| Key(s) | Effect |
|---|---|
| `u` | Undo the last change |
| `<C-r>` | Redo |
| `g-` | Move to the text state as it was **before** the change made at an earlier time — walks the undo tree by time rather than by the linear undo stack, so it can surface a branch that plain `u` would skip over |
| `g+` | The forward counterpart to `g-` — move to a later text state by time |
