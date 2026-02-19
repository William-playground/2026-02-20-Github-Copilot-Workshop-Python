# データモデル仕様

> **注記**: このドキュメントは現在の実装（フェーズ1スケルトン）を反映しています。
> 現時点ではデータモデル・リポジトリ・サービスは未実装です。

---

## 現在の実装状態

以下のファイルは存在するが、すべて空（実装なし）：

| ファイル | 状態 |
|---|---|
| `models/__init__.py` | 空ファイル（実装なし） |
| `repositories/__init__.py` | 空ファイル（実装なし） |
| `services/__init__.py` | 空ファイル（実装なし） |

---

## 実装予定モデル（設計案）

以下は `architecture.md` に基づく設計案であり、現時点では未実装。

### `PomodoroSession`（`models/session.py` 予定）

ポモドーロセッションの日次記録を表すデータモデル。

| フィールド | 型 | 説明 |
|---|---|---|
| `id` | `int` | 主キー（自動採番） |
| `date` | `date` | 記録日（日付） |
| `completed_count` | `int` | その日の完了したポモドーロ数 |
| `total_focus_sec` | `int` | その日の累計集中時間（秒） |

---

## 実装予定リポジトリ（設計案）

### `PomodoroRepositoryBase`（`repositories/base.py` 予定）

データアクセス層の抽象基底クラス。テスト時にインメモリ実装へ差し替え可能にする。

```python
from abc import ABC, abstractmethod

class PomodoroRepositoryBase(ABC):
    @abstractmethod
    def get_today_stats(self) -> dict: ...

    @abstractmethod
    def record_session(self, duration_sec: int) -> None: ...
```

### `SQLiteRepository`（`repositories/sqlite_repository.py` 予定）

SQLiteを使った具象リポジトリ実装。

---

## 実装予定サービス（設計案）

### `PomodoroService`（`services/pomodoro_service.py` 予定）

ビジネスロジックを Flask ルートから切り離し、単体テストを容易にする。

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

---

## データベース設定

| 設定 | 値 |
|---|---|
| データベース種別 | SQLite |
| デフォルトパス | `{instance_path}/pomodoro.db` |
| テスト用パス | `:memory:`（インメモリ） |

アプリ起動時（`create_app()` 内）にテーブルが存在しない場合は自動作成される予定。
