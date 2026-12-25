# hasegawadev

業務を自動化するツールや、自分で使うアプリを作っています。

## 業務自動化ツール（Python）

### [為替レート監視・自動通知ツール](https://github.com/hasegawadev/api-alert-tool)

為替レートを定期的に取得し、目標のレートになったらDiscordやSlackへ通知するWindowsアプリです。取得した履歴はCSVに残ります。

`Python` `CustomTkinter` `pandas`

<img src="https://raw.githubusercontent.com/hasegawadev/api-alert-tool/HEAD/demo.gif" width="480" alt="為替レート監視ツールの動作デモ">

### [ECサイト商品データ収集ツール](https://github.com/hasegawadev/book-scraper-tool)

練習用のECサイトから商品データを集め、前回との価格差や条件に合う商品をExcelに出力するWindowsアプリです。

`Python` `BeautifulSoup` `pandas` `CustomTkinter`

<img src="https://raw.githubusercontent.com/hasegawadev/book-scraper-tool/HEAD/demo.gif" width="480" alt="商品データ収集ツールの動作デモ">

### [EC受注データ変換・集計ツール](https://github.com/hasegawadev/ec-order-tool)

ECサイトの受注CSVから、配送伝票用のCSVと月次売上のExcelをまとめて作るWindowsアプリです。不備のある行は、理由を付けて別のファイルに分けます。

`Python` `pandas` `openpyxl` `Tkinter`

<img src="https://github.com/user-attachments/assets/f97e191f-21fc-459a-bc1e-d7dc4b351785" width="480" alt="EC受注データ変換ツールの画面">

## Webアプリ・拡張機能

### [楽天 商品画像ギャラリー](https://github.com/hasegawadev/rakuten-gallery-extension)

楽天市場の商品ページで縦に並ぶ画像を、サムネイル付きのギャラリーに変えるChrome拡張です。権限の要求と外部への送信はありません。非公式の個人制作です。

`JavaScript` `Chrome拡張`

<img src="https://raw.githubusercontent.com/hasegawadev/rakuten-gallery-extension/HEAD/docs/screenshot-after.jpg" width="480" alt="楽天の商品画像をギャラリー表示にした画面">

### [サッカー日程](https://github.com/hasegawadev/football-schedule)

欧州5大リーグとCLの日程、結果、順位表を日本時間で表示するサイトです。データは3時間ごとに自動で更新します。[サイトを開く](https://hasegawadev.github.io/football-schedule/)

`Python` `JavaScript` `GitHub Actions`

### [欧州サッカー トラッカー](https://github.com/hasegawadev/football-tracker)

欧州6リーグ、CL、J1の日程を日本時間で確認できるWebアプリです。欧州の大会は、結果と順位表も表示します。

`Python` `Streamlit`

<img src="https://raw.githubusercontent.com/hasegawadev/football-tracker/HEAD/screenshots/schedule-pc.png" width="480" alt="欧州サッカー トラッカーの日程画面">

## Androidアプリ

### [WATCHPOINT](https://github.com/hasegawadev/watchpoint-showcase)

Galaxy Z Fold8のために作った、自分専用のホーム画面アプリです。機能とデザインは自分で決め、コードはAIが実装しました。非公式のファン作品で、ソースコードは非公開です。

`Kotlin` `Jetpack Compose`

<img src="https://raw.githubusercontent.com/hasegawadev/watchpoint-showcase/HEAD/docs/sample-home-main.jpg" width="480" alt="WATCHPOINTのホーム画面">
