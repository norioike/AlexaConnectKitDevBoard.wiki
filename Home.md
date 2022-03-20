# はじめに
このAlexaConenctKit DevboardはRP2040の開発ボードという一面だけではなく,AlexaConnectKit(ACK)を使うためのボードいう一面も持っています。
wikiではこのACKのセットアップの方法について説明をします。
AlexaConnectKitの仕組みなどは[IoTLT vol.85で発表した資料](https://speakerdeck.com/norioikedo/alexa-connect-kitwoshi-sitemita)にまとめています。こちら見ていただくとわかりやすいかと思います。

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

![image](https://user-images.githubusercontent.com/14104069/159146303-e0e0198e-c8e4-4aa3-9d9c-84df46a1b477.png)

次にハードウェア側が書き込めるように準備します。写真で示すようにUSBシリアル変換アダプターをデバックポートに接続し、一緒にtypeCのUSBで電源共有を行なってください。<br>
**注意**<br>
基板にはDBG_RX,DBG_TXと表記があります。これは実際にESP32から出ているピンの名称なので、変換アダプターと接続するときは<br>

DBG_RX -> 変換アダプターのTX <br>
DBG_TX -> 変換アダプターのRX

に接続をしてください。

<img width="500" alt="image" src="https://user-images.githubusercontent.com/14104069/159145925-254c13f5-d8ec-4322-83b0-13bc2b520b6e.JPG">

接続ができたら、terminalを開きます。terminalを開いたら、provisioning fileの書き込みを行います。
書き込みは非常にシンプルで、以下一行に情報を入力すればOKです

`java -jar <path-to>/ackmoduleutility.jar provision -p <serial-port> --provisionconfigfile <path-to>/ProvisioningInfo.conf`

これをそのままコピペするのではなく、

* `ackmoduleutility.jar`のディレクトリ
* USBシリアル変換アダプターのPCから見た時のポート名
* デバイスのプロビジョニングファイルのディレクトリ

をそれぞれ入力します。<br>
ackmoduleutility.jarはどこにあるかというと、先ほどダウンロードした"Module utility"の中にあります。

USBシリアル変換アダプターのポート名はterminalで`ls -l /dev/tty.*`と入力すれば見つかります。
この時RP2040の電源も同じPCから取っていると、こちらもterminalから見えることになります。Macbookの話にはなりますが、

/dev/tty.usbmodem**** -> RP2040
/dev/tty.usbserial-XXXXXX -> USBシリアル変換アダプター

となります。

プロビジョニングファイルのディレクトリは解凍すると出てくる"ProvisioningInfo_XXXXXXXXXX.conf"のことを指します。

これらを入力したら実行してください。実行するとYESかNOを求められますので、YESを押して実行を進めます。
すると自動的にブラウザが起動し、Alexa Connect Kit Device Provisionerにログインするかどうかが聞かれまるので、許可をしてください。

![スクリーンショット 2022-03-20 12 16 37](https://user-images.githubusercontent.com/14104069/159146684-064c0b22-1943-451c-b436-e3c30a8c07b4.png)

何もなければ書き込みが完了します。terminalには以下のように表示されます。最後にsuccessが出るのを確認してください。

`java -jar ackmoduleutility.jar provision -p /dev/tty.usbserial-XXXXXX --provisionconfigfile /Users/<username>/Downloads/ProvisioningInfo.conf
Device provisioning beginning for device type AZCQXXXXXXXX...
Setting device information
Authorization is required. Your web browser should open the "Login with Amazon" page to the following link, please login with your Amazon developer credentials associated with device type AZCQXXXXXXXX. https://devicesigner.amazon.com/v1/authn?state=eBMxweDVK4bTojmFeHcXsQ-o2Oa1gelBSNOL9oSau6tIVWTrcpLGGvIbUKaY0AoNGE
Waiting for you to login using "Login with Amazon"  |
Login detected, sending request for device certificate to the ACK service...
Device certificate request was successful and device certificate has been provided to ACK module utility.
Device provisioning continuing...
Device provisioning successful`


## 4.バーコードを生成する

次にバーコード(２次元コード）を生成します。このコードはスマートフォンのAlexa Appでデバイスを追加する時に使用します。
開発ボードとUSBシリアル変換アダプターを接続した状態でterminalで以下のコマンドを入力します

`$ java -jar <path>/ackmoduleutility.jar barcode -p <port> --upc <upc>`

こちらも先ほどと同じで"ackmoduleutility.jar"のディレクトリ、USBシリアル変換アダプターのポート名を入力しますが、新しくUPCというのを入力することになります。<br>
UPCは(universal product code)の意味で、12桁の数字になります。いわゆる製品番号で、自由に定義する事ができます。例えば以下のような番号でも問題ありません。

`$ java -jar <path>/ackmoduleutility.jar barcode -p <port> --upc 111111111111`

入力ができたら実行してください。このUPCがEPS32に書き込まれ、一緒にバーコードが生成されます。<br>
バーコードの格納先はわかりにくいところがありますが、terminalで設定されているディレクトリに生成されます。macであればユーザー名のディレクトリ直下に格納されているかと思います。

* DVC_XXXXXXXXXXXXXXXXX_barcode_content.text
* DVC_XXXXXXXXXXXXXXXXX.png

という２つのファイルが生成されていることを確認してください。バーコード作成は完了です。一緒にPKG_xxxxというものも出力されますが使いません。

これでESP32側でユーザーが設定しなければならない項目は完了しました。USBシリアル変換を外しても問題ありません。

## 5.ArduinoのコードをRP2040に書き込む
次に制御するマイコン(RP2040)にコードを書き込みます。

コード自体は先ほどダウンロードした"ACK Device SDK"に入っていますが、ただライブラリをコピペするというわけではありません。

[setup script](https://developer.amazon.com/en-US/docs/alexa/ack/dev-kit-set-up-environment.html)を実行することでライブラリに格納されます(こちら詳細はStep3.5に記載があります)。実行にはpython3が必要になるので、もしインストールされていない場合は先にインストールしてください。

先のプロセス同様にこちらもterminalを使います。

やることはとても簡単でACK　device SDKのフォルダ内にある"arduino"というフォルダをディレクトリとして設定、pythonでsetup.pyを実行するだけです。

`cd /Users/<username>/<Downloads>/<ack-device-sdk>/user/platform/arduino` これでディレクトリを移動し

`python3 ./setup.py`

これでArduinoの中にAlexa Connect Kit関連のライブラリやサンプルコードが格納されます。完了するとArduinoでこのように4つのスケッチ例が表示されるようになります。

![image](https://user-images.githubusercontent.com/14104069/159147478-72612dba-5c92-4a58-b759-0ad78fb6b01d.png)

今回は"AlexaConnectKit_HelloWorld"を選択します。選択したら特にコードを書き換える必要もなく書き込みできるので、このまま書き込みを行います。

参考ですがボード情報は以下のようになっていれば問題ありません。

![image](https://user-images.githubusercontent.com/14104069/159147642-3961a8b3-275f-451f-92e9-f245cc5dd56a.png)

ちなみに、RP2040にArduinoから書き込みを行う際は、RP2040に[CircuitPython](https://circuitpython.org/board/raspberry_pi_pico/)を書き込んでください。
こちらの書き込みがされていないと、Arduinoで認識されています。（頒布しているボードにはすでに入れてあります)

書き込みが完了したらArduinoのシリアルモニタを起動してみてください。 ESP32-pico-v3- Zeroと通信している事が確認できます。

<img width="903" alt="image" src="https://user-images.githubusercontent.com/14104069/159147964-82646f48-dc52-45c9-a961-e5613e838b9f.png">

これでコードの書き込みは完了です。

## 6.AlexaAppでデバイスを登録する
最後にスマートフォンでAlexa Appからデバイスの登録を行います。この時開発ボードの電源はONにしてください。

**注意**
開発ボード起動後5分以内に行なってください。5分を超えるとESP32が自動的にセットアップモードから抜けてしまうそうです。
5分以上経過していた場合は開発ボードに実装されているリセットSWを押すか、USBケーブルを抜いて、再投入してください。

登録にはバーコードが必要になるので、PCの画面に表示させてください。バーコードは"DVC_XXXXXXXXXXX.png"

それではAlexa　Appを起動しましょう。Appでデバイス追加を選択し、開発デバイスを選びます。

<img width="500" alt="image" src="https://user-images.githubusercontent.com/14104069/159148627-f79f4e48-47b5-4afd-a8c0-7103c09b6f45.jpeg">

選択すると、開発デバイスのブランドがどれか質問されます。ESP32なので"Espressif"を選んでしまいそうですが、”ACK”を選択します。（これに気づかず私はフォーラムに問い合わせしました）

<img width="500" alt="image" src="https://user-images.githubusercontent.com/14104069/159148658-f54c0419-4b33-4c7f-85ae-67334d4f179a.jpeg">

バーコードをカメラで認識すると、自動的にプロセスが実行されます。

![alexaconnect_app_gif](https://user-images.githubusercontent.com/14104069/159148849-fa7220b2-ce56-4992-b14a-3bef227b075f.gif)

このように登録できたら完了です

# 最後に
これで通信ができるようになりましたが、私自身ここまで作ったところで止まっています。とりあえず開発ボードができたというところです。
Arduinoのコードを見ながら開発を進めなければなりませんね。
そして、この開発ボードの情報は全て公開しているので、参考にしていただければと思います。