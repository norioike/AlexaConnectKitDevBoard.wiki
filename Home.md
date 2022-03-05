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

1. Alexa開発ポータルから[ACKコンソール](https://developer.amazon.com/alexa/console/ack/)にアクセスする
ACKコンソールにアクセスし、"Product"の項目を選択してください。
![Uploading スクリーンショット 2022-03-05 23.20.17.png…]()




