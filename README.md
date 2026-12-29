# BAZOOKA BOWLING / 爆裂ボウリング

バズーカ型の架空のランチャーでピンを吹き飛ばす、5ラウンド制の3Dアーケードゲーム。
Three.js と cannon-es を使用。サーバー、アカウント、APIキー、外部CDNは不要です。

## 遊び方

- マウス / タッチ：照準スライダー、左右ボタン、またはレーンをドラッグ。
- キーボード：A / D または ← / → で照準移動。
- FIRE / SPACE を長押ししてパワーを調整し、離すと発射。
- 1ラウンドにつき最大2発。ピン1本につき1点、1発で全倒し（ストライク）なら10点追加、2発で全倒し（スペア）なら5点追加。全5ラウンド、最高100点。
- 右上で効果音の切替、ゲームのリセット。ベストスコアはブラウザ内に保存。

## GitHub Pages への公開

1. 新しい **Public** リポジトリを作成。
2. このディレクトリの中身（index.html、style.css、game.js、vendor、README.md、.nojekyll）をリポジトリのルートに配置し、main ブランチへコミット。
3. リポジトリの Settings → Pages を開き、Source を Deploy from a branch、ブランチを main、フォルダを / (root) に設定し保存。
4. デプロイ完了後、Pages に表示される URL を開く。

ローカルで遊ぶ場合は、ディレクトリ内で `python3 -m http.server 8000` を実行し、ブラウザで `http://localhost:8000` を開きます。file:// ではES Modulesが読み込めないことがあります。

## 技術構成

- Three.js r170: 3D描画、照明、影、手続き生成のピン・ランチャー・レーン
- cannon-es 0.20.0: 剛体・複合形状・衝突、爆発のインパルス、固定時間ステップ
- Web Audio API: プロシージャルな発射音、爆発音、ピン衝突音（音楽なし）
- プレイヤー操作に応じたカメラ移動、反動、スローモーション、粒子、衝撃波、スコア表示
- ライブラリ本体とMITライセンスは vendor/ に同梱
- WebGL対応のモダンブラウザ向け。端末性能によって描画や処理速度が異なります。

## 依存ライブラリ

- [Three.js](https://github.com/mrdoob/three.js) — MIT
- [cannon-es](https://github.com/pmndrs/cannon-es) — MIT

サードパーティのライセンスは vendor/ を参照してください。
