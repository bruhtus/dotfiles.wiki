## Vim Trick/Tips

### Get specific help

What                 | Prepend   | Example           |
-------------------- | --------- | ----------------- |
Normal mode command  | (nothing) | :help x           |
Visual mode command  | v_        | :help v_u         |
Insert mode command  | i_        | :help i_META      |
Command-line command | :         | :help :quit       |
Option               | '         | :help 'textwidth' |
Command-line editing | c         | :help c_\<BS>     |
Vim command argument | -         | :help -r          |
Search flags         | /         | :help /\U         |
Substitution flags   | s/        | :help s/\&        |

> To check command line movement: `:h cmdline`<br>
> To check list all plugins loaded: `:scriptnames`<br>
> To check list all command: `:command`<br>
> To check list certain map: `:map <Mapping>`<br>
> To check variable list: `:h E121` or `:h internal-variables`<br>
> Use `:e` to re-open the current file after manually load a plugin<br>
> `:h operator` about operator for `v:operator`<br>
> `:h s_flags` for substitution flag<br>
> 's/\v(a:(open))/\2/gc' to substitute from `a:open` to `open`<br>
> `:h vim-modes` to check all the available modes<br>
> `:filter <pattern> nmap` to search for available the mapping
> `:h debug-mode` to check documentation about debug-mode in vim
> `:h exclusive` to check about motion scope

### General

