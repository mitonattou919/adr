# ADR-001: SQL データベースのリージョン全体障害を想定した災害対策設計

| 項目 | 内容 |
|------|------|
| **ステータス** | Accepted |
| **決定日** | 2026-03-04 |
| **決定者** | インフラチーム |
| **レビュー予定日** | 2026-09-04 |

---

## コンテキスト

AWS 上で運用している PostgreSQL (RDS) を使った Web サービスにおいて、AWS リージョン全体の障害（停電・自然災害・大規模インシデント等）を想定した災害対策（DR: Disaster Recovery）が必要になった。

サービスの可用性要件は以下のとおり：

- **RTO（Recovery Time Objective）**：15分以内にサービスを復旧
- **RPO（Recovery Point Objective）**：障害発生の1分前時点のデータまで許容

また、コストを最小限に抑えることも重要な制約条件である。

現状のアーキテクチャはプライマリリージョン（ap-northeast-1 / 東京）に RDS Multi-AZ で構築済みであり、同一リージョン内の AZ 障害には対応できているが、リージョン全体の障害には対応できていない。

### 検討した選択肢

| ID | 選択肢 |
|----|--------|
| A | RDS クロスリージョンリードレプリカ + Route 53 ARC + 自動フェイルオーバースクリプト |
| B | Aurora Global Database |
| C | Aurora Serverless v2 Global Database |
| D | RDS スナップショットのクロスリージョンコピー（コールドスタンバイ） |

詳細な比較は [decision-matrix.md](./decision-matrix.md) を参照。

---

## 決定

**選択肢 A：RDS クロスリージョンリードレプリカ + Route 53 ARC + 自動フェイルオーバースクリプト** を採用する。

### 採用アーキテクチャ概要

```
[プライマリリージョン: ap-northeast-1（東京）]
  RDS PostgreSQL Multi-AZ (Writer)
        │
        │ 非同期レプリケーション（通常 < 1秒）
        ▼
[DR リージョン: ap-southeast-1（シンガポール）]
  RDS PostgreSQL リードレプリカ（Pilot Light）
        │
        │ フェイルオーバー時: promote → Writer に昇格
        ▼
  Route 53 ARC → DNS 切り替え（TTL 60秒）
  Application Load Balancer（最小構成で常時起動）
  EC2 Auto Scaling Group（最小 1 台待機）
```

### フェイルオーバー手順（自動化）

1. **障害検知**（~1分）：CloudWatch Alarms + Route 53 ヘルスチェックで東京リージョンの RDS エンドポイントを監視。閾値超過で EventBridge → Lambda を起動。
2. **リードレプリカの昇格**（~3分）：Lambda から `promote-read-replica` API を呼び出し、DR リージョンの RDS を書き込み可能な独立インスタンスに昇格。
3. **Route 53 DNS 切り替え**（~1分）：Route 53 ARC で DR リージョンの ALB エンドポイントへトラフィックを切り替え。TTL は 60 秒に設定。
4. **アプリケーション起動**（~5分）：Auto Scaling Group の desired capacity を引き上げ、EC2 が起動してリクエストを処理開始。
5. **動作確認・通知**（~5分）：Smoke テスト実行 + Slack/PagerDuty 通知。

**合計 RTO 目安：約 15 分**

### データ損失の許容範囲

- RDS の非同期クロスリージョンレプリケーションの遅延は通常 < 1 秒（AWS 実績値）。
- ネットワーク輻輳時でも Binlog ベースの WAL レプリケーションにより数秒以内に収まるケースがほとんど。
- CloudWatch メトリクス `ReplicaLag` を常時監視し、30 秒超でアラート。

**RPO 目安：通常 < 1 秒、最悪ケースでも < 1 分**

---

## 根拠

### 選択肢 A を採用する理由

