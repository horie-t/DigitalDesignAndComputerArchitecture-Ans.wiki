# 第4章 ハードウェア記述言語

本の上だけで理解するよりも、実際に手を動かして勉強した方が良いので、実機でやってみました。

K&Rの[『プログラミング言語C』](http://www.kyoritsu-pub.co.jp/bookdetail/9784320026926)とか、[『SICP』](http://sicp.iijlab.net/)とかと、同様に、この本も、開発ツールのインストールや、コンパイルの仕方みたいな、最初の最初に必要な事は記載されていません。ですので、ここに記載しておきます。

## [[実機(FPGAボード)について|chap-4-FPGABoard]]
実機は、Xilinx Artix-7搭載の[Digilent社](http://store.digilentinc.com/) Nexys 4 DDRを使いました。

## [[Vivadoのインストール|chap-4-VivadoInstall]]
ダウンロードの時間が、1時間以上かかります。

## [[LED点灯|chap-4-LEDLighting]]
本には、inputとoutputの定義が出てきますが、outputを人の目に分かるように見せる方法は書いていません。outputをFPGAボードのLEDにつなげています。

## [[入力と出力|chap-4-in-out]]
LED点灯だけでは、outputしか使っていないので、スイッチをinputにして、「HDL記述例4.1 組み合わせ回路」をやってみました。

## [[クロック入力|chap-4-clock]]
順序回路には、クロックが必要なので、「HDL記述例4.17 レジスタ」を例にクロック入力をやってみました。

## [[7セグメントディスプレイデコーダ|chap-4-7SegLED]]
Nexys 4だと、0と1の関係が逆になったり、有効桁の設定が必要だったりするので、記載します。