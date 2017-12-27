# SystemVerilog Tips

SystemVerilogのちょっとしたリファレンス・ページです。

## 演算子の優先順位

C言語と一緒なので、あんまり気にならないかな。

| 優先度 | 演算子 | 意味 |
----|----|----
| 高 | ~ | NOT |
|  | *, /, % | MUL, DIV, MOD|
|  | +, - | PLUS, MINUS |
|  | <<, >> | 論理左, 右シフト |
|  | <<<, >>> | 算術左, 右シフト |
|  | <, <=, >, >= | 大小比較 |
|  | ==, != | 相等比較 |
|  | &, ~& | AND, NAND |
|  | ^, ~^ | XOR, XNOR |
|  | \|, ~\| | OR, NOR |
| 低 | ?: | 条件|

## 数値リテラル

フォーマットは以下の通り。

N'Bvalue

N: ビット幅
'B: 基数、'b; 2進数, 'o; 8進数, 'd; 10進数, 'h; 16進数
value: 数値

valueの途中に、アンダースコアを入れてもよい。(無視されるだけ)

    例)
    16'b0000_1111_1010_0101
    32'hFFFF_FFFF

ビット幅が指定されないと、先頭に0が詰められる。

    例)
    logic [7:0] w;
    w = 'b11;    // 8'b00000011 と同じ

'0と'1は例外で全てのビットが同じになる。

    例)
    logic [7:0] a, b;
    a = '1;     // 8'b11111111 と同じ
    b = '0;     // 8'b00000000 と同じ

## ビット連接

「{}」の中に「,」で値を区切って入れる。{{}}の{{の間に数値があると、数値分だけコピーされる。

    例)
    logic [7:0] y;
    assign y = {a[2:1], {2{b[1:0]}}, 2b'10};


## テストベンチ

典型的なテストベンチのパターンは以下の通り。クロックを生成させて、initialでテスト・ベクタを読み込み、posエッジで入力を与えて、negエッジで出力をチェックする。

```verilog
/**
 * デバイスFooのテスト・ベンチ
 */
module Foo_Testbench();
   logic clk;			// クロック信号

   logic [7:0] in, out, out_expected; // 入力、出力、期待値出力信号
   
   logic [31:0] vectornum, errors; // テストベクタカウンタ、エラー数
   logic [14:0] testvectors[100:0]; // テストベクタ(入力と期待値のビット幅の和)

   // テスト対象のデバイスをインスタンス化
   Foo foo(in, out);
   
   // クロックの生成
   always
     begin
	clk = 1; #5; clk = 0; #5;
     end
   
   // テスト開始時、テスト・ベクタを読み込む
   initial begin
      $readmemh("Foo.tv", testvectors); // 16進数のテスト・ベクタの場合。2進数の時は$readmemb
      vectornum = 0;
      errors = 0;
   end
   
   // クロックの立ち上がりエッジでテスト・ベクタを与える
   always @(posedge clk)
     begin
	#1; {in, out_expected} = testvectors[vectornum];
     end
   
   // クロックの立ち下がりエッジで結果をチェック
   always @(negedge clk)
     begin
	if (out !== out_expected) 
	  begin
	     $display("Error: inputs = %h", in);
	     $display(" output = %h (%h expected)", out, out_expected);
	     errors = errors + 1;
	  end

	vectornum = vectornum + 1;
	if (testvectors[vectornum] === 14'bx)
	  begin
	     $display("%d test completed with %d errors", vectornum, errors);
	     $finish;
	  end

     end // always @ (negedge clk)

endmodule
```

テストベクタ・ファイルでは、数値、数値の区切り用の「_」(無視される)、タブ、コメント(SystemVerilogでのコメント形式)を使える。