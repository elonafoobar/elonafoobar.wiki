TODO: translate this page


# 前提

Foobarは内部的にはUTF-8で文字列を保持する。例外はWindows環境でのファイルパス

ただし、これまでElonaが日本語Windows環境(cp932)で遊ばれてきたことを鑑み、cp932との変換機構のみ実装する

ファイルIOは常にUTF-8 BOMなし

セーブデータ、autopick.txt、config.jsonもUTF-8 BOMなし


# Windows

ファイルパスはUTF-16

## Foobar -> Legacy C API(like Lua)
UTF-16 -> cp932

## Foobar -> SDL2 library
UTF-16 -> UTF-8

## Boost -> Foobar
UTF-16 -> UTF-16 or UTF-8

Foobar上でboost::filesystem::pathとして表現される場合はUTF-16、std::stringとして表現される場合はUTF-8。

Boost.Filesystem.Pathはchar(やその配列、std::stringなど)でコンストラクタを呼んだりそれらを連結したりすると、**UTF-8ではなく**システム依存のマルチバイト文字列(ここではcp932)と解釈する。


# macOS or other Unix OS

ファイルパスはUTF-8

