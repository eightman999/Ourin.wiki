# DevTools で導入先を調べる

メニューバーの Ourin から「DevTools」を開きます。「View」→「DevTools を表示」（⌘D）からも開けます。このページの項目名は 2026年12月13日時点の開発版に合わせています。

## ゴーストや拡張を探す

1. 左側の「NAR一覧」を選び、「再読み込み」を押します。
2. 「種別」「名前」「パス」を確認します。ゴーストは `ghost`、プラグインは `plugin` です。同名の作品は「パス」で区別できます。
3. 「基本設定」で「データフォルダ」を確認し、「Finderで開く」を押します。データフォルダ欄は表示専用です。
4. 対象のフォルダを開きます。栞の指定は通常、ゴーストの `ghost/master/descript.txt` にあります。プラグインならそのプラグインの `descript.txt` を確認してください。

「NAR一覧」で確認できるのは導入されたパッケージです。Windows DLL の許可や起動結果は別に確認します。手順は [Windows DLL](/eightman999/Ourin/wiki/Windows-DLL) と [SAORI・PLUGIN 開発](/eightman999/Ourin/wiki/Plugin-Development) をご覧ください。

## そのほかの項目

| 項目 | 使い方 |
| --- | --- |
| SHIORIリソース | 「読み込み」で `sakura.name` と `kero.name` の値を確認します。空欄だけでは栞の起動失敗とは判断できません。 |
| セーブ共有 (SaveShare) | 対象のゴーストを選び、対応するセーブを `.ssg` で書き出し・読み込みします。読み込む前に元のデータをバックアップしてください。Windows 栞の専用保存とは別の機能です。 |
| Migrator | 移植作業向けです。通常のゴースト導入や、Windows DLL を個別に許可する手順では使いません。 |

## 同名のゴーストを UUID で区別する（開発版）

同名のゴーストを区別したいときは、Ourin を終了し、ターミナルでアプリのあるフォルダに移動します。次の例は確認した配布版のルストリカを UUID で起動します。作品の更新で UUID が変わることがあります。

```sh
open ./Ourin.app --args --ghost m4n64KPs99B4GodmLythlw==
```

起動中の相手を SSTP で指定するには `ReceiverGhostUUID` を使います。`EXECUTE` の `GetGhostUUIDList` は `GetGhostNameList` と同じ順で、インストール済みのゴーストの UUID を返します。大文字と小文字、末尾の `==` も含めて写してください。UUID のみを指定し、該当する相手が起動していなければ `404` が返ります。UUID を指定しても、DLL の実行許可は変わりません。

## 通信結果を調べる（SSP 2.9.47 対応の開発版）

自作ゴーストで公式サイトを 1 回取得し、本文をファイルに保存せずに応答を確認する例です。

```text
\![execute,http-get,https://furinlab.com/ourin/,--async=check,--info,--http3,--nofile]
```

`OnExecuteHTTPInfo` は転送を試みたときに 1 回だけ届きます。`Reference0` は上の例では `check` です。証明書の通知があればその後に届き、続いて `OnExecuteHTTPComplete` または `OnExecuteHTTPFailure` が届きます。重複などで実際に通信しなかった場合は情報通知がありません。`--async` の値を `On` で始めても情報通知の名前は変わりません。

RSS なら `OnExecuteRSS_Info`、iCal なら `OnExecuteICal_Info`、WebSocket の接続時なら `OnExecuteWebSocket_Info` です。取得できない項目は省略します。`--http3` は HTTPS で HTTP/3 を候補に加えます。最終的な選択は macOS と相手の対応により変わります。通信内容を報告するときは URL の秘密情報、本文、Cookie を取り除いてください。

## シェルだけを PNG に書き出す

開発版の `--offline-dump` は、ゴーストのフォルダからシェルを読み、サーフェスごとの外接矩形で PNG を作ります。アプリの窓も栞も起動しません。公開版 0.2.0 Public Beta 1 には含まれません。

ターミナルで Ourin.app のあるフォルダに移動し、次の例の `./ghost/example` を手元のゴーストのフォルダに置き換えます。出力先には新しいフォルダを指定してください。

```sh
./Ourin.app/Contents/MacOS/Ourin --offline-dump ./ghost/example \
  --dump-shell master --dump-scope 0 --dump-surface-list '0,surface1,10-15,!12' \
  --dump-output-dir ./preview --dump-output-prefix face_ --dump-error-log ./check.csv
```

この例は 0、1、10〜15 のうち 12 を除いた面を対象にします。最初の画像名は `face_0.png` です。相対パスはコマンドを実行したフォルダが基準です。既存のファイルは上書きしません。

| 目的 | オプション |
| --- | --- |
| 解析だけ行う | `--dump-surface-list` を省き、`--dump-error-log` で CSV を指定します。診断がなければファイルはできません。 |
| 当たり判定や顔を確認する | `--dump-surface-option collision` は判定の輪郭と名前を描きます。`backlog` は顔の範囲を切り抜きます。両方を `backlog,collision` と指定できます。 |
| 着せ替えを確認する | `--dump-bind '頭,帽子,1;服,制服,1'` のように指定します。初期状態はシェルの設定に従い、ユーザーの保存済みの着せ替えは使いません。 |
| コマごとに調べる | `--dump-animation 10` のように ID か名前を指定します。通常画像に加えて、対象のコマを `_0000.png` から順に書き出します。 |

入力は PNG と PNA に対応しています。画像マスクによる判定、複数アニメーションの同時進行や排他、構文診断の一部は未対応です。顔の範囲は `icon.rect` を優先します。自動検出で余白を再現できない場合は警告を記録します。素材を公開する前に作品の利用条件を確認してください。

[SSP の起動オプション一覧](https://ukatech.shillest.net/ukadoc-ssp/option.html)

## 変更後に確認すること

「Debug」→「プラグインを再読み込み」は読み込んだプラグインをいったん終了し、再検出します。使用中のプラグインにも影響するため、作業を終えてから実行してください。Windows DLL の許可を更新した場合は Ourin 自体を再起動します。

問題を報告するときは、Ourin と macOS の版、Mac の CPU、作品名、選択した栞、再現手順、表示されたエラーを控えます。パスに含まれるユーザー名や会話内容などを伏せてから [Issues](https://github.com/eightman999/Ourin/issues) に記入してください。

[ホームに戻る](/eightman999/Ourin/wiki/Home)
