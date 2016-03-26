> Written in Japanese

fish の文法にまだまだ慣れていないので自分用のメモとして書いています。自分のメモですがいつでもフィードバックは受け付けています。bash を使っている人が思うので分かりやすいように bash と fish の文法を比較しながら説明していきます。

## 関数

関数として定義されている一覧を `functions` というコマンドを使うことで確認することができます。また `functions` の引数にコマンド名を指定することでその関数の定義を見ることができます。

**bash**

```bash
function info() {
  printf "\r  [ \033[00;34m..\033[0m ] $1\n"
}
```

**fish**

```fish
function info
  printf "\r  [ \033[00;34m..\033[0m ] $argv\n"
end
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