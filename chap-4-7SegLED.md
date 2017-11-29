# 7セグメントディスプレイデコーダ

制約ファイルを以下のように作成します。
制約ファイルの雛形をsegmentsで置き換えていくと、本とは逆に、segments[0]がaで、segments[6]がgになってしまっている点に注意してください。また、ANというanode(陰極)のポートを追加して、光らせる桁を選べるようにしています。(詳細は後述)

    (前略)
    ##Switches
    
    set_property -dict { PACKAGE_PIN J15   IOSTANDARD LVCMOS33 } [get_ports { data[0] }]; #IO_L24N_T3_RS0_15 Sch=sw[0]
    set_property -dict { PACKAGE_PIN L16   IOSTANDARD LVCMOS33 } [get_ports { data[1] }]; #IO_L3N_T0_DQS_EMCCLK_14 Sch=sw[1]
    set_property -dict { PACKAGE_PIN M13   IOSTANDARD LVCMOS33 } [get_ports { data[2] }]; #IO_L6N_T0_D08_VREF_14 Sch=sw[2]
    set_property -dict { PACKAGE_PIN R15   IOSTANDARD LVCMOS33 } [get_ports { data[3] }]; #IO_L13N_T2_MRCC_14 Sch=sw[3]
    #set_property -dict { PACKAGE_PIN R17   IOSTANDARD LVCMOS33 } [get_ports { SW[4] }]; #IO_L12N_T1_MRCC_14 Sch=sw[4]
    
    (中略)
    
    ##7 segment display
    
    set_property -dict { PACKAGE_PIN T10   IOSTANDARD LVCMOS33 } [get_ports { segments[0] }]; #IO_L24N_T3_A00_D16_14 Sch=ca
    set_property -dict { PACKAGE_PIN R10   IOSTANDARD LVCMOS33 } [get_ports { segments[1] }]; #IO_25_14 Sch=cb
    set_property -dict { PACKAGE_PIN K16   IOSTANDARD LVCMOS33 } [get_ports { segments[2] }]; #IO_25_15 Sch=cc
    set_property -dict { PACKAGE_PIN K13   IOSTANDARD LVCMOS33 } [get_ports { segments[3] }]; #IO_L17P_T2_A26_15 Sch=cd
    set_property -dict { PACKAGE_PIN P15   IOSTANDARD LVCMOS33 } [get_ports { segments[4] }]; #IO_L13P_T2_MRCC_14 Sch=ce
    set_property -dict { PACKAGE_PIN T11   IOSTANDARD LVCMOS33 } [get_ports { segments[5] }]; #IO_L19P_T3_A10_D26_14 Sch=cf
    set_property -dict { PACKAGE_PIN L18   IOSTANDARD LVCMOS33 } [get_ports { segments[6] }]; #IO_L4P_T0_D04_14 Sch=cg
    
    #set_property -dict { PACKAGE_PIN H15   IOSTANDARD LVCMOS33 } [get_ports { DP }]; #IO_L19N_T3_A21_VREF_15 Sch=dp
    
    set_property -dict { PACKAGE_PIN J17   IOSTANDARD LVCMOS33 } [get_ports { AN[0] }]; #IO_L23P_T3_FOE_B_15 Sch=an[0]
    set_property -dict { PACKAGE_PIN J18   IOSTANDARD LVCMOS33 } [get_ports { AN[1] }]; #IO_L23N_T3_FWE_B_15 Sch=an[1]
    set_property -dict { PACKAGE_PIN T9    IOSTANDARD LVCMOS33 } [get_ports { AN[2] }]; #IO_L24P_T3_A01_D17_14 Sch=an[2]
    set_property -dict { PACKAGE_PIN J14   IOSTANDARD LVCMOS33 } [get_ports { AN[3] }]; #IO_L19P_T3_A22_15 Sch=an[3]
    set_property -dict { PACKAGE_PIN P14   IOSTANDARD LVCMOS33 } [get_ports { AN[4] }]; #IO_L8N_T1_D12_14 Sch=an[4]
    set_property -dict { PACKAGE_PIN T14   IOSTANDARD LVCMOS33 } [get_ports { AN[5] }]; #IO_L14P_T2_SRCC_14 Sch=an[5]
    set_property -dict { PACKAGE_PIN K2    IOSTANDARD LVCMOS33 } [get_ports { AN[6] }]; #IO_L23P_T3_35 Sch=an[6]
    set_property -dict { PACKAGE_PIN U13   IOSTANDARD LVCMOS33 } [get_ports { AN[7] }]; #IO_L23N_T3_A02_D18_14 Sch=an[7]
    
    (後略)

