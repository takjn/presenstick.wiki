![Overview](https://github.com/takjn/presenstick/raw/master/pictures/prototype_overview.JPG)

# はじめに
ブレッドボードを使ったプロトタイプの手順です。ハンダ付けも一部必要です。  
実際の作品とは以下の点が異なります。

* プロトタイプではDC-DCコンバータを省略しています。
* プロトタイプではRN-42 2mmピッチ変換モジュールを利用しています。
* プロトタイプでは一般的な2ピンタイプのタクトスイッチを利用しています。

# 部品表
OLEDを除き、秋月電子通商で購入できます。  
タクトスイッチは2本足のお好きなスイッチを選んでください。  
ジャンパーワイヤ、ジャンパーコードは写真を参考に必要な本数、個数、長さを確認してください。  
ジャンパーコードは長めのものも必要です。

## 必須部品
|パーツ	                                               　　　|通販コード |数量|
|:----------------------------------------------------------|:----------------|:-------|
|0.96インチ 128x64 I2C接続 OLEDディスプレイ SSD1306               |Amazonで購入可能   |1       |
|[GR-CITRUS](http://akizukidenshi.com/catalog/g/gK-11217/)  |K-11217 |1       |
|[1.27mm ピンヘッダ](http://akizukidenshi.com/catalog/g/gC-03865/) - GR-CITRUSのJP2に利用 |C-03865 |1       |
|[1.27mm ジャンパーピン](http://akizukidenshi.com/catalog/g/gP-03912/) - GR-CITRUSのJP2に利用 |P-03912 |1       |
|タクトスイッチ |-| 3       |
|ブレッドボード(大) |P-02314| 1       |
|ジャンパーワイヤ、ジャンパーコード |-| *       |

## Bluetooth機能
|パーツ	                                               　　　|通販コード |数量|
|:----------------------------------------------------------|:----------------|:-------|
|[RN-42 Bluetooth 2mmピッチ変換モジュール](http://akizukidenshi.com/catalog/g/gM-08690/) |M-08690 |1       |

## ブザー機能
|パーツ	                                               　　　|通販コード |数量|
|:----------------------------------------------------------|:----------------|:-------|
|[電子ブザー](http://akizukidenshi.com/catalog/g/gP-09800/)  |P-09800 |1       |

## 振動機能
|パーツ	                                               　　　|通販コード |数量|
|:----------------------------------------------------------|:----------------|:-------|
|[振動モーター](http://akizukidenshi.com/catalog/g/gP-00933/) |P-00933 |1       |
|[Nch MOSFET 2SK4017](http://akizukidenshi.com/catalog/g/gI-07597/)  |I-07597 |1       |
|[抵抗 330Ω](http://akizukidenshi.com/catalog/g/gR-25331/)  |R-25331 |1       |

# 作り方
一度に実装すると万が一動作しなかったときに原因が切り分けできないため、実装と動作確認を繰り返しながら進めます。

## GR-CITRUSの準備
![0_GR-CITRUS](https://github.com/takjn/presenstick/raw/master/pictures/prototype_0_GR-CITRUS.JPG)

GR-CITRUSのJP2に、ジャンパーピンをハンダ付けします。  
写真では高さを抑えるために90度足を折り曲げて取り付けていますが、そのまま取り付けても構いません。

## Bluetoothの準備
![1_RN42](https://github.com/takjn/presenstick/raw/master/pictures/prototype_1_RN42.JPG)

写真を参考にRN42モジュールから必要な配線を引き出してピンヘッダとハンダ付けしブレッドボードと繋げられるようにしてください。  
必要なのは、1ピン(赤線：3.3v)、2ピン(白線:TX)、3ピン(青線:RX)、10ピン（黒線:GND）の4本です。  
写真に写っている黄色の線は今回は利用しません。無視してください。

## GR-CITRUSとBluetoothの接続
![2_GR-CITRUS](https://github.com/takjn/presenstick/raw/master/pictures/prototype_2_GR-CITRUS.JPG)

写真を参考にGR-CITRUSとBluetoothを配置してください。

* GR-CITRUSのGNDをブレッドボードの「-」へ、3.3Vをブレッドボードの「+」へつなぎます。
* Bluetoothの黒線をブレッドボードの「-」へ、赤線をブレッドボードの「+」へつなぎます。
* Bluetoothの青線はGR-CITRUSのTX1、白線をGR-CITRUSのRX1へつなぎます。

## Bluetoothの初期設定
1回だけ初期設定用のmrubyプログラムを実行し、Bluetoothモジュールの初期設定を行う必要があります。

* GR-CITRUSのJP2にジャンパーピンが刺さっていないことを確認してください。
* GR-CITRUSとPCをUSBケーブルで接続します。
* Rubicを起動し、firmware/rn42setupフォルダを開きます。
* Rubicから「実行」します。

正常終了するとRubicのコンソールに以下のようなログが表示されます。  
「AOK」が表示されたことを確認してください。  
終了後は、USBケーブルを抜いてGR-CITRUSの電源を切ってください。

```
main.rb をビルドしています...成功しました
ビルドに成功しました
main.mrb を転送しています...成功しました
転送に成功しました
-------- コンソールに接続しました --------
SETUP start
$$$CMD
S~,6
AOK
SH,0200
AOK
SM,6
AOK
SU,96
AOK
SN,PRESENStick
AOK
R,1
Reboot!
SETUP done

-------- コンソールから切断されました --------
```

## OLEDの接続
![3_OLED](https://github.com/takjn/presenstick/raw/master/pictures/prototype_3_OLED.JPG)
![4_OLED](https://github.com/takjn/presenstick/raw/master/pictures/prototype_4_OLED.JPG)

写真を参考にOLEDを配置してください。

* OLEDのGNDをブレッドボードの「-」へ、VDDをブレッドボードの「+」へつなぎます。
* OLEDのSCK（緑線）をGR-CITRUSのP13（19）へつなぎます。
* OLEDのSDA（黄線）をGR-CITRUSのP12（18）へつなぎます。


## GR-CITRUSへのファームウェアの書き込み
PRESENStickではカスタマイズしたmrubyファームウェアを利用します。  
以下の手順でGR-CITRUSへファームウェアを書き込んでください。

* GR-CITRUSのJP2にジャンパーピンが刺さっていないことを確認してください。
* GR-CITRUSとPCをUSBケーブルで接続します。
* GR-CITRUSのリセットボタンを押し、GR-CITRUSをUSBデバイスとして認識させます。
* presenstick/firmwareフォルダにある、citrus_sketch.binをGR-CITRUSへコピーします。
* 終了後は、USBケーブルを抜いてGR-CITRUSの電源を切ってください。

## プログラムの書き込み
PRESENStickのプログラムを書き込みます。

* GR-CITRUSのJP2にジャンパーピンが刺さっていないことを確認してください。
* GR-CITRUSとPCをUSBケーブルで接続します。
* Rubicを起動し、presenstickフォルダを開きます。
* Rubicから「実行」します。
* 終了後は、USBケーブルを抜いてGR-CITRUSの電源を切ってください。

**注意事項**

2016/11/8現在、Rubic Ver.0.9.1からの転送時に転送に失敗しました、と表示されます。  
実際には書き込みが完了しているため、Rubicの問題と思われますが調査中です。  
気になる方はRubicを使わずに他の方法でGR-CITRUSへプログラムを転送してください。

## 動作確認
以下の手順でここまでの動作確認を行ってください。  

* GR-CITRUSのJP2にジャンパーピンを刺してください。
* GR-CITRUSとUSB電源をUSBケーブルで接続します。
* OLEDにPRESENStickメニュー画面が表示されることを確認してください。
* PCでBluetooth設定画面を開いてください。デバイスの検索を行い、「PRESENStick」がキーボードデバイスとして認識されることを確認してください。
* 終了後は、USBケーブルを抜いてGR-CITRUSの電源を切ってください。


## タクトスイッチの接続
![5_button](https://github.com/takjn/presenstick/raw/master/pictures/prototype_5_button.JPG)
![6_button](https://github.com/takjn/presenstick/raw/master/pictures/prototype_6_button.JPG)

写真を参考にタクトスイッチを3つ配置してください。

* タクトスイッチを3つ並べて配置します。
* 各タクトスイッチの片方の足をブレッドボードの「-」へつなぎます。
* 一番左のスイッチ(黒線)をGR-CITRUSのCS0（10）へつなぎます。（戻るボタン）
* 一番右のスイッチ(青線)をGR-CITRUSのMI（12）へつなぎます。（次へボタン）
* 真ん中のスイッチ(白線)をGR-CITRUSのMO（11）へつなぎます。（決定ボタン）

以下の手順でスイッチの動作確認をしてください。

* GR-CITRUSのJP2にジャンパーピンが刺さっていることを確認してください。
* GR-CITRUSとUSB電源をUSBケーブルで接続します。
* OLEDにPRESENStickメニュー画面が表示されることを確認してください。
* 各スイッチを押して、メニュー項目の選択、決定ができることを確認してください。
* 終了後は、USBケーブルを抜いてGR-CITRUSの電源を切ってください。


## ブザーの接続
![7_button](https://github.com/takjn/presenstick/raw/master/pictures/prototype_7_buzzer.JPG)
![8_button](https://github.com/takjn/presenstick/raw/master/pictures/prototype_8_buzzer.JPG)

写真を参考にブザーを配置してください。

* ブザーの「-」をブレッドボードの「-」へつなぎます。
* ブザーの「+」(緑線)をGR-CITRUSのA3（17）へつなぎます。

以下の手順でブザーの動作確認をしてください。

* GR-CITRUSのJP2にジャンパーピンが刺さっていることを確認してください。
* GR-CITRUSとUSB電源をUSBケーブルで接続します。
* OLEDにPRESENStickメニュー画面が表示されることを確認してください。
* スイッチを押して「PRESENTATION START」を選択し、決定してください。
* 「PRESENTATION MODE」で、次のページへ移動する5秒前にブザーがなることを確認してください。
* 終了後は、USBケーブルを抜いてGR-CITRUSの電源を切ってください。


## 振動モーターの接続
![9_button](https://github.com/takjn/presenstick/raw/master/pictures/prototype_9_motor.JPG)
![10_button](https://github.com/takjn/presenstick/raw/master/pictures/prototype_10_motor.JPG)

写真を参考に抵抗、振動モーター、FETを配置してください。

* FETの3ピン（右側）をブレッドボードの「-」へつなぎます。
* 振動モーターの「+」（赤線）をブレッドボードの「+」へつなぎます。
* FETの2ピン（中央）を振動モーターの「-」（黒線）へつなぎます。
* FETの1ピン（左側）を抵抗の片方の足に接続します。
* 抵抗のもう片方の足をGR-CITRUSのA2（16）へつなぎます。

以下の手順で振動モーターの動作確認をしてください。

* GR-CITRUSのJP2にジャンパーピンが刺さっていることを確認してください。
* GR-CITRUSとUSB電源をUSBケーブルで接続します。
* OLEDにPRESENStickメニュー画面が表示されることを確認してください。
* スイッチを押して「PRESENTATION STATUS」を選択し、決定してください。
* 「PRESENTATION MODE」で、次のページへ移動する5秒前に振動することを確認してください。
* 終了後は、USBケーブルを抜いてGR-CITRUSの電源を切ってください。


# 注意事項

* GR-CITRUSのプログラムを書き込むときは、忘れずにJP2からジャンパピンを抜いてください。
* Bluetoothの初期設定ではRN42の通信速度を9600bpsに設定変更します。初期設定後にRN42をシリアルケーブルなどで直接接続して通信する際は通信速度の設定に注意してください。
