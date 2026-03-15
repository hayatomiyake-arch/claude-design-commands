# クラフトツール

## 6軸定義

| 軸 | 定義 |
|---|---|
| レイアウト | 非対称2カラム（テキスト左 + UIプレビュー右をperspectiveで微傾斜）。max-width: 1060px。カードは不均等グリッド（1.3fr 1fr 0.8fr） |
| タイポグラフィ | font-family: 'DM Sans', 'Noto Sans JP', sans-serif + 'DM Mono' でショートカット等。font-size: 0.8125rem（本文）。見出し: font-weight: 600, letter-spacing: -0.025em。line-height: 1.15（見出し） |
| カラー | bg: #faf9f7（オフホワイト・暖色）。text: #1a1a1a。border: #e8e5e1（暖グレー）。アクセント: 黒（#1a1a1a）のみ。青やグラデーションは禁止 |
| スペーシング | padding: 非対称（5rem 2rem 4rem）。カード内1.5rem。密度高いが均一にしない |
| 装飾 | ペーパーテクスチャ（SVG noise, opacity 0.02）。UIプレビューにperspective + 微回転。border-radius: 10px（カード）vs 5px（アイコン）vs 7px（ボタン）で変化をつける |
| モーション | transition: 150ms ease。hover: border-colorの変化のみ。control感を重視 |

## シグネチャテクニック（このスタイル固有）
- **方眼紙グリッド背景**: background-image: repeating-linear-gradientで薄い方眼パターン（opacity: 0.03）。工房/設計図の雰囲気
- **手描き風SVGボーダー**: カードのborderをSVGのfeTurbulenceでわずかに歪ませた線にする（filter: url(#rough)）
- **インク/スタンプ質感**: ラベルやバッジにインクにじみ風のSVG filter（feDisplacementMap）
- **折り目シャドウ**: カードの角にlinear-gradientで微かな折り目影（三角形、opacity: 0.06）
- **タイプライター風カーソル**: コードブロックやモノスペーステキストの末尾に点滅カーソル（border-right: 2px solid, animation: blink）

## フォント
- 見出し: DM Sans（weight 600）
- 本文: DM Sans + DM Mono（コード/ラベル）
- 日本語: Noto Sans JP
