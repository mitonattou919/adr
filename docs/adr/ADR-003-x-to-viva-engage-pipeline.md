# ADR-003: X 投稿を生成 AI で処理して Viva Engage に連携するアーキテクチャ

| 項目 | 内容 |
|------|------|
| **ステータス** | Accepted（2026-03-05 決定変更） |
| **決定日** | 2026-03-04 |
| **最終更新日** | 2026-03-05 |
| **決定者** | チーム |
| **レビュー予定日** | 2026-09-05 |

---

## コンテキスト

特定の X（旧 Twitter）アカウントの投稿を定期的に取得し、生成 AI API による要約・整形処理を経て、社内コミュニティプラットフォーム Viva Engage（旧 Yammer）に自動投稿するアプリケーションを構築する。

### 処理フローの概要

```
X（特定アカウント）
        │  X API v2（Bearer Token）
        ▼
  [取得・重複排除]
        │  最後に処理したツイート ID を管理
        ▼
  [生成 AI 処理]  ← OpenAI / Azure OpenAI / Claude API 等
        │  要約・日本語化・タグ付け等
        ▼
  Viva Engage
        │  Microsoft Graph API
        ▼
  コミュニティへ投稿
```

### 技術的な前提条件

| 外部 API | 認証方式 | 主な制約 |
|----------|----------|----------|
| X API v2 | Bearer Token（OAuth 2.0） | Free tier: 読み取り 1 req/15min, Basic: 10,000 posts/月 |
| 生成 AI API | API Key | モデル・プランによりレート制限あり |
| Microsoft Graph API（Viva Engage） | OAuth 2.0（Azure AD アプリ登録） | Viva Engage コミュニティへの投稿権限が必要 |

### 制約条件

- リアルタイム性は不要（数十分〜1 時間の遅延は許容）
- 同一ポストの二重投稿を防ぐ仕組みが必要
- 生成 AI API コストを最小限にする（1 回の要約で 1 API コール）

### 検討した選択肢

| ID | 選択肢 |
|----|--------|
| A | バッチポーリング（スケジューラー + Python スクリプト） |
| B | サーバーレス + イベント駆動（Azure Functions + Service Bus） |
| C | コンテナ Worker + メッセージキュー（Docker + Redis Queue） |
| D | ローコード iPaaS（Power Automate） |
| E | Azure Logic Apps |

詳細な比較は [ADR-003-decision-matrix.md](./ADR-003-decision-matrix.md) を参照。

---

## 決定

~~**選択肢 A：バッチポーリング**~~ → **選択肢 E：Azure Logic Apps** を採用する。

> **2026-03-05 変更**：Azure サブスクリプションを既に運用中であることが確認され、decision-matrix を再評価した結果、E（4.50点）が A（4.10点）を上回り採用を変更した。詳細は [ADR-003-decision-matrix.md](./ADR-003-decision-matrix.md) を参照。

### 採用アーキテクチャ概要

```
Azure Logic Apps（Consumption プラン）
  ┌──────────────────────────────────────────────────────┐
  │  [Recurrence トリガー]  30分ごと                      │
  │          │                                           │
  │          ▼                                           │
  │  [HTTP アクション]  X API v2                         │
  │  GET /2/users/:id/tweets?since_id={last_id}          │
  │          │                                           │
  │          ▼                                           │
  │  [For each]  取得したツイートをループ                  │
  │    │                                                 │
  │    ├─ [Azure OpenAI アクション]  ※公式コネクタ        │
  │    │   Chat Completion でツイートを要約・整形          │
  │    │                                                 │
  │    └─ [Yammer / Graph HTTP アクション]               │
  │        Viva Engage コミュニティへ投稿                 │
  │                                                     │
  │  [Variable アクション]  最後のツイート ID を保存       │
  │  → Azure Storage Table / Blob に永続化               │
  └──────────────────────────────────────────────────────┘
```

**コネクタの対応状況：**

