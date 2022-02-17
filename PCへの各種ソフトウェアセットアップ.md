# 背景
Macを新調したので、必要なバイオ関連ソフトウェア等のインストールについて覚え書きを兼ねて

# 画像解析
imageJとFijiを入れておけばOK

# タンパク質イメージング
## Pymol
@Ag_smith先生の解説を参考に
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

を追記

### Xquartz
https://www.xquartz.org/
よりダウンロードする

## UCSF Chimera

# Pythonプログラミング関連
## Anaconda

## Pycharm

# R



