# ADR-002: キャッシュ戦略の選定

| 項目 | 内容 |
|------|------|
| **ステータス** | Accepted |
| **決定日** | 2026-03-04 |
| **決定者** | チーム |
| **レビュー予定日** | 2026-09-04 |

---

## コンテキスト

Python FastAPI + Redis 構成の Web サービスにおいて、データベースへの読み取り負荷を軽減するためのキャッシュ戦略を選定する必要がある。

### 背景と課題

- API のレスポンスタイムがデータ量の増加に伴い劣化している
- 読み取りが多いエンドポイント（マスタデータ・集計データ等）への DB 負荷が高い
- Redis はすでにインフラに導入済みで、FastAPI のバックエンドから接続可能な状態にある
- RTO / RPO の要件はなし（キャッシュ障害時はバックエンド DB へフォールバック）

### 制約条件

- **シンプルな実装を優先**：チームの習熟度やメンテナンス性を考慮し、過度に複雑なパターンは避ける
- 既存の FastAPI エンドポイントへの変更を最小限に留める
- 外部ライブラリへの追加依存を増やさない

### 検討した選択肢

| ID | 選択肢 |
|----|--------|
| A | Cache-Aside（遅延ロード） |
| B | Read-Through（キャッシュ透過読み取り） |
| C | Write-Through（書き込みスルー） |
| D | Write-Behind（書き込み遅延） |

詳細な比較は [ADR-002-decision-matrix.md](./ADR-002-decision-matrix.md) を参照。

---

## 決定

**選択肢 A：Cache-Aside（遅延ロード）** を採用する。

### 実装パターン

```python
# FastAPI + redis-py (async) による Cache-Aside の実装例

import redis.asyncio as aioredis
import json
from fastapi import Depends

CACHE_TTL = 300  # 5分

async def get_item(item_id: int, redis: aioredis.Redis = Depends(get_redis)):
    cache_key = f"item:{item_id}"

    # 1. キャッシュを確認
    cached = await redis.get(cache_key)
    if cached:
        return json.loads(cached)  # キャッシュヒット

    # 2. キャッシュミス → DB から取得
    item = await db.get_item(item_id)

    # 3. キャッシュに書き込み（TTL 付き）
    await redis.setex(cache_key, CACHE_TTL, json.dumps(item))

    return item
```

### データフロー

```
クライアント
    │
    ▼
FastAPI エンドポイント
    │
    ├─── [キャッシュヒット] ──→ Redis から返却（高速）
    │
    └─── [キャッシュミス]
             │
             ▼
           DB（PostgreSQL 等）
             │
             ▼
         Redis に書き込み（TTL 付き）
             │
             ▼
         レスポンスを返却
```

### キャッシュ無効化（更新・削除時）

データの更新・削除時は対応するキャッシュキーを明示的に削除する。

```python
async def update_item(item_id: int, data: ItemUpdate, redis: aioredis.Redis = Depends(get_redis)):
    # DB を更新
    updated = await db.update_item(item_id, data)

    # キャッシュを削除（次回アクセス時に再生成される）
    await redis.delete(f"item:{item_id}")

    return updated
```

### TTL 設計指針

| データ種別 | 推奨 TTL | 理由 |
|------------|:--------:|------|
| マスタデータ（変更頻度低） | 600〜3600 秒 | 変更が少ないため長めに保持 |
| ユーザーセッション関連 | 300 秒 | セキュリティ・一貫性を重視 |
| 集計・ランキング等 | 60〜300 秒 | 多少の古さを許容 |
| リアルタイム性が必要なデータ | キャッシュしない | キャッシュの恩恵より整合性を優先 |

---

## 根拠

### 選択肢 A（Cache-Aside）を採用する理由

