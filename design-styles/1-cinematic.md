# シネマティック

## 6軸定義

| 軸 | 定義 |
|---|---|
| レイアウト | 非対称2カラム（テキスト左寄せ+ビジュアル右）。テキストは画面下部に配置（justify-content: end）。フルブリード+セクション間で場面転換 |
| タイポグラフィ | font-family: 'Instrument Serif', 'Noto Serif JP', serif（見出し）+ 'General Sans', sans-serif（本文・ラベル）。見出しfont-weight: 400（軽め）。line-height: 0.92。イタリック体でアクセント |
| カラー | bg: #1a1917（オフブラック・暖色寄り）。text: #e8e4df（暖白）。アクセント: ゴールド #c4956a。サブ: #8a8178（暖灰色）。鮮やかな赤やネオン色は禁止 |
| スペーシング | 非対称padding（左4.5rem、テキスト下寄せ）。セクション間: 8rem。カード間は1pxの線で区切るだけ |
| 装飾 | フィルムグレイン（SVG feTurbulence、opacity 0.04、mix-blend-mode: overlay）。区切り線はlinear-gradient(to right, 色, transparent)で片側フェード。装飾は最小限 |
| モーション | アニメーションのスライドライン（scroll cue）。transition: 0.6s ease。hover: 背景色の微妙な変化のみ。派手な動きは禁止 |

## シグネチャテクニック（このスタイル固有）
- **レターボックス（映画帯）**: 画面上下にposition:fixedの黒帯（height:8vh）で映画的アスペクト比を演出
- **ビネット（周辺減光）**: body上にradial-gradient(ellipse, transparent 50%, rgba(0,0,0,0.4))のオーバーレイ
- **スクロール連動パララックス**: IntersectionObserverで各セクションをopacity:0→1、translateY:40px→0のフェードイン（transition: 1.2s）
- **場面転換エフェクト**: セクション間にフルwidth×1pxのグラデーション区切り線（フェードイン/アウト）
- **テキスト出現**: 見出しのspan各行にanimation-delayをずらしたfadeIn（0s, 0.3s, 0.6s）

## フォント
- 見出し: Instrument Serif（italic活用）
- 本文: General Sans
- 日本語: Noto Serif JP