1. **RTO/RPO 要件を満たす**：RPO < 1 秒（通常）、RTO 約 15 分で要件内に収まる。
2. **コスト最小**：Aurora に比べ RDS の方がライセンスコストが低い。DR リージョンのリードレプリカはプライマリより小さいインスタンスクラスでも運用可能（Pilot Light 構成）。
3. **既存 RDS との親和性**：現在の RDS Multi-AZ 構成からの移行コストが最小。Aurora への移行は DB エンジンの変更を伴い、アプリケーション側の検証コストが増大する。
4. **運用の透明性**：フェイルオーバープロセスがスクリプトとして可視化されており、手動介入・デバッグが可能。Aurora の自動フェイルオーバーは内部ブラックボックス部分が多い。

### 選択肢 B・C を採用しない理由

- Aurora Global Database（B/C）は RTO < 1 分・RPO < 1 秒と要件を上回るが、コストが RDS より約 20〜40% 高い。
- Serverless v2（C）はオートスケールのコールドスタート遅延があり、DR 時の性能が不確定。
- 要件（RTO 15 分、RPO 1 分）に対してオーバースペックであり、コスト制約に反する。

### 選択肢 D を採用しない理由

- スナップショットコピーの最短間隔は 5 分（自動バックアップ）〜 1 時間が一般的で、**RPO 1 分を満たせない**。
- リストア時間が数十分〜数時間かかり、**RTO 15 分も満たせない**。

---

## 影響・トレードオフ

### ポジティブな影響

- リージョン全体障害への対応が可能になり、サービスの可用性が大幅に向上する。
- 既存の RDS インフラを流用するため、移行コスト・学習コストが低い。
- フェイルオーバー自動化により、深夜・休日の障害でも人手不要で復旧できる。

### ネガティブな影響・制約

| 課題 | 対応策 |
|------|--------|
| DR リージョンの常時稼働コスト | リードレプリカを 1 ランク小さいインスタンスで運用（読み取り負荷なし）。リザーブドインスタンス（1年）で約 40% 削減。 |
| フェイルオーバー後の書き戻し（フェイルバック） | 東京リージョン復旧後、手動またはスクリプトで逆方向にレプリカ再構築 → 切り戻し。手順書を整備する。 |
| リードレプリカ昇格後は再レプリケーション不可 | 昇格した DR インスタンスは独立インスタンスになるため、元のプライマリとの再接続は不可。フェイルバック時は新規リードレプリカを作成。 |
| アプリケーションの接続先切り替え | Route 53 ARC + TTL 60 秒で対応。アプリ側は DB エンドポイントをハードコードせず Route 53 CNAME 経由にすること（既存設計要件）。 |

---

## 実装チェックリスト

- [ ] DR リージョン（ap-southeast-1）に RDS リードレプリカを作成
- [ ] リードレプリカのインスタンスクラス選定（プライマリの 1 ランク下を推奨）
- [ ] `ReplicaLag` の CloudWatch アラーム設定（閾値: 30秒）
- [ ] Route 53 ヘルスチェックの設定（エンドポイント監視、判定閾値: 3回連続失敗）
- [ ] Route 53 ARC の Readiness Check 設定
- [ ] フェイルオーバー Lambda の実装・テスト
- [ ] DR リージョンの ALB・Auto Scaling Group の最小構成デプロイ
- [ ] 月次 DR 訓練の実施（リードレプリカ昇格 → Smoke テスト → フェイルバック）
- [ ] 手順書（Runbook）の整備
- [ ] リザーブドインスタンス購入の検討

---

## 参考資料

- [AWS: Disaster Recovery of Workloads on AWS](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html)
- [AWS: RDS Cross-Region Read Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.XRgn.html)
- [AWS: Route 53 Application Recovery Controller](https://docs.aws.amazon.com/r53recovery/latest/dg/what-is-route53-recovery.html)
- [AWS: RDS Promote Read Replica API](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_PromoteReadReplica.html)
- [AWS Well-Architected Framework: Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