HDLは以下のようにします。本ではabc_defgとなっているのが、ここでは、gfe_dcbaとなっている、0と1の関係が逆になっている点に注意してください。

    /**
     * @brief 7セグメント・ディスプレイ・デコーダ
     */
    module sevenseg(input logic [3:0] data,
                    output logic [6:0] segments,
                    output logic [7:0] AN);
    
       always_comb
         begin
            AN = 8'b11111110;
            case(data)
              //               gfe_dcba
              0: segments = 7'b100_0000;
              1: segments = 7'b111_1001;
              2: segments = 7'b010_0100;
              3: segments = 7'b011_0000;
              4: segments = 7'b001_1001;
              5: segments = 7'b001_0010;
              6: segments = 7'b000_0010;
              7: segments = 7'b101_1000;
              8: segments = 7'b000_0000;
              9: segments = 7'b001_0000;
              default: segments = 7'b111_1111;
            endcase // case (data)
         end // always_comb
    
    endmodule // sevenseg

なぜ、このようになっているのでしょうか?

ここで、Nexys 4のリファレンスマニュアルの7セグメントLEDの回路を見てみます。

![7Seg LED Circuit](https://horie-t.github.io/DigitalDesignAndComputerArchitecture-Ans/images/4-5/seg7led.png)

これだけだと、わかりにくいので、一つの桁に注目します。

![7Seg LED One Digit](https://horie-t.github.io/DigitalDesignAndComputerArchitecture-Ans/images/4-5/seg7led_detail.png)

Common anode(AN0〜AN7の事)が1つの桁の共通のプラス極になっています、つまりANがプラスの電位になっている桁(例えばAN0の場合は一番右の桁)に、電流を流す事(つまり光らせる事)ができます。ただし、光らせる為には、Indivisual cathodes(CA〜CG、DPの事)の方が0Vの電位にならないといけません。(電気は、高い電位(3.3V)から低い電位(0V)へ流れるのでしたね。両方とも3.3Vの場合や0Vの場合は流れませんね。)

そんな訳で、CA〜CG、DP(xdcファイルでは、segments[0]〜segments[7]とリネームしましたが)は、0の信号が来ていなければなりません。

AN側の方の光る信号の条件は、ちょっとだけ、ややこしくなっています。まず、AN0の回路の部分だけ抜き出してみます。

![7Seg LED AN0](https://horie-t.github.io/DigitalDesignAndComputerArchitecture-Ans/images/4-5/7sg_AN0.png)


ここで、3.3Vと書いてある方の線は、(省略されていますが)電源の3.3Vのプラス極につながっています。

FPGAのJ17の端子は、抵抗を通って[トランジスタ](https://ja.wikipedia.org/wiki/%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B8%E3%82%B9%E3%82%BF)へつながっています。Wikipediaの図とは上下が逆になっていますが、pnp型のトランジスタを使っています。J17がベース、3.3V側がエミッタ、LED側がコレクタになっています。このように接続すると、J17の方が0の信号になると、3.3V側からJ17の方へ電流が流れます。この時、トランジスタのスイッチング作用により、エミッタからコレクタ(つまり3.3V側からLED側)へ大きな電流が流れます。つまりJ17が0になると、電流がながれてその桁が光るようになります。

以上のような設計によりに、ANが0の桁かつ、segmentsが0のセグメントだけが光るようになっています。
