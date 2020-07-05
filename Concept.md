## コンセプト画像
<img src="https://i.imgur.com/ZGiptHL.png" width="300px">
<img src="https://i.imgur.com/SDwVHQ8.jpg" width="600px">
<img src="https://i.imgur.com/bjxGS5x.jpg" width="500px">

## ページ
Jinja2(html/css/style)
基本SPAもどき  
1ページで全データをモーダルで出す
ナビゲーションバーは無し

## ページに埋め込むデータ
Python beautifulsoupなどで取得し  
Flaskのtemplateを使いページに埋め込む

## 各機能の詳細
### 天気
データはPython 表示はJavascript(VueなりjQueryなり好きなもので)  
タップすると24時間の天気、温度、1週間の最高気温と最低気温が見れる

### 時計
Javascript(VueなりjQueryなり好きなもので)  
**デジタル時計**で現在時刻を表示する

### Youtube検索
データはPython 表示はJavascript(VueなりjQueryなり好きなもので)  
検索上位3件をモーダルで表示する  
毎回レンダリングし直すのは冗長なので    
Javascriptでaxiosとかを使ってPythonにリクエストを投げるといい

### Google検索
データはPython 表示はJavascript(VueなりjQueryなり好きなもので)  
検索上位3件をモーダルで表示する  
毎回レンダリングし直すのは冗長なので  
Javascriptでaxiosとかを使ってPythonにリクエストを投げるといい
