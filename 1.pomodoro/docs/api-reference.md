# REST API リファレンス

## 概要

すべてのAPIエンドポイントは `/api` プレフィックスを持つ Flask Blueprint として実装される。

> **実装状況（2026-02-20 時点）**: `routes/api.py` には Blueprint の登録のみが行われており、エンドポイントは未実装。以下は設計仕様。

---

## Blueprint 設定

```python
from flask import Blueprint

bp = Blueprint("api", __name__, url_prefix="/api")
```

| 項目 | 値 |
|---|---|
| Blueprint名 | `api` |
| URLプレフィックス | `/api` |

---

## エンドポイント一覧（設計）

| メソッド | エンドポイント | 説明 | 実装状況 |
|---|---|---|---|
| `GET` | `/api/stats` | 今日の進捗（完了数・集中時間）を取得 | 未実装 |
| `POST` | `/api/session/complete` | セッション完了を記録 | 未実装 |
| `POST` | `/api/session/reset` | セッションをリセット | 未実装 |

---

## GET /api/stats

今日の日付のポモドーロ進捗データを返す（設計）。

### レスポンス

**成功時 (`200 OK`)**:

```json
{
  "completed_count": 3,
  "total_focus_sec": 4500
}
```

| フィールド | 型 | 説明 |
|---|---|---|
| `completed_count` | `integer` | 今日の完了セッション数 |
| `total_focus_sec` | `integer` | 今日の累計集中時間（秒） |

---

## POST /api/session/complete

ポモドーロセッションの完了を記録する（設計）。

### リクエストボディ

```json
{
  "duration_sec": 1500
}
```

| フィールド | 型 | 必須 | 説明 |
|---|---|---|---|
| `duration_sec` | `integer` | ✅ | セッションの集中時間（秒） |

### レスポンス

**成功時 (`200 OK`)**:

```json
{
  "completed_count": 4,
  "total_focus_sec": 6000
}
```

---

## POST /api/session/reset

セッション状態をリセットする（設計）。

### レスポンス

**成功時 (`200 OK`)**:

```json
{
  "status": "reset"
}
```

---

## 現在の動作（実装済み）

現時点では `/api/*` へのアクセスはすべて `404 Not Found` を返す（エンドポイントが未登録のため）。

```bash
$ curl http://localhost:5001/api/stats
404 Not Found
```
