　　　　　　　　　　　　　　　　　　　　　　　　　　2026.12.26
　Raspberry Pi Pico用BASIC実行環境オープンプラットフォーム
　　　　　　　　「MachiKania type PU」
　　　　　　　　　　　　　　　　　　　　　by KenKen & Katsumi

MachiKania（マチカニア）はBASICコンパイラを搭載したマイコン用
オープンプラットフォームです。
MachiKania type PUではRaspberry Pi Pico (Pico 2, Pico W)とNTSC
ビデオ出力回路を搭載し、ポータブルなBASIC実行環境を実現してい
ます。
汎用I/OやSPI、I2Cといった外部機器の制御もBASICから簡単に行う
ことが可能です。

搭載しているBASICコンパイラはKM-BASICです。KM-BASICは32bit
整数型のBASICです。
また、単精度浮動小数点演算もサポートしています。
構造化プログラミング、オブジェクト指向対応も行っています。
BASICプログラムはPC等で作成し、MMCまたはSDカード経由で転送する
ことや、USBケーブルと専用ソフトを用いて転送することが可能です。
また、USBキーボードを接続し、直接プログラムを編集して実行する
ことも可能です。

動作回路やその他の詳細は、下記のWebサイトを参照してください。
http://www.ze.em-net.ne.jp/~kenken/machikania/typepu.html


同梱される実行形式ファイル（uf2ファイル）は非商用利用に限り
無償で自由に利用することが可能です。
また、利用した作品を一般に公開することも可能です。その場合、
MachiKaniaシリーズを利用していることについてもWebサイトや
説明書等、いずれかの場所に記載してください。
なお、ご利用によって生じた被害や損害については責任を負いかねます。


＜machikania-pu.zipファイルコンテンツ＞

[pico_ntsc]ディレクトリ
　Raspberry Pi Pico を使う時の使うバイナリーを格納
　-puerulus.uf2
　　MachiKania type PU BASICシステム本体（PC connect機能対応版）
　　PCとRaspberry Pi PicoをUSB接続し書き込む
　　PC connect機能により、USBケーブルで接続したPCからBASICプログラムを転送可能

　-puerulus_kb.uf2
　　MachiKania type PU BASICシステム本体（USBキーボード接続対応版）
　　PCとRaspberry Pi PicoをUSB接続し書き込む
　　内蔵エディタとUSBキーボードでBASICプログラムを直接編集、実行可能

[pico_w_ntsc]ディレクトリ
　Raspberry Pi Pico W を使う時の使うバイナリーを格納
　-puerulus.uf2
　　MachiKania type PU BASICシステム本体（PC connect機能対応版）
　　PCとRaspberry Pi PicoをUSB接続し書き込む
　　PC connect機能により、USBケーブルで接続したPCからBASICプログラムを転送可能
　　WiFi接続が可能

　-puerulus_kb.uf2
　　MachiKania type PU BASICシステム本体（USBキーボード接続対応版）
　　PCとRaspberry Pi PicoをUSB接続し書き込む
　　内蔵エディタとUSBキーボードでBASICプログラムを直接編集、実行可能
　　WiFi接続が可能

[pico2_ntsc]ディレクトリ
　Raspberry Pi Pico 2 を使う時の使うバイナリーを格納
　-puerulus.uf2
　　MachiKania type PU BASICシステム本体（PC connect機能対応版）
　　PCとRaspberry Pi PicoをUSB接続し書き込む
　　PC connect機能により、USBケーブルで接続したPCからBASICプログラムを転送可能

　-puerulus_kb.uf2
　　MachiKania type PU BASICシステム本体（USBキーボード接続対応版）
　　PCとRaspberry Pi PicoをUSB接続し書き込む
　　内蔵エディタとUSBキーボードでBASICプログラムを直接編集、実行可能

[pico2_w_ntsc]ディレクトリ
　Raspberry Pi Pico 2 W を使う時の使うバイナリーを格納
　-puerulus.uf2
　　MachiKania type PU BASICシステム本体（PC connect機能対応版）
　　PCとRaspberry Pi PicoをUSB接続し書き込む
　　PC connect機能により、USBケーブルで接続したPCからBASICプログラムを転送可能
　　WiFi接続が可能

　-puerulus_kb.uf2
　　MachiKania type PU BASICシステム本体（USBキーボード接続対応版）
　　PCとRaspberry Pi PicoをUSB接続し書き込む
　　内蔵エディタとUSBキーボードでBASICプログラムを直接編集、実行可能
　　WiFi接続が可能

