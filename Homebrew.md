After run `brew doctor`, Homebrew will provide helpful instructions for dealing with warnings and errors. I've tried to cover the most common sources of warnings and errors. If you run into an issue I haven't mentioned, try looking it up in the Homebrew GitHub Issues, or Google the error message.

**:warning: Warning: Your XQuartz (<version>) is outdated**

```
Warning: Your XQuartz (2.7.7) is outdated
Please install XQuartz 2.7.8:
  https://xquartz.macosforge.org
```

=> Download new version from https://xquartz.macosforge.org  
\-\-\-
<br><br>


**:warning: `/usr/bin` occurs before `/usr/local/bin`**

=> Run the command below (as recommended by Homebrew):

```
# bash
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.bash_profile

# fish
"set PATH $PATH /usr/local/sbin" >> ~/.config/fish/config.fish
```
\-\-\-
<br><br>


**:warning: Experimental support for using Xcode without the "Command Line Tools"**

=> You probably upgraded from Lion to Mountain Lion but didn't reinstall the Command Line Tools.

\-\-\-
<br><br>


**:warning: Error: No such file or directory - /usr/local/Cellar**

=> Run the command to create the `/usr/local/Cellar` below:

```
sudo mkdir /usr/local/Cellar
``` 
\-\-\-
<br><br>


**:warning: `/usr/local/etc` isn't writable**  
**:warning: Cannot write to `/usr/local/Cellar`**

=> Run the command to change permission below:

```
sudo chown -R `whoami` /usr/local
```
\-\-\-
<br><br>


**:warning: Warning: Unbrewed header files were found in /usr/local/include.**

```
Warning: Unbrewed header files were found in /usr/local/include.
If you didn't put them there on purpose they could cause problems when
building Homebrew formulae, and may need to be deleted.
```

=> Run the command to rm files below:

```
rm /usr/local/lib/libgd.2.0.0.dylib
```
\-\-\-
<br><br>


**:warning: Warning: You have unlinked kegs in your Cellar**

```
Warning: You have unlinked kegs in your Cellar
Leaving kegs unlinked can lead to build-trouble and cause brews that depend on
those kegs to fail to run properly once built. Run `brew link` on these:
    git-lfs
    vim
```

=> Run the command to link formulae:

```
brew link <formulae>
```  
\-\-\-
<br><br>