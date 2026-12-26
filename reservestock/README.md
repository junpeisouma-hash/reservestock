# リザスト for Claude Code

リザストの事業者アカウントでログインすると、イベントの申込状況や個別予約の予定、メルマガの有効読者数を確認できます。提供元はクラウドリンク株式会社です。

## インストール

Claude Code の最新版を使い、ターミナルで次のコマンドを実行してください。

```sh
claude plugin install reservestock --marketplace https://mcp.reservestock.jp/claude/marketplace.json
```

Claude Code を起動し、すでに起動中の場合は `/reload-plugins` を実行します。`/mcp` で reservestock を選んで認証を開始してください。同じ端末のブラウザーでリザストにログインし、アカウント名と「Claude Code」の表示を確認して「参照を許可する」を選びます。API キーやパスワードを会話に貼り付ける必要はありません。

## 質問例

- 接続中のリザストのアカウント名と使用地域を教えて。
- 今週開催する単発イベントの名前、参加人数、定員を一覧にして。
- 明日の個別予約を時刻順に並べて。
- メルマガごとの有効読者数を教えて。

## データと権限

Claude Code からリザストのサーバーに照会し、参照した項目を Claude に返します。接続は参照専用です。予約の変更、参加者名簿の取得、メルマガの配信はできません。接続先 URL の `/chatgpt/mcp` は複数のクライアントで共用するリザストの参照用エンドポイントです。

接続の管理には `/mcp` を使います。削除する場合は `claude plugin uninstall reservestock@reservestock-jp` を実行してください。

[リザスト](https://www.reservestock.jp/) ｜ [利用規約・プライバシー](https://www.reservestock.jp/service_provider_sessions/provacy_policy) ｜ [お問い合わせ](https://www.reservestock.jp/inquiries)
