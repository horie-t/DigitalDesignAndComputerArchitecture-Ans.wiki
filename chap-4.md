# 第4章 ハードウェア記述言語

本の上だけで理解するよりも、実際に手を動かして勉強した方が良いので、実機でやってみました。

## 実機について

実機は、Xilinx Artix-7搭載の[Digilent社](http://store.digilentinc.com/) Nexys 4 DDRを使いました。

パーツが全然なくて、安価なものもありますが、
* LEDやらSwitchがついている方が最初から楽しそう。
ハンダ付けで外部のパーツを付けてたりは、最初の間はしないで、HDLの勉強に集中したい。
* CPUを作るので、どうせなら小さな自作OSを動かしたいなあって思うので、VGA出力やRAMやSD-Cardスロットも欲しい。

ってことで、このクラスのものを選びました。

FPGAの大手は、Xilinxと、Intel(元Altera)の2社がありますが、最大手は、XilinxなのでこちらのFPGAを選びました。

AlteraがIntelに買収される前は、Xilinx社だけの一強の雰囲気でしたが、Intelの傘下に入ると状況が変わってきているようです。Microsoftの[BingにはAlteraのものが使われて](https://qiita.com/kazunori279/items/6f517648e8a408254a50)います。(プロトタイプの頃はXilinxのものを使用していましたが。[発表資料](https://www.sics.se/sites/default/files/pub/sics.se/doug_burger_catapult_-_sics.pdf)の13ページ目参照)

IntelがFPGAの買収企業をAlteraに決めたのは、[Microsoft社のデータセンターを見たから](https://www.nikkei.com/article/DGXMZO87633350T00C15A6000000/?df=2)なのかもしれません。

Amazon Web Service(AWS)に、Amazon EC2 F1 インスタンスがありますが、こちらは、Xilinxのものです。なので、2強のどちらが生き残るのかは、先が見えない状況のようです。

## Vivadoのインストール

XilinxのFPGAを使う事にしたので、Xilinx社のFPGA開発ツールのVivadoを使う事になります。

オープン・ソースのコンパイラみたいなものが存在しないかなって期待したのですが、内部配線論理の特許やらが絡んで、内部はオープンにできないみたいです。なので、Gnu Compiler Collectionのようなものは存在できないようです。

Vivadoを動かすのは、Ubuntu 16.04 LTS上で動かす事にしました。

Xilinx社の[ダウンロード・ページ](https://japan.xilinx.com/support/download.html)から、Vivadoをダウンロードします。「 Vivado HLx 2017.3: WebPACK および Editions - Linux 用自己解凍型ウェブ インストーラー」をダウンロードします。(年月の値はバージョンによって変わります)

ダウンロードしようとすると、サインインを求められます。Xilinxに登録していない場合は、右下の「Create Account」からアカウントを作成して登録します。

サインインしてインストーラをダウンロードしたら、ターミナル・ソフト(端末)を起動して、以下のようにインストーラをダウンロードしたディレクトリに移動し、インストーラを実行可能にしてから、インストーラを実行します。

インストーラを以下のように実行します。

    ~$ cd ~/ダウンロード
    ~/ダウンロード$ chmod +x Xilinx_Vivado_SDK_2017.3_1005_1_Lin64.bin
    ~/ダウンロード$ ./Xilinx_Vivado_SDK_2017.3_1005_1_Lin64.bin

その後、以下の手順でインストールします。(途中で、ドライバーがないとか表示されますが後でインストールします)

1. Welcome画面で[Next]をクリック
2. Select Install画面で、登録したUser ID、Passwordを入力し、[Download and Install Now]を選択し、[Next]をクリック
3. Accept Licence Agreement画面で、すべてのチェック・ボックスにチェックをして、[Next]をクリック
4. Select Edition to Installで、[Vivado WebPACK]を選択し、[Next]をクリック
5. Vivado WebPACK画面で、インストールする項目を選び(Software Development Kitにチェックを追加します)、[Next]をクリック
6. Select Destination Directory画面でインストール先を選択して、[Next]をクリック
7. Install Summary画面で、インストール内容を確認し、[Install]をクリック

して、インストールを開始します。(インストールには、かなり時間がかかります)

インストールが完了したら、ドライバーをインストールします。

以下のように

<インストールディレクトリ>/data/xicom/cable_drivers/lin64/install_script/install_drivers/

のディレクトリに端末画面で移動し、インストールスクリプトを実行します。
(途中の2017.3は、Vivadoのバージョンによって変化します。)

    $ cd /opt/Xilinx/Vivado/2017.3/data/xicom/cable_drivers/lin64/install_script/install_drivers/
    $ sudo ./install_drivers

以上で開発環境の構築は完了です。

念の為、PCを再起動しておいた方がいいでしょう。