[xiao_ntsc]ディレクトリ
　XIAO-RP2040, TINY2040, RP2040-Zero を使う時の使うバイナリーを格納
　-puerulus.uf2
　　MachiKania type PU BASICシステム本体（PC connect機能対応版）
　　PCとマイコンボードをUSB接続し書き込む
　　PC connect機能により、USBケーブルで接続したPCからBASICプログラムを転送可能

　-puerulus_kb.uf2
　　MachiKania type PU BASICシステム本体（USBキーボード接続対応版）
　　PCとマイコンボードをUSB接続し書き込む
　　内蔵エディタとUSBキーボードでBASICプログラムを直接編集、実行可能

[xiao_rp2350_ntsc]ディレクトリ
　XIAO-RP2350, TINY2350, RP2350-Zero を使う時の使うバイナリーを格納
　-puerulus.uf2
　　MachiKania type PU BASICシステム本体（PC connect機能対応版）
　　PCとマイコンボードをUSB接続し書き込む
　　PC connect機能により、USBケーブルで接続したPCからBASICプログラムを転送可能

　-puerulus_kb.uf2
　　MachiKania type PU BASICシステム本体（USBキーボード接続対応版）
　　PCとマイコンボードをUSB接続し書き込む
　　内蔵エディタとUSBキーボードでBASICプログラムを直接編集、実行可能

[pico_ntsc/embed]ディレクトリ
[pico_w_ntsc/embed]ディレクトリ
[pico2_ntsc/embed]ディレクトリ
[pico2_w_ntsc/embed]ディレクトリ
[xiao_ntsc/embed]ディレクトリ
[xiao_rp2350_ntsc/embed]ディレクトリ
　組み込み用途などMMC/SDカードなしでもBASICプログラムを実行することが
　できるようなツール類を格納

[pcconnect]ディレクトリ
　USBケーブルを介してPC内のファイルをMachiKaniaに転送するためのツール類
　を格納

readme-pu.txt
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

　- embed.txt
　- embed-e.txt
　　ファイル埋め込み実行ファイル作成方法について

　- gamepad.txt
　- gamepad-e.txt
　　USBゲームパッドの作成方法と使い方について

　- keyboard.txt
　- keyboard-e.txt
　　キーボードを接続して使用する方法について

　- pcconnect.txt
　- pcconnect-e.txt
　　PCからMachiKaniaにファイルを転送するための方法について

　- schematic_ntsc.png
　- schematic_xiao.png
　　MachiKania type PU回路図

　- wifi.txt
　- wifi-e.txt
　　Raspberry Pi Pico Wを使ってWiFi接続を行うときのリファレンスマニュアル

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

　HDAEMON.BAS
　　HTTPDクラスを使って web サーバー構築を構築するサンプルプログラム
　　PCやスマートフォンから接続して、Pico W の LED をオン・オフできる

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

　WEATHER.BAS
　　WGETクラスとJSONクラスを使った、ネット上のwebページから情報を得るサンプルプログラム
　　今日の日付と天気予報を表示する
　
　WFRAME.BAS
　　ワイヤーフレームグラフィックプログラム


------------------------------------------------------------------------
MachiKania type PU BASICシステム改版履歴

Puerulus 1.50/KM-1507（2024.12.28）
　・最初の公開バージョン

Puerulus 1.51/KM-1508 (2025.2.22)
　・エディター使用時に画面下部の行番号が誤表示される不具合を修正。
　・SPI・I2C・UART用のピン配置を、MACHIKAP.INIで自由に設定できるように変更。
　・クラスライブラリーのREGEXPで、連続使用時にメモリーエラーが出る不具合を修正。

Puerulus 1.52/KM-1509 (2025.4.12)
　・「Break」キーだけでなく、「Ctrl + Alt + Del」キーでプログラムの実行を停止できるようにした。
　・SYSTEM(40), SYSTEM(41), SYSTEM(42), SYSTEM(43)により、キーボードの状態を取得できるようにした。
　・SYSTEM 50, SYSTEM 51により、CPUのクロック速度と電圧を変更できるようにした。
　・システムクロック315MHz動作時に正常にビデオ信号出力できるように対応
　・STARTボタンを押しながら起動することにより、起動時のMACHIKAP.BAS自動実行をスキップすることが可能に。
　・USEGRAPHICステートメントの第二引数指定により、２つのグラフィックRAM領域を用いた描画と表示が可能に。
　・MACHIKAP.INIで、WIDTH80を指定することにより、起動時に横８０文字表示にすることが可能に。
　・サンプルプログラムのRAYTRACE.BASを修正し、Type PUで表示できるようにした。
　・クラスライブラリーにCPUCLOCKを追加。使用可能なCPUクロック周波数を調べることが可能に。
　・Raspberry Pi Pico 2 Wに対応。
　・SPI 使用時の転送速度を改善。
　・サンプルプログラム(MAZE3D.BAS, STARTREK.BAS)を修正。
　・サンプルプログラム(POLYGON.BAS)を追加。

