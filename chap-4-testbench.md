# テスト・ベンチの作成方法

まず、テスト・ベンチ用のプロジェクトを作成します。(実機で動かすものとは別ディレクトリの別のプロジェクトにします)

そのプロジェクトに、テストベンチ用のSystemVerilogファイルを以下のように作成します。
(テスト対象のデバイスのファイルとは別ファイルにします。)

「`timescale 1ns / 1ps」とシミュレータ向けの記述が追加してある事に注意してください。

【4-37_SillyfuncTestbench1.sv】

    `timescale 1ns / 1ps
    
    module testbench1();
       logic a, b, c, y;
    
       // テストしたいデバイスをインスタンス化
       sillyfunction dut(a, b, c, y);
    
       // 入力は一度に一つずつ与える
       initial begin
          a = 0; b = 0; c = 0; #10;
          c = 1;               #10;
          b = 1; c = 0;        #10;
          c = 1;               #10;
          a = 1; b = 0; c = 0; #10;
          c = 1;               #10;
          b = 1; c = 0;        #10;
          c = 1;               #10;
       end
    
    endmodule // testbench1

作成後、テスト対象のsillyfunctionのソースのファイルも、プロジェクトに追加します。

追加に、[Flow Navigator]の[SIMULATION]の[Run Simulation]を選択し、ポップアップ・メニューの[Run Behavioral Simulation]を選択します。シミュレーション結果の波形のペインにある[Zoom Fit]アイコン(四隅に向けて矢印が描画)をクリックして、全体を表示させると、シミュレータへの入力と出力の波形が確認できます。

このプロジェクトを以下にコミットしています。

https://github.com/horie-t/DigitalDesignAndComputerArchitecture-Ans/tree/master/chap4/4-37_SillyfuncTestbench1