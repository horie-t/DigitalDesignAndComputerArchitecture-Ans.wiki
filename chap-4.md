# 第4章 ハードウェア記述言語

本の上だけで理解するよりも、実際に手を動かして勉強した方が良いので、実機でやってみました。

K&Rの[『プログラミング言語C』](http://www.kyoritsu-pub.co.jp/bookdetail/9784320026926)とか、[『SICP』](http://sicp.iijlab.net/)とかと、同様に、この本も、開発ツールのインストールや、コンパイルの仕方みたいな、最初の最初に必要な事は記載されていません。ですので、ここに記載しておきます。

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

## LED点灯

電子回路の世界の「Hello, world!」は、Lチカのようなので、まずはLEDの点灯をやってみます。

### Vivadoの起動とプロジェクトの作成

Vivadoを以下のように起動します。(パスは、.bachrcで実行されるスクリプトで設定されているっぽい)

    $ vivado

GUIが起動した後は、

1. [Quick Start]の[Create New Project]をクリック
2. [New Project]ウィザードの[Create a New Vivado Project]画面で、[Next]をクリック
3. [Project Name]画面で、[Project Name]に「4-0_LEDLighting」と入力し、[Project location]で、プロジェクト作成先のディレクトリを選択
4. [Project Type]画面で、[RTL Project]を選択し、[Next]をクリック
5. [Default Part]画面で、[Family]で[Artex-7]を選択、[Package]で[csg324]を選択、[Speed grade]で[-1]を選択し、画面下部のリストで、[xc7a100tcsg324-1]を選択し、[Next]をクリック  
Nexys 4 DDRに乗っているFPGAの形名は、Reference Manualにあるように XC7A100T-1CSG324Cで、XC7AがArtex-7、100Tはサイズ、ｰ1は速度、CSG324はパッケージ、Cは温度範囲を表している(この辺は、購入した評価ボードのマニュアルを見てFPGAのチップの型番を調べて、検索Boxに型番を入力してみた方が早いみたい。)
6. [New Project Summary]画面で内容を確認して、[Finish]をクリック


### 回路記述ファイルの作成

プロジェクト作成ウィザードが完了すると、Vivadoのプロジェクト画面が表示されます。(初めて、Visual StudioやEclipseを起動した時のような、訳の分からなさを思い出します)

まずは、回路記述ファイルで回路を記述します。

最初に、HDLファイルを以下のように作成します。

1. 左端の[Flow Navigator]の[Poject Manager]の[Add Sources]をクリック
2. [Add Sources]ウィザードの[Add Sources]画面で[Add or create design sources]を選択し、[Next]をクリック
3. [Add or Create Design Sources]画面で、[Create File]をクリック
4. [Create Source File]ダイアログで、[File Type]は[SystemVerilog]を選択、[File Name]に[LedLighting]を入力し、[File Location]は[<Local to Project>]のままで、[OK]をクリック
5. [Add or Create Design Sources]画面で、[Finish]をクリック
6. [Define Module]画面で、特に何もせずにOKをクリック(本当に何もしないでいいのか確認ダイアログが出るが、そのままYes。このダイアログでゴチャゴチャやるよりもエディタで編集した方が速いので)

作成した、LedLighting.svファイルを以下のように編集します。

    `timescale 1ns / 1ps
    //////////////////////////////////////////////////////////////////////////////////
    // Company: 
    // Engineer: 
    // 
    // Create Date: 2017/11/27 14:54:32
    // Design Name: LED Lighting
    // Module Name: LedLighting
    // Project Name: 
    // Target Devices: 
    // Tool Versions: 
    // Description: 
    // 
    // Dependencies: 
    // 
    // Revision:
    // Revision 0.01 - File Created
    // Additional Comments:
    // 
    //////////////////////////////////////////////////////////////////////////////////
    
    /**
     * @brief LEDを点灯させる。入力はなく、ひたすら点灯するだけ。
     *
     * @param led ledポート
     */
    module LedLighting(
        output logic LED
        );
        
        assign LED = 1'b1;
        
    endmodule

これで、SystemVerilogのファイルでのハードウェアの記述は完成しました。

### 制約ファイルの作成

FPGA内部の回路定義はできました。ただ、これだけでは、外部のスイッチやLEDとどのように繋いでいけばいいかわかりません。このために、Verilogファイルと外部回路との関係(制約)を記述したファイルが必要になります。

このファイルは、DIGILENT社のWebページからダウンロードして編集して作成します。[Nexys 4 DDRの製品ページ](http://digilentinc.com/Products/Detail.cfm?NavPath=2,1301,1319&Prod=NEXYS4DDR)の下部の「Nexys4 DDR Master XDC File for Vivado designs.」からXDC制約ファイルをダウンロードし、圧縮を展開します。

XDCファイルを、以下のようにVivadoのプロジェクトに取り込みます。

1. [Flow Navigator]の[Poject Manager]の[Add Sources]をクリック
2. [Add Sources]ウィザードの[Add Sources]画面で、[Add or create constraints]を選択し、[Next]をクリック
3. [Add or Create Constraints]画面で、[Add Files]をクリック
4. [Add Constraint Files]ダイアログで、展開したNexys4DDR_Master.xdcファイルを選択し、[OK]をクリック
5. [Add or Create Constraints]画面に戻って、[Copy constraints files into project]にチェックし、[Finish]をクリック  

xdcファイルは、すべてコメントアウトされているので、以下のように必要な部分をアンコメントし、回路記述ファイルのポートに合わせて編集します。

    (前略)
    ## LEDs
    
    set_property -dict { PACKAGE_PIN H17   IOSTANDARD LVCMOS33 } [get_ports { LED }]; #IO_L18P_T2_A24_15 Sch=led[0]
    #set_property -dict { PACKAGE_PIN K15   IOSTANDARD LVCMOS33 } [get_ports { LED[1] }]; #IO_L24P_T3_RS1_15 Sch=led[1]
    (後略)

get_portsにある「LED」は、SystemVerilogファイルで定義したPort Nameに合わせます。

PACKAGE_PINの「H17」の部分はNexys 4 DDRの基板に印刷されている名称です。基板の右下のLEDを見ると「(H15)」と印刷されているのが分かります。このように、制約ファイルはVerilogファイルと、外部ポートの接続を定義します。

### 開発ボードとパソコンの接続

Vivadoの方での定義が終わったので、いよいよ開発ボートとパソコンを接続して、動かします。

ボードをUSBケーブルで、パソコンに接続するときはジャンパー・ピンを設定する必要があります。リファレンス・マニュアルに記載のある、「Power select jumper and battery header」、「External configuration jumper」と「Programming mode jumper」のジャンパーを以下の写真のように設定します。

![jumper_pin_1](https://github.com/horie-t/DigitalDesignAndComputerArchitecture-Ans/raw/master/images/4-0/IMG_20151103_165208.jpg)
![jumper_pin_2](https://github.com/horie-t/DigitalDesignAndComputerArchitecture-Ans/raw/master/images/4-0/IMG_20151103_165123.jpg)

これで、Power select jumperの設定により、USBから電力供給されるようになります。

External configuration jumperとProgramming mode jumperの設定により、USB経由で回路を構成されるようになります。

設定後、ボードに添付のUSBケーブルで、パソコンと接続します。接続後、[POWER]スイッチを[ON]にします。

 

次に、Vivadoの画面で以下のようにボードを認識させます。


1. [Flow Navigator]の[PROGRAM AND DEBUG]の[Open Hardware Manager]をクリック
2. [Open Target]をクリックして、[Auto Connect]を選択


これで、自動的にボートが表示されます。

### コンパイルとFPGAのコンフィグレーション

Verilogファイルをコンパイルして、FPGAに回路構成を書き込んで回路を完成させます。

Vivadoの画面で、以下のようにします。

1. 画面左に[Synthesis]の[Run Synthesis]をクリック
2. [Synthesis Completed]ダイアログで、[Run Inplementation]を選択し、[OK]をクリック
3. [Inplementation Completed]ダイアログで、[Generate Bitstream]を選択し、[OK]をクリック
4. [Bitstream Generation Completd]ダイアログで、[Open Implemented Design]を選択し、[OK]をクリック
5. Vivadoの画面の左下の[Program and Debug]の[Hardware Manager]の[Program Device]をクリックして、メニューのボードを選択
6. [Program Device]ダイアログで、[Bitstream file]を選択(デフォルトのままでOK)し、[Program]をクリック

ボードの右下のLEDが点灯します。

再度、書き込むときは、ボードのPROGボタンを押して、書き込みできるようにしてから、Vivadoの操作を行います。

作成したプロジェクトは、

https://github.com/horie-t/DigitalDesignAndComputerArchitecture-Ans/tree/master/4-0_LEDLighting

にコミットしました。
(本当は、プロジェクトのディレクトリ毎GitやSubversionにコミットするのは推薦されていないのですが、初めなので…)

## 入力と出力

先ほどのLEDの点灯だと出力だけでした。入力のないシステム程、役にたたないものはないので、入力を付けます。

ちょうど、HDL記述例4.1 組み合わせ回路が、3つの入力と、1つの出力があるので、3つの入力を切り替えスイッチに、出力をLEDに繋いでみます。

それから、Vivadoのプロジェクトや、HDLのコードをGitで管理できるようにやってみます。

### 回路記述ファイルと、制約ファイルの作成

適当なディレクトリに、以下のようなディレクトリ構成で、ファイルを作成します。

    srcs\
    +- constrs\
    |  +- Nexys4DDR_Sillyfunction.xdc
    +- sources\
       +- sillyfunction.sv

ファイルの内容は以下のようにします。

【sillyfunction.sv】

    /**
     * @brief 3つの入力に対するブール関数の例
     * 
     * @param a 入力
     * @param b 入力
     * @param c 入力
     * 
     * @param y 出力
     */
    module sillyfunction(input logic a, b, c,
    		     output logic y);
    
       assign y = ~a & ~b & ~c |
    	      a & ~b & ~c |
    	      a & ~b & c;
    
    endmodule

【Nexys4DDR_Sillyfunction.xdc】

    (前略)
    ##Switches
    
    set_property -dict { PACKAGE_PIN J15   IOSTANDARD LVCMOS33 } [get_ports { a }]; #IO_L24N_T3_RS0_15 Sch=sw[0]
    set_property -dict { PACKAGE_PIN L16   IOSTANDARD LVCMOS33 } [get_ports { b }]; #IO_L3N_T0_DQS_EMCCLK_14 Sch=sw[1]
    set_property -dict { PACKAGE_PIN M13   IOSTANDARD LVCMOS33 } [get_ports { c }]; #IO_L6N_T0_D08_VREF_14 Sch=sw[2]
    #set_property -dict { PACKAGE_PIN R15   IOSTANDARD LVCMOS33 } [get_ports { SW[3] }]; #IO_L13N_T2_MRCC_14 Sch=sw[3]
    
    (中略)
    
    ## LEDs
    
    set_property -dict { PACKAGE_PIN H17   IOSTANDARD LVCMOS33 } [get_ports { y }]; #IO_L18P_T2_A24_15 Sch=led[0]
    #set_property -dict { PACKAGE_PIN K15   IOSTANDARD LVCMOS33 } [get_ports { LED[1] }]; #IO_L24P_T3_RS1_15 Sch=led[1]

その後、以下のようにsrcsがあるディレクトリにvivado用のディレクトリを作成します。

    ..\
      +- srcs\
      |  +- constrs\
      |  |  +- Nexys4DDR_Sillyfunction.xdc
      |  +- sources\
      |     +- sillyfunction.sv
      +- vivado\

vivadoを起動して、作成したvivadoディレクトリに[4-1_Sillyfunction]と言う名前でプロジェクトを作成します。
プロジェクト作成後は、[Add Sources]ウィザードで、svファイルとxdcファイルへの参照を追加します。(この時、ファイルをコピーしないように注意)

後は、先程と同様に、synthesys等をしていきます。

プロジェクトが完成したら、Vivadoの画面下部のTclコンソール画面で、以下を入力してVivadoプロジェクト生成のTclスクリプトを作成します。ブラケットはそのまま入力します。

    cd [get_property DIRECTORY [current_project]]
    write_project_tcl -force 4-1_Sillyfunction.tcl

Gitからcheckoutした後は、Tclファイルのあるディレクトリに移動して、vivadoを以下のように起動して、プロジェクトを再生成させます。

    vivado -source 4-1_Sillyfunction.tcl

このプロジェクトは、以下にコミットしました。

https://github.com/horie-t/DigitalDesignAndComputerArchitecture-Ans/tree/master/4-1_Sillyfunction

これ以上、本文のコードをコミットすると著作権的にマズそうなので、コミットしません。