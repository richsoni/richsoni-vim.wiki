# Types Of Vim
* Vi is based off an editor called ex, you can open it in the terminal: `$ ex`, type `q<CR>` to quit
* `ex` is a command based editor, and vi stands for `visual`, which is the visual mode for `ex`.
* `vim` stands for `VI iMproved`
* `macvim` is a specific build optimized for mac os x, and it also comes with a great GUI
* `neovim` is a rewrite of vim, which takes some bold stances on the direction of vim, with that it drops support for old versions of vim, and it has many new features, and support for other scripting languages besides `viml`
* `viml` is the language you use to script vim, and its what all of the plugins are written in

# Quitting Vim

* Save and quit `:wq`, or `ZZ`
* quit without saving `:q!` or `ZQ`

# Modes

Vim is a modal editor.
There are different modes you can be in:

* normal mode: keys will execute commands to vim
* insert mode: what typical editors are in by default.  How you input text
* visual mode: how you select text
* operator mode: sort of like visual mode with a command.  Works like composing a sentence e.g. `di(` will delete inside a pair of `()`
* command mode: when you type `:`
* search mode: when you type `/`

# Advise

To begin with, focus on getting small tasks done.

You will be bombarded with information, and a lot of it wont stick.

Just use what you remember, and then relearn what you need to.

Vim is about being productive, so focus on being productive.