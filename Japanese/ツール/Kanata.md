# dst/ツール/Kanata.md
# はじめに[#d152db15]
* 命令パイプラインの実行の様子を視覚化するツール
* tool/kanata/Kanata.exe が実行ファイル
    * ソース（C#）も同ディレクトリに存在
* 実行の様子はこんな感じ
#ref(./kanata.png,Kanata,70%)

# 使い方 [#d65ef249]
1. /Session/Environment/Dumper/VisualizationDumper の設定を変更し，ダンプを有効に
    * 詳細は[[設定/XMLノードのリファレンス/Session/Environment]] の<Dumper>の項を参照
    * kanata はGZip圧縮されたファイルをそのまま読み込むことが可能
1. シミュレーションを実行
    * ログはコア毎に出力される
1. 出力ファイル（デフォルトではvis.log）をKanata で読み込む
