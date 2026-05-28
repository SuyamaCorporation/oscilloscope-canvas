# Oscilloscope Canvas

- **スラグ**: oscilloscope-canvas
- **カテゴリ**: F:music
- **配分バケット**: visual
- **スコア**: F=9 N=7 V=7 FUN=9 R=1 / 総合=8.6

## 機能要旨

Canvas に CRT 風オシロスコープを再現。2 チャンネル（A/B）独立に波形（sine/triangle/square/sawtooth）/ 周波数 0.5-8.0Hz / 振幅 0.1-1.0 を設定し、各チャンネル単独表示 + 合成波（緑強調）を重ね描画。グリッド + スキャンライン + グロー + 走査アニメで左→右スクロール表示。

## 使い方

1. CH1 A / CH2 B それぞれの波形・周波数・振幅・有効をスライダー/セレクトで設定
2. 「合成表示」チェックで A+B の重ね合成波 ON/OFF
3. 「停止」/「開始」または Space キーで描画一時停止
4. 全設定は自動的に localStorage に保存

## localStorage キー一覧

- `oscilloscope-canvas:waveType` — 2 チャンネル分の全設定 `{waveA,freqA,ampA,enableA,waveB,freqB,ampB,enableB,showSum}`

## ビジュアル要件 (v1.2)

- green-900 / lime-300 の CRT 風配色
- inset shadow + スキャンラインオーバーレイ
- 波形に shadowBlur=8 のグロー
- グリッド（12 縦 / 8 横）+ 中心線強調
- 開始ボタンに glow pulse アニメ

## アクセシビリティ最低限 (v1.2)

- 全 select / input / button / checkbox / canvas に `aria-label`
- `aria-live="polite"` 動作状態
- Space キーで一時停止トグル
- 数値スライダーは数値テキスト併記

## 外部依存

- Tailwind CDN のみ
- 外部 API なし（Canvas 2D + Math のみ・音声出力なし）

## 起動方法

`index.html` をブラウザで開く（自動開始）。
