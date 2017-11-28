# Vivado Tips

Xilinx社の開発ツールのVivadoのTipsを記載します。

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

