# フロントエンド モジュールドキュメント

> **注記**: このドキュメントは現在の実装（フェーズ1スケルトン）を反映しています。
> JS モジュールおよびスタイルシートは未実装です。

---

## 現在の実装状態

### `templates/index.html`

基本的なHTMLスケルトンが実装済み。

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

- `style.css` と `timerUI.js` を読み込んでいる
- `timerUI.js` は `type="module"` として読み込まれている
- Flask の `url_for` を使って静的ファイルのパスを生成している

### 静的ファイル（未実装）

| ファイル | 状態 | 予定フェーズ |
|---|---|---|
| `static/css/style.css` | プレースホルダー | フェーズ4 |
| `static/js/timerCore.js` | プレースホルダー | フェーズ5 |
| `static/js/timerUI.js` | プレースホルダー | フェーズ5 |
| `static/js/progressRing.js` | プレースホルダー | フェーズ5 |

---

## 実装予定 JS モジュール（設計案）

以下は `architecture.md` に基づく設計案であり、現時点では未実装。

### `timerCore.js`

DOM に依存しないピュアなタイマーロジック。Jest でそのままテスト可能な設計。

**エクスポート予定の関数**

| 関数 | 引数 | 戻り値 | 説明 |
|---|---|---|---|
| `tick(state)` | `state: TimerState` | `TimerState` | 残り時間を1秒減らした新しいstateを返す |
| `isComplete(state)` | `state: TimerState` | `boolean` | タイマーが完了しているか判定する |

**タイマー状態（`TimerState`）**

```js
{
    mode: 'work' | 'break',  // 現在のモード（作業中 / 休憩中）
    remaining: number,        // 残り時間（秒）
    isRunning: boolean        // タイマーが動作中かどうか
}
```

**実装例（設計案）**

```js
export function tick(state) {
    if (!state.isRunning || state.remaining <= 0) return state;
    return { ...state, remaining: state.remaining - 1 };
}

export function isComplete(state) {
    return state.remaining <= 0;
}
```

---

### `timerUI.js`

DOM操作とイベントバインディングを担当するモジュール。`type="module"` として読み込まれる。

**主な責務（予定）**

- ボタンクリックイベントのハンドリング（開始・一時停止・リセット）
- `setInterval` によるタイマーのティック処理
- 残り時間の表示更新（`MM:SS` 形式）
- タイマー完了時の API 呼び出し（`POST /api/session/complete`）
- ページロード時の進捗取得（`GET /api/stats`）

---

### `progressRing.js`

SVGを使った円形プログレスバーの描画を担当するモジュール。

**主な責務（予定）**

- SVGの `<circle>` タグの `stroke-dashoffset` を操作してリングをアニメーション
- 進捗率（0.0〜1.0）に応じてオフセットを計算

**描画ロジック（設計案）**

```js
// 進捗率に応じてオフセットを変化させる
circle.style.strokeDashoffset = circumference * (1 - progress);
```

---

## 実装予定 CSS（設計案）

### `style.css`

パープル系グラデーション配色を使用したUIスタイル。

**主なスタイル対象（予定）**

- タイマー表示エリア（円形プログレスバー + 残り時間）
- 開始・一時停止・リセットボタン
- 今日の進捗表示エリア
- モード表示（作業中 / 休憩中）
- レスポンシブレイアウト（モバイル・デスクトップ対応）

---

## フロントエンドの状態管理フロー（設計案）

```
初期状態: { mode: 'work', remaining: 1500, isRunning: false }
    ↓
開始ボタン押下 → isRunning: true
    ↓
setInterval でtick処理 → remaining が1秒ずつ減少
    ↓
SVGプログレスリング更新 + 残り時間表示更新
    ↓
remaining === 0 → POST /api/session/complete
    ↓
モード切替（work → break）→ remaining リセット
```
