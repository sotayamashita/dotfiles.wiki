> :jp: Written in Japanese - http://fishshell.com/docs/current/tutorial.html

fish の文法にまだまだ慣れていないので自分用のメモとして書いています。自分のメモですがいつでもフィードバックは受け付けています。bash を使っている人が思うので分かりやすいように bash と fish の文法を比較しながら説明していきます。

## 分岐処理

**fish**

```fish
if type fisher > /dev/null/ 2>&1
  echo 'true'
else 
  echo 'false'
end
```

```fish
type fisher > /dev/null 2>&1; and echo 'true'; or echo 'false'
```


## 関数

関数として定義されている一覧を `functions` というコマンドを使うことで確認することができます。また `functions` の引数にコマンド名を指定することでその関数の定義を見ることができます。

**bash**

```bash
type_exists() {
  if type $1 > /dev/null 2>&1; then
    return 0
  fi
  return 1
}
```

**fish**

```fish
function type_exists
  if type $argv > /dev/null/ 2>&1
    return 0
  end
  return 1
end
```

## サブコマンド

サブコマンドとはあるコマンドのもとで使われるもののことです。この説明だと思いますので以下の例を見てください。`bash` と `fish` のコードでは `~/.ssh/config` の中身を特定の単語でグレップしています。この時に `bash` ではバッククォートを使っています。一方 `fish` では括弧を使ってサブコマンドを実現しています。

**bash**

```
tomahawk -h `cat ~/.ssh/config | grep $argv`
```

**fish**

```fish
tomahawk -h (cat ~/.ssh/config | grep $argv)
```

## プロンプト

fish では `shell_prompt` というのがあっていてそこに関数の定義をすることで簡単にプロンプトの見た目を変更することができます：

**bash**

```bash
export PS1="\h:\u\[$(tput sgr0)\]"
```

**fish**

```fish
function shell_prompt
  echo "$hostname:$username"
end
```

`bash` のプロンプトの `PS1` に関しては [>_.bashrc PS1 generator](http://bashrcgenerator.com/) を使うことで簡単に作ることができます。[Fishery](https://github.com/fishery) でもこんなのが欲しいので時間があれば作ります。

## 参考

* [fish-shellを使ってみませんか](http://qiita.com/mtwtk_man/items/dde92d0a6024bc61fa58)