# エスケープ＆ターン

挟まれたコマが裏返らずに飛び出して逃げる、オセロ風の対戦ゲームです。CPU対戦と2人対戦、勝ち方チュートリアル、コーチモードつき。

このフォルダは、Museのスペース「エスケープ＆ターン（公開版）」を書き出した静的サイトです。`index.html` 1ファイルにCSSとJavaScriptがすべて入っており、外部ファイルやサーバー側の処理は不要です。ブラウザで `index.html` を開くだけでも遊べます。

## ファイル構成

```
index.html   ゲーム本体（これがトップページ）
README.md    このファイル
```

## GitHubに置く手順

1. GitHubで右上の「＋」→「New repository」を開く。
2. Repository name に好きな名前（例: `escape-and-turn`）を入れ、公開範囲（Public / Private）を選ぶ。
3. 「Add a README file」など初期ファイルの追加オプションはすべてオフのまま、「Create repository」を押す。
   - 初期ファイルを作ると、このフォルダの `README.md` と競合してアップロードしにくくなります。
4. 作成直後の画面にある「uploading an existing file」リンクを開く（あとからなら、リポジトリ画面の「Add file」→「Upload files」）。
5. このフォルダの中身（`index.html` と `README.md`）をドラッグ＆ドロップする。
   - フォルダごとではなく、中身の2ファイルだけを入れてください。`index.html` がリポジトリの一番上に来るのが重要です。
   - zipファイル（`escape-turn-github.zip`）は解凍してから中身をアップロードしてください。zipのままでは公開されません。
6. 下の「Commit changes」を押す。リポジトリの一番上に `index.html` が見えれば完了です。

コマンドライン（git）が使える場合は、代わりにこのフォルダで次を実行しても同じです（URLは作成したリポジトリのものに置き換え）。

```bash
git init
git add index.html README.md
git commit -m "Add Escape & Turn"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/<リポジトリ名>.git
git push -u origin main
```

## Vercelで公開する手順

1. Vercelにログインし、「Add New…」→「Project」を開く。
2. 「Import Git Repository」から、上で作ったGitHubリポジトリを選んで「Import」を押す。
   - 一覧に出ない場合は、GitHubアカウントの連携（VercelのGitHub Appへのアクセス許可）が必要です。
3. 設定画面で次を確認する。ビルド不要の静的サイトなので、基本は初期値のままで大丈夫です。

   | 項目 | 設定 |
   |---|---|
   | Framework Preset | `Other` |
   | Root Directory | `./`（初期値のまま） |
   | Build Command | 空欄（Overrideはオフのまま） |
   | Output Directory | 空欄のまま（入力を求められたら `.`） |
   | Install Command | 空欄（Overrideはオフのまま） |
   | Environment Variables | 追加不要 |

4. 「Deploy」を押す。数十秒ほどで `https://<プロジェクト名>.vercel.app` のようなURLが発行され、そこが公開ページになります。

以降、GitHubリポジトリの `main` ブランチを更新すると、Vercelが自動で再デプロイします。

## うまくいかないとき

- **404が表示される**: `index.html` がリポジトリの一番上にあるか確認してください。フォルダの中に入っていると見つかりません。ファイル名が小文字の `index.html` であることも確認してください。
- **ビルドで失敗する**: Framework Preset が `Other` で、Build Command が空欄になっているか確認してください（Project Settings → Build & Development Settings）。
- **古い内容が表示される**: ブラウザの再読み込み（スーパーリロード）を試してください。

## 補足

- ゲームの状態は保存されません。ページを再読み込みすると最初からになります（公開版の仕様です）。
- Muse側のスペースを更新しても、このファイルやGitHub／Vercel側は自動では変わりません。更新したいときは、書き出し直した `index.html` で置き換えてください。
