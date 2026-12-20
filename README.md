# 麻雀スコア即算 (GitHub Pages)

1. このフォルダ内の `index.html` をリポジトリ直下にアップロードし、Settings → Pages → Branch: `main` / `(root)` で公開します。
2. API不要の自動牌認識を使う場合は、`train_mahjong_onnx.py` で学習・出力した `model.onnx` を `index.html` と同じ直下に配置してください。
3. 学習データの `data.yaml` の `names` は以下の順で揃えてください：
   `1m..9m, 1p..9p, 1s..9s, 1z..7z, 0m, 0p, 0s`（赤5なし34種も可）
