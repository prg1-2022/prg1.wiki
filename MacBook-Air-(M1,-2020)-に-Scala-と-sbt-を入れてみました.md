# インストール対象の Mac の仕様

- MacBook Air (M1, 2020)
- Apple M1
- メモリ 16 GB

# インストールの概要

基本的には、[公式サイト](https://www.scala-lang.org/download/)の macOS 用の説明にしたがってインストールしました。ログ出力を読んで下さい。落とし穴があります。

[Homebrew](https://brew.sh/index_ja) が必要です。まさか、Homebrew を使っていないなんてことないですよね？数千ものソフトウェアパッケージのインストールが可能なシステムです。Homebrew をインストールしてなかったらすぐにインストールして下さい。

# インストール作業

ターミナルを開いて公式サイトに紹介されたコマンド (`brew install coursier/formulas/coursier && cs setup`) を実行します。このコマンドは OpenJDK という Java の開発環境と Scala の開発環境を一括インストールします。

「なんで Scala だけじゃなくて、Java も必要なのか？」というのはとても正しい疑問です。そのことについては最初の講義で解説しますけれども、Scala というプログラミング言語は、Java という別のプログラミング言語の実行系を借用して実行するからなんです。Java が動かないと Scala も動かないんです。

このスクリプトの実行中に

`~/.zprofile を書き換えますか？` などと（英語で）訊ねられます。これに「はい」と（英語で）答えればインストールは完了です。

Homebrew でインストールするソフトウェアは普通は `/opt/homebrew/` 以下に保存されます。`cs setup` コマンドを用いてインストールされるソフトウェアは `~/Library/Application Support/Coursier/` に保存されるようです。

# インストール状況の確認

さて、正しくインストールできたか確認しましょう。ターミナルで `java -version` を実行してみて下さい。正常にインストールできていたら、以下のような出力が得られます。

```
😃 ~ % java -version
openjdk version "18.0.2.1" 2022-08-18
OpenJDK Runtime Environment Homebrew (build 18.0.2.1+0)
OpenJDK 64-Bit Server VM Homebrew (build 18.0.2.1+0, mixed mode, sharing)
```

もしこのような出力でなくエラーっぽいものが出力される場合は、たぶん Java の初期設定が不完全です。（脇田もはまりました）

実は `cs setup` でインストールしたときのログに以下のような出力が含まれていたはずです。

```
==> Caveats
For the system Java wrappers to find this JDK, symlink it with
  sudo ln -sfn $(brew --prefix)/opt/openjdk/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk

（脇田の超訳：今インストールした Java の開発キットをシステムに標準的な Java のラッパーに知らせるために以下の作業をして下さい）
```

Java の初期設定が不完全で `java -version` が正しく動作しない人は以下のコマンドで初期設定を完了してから、再度 `java -version` を実行してみて下さい。

```
sudo ln -sfn $(brew --prefix)/opt/openjdk/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk
```

この説明のとおり実行してもインストールができなかった場合は

> サルのようにググって、ちゃんと理解しないまま、今となっては時代遅れで、M1 Mac に対応していない、下手したら Windows 用のインストール方法の真似などをして、システムを滅茶苦茶にしてから始めて「ちゃんとやったんですけど（泣き）」と訴えて、「macOS を再インストールして始めやからやりなおしましょうか」と冷たくあしらわれる

ことのないように、すぐにスタッフに連絡を下さい。

ググるときは、最低限、以下を確認して下さい。

- 解説記事が対象としている Mac 向けであること

- 自分の Mac と同じシステムアーキテクチャであること（特に旧世代のインテル Mac か新世代の M1 Mac かは大きな違い）

- macOS のバージョンが自分が使っている macOS のバージョンに近いこと

- 経験を積んだ解説者が説明したものであること。（文章の質。記事の参照先が公式なものか、他のヘタレ記事かで見分けて下さい。）