---
task: tuning-variant-compare
project: Voluptas
kind: 設計
created: 2026-12-12
memory_links: []
---
# 調整版つきの記録と前後比較

## 指示（原文）

- neco 2026-12-10: 「いまの Ludus（と Voluptas）を使ってメカニクスチューン（面白さの強化）を行えるようにしたい」
- neco 2026-12-12: 「Castra に置く形で進める」（スキルの配置。Voluptas は計測側として使う）

## 設計

[調整版つきの記録と前後比較](../../player-profile-server/spec/feature/tuning-compare.md)（SPEC-TUNING-COMPARE）。

## 作業

| 順 | 内容 | 状態 |
|---|---|---|
| 1 | 設計書（本タスクと同じ変更） | この変更 |
| 2 | 調整版ラベル（キャプチャセッション、感情曲線、感想、入力欄） | 設計の確認後 |
| 3 | 前後比較（集計、保存、API、画面） | 2 の後 |
| 4 | 一対比較（合図、伏せた表示、記録、集計） | 2 の後 |
| 5 | Ludus の確かめ方との対応 | Ludus 側の ID が決まった後 |

## 受入条件

設計書の SPEC-TUNING-COMPARE-001 〜 010。

## 関連

- Ludus: つまみの辞書とスキルの正本（Ludus `spec/tasks/2026-12-12-mechanics-tune.md`）。
- Ingenium: AI プレイテスト感想への調整版ラベルは別タスク（未起票）。
