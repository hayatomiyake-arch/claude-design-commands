# メゾンラグジュアリー

## 6軸定義

| 軸 | 定義 |
|---|---|
| レイアウト | max-width: 960px（やや狭め）。中央寄せ。1カラム基本。画像は大きく、テキストは控えめ |
| タイポグラフィ | font-family: 'Playfair Display', 'Noto Serif JP', serif。見出し: font-weight: 400-500, letter-spacing: 0.08em, text-transform: uppercase。本文: font-size: 1rem, line-height: 1.8, letter-spacing: 0.02em |
| カラー | bg: #faf9f7 / dark: #1a1a1a。text: #2c2c2c / dark: #e8e4df。アクセント: ゴールド #b8977e / シルバー #9ca3af。極めて限定的なパレット |
| スペーシング | 圧倒的な余白。padding: 4rem〜8rem。セクション間: 6rem〜10rem。letter-spacingも広め。呼吸するような間 |
| 装飾 | border: 1px solid（極細）。shadow: なし or 極めて薄い。背景テクスチャ: 紙や布の質感（微細なnoise）。区切り線: 中央寄せの短い線（width: 60px, height: 1px）。ornament: 装飾的な罫線 |
| モーション | transition: 0.6s ease。opacity: 0→1のフェードのみ。ゆったりとした動き。hover: opacity 0.7。急な動きは一切なし |

## シグネチャテクニック（このスタイル固有）
- **スクロールリビール**: IntersectionObserverで要素がビューポートに入った時にopacity:0→1 + translateY:30px→0（transition: 1.2s cubic-bezier(0.25, 0.46, 0.45, 0.94)）
- **有機的マスク**: 画像にclip-path: ellipse()やborder-radius: 40% 60% 55% 45%で不定形マスク
- **超スローホバー**: すべてのtransitionを0.8s〜1.2sに。画像hover: scale(1.03)が1.5秒かけて変化
- **装飾的ディバイダー**: SVGで描いた細い装飾罫線（アールデコ風やフルーロン）をセクション区切りに
- **1文字ずつの出現**: 見出しの各文字をspanで包み、animation-delayを0.05sずつずらしてフェードイン

## フォント
- 見出し: Playfair Display / Cormorant Garamond
- 本文: General Sans / Libre Franklin
- 日本語: Noto Serif JP
