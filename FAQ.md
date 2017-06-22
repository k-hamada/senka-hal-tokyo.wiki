## 全般

* `RPC.dll` , `Server.exe` は最新ですか？
  * ~~https://github.com/k-hamada/HAL/releases で配布されている最新のものを使いましょう~~
  * RPC.cs を変更したあとに、ビルドして出来た `RPC.dll` を Unity のディレクトリにコピーしてください

* `Server.exe` を起動していますか？
  * ~~`Server.exe` を起動して Unityで `Play` の順でやってみましょう~~
  * Server のプログラムを変更したあとに、IDE からサーバーを起動するか、ビルドして出来た `Server.exe` を実行してください

* ファイルは正しく配置されていますか？
  * Unityのディレクトリに `Server` は入れないでくださいね

* サンプルコードは正しくコピペできていますか？
  * 端が欠けていたりしませんか？


## Unity

* 良くわからないけど上手く動かない
  * コンソールにエラーは出ていませんか？
  * コンソールではスクリプト名の後ろにエラーが発生した行数が出るので確認してみましょう
  * ![console_error](https://github.com/k-hamada/HAL/wiki/images/console_error.png "console_error")

* コンソールの出し方が分からない
  * `Window` -> `Console` で表示できます

* スクリプトを書いたのに何も起こらない！
  * GameObjectにコンポーネントが追加されていますか？
  * Typoしていませんか？ `Start()` や `Update()` などは名前が違うと呼ばれません

* `Can't add script` と表示されてコンポーネントを追加できない
  * スクリプトのファイル名とクラス名は一致していますか？
  * 異なっていると追加できないので揃えてください
  * ![cant_add_script](https://github.com/k-hamada/HAL/wiki/images/cant_add_script.png "cant_add_script")

* Unityのレイアウトが見づらい
  * エディタ画面の右上の `Layout` と書かれているプルダウンからプリセット変更が可能です(Defaultが見やすいかも)
  * ![switch_layout](https://github.com/k-hamada/HAL/wiki/images/switch_layout.png "switch_layout")

* スクリプト編集時のエディタを変更したい
  * `Edit` -> `Preferences` の `External Tools` -> `External Script Editor` からエディタを指定しましょう

* 毎回最初からやり直している
  * シーンは保存していますか？
  * `File` -> `Save Scenes` からシーンを保存しましょう


## Server

* 良く分からないが起動できない
  * `Server.exe` は最新ですか？
  * ユーザー名やファイルパスに日本語は含まれていませんか？全角や半角スペースのないフォルダパスで実行してみてください

* ウイルス対策ソフトやWindowsにブロックされてしまう
  * ウイルスじゃないです
  * ブロックしているものを一時的に無効化するか、無視ファイルに `Server.exe` を加えましょう