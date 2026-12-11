# 調整版つきの記録と前後比較

> Spec ID: `SPEC-TUNING-COMPARE`
>
> 状態: draft（2026-12-12）。実装前。
> 指示（neco 2026-12-10）: 「いまの Ludus（と Voluptas）を使ってメカニクスチューン（面白さの強化）を行えるようにしたい」
> 関連: `game-insight.md`（プレイヤー横断の集計）、`game-experience-scales.md`（順序化）、
> `emotion-capture-companion.md`（ゲーム合図）、Ludus `spec/feature/mechanics-tune.md`（チューンの手順とつまみの辞書）。

## 目的

ゲームのつまみを変えたとき、変える前と後で体験がどう動いたかを、同じ人の中の比較で出せるようにする。

今の記録は同じゲームかどうかを `gameTitle` の完全一致だけで決めており、どのビルド・どの調整版で
遊んだ記録かを持たない。そのため前後の記録が 1 つの集計に混ざる。

足すものは 3 つ。

1. **調整版ラベル** — 記録に、ビルドと調整版の ID を付ける。
2. **前後比較** — 2 つの調整版を、両方を遊んだ人の中で比べる。
3. **一対比較** — 手触りの確認用。値を伏せた 2 つを続けて遊び、どちらが良いかを答える。

## 範囲

- ローカルモード（データリポジトリ）だけを対象にする。`game-insight.md` と同じ扱い。
- オンラインと GLAB の経路の挙動は変えない。
- 比較の集計に LLM を使わない。改善提案は既存の `game-insight` の役割のままにする。
- 調整版ラベル、前後比較、一対比較はペルソナの根拠にしない。Cernere の項目、エクスポート、
  Discutere への連携に載せない。

## 1. 調整版ラベル

```json
{ "tuning": { "build": "a1b2c3d", "variant": "t012-b" } }
```

| 項目 | 内容 |
|---|---|
| `build` | ゲームのビルドの識別子。必須（`tuning` を付ける場合）。`^[A-Za-z0-9._-]{1,64}$` |
| `variant` | 調整版の ID。任意。同じ形式。つまみの値そのものは持たない |

つまみの名前と値は、ゲームのリポジトリの台帳が持つ。Voluptas は ID だけを持つ。

付ける場所と入り方:

| 記録 | 入り方 |
|---|---|
| キャプチャセッション | ゲーム合図 `start` の `tuning`。手動開始では入力欄 |
| 感情曲線 | 元のキャプチャセッションから引き継ぐ。事後記入では入力欄 |
| 感想（`voices`） | 入力欄。同じゲームの直近のキャプチャセッションの値を初期値にし、消せる |

- 形式に合わない値は入力エラーにする。黙って捨てない。
- `tuning` の無い記録は「不明」として扱い、推測で埋めない。前後比較には入れない。
- 既存の集計（ホットスポット、ナラティブアーク）は `tuning` を見ない。挙動を変えない。

## 2. 前後比較（`src/services/tuningCompare/`）

`POST /api/local/tuning-comparisons/analyze` body `{ gameTitle, base: { build, variant? }, head: { build, variant? } }`

### 入力

`game-insight` の `CohortReader` で全員の感情曲線と感想を読み、`tuning` が `base` か `head` に
一致する記録だけを使う。`variant` を省いた側は、その `build` で `variant` の無い記録に一致する。

### 対にする

- **両方を遊んだ人だけを比べる。** 片方だけの人は `unpaired` に人数を出し、比較の数字に混ぜない。
- プレイヤー 1 人 = 1 票。同じ側に複数の記録があれば、先にその人の中で平均する。
- 順序化の基準は、その人の `base` と `head` の記録を合わせたものにする（`ordinal/withinPlayer.js`）。

### 出すもの

| 対象 | 内容 |
|---|---|
| 体験尺度（GEQ / PENS の下位尺度） | 上がった人・下がった人・変わらない人の数、差の中央値 |
| 感情曲線（ビンごと） | `valenceZ` / `arousalZ` の差、上がった人・下がった人の数 |
| ホットスポット | 現れた・消えた・位置が動いた |
| 終了位置 | 人ごとの終了位置の差、最後まで遊んだ人の数の変化 |
| 遊んだ順 | `base` を先に遊んだ人と `head` を先に遊んだ人の数 |

- 対になった人が 6 人未満なら `sufficiency: "insufficient"` を立て、人数だけを出す。検定値は出さない。
- 6 人以上なら、符号検定の両側確率を併記する。
- 全員が同じ順で遊んでいたら `orderConfounded: true` を立てる（慣れの影響と区別できない）。
- 尺度に回答が無い、感情曲線が無い、などの欠けは項目ごとに `coverage` で見えるようにする。

### 永続化

`tuning-comparisons/<本人 name>/tc-<sha256(title + base + head) 先頭 24hex>.json`。
provenance `{ extractor: "tuning-compare/v1", analyzedAt }`、`sourceRecordIds`、`sourceRevision`
（読んだ入力だけの SHA-256）。入力が変われば stale と分かる。`game-insight` と同じ流儀。

