# リザーブストック（リザスト）for Google Antigravity

クラウドリンク株式会社が提供するリザーブストックの連携プラグインです。個別予約やイベントの申込状況を調べたり、メルマガの下書きを作成したりできます。

## インストール

このブランチには Antigravity 専用のファイルが入っています。[配布用 ZIP](https://github.com/junpeisouma-hash/reservestock/archive/refs/heads/antigravity.zip) を展開し、`plugin.json` があるフォルダで [Antigravity CLI](https://antigravity.google/docs/getting-started/?tab=cli) を使ってインストールします。

```sh
agy plugin validate --strict .
agy plugin install .
```

公式 Marketplace への掲載後は、検索欄で「リザスト」「リザーブストック」または「reservestock」を検索して追加できます。

## 接続と確認

1. [リザストのAPI実行キー](https://www.reservestock.jp/api_config)で、Antigravity 専用のキーを発行します。予定の確認には参照専用を選び、下書きの作成には該当する機能の変更権限を付けます。
2. Antigravity のプラグイン一覧で「リザーブストック（リザスト）」を有効にし、設定欄にキーだけを入力します。会話やソースコードにキーを貼らないでください。
3. 「リザストの使用地域を確認して」と依頼し、接続したアカウントを確認します。

## こんなときに

- 「今週の予約を日付ごとにまとめて。お客様の連絡先は不要です」
- 「来月のイベントで残席が少ないものを教えて」
- 「次のイベントを紹介するメルマガの下書きを作って。配信はしないで」

## データと権限

リザストの MCP 接続先は `https://www.reservestock.jp/api/mcp` です。操作名と引数がリザストに送られ、取得結果は Antigravity に返ります。実行できる操作と利用回数は契約とキーの権限に従います。変更や配信の前に、必ず対象と内容を確認してください。

認証に失敗した場合は、キーの期限、権限、最初に接続した回線をご確認ください。キーを再発行した場合はプラグインの設定を更新してください。利用を終了する場合はプラグインを無効化し、リザストで専用キーを失効させます。

## Review and setup

This branch contains the [Antigravity plugin bundle](https://github.com/junpeisouma-hash/reservestock/tree/antigravity). Validate and install it from the extracted directory using the commands above. Configure a dedicated ReserveStock API key through the plugin settings. A read-only key is sufficient to check the account time zone, appointments, event attendance and newsletter readership. The plugin uses a remote HTTPS MCP server and includes no local executables or hooks.

[サービス](https://www.reservestock.jp/) ・ [利用規約と個人情報の取扱い](https://www.reservestock.jp/service_provider_sessions/provacy_policy) ・ [お問い合わせ](mailto:appoint@reservestock.jp)