- Match the exact same word by using `\<bar\>`, matches `bar` but neither `foobar` nor `barbaz` nor `foobarbaz`. `h pattern` for more
- You can simply remember that abbreviations will be expanded when you type anything that's not a letter, number, or underscore
- For move the cursor in `abbreviations`, please check `h cmdline-editing`
- Custom Configs include. All custom config settings are stored in the .vim/config folder and you can add them to vim runtime `runtime! config/**/*`
- `gq` can be configured with `formatprg` like `makeprg`
- On terminal emulator, open vim diff with command `vim -d <file-1> <file-2>`
- Open terminal output in vim: `vim -R <(command)` or `command | vim -R -

### Normal mode

- Half page down with `ctrl-d`, and half page up with `ctrl-f`
- Full page down with `ctrl-f` and full page up with `ctrl-b`
- `ctrl-a` to add one (in integer number), `ctrl-x` to minus one (in integer number)
- `m` to add marks
- Place a cursor in a file path and use `gf` to go to the file according to the path
- `q:` to open command line window
- `q/` or `g?` to open search history
- `g_` to go to the last character in line
- `ctrl+^` to jump back and forth between two files
- `gi` to back to the last insert mode line and enter insert mode
- `gp` just like `p` but leave the cursor just after the new text
- `gP` just like `P` but leave the cursor just after the new text
- `[p` just like `P` but using the current line indentation
- `]p` just like `p` but using the current line indentation
- you can switch to specific buffer using `<buffer-number><ctrl-^>`
- `gf` go to the file if the path exist
- `gF` similar to `gf` but go to the line in file if a number follow the filename
- `!` and range to access external command on the selected range file
- `[I` to list every occurence of the word under the cursor in current buffer (start at the beginning of the file)
- `]I` to list every occurence of the word under the cursor in current buffer (start at the current cursor position)
- `gJ` like `J` but without space between combined line
- `cgn` change the first occurence of the search result (repeatable with dot command)
- `10i` or `10a` or `10o` or something similar, repeat the change 10 times (takes count).
- `@:` to repeat the last ex-command
- `g;` and `g,` to jump tothe locations of the changes (use `:changes` to see the change list)

### Insert mode

- Cancel autocomplete popup with `ctrl-e` while in insert mode
- `ctrl-c` or `ctrl-[` are alrenative to `esc` key
- `ctrl-n` to use completion next, `ctrl-p` to use completion prev
- `ctrl-r` is put command, usage `ctrl-r"` to insert unnamed register content
- `ctrl-r` + `ctrl-p` to make putting `+` register much faster (if the contents are long)
- `ctrl-w` to delete until the beginning of recently added word
- `ctrl-u` to delete until the beginning of where entering insert mode
- `ctrl-d` to delete one indent and `ctrl-t` to insert one indent

### Visual mode

- `g ctrl-a` to add one (number) for each matching line
- `g ctrl-x` to minus one (number) for each matching line
- `[I` to list every occurence of the selected word in current buffer (start at the beginning of the file)
- `]I` to list every occurence of the selected word in current buffer (start at current cursor position)

### Command mode (ex mode)

- `so %` to source the current file
- `put +` to place the clipboard content below the current line
- `'<marks>m<line number>` to move file below the line number
- `'<marks>t<line number>` to yank file below the line number
- `'<marks>m<line number>` to move file below the current line
- `'<marks>t.` to yank the file below the current line
- `filter '.py' oldfiles` to check the last python file that edited, regular expression to filter the output
- `ctrl-f` for opening command line window from the current command line mode
- `psearch` to search the variable (must be the exact name) and open preview window
- `co <range>` to copy, similar to `t <range>`
- `%g/<search>/y A` to copy all search term in file to register `a`
- `ctrl+w ctrl+n` or `new` make new split window
- `enew` to make new buffer, `enew!` to discard unsaved changes
- `bd` to close the current buffer (not all buffer)
- `ba` to show all buffer in split window
- `.,+11v/foo/d` delete any lines that don't contain string `foo` from the current line to the next 11 lines
- `%g/foo/-1j`, for every matching line, go up one line and join them
- `%g/foo/s/bar/zzz/g`, for every line containing `foo`, subtitute all `bar` with `zzz`
- `r <filename>` to put the content of a file in the current line
- You can turn every split window into vertical split window using `vert <command>`, for example: `vert term` (open terminal in vertical split)
- You can check the different in all buffer in one window using `windo diffthis`
- `ctrl-g` to go to the next search result while searching, and `ctrl-t` to go to previous search result while searching (using `/`)
- Put the line in the middle of buffer using `ce`, more info `h formatting`
- `set scrollbind` or `set scb!` to scroll two split simultaneously
- `!!` to repeat the last external command
- To delete from `||` until the last character, you can do `s/\v(^| )\|\|(.\*)/`
- `:ea1f` to go back to last written state. More info `:h :earlier`
- `g/<pattern>/d \_` to delete all matching pattern into black hole register

### Indenting Command

| Normal mode command | Action                                                                       |
| ---                 | ---                                                                          |
| `>>`                | Indent line by shiftwidth spaces                                             |
| `<<`                | De-indent line by shiftwidth spaces                                          |
| `5>>`               | Indent 5 lines                                                               |
| `5==`               | Re-indent 5 lines                                                            |
| `>%`                | Increase indent of a braced or bracketed block (place cursor on brace first) |
| `=%`                | Reindent a braced or bracketed block (cursor on brace)                       |
| `<%`                | Decrease indent of a braced or bracketed block (cursor on brace)             |
| `]p`                | Paste text, aligning indentation with surroundings                           |
| `=i{`               | Re-indent the 'inner block', i.e. the contents of the block                  |
| `=a{`               | Re-indent 'a block', i.e. block and containing braces                        |
| `=2a{`              | Re-indent '2 blocks', i.e. this block and containing block                   |
| `>i{\`              | Increase inner block indent                                                  |
| `<i{`               | Decrease inner block indent

### Search Mode (/)

- `/\%<n>l` matches `<n>` line (enable incsearch first)
- `\zs` to lookahead to search. Example: if you want to search for butter only in 'peanutbutter', you can use `/peanut\zsbutter`

### Substitute

- `\l` to lowercase next char
- `\u` to uppercase next char
- `\U` to uppercase everthing after until `\E`
- `\L` to lowercase everthing after until `\E`
- `\e` or `\E` end of \u, \U, \l and \L
- `g&` repeat the last substitute to every line in current file
- Use `\r` to substitute to a newline. Example: `s/&/\r/g` to substitute `&` to newline
- Use `|` in substitute command to substitute multiple character at once. For example: `s/\vmy|image|your|and/\U\0/g` (make `my`, `image`, `your`, `and` uppercase)

### Vimdiff

- Use `diffg LO` to get the local git changes or `diffg RE` to get the remote git changes
- Use `1do` to get the local git changes or `3do` to get the remote git changes
- Use `]c` to jump forwards to the next start of a change or `[c` to jump backwards to the previous start of a change

### Mapping

- `nnoremap <buffer> <leader>x dd`, the `<buffer>` in the second nnoremap command told Vim to only consider that mapping when we're in the buffer where we defined it
- In general, when you create a mapping that only applies to specific buffers you should use `<localleader>` instead of `<leader>`

### FZF

- Scroll preview window with `shift+up/down`

### Fugitive

- Use `dv` in fugitive status to access git mergetool

### Targets.vim (wellle/targets.vim)

- `cia` to edit the first argument
- `2cina` to edit the second argument, and so on

### Marks tips

'< & '> start/end of visual selection
'[ & '] - start/end of last change or yank
'. - position of where last change was made
'^ - position of cursor when last Vim last left insert mode - This is how gi command works
'' - position before last jump (Super useful!). See :h ''
mx tells Vim to add a mark called x
`x tells Vim to return to the line and column for mark x
'x tells Vim to return to the beginning of the line where mark x is set
`. moves the cursor to the line and column where the last edit was made
'. moves the cursor to the line where the last edit was made
'" moves the cursor to the last position of the cursor when you exited the previous session

### Default built-in command line mode movement

> Check `:h ex-edit-index` for more

Keybindings   | Action                                                                                   |
--------------|----------------------------------------------------------------------------------------- |
`<Esc>`       | abandon command-line without executing it                                                |
`CTRL-C`      | abandon command-line without executing it                                                |
`CTRL-B`      | cursor to begin of command-line                                                          |
`CTRL-E`      | cursor to end   of command-line                                                          |
`CTRL-F`      | opens the command-line window (unless a different key is specified in 'cedit')           |
`CTRL-H`      | delete the character  in front of the cursor (same as <Backspace>)                       |
`CTRL-W`      | delete the word       in front of the cursor                                             |
`CTRL-U`      | delete all characters in front of the cursor                                             |
`CTRL-P`      | recall previous command-line from history (that matches pattern in front of the cursor)  |
`CTRL-N`      | recall next     command-line from history (that matches pattern in front of the cursor)  |
`<Up>`        | recall previous command-line from history (that matches pattern in front of the cursor)  |
`<Down>`      | recall next     command-line from history (that matches pattern in front of the cursor)  |
`<S-Up>`      | recall previous command-line from history                                                |
`<S-Down>`    | recall next     command-line from history                                                |
`<PageUp>`    | recall previous command-line from history                                                |
`<PageDown>`  | recall next     command-line from history                                                |
`<S-Left>`    | cursor one word left                                                                     |
`<C-Left>`    | cursor one word left                                                                     |
`<S-Right>`   | cursor one word right                                                                    |
`<C-Right>`   | cursor one word right                                                                    |
`<LeftMouse>` | cursor at mouse click                                                                    |

### `[[` or `]]` supported filetypes

- abaqus
- cobol
- context
- eiffel
- hamster
- j
- mf
- mp
- python
- ruby
- rust
- vim
- zimbu

### Debugging vim

We can debug vim using this command:
```sh
vim -V12 -u DEFAULTS -U NONE -i NONE -nNes
```
or
```sh
vim -V12 --clean -nNes
```

For more info about flag `-V`, check `:h 'verbose'`.

### Vim useful links

- https://www.vi-improved.org/recommendations/
- https://www.vi-improved.org/plugins/
- https://www.vi-improved.org/loathing/
- http://romainl.github.io/the-patient-vimmer/1.html
- https://www.hillelwayne.com/post/intermediate-vim/
- https://www.cmrr.umn.edu/~strupp/vim-3.0.refcard.html
- https://vi.stackexchange.com/questions/25741/what-is-a-section-in-vim
- https://learnvimscriptthehardway.stevelosh.com/chapters/08.html
- https://vimways.org/2018/runtime-hackery/
- https://hashrocket.com/blog/posts/understanding-the-buffer-list-in-vim-part-1
- https://stackoverflow.com/questions/1218390/what-is-your-most-productive-shortcut-with-vim/1220118#1220118
- https://shapeshed.com/vim-statuslines/
- https://hackernoon.com/the-last-statusline-for-vim-a613048959b2
- https://kadekillary.work/post/statusline-vim/
- https://teddit.net/r/vim/comments/be4jr0/statusline_centering_and_styling_with_syntax/
- https://www.youtube.com/watch?v=tM_uIwSucPU
- https://vi.stackexchange.com/questions/12731/when-to-use-the-after-directory (Why use after directory)
- https://vi.stackexchange.com/a/25413 (create command in vim)
- https://stackoverflow.com/a/26544046 (Use [I and ]I for word occurence in current buffer)
- https://developer.ibm.com/articles/l-vim-script-1/ (vim scripting basic part 1)
- http://rigaux.org/language-study/syntax-across-languages-per-language/Vimscript.html (vim script syntax)
- https://www.moolenaar.net/habits.html (effective text editing by Bram)
- https://devhints.io/vimscript (vim scripting cheatsheet)
- https://stackoverflow.com/questions/8854371/vim-how-to-restore-the-cursors-logical-and-physical-positions (mkview and loadview to restore cursor position after exit)
- https://learnvim.irian.to/
- https://teddit.net/r/vim/comments/lgusaz/how_do_you_get_a_list_of_the_names_of_all_buffers/
- https://thevaluable.dev/vim-intermediate/
- https://codeinthehole.com/tips/vim-lists/
- http://rayninfo.co.uk/vimtips.html
- http://man.hubwiz.com/manual/Vim (vim error message manual)
- https://stackoverflow.com/questions/38081927/vim-cding-to-git-root
- https://dev.to/dlains/create-your-own-vim-commands-415b (make vim command)
- https://codeinthehole.com/tips/debugging-vim-by-example/ (debug vim)
