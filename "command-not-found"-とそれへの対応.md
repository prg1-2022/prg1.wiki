[2022-10-06 に叢先生が書かれていた Slack のメッセージ](https://prg1-2022.slack.com/archives/C0430LSHWLC/p1664973402450089)について詳しく説明します．

> Homebrew・sbt が正常にインストールされているはずなのに、brew ・sbt コマンドを実行したときに `command not found` というエラーが出た場合、新しいターミナルを開いて、再びコマンドを実行してみましょう。これで問題が解決するケースが結構あります。

この原因はふたつあります．ひとつは叢先生が書かれているとおりターミナルウィンドウを新しく表示することで対応できます．もうひとつはインストール後の設定の不備です．どちらも関連する内容です．

背景は OS に依存せず Linux, macOS, Windows に共通する課題です．パソコンにコマンドをインストールすれば（一応）すぐに利用できるようになります．ただ，コマンドを利用するときに「そのコマンドのありかを正確に指定すれば」の話です．たとえば，M1 macOS にインストールした sbt のありかは  `/Users/wakita/Library/Application Support/Coursier/bin/sbt` です．ターミナルから，この長いコマンドを正確に入力すれば， `command not found` にはならないはずです．

ただ，正式でやたらに長いコマンドを毎回入力してられません．そこで，ぼくらをサポートしてくれる仕掛けが **パス** と呼ばれるものです．Mac と Linux のユーザはターミナルで `echo $PATH` を実行してみて下さい．Windows ユーザはターミナルから `path` を実行してみて下さい．以下は私の Mac での実行例です．

~~~
😃 ~ % echo $PATH
./bin:/Users/wakita/.rbenv/shims:/opt/homebrew/bin:/opt/homebrew/sbin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Users/wakita/Dropbox/bin:/Users/wakita/.config/nvim/pack/bundle/start/fzf/bin:/Users/wakita/Library/Application Support/Coursier/bin
~~~

これは `:` で区切ったフォルダ群のリストです．見にくいので改行してコメントを加えて整理したのものが以下です．結果は人によって多少異なります．

~~~
😃 ~ % echo $PATH
/Users/wakita/.rbenv/shims                              # Ruby の仮想機械の設定
/opt/homebrew/bin                                       # Homebrew がコマンドをインストールする場所
/opt/homebrew/sbin                                      # Homebrew でコマンドをインストールする場所
/usr/local/bin                                          # Linux や Mac に標準的な構成
/usr/bin                                                # Linux や Mac に標準的な構成 
/bin                                                    # Linux や Mac に標準的な構成
/usr/sbin                                               # Linux や Mac に標準的な構成
/sbin                                                   # Linux や Mac に標準的な構成
/Users/wakita/Dropbox/bin                               # 脇田が Dropbox 上にインストールしたコマンド群
/Users/wakita/.config/nvim/pack/bundle/start/fzf/bin    # 脇田が使っている某マニアックなツールのありか
/Users/wakita/Library/Application Support/Coursier/bin  # Scala 関連のコマンドを cs がインストールした場所
~~~


## 参考ページ

- [Windows ユーザ向けの説明](https://atmarkit.itmedia.co.jp/ait/articles/1805/11/news035.html)