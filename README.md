# 凪 0.1.0 (1)｜iPhone向けのコンパイル確認

iOS 16以降のiPhoneで動かすことを想定した、SwiftUIとWKWebViewのアプリです。同梱の仮想CPUが8ビットの機械語を実行します。iOS自体を置き換えるものではありません。

## ソースを試す

`Nagi-0.1.0-Source.zip` を展開してください。ブラウザで試す場合は `Nagi/Nagi-Offline.html`、MacのXcodeで試す場合は `Nagi/ios/README.md` を開きます。

ZIPは202,411バイト。SHA-256は `d21687dacdfb860ab0499ac4c8a6630e9ebcad391f41f46cfcf003f0d0d512a1` です。

## GitHub Actions

公開リポジトリの既定ブランチで、所有者が手動で開始した場合だけ実行します。push、PR、自動再実行では動きません。

- [標準のmacos-15ランナー](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)とXcode 16.4を使い、10分以内で終了する設定です。公開リポジトリ向け標準ランナーの実行は[無料](https://docs.github.com/en/billing/concepts/product-billing/github-actions)です。
- 元ZIPのハッシュを確認してから、署名を無効にして実機向けReleaseを1回コンパイルします。arm64実行ファイル、アプリ識別情報、同梱HTMLとJSの一致を確認します。
- 結果は公開される実行サマリーに表示します。失敗時は工程名と、取得できた場合に限りSwiftの行・列番号とエラーの種類を表示します。Xcodeの生ログ、ビルド成果物、キャッシュはアップロードしません。

**合格しても実機での動作確認や配布は完了していません。** このジョブは署名済みIPAを作りません。Appleの認証情報、署名鍵、プロファイル、端末識別子をこのリポジトリに置かないでください。
