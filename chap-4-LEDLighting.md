# LED点灯

電子回路の世界の「Hello, world!」は、Lチカのようなので、まずはLEDの点灯をやってみます。

## Vivadoの起動とプロジェクトの作成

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


## 回路記述ファイルの作成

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

## 制約ファイルの作成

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

## 開発ボードとパソコンの接続

Vivadoの方での定義が終わったので、いよいよ開発ボートとパソコンを接続して、動かします。

ボードをUSBケーブルで、パソコンに接続するときはジャンパー・ピンを設定する必要があります。リファレンス・マニュアルに記載のある、「Power select jumper and battery header」、「External configuration jumper」と「Programming mode jumper」のジャンパーを以下の写真のように設定します。

![jumper_pin_1](https://horie-t.github.io/DigitalDesignAndComputerArchitecture-Ans/images/4-0/IMG_20151103_165208.jpg)
![jumper_pin_2](https://horie-t.github.io/DigitalDesignAndComputerArchitecture-Ans/images/4-0/IMG_20151103_165123.jpg)

これで、Power select jumperの設定により、USBから電力供給されるようになります。

External configuration jumperとProgramming mode jumperの設定により、USB経由で回路を構成されるようになります。

設定後、ボードに添付のUSBケーブルで、パソコンと接続します。接続後、[POWER]スイッチを[ON]にします。

 

次に、Vivadoの画面で以下のようにボードを認識させます。


1. [Flow Navigator]の[PROGRAM AND DEBUG]の[Open Hardware Manager]をクリック
2. [Open Target]をクリックして、[Auto Connect]を選択


これで、自動的にボートが表示されます。

## 論理合成とFPGAのコンフィグレーション

Verilogファイルを論理合成して、FPGAに回路構成を書き込んで回路を完成させます。

Vivadoの画面で、以下のようにします。

1. 画面左に[Synthesis]の[Run Synthesis]をクリック
2. [Synthesis Completed]ダイアログで、[Run Inplementation]を選択し、[OK]をクリック
3. [Inplementation Completed]ダイアログで、[Generate Bitstream]を選択し、[OK]をクリック
4. [Bitstream Generation Completd]ダイアログで、[Open Implemented Design]を選択し、[OK]をクリック
5. Vivadoの画面の左下の[Program and Debug]の[Hardware Manager]の[Program Device]をクリックして、メニューのボードを選択
6. [Program Device]ダイアログで、[Bitstream file]を選択(デフォルトのままでOK)し、[Program]をクリック

ボードの右下のLEDが点灯します。

再度、書き込むときは、ボードのPROGボタンを押して、書き込みできるようにしてから、Vivadoの操作を行います。

## コンフィグROMに書き込んで、FPGA起動時に回路をロードさせる

上記の方法で、FPGAのコンフィグレーションを行うと、FPGAボードの電源をOFFにすると内容が消えてしまいます。
コンフィグレーション用のROMに書き込むと、電源がOFFになっても消えなくなります。

コンフィグROMへの書き込みは、以下のように行います。

1. [Tools]メニューから[Settings...]を選択し、[Settings]ダイアログを表示
2. ダイアログの左の[Project Settings]の[Bitstream]を選択し、右の[-bin file*]にチェックし、[OK]をクリック
3. [Generate BitStream]でコンフィグレーション・ファイルを生成
4. [Hardware Manager]の画面の、[xc7a100t_0]を右クリックし、[Add Configuration Device...]を選択
5. [Add Configuration Device]ダイアログで、[Manufacturer]で、[Spansion]を選択し、[Density(Mb)]で[128]を選択し、[s25f128sxxxxxx0-spi-x1_x2_x4]を選択し、OKをクリック
6. [Hardware]画面に追加された、[s25f128sxxxxxx0-spi-x1_x2_x4]を右クリックし、[Program Configuration Memory Device...]を選択
7. ダイアログで、[Configuration file]をプロジェクトディレクトリの[プロジェクト名.runs/impl_1]のディレクトリにある.binファイルを選択し、[OK]をクリック

書き込みが完了したら、ボードの電源をOFFにし、[JP1]ジャンパー・ピンをQSPIに切り替えて、電源をONにすると、コンフィグROMから起動するようになります。

## 作成したプロジェクトについて

作成したプロジェクトは、

https://github.com/horie-t/DigitalDesignAndComputerArchitecture-Ans/tree/master/chap4/4-0_LEDLighting
にコミットしました。

(本当は、プロジェクトのディレクトリ毎GitやSubversionにコミットするのは推薦されていません。Gitを使ったやり方は[[chap-4-in-out]]で行います。)

