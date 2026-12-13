# SAORI と PLUGIN の開発・動作確認

栞から処理を呼び出して結果を受け取るなら **SAORI**、ゴーストの起動やメニュー選択などのイベントを受け取るなら **PLUGIN** を使います。会話そのものを生成する栞（SHIORI）の追加方法は [ゴーストの導入と起動](/eightman999/Ourin/wiki/Getting-Started) にあります。

以下は 2026年12月13日時点の開発版向けです。Windows DLL の試験には専用ヘルパーを同梱したビルドが必要です。作業用のゴーストで試し、配布された原本や既存のセーブは変更しないでください。

## SAORI を内蔵 YAYA から呼ぶ

例として、文字列を置換できる SSU を使います。入手済みの信頼できる `ssu.dll` を使う場合の手順です。

1. 作業用ゴーストの `ghost/master/` に `ssu.dll` を置きます。下の例では YAYA の設定ファイルと同じ階層です。
2. 設定の「Windows DLL」で用途を「SAORI」にし、その `ssu.dll` を選んで許可します。栞は内蔵 YAYA を使います。
3. 作業用の `yaya.txt` が読み込む辞書に、試験用の関数を追加します。既存のイベント名と重複しないようにしてください。

```text
OnProbeReplace
{
    FUNCTIONEX('./ssu', 'replace', '桜と鈴', 'と', 'の')
}
```

4. Ourin を再起動し、試験用ゴーストの会話などから `OnProbeReplace` を呼び出します。関数の戻り値は「桜の鈴」です。定義しただけではイベントは発生しません。

自作する場合は、まず `GET Version SAORI/1.0` で文字コードを確かめ、次に `EXECUTE SAORI/1.0` を試します。内蔵 YAYA の `FUNCTIONEX` は、Windows SAORI が通知した文字コードを使います。明示的な文字コード指定があればそちらを確認してください。

次は、試験用の SAORI に引数を 1 個渡す要求と応答の例です。通信の各行は CRLF で区切り、ヘッダーの後に空行を入れます。

```text
EXECUTE SAORI/1.0
Charset: UTF-8
Argument0: test

```

```text
SAORI/1.0 200 OK
Charset: UTF-8
Result: echoed

```

返り値は `Result`、複数の追加値には `Value0`、`Value1` などを使います。Windows 栞の内部で別の DLL を直接読み込む場合は、呼び出す側の [依存 DLL 設定](/eightman999/Ourin/wiki/Windows-DLL) も確認してください。

## PLUGIN のメニューを作る

ここでは自作の `example.dll` がすでに `PLUGIN/2.0` の要求に応答できると仮定します。以下の設定例だけで DLL が生成されることはありません。

1. [DevTools](/eightman999/Ourin/wiki/DevTools) の「基本設定」でデータフォルダを確認します。テスト用の `plugin/example/` に `example.dll`、`descript.txt`、`message.japanese.txt` をまとめます。
2. `descript.txt` に表示名、DLL のファイル名、ほかの拡張と重ならない ID、メニュー項目の ID を指定します。

```text
Charset,UTF-8
name,Example Menu
filename,example.dll
id,ourin-example-menu
menu,show_greeting
```

3. `message.japanese.txt` に日本語環境での表示名を設定します。`menu.` の後ろは上の項目 ID と揃えます。

```text
menu.title,あいさつ
menu.show_greeting,あいさつを表示
```

4. 設定の「Windows DLL」で「プラグイン（PLUGIN）」を選び、`example.dll` を許可します。Ourin を再起動してゴーストを表示し、メニューバーの Ourin から「プラグイン(P)」→「あいさつを表示」を選びます。
5. DLL 側で `GET PLUGIN/2.0` の `ID: OnMenuExec` と `Reference5: show_greeting` を確認します。次の応答を返すと、桜スクリプトであいさつを表示できます。

```text
PLUGIN/2.0 200 OK
Charset: UTF-8
Script: \0こんにちは。\e

```

### 表示されないとき

