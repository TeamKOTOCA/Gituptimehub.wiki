## 概要
GITUptimeHub はサービス稼働状況の変化を検知し、各種 Webhook に通知する仕組みを持っています。  
対応している Webhook は以下です：

- Discord
- Slack
- Nomal (任意の HTTP POST 先)

## 環境変数設定

| 環境変数 | 説明 | 複数設定 |
|----------|------|----------|
| DISCORD_WEBHOOK_URL | Discord の Incoming Webhook URL | × |
| SLACK_WEBHOOK_URL   | Slack の Incoming Webhook URL   | × |
| NOMAL_WEBHOOK_URL   | 任意の Webhook URL              | ○（カンマ区切りで複数指定可） |

[Github Action Secrets](https://docs.github.com/ja/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)を参考に設定してください。

## イベント形式

`result/*.json` の最新と一つ前の結果を比較して、状態変化があったものをイベントとして抽出します。

### イベントオブジェクト

```json
{
  "type": "service_up",   // service_up / service_down
  "label": "kotoca公式サイト",
  "category": "kotoca_services",
  "prevStatus": "down",
  "currentStatus": "up",
  "detectedAt": "2025-12-25T06:23:36.934Z"
}
```

* `type`：状態変化の種類
* `label`：サービス名
* `category`：カテゴリ
* `prevStatus`：前回の状態 (`up` / `down`)
* `currentStatus`：現在の状態 (`up` / `down`)
* `detectedAt`：検知時刻

---

## Webhook 送信ロジック

1. 最新と一つ前の `result/*.json` を読み込む
2. 状態変化を抽出する (`extractEvents`)
3. 環境変数に設定されている Webhook に送信
4. NOMAL は複数 URL に同時送信可能

### Nomal Webhook

* 任意の HTTP POST 先に JSON を送信
* 複数 URL に対応（カンマ区切りで設定）
* payload 例:

```json
{
  "source": "GITUptimeHub",
  "generatedAt": "2025-12-25T06:23:36.934Z",
  "events": [
    {
      "type": "service_up",
      "label": "kotoca公式サイト",
      "category": "kotoca_services",
      "prevStatus": "down",
      "currentStatus": "up",
      "detectedAt": "2025-12-25T06:23:36.934Z"
    }
  ]
}
```

* 自動的に最新と一つ前の結果を読み込み、必要な Webhook に送信します
* Discord / Slack / NOMAL を同時に使うことも可能です