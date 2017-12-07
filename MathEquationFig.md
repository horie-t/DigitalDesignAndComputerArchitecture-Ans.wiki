# 数式のWikiページヘの記載

GitHubで、数式のMarkdownがサポートされる事はなさそうでなので、ここに解決策を2つ記載しておきます。

## 数式画像化Webサービスの利用

CodeCogsの[Equation Editor](http://www.codecogs.com/latex/eqneditor.php)を使用します。単純な数式なら、この方法が一番簡単そうです。

編集エリアに数式を入力すると、画面の下部に数式画像のHTMLが生成されるので、それをWikipageに貼り付けます。

Wikiページに以下を貼り付けると、数式の画像が貼り付けられます。
```html
<a href="http://www.codecogs.com/eqnedit.php?latex=Y&space;=&space;\overline{AB}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?Y&space;=&space;\overline{AB}" title="Y = \overline{AB}" /></a>
```

<a href="http://www.codecogs.com/eqnedit.php?latex=Y&space;=&space;\overline{AB}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?Y&space;=&space;\overline{AB}" title="Y = \overline{AB}" /></a>

このWebサービスが終了するとリンク切れが発生するので、心配な場合は、画像ファイルをダウンロードして、[GitHub Pages](https://pages.github.com/)で、公開するとよいでしょう。( GitHub Page の説明は[こちら](https://www.tam-tam.co.jp/tipsnote/html_css/post11245.html) )

## Texを使って、数式の画像ファイルを作成する。

複数行に渡る数式変換を書くとか複雑な事をしようとすると、Equation Editorでは上手くいきません。数式を古くからサポートしているTexに取って代わるものはないようです。(MS Wordも昔からサポートしていますが、それをWebページに貼り付けようとするとかなり手間です)

Ubuntu 16.04 LTSで[Tex Live](http://www.tug.org/texlive/)をインストールして、画像ファイルを作成する方法を、記載します。

### Tex Live のインストール

1. Tex Liveのリポジトリを追加します。

    sudo apt-add-repository ppa:texlive-backports/ppa
    
2. Tex Liveをインストールします。

    sudo apt-get install texlive-lang-cjk

3. TexファイルをコンパイルしたDVIファイルからPNGへのコンバータのインストール  

   sudo apt-get install dvipng

### Texで書いた数式を、画像化する

1. Texの文書ファイルを作成します。  
例) NAND.tex

```
\documentclass{article}
\pagestyle{empty}
\begin{document}
\begin{eqnarray*}
  Y = \overline{AB}
\end{eqnarray*}
\end{document}
```

2. Texファイルのコンパイル。  
Texファイルから、DVIファイルを作成します。

    platex NAND.tex

3. DVIファイルから、PNG画像への変換  

     dvipng -q -D 144 -T tight -o NAND.png NAND.dvi

4. 画像の公開。
[GitHub Pages](https://pages.github.com/)で公開し、Wikiページから参照する。

### スクリプトによる自動化

Texファイルを作成して、コンパイル、PNG変換とやるのは面倒なので、Texの数式部分だけを読み込んで、画像を生成するスクリプトを作成しました。

https://github.com/horie-t/DigitalDesignAndComputerArchitecture-Ans/blob/master/scripts/eqn2png.sh

## 蛇足

### GitHubでの数式のMarkdownのサポートについて

GitHubでは、ユーザーからの要望はあっても、数式のMarkdownがサポートされる事はなさそうです。

[Rendering math equations?](https://github.com/github/markup/issues/897) で、Closedにして、Lockまでしているから、本気でやる気はないみたい。

[GitLabではサポートされている](https://docs.gitlab.com/ee/user/markdown.html#math)ので、GitHubが人気がなくなって落ち目になったらサポートされるかも。(今はGitLabの方が勢いがあるのかな)

### MathML

ブラウザで数式表示の規格と言えばMathMLです。GitHub Pagesで、MathMLを含むHTMLページを作成すればいいのですが、HTMLファイルを書くのが面倒です。

しかも、古くから規格は存在すれど、なかなかサポートはされない状態でした。
[FirefoxとSafariがサポート](https://developer.mozilla.org/ja/docs/Web/MathML)しているくらい。

Chromeは[断念している](http://blog.cas-ub.com/?p=6495)ようです。

それに、MathMLは、[人が読めるものではない](https://ja.wikipedia.org/wiki/Mathematical_Markup_Language)です。

これは、MathMLの欠点と言うより、XMLが持っている本質的な欠点によるものです。

### MathJax

MathMLの代わりに[MathJax](https://ja.wikipedia.org/wiki/MathJax)を使って、GitHub PagesでHTMLページを作成すればいいです。でも、HTMLファイルを書くのが(ry

### 結論???

GitLabに移行するのが、楽???