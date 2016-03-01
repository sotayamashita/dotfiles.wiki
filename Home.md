## Install Dotfiles

**Git-free**

Install dotfiles without git. It works only first time. It's a kind of bug:

```javascript
mkdir ~/.dotfiles and cd ~/.dotfiles; curl -#L https://github.com/sotayamashita/dotfiles/tarball/master | tar -xzv --strip-components 1 --exclude={README.md,bootstrap.sh,LICENSE-MIT.txt}
```

## Install Homebrew formulae

```bash
./brew.sh
```

## Acknowledgements

Inspiration and code was taken from many sources, including:

* [Mathias Bynens' dotfiles](https://github.com/mathiasbynens/dotfiles)
* [Nicolas Gallagher's dotfiles](https://github.com/necolas/dotfiles)
