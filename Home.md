# はじめに
このAlexaConenctKit DevboardはRP2040の開発ボードという一面だけではなく,AlexaConnectKit(ACK)を使うためのボードいう一面も持っています。
wikiではこのACKのセットアップの方法について説明をします。

# 準備する
ACKを試めす場合、このボード以外に以下のものが必要となります。
- [3.3V系 USBシリアル変換アダプター](https://www.switch-science.com/catalog/1032/)
- ピンヘッダ、ピンソケット(2.54mmピッチ)
- [ジャンパーワイヤー](https://akizukidenshi.com/catalog/c/cbreadj/)
また[AlexaDeveloper](https://developer.amazon.com/ja)のアカウントの準備を行なってください。

# 書き込みができるようにする
準備で用意する必要のある部品は、開発ボードに用意されているESP32-PICO-V3-ZEROのdebugピンに接続をして使うものになります。<br>
写真のようにピンソケットまたはピンヘッダをはんだ付けしてください。<br>
ピンソケットをはんだ付けし、ジャンパーワイヤーを用いてUSBシリアル変換アダプターと接続ができるようにします。<br>

# ACKデバイスを作成する
ハードウェアの準備ができたら、次にACKデバイスのセットアップを進めます。
基本的に公式チュートリアルの[Prototype Your Product](https://developer.amazon.com/ja-JP/docs/alexa/ack/steps-to-prototype-a-product.html)に従う事で実現ができますが、英語のみとなっているため、わかりやすいようにまとめました。

**1. Alexa開発ポータルから[ACKコンソール](https://developer.amazon.com/alexa/console/ack/)にアクセスする**

ACKコンソールにアクセスし、"Product"の項目を選択してください。
<img width="５００" alt="スクリーンショット 2022-03-05 23 20 17" src="https://user-images.githubusercontent.com/14104069/156887444-5963677b-946f-4088-85ec-73d2462062eb.png">

**2. 新しいデバイスを作成する**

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

**3. デバイスデータを書き込む**





