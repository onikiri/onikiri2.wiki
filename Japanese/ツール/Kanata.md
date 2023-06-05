# Kanata.md

後継版の

## はじめに
* 命令パイプラインの実行の様子を視覚化するツール
* 現在は後継版の Konata を使用すると良い
    * https://github.com/shioyadan/Konata

## 使い方 
1. `/Session/Environment/Dumper/VisualizationDumper`の設定を変更し，ダンプを有効に
    * 詳細は[../設定/XMLノードのリファレンス/Session/Environment](../設定/XMLノードのリファレンス/Session/Environment)の`<Dumper>`の項を参照
    * kanata はGZip圧縮されたファイルをそのまま読み込むことが可能
2. シミュレーションを実行
    * ログはコア毎に出力される
3. 出力ファイル（デフォルトではvis.log）をKanata で読み込む