| 症状 | 確認すること |
| --- | --- |
| メニューがない | 導入先、`filename`、プラグイン ID、`menu` と表示名の対応を確認します。 |
| 名前は出るが選べない | 説明情報だけが認識されている場合があります。DLL の許可、ファイル更新後の再許可、初期化の成否を確認します。 |
| 選択できるが発話しない | イベント ID とメニュー項目 ID が合うか、応答に `Script` があるかを確認します。`Value` だけの応答はデータとして扱われます。 |
| 起動時だけ動かない | `OnGhostBoot` と `OnMenuExec` を区別して処理し、終了時の通知 `OnGhostExit` も確認します。 |

Windows 向けネイティブ DLL では `request` などの関数名の大文字・小文字を一致させます。`loadu` または `load`、`request`、`unload` の一般的な構成のほか、初期化を必要としない `request` のみの構成もあります。プロトコルや DLL インターフェースの詳細は [UKADOC の仕様リポジトリ](https://github.com/ukatech/ukadoc-spec) を参照してください。

### 発話の通知を受け取る

開発版のホストは要求行に `GET PLUGIN/2.0` または `NOTIFY PLUGIN/2.0` を使い、各行を CRLF で区切って空行で閉じます。ホスト発の `Sender` は空欄または省略です。ゴーストからの呼び出しではゴースト名が入ります。

`descript.txt` の `otherghosttalk,before` で発話直前、`otherghosttalk,after` で発話直後の `OnOtherGhostTalk` を受け取れます。省略すると届きません。

| 引数 | 内容 |
| --- | --- |
| `Reference0`、`Reference1` | ゴースト名と本体側の名前 |
| `Reference2` | カンマ区切りの理由。中断した発話の終了時には `break` が入ります。 |
| `Reference3`、`Reference4` | 発話を返したイベント ID と台本 |
| `Reference5` | ゴーストが受け取った引数をバイト値 1 で連結した文字列。空の引数も位置を保ちます。 |

「話しかける」で入力した場合、`Reference3` は `OnCommunicate` です。`Reference5` をバイト値 1 で分割すると、先頭が `user`、次が発言本文です。パスワード欄の入力への応答は通知しません。会話を外部サービスに渡すプラグインでは、送信先と用途、料金の有無を利用者に説明してください。

`loadu` または `load` を実装する場合、成功時は 0 以外を返します。0 なら一覧には情報だけが残り、`request` と `unload` は呼び出されません。開発用メニューでプラグインを再読み込みすると、処理中の要求が終わってからモジュールを入れ替え、文字コードとタイマーを設定し直します。

### 応答と終了時の動作（開発版）

何も実行しないときは `204 No Content` を返します。この応答に台本が付いていても Ourin は再生しません。`200 OK` では `Script` は再生用、`Value` はデータ用です。複数のゴーストを起動している場合は、通知元のゴーストで結果を確認してください。

⌘Q で終了すると、Ourin は受け付けた `OnGhostExit` などの処理とプラグインの終了を待ちます。強制終了時は保存を保証できません。プラグインの再読み込みでは、入れ替え前の処理を新しいインスタンスに引き継ぎません。

### Windows 版 PLUGIN の専用 DB

設定で許可した名前の SQLite 3 データベースを 1 つ使えます。既存ファイルの取り込みは行いません。仮想名には半角英数字で始まる英数字・`_`・`-` の 1〜64 文字と `.db` を使います。大文字と小文字は区別しません。DLL と同じ仮想フォルダに置き、ジャーナル方式を `DELETE` にしてください。

保存するには `unload` または `multi_unload` で、ジャーナルを削除して DB を閉じ、成功を返す必要があります。DB とジャーナルの合計は 4 MiB 以下です。破損した保存データ、書き込みの失敗、正常に終了しなかった場合は前回の保存を維持します。依存 DLL、Shared Value、.NET との併用はできません。

[ホーム](/eightman999/Ourin/wiki/Home) ・ [Windows DLL の設定と制限](/eightman999/Ourin/wiki/Windows-DLL)
