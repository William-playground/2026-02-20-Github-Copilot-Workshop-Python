# データモデル仕様

## 概要

ポモドーロセッションの進捗データを SQLite で永続化する。

> **実装状況（2026-02-20 時点）**: `models/`、`repositories/`、`services/` ディレクトリにはいずれも `__init__.py` のみが存在し、データモデル・リポジトリ・サービスはすべて未実装。以下は設計仕様。

---

## PomodoroSession モデル（設計）

ファイル: `models/session.py`（未実装）

```python
class PomodoroSession:
    id: int
    date: date            # 記録日
    completed_count: int  # 完了したポモドーロ数
    total_focus_sec: int  # 累計集中時間（秒）
```

| フィールド | 型 | 説明 |
|---|---|---|
| `id` | `int` | 主キー（自動採番） |
| `date` | `date` | 記録日（日付ごとに1レコード） |
| `completed_count` | `int` | 完了したポモドーロセッション数 |
| `total_focus_sec` | `int` | 累計集中時間（秒） |

---

## SQLite テーブル設計（設計）

```sql
CREATE TABLE IF NOT EXISTS pomodoro_sessions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date TEXT NOT NULL UNIQUE,
    completed_count INTEGER NOT NULL DEFAULT 0,
    total_focus_sec INTEGER NOT NULL DEFAULT 0
);
```

- `date` カラムは `YYYY-MM-DD` 形式の文字列。
- 1日1レコード（`UNIQUE` 制約）。日付をまたぐと新しいレコードが作成される。

---

## データベース設定

| 項目 | 値 |
|---|---|
| エンジン | SQLite |
| デフォルトパス | `{instance_path}/pomodoro.db` |
| テスト時のパス | `:memory:`（インメモリDB） |

`app.config["DATABASE"]` で設定値を参照する。

---

## Repository パターン（設計）

### 抽象基底クラス（`repositories/base.py`）

```python
from abc import ABC, abstractmethod

class PomodoroRepositoryBase(ABC):
    @abstractmethod
    def get_today_stats(self) -> dict: ...

    @abstractmethod
    def record_session(self, duration_sec: int) -> None: ...
```

### SQLite 実装（`repositories/sqlite_repository.py`）

SQLite を使用した具象リポジトリ実装。テスト時はインメモリDB（`:memory:`）へ差し替え可能。

---

## Service レイヤー（設計）

### PomodoroService（`services/pomodoro_service.py`）

```python
class PomodoroService:
    def __init__(self, repo: PomodoroRepositoryBase):
        self.repo = repo

    def complete_session(self, duration_sec: int) -> dict:
        self.repo.record_session(duration_sec)
        return self.repo.get_today_stats()

    def get_stats(self) -> dict:
        return self.repo.get_today_stats()
```

依存性注入（Dependency Injection）により、リポジトリ実装をテスト時に差し替え可能にする。
