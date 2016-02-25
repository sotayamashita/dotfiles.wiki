## Install

**Git-free**

Install dotfiles without git. It works only first time. It's a kind of bug:

```javascript
mkdir ~/.shdr and cd ~/.shdr; curl -#L https://github.com/sotayamashita/dotfiles/tarball/master | tar -xzv --strip-components 1 --exclude={README.md,bootstrap.sh,LICENSE-MIT.txt}
```

## TODO

* [ ] `~/.gitconfig` にシンボリックリンクを自動で貼る

```sh
# gitconfig
$ ln -s ~/.shdr/git/gitconfig ~/.gitconfig
```

* [ ] `~.gitignore` にシンボリックリンクを自動で貼る

```sh
# gitignore
$ ln -s ~/.shdr/git/gitignore ~/.gitignore
```

ref: http://apple.stackexchange.com/questions/115646/how-can-i-create-a-symbolic-link-in-terminal


## Git

https://twitter.com/elijahmanor/status/697055097356943360