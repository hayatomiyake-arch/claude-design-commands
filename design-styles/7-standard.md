# スタンダード

## 6軸定義

| 軸 | 定義 |
|---|---|
| レイアウト | 8pxグリッド。max-width: 1280px。ヒーローにバナー画像エリア。AppBar + Content + FAB。カードにvisual領域を設ける |
| タイポグラフィ | font-family: 'DM Sans', 'Noto Sans JP', sans-serif。h1: 1.5rem font-weight: 700。body: 0.875rem。letter-spacing: -0.01em〜-0.015em |
| カラー | Material 3 ダイナミックカラー風。Primary: 青以外を基本とする（緑 #1b5e37、紫 #5b21b6 等）。Surface: #f7f6f4（オフホワイト）。on-Surface: #1c1b1f。outline: #e0ddd8（暖グレー） |
| スペーシング | 8の倍数基本だが、セクション間マージンは1rem（タイト）。ヒーロー内は2rem〜2.5rem |
| 装飾 | elevation: 控えめ（hover時のみshadow増加）。border: 1px solidベース。カードvisual内に非対称の装飾シェイプ（::after, opacity 0.15）。border-radiusはcard: 12px, button: 999px, FAB: 16pxで変化 |
| モーション | transition: 200ms cubic-bezier(0.4, 0, 0.2, 1)。hover: shadowの変化。FAB: scale(1.04)。リップルは維持 |

## シグネチャテクニック（このスタイル固有）
- **マテリアルリップル**: ボタンクリック時にJSでspan.rippleを生成、scaleアニメーションで波紋エフェクト（position:absolute, border-radius:50%, animation: ripple 0.6s）
- **エレベーション遷移**: hover/focus/activeで段階的にbox-shadowが変化（rest→hovered→pressed）。Material 3のstate layer
- **共有軸トランジション**: カード展開時にtransform-originを起点にscale+opacityで「同じ位置から広がる」Material motion
- **ステートレイヤー**: hover時に::afterでbg色をoverlayし、pressed時にさらに濃く。opacity: 0→0.08→0.12の3段階
- **スナップスクロール**: セクション単位でscroll-snap-type: y mandatory; scroll-snap-align: startを適用（オプション）

## フォント
- 見出し: DM Sans（weight 700）
- 本文: DM Sans
- 日本語: Noto Sans JP