1. **最もシンプルな実装**：アプリケーションコードに直接読み書きロジックを書くだけで完結する。専用ライブラリや中間レイヤーが不要。
2. **FastAPI / redis-py との親和性が高い**：`redis.asyncio` を使った非同期処理がそのまま活用でき、FastAPI の async/await モデルと自然に統合できる。
3. **障害耐性**：Redis がダウンしてもキャッシュミスとして処理し、DB へフォールバックできる。キャッシュ層の障害がサービス停止に直結しない。
4. **読み取り最適化**：読み取りが多く書き込みが少ないワークロードに最も適している。
5. **部分的な適用が容易**：既存エンドポイントへの変更を最小限に抑えつつ、効果が高いエンドポイントから段階的に導入できる。

### 選択肢 B（Read-Through）を採用しない理由

- キャッシュレイヤーが DB との対話を仲介するため、専用ライブラリ（`dogpile.cache` 等）や追加の抽象化レイヤーが必要になり実装が複雑化する。
- FastAPI のリポジトリ層とキャッシュ層の境界が不明確になり、テストが困難。
- 「シンプルな実装を優先」という制約に反する。

### 選択肢 C（Write-Through）を採用しない理由

- 書き込みのたびにキャッシュと DB の両方を更新するため、書き込みレイテンシが増加する。
- 読み取られないデータもキャッシュに蓄積され、Redis のメモリを無駄に消費する。
- 読み取り負荷の軽減という当初の目的に対してオーバースペック。

### 選択肢 D（Write-Behind）を採用しない理由

- Redis への書き込みを DB に非同期反映するため、バックグラウンドワーカーや Queue（Celery 等）の追加実装が必要。
- Redis 障害時にデータが消失するリスクがある。
- システムが大幅に複雑化し、デバッグ・監視コストが高い。

---

## 影響・トレードオフ

### ポジティブな影響

- DB への読み取りクエリを大幅に削減でき、API のレスポンスタイムが改善する。
- 実装量が少なく、既存エンドポイントの変更箇所を最小化できる。
- Redis 障害時でも DB フォールバックにより可用性を維持できる。

### ネガティブな影響・制約

| 課題 | 対応策 |
|------|--------|
| キャッシュと DB の一時的な不整合（Stale Read） | TTL を適切に設定する。更新・削除時は即時キャッシュ削除（Cache Invalidation）を徹底する。 |
| Cache Stampede（同時大量ミス時の DB 過負荷） | `setnx`（Set if Not eXists）+ ロックやProbabilistic Early Expiration で対策。または TTL にジッターを加える（`TTL + random(0, 30)`）。 |
| キャッシュキーの管理 | 命名規則を統一する（例: `{entity}:{id}:{version}`）。ドキュメント化する。 |
| デバッグ時の複雑さ | ローカル開発環境では Redis をバイパスするフラグ（環境変数）を用意する。 |

---

## 実装チェックリスト

- [ ] `redis.asyncio`（redis-py v4.2+）を依存関係に追加
- [ ] Redis 接続クライアントの FastAPI `Depends` 化（接続プールを共有）
- [ ] キャッシュキー命名規則の定義とドキュメント化
- [ ] TTL ポリシーの決定（データ種別ごと）
- [ ] キャッシュ無効化ロジックの実装（更新・削除エンドポイントに追加）
- [ ] Redis 障害時のフォールバック処理の実装（`try/except` でキャッシュミス扱い）
- [ ] Cache Stampede 対策の検討・実装（必要に応じて）
- [ ] ローカル開発用の Redis バイパスフラグ（`CACHE_DISABLED=true` 等）
- [ ] キャッシュヒット率の監視設定（`redis-cli info stats` の `keyspace_hits` / `keyspace_misses`）
- [ ] 負荷テストによるキャッシュ効果の測定

---

## 参考資料

- [Redis Documentation: Cache-Aside Pattern](https://redis.io/docs/latest/develop/use/patterns/)
- [redis-py: Async Usage](https://redis-py.readthedocs.io/en/stable/examples/asyncio_examples.html)
- [FastAPI: Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/)
- [AWS: Caching Best Practices](https://aws.amazon.com/caching/best-practices/)
- [Martin Fowler: Cache-Aside Pattern](https://martinfowler.com/bliki/TwoHardThings.html)
