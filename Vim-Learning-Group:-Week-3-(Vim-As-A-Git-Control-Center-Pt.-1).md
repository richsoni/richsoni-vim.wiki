2017-12-19

# Q/A

* *How do you typically jump through your files? lets say i'm looking at `Component.js` how do you like jump lines quickly?*  ```{``` and ```}``` `gg` and `G`.  Learn more here `:h paragraph`, `:h {`, `:h motion.txt`

* *Is there a plugin where i can see all the methods in the current file?*  I usually use `:g def` or `:g export const`.  There might be a better plugin.  (Maybe we can build one in the future).

* *How do I open `app/components/Administration/Billing.js`?* `CTRL-P`.  With my setup in CTRL-P you search for a filename.  CTRL-D inside of control-p will match the whole path.  CTRL-R does a regex.

# Opening Files, and the argslist

When you pass filenames as arguments into vim: `$ vim README.md CHANGELOG.md`, vim populates them in something it calls the arglist.

You can view the arglist by typing: `:args`.

You can move between them by typing `:argnext` or `:argprev`.

You can also move using `[a` and `]a` if you have unimpaired (https://github.com/tpope/vim-unimpaired).

## Use Case A: Git Diff

This is super useful for moving and editing files from a `$ git diff` command.

You can pass ``--name-only` into the `git diff` command.

So doing something like: ```$ vim `git diff --name-only```` would open vim with those files in the arglist.

For brevity, I have two aliases in my zsh_profile: `export v=vim`, and in my gitconfig `dno=diff --name-only`.  This allows me to do: ```vim `git dno````

## Use Case B: Git Grep

In a similar way, you can pass the output of git grep into the arglist: `git grep --name-only search`.

# Another Way To Grep

There is also something called the `quickfix list`, which is very similar to the `arglist`.  Its basically the same thing except it is populated while vim is open.

Vim has a builtin `:Grep` command, that by default uses `grep` behind the scenes.  In my config, I have it setup to use `git grep` though.

The vim `:Grep` command will populate the quickfix list.

## Quickfix List Primer

You type `:copen` to view the quickfix list (if its not open).
You type `:next` and `:prev` to cycle through the quickfix list.
You type `[q` and `]q` if you have unimpaired (my config does).