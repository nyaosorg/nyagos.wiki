2015/01/15 時点で以下の問題を確認した。(https://twitter.com/zetamatta/status/555561301330505728 からのスレッドより）

* [MinGW32 本家](http://www.mingw.org/)で [Lua 5.3](http://www.lua.org/versions.html#5.3) をビルドすると、`LIBGCC_S_DW2-1.DLL` が必要な `lua53.dll` が作成されてしまう。
   * [TDM-GCC MinGW Compiler](http://sourceforge.net/projects/tdm-gcc/)でビルドすると、`kernel32.dll` と `msvcrt.dll` だけに依存する `lua53.dll` が作成できるのを確認した。
   * luabinaries は MingW gcc 4 compiler を使ってビルドしているため、`LIBGCC_S_DW2-1.DLL` が必要としないバイナリが出来るらしい（最新の MingW は 6 なので）
* `lua-5.3.0\` 直下から `mingw32-make.exe mingw` がエラー終了する。
   * `lua-5.3.0\src` 以下からなら `mingw32-make.exe mingw` は正常に動作する。
   * MSYS の `make.exe` ならば `lua-5.3.0\` 直下からでも `make.exe mingw` が正しく動作する。

----

Some problems as below are found on Jan.15,2015

* On building  [Lua 5.3](http://www.lua.org/versions.html#5.3) with [MinGW32 from mingw.org](http://www.mingw.org/), the built `lua53.dll` requires `LIBGCC_S_DW2-1.DLL`.
   * With [TDM-GCC MinGW Compiler](http://sourceforge.net/projects/tdm-gcc/), `lua53.dll` requires only `kernel32.dll` and `msvcrt.dll`.
* When the current working directory is under `lua-5.3.0\`, `mingw32-make.exe mingw` fails.
   * Under `lua-5.3.0\src`, then `mingw32-make.exe mingw` works successfully.
   * `make.exe` on MSYS also works successfully even under `lua-5.3.0\`

