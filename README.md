# 東方有機譚（Web版ビルド）

このフォルダの `index.html` をそのまま公開すれば、ダウンロード不要でブラウザからプレイできます。  
BGM も含めて動作させるには、以下の MP3 ファイルを `index.html` と同じ場所に置いてください（**ファイル名は厳密一致**）:

- 道中曲.mp3
- ボス戦曲.mp3
- AcademicBoss.mp3

> **再生注意（スマホ/PC 共通）**: 近年のブラウザは自動再生を制限しています。タイトル画面のボタンをクリック/タップするとBGMが鳴る仕様です。

---

## かんたん公開手順（どれか一つ）

### A. GitHub Pages（無料）
1. GitHubで新規リポジトリを作成（PublicでOK）。
2. このフォルダ内のファイル（`index.html` と BGM MP3）をまとめてアップロード。
3. Settings → Pages → Branch を `main`（または `master`）/`root` に設定 → Save。  
   数十秒後、表示されたURLでプレイできます。

### B. Netlify（ドラッグ&ドロップ）
1. https://app.netlify.com/drop にアクセス。
2. このフォルダのファイルをまとめてドラッグ&ドロップ。
3. 発行されたURLを共有すればOK。

### C. Cloudflare Pages
1. https://pages.cloudflare.com/ でプロジェクトを作成。
2. リポジトリ連携 or アップロードで `index.html` を公開。

### D. itch.io（インディーゲーム配信）
1. 新規プロジェクト作成 → Kind of project: **HTML**。
2. `index.html` と MP3 を zip にして「This file will be played in the browser」にチェックしてアップロード。

---

## よくある質問
- **BGMが鳴らない**: ブラウザの自動再生ブロックが原因のことが多いです。タイトル画面でボタンを押す/画面をタップしてから開始してください。iOS/Android でも同様です。
- **真っ白になる**: ファイル名の日本語（例: `道中曲.mp3`）がサーバ側で文字化けする場合があります。うまくいかない場合は ASCII 名（例: `bgm_stage.mp3` など）に変更し、`index.html` の該当 `<audio>` タグの `src` も合わせて書き換えてください。
- **オフライン対応（PWA）にしたい**: Service Worker を追加すればOKです。必要なら雛形をお作りします。

---

© あなたの作品です。第三者の著作物（BGM含む）を公開する際はライセンスをご確認ください。