# リザスト for Claude Code

クラウドリンク株式会社が提供するリザストの参照専用プラグインです。
リザストにログインしてイベント、個別予約、メルマガの有効読者数を確認できます。

## インストール

最新版の Claude Code を使い、ターミナルで以下を実行します。

```sh
claude plugin install reservestock --marketplace https://mcp.reservestock.jp/claude/marketplace.json
```

Claude Code の `/mcp` で reservestock を選択し、同じ端末で認証します。
[詳しい手順と利用例](reservestock/README.md)

## 旧版をご利用の方へ

このブランチの 1.0.0 はブラウザーで参照を許可する方式です。書き込みはできません。
従来の API 実行キーを使う 0.2.0 は main ブランチに残しています。
プラグイン本体の利用条件は [reservestock/LICENSE](reservestock/LICENSE) をご覧ください。
