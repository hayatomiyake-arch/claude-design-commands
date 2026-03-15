# フレンドリー

## 6軸定義

| 軸 | 定義 |
|---|---|
| レイアウト | max-width: 900-1000px。カードベース。均等グリッド（auto-fill, minmax(280px, 1fr)）。角丸コンテナ |
| タイポグラフィ | font-family: 'Nunito', 'Noto Sans JP', sans-serif（丸みのあるフォント）。font-weight: 400-600。line-height: 1.7。letter-spacing: 0em（自然体） |
| カラー | bg: #fef3c7（amber-100系）/ #f0fdf4（green-50系）等の暖色パステル。text: #44403c（stone-700）。アクセント: 2色（例: amber-500 + emerald-600）。柔らかいコントラスト |
| スペーシング | 均一で心地よい。padding: 1.5rem〜2rem。gap: 1.5rem。セクション間: 3rem〜4rem。すべて丸い |
| 装飾 | border-radius: 1rem〜1.5rem（大きめ丸角）。shadow: 0 4px 12px rgba(0,0,0,0.08)（ふわっとした影）。emoji/アイコンを装飾的に使用。手描き風border/下線。イラスト歓迎 |
| モーション | transition: 300ms ease-out。hover: translateY(-2px) + shadow拡大。bounce: cubic-bezier(0.34, 1.56, 0.64, 1)。やわらかい動き。クリック: scale(0.97) |

## シグネチャテクニック（このスタイル固有）
- **くねくね下線**: SVG path（波線）をtext-decorationの代わりにbackground-imageで描画。`background: url("data:image/svg+xml,<svg>...")` repeat-x bottom
- **ゆらゆらホバー**: @keyframes wobble { 0%{rotate:0} 25%{rotate:2deg} 75%{rotate:-2deg} 100%{rotate:0} } で親しみのある揺れ
- **手描き風サークル装飾**: SVGのellipseにstroke-dasharray + feTurbulenceで手描き風の丸。強調したいテキストを囲む
- **紙切り抜き風レイヤー**: box-shadow: 0 2px 0 #色1, 0 4px 0 #色2 で紙が重なったような多重影
- **バウンスイン**: IntersectionObserverで要素出現時にscale(0.8)→scale(1.05)→scale(1)のスプリングアニメーション

## フォント
- 見出し: Nunito（weight 700+）
- 本文: Nunito
- 日本語: Noto Sans JP
