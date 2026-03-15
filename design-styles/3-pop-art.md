# ポップアート

## 6軸定義

| 軸 | 定義 |
|---|---|
| レイアウト | 非対称グリッド（2fr 1fr / 1fr 2fr交互）。要素の重なり（negative margin, z-index）。斜め・波のセクション区切り |
| タイポグラフィ | font-size: 3rem〜5rem（見出し）。font-weight: 900。letter-spacing: -0.03em。見出しにgradient text（background-clip: text）。吹き出し風テキスト。decorative fonts歓迎 |
| カラー | 3-4色の高彩度パレット。例: #FF6B6B（コーラル）#4ECDC4（ティール）#FFE66D（イエロー）#2C3E50（ダーク）。ベタ塗りブロック。カラフルなborder |
| スペーシング | タイト目のグルーピング + セクション間は広い。padding: 1rem〜2rem。意図的な不均等配置 |
| 装飾 | border: 3-4px solid カラフル。border-radius: 2rem or 50%。CSS擬似要素で星・水玉・ジグザグ。clip-path: polygon()で斜め。吹き出し（:after三角形）。点線・破線border。SVGイラスト・手描き風要素 |
| モーション | bounce: cubic-bezier(0.68, -0.55, 0.27, 1.55)。hover: scale(1.05) + rotate(2deg)。@keyframes float { transform: translateY(-10px) }。stagger animation（子要素を順番に表示）。色が変わるアニメーション |

## シグネチャテクニック（このスタイル固有）
- **ハーフトーンドット**: background: radial-gradient(circle, #色 1px, transparent 1px); background-size: 8px 8px で印刷ドットパターン
- **版ずれ（ミスレジストレーション）**: 見出しテキストに::beforeで同テキストをtranslate(2px, -2px)＋別色＋opacity:0.4で版ずれ印刷風
- **コミックパネルレイアウト**: border: 3-4px solid black + box-shadowで太枠パネル。カードを漫画のコマ割りのように配置
- **ステッカー/シール風**: transform: rotate(-3deg〜5deg)のランダム回転 + 白borderで貼り付けたシール風
- **SVGブロブ装飾**: clip-path: path()で有機的な形のブロブを背景やカード形状に使用

## フォント
- 見出し: Familjen Grotesk / Outfit
- 本文: Outfit / Nunito
- 日本語: Noto Sans JP（weight 700+）
