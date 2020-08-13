Welcome to the AozoraEpub3 wiki!


AozoraEpub3をフォークして自分用に改変するためのwikiである。


# ビルド

* AozoraEpub3はJAVAで作られています。JAVAはJVMで動かすためにJDKでJARに変換しています。
* ビルドはant.xmlで実行しています。

### ビルド方法はPleiades All in One Eclipseを例にとって説明する。
* githubでクローンしたフォルダーを
* eclipseからワークスペースに追加する。
AozoraEpub3が開くとant.xmlを選択し右クリックで[実行][Antビルド]を選ぶとビルドが実行される。そうするとWindowsの場合はC:\Users\user\Desktop\AozoraEpub3-1.1.0b50Qにビルドフォルダーが作成される。

フォルダーを変更したい場合は、ant.xml内の下の内容を書き換えてください。
> <property name="dir.jarfile" value="C:/Users/user/Desktop/AozoraEpub3-1.1.0b50Q/"/>


