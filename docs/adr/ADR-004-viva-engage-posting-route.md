# ADR-004: Viva Engage 投稿経路の選定

| 項目 | 内容 |
|------|------|
| **ステータス** | Accepted |
| **決定日** | 2026-03-12 |
| **決定者** | チーム |
| **レビュー予定日** | 2026-09-12 |

---

## コンテキスト

RSS フィードを定期取得し、記事を Viva Engage（旧 Yammer）コミュニティへ自動投稿する Azure Functions ベースのシステムを構築する。

### 処理フローの概要

```
RSS フィード
       │  HTTP GET（定期ポーリング）
       ▼
  Azure Functions（Python）
       │  新着記事の抽出・整形
       ▼
  Viva Engage コミュニティへ投稿
```

### 技術的な前提条件

- 実行基盤：Azure Functions（Python）
- Azure サブスクリプション・テナントは運用中
- Managed Identity（システム割り当て）を Functions に付与済み
- サービスプリンシパル認証（非対話型）を前提とする
- リアルタイム性は不要（数分〜30 分の遅延は許容）

### 検討した選択肢

| ID | 選択肢 |
|----|--------|
| A | Logic Apps HTTPトリガー経由（Webhook）← 採用 |
| B | Microsoft Graph API 直接呼び出し |
| C | Yammer REST API 直接呼び出し |

詳細な比較は [ADR-004-decision-matrix.md](./ADR-004-decision-matrix.md) を参照。

---

## 決定

**選択肢 A：Logic Apps HTTP トリガー経由の Webhook 方式** を採用する。

### 採用アーキテクチャ概要

```
Azure Functions（Python）
  ┌─────────────────────────────────────────────┐
  │  [Timer トリガー]  30分ごと                   │
  │          │                                  │
  │          ▼                                  │
  │  RSS フィード取得・新着記事の抽出              │
  │          │                                  │
  │          ▼                                  │
  │  HTTP POST  →  Logic Apps HTTP トリガー URL  │
  │  { "title": "...", "body": "...", "url": "..." } │
  └─────────────────────────────────────────────┘
                │
                ▼
  Logic Apps（Consumption プラン）
  ┌─────────────────────────────────────────────┐
  │  [HTTP トリガー]  Functions からの POST を受信 │
  │          │                                  │
  │          ▼                                  │
  │  [Yammer コネクタ]  Viva Engage へ投稿        │
  │  接続認証は Logic Apps が管理                 │
  └─────────────────────────────────────────────┘
```

### Functions 側の実装概要（poster.py）

```python
import requests
import os

def post_to_logic_apps(title: str, body: str, url: str) -> None:
    """Logic Apps HTTP トリガーへ POST して Viva Engage に投稿する。"""
    webhook_url = os.environ["LOGIC_APPS_WEBHOOK_URL"]
    payload = {"title": title, "body": body, "url": url}
    response = requests.post(webhook_url, json=payload, timeout=30)
    response.raise_for_status()
```

Functions 側に認証処理は一切不要。Viva Engage との認証は Logic Apps が吸収する。

### Logic Apps 側の設定

| 設定項目 | 内容 |
|----------|------|
| トリガー | HTTP（POST）。SAS トークンまたは IP 制限で保護 |
| Yammer コネクタ | 管理者アカウントで接続設定（公式コネクタ） |
| 投稿先コミュニティ | Webhook の JSON body から `community_id` を受け取るか固定設定 |
| エラー時の通知 | Logic Apps の失敗ブランチで Azure Monitor アラート送信 |

---

## 根拠

### 選択肢 A（Logic Apps Webhook）を採用する理由

1. **Viva Engage 認証を Microsoft に委任できる**：Logic Apps の公式 Yammer コネクタを使うことで、Viva Engage との OAuth 認証処理を Logic Apps 側に閉じ込められる。Functions（Python）側は単純な HTTP POST のみで済み、トークン管理が不要。
2. **Managed Identity との相性が良い**：Functions から Logic Apps へのリクエストは、Logic Apps の HTTP トリガー URL（SAS 保護）に POST するだけで良く、Viva Engage 側の認証変更の影響を受けない。
3. **API 仕様変更の影響を Logic Apps が吸収**：Viva Engage の API 仕様や認証方式が変わっても、Logic Apps コネクタ側での吸収が期待できる。Python コードへの影響がない。
4. **既存 Azure 環境の活用**：ADR-003（X to Viva Engage）で導入済みの Logic Apps パターンを踏襲でき、追加インフラが最小限で済む。

### 選択肢 B（Microsoft Graph API 直接呼び出し）を採用しない理由

