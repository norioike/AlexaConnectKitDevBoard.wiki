# はじめに
このAlexaConenctKit DevboardはRP2040の開発ボードという一面だけではなく,AlexaConnectKit(ACK)を使うためのボードいう一面も持っています。
wikiではこのACKのセットアップの方法について説明をします。

# 準備する
ACKを試めす場合、このボード以外に以下のものが必要となります。
- [3.3V系 USBシリアル変換アダプター](https://www.switch-science.com/catalog/1032/)
- ピンヘッダ、ピンソケット(2.54mmピッチ)
- [ジャンパーワイヤー](https://akizukidenshi.com/catalog/c/cbreadj/)
また[AlexaDeveloper](https://developer.amazon.com/ja)のアカウントの準備を行なってください。
ちなみに、動作確認環境は macbook pro 2021, macOS Monterey v12.1になります。

# 書き込みができるようにする
準備で用意する必要のある部品は、開発ボードに用意されているESP32-PICO-V3-ZEROのdebugピンに接続をして使うものになります。<br>
写真のようにピンソケットまたはピンヘッダをはんだ付けしてください。<br>
ピンソケットをはんだ付けし、ジャンパーワイヤーを用いてUSBシリアル変換アダプターと接続ができるようにします。<br>

# ACKデバイスを作成する
ハードウェアの準備ができたら、次にACKデバイスのセットアップを進めます。
基本的に公式チュートリアルの[Prototype Your Product](https://developer.amazon.com/ja-JP/docs/alexa/ack/steps-to-prototype-a-product.html)に従う事で実現ができますが、英語のみとなっているため、わかりやすいようにまとめました。

## **1. Alexa開発ポータルから[ACKコンソール](https://developer.amazon.com/alexa/console/ack/)にアクセスする**

ACKコンソールにアクセスし、"Product"の項目を選択してください。
<img width="５００" alt="スクリーンショット 2022-03-05 23 20 17" src="https://user-images.githubusercontent.com/14104069/156887444-5963677b-946f-4088-85ec-73d2462062eb.png">

## **2. 新しいデバイスを作成する**

右上にある"Create product"を選択すると、デバイスの設定を入力する画面が出てきます。ここでACKデバイスの名前やプロダクトの種類といった情報を入力します。
この情報は後ほど開発ボードに実装されているESP32-PICO-V3-ZEROに書き込みを行います。つまりこの内容に応じでAlexaから見えるデバイスが決まる事になります。<br>
画像のように情報を入力してください。
<img width="1000" alt="image" src="https://user-images.githubusercontent.com/14104069/156887647-d8a2994e-cd52-4851-9edb-81da9da9c8b4.png">

解説をすると

- Product Name : Alexa appで検知されるときに表示されるデバイス名です。とはいえ、Appで登録された後に名前の変更が可能です。
- Description : デバイスの説明です。ここは特に書かなければならないということはないです。
- Manufacturer name : Alexa Appで表示されるメーカーの名前になります。
- Display Category : このデバイスはどんなデバイスかのカテゴリです。これがとても重要で、このデバイス選択に応じてAlexa Appで見える内容が変わります。今回はチュートリアル通りにLIGHTを選択します。
- Region support : サポートする地域です。今回は日本で利用するので日本を選択します。
また最後に選択肢が2つありますが、子供向けか、また商用利用をするかを選択します。今回は"NO"で問題ありません。

これらの入力が完了したら右下に表示されている"Create product"をクリックします。するとこのデバイスの作成が開始され、Product一覧に移ります。<br>
<img width="1286" alt="image" src="https://user-images.githubusercontent.com/14104069/156887909-5932a102-1df0-4610-9e8a-8b7ae3d8ba4d.png">

このデバイス作成はかなり時間がかかります。短くても15分程度はかかりますので、この間に少し休憩をしましょう。

完了するとproduct内該当のデバイス右側に"success"と表示されます。
![スクリーンショット 2022-03-20 11 02 02](https://user-images.githubusercontent.com/14104069/159144831-ecae497d-cae7-414e-9982-c6f9d06f5ba4.png)

successを確認したら、このデバイスを選択します。デバイスの詳細ページが表示されるので、右上の"Download provisioning file"を選択してプロビジョニングファイルをダウンロードします。
![スクリーンショット 2022-03-20 11 04 30](https://user-images.githubusercontent.com/14104069/159144863-3202cf4d-054e-4bdf-ad70-1f867bafb293.png)

※DLデータは圧縮されているので、DL完了後解凍する必要があります。
次にこのprovisioningファイルを書き込んで行きます。

## **3. デバイスデータを書き込む**

デバイスの書き込みはterminalを使って行うのですが、この時にいくつか必要なファイルがあるので、それをダウンロードします。
まずはModule Utilityです。[ACKコンソールのResources](https://developer.amazon.com/alexa/console/ack/resources)にアクセスし、"Show resources"で先に作ったデバイスを選択。すると"Module Utility"が表示されるのでダウンロードを行なってください。この時ACK　Device　SDKも表示されると思うので、一緒にダウンロードする事をおすすめします。このSDKは組み込みのマイコンのプログラムを書く時に活用します。

ダウンロードが終わったら、回答して適宜管理しやすいディレクションに格納してください。

写真で示すようにUSBシリアル変換アダプターをデバックポートに接続し、一緒にtypeCのUSBで電源共有を行なってください。<br>
**注意**<br>
基板にはDBG_RX,DBG_TXと表記があります。これは実際にESP32から出ているピンの名称なので、変換アダプターと接続するときは<br>

DBG_RX -> 変換アダプターのTX <br>
DBG_TX -> 変換アダプターのRX

に接続をしてください。

<img width="500" alt="image" src="https://user-images.githubusercontent.com/14104069/159145925-254c13f5-d8ec-4322-83b0-13bc2b520b6e.JPG">



接続ができたら、terminalを開きます。