### API（local app、127.0.0.1）

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/api/local/tuning-comparisons/labels?gameTitle=` | そのゲームの記録にある調整版ラベルと、それぞれの人数・記録数 |
| POST | `/api/local/tuning-comparisons/analyze` | 集計して保存（201） |
| GET | `/api/local/tuning-comparisons` | 一覧 |
| GET | `/api/local/tuning-comparisons/:id` | 1 件 |

対になった人が 1 人もいなければ `TUNING_COMPARE_NO_PAIRS`（409）。

### UI

ナビ「自分を知る > ゲーム洞察」に「調整の前後」を足す。ラベルを 2 つ選び、上がった・下がった人数を
棒で、感情曲線の差を既存の `HotspotChart` と同じ進行軸で見せる。人数不足と順序の偏りは
結果より上に出す。

## 3. 一対比較（`src/services/pairedComparison/`）

手触りは人の手でしか確かめられない。値を伏せた 2 つを続けて遊び、項目ごとにどちらが良いかを答える。

### 流れ

1. ゲームが合図 `start` に `tuning` と `comparison: { id, slot: 1 | 2 }` を載せる。
2. Voluptas は `slot` だけを画面に出す（「1 回目」「2 回目」）。`tuning` は保存するが見せない。
3. `slot: 2` の停止後に回答欄を出す。保存すると対応（どちらがどの調整版か）が見える。

どちらを先に出すかはゲーム側が決める。同じ人が繰り返すときは、順番を入れ替える。

### 記録

```json
{
  "gameTitle": "...",
  "comparisonId": "c-0007",
  "slots": [{ "slot": 1, "tuning": { "build": "...", "variant": "..." }, "captureSessionId": "..." },
            { "slot": 2, "tuning": { "build": "...", "variant": "..." }, "captureSessionId": "..." }],
  "items": [{ "observationId": "observe:paired:responsiveness", "choice": 1, "confidence": 2 }],
  "note": "..."
}
```

| 項目 | 内容 |
|---|---|
| `items[].observationId` | 何について答えたか。Ludus の確かめ方の ID を不透明な文字列として持つ |
| `items[].choice` | `1` / `2` / `"same"`（差が分からない） |
| `items[].confidence` | 1〜3 |
| `note` | 300 文字以内 |

保存先は `paired-comparisons/<Name>/<id>.json`。2 つの `slot` の `tuning` が同じなら入力エラーにする。

### 集計

項目ごとに、プレイヤー 1 人 = 1 票（その人の回答の多数。同数は `same`）で、各調整版を選んだ人数と
`same` の人数を出す。前後比較の結果に「一対比較」の節として並べ、尺度や感情曲線の数字と混ぜない。

### API（local app、127.0.0.1）

| メソッド | パス | 内容 |
|---|---|---|
| POST | `/api/local/paired-comparisons` | 回答を保存 |
| GET | `/api/local/paired-comparisons?gameTitle=` | 一覧。回答前の比較は対応を返さない |

## 4. Ludus の確かめ方との対応

Ludus は体験目標ごとの確かめ方を、サービスに依らない ID で持つ（例: GEQ の有能感、一対比較）。
Voluptas は `src/services/tuningCompare/observationMap.js` に、その ID と自分の計器の対応を 1 箇所で持つ。

- 対応づけた Ludus の revision を同じファイルに書く。
- `GET /api/local/tuning-comparisons/observations` で、Voluptas が確かめられる ID の一覧を返す。
- Ludus の本文を複製しない。Ludus へ書き戻さない。

Ludus 側の ID が決まるまで、この節の実装は始めない。

## 受入条件

- SPEC-TUNING-COMPARE-001: キャプチャセッション、感情曲線、感想に `tuning` を付けられる。形式に合わない値は入力エラーになる。
- SPEC-TUNING-COMPARE-002: `tuning` の無い記録を前後比較に入れない。既存の集計の結果は変わらない。
- SPEC-TUNING-COMPARE-003: 前後比較は両方を遊んだ人だけで集計し、片方だけの人を `unpaired` に分ける。
- SPEC-TUNING-COMPARE-004: 対が 6 人未満のとき検定値を出さず、人数不足と表示する。
- SPEC-TUNING-COMPARE-005: 全員が同じ順で遊んでいたら、順序の偏りを結果より上に表示する。
- SPEC-TUNING-COMPARE-006: 一対比較の回答前に、画面と API から調整版の対応が分からない。
- SPEC-TUNING-COMPARE-007: 一対比較の集計と、尺度・感情曲線の集計を別の節に出す。
- SPEC-TUNING-COMPARE-008: つまみの名前と値を Voluptas に保存しない。
- SPEC-TUNING-COMPARE-009: 比較の記録をペルソナの根拠、Cernere の項目、エクスポート、Discutere への連携に載せない。
- SPEC-TUNING-COMPARE-010: 集計は純関数で、同じ入力から同じ結果になる。LLM を呼ばない。

## 検証

- 純関数（対にする、符号の集計、順序の偏り、一対比較の多数決）は架空データの単体テスト。
- ルートのテストは `gameInsightRoutes` と同じ形。
- 実機の確認（ゲーム合図からの `tuning` の受信、伏せた表示）は人の指示があるときに行う。

## 未決事項

- AI プレイテスト感想（`ai-playtest-review/1`）への調整版ラベル。入力は allowlist で、送り手の
  Ingenium との契約変更が要る。別タスクにする。
- オンラインと GLAB の経路で調整版ラベルを持つかどうか。Cernere 側の項目追加が要る。
- 人数不足のしきい値（6 人）。記録がたまった時点で見直す。
- 章・ステージ単位の進行軸。`game-insight.md` の残作業と同じ前提（ゲームマーカー）に依る。