- **Viva Engage へのメッセージ投稿エンドポイントが Graph API に存在しない**（2026年3月時点）。
- `POST /communities/{id}/messages` エンドポイントは Graph API のドキュメントに記載があるが、実際には Viva Engage への投稿には対応しておらず、実装が不可能。
- 将来 Graph API にエンドポイントが追加された場合の再評価候補とする。

### 選択肢 C（Yammer REST API 直接呼び出し）を採用しない理由

- **サービスプリンシパル認証（非対話型）に非対応**：Yammer REST API はユーザー委任フロー（OAuth 2.0 Authorization Code）のみをサポートしており、Azure Functions のようなサーバーサイドアプリからのサービスプリンシパル認証が利用できない。
- **レガシー認証が廃止済み**：Yammer REST API へのレガシー OAuth2 アプリ登録は2025年6月30日に廃止された。API 自体は Entra ID（MSAL）委任フローで継続稼働中だが、新機能追加はなく、Microsoft は Graph API への移行を公式に推奨している。長期運用のリスクが高い。

---

## 影響・トレードオフ

### ポジティブな影響

- Functions（Python）側のコードがシンプルになる。認証・トークン管理のコードが不要で、HTTP POST 1 行で完結。
- Viva Engage の API 仕様変更・認証方式の変更に対して Logic Apps 側で対応でき、Python コードの修正が不要。
- ADR-003 で確立した Logic Apps + Yammer コネクタのパターンを再利用できる。

### ネガティブな影響・制約

| 課題 | 対応策 |
|------|--------|
| コンポーネントが 2 つになる（Functions + Logic Apps） | Logic Apps は既存リソース（ADR-003）と共用または同一テナントに新規作成。Consumption プランで月額 $1 未満。 |
| Logic Apps HTTP トリガー URL の秘密管理 | URL（SAS トークン含む）を Azure Key Vault に格納し、Functions の環境変数として参照する。 |
| Logic Apps 側の障害が投稿失敗につながる | Functions 側でリトライ処理（指数バックオフ）を実装。Logic Apps の失敗ログを Azure Monitor で監視。 |
| Yammer コネクタの接続に管理者アカウントが必要 / Entra ID 認証必須 | 接続用の専用サービスアカウントを用意し、個人アカウントへの依存を排除する。Legacy OAuth2 は2025年11月に廃止済みのため、必ず Entra ID 認証で接続設定すること。 |

---

## 実装チェックリスト

### Logic Apps（Webhook 受信側）
- [ ] Logic Apps リソースの作成（Consumption プラン）または ADR-003 リソースへの追加
- [ ] HTTP トリガーの作成（POST、JSON ボディ受信）
- [ ] Yammer コネクタの接続設定（Entra ID 認証で実施。Legacy OAuth2 は2025年11月廃止済みのため不可）
- [ ] 投稿先コミュニティ ID の設定
- [ ] SAS トークンによる HTTP トリガー URL の保護設定確認
- [ ] エラーハンドリング：失敗ブランチで Azure Monitor アラート送信

### Azure Functions（投稿クライアント側）
- [ ] `LOGIC_APPS_WEBHOOK_URL` を Azure Key Vault に格納
- [ ] Functions のアプリ設定に Key Vault 参照を追加
- [ ] `poster.py` の実装（HTTP POST・タイムアウト・エラーハンドリング）
- [ ] リトライ処理の実装（最大 3 回、指数バックオフ）
- [ ] ローカル開発用に `.env` の `LOGIC_APPS_WEBHOOK_URL` を設定（`.gitignore` に追加済みか確認）

### テスト・監視
- [ ] Logic Apps へのサンプル POST で Viva Engage への投稿を確認
- [ ] 重複投稿防止ロジックの動作確認（Azure Table Storage または Blob で処理済み URL を管理）
- [ ] Azure Monitor でアラートを設定（Functions 失敗・Logic Apps 失敗）
- [ ] Logic Apps の ARM/Bicep エクスポートと Git リポジトリへの格納

---

## 参考資料

- [Microsoft Learn: Logic Apps の HTTP トリガー](https://learn.microsoft.com/ja-jp/azure/logic-apps/connectors/built-in/reference/http/)
- [Microsoft Learn: Yammer コネクタ（Logic Apps）](https://learn.microsoft.com/ja-jp/connectors/yammer/)
- [Microsoft Graph API: Viva Engage コミュニティ メッセージ](https://learn.microsoft.com/ja-jp/graph/api/community-post-messages)
- [Yammer REST API: リタイアメントのお知らせ](https://techcommunity.microsoft.com/t5/yammer-developer/yammer-rest-api-update/ba-p/3263008)
- [Azure Functions: Key Vault 参照](https://learn.microsoft.com/ja-jp/azure/app-service/app-service-key-vault-references)
