

```
link() {
  from="$1"
  to="$2"
  echo "Linking '$from' to '$to'"
  rm -f "$to"
  ln -s "$from" "$to"
}
```

_ref: https://github.com/paulmillr/dotfiles/blob/master/symlink-dotfiles.sh#L13-L19_