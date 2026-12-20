　　　　　　　　　　　　　　　　　　　　　　　　　　2026.12.26
　Raspberry Pi Pico用BASIC実行環境オープンプラットフォーム
　　　　　　　　「MachiKania type PU」
　　　　　　　　　　　　　　　　　　　　　by KenKen & Katsumi

MachiKania（マチカニア）はBASICコンパイラを搭載したマイコン用
オープンプラットフォームです。
MachiKania type PUではRaspberry Pi Pico (Pico 2, Pico W)または
RP2040、RP2350マイコンとビデオ出力回路を搭載し、ポータブルな
BASIC実行環境を実現しています。
汎用I/OやSPI、I2Cといった外部機器の制御もBASICから簡単に行う
ことが可能です。

このドキュメントでは、Waveshare RP2350-PiZero（以降  
RP2350-PiZeroと記載）用のMachiKaniaについて述べます。

搭載しているBASICコンパイラはKM-BASICです。KM-BASICは32bit
整数型のBASICです。
また、単精度浮動小数点演算もサポートしています。
構造化プログラミング、オブジェクト指向対応も行っています。
BASICプログラムはPC等で作成し、MMCまたはSDカード経由で転送する
ことや、USBケーブルと専用ソフトを用いて転送することが可能です。
また、USBキーボードを接続し、直接プログラムを編集して実行する
ことも可能です。

同梱される実行形式ファイル（uf2ファイル）は非商用利用に限り
無償で自由に利用することが可能です。
また、利用した作品を一般に公開することも可能です。その場合、
MachiKaniaシリーズを利用していることについてもWebサイトや
説明書等、いずれかの場所に記載してください。
なお、ご利用によって生じた被害や損害については責任を負いかねます。


RP2350-PiZero 対応版のMachiKaniaの使用については、以下の点に注意し
てください。


＜MACHIKAP.INI＞

MachiKaniaをRP2350-PiZeroで正常動作させる為に、同梱のMACHIKAP.INIを、
必ずMMC/SDカードのルートに配置してください。


＜ディスプレイ＞

RP2350-PiZeroのMini HDMIコネクタをDVIまたはHDMI対応ディスプレイにケーブルや
変換アダプタ等を使用して接続してください。


＜キーボード＞

RP2350-PiZeroでは、I/Oポートを接続しなければ、キーボードが唯一の入力
デバイスです。USB-OTGケーブル等を用いてType-Cポート（PIO-USBではない
ほう）にUSBキーボードを接続してください。電源はPIO-USBのType-Cポート
から供給可能です。またはI/Oポートの5Vピン（2番または4番）とGNDピン
（6番等）に5V電源を接続することでも供給可能です。

一般的な使用には、USBキーボード対応のpuerulus_kb.uf2をインス
トールしてください。puerulus.uf2は、USBキーボードを使用せず、
入力なしで実行する・I/Oポートにボタンを接続する・PCとシリアル
通信で使用する、などの特殊な用途向けです。


＜音声出力＞

現在のところ、HDMIモニターから音声は出ません。音声出力が必要な場合
は、I/Oポートの13番ピンとGNDピンの間に圧電ブザー（と並列に10 kΩの
抵抗）をつける、もしくはアンプに繋ぐなどしてください。


＜ボタン＞

MachiKaniaは、上下左右とFire/Startの、６つのボタンを使って操作しま
す。RP2350-PiZeroにはこれらのボタンが無いので、キーボードでエミュ
レートしています。デフォルトでは、上下左右キーと、Fireがスペース
キー、Startが改行キーに対応しています。これらの対応付けを変更す
る際は、MACHIKAP.INIを編集してください。「EMULATEBUTTONUP=」など
の設定がそれです。右は仮想キーコードを10進数で表記します。特定の
キーの仮想キーコードを知りたいときは、次のBASICプログラムを実行
して、キーを押してください。

　DO:PRINT INKEY():LOOP


＜BASICプログラムの途中停止＞

BASICプログラムを実行途中で停止したい場合、PauseキーまたはCtrl+Alt+Delキーを同時
に押してください。プログラムが途中停止します。ただし、PRINT命令な
どを一切使わないループの中などでは、停止しない場合もあります。