| 処理 | 使用コネクタ | 備考 |
|------|------------|------|
| ツイート取得 | HTTP（組み込み） | Twitter コネクタは廃止済み。X API v2 を Bearer Token で直接呼び出し |
| AI 処理 | Azure OpenAI（公式） | GPT-4o mini 推奨。Azure OpenAI リソースが必要 |
| Viva Engage 投稿 | Yammer（公式）または Office 365 Groups | 管理者権限での接続設定が必要 |
| 状態管理（last tweet ID） | Azure Blob Storage（公式）| 既存 Storage Account を流用可能 |

### ディレクトリ構成（推奨）

```
x-to-viva-engage/
├── main.py                  # エントリーポイント
├── fetcher.py               # X API クライアント
├── processor.py             # 生成 AI 処理
├── poster.py                # Viva Engage 投稿
├── state.py                 # 処理済みツイート ID の管理
├── state.json               # 永続化ファイル（.gitignore に追加）
├── config.py                # 設定読み込み（環境変数）
├── .env                     # API キー等（Git 管理外）
├── requirements.txt
└── .github/
    └── workflows/
        └── run.yml          # GitHub Actions スケジュール定義
```

### 主要コンポーネントの実装方針

#### 1. ツイート取得（fetcher.py）

```python
import tweepy

def fetch_new_tweets(client: tweepy.Client, user_id: str, since_id: str | None) -> list[dict]:
    """since_id より新しいツイートを取得する。"""
    response = client.get_users_tweets(
        id=user_id,
        since_id=since_id,          # 前回処理済みのID以降のみ取得（重複排除）
        max_results=10,
        tweet_fields=["created_at", "text", "public_metrics"],
        exclude=["retweets", "replies"],  # RT・リプライを除外
    )
    return response.data or []
```

#### 2. 生成 AI 処理（processor.py）

```python
from openai import OpenAI  # または anthropic.Anthropic 等

SYSTEM_PROMPT = """
あなたは社内広報担当です。X の投稿を Viva Engage 向けに以下の形式で整形してください。

【フォーマット】
📢 [1〜2 文の日本語要約]

🔗 元ポスト: {url}

#タグ1 #タグ2
"""

def process_tweet(tweet: dict) -> str:
    """ツイートを生成 AI で要約・整形する。"""
    client = OpenAI()
    response = client.chat.completions.create(
        model="gpt-4o-mini",  # コスト最小化のため mini モデルを推奨
        messages=[
            {"role": "system", "content": SYSTEM_PROMPT},
            {"role": "user", "content": tweet["text"]},
        ],
        max_tokens=300,
    )
    return response.choices[0].message.content
```

#### 3. Viva Engage 投稿（poster.py）

```python
import requests

def post_to_viva_engage(access_token: str, community_id: str, message: str) -> dict:
    """Microsoft Graph API 経由で Viva Engage コミュニティに投稿する。"""
    url = f"https://graph.microsoft.com/v1.0/communities/{community_id}/messages"
    headers = {
        "Authorization": f"Bearer {access_token}",
        "Content-Type": "application/json",
    }
    body = {"body": {"content": message}}
    response = requests.post(url, headers=headers, json=body)
    response.raise_for_status()
    return response.json()
```

#### 4. 状態管理（state.py）

```python
import json
from pathlib import Path

STATE_FILE = Path("state.json")

def load_last_tweet_id() -> str | None:
    if STATE_FILE.exists():
        return json.loads(STATE_FILE.read_text()).get("last_tweet_id")
    return None

def save_last_tweet_id(tweet_id: str) -> None:
    STATE_FILE.write_text(json.dumps({"last_tweet_id": tweet_id}))
```

#### 5. スケジューラー（GitHub Actions）

