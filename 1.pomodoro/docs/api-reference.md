# API リファレンス

> **注記**: このドキュメントは現在の実装（フェーズ1スケルトン）を反映しています。
> 現時点ではエンドポイントは未実装です。Blueprint の登録のみ完了しています。

---

## 概要

- **ベースURL**: `/api`
- **形式**: JSON
- **Blueprint名**: `api`

---

## 現在の実装状態

`routes/api.py` では Blueprint の定義のみ行われており、エンドポイントはまだ実装されていない。

```python
from flask import Blueprint

bp = Blueprint("api", __name__, url_prefix="/api")
```

`/api` 配下の未定義ルートへのリクエストはすべて HTTP `404` を返す。

---

## 実装予定エンドポイント（設計案）

以下は `architecture.md` および `features.md` に基づく設計案であり、現時点では未実装。

### GET `/api/stats`

今日の進捗（完了セッション数・累計集中時間）を取得する。

**レスポンス例（予定）**

```json
{
  "completed_count": 3,
  "total_focus_sec": 4500
}
```

| フィールド | 型 | 説明 |
|---|---|---|
| `completed_count` | `int` | 当日の完了ポモドーロ数 |
| `total_focus_sec` | `int` | 当日の累計集中時間（秒） |

---

### POST `/api/session/complete`

ポモドーロセッションの完了を記録する。

**リクエストボディ例（予定）**

```json
{
  "duration_sec": 1500
}
```

| フィールド | 型 | 説明 |
|---|---|---|
| `duration_sec` | `int` | 完了したセッションの集中時間（秒） |

**レスポンス例（予定）**

```json
{
  "completed_count": 4,
  "total_focus_sec": 6000
}
```

---

### POST `/api/session/reset`

セッションをリセットする。

**レスポンス例（予定）**

```json
{
  "status": "ok"
}
```

---

## HTTPステータスコード

| コード | 説明 |
|---|---|
| `200 OK` | リクエスト成功 |
| `404 Not Found` | 未定義のエンドポイント |
| `405 Method Not Allowed` | 許可されていないHTTPメソッド |
