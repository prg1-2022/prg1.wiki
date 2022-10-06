[2022-10-06 に叢先生が書かれていた Slack のメッセージ](https://prg1-2022.slack.com/archives/C0430LSHWLC/p1664973402450089)について詳しく説明します．

> Homebrew・sbt が正常にインストールされているはずなのに、brew ・sbt コマンドを実行したときに `command not found` というエラーが出た場合、新しいターミナルを開いて、再びコマンドを実行してみましょう。これで問題が解決するケースが結構あります。

この原因はふたつあります．ひとつは叢先生が書かれているとおりターミナルウィンドウを新しく表示することで対応できます．もうひとつはインストール後の設定の不備です．どちらも関連する内容です．

背景は OS に依存せず Linux, macOS, Windows に共通する課題です．パソコンにコマンドをインストールすれば（一応）すぐに利用できるようになります．ただ，コマンドを利用するときに「そのコマンドのありかを正確に指定すれば」の話です．たとえば，M1 macOS にインストールした sbt のありかは  `/Users/wakita/Library/Application Support/Coursier/bin/sbt` です．ターミナルから，この長いコマンドを正確に入力すれば， `command not found` にはならないはずです．

# パスとコマンドの実行

ただ，正式でやたらに長いコマンドを毎回入力してられません．そこで，ぼくらをサポートしてくれる仕掛けが **パス** と呼ばれるものです．Mac と Linux のユーザはターミナルで `echo $PATH` を実行してみて下さい．Windows ユーザはターミナルから `path` を実行してみて下さい．以下は私の Mac での実行例です．

~~~
😃 ~ % echo $PATH
./bin:/Users/wakita/.rbenv/shims:/opt/homebrew/bin:/opt/homebrew/sbin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Users/wakita/Dropbox/bin:/Users/wakita/.config/nvim/pack/bundle/start/fzf/bin:/Users/wakita/Library/Application Support/Coursier/bin
~~~

これは `:` で区切ったフォルダのリストです．結果は人によって多少異なります．

見にくいので改行して整理して，コメントを加えたものが以下です．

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

ターミナルからコマンド名を入力すると，システムはこれらのフォルダのどこかにないか探し，最初に見つかったものを起動します．たとえば，わたしの設定で `brew` コマンドを起動すると，最初に `/Users/wakita/.rbenv/shims` フォルダのなかを探すのですがここには `brew` は見つかりません．つぎに `/opt/homebrew/bin` のなかを探しと `brew` が見つかる．そこで「`/opt/homebrew/bin/brew` を起動する」という仕掛けです．

`sbt` コマンドを実行する場合は，`sbt` に対応したコマンドはパスのなかになかなか見つかりません．一番最後の `/Users/wakita/Library/Application Support/Coursier/bin` にようやく見つかって，それが起動されます．

## で，Homebrew で **command not found** となるのは？

Homebrew を適切にインストールすればパスに Homebrew 関連のフォルダが追加されるはずです．もしもパスに Homebrew 関連のフォルダが含まれていなければ，Homebrew 関連のコマンドを利用できません．`brew` コマンドを入力したときに `command not found` と表示されてうまくいかないのは **適切にインストール** していないためです．

Homebrew をインストールすると，画面にいろんなものが表示されます．一番最後の10行くらいのところに，インストール後の作業のお願いが表示されます．この作業がパスの設定に該当します．この作業を怠れば Homebrew の機能が利用できません．英語を無視せずによく読んで下さい．

（教育的ではないので）英語の内容の解説はしません．

インストール後の作業をし終えても，インストール作業を実施したターミナルのウィンドウにはパス設定は更新されません．もうひとつ別のターミナルウィンドウを開いて試して下さい．新しいウィンドウではちゃんと利用できるはずです．