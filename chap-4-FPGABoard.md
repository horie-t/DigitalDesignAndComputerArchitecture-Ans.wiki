# FPGAボード

実際に動かす、FPGAのシステムボードとして、Xilinx Artix-7搭載の[Digilent社](http://store.digilentinc.com/) Nexys 4 DDRを使いました。

パーツが全然なくて、安価なものもありますが、
* LEDやらSwitchがついている方が最初から楽しそう。
ハンダ付けで外部のパーツを付けてたりは、最初の間はしないで、HDLの勉強に集中したい。
* CPUを作るので、どうせなら小さな自作OSを動かしたいなあって思うので、VGA出力やRAMやSD-Cardスロットも欲しい。

ってことで、このクラスのものを選びました。

FPGAの大手は、Xilinxと、Intel(元Altera)の2社がありますが、最大手は、XilinxなのでこちらのFPGAを選びました。

AlteraがIntelに買収される前は、Xilinx社だけの一強の雰囲気でしたが、Intelの傘下に入ると状況が変わってきているようです。Microsoftの[BingにはAlteraのものが使われて](https://qiita.com/kazunori279/items/6f517648e8a408254a50)います。(プロトタイプの頃はXilinxのものを使用していましたが。[発表資料](https://www.sics.se/sites/default/files/pub/sics.se/doug_burger_catapult_-_sics.pdf)の13ページ目参照)

IntelがFPGAの買収企業をAlteraに決めたのは、[Microsoft社のデータセンターを見たから](https://www.nikkei.com/article/DGXMZO87633350T00C15A6000000/?df=2)なのかもしれません。

Amazon Web Service(AWS)に、Amazon EC2 F1 インスタンスがありますが、こちらは、Xilinxのものです。なので、2強のどちらが生き残るのかは、先が見えない状況のようです。
