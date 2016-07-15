## Index

* [Install Dotfiles](#install-dotfiles)
* [Install Homebrew Formulae](#install-homebrew-formulae)
* [Minimum application](#minimum-application)
* [Fonts](#fonts)
* [Acknowledgements](#acknowledgements)

## Install Dotfiles

**Git-free**

Install dotfiles without git. It works only first time. It's a kind of bug:

```javascript
mkdir ~/.dotfiles and cd ~/.dotfiles; curl -#L https://github.com/sotayamashita/dotfiles/tarball/master | tar -xzv --strip-components 1 --exclude={README.md,bootstrap.sh,LICENSE-MIT.txt}
```

**[⇧ back to top](#index)**


## Install Homebrew formulae

```bash
./brew.sh
```

**[⇧ back to top](#index)**


## Git

**gitconfig**

```
[alias]
    # add
    a = add                           # add
    chunkyadd = add --patch           # stage commits chunk by chunk

    # via http://blog.apiaxle.com/post/handy-git-tips-to-stop-you-getting-fired/
    snapshot = !git stash save "snapshot: $(date)" && git stash apply "stash@{0}"
    snapshots = !git stash list --grep snapshot

    #via http://stackoverflow.com/questions/5188320/how-can-i-get-a-list-of-git-branches-ordered-by-most-recent-commit
    recent-branches = !git for-each-ref --count=15 --sort=-committerdate refs/heads/ --format='%(refname:short)'

    # branch
    b = branch -v                     # branch (verbose)

    # commit
    c = commit -m                     # commit with message
    ca = commit -am                   # commit all with message
    ci = commit                       # commit
    amend = commit --amend            # ammend your last commit
    ammend = commit --amend           # ammend your last commit

    # checkout
    co = checkout                     # checkout
    nb = checkout -b                  # create and switch to a new branch (mnemonic: "git new branch branchname...")

    # cherry-pick
    cp = cherry-pick -x               # grab a change from a branch

    # diff
    d = diff                          # diff unstaged changes
    dc = diff --cached                # diff staged changes
    last = diff HEAD^                 # diff last committed change

    # log
    l = log --graph --date=short
    changes = log --pretty=format:\"%h %cr %cn %Cgreen%s%Creset\" --name-status
    short = log --pretty=format:\"%h %cr %cn %Cgreen%s%Creset\"
    simple = log --pretty=format:\" * %s\"
    shortnocolor = log --pretty=format:\"%h %cr %cn %s\"

    # pull
    pl = pull                         # pull

    # push
    ps = push                         # push

    # rebase
    rc = rebase --continue            # continue rebase
    rs = rebase --skip                # skip rebase

    # remote
    r = remote -v                     # show remotes (verbose)

    # reset
    unstage = reset HEAD              # remove files from index (tracking)
    uncommit = reset --soft HEAD^     # go back before last commit, with files in uncommitted state
    filelog = log -u                  # show changes to a file
    mt = mergetool                    # fire up the merge tool

    # stash
    ss = stash                        # stash changes
    sl = stash list                   # list stashes
    sa = stash apply                  # apply stash (restore changes)
    sd = stash drop                   # drop stashes (destory changes)

    # status
    s = status                        # status
    st = status                       # status
    stat = status                     # status

    # tag
    t = tag -n                        # show tags with <n> lines of each tag message

    # svn helpers
    svnr = svn rebase
    svnd = svn dcommit
    svnl = svn log --oneline --show-commit

    # List contributors with number of commits
    contributors = shortlog --summary --numbered

    # Remove branches that have already been merged with master
    # a.k.a. ‘delete merged’
    dm = "!git branch --merged | grep -v '\\*' | xargs -n 1 git branch -d"

    # Interactive rebase with the given number of latest commits
    reb = "!r() { git rebase -i HEAD~$1; }; r"

[format]

    pretty = format:%C(blue)%ad%Creset %C(yellow)%h%C(green)%d%Creset %C(blue)%s %C(magenta) [%an]%Creset

[branch]

    autosetupmerge = true

[apply]

    # Detect whitespace errors when applying a patch
    whitespace = fix

[core]

    # Use custom `.gitignore`
    excludesfile = ~/.shdr/git/.gitignore

    # Treat spaces before tabs and all kinds of trailing whitespace as an error
    # [default] trailing-space: looks for spaces at the end of a line
    # [default] space-before-tab: looks for spaces before tabs at the beginning of a line
    whitespace = space-before-tab,-indent-with-non-tab,trailing-space

    # Make `git rebase` safer on OS X
    # More info: <http://www.git-tower.com/blog/make-git-rebase-safe-on-osx/>
    trustctime = false

    # Prevent showing files whose names contain non-ASCII symbols as unversioned.
    # http://michael-kuehnel.de/git/2014/11/21/git-mac-osx-and-german-umlaute.html
    precomposeunicode = false

    editor = vim

[color]

    # Use colors in Git commands that are capable of colored output when
    # outputting to the terminal. (This is the default setting in Git ≥ 1.8.4.)
    ui = auto

[color "branch"]

    current = yellow reverse
    local = yellow
    remote = green

[color "diff"]
    meta = yellow bold
    frag = magenta bold # line info
    old = red           # deletions
    new = green         # additions

[color "status"]

    added = yellow
    changed = green
    untracked = cyan

[diff]

    # Detect copies as well as renames
    renames = copies

[diff "bin"]

    # Use `hexdump` to diff binary files
    textconv = hexdump -v -C

[help]

    # Automatically correct and execute mistyped commands
    autocorrect = 1

[merge]

    # Include summaries of merged commits in newly created merge commit messages
    log = true

[push]

    # push easily. http://stackoverflow.com/a/23918418/89484
    default = current

    # Make `git push` push relevant annotated tags when pushing branches out.
    followTags = true

# URL shorthands

[url "git@github.com:"]

    insteadOf = "gh:"
    pushInsteadOf = "github:"
    pushInsteadOf = "git://github.com/"

[url "git://github.com/"]

    insteadOf = "github:"

[url "git@gist.github.com:"]

    insteadOf = "gst:"
    pushInsteadOf = "gist:"
    pushInsteadOf = "git://gist.github.com/"

[url "git://gist.github.com/"]

    insteadOf = "gist:"
```

**gitmessage**

```
# Summarize changes in around 50 characters or less
#
# More detailed explanatory text, if necessary. Wrap it to about 72
# characters or so. Explain the problem that this commit is solving.
# Focus on why you are making this change as opposed to how
# (the code explains that). Are there side effects or other
# unintuitive consequenses of this change?
# Here's the place to explain them.
#
# Example:
# - Animate thumbnail images when they appear
# - Trim thumbnail images larger than 200x200 px
# - Recache password database after changing password
# - Allow login passwords longer than 20 characters
#
# If you use an issue tracker, put references to them at the bottom,
# like this:
#
# Resolves: #123
# See also: #456, #789
```

**[⇧ back to top](#index)**


## Custom

```
$ vim ~/.secrets
```

```
# Git credentials
# Note in the repository, to prevent people from accidentally committing under my name
set GIT_AUTHOR_NAME "<name>"
set GIT_COMITTER_NAME "$GIT_AUTHOR_NAME"
git config --global user.name "$GIT_AUTHOR_NAME"

set GIT_AUTHOR_MAIL "<email>"
set GIT_COMITTER_EMAIL "$GIT_AUTHOR_MAIL"
git config --global user.email "$GIT_AUTHOR_MAIL"
```

**[⇧ back to top](#index)**

## Minimum application

* Google Chrome
* IntelliJ
* Slack
* iTerm 2
* MindNode
* ToggleDesktop

**[⇧ back to top](#index)**

## Fonts

* [mozilla/Fira](https://github.com/mozilla/Fira)
* [powerline/fonts](https://github.com/powerline/fonts)
* [madmalik/mononoki](https://github.com/madmalik/mononoki)

**Ligatures & Coding**

* [tonsky/FiraCode](https://github.com/tonsky/FiraCode/)
* [larsenwork/monoid](https://github.com/larsenwork/monoid)

**Setting**

Atom:

```css
atom-text-editor {
  text-rendering: optimizeLegibility;
}
```

* [Atom 1.1 is out](http://blog.atom.io/2015/10/29/atom-1-1-is-out.html)
* [Basic Customization](http://flight-manual.atom.io/using-atom/sections/basic-customization/)

**References**

* [Ligatures & Coding](https://medium.com/larsenwork-andreas-larsen/ligatures-coding-fonts-5375ab47ef8e#.1d78vowxj)

**[⇧ back to top](#index)**


## Acknowledgements

Inspiration and code was taken from many sources, including:

* [Mathias Bynens' dotfiles](https://github.com/mathiasbynens/dotfiles)
* [Nicolas Gallagher's dotfiles](https://github.com/necolas/dotfiles)
* [George Gritsouk's dotfiles](https://github.com/gggritso/dotfiles)

**[⇧ back to top](#index)**