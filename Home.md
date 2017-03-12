> It's a detail of Dotfiles. If you want to know how it works, please read this :smile:

#### Contents

* [Bootstrap](#bootstrap)
* [Detailed explanation of it]()
* [Manually]()
* [Miscellaneous]()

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

<sub>[⇧ back to top](#contents)</sub>


## Detailed explanation of it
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

## Git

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


## :muscle: Manually
> It will be set automatically instead of man power.

### Install OSX apps
- Google Chrome for surfing :surfer:
- Editor of JetBrain for coding :man_technologist:
- iTerm 2 for coding :man_technologist:
- 1 Password for password :key:
- Dropbox for data :package:
- Bear for memo :memo:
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


## :stuck_out_tongue: Miscellaneous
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
<h2 class="blog-feedback-header with-twitter">Have feedback? Let <a href="https://twitter.com/sota0805?lang=en"  target="blank">@sota0805</a> know on Twitter.</h2><p class="blog-feedback-description">Need help or found a bug? <a href="https://github.com/sotayamashita/<repo>/issues/new?labels=wiki">Create a issue</a>.</p>
```

### Coding guide
- Shell Style is based on [Google Shell Style Guide](https://google.github.io/styleguide/shell.xml)

### Acknowledgements
- [Mathias Bynens' dotfiles](https://github.com/mathiasbynens/dotfiles)
- [Nicolas Gallagher's dotfiles](https://github.com/necolas/dotfiles)
- [George Gritsouk's dotfiles](https://github.com/gggritso/dotfiles)
- [Awesome Dotfiles](https://github.com/webpro/awesome-dotfiles)

<sub>[⇧ back to top](#contents)</sub>