＜machikania-pz.zipファイルコンテンツ＞

[rp2350_pizero]ディレクトリ
　-puerulus.uf2
　　MachiKania type PU BASICシステム本体（PC connect機能対応版）
　　PCとRP2350-PiZeroをUSB接続し書き込む
　　PC connect機能により、USBケーブルで接続したPCからBASICプログラムを転送可能

　-puerulus_kb.uf2
　　MachiKania type PU BASICシステム本体（USBキーボード接続対応版）
　　PCとRP2350-PiZeroをUSB接続し書き込む
　　内蔵エディタとUSBキーボードでBASICプログラムを直接編集、実行可能

[pcconnect]ディレクトリ
　USBケーブルを介してPC内のファイルをMachiKaniaに転送するためのツール類を格納

readme.txt
　このファイル

readmeLib.txt
　LIB ディレクトリー内のライブラリー説明書

＜ここより下のファイルおよびディレクトリ全てをSDカードのルートディレクトリにコピーしてください＞

MACHIKAP.INI
　MachiKania type PUの初期設定ファイル(type Pと共通)

[LIB]ディレクトリ
　BASICプログラムから簡単に利用可能なクラスライブラリ
　SDカードのルートにLIBディレクトリごとコピーして利用

[docs]ディレクトリ
　ドキュメント類を格納
　- help.txt
　- help-e.txt
　- help-k.txt
　　KM-BASICのリファレンスマニュアル

　- age.txt
　- age-e.txt
　　MachiKaniaで年齢制限のあるソフトウェアーを取り扱うための説明書

　- class.txt
　- class-e.txt
　　KM-BASICでオブジェクト指向化プログラミングのリファレンスマニュアル

　- cpuclock.txt
　- cpuclock-e.txt
　　CPUのクロック周波数を調整する方法について

　- gamepad.txt
　- gamepad-e.txt
　　USBゲームパッドの作成方法と使い方について

　- keyboard.txt
　- keyboard-e.txt
　　キーボードを接続して使用する方法について

　- pcconnect.txt
　- pcconnect-e.txt
　　PCからMachiKaniaにファイルを転送するための方法について

[samples]ディレクトリ
　BASICサンプルプログラム。これらのファイルをSDカードのルートディレクトリにコピーする
　（または任意のサブディレクトリを作成してコピー）

　3DWAVE.BAS
　　波紋の3Dグラフィック

　BLOCK.BAS
　　初代MachiKania向けに作成したブロック崩しゲーム

　COSMOS.BMP（PHOTO.BASで使用）

　FILEMAN.BAS
　　MachiKania type P/PU用ファイルマネージャ

　INVADE.BAS
　　MachiKania type Z/M/P/PU向けに作成したインベーダーゲーム

　LCHIKA.BAS
　　LEDを点滅させるサンプルプログラム

　MANDELBR.BAS
　　グラフィックでマンデルブローを出力するプログラム

　MAZE3D.BAS
　　立体迷路脱出ゲーム

　MOZART.BAS
　　WAVファイル再生サンプルプログラム

　MOZART.WAV
　　MOZART.BASで使用

　MUSIC.BAS
　　MUSIC命令使用のサンプルプログラム

　NIHONGO.BAS
　　ライブラリーのCKNJ16クラスを利用して日本語を表示するプログラム

　PCG.BAS
　　PCGを利用したサンプルプログラム

　PEGSOL-G.BAS
　　ペグソリテアゲームプログラム

　PHOTO.BAS
　　BMPファイルを液晶表示するプログラム

　POLYGON.BAS
　　ポリゴン表示サンプルプログラム

　RAYTRACE.BAS
　　レイトレーシングプログラム

　SOUND.BAS
　　SOUND命令使用のサンプルプログラム

　STARTREK.BAS
　　スタートレックゲームプログラム

　TIME-INT.BAS
　　タイマー割り込みのサンプルプログラム

　WFRAME.BAS
　　ワイヤーフレームグラフィックプログラム


------------------------------------------------------------------------
MachiKania type PU BASICシステム改版履歴

Puerulus 1.7.2/KM-1514（2026.12.26）
　・MachiKania type PUにDVI出力対応したRP2350-PiZero版を追加