```yaml
# .github/workflows/run.yml
name: X to Viva Engage

on:
  schedule:
    - cron: "*/30 * * * *"  # 30 分ごと
  workflow_dispatch:          # 手動実行も可能

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: python main.py
        env:
          X_BEARER_TOKEN: ${{ secrets.X_BEARER_TOKEN }}
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          MS_CLIENT_ID: ${{ secrets.MS_CLIENT_ID }}
          MS_CLIENT_SECRET: ${{ secrets.MS_CLIENT_SECRET }}
          MS_TENANT_ID: ${{ secrets.MS_TENANT_ID }}
          VIVA_ENGAGE_COMMUNITY_ID: ${{ secrets.VIVA_ENGAGE_COMMUNITY_ID }}
          TARGET_X_USER_ID: ${{ secrets.TARGET_X_USER_ID }}
```

> **state.json の永続化について**：GitHub Actions では実行ごとにワークスペースがリセットされるため、`state.json` を Actions Cache または外部ストレージ（S3、Azure Blob、GitHub Release Assets 等）に保存する必要がある。最もシンプルな方法は `actions/cache` を使ってファイルをキャッシュすること。

---

## 根拠

### 選択肢 E（Azure Logic Apps）を採用する理由（2026-03-05 更新）

1. **Azure 既存環境をそのまま活用**：サブスクリプション・テナント・IAM・Key Vault・Storage Account が既にあるため、追加インフラのセットアップがほぼ不要。
2. **公式コネクタで接続が完結**：Viva Engage（Yammer コネクタ）・Azure OpenAI コネクタが公式提供されており、Graph API の実装コードが不要。
3. **GUI デザイナーで即日リリース可能**：Azure ポータルのデザイナーで視覚的にフローを組めるため、初期バージョンを最短 1 日で動かせる。
4. **ARM/Bicep で Git 管理・CI/CD に育てられる**：シンプルに始めて、後からコード管理・Azure DevOps パイプラインを追加する段階的な成熟が可能。
5. **コストがほぼゼロ**：Consumption プランで 30 分ごと実行・約 10 アクションなら月額 $0.5 未満。既存の Azure 請求にまとめて管理できる。

### 選択肢 A（バッチポーリング）を採用しない理由（変更）

- Azure 前提となったことで、E・B も「追加コストほぼゼロ・すぐ使える」となり、A の最大の強みが相対的に低下した。
- A は AI カスタマイズ性（5点）で E（3点）を上回るが、Azure OpenAI コネクタ＋HTTP アクションで実用レベルには対応可能。
- GitHub Actions の管理・シークレット設定・state.json の永続化設計が別途必要で、Azure 前提なら不要な作業が増える。

### 選択肢 B（Azure Functions + Service Bus）を採用しない理由

- E との差は 0.05 点（4.50 vs 4.45）と僅差。信頼性は B が上回る（5 vs 4）。
- ただし Service Bus キュー・DLQ・リトライポリシーの設計・実装が必要で、15〜30 分ポーリングの低頻度要件では恩恵が薄い。
- 対象アカウント数増加・投稿失敗が問題になった場合の移行先として最有力候補。

### 選択肢 C（Docker + Redis Queue）を採用しない理由

- コンテナのビルド・レジストリ・ホスティングと Redis 管理が必要。Azure 運用前提でも AKS・Container Apps 等の追加コストが発生し、現時点の規模に対してオーバースペック。

### 選択肢 D（Power Automate）を採用しない理由

- Logic Apps（E）と同エンジンだが、Git によるバージョン管理・CI/CD・コードレビューが困難。M365 ライセンス依存のコスト体系が Azure 請求と別軸になる。

---

## 影響・トレードオフ

### ポジティブな影響

- 手作業によるポスト確認・転載が不要になり、情報共有の鮮度と頻度が向上する。
- 生成 AI による要約・日本語化で、英語ポストでも社内メンバーが読みやすい形で届く。
- GitHub Actions のシークレット管理により、API キーをソースコードに含めず安全に運用できる。

### ネガティブな影響・制約

