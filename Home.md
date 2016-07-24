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


## Git

<img src="https://git-scm.com/images/logos/2color-lightbg@2x.png" width="400" />

Custom:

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



## Fonts

<img src="https://github.com/andreaslarsen/monoid/raw/master/Utilities/Images/MonoidReadme.png" width="400" />

* [mozilla/Fira](https://github.com/mozilla/Fira)
* [larsenwork/monoid](https://github.com/larsenwork/monoid)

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