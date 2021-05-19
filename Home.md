Welcome to the AozoraEpub3 wiki!



# AozoraEpub3のQ&A

# 小説家になろうでへ取得時に「SERIES/TITLE : タイトルがありません」とメッセージが表示される
httpのときに取得したインターネットショートカットのままの場合に発生する。インターネットショートカットを取得しなおすか、エディタでhttpsに変換するといい。

# 文字コード
文字コードはMS932とutf-8（BOM無し）です。JAVAが基本的にそれしか認識しません。

# 外字画像を使う
AozoraEpub3では画像注記の頭に、※をつけるだけで外字画像として認識する。

例

※［＃画像（あに濁点.png、横218×縦218）入る］

外字画像の形式は電書協EPUBを参考にして、透過pngで横218×縦218にしている。


# Apple Silicon M1でAozoraEpub3を動かしたい。
下記記事を参考にAzul Zulu Javaのarm64を入れてください。

https://qiita.com/shibukawa/items/797b7cbb7e530842e6f7

# GooglePlayブックスでルビがつくと文字が大きくなって、ルビが他の文字と重なる。
スタイル→行の高さ1.8を設定する。

# KDPとline-heightの問題
KDPでline-heightを削除しろと言われる。
AozoraEpub3/template/item/style/text.vm　の中のline-height: ${lineHeight};をコメントアウトしてください。


http://blog.livedoor.jp/denden_proj/archives/53830177.html

# 青空文庫形式作成用ツール
https://github.com/kyukyunyorituryo/aozora_tools

# kindlegenをダウンロード 
まず、Kindle Previewer 3をインストールします。


Kindle Previewer 3

https://kdp.amazon.co.jp/ja_JP/help/topic/G202131170

 OSにあったKindle Previewerをインストールしてください。kindlegenの単体での配布が終了しました。Windowsの場合はKindle Previewer 3をインストールし、Kindle Previewer 3フォルダー内に「C:\Users\user\AppData\Local\Amazon\Kindle Previewer 3\lib\fc\bin」kindlegenがあります。userはご自分のユーザー名に置き換えてください。
## 予約文字
青空文庫形式に使う予約文字はルビなどの注記に使用している記号です。これらの記号を文章内で使用すると。注記として認識されることがあります。そのために変わりに外字の書き方で置き換えています。
青空文庫内での説明
http://kumihan.aozora.gr.jp/extra.html

青空文庫用整形補助マクロでは「予約文字」として用意されています。

《　→　※［＃始め二重山括弧、1-1-52］

》　→　※［＃終わり二重山括弧、1-1-53］

［　→　※［＃始め角括弧、1-1-46］

］　→　※［＃終わり角括弧、1-1-47］

〔　→　※［＃始めきっこう（亀甲）括弧、1-1-44］

〕　→　※［＃終わりきっこう（亀甲）括弧、1-1-45］

｜　→　※［＃縦線、1-1-35］

＃　→　※［＃井げた、1-1-84］

※　→　※［＃米印、1-2-8］

# AozoraEpub3をフォークして自分用に改変する


## ビルド

* AozoraEpub3はJAVAで作られています。JAVAはJVMで動かすためにJDKでJARに変換しています。
* ビルドはant.xmlで実行しています。

### ビルド方法はPleiades All in One Eclipseを例にとって説明する。
* githubでクローンしたフォルダーを
* eclipseからワークスペースに追加する。
AozoraEpub3が開くとant.xmlを選択し右クリックで[実行][Antビルド]を選ぶとビルドが実行される。そうするとWindowsの場合はC:\Users\user\Desktop\AozoraEpub3-1.1.0b50Qにビルドフォルダーが作成される。

フォルダーを変更したい場合は、ant.xml内の下の内容を書き換えてください。
> <property name="dir.jarfile" value="C:/Users/user/Desktop/AozoraEpub3-1.1.0b50Q/"/>


