# Assumptions

Elona foobar hold string in UTF-8 except for `boost::filesystem::filepath` on Windows.

However, we will implement conversion from cp932 (a.k.a. Shift-JIS) to UTF-8 since Elona is mainly played on Japanese Windows.

For file IO, Elona foobar uses UTF-8 without BOM. There are some exceptions:

- Some text files
  - input: UTF-8 without BOM/with BOM
  - output: UTF-8 without BOM.


# Windows

Encoding of filepath is UTF-16.

## Foobar -> Legacy C API(like Lua)
UTF-16 -> cp932

## Foobar -> SDL2 library
UTF-16 -> UTF-8

## Boost -> Foobar
UTF-16 -> UTF-16 or UTF-8

In Foobar's source code, use UTF-16 for `boost::filesystem::filepath`; UTF-8 for `std::string` or `char*`.

Note: On Japanese Windows, `Boost.Filesystem.Path` regards `char*` as cp932. Thus, DO NOT call constructor of `boost::filesystem::path` directly or concatenate `boost::filesystem::path` with `char*` directly because we use UTF-8 for `std::string` and `char*`. You need call functions that convert encoding properly.


# macOS or other Unix OS

Encoding of filepath is UTF-8.

