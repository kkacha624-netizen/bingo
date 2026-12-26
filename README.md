# おうちビンゴ

5×5 のビンゴカードです。中央は常に FREE です。数字を編集したら「穴をあける」に切り替えてマスをタップします。もう一度タップすると穴を戻せます。

## GitHub Pages で公開する

1. GitHub で公開リポジトリ（例 bingo）を作成します。
2. ZIP を展開し、index.html を main ブランチの直下に置いてコミットします。ビルドは不要です。
3. Settings → Pages → Build and deployment で Deploy from a branch を選択します。
4. main と / (root) を選び、Save を押します。
5. デプロイ完了後に Pages に表示される URL を開きます。

公開 URL の例 https://<ユーザー名>.github.io/bingo/

## 保存と共有

数字と穴の状態はブラウザのローカルストレージに保存されます。初回はランダムなカードが生成されます。URL を共有しても各自の編集内容や進行状況は共有されません。ローカルファイルでのプレイ内容も公開先には移りません。

[GitHub Pages 公式ガイド](https://docs.github.com/ja/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
