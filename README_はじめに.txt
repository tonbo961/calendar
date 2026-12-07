# My Calendar PWA

GitHub Pagesで公開できる、日本語の個人用カレンダーPWAです。

## ファイル構成

- `index.html` : 画面
- `styles.css` : デザイン・スマートフォン対応
- `app.js` : カレンダー、予定、ToDo、時間割、検索、データ保存
- `manifest.webmanifest` : ホーム画面追加用のPWA設定
- `service-worker.js` : オフライン表示用
- `icons/` : アプリアイコン

## GitHub Pagesで公開する手順

1. GitHubにサインインし、新しいRepository（リポジトリ）を作成します。
2. リポジトリ名は `my-calendar` などにします。公開設定はPublicにします。
3. このZIPを解凍し、中にあるファイルと `icons` フォルダを、リポジトリの一番上（ルート）にアップロードします。
   - `index.html` がリポジトリ直下にある状態にしてください。
   - ZIPファイル自体をアップロードするのではありません。
4. GitHubのリポジトリで **Settings → Pages** を開きます。
5. **Build and deployment** の **Source** を `Deploy from a branch` にします。
6. **Branch** を `main`、フォルダを `/ (root)` にして **Save** を押します。
7. 数分待つと `https://あなたのGitHubユーザー名.github.io/my-calendar/` のようなURLで公開されます。
8. 公開URLをSafariで開き、共有ボタン → **ホーム画面に追加** → **Webアプリとして開く**をオン（表示される場合）→ **追加**。

## 更新方法

ファイルを修正したら、GitHubリポジトリ内の同じファイルを置き換えてCommitします。Service Workerのキャッシュ名を変更すると更新を反映しやすくなります（`service-worker.js` の `my-calendar-v1`）。

## 保存・プライバシー

予定、ToDo、時間割はIndexedDBを使って、その端末・ブラウザ内に保存します。GitHub Pagesへ予定データを送信しません。ブラウザのサイトデータを消去するとデータが失われる可能性があるため、設定画面から定期的にJSONバックアップを保存してください。別の端末で使う場合はバックアップを読み込んでください。

## 現在の仕様と注意点

- 月・週・日表示、予定の追加・編集・削除、毎日・毎週・毎月の繰り返し、カテゴリー色分け、ToDo、週間時間割、検索、バックアップ・復元を搭載しています。
- Service Workerで基本ファイルをキャッシュします。最初にオンラインで開いてください。
- リマインダーは予定にマークを付ける機能です。アプリを閉じた状態で通知するWeb Pushは、通知サーバーとPush購読処理が別途必要です。
- このアプリはGitHub Pages上の静的PWAです。App Store配布のネイティブアプリではありません。
- 最初の公開後は、iPhoneのSafariで開いて動作を確認してください。
