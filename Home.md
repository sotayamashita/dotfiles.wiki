# Setup guide

:raised_hands: It is my own setup guide but I'm keenly aware people are using it for theirs.

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/sotayamashita/dotfiles/master/bin/dotfiles) run"
```


----
<br><br><br><br><br><br><br>



> It's a detail of Dotfiles. If you want to know how it works, please read this :smile:

```bash

```

#### Contents

* [Install](#install)
* [Manually](#manually)
* [Miscellaneous](#miscellaneous)

## Install

Using Git and then run the install script:

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/sotayamashita/dotfiles/master/bin/dotfiles) init"
#              │││└─ follow redirects
#              ││└── show error messages
#              │└─── don't show the progress meter
#              └──── fail silently (no output at all) on HTTP errors (H)

# Developer Experience
```

Git-free:

```bash
mkdir ~/.dotfiles; and cd ~/.dotfiles; and curl -#L https://github.com/sotayamashita/dotfiles/tarball/master | tar -xzv --strip-components 1 --exclude={README.md,LICENSE,.editorconfig}
```

<sub>[⇧ back to top](#contents)</sub>

## Custom OS X defaults

Change setting:

```bash
defaults write com.apple.appstore WebKitDeveloperExtras -bool true
#                    │                     │                 └─ changes
#                    │                     └─────────────────── setting
#                    └───────────────────────────────────────── pliset file
```

Confirm setting:

```bash
defaults read com.apple.appstore
```

<sub>[⇧ back to top](#contents)</sub>


## Manually

### Install softwares:

- Install Dropbox
- Install apps from App Store
- Install JDK8
- Install google IME
- Install JetBrain toolbox

### Check permissions

- `~.ssh` should be `775 700 (drwx------)`
- `~/.ssh/.pub` should be `644 (-rw-r--r--)`
- `~/.ssh/id_rsa` should be `600 (-rw-------)`

### Check keyboard shortcut

- <kbd>⌘`</kbd> [ref](https://superuser.com/questions/299241/in-mac-os-what-is-the-keyboard-shortcut-to-switch-between-windows-of-the-same-a)

### Generating a GPG key

- [ref](https://help.github.com/articles/generating-a-new-gpg-key/) 
- [ref](http://qiita.com/prince_0203/items/ef0e12f2f6d150ff0485)

## Install JDK

### Install OSX apps
- Google Chrome for surfing :surfer:
- Editor of JetBrain for coding :man_technologist:
- iTerm 2 for coding :man_technologist:
- 1 Password for password :key:
- Dropbox for data :package:
- Spotify for music :headphones:


### Configure Jetbrain Product
- Search and check `Show tabs in single row` on
- Search and check `Show line numbers` on
- Search and check `Ensure line feed at file end on Save` on
- Search and check `Show memory indicator`
- Install plugins:
  - .ignore
  - BashSupport
  - PlantUML
  - Markdown Navigator

### Font
- [mozilla/Fira](https://github.com/mozilla/Fira)

### Theme of all editors
- [Dracula - A dark theme for what](https://draculatheme.com/)

### Wallpaper
- [Neon-inspired wallpapers](http://www.opera.com/content/download/8526/270218/version/2/file/cad738b58ab61d1a4a392c185361be58179d8432__f6c8004cc8f1347c59e56e8dabd50176.zip) by [Luke Choice](http://velvetspectrum.com/)

### Screensaver
- [Apple TV Aerial Screensaver for Mac](https://github.com/JohnCoates/Aerial) by [John Coates](https://github.com/JohnCoates)

<sub>[⇧ back to top](#contents)</sub>

## Miscellaneous
> Anything I want to keep in mind.

### Wiki guide
`_Sidebar`:
```
<sub><strong><a href="https://github.com/sotayamashita/<repo>/wiki">HOME</a></strong>

<sub><strong>Title</strong></sub>
- item
- item
```

`_Footer`:
```
[issue]: https://github.com/sotayamashita/dotfiles/issues/new?labels=wiki

Need help or found a bug? [Create a issue][issue].
```

### Coding guide
- Shell Style is based on [Google Shell Style Guide](https://google.github.io/styleguide/shell.xml)

### Acknowledgements
- [Mathias Bynens' dotfiles](https://github.com/mathiasbynens/dotfiles)
- [Nicolas Gallagher's dotfiles](https://github.com/necolas/dotfiles)
- [George Gritsouk's dotfiles](https://github.com/gggritso/dotfiles)
- [Cătălin Mariș's dotfiels](https://github.com/alrra/dotfiles)
- [Awesome Dotfiles](https://github.com/webpro/awesome-dotfiles)
- https://github.com/diimdeep/dotfiles
- https://gist.github.com/johan/6108880

<sub>[⇧ back to top](#contents)</sub>
