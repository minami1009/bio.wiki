# 背景
Macを新調したので、必要なバイオ関連ソフトウェア等のインストールについて覚え書きを兼ねて

# 画像解析
imageJとFijiを入れておけばOK

ググればダウンロードするところが見つかるはず

# タンパク質イメージング
PymolとChimeraを入れる

（普段はほとんどPymolだけど、最初のバイオインフォの講義でChimeraを使ったのでなんとなく両方入れている。あと、Autodock vinaとかはChimeraで動かせる。）


## Pymol
@Ag_smith先生の解説の通り
https://yoshitakamo.github.io/pymol-book/append01/installation.html

### Homebrew
https://brew.sh/index_ja.html
の通り、ターミナルに

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

を貼り付け

インストールが終わったら、
> ==> Next steps:
> - Run these two commands in your terminal to add Homebrew to your PATH:
>     echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/minami/.zprofile
>     eval "$(/opt/homebrew/bin/brew shellenv)"

の指示に従って、２つのコマンドを貼り付け

さらに、

`export PATH="/usr/local/bin:$PATH"`

を追記しておくと良いらしい

### Xquartz
https://www.xquartz.org/
よりダウンロードする

### Pymol
以上の準備が終わったら、ターミナルで

`brew install brewsci/bio/pymol`

で一発でインストールできる（本当に神…）

## UCSF Chimera

# Pythonプログラミング関連
## Anaconda

## Pycharm

# R



