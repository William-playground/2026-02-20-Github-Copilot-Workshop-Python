# アーキテクチャ概要

> **注記**: このドキュメントは現在の実装（フェーズ1スケルトン）を反映しています。

## 概要

Flask（Python）をバックエンド、HTML/CSS/JavaScript をフロントエンドとして使用するポモドーロタイマー Web アプリケーション。タイマー制御はフロントエンドで完結させ、セッション記録は REST API 経由で行うアーキテクチャを採用している。

---

## ディレクトリ構造（現在の実装状態）

```
1.pomodoro/
├── app.py                        # Flask Application Factory
├── models/
│   └── __init__.py               # 未実装（空ファイル）
├── repositories/
│   └── __init__.py               # 未実装（空ファイル）
├── services/
│   └── __init__.py               # 未実装（空ファイル）
├── routes/
│   └── api.py                    # Blueprint定義のみ（エンドポイント未実装）
├── static/
│   ├── css/
│   │   └── style.css             # 未実装（プレースホルダー）
│   └── js/
│       ├── timerCore.js          # 未実装（プレースホルダー）
│       ├── timerUI.js            # 未実装（プレースホルダー）
│       └── progressRing.js       # 未実装（プレースホルダー）
├── templates/
│   └── index.html                # 基本HTMLスケルトン
├── tests/
│   ├── __init__.py
│   ├── conftest.py               # pytestフィクスチャ
│   ├── test_app.py               # Application Factory / index ルートのテスト
│   └── test_api.py               # API Blueprint 登録テスト
├── docs/                         # ドキュメント（本ディレクトリ）
├── architecture.md               # 設計ドキュメント（設計案）
├── features.md                   # 機能仕様書
└── requirements.txt              # Python依存パッケージ
```

---

## レイヤー構成

| レイヤー | 技術 | 役割 | 実装状態 |
|---|---|---|---|
| **フロントエンド** | HTML / CSS / JavaScript | UI描画、タイマー制御、状態管理 | スケルトンのみ |
| **バックエンド（ルート）** | Flask Blueprint | HTTPリクエストの受付・レスポンス返却 | Blueprint登録済み、エンドポイント未実装 |
| **バックエンド（サービス）** | Python | ビジネスロジックの処理 | 未実装 |
| **バックエンド（リポジトリ）** | Python + SQLite | セッションデータの永続化・取得 | 未実装 |

---

## Application Factory パターン（`app.py`）

`create_app(config=None)` 関数でアプリインスタンスを生成する。テスト時に独立した設定（インメモリDBなど）でアプリを生成できる。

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
    # / → index.html
    return app
```

### 設定項目

| 設定キー | デフォルト値 | 説明 |
|---|---|---|
| `DATABASE` | `{instance_path}/pomodoro.db` | SQLiteデータベースのファイルパス |
| `TESTING` | `False` | Trueにするとテストモードで動作 |

---

## ルーティング

| メソッド | パス | 説明 | 実装状態 |
|---|---|---|---|
| `GET` | `/` | メインページ（`index.html`）を返す | ✅ 実装済み |
| `*` | `/api/*` | REST API（Blueprint登録済み） | ⏳ エンドポイント未実装 |

---

## テスト構成

### `tests/conftest.py`

テスト共通フィクスチャを提供する。

```python
@pytest.fixture
def app():
    app = create_app(config={"TESTING": True, "DATABASE": ":memory:"})
    yield app

@pytest.fixture
def client(app):
    return app.test_client()
```

### テストファイル一覧

| ファイル | 対象 | 内容 |
|---|---|---|
| `test_app.py` | `create_app()` / `/` ルート | Application Factory・インデックスページの動作確認 |
| `test_api.py` | `/api` Blueprint | Blueprint登録状態・未定義ルートの404確認 |

---

## 起動方法

```bash
# 開発サーバー起動（ポート5001）
python app.py
```

> macOS ではポート5000をAirPlayが使用するため、ポート5001を使用している。
