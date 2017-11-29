# Vivadoのインストール

XilinxのFPGAを使う事にしたので、Xilinx社のFPGA開発ツールのVivadoを使う事になります。

オープン・ソースのコンパイラみたいなものが存在しないかなって期待したのですが、内部配線論理の特許やらが絡んで、内部はオープンにできないみたいです。なので、Gnu Compiler Collectionのようなものは存在できないようです。

Vivadoを動かすのは、Ubuntu 16.04 LTS上で動かす事にしました。

Xilinx社の[ダウンロード・ページ](https://japan.xilinx.com/support/download.html)から、Vivadoをダウンロードします。「 Vivado HLx 2017.3: WebPACK および Editions - Linux 用自己解凍型ウェブ インストーラー」をダウンロードします。(年月の値はバージョンによって変わります)

ダウンロードしようとすると、サインインを求められます。Xilinxに登録していない場合は、右下の「Create Account」からアカウントを作成して登録します。

サインインしてインストーラをダウンロードしたら、ターミナル・ソフト(端末)を起動して、以下のようにインストーラをダウンロードしたディレクトリに移動し、インストーラを実行可能にしてから、インストーラを実行します。

インストーラを以下のように実行します。

    ~$ cd ~/ダウンロード
    ~/ダウンロード$ chmod +x Xilinx_Vivado_SDK_2017.3_1005_1_Lin64.bin
    ~/ダウンロード$ sudo ./Xilinx_Vivado_SDK_2017.3_1005_1_Lin64.bin

その後、以下の手順でインストールします。(途中で、ドライバーがないとか表示されますが後でインストールします)

1. Welcome画面で[Next]をクリック
2. Select Install画面で、登録したUser ID、Passwordを入力し、[Download and Install Now]を選択し、[Next]をクリック
3. Accept Licence Agreement画面で、すべてのチェック・ボックスにチェックをして、[Next]をクリック
4. Select Edition to Installで、[Vivado WebPACK]を選択し、[Next]をクリック
5. Vivado WebPACK画面で、インストールする項目を選び(Software Development Kitにチェックを追加します)、[Next]をクリック
6. Select Destination Directory画面でインストール先を選択して、[Next]をクリック
7. Install Summary画面で、インストール内容を確認し、[Install]をクリック

して、インストールを開始します。(インストールには、かなり時間がかかります)
(デフォルトのインストール先は/opt/Xilinxです。)


インストールが完了したら、~/.bachrcファイルに以下を追記します。

    source /opt/Xilinx/Vivado/2016.4/settings64.sh
    alias xsdk='env SWT_GTK3=0 xsdk'
    alias vivado='env SWT_GTK3=0 vivado'

そして、~/.Xilinx のディレクトリの所有権がrootになっているので、chmodコマンドで自分のユーザー・アカウントに変更します。
(tetsuyaの部分は、各自で合わせます)

    sudo chown -R tetsusya:tetsuya .Xilinx/ 

最後にドライバーを、以下のようにインストールします。

<インストールディレクトリ>/data/xicom/cable_drivers/lin64/install_script/install_drivers/

のディレクトリに端末画面で移動し、インストールスクリプトを実行します。
(途中の2017.3は、Vivadoのバージョンによって変化します。)

    $ cd /opt/Xilinx/Vivado/2017.3/data/xicom/cable_drivers/lin64/install_script/install_drivers/
    $ sudo ./install_drivers

以上で開発環境の構築は完了です。

念の為、PCを再起動しておいた方がいいでしょう。

尚、アンインストールは、[installPath]/.xinstall/Vivado_[バージョン]/xsetup –Uninstall のようです。
なので、以下でアンインストールできるはず。

    $ sudo /opt/Xilinx/.xinstall/Vivado_2017.3/xsetup –Uninstall
