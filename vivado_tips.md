# Vivado Tips

Xilinx社の開発ツールのVivadoのTipsを記載します。

## [Vivado ユーザー・ガイド](https://japan.xilinx.com/products/design-tools/vivado.html?resultsTablePreSelect=documenttype:User%20Guides#documentation)

Tips云々の前に、せめて、日本語訳のあるものぐらいは、目を通しておくべきなのかも。

## プロジェクト名を指定して、Vivadoを起動する

プロジェクト・ファイルを引数にVivadoを起動します。

    例)
    $ vivado foo.xpr

## プロジェクト再生成用のスクリプトを生成させる

Vivadoのプロジェクト・ディレクトリの内容はGit等のバージョン管理システムで管理する事は推薦されていません。
プロジェクト再生成用のスクリプトを生成して、これをリポジトリで管理する事が推奨されています。

VivadoのGUI画面のTcl Console画面で、write_project_tclコマンドを実行します。

    例)
    write_project_tcl -force bar.tcl
    補足: Vivadoのxprファイルが存在するディレクトリに出力したい場合は、
    以下のようにディレクトリを移動するのが便利
    cd [get_property DIRECTORY [current_project]]

## プロジェクト再生用スクリプトからVivadoプロジェクトを再生成する

Git等のコード・リポジトリからチェックアウトした直後に実行します。

再生成スクリプトを、以下のように指定して実行します。

    例)
    vivado -mode batch -source bar.tcl

## Vivadoのプロジェクトをコマンド・ラインから作成する

プロジェクト作成のウィザードが面倒なので、[create_prj.tcl](https://github.com/horie-t/DigitalDesignAndComputerArchitecture-Ans/blob/master/scripts/create_prj.tcl)と言うTclスクリプトを作成しました。

このスクリプトを、以下のように実行します。

    書式)
    vivado -mode batch -source path/to/scripts/create_prj.tcl -tclargs プロジェクト名 プロジェクト作成ディレクトリ FPGA型番
    例)
    vivado -mode batch -source path/to/scripts/create_prj.tcl -tclargs 4-0_LED_Lighting chap4/4-0_LED_Lighting xc7a100tcsg324-1

2番目の引数が省略された場合は、カレント・ディレクトリになります。

3番目の引数が省略された場合は、xc7a100tcsg324-1になります。(デフォルト値を変えたい場合は、create_prj.tclのset part_name "xc7a100tcsg324-1"を変更してください。)