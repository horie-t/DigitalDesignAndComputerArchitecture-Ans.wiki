# 参考URL

## 回路図
* [XCircuit](http://opencircuitdesign.com/xcircuit/)  
回路図のドローイング・ソフト。Webページは古臭いけど、フリーのものの中ではこれが一番いいみたい。

## ソースコードのドキュメント・ツール

* [Doxygen](http://www.doxygen.jp/)
* [Doxygen Tools (including a Filter for SystemVerilog)](http://intelligentdv.com/downloads/index.html#doxygentools)

を組み合わせて、ドキュメント化するのが良さそう。

[SystemVerilog、VerilogをDoxygenでドキュメント化する](http://fpga.blog.jp/archives/14042402.html) の手順を参考に。

## UML描画ツール

タイミングの問題と、ステートマシンを扱うので、タイミング図と状態マシン図をサポートしている必要がある。

* [PluntUML](http://plantuml.com/)  
簡潔なテキストで書いて、PNGやSVGに出力できる。

Doxygenと組み合わせて使うこともできる。

タイミング図は、SystemVerilogのコードを書いて、シミュレーターの画像のスクリーンショットをとる方法もある。この方法だと、このコードを検証用コードのベースに流用できるかもしれない。

## FPGA
* [FPGAの部屋のまとめ サイト](http://marsee101.web.fc2.com/)  
ブログ[FPGAの部屋](http://marsee101.blog19.fc2.com/)の中でも、後々まで有用になりそうなものをまとめたサイト。

## Wikiページで、数式を書く方法

* CodeCogsの[Equation Editor](http://www.codecogs.com/latex/eqneditor.php)  
編集エリアに数式を入力すると、画面の下部に数式画像のHTMLが生成されるので、それをWikipageに貼り付けます。

例)NANDのブール論理式

```html
<a href="http://www.codecogs.com/eqnedit.php?latex=Y&space;=&space;\overline{AB}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?Y&space;=&space;\overline{AB}" title="Y = \overline{AB}" /></a>
```

<a href="http://www.codecogs.com/eqnedit.php?latex=Y&space;=&space;\overline{AB}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?Y&space;=&space;\overline{AB}" title="Y = \overline{AB}" /></a>

## 本のサポート・サイト

https://booksite.elsevier.com/9780123944245/?ISBN=9780123944245

### 奇数番号の解答

https://booksite.elsevier.com/9780123944245/harris_solutions_odd.pdf

## 単体テスト

* [VUnit](https://vunit.github.io/)  
VHDL/SystemVerilog 向けテスト・フレームワーク

* [SVUnit](http://agilesoc.com/open-source-projects/svunit/)  
Verilog/SystemVerilog向けのテスト・フレームワーク