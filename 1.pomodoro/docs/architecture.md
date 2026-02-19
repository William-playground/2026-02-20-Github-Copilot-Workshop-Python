# アーキテクチャ概要

## 概要

Flask（Python）をバックエンド、HTML/CSS/JavaScript をフロントエンドとして使用するポモドーロタイマー Web アプリケーション。

> **実装状況（2026-02-20 時点）**: フェーズ1（Application Factory・Blueprint登録）が完了済み。モデル・リポジトリ・サービス・APIエンドポイント・フロントエンドは未実装（スタブのみ）。

---

## ディレクトリ構造（現在の実装状況）

```
1.pomodoro/
├── app.py                        # Flaskアプリのエントリーポイント（実装済み）
├── models/
│   └── __init__.py               # 未実装（空ファイル）
├── repositories/
│   └── __init__.py               # 未実装（空ファイル）
├── services/
│   └── __init__.py               # 未実装（空ファイル）
├── routes/
│   └── api.py                    # Blueprint登録のみ（エンドポイント未実装）
├── static/
│   ├── css/
│   │   └── style.css             # 未実装（スタブのみ）
│   └── js/
│       ├── timerCore.js          # 未実装（スタブのみ）
│       ├── timerUI.js            # 未実装（スタブのみ）
│       └── progressRing.js       # 未実装（スタブのみ）
├── templates/
│   └── index.html                # 最小限のHTML（タイトル + JSスクリプト参照のみ）
├── tests/
│   ├── conftest.py               # テスト用フィクスチャ（実装済み）
│   ├── test_app.py               # Application Factory・インデックスルートのテスト（実装済み）
│   └── test_api.py               # Blueprint登録テスト（実装済み）
├── architecture.md               # アーキテクチャ設計書
├── features.md                   # 機能仕様書
└── requirements.txt              # 依存パッケージ一覧
```

---

## レイヤー構成と責務

| レイヤー | 技術 | 役割 | 実装状況 |
|---|---|---|---|
| **フロントエンド** | HTML / CSS / JavaScript | UI描画、タイマー制御、状態管理 | 未実装（スタブのみ） |
| **バックエンド（ルート）** | Flask Blueprint | HTTPリクエストの受付・レスポンス返却 | Blueprint登録のみ |
| **バックエンド（サービス）** | Python | ビジネスロジックの処理 | 未実装 |
| **バックエンド（リポジトリ）** | Python + SQLite | セッションデータの永続化・取得 | 未実装 |

---

## Application Factory パターン（`app.py`）

`create_app(config=None)` 関数でFlaskアプリインスタンスを生成する。テスト時に独立した設定でアプリを生成できる。

```python
def create_app(config=None):
    app = Flask(__name__)
    app.config.from_mapping(
        DATABASE=os.path.join(app.instance_path, "pomodoro.db"),
    )
    if config is not None:
        app.config.update(config)
    os.makedirs(app.instance_path, exist_ok=True)
    from routes.api import bp as api_bp
    app.register_blueprint(api_bp)

    @app.route("/")
    def index():
        return render_template("index.html")

    return app
```

### 設定項目

| キー | デフォルト値 | 説明 |
|---|---|---|
| `DATABASE` | `{instance_path}/pomodoro.db` | SQLiteデータベースのファイルパス |
| `TESTING` | `False` | テストモードフラグ（テスト時に `True` を渡す） |

---

## ルーティング

| メソッド | パス | 説明 | 実装状況 |
|---|---|---|---|
| `GET` | `/` | メインページ（index.html）を返す | 実装済み |
| `*` | `/api/*` | REST API（Blueprint経由） | Blueprint登録のみ |

---

## テスト構成

### pytest フィクスチャ（`tests/conftest.py`）

```python
@pytest.fixture
def app():
    """テスト用Flaskアプリ（インメモリDB使用）"""
    app = create_app(config={"TESTING": True, "DATABASE": ":memory:"})
    yield app

@pytest.fixture
def client(app):
    """テスト用HTTPクライアント"""
    return app.test_client()
```

### テストファイル一覧

| ファイル | 対象 | 実装状況 |
|---|---|---|
| `test_app.py` | Application Factory・`/` ルート | 実装済み（5テスト + 5テスト） |
| `test_api.py` | `/api` Blueprint登録 | 実装済み（3テスト） |