Puerulus 1.60/KM-1510 (2025.8.17)
　・ボタン操作を、キーボードでもエミュレートできるようにした
　・エディターからのHEXファイル実行に対応
　・エディターでのファイル選択画面を80文字幅にも対応
　・サンプルプログラム、MANDELBR.BASを、テキストベースの物からグラフィックに変更
　・サンプルプログラム、MOZART.BASを追加
　・サンプルプログラム、FILEMAN.BASを修正。Y/Nの確認に小文字のy/nも受け付けるようにした
　・PLAYAVIクラスを追加
　・SYSTEM関数/ステートメントで、LCD及びMMC用のSPI通信速度を、取得したり変更したりできるようにした
　・OUTステートメント実行時に、短時間予期しない出力変化が発生する不具合を解消
　・PLAYWAVEステートメントで対応できるWAVEファイルのサンプリング周波数を、15700-16000 Hzの任意のものに対応
　・SPI MISOで、指定したポートが使用できなかった不具合を解消

Puerulus 1.61/KM-1511 (2025.12.27)
　・エディター使用時に、ステートメントもしくは関数のヘルプを表示できるようにした
　・RND#()関数を追加
　・ネット接続におけるTLSハンドシェイクを改善。16 Kbを超えるファイルをhttpsプロトコルで取得可能に
　・PWM4～PWM9の使用をサポートし、使用ポートをINIファイルで指定できるようにした
　・PicoCalc、ResTouch、type PU miniで、OUT8L/IN8L、OUT8H/IN8H、OUT16/IN16ステートメントの挙動を修正
　・クラスファイル中で別のクラスを使っている際、特定の環境でコンパイルできなくなる不具合を修正
　・クラスライブラリーに高速フーリエ変換および逆変換を行うためのクラス、FFTLIBを追加
　・クラスライブラリーのWGETを更新。301 Movedなどに対応
　・class.txtを修正
　・help-k.txtを追加

Puerulus 1.70/KM-1512 (2026.6.20)
　・MachiKania USB ゲームパッドに対応
　・対応するUSBキーボードプロトコルの種類を追加
　・USBキーボードドライバにPCのターミナルソフトから直接文字コードで入力する機能を追加
　・STRCMP()関数を追加
　・文字列演算子(=, !=, <, <=, >, >=, AND, OR)を追加
　・IFなどで文字列を条件式に取ることができるようにした
　・年齢制限のあるアプリケーションの開発に対応
　・CLEARステートメントを追加

Puerulus 1.71/KM-1513 (2026.9.19)
　・エディターで新規プログラムを作成する際の確認を追加。
　・DIMステートメント、VARステートメントで「,」の後に空白を入れた時のコンパイルエラーを修正。
　・「&」演算子と変数名の間に空白を入れた時のコンパイルエラーを修正。
　・インターネットのTLSハンドシェイクを改善。多くのhttpsサイトに接続できなくなっていた問題を解決。
　・クラスライブラリーのWGETを更新。以前よりセキュアーな接続方法を選択できるようになった。
　・クラスライブラリーにHUB75接続のLEDディスプレイを制御するHUB75LIBを追加。
　・ビルド用のSDKを、pico-SDK ver 2.3.0に移行。 

Puerulus 1.72/KM-1514 (2026.12.26)
　・MachiKania type PUにDVI出力対応したRP2350-PiZero版を追加
　・SYSTEM(202)でリブートする機能を追加
　・ESCキー入力でBASICプログラム自動実行を回避する機能を追加
　・キーボード接続時、自動実行BASICプログラム終了後にエディタを起動する機能を追加
　・PLAYWAVEステートメントをCore 0のタイマー割り込みで実行する設定を追加
　・起動時のUSBキーボード検出をCore 1からCore 0に変更
　・浮動小数点表示時のスタック領域の見直し
　・MachiKania type PUのエディタで予約語に色付けを実施。また色付けしない設定をできるようにした
