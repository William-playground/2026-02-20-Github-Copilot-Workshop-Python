# フロントエンドモジュール仕様

## 概要

HTML/CSS/JavaScript によるシングルページアプリケーション（SPA）。タイマー制御はブラウザ側（`setInterval`）で行い、Flask はリアルタイム管理を持たない。

> **実装状況（2026-02-20 時点）**: すべての JS ファイル（`timerCore.js`、`timerUI.js`、`progressRing.js`）および `style.css` はスタブのみ（フェーズ5で実装予定）。`index.html` は最小限の骨格のみ実装済み。

---

## ファイル一覧

| ファイル | 役割 | 実装状況 |
|---|---|---|
| `templates/index.html` | メインページHTML | 最小限実装済み |
| `static/css/style.css` | UIスタイル（パープル系グラデーション） | 未実装（スタブ） |
| `static/js/timerCore.js` | タイマーロジック（DOM非依存） | 未実装（スタブ） |
| `static/js/timerUI.js` | DOM操作・イベントバインディング | 未実装（スタブ） |
| `static/js/progressRing.js` | 円形プログレスバー描画（SVG） | 未実装（スタブ） |

---

## templates/index.html（現在の実装）

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ポモドーロタイマー</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}">
</head>
<body>
    <h1>ポモドーロタイマー</h1>
    <script src="{{ url_for('static', filename='js/timerUI.js') }}" type="module"></script>
</body>
</html>
```

- Jinja2 テンプレート構文（`url_for`）で静的ファイルのパスを解決。
- `timerUI.js` を ES Module（`type="module"`）として読み込む。

---

## JS モジュール設計（設計）

### timerCore.js — タイマーロジック（DOM非依存）

DOM に依存しないピュアな関数群。Jest でそのままユニットテスト可能。

```js
// タイマー状態の型定義（設計）
// state = { mode: 'work' | 'break', remaining: number, isRunning: boolean }

export function tick(state) {
    if (!state.isRunning || state.remaining <= 0) return state;
    return { ...state, remaining: state.remaining - 1 };
}

export function isComplete(state) {
    return state.remaining <= 0;
}
```

| 定数 | 値 | 説明 |
|---|---|---|
| `WORK_DURATION` | `1500`（25分） | 作業セッション時間（秒） |
| `BREAK_DURATION` | `300`（5分） | 休憩セッション時間（秒） |

### timerUI.js — DOM操作・イベントバインディング

DOM 操作とイベントハンドラの登録を担当。`timerCore.js` と `progressRing.js` を呼び出す。

- 「開始」「一時停止」「リセット」ボタンのイベント処理
- `setInterval` によるカウントダウン制御
- API (`/api/session/complete`) へのセッション完了通知
- 今日の進捗表示の更新

### progressRing.js — 円形プログレスバー描画

SVGの `<circle>` タグと `stroke-dashoffset` を使って円形プログレスリングを描画する。

```js
// 進捗率に応じてオフセットを変化させる（設計）
function updateRing(progress) {
    const circumference = 2 * Math.PI * radius;
    circle.style.strokeDashoffset = circumference * (1 - progress);
}
```

---

## タイマー状態フロー（設計）

```
初期状態: { mode: 'work', remaining: 1500, isRunning: false }
  ↓ 開始ボタン押下
{ isRunning: true }
  ↓ 毎秒 tick()
remaining が 0 になる
  ↓
POST /api/session/complete → 進捗更新
  ↓
{ mode: 'break', remaining: 300, isRunning: false }
```

---

## 依存関係

```
timerUI.js
  ├── timerCore.js  （タイマーロジック）
  └── progressRing.js  （SVG描画）
```

`timerUI.js` が `timerCore.js` と `progressRing.js` を ES Module の `import` で読み込む設計。
