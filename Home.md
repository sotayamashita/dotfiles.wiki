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


## iTerm 2

<img src="https://cloud.githubusercontent.com/assets/1587053/14232267/44241d32-f9df-11e5-86ed-9c96befba0f3.png" width="400"/>

* Simple theme heavily inspired by @mathiasbynens's prompt by [Sota Yamashita](https://github.com/sotayamashita)

**[⇧ back to top](#index)**


## Sublime Text

<img src="https://d13yacurqjgara.cloudfront.net/users/305998/screenshots/1827862/post5_1x.png" width="400"/>

* [Yosemite Sublime Text Icon](https://dribbble.com/shots/1827862-Yosemite-Sublime-Text-Icon)
* Designed by [Jannik Siebert](https://dribbble.com/janniks)

**[⇧ back to top](#index)**


## Acknowledgements

Inspiration and code was taken from many sources, including:

* [Mathias Bynens' dotfiles](https://github.com/mathiasbynens/dotfiles)
* [Nicolas Gallagher's dotfiles](https://github.com/necolas/dotfiles)
* [George Gritsouk's dotfiles](https://github.com/gggritso/dotfiles)

**[⇧ back to top](#index)**