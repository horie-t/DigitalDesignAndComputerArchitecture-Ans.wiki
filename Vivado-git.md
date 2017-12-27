# Vivadoプロジェクト関連ファイルのGit等のバージョン管理システムへの追加

## プロジェクト再生成用TCLファイル

Vivadoの生成するファイルは、.xprファイルも含め、Git等のバージョン管理ツールで管理する事は推薦されていません。

プロジェクトが完成したら、Vivadoの画面下部のTclコンソール画面で、以下の例のように入力してVivadoプロジェクト生成のTclスクリプトを作成します。ブラケットはそのまま入力します。

    cd [get_property DIRECTORY [current_project]]
    write_project_tcl -force 4-1_Sillyfunction.tcl

これによって生成した、Tclファイルとsrcs配下のsvファイルと、xdcファイルをGitに登録します。
Gitからcheckoutした後は、Tclファイルのあるディレクトリに移動して、vivadoを以下のように起動して、プロジェクトを再生成させます。

    vivado -source 4-1_Sillyfunction.tcl

## ignoreファイルの設定

Gitでソースを管理している場合、以下を.gitignoreファイルに追記します。

```
# Vivado log files
vivado*.jou
vivado*.log
webtalk.jou
webtalk.log
vivado_pid*.str

# Vivado project files
*.cache/
*.hw/
*.ip_user_files/
*.runs/
*.sim/
*.xpr
```
