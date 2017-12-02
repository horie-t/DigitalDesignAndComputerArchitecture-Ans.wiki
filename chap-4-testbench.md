# テスト・ベンチの作成方法

本の記述例4.37を例にテスト・ベンチの作成方法を記載します。

プロジェクトを作成して、sillyfunctionのソースを追加します。

テストベンチ用のソースファイルを以下のように作成します。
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

作成後、ソースをプロジェクトに追加します。この時、[Add Sources]ウィザードで、[Add or create simulation sources]のラジオ・ボタンを選択して、シミュレーションのソースとして追加するようにします。

追加に、[Flow Navigator]の[SIMULATION]の[Run Simulation]を選択し、ポップアップ・メニューの[Run Behavioral Simulation]を選択します。シミュレーション結果の波形のペインにある[Zoom Fit]アイコン(四隅に向けて矢印が描画)をクリックして、全体を表示させると、シミュレータへの入力と出力の波形が確認できます。


このプロジェクトを以下にコミットしています。

https://github.com/horie-t/DigitalDesignAndComputerArchitecture-Ans/tree/master/chap4/4-37_SillyfuncTestbench1

## 補足
1. 記述例4.38のエラーの出力は、ウィンド下部のTcl Consoleに「ERORR:」とさり気なく表示されます。
2. 記述例4.39のテスト・ベクタ・ファイルは、テスト・ベンチのコードと同じディレクトリに作成し、シミュレーションのソースの追加時に、[File of type]を、[All Files]に変更して、example.tvファイルもプロジェクトに追加します。