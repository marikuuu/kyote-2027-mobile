【iPhoneでの開き方（2通り）】

注意：iPhone「ファイル」アプリのプレビューではJavaScriptや保存機能(localStorage)が制限されるため、必ず Safari で開いてください。

方法A（いちばん簡単・オフライン/完全アプリ化）：
  1. PCで Netlify Drop (https://app.netlify.com/drop) や GitHub Pages / Cloudflare Pages に `mobile_app` フォルダをドラッグ＆ドロップして公開URLを取得。
  2. iPhoneの Safari でそのURLを開く。
  3. 画面下の共有ボタン（□に↑）→「ホーム画面に追加」を押すと、通常アプリと同じアイコンで全画面起動します。

方法B（自宅Wi-Fi内で即時確認）：
  1. PCの `mobile_app` フォルダで `python -m http.server 8000` を実行。
  2. iPhoneの Safari で `http://<PCのローカルIP>:8000` を開く。
