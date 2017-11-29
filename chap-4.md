# 第4章 ハードウェア記述言語

本の上だけで理解するよりも、実際に手を動かして勉強した方が良いので、実機でやってみました。

K&Rの[『プログラミング言語C』](http://www.kyoritsu-pub.co.jp/bookdetail/9784320026926)とか、[『SICP』](http://sicp.iijlab.net/)とかと、同様に、この本も、開発ツールのインストールや、コンパイルの仕方みたいな、最初の最初に必要な事は記載されていません。ですので、ここに記載しておきます。

## [[実機(FPGAボード)について|chap-4-FPGABoard]]

実機は、Xilinx Artix-7搭載の[Digilent社](http://store.digilentinc.com/) Nexys 4 DDRを使いました。

## [[Vivadoのインストール|chap-4-VivadoInstall]]

ダウンロードの時間が、1時間以上かかります。

## [[LED点灯|chap-4-LEDLighting]]

本には、inputとoutputの定義が出てきますが、outputを人の目に分かるように見せる方法は書いていません。outputをFPGAボードのLEDにつなげています。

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

https://github.com/horie-t/DigitalDesignAndComputerArchitecture-Ans/tree/master/chap4/4-1_Sillyfunction

