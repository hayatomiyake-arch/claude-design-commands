# デジタルイマーシブ

## 6軸定義

| 軸 | 定義 |
|---|---|
| レイアウト | 左寄せ・フルスクリーン。テキスト左揃え（中央揃え禁止）。カードは不均等グリッド（2fr 1.2fr 1fr）で1px罫線区切り。データターミナル的構成 |
| タイポグラフィ | font-family: 'Space Grotesk'（見出し）+ 'Space Mono'（ラベル・数値）。見出し: font-weight: 700, line-height: 0.88。-webkit-text-stroke でアウトラインテキスト。text-shadow禁止（グロー禁止） |
| カラー | bg: #08070b（暗い藍黒）。text: #e0dfe6。アクセント: 1色のみ（#00c8b4 ティール）。虹色/オーロラ/ネオン多色禁止。メッシュグラデーションは控えめ（opacity 0.08-0.12） |
| スペーシング | セクション間: 6rem。左padding: 3rem。カード内: 2rem。非均一。メトリクスにborder-topで区切り |
| 装飾 | グレイン（SVG noise, mix-blend-mode: screen）。1pxの罫線で区切るミニマルな構造。グラスモーフィズム/パーティクル/グロー禁止。カード先頭にgradient-lineアクセント |
| モーション | transition: 0.4s ease。hover: 背景色の微変化のみ。CTAは gap/width変化で動きを表現。浮遊・脈動アニメーション禁止 |

## シグネチャテクニック（このスタイル固有）
- **CSS 3Dパースペクティブグリッド**: perspective(800px) rotateX(60deg)で奥行きのあるグリッド床面。repeating-linear-gradientで格子線。Tron/サイバー空間の地面
- **グリッチテキスト**: @keyframesでclip-path: inset()を高速切替 + translateXのずれ + 色チャンネル分離（text-shadow: 2px 0 #00c8b4, -2px 0 #ff0050）
- **スキャンライン**: ::afterでrepeating-linear-gradient(transparent, transparent 2px, rgba(0,0,0,0.1) 2px, rgba(0,0,0,0.1) 4px)のCRTモニター走査線
- **無限マーキー**: overflow:hiddenの中でtranslateXアニメーションでテキスト/データが左右に流れ続ける（装飾的）
- **ターミナルタイピング**: JSでテキストを1文字ずつ表示 + カーソル点滅。データが「ライブで入力されている」感覚
- **カーソル追従**: mousemoveイベントでCSS custom properties（--mx, --my）を更新し、radial-gradientやtranslateで微かにカーソルに反応する要素

## フォント
- 見出し: Space Grotesk（weight 700）
- 本文: Space Grotesk + Space Mono（データ/ラベル）
- 日本語: Noto Sans JP