| 課題 | 対応策 |
|------|--------|
| X API の利用コスト | Free tier で月 10,000 ツイート読み取り可。対象アカウントの投稿頻度が高い場合は Basic プラン（月 $100）を検討。 |
| 生成 AI API コスト | `gpt-4o-mini` 使用時、1 ツイート ≒ $0.0001〜0.0003。100 ツイート/日でも月 $1 以下。 |
| state.json の消失リスク | GitHub Actions Cache の TTL（7 日間）に注意。TTL 切れで重複投稿の可能性。`actions/cache` に加えて外部ストレージへのバックアップを推奨。 |
| Microsoft Graph API のトークン管理 | アクセストークンの有効期限（1 時間）に注意。Client Credentials フロー（アプリ認証）でリフレッシュを自動化する。 |
| 不適切なポストの投稿 | 生成 AI のシステムプロンプトで投稿基準を明示。センシティブなツイートはスキップする条件分岐を実装する。 |

---

## 実装チェックリスト

### X API
- [ ] X Developer Portal でアプリ登録・Bearer Token 取得
- [ ] 対象アカウントの User ID を確認（`GET /2/users/by/username/:username`）
- [ ] Bearer Token を Azure Key Vault に格納

### Azure OpenAI
- [ ] Azure OpenAI リソースの作成（既存リソースがあれば流用）
- [ ] GPT-4o mini モデルのデプロイ
- [ ] Logic Apps からの接続用 API キーを Key Vault に格納
- [ ] システムプロンプトの設計・テスト

### Viva Engage（Yammer）接続
- [ ] Azure AD で Logic Apps 用マネージド ID または接続の作成
- [ ] Yammer コネクタの認証設定（管理者アカウントで接続）
- [ ] 投稿先コミュニティ ID の確認
- [ ] 管理者による API 権限の同意（Admin Consent）確認

### 状態管理（last tweet ID）
- [ ] 既存 Azure Storage Account の Blob コンテナを作成（または Table Storage）
- [ ] Logic Apps のマネージド ID に Storage Blob データ共同作成者ロールを付与
- [ ] 初回実行用の初期 tweet ID を Blob に書き込み

### Logic Apps フロー
- [ ] Logic Apps リソースを Azure ポータルで作成（Consumption プラン）
- [ ] Recurrence トリガーの設定（30 分間隔）
- [ ] HTTP アクション：X API v2 ツイート取得・`since_id` パラメータ設定
- [ ] For each：ツイートごとに Azure OpenAI → Viva Engage の順で処理
- [ ] Blob Storage への `last_tweet_id` 書き込みアクション
- [ ] エラーハンドリング：スコープ + 失敗ブランチで Azure Monitor アラート送信
- [ ] 重複投稿テスト（同じ `since_id` で 2 回実行して投稿されないことを確認）

### 運用・監視
- [ ] Azure Monitor でフロー失敗アラートを設定（メール or Teams 通知）
- [ ] Application Insights との統合（任意）
- [ ] Logic Apps の ARM/Bicep エクスポートと Git リポジトリへの格納

---

## 参考資料

- [X API v2: User Tweet Timeline](https://developer.x.com/en/docs/x-api/tweets/timelines/api-reference/get-users-id-tweets)
- [tweepy: Client (Twitter API v2)](https://docs.tweepy.org/en/stable/client.html)
- [Microsoft Graph API: Viva Engage コミュニティ概要](https://learn.microsoft.com/ja-jp/graph/api/resources/engagement-api-overview) ※メッセージ投稿エンドポイントは2026年3月時点で未実装（機能追加リクエスト中）
- [Azure AD: クライアント資格情報フロー](https://learn.microsoft.com/ja-jp/entra/identity-platform/v2-oauth2-client-creds-grant-flow)
- [GitHub Actions: actions/cache](https://github.com/actions/cache)
- [OpenAI API: Chat Completions](https://platform.openai.com/docs/api-reference/chat)
