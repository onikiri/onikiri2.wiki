# dst/仕様/ライブラリ/boost.md
# アーカイブの展開 
## VisualStudio 
* project\msvc\onikiri2\ExtractBoost.bat 内にて，lib\win32\tar32\tar32_2\minitar.exe (tar32.dll) を使用して展開
    * 呼び出している場所は，プロジェクトのプロパティ->ビルドイベント->ビルド前のイベント

## GCC 
* project/gcc/boost/Makefile 内で，tar を用いて展開

# boost の更新 
* 修正する必要があるファイル
    * project\msvc\onikiri2\ExtractBoost.bat
    * project\msvc\onikiri2\onikiri2.vcxproj.filters
    * project\msvc\onikiri2\onikiri2.vcxproj
        * エディタで開いて，boost_1_39_0 等になっている部分を置換すれば大体OK
        * boost 内の .cpp ファイルは pch ファイルを強制 include するようにしてあるので注意．
    * project/gcc/boost/Makefile 
    * project/gcc/onikiri2/MakeCfg.xml
