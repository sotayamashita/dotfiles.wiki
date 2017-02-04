> It's a detail of Dotfiles. If you want to know how it works, please read this :smile:

#### Contents

* :rocket: [Bootstrap](#bootstrap)
  * [Just Do it](#just-do-it)
* :mag: [Detailed explanation of it](#detailed-explanation-of-it)
  * Install
    * [Install xcode-select]()
    * [Install Homebrew]()
    * [Install Homebrew Formulas]()
    * [Install fish]()
    * [Install fisherman]()
    * [Install dotfiles]()
  * Create Symbolic Links
    * hoge
    * fuga
  * Other
* :muscle: [Manually](#muscle-manually)
  * [Install OSX Apps](#install-osx-apps)
  * [Install Fonts](#install-fonts)
  * [Set wallpaper](#set-wallpaper)
  * [Set Screensaver](#set-screensaver)
* :stuck_out_tongue: [And others](#stuck_out_tongue-and-others)
  * [Coding Guide](#coding-guide)
  * [Acknowledgements](#acknowledgements)

## Bootstrap
### Just Do it

Using Git and then run the install script:

```javascript
sh -c "`curl -fsSL https://raw.githubusercontent.com/sotayamashita/dotfiles/master/bootstrap.sh`"
```

Git-free:

```javascript
mkdir ~/.dotfiles and cd ~/.dotfiles; curl -#L https://github.com/sotayamashita/dotfiles/tarball/master | tar -xzv --strip-components 1 --exclude={README.md,LICENSE}
```

<sub>[⇧ back to top](#ontents)</sub>


## Detailed explanation of it
### Check Command Line Tools (CLT) for Xcode
```bash
#######################################
# Install xcode-select
# Arguments:
#   none
# Returns:
#   none
#######################################
install_xcode() {
  if ! type xcode-select >&- && xpath=$( xcode-select --print-path ) && test -d "${xpath}" && test -x "${xpath}"; then
    info "Running xcode-select --install"
    xcode-select --install
  else
    success "xcode-select already installed"
  fi
}
```
<sub>[⇧ back to top](#ontents)</sub>


### Check Homebrew
```bash
#######################################
# Install homebrew
# Arguments:
#   none
# Returns:
#   none
#######################################
install_homebrew() {
  if ! type_exists "brew"; then
    info "Installing brew"
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
  else
    success "all fomulas already installed"
  fi
}
```
<sub>[⇧ back to top](#ontents)</sub>


### Create `~/.secrets` file

```javascript
# All
set AUTHOR_NAME                       "<Your Name>"
set AUTHOR_MAIL                       "<Your Email Address>"

# Git
set GIT_AUTHOR_NAME                   "$AUTHOR_NAME"
set GIT_COMITTER_NAME                 "$GIT_AUTHOR_NAME"
git config --global user.name         "$GIT_COMITTER_NAME"

set GIT_AUTHOR_MAIL                   "$AUTHOR_MAIL"
set GIT_COMITTER_EMAIL                "$GIT_AUTHOR_MAIL"
git config --global user.email        "$GIT_AUTHOR_MAIL"

set GIT_AUTHOR_SIGNINGKEY             "xxxxxxxx"
set GIT_COMMIT_SIGNINGKEY             "$GIT_AUTHOR_SIGNINGKEY"
git config --global user.signingkey   "$GIT_AUTHOR_SIGNINGKEY"

# NPM
set NPM_AUTHOR_NAME                   "$AUTHOR_NAME"
npm config --global init-author-name  "$NPM_AUTHOR_NAME"

set NPM_AUTHOR_EMAIL                  "$AUTHOR_MAIL"
npm config --global init-author-email "$NPM_AUTHOR_EMAIL"
```

* [Git - git-config Documentation](https://git-scm.com/docs/git-config)
* [config | npm Documentation](https://docs.npmjs.com/misc/config)

<sub>[⇧ back to top](#index)</sub>


## Install Homebrew formulae

**Install Homebrew**

```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

**Install formulas**

```bash
./brew.sh
```

**Uninstall Homebrew**

```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/uninstall)"
```

* [How do I uninstall Homebrew?](https://github.com/Homebrew/brew/blob/master/share/doc/homebrew/FAQ.md#how-do-i-uninstall-homebrew)

<sub>[⇧ back to top](#index)</sub>

## MySQL

`~/.my.cnf`:

```
prompt=\\u@\\h [\\d]>\\_
```

`~/.editrc`:

```
empty ...
```

* [4.5.1.2 mysql Commands](http://dev.mysql.com/doc/refman/5.6/en/mysql-commands.html)
* [Editline Library (libedit)](http://thrysoee.dk/editline/)

<sub>[⇧ back to top](#index)</sub>


## Git

<img src="https://git-scm.com/images/logos/2color-lightbg@2x.png" width="400" />

Custom:

```bash
$ vim ~/.secrets
```

```bash
# Git credentials
# Note in the repository, to prevent people from accidentally committing under my name
set GIT_AUTHOR_NAME "<name>"
set GIT_COMITTER_NAME "$GIT_AUTHOR_NAME"
git config --global user.name "$GIT_AUTHOR_NAME"

set GIT_AUTHOR_MAIL "<email>"
set GIT_COMITTER_EMAIL "$GIT_AUTHOR_MAIL"
git config --global user.email "$GIT_AUTHOR_MAIL"

set GIT_AUTHOR_SIGNINGKEY "xxxxxxxx"
set GIT_COMMIT_SIGNINGKEY "$GIT_AUTHOR_SIGNINGKEY"
git config --global user.signingkey "$GIT_AUTHOR_SIGNINGKEY"
```

* [GitHubでGPGによりデジタル署名されたコミットにバッジが表示されるようになったので設定してみる](http://qiita.com/prince_0203/items/ef0e12f2f6d150ff0485)
* [Telling Git about your GPG key](https://help.github.com/articles/telling-git-about-your-gpg-key/)

<sub>[⇧ back to top](#index)</sub>


## iTerm 2

<img src="https://cloud.githubusercontent.com/assets/1587053/14232267/44241d32-f9df-11e5-86ed-9c96befba0f3.png" width="400"/>

* Simple theme heavily inspired by @mathiasbynens's prompt by [Sota Yamashita](https://github.com/sotayamashita)

<sub>[⇧ back to top](#index)</sub>


## Sublime Text

<img src="https://d13yacurqjgara.cloudfront.net/users/305998/screenshots/1827862/post5_1x.png" width="400"/>

* [Yosemite Sublime Text Icon](https://dribbble.com/shots/1827862-Yosemite-Sublime-Text-Icon)
* Designed by [Jannik Siebert](https://dribbble.com/janniks)

<sub>[⇧ back to top](#index)</sub>



## :muscle: Manually

### Install OSX Apps

The list of minimum apps:

* Google Chrome - [Download latest version](https://www.google.com/chrome/browser/thankyou.html?platform=mac)
* IntelliJ - [Download latest version](https://www.jetbrains.com/idea/download/download-thanks.html)
* iTerm 2 - [Download latest version](https://www.iterm2.com/downloads.html)
* 1Password - [Download latest version](https://agilebits.com/downloads)
* Dropbox - [Download latest version](https://www.dropbox.com/downloading)
* Spotify - [Download latest version](https://www.spotify.com/uk/download/other/)
* Juice - [Download latest version](https://github.com/brianmichel/Juice)
* Quiver
* DbVisualizer

<sub>[⇧ back to top](#contents)</sub>


### Install Fonts

It's not necessary but it will improve readability:

* [mozilla/Fira](https://github.com/mozilla/Fira)
* [larsenwork/monoid](https://github.com/larsenwork/monoid)

<sub>[⇧ back to top](#contents)</sub>

### Setwallpaper

* [Node.js Wallpaper](https://nodejs.org/en/about/resources/)

<sub>[⇧ back to top](#contents)</sub>


### Set Screensaver

* [JohnCoates/Aerial](https://github.com/JohnCoates/Aerial) - Apple TV Aerial Screensaver for Mac

<sub>[⇧ back to top](#contents)</sub>


## :stuck_out_tongue: And others

### Coding Guide

* Shell Style is based on [Google Shell Style Guide](https://google.github.io/styleguide/shell.xml)

<sub>[⇧ back to top](#contents)</sub>


### Acknowledgements

Inspiration and code was taken from many sources, including:

* [Mathias Bynens' dotfiles](https://github.com/mathiasbynens/dotfiles)
* [Nicolas Gallagher's dotfiles](https://github.com/necolas/dotfiles)
* [George Gritsouk's dotfiles](https://github.com/gggritso/dotfiles)

<sub>[⇧ back to top](#contents)</sub>