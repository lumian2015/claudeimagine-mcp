# Claude Imagine — Claude 画像生成 MCP サーバー & Claude Code プラグイン
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lumian2015-claudeimagine-mcp-d2544f26/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lumian2015-claudeimagine-mcp-d2544f26)


[English](./README.md) | [한국어](./README.ko.md) | **日本語** | [Español](./README.es.md) | [Português](./README.pt.md)

Claude単体では対応していないAI画像生成・編集・動画生成機能を追加するリモート [Model Context Protocol (MCP)](https://modelcontextprotocol.io) サーバーです。GoogleやOpenAIのAPIキー取得は不要で、一度接続するだけで `claude.ai`・Claude Desktop・Claude Code から日本語のまま画像や動画を作成できます。

> 本リポジトリは [Claude Imagine](https://claudeimagine.com/ja) の**非公式・独立**MCPサーバー設定ドキュメントです。Anthropic公式・提携サービスではありません。

- 日本語トップ（Web生成スタジオ）: [Claude 画像生成 — claudeimagine.com/ja](https://claudeimagine.com/ja)
- Claude Code 画像生成比較: [Claude Code 画像生成ガイド（MCP・Skill・API）](https://claudeimagine.com/ja/claude-code-image-generation)
- 画像生成できない理由と対処法: [Claudeは画像生成できない？](https://claudeimagine.com/ja/can-claude-generate-images)
- 動画生成ガイド: [Claude 動画生成](https://claudeimagine.com/ja/claude-video-generation)

## エンドポイント

```
https://claudeimagine.com/api/mcp
```

- 通信方式: Streamable HTTP
- 認証方式: OAuth 2.1（PKCE + 動的クライアント登録）。APIキーの手動設定は不要です。
- 無料枠: 無料登録で9クレジット＋MCP初回接続で6クレジット追加（有効期限14日）、合計 **15クレジット無料**（カード不要）。

## セットアップ手順

**Claude Code — プラグインとして導入（推奨）:**

```bash
/plugin marketplace add lumian2015/claudeimagine-mcp
/plugin install claude-imagine@claudeimagine-mcp
```

インストール後、`/mcp` を実行してブラウザでOAuthログインを1回完了すると利用可能になります。

**Claude Code — コネクタとして1コマンド追加:**

```bash
claude mcp add --transport http claude-imagine https://claudeimagine.com/api/mcp
```

**claude.ai / Claude Desktop:**  
`Customize` → `Connectors` → **+** → `Add custom connector` を開き、上記URLを貼り付けて接続してください。

## 利用できる11種類のMCPツール

| ツール名 | 内容 |
| --- | --- |
| `generate_image` | テキストからAI画像・イラスト生成。対応モデル：`nano-banana-2`（既定・1K 5クレジット）、`nano-banana-2.1`、`gpt-image-2.6`（1K標準3クレジット・品質選択/GIF対応）、`gpt-image-2.5`、`seedream-5.5`、`flux-3-image`、`flux-3-klein`、`z-image`（1クレジット）。 |
| `edit_image` | 既存画像のURLを指定して部分編集・背景変更・スタイル変換。 |
| `vectorize_image` | 生成画像やPNG/JPG/WebPを編集可能なSVGベクターに変換（2クレジット）。 |
| `list_styles` | サムネイル・本の表紙・ポスター・商品写真など24種のプリセットスタイル一覧（無料）。 |
| `generate_video` | テキスト・画像・参考動画から動画生成（`h3-max-turbo` 初回5秒480p無料、`grok-imagine`、`seedance-2.5`/`2.0`、`gemini-omni-1.2-flash`、`veo-3.1-fast`、`kling-4.0` 等）。 |
| `plan_product_ad` | 商品写真から広告画像・PR動画を作るガイド付きワークフロー。 |
| `quote_generation` | 生成前に正確な消費クレジットと残高を無料で見積もり。 |
| `check_generation` | 生成時間が長いタスクの結果を後から取得。 |
| `list_generations` | WebとMCPで生成した最近の履歴を参照。 |
| `list_models` | 利用可能なモデル一覧とリアルタイムのクレジット単価を取得。 |
| `get_credits` | 現在のクレジット残高を確認。 |

生成に失敗したタスクのクレジットは自動で返金されます。

## Skill と MCP の使い分け

Claude Code からリポジトリ内へ直接画像を保存するローカルスクリプトを使いたい場合は [Nano Banana Claude Skill](https://github.com/lumian2015/nano-banana-claude-skill/blob/main/README.ja.md) も併用できます。Web・MCP・Skillは同じクレジット残高を共有します。

## ライセンス

MIT — [LICENSE](LICENSE) を参照してください。
