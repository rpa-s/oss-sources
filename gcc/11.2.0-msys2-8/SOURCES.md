# GCC ランタイムライブラリ 11.2.0（MSYS2）

- 同梱しているファイル: libgcc_s_dw2-1.dll、libstdc++-6.dll（MSYS2 の mingw-w64-i686-gcc-libs 11.2.0-8。DLL に `GCC: (Rev8, Built by MSYS2 project) 11.2.0` と記録されています）
- ライセンス: GNU General Public License version 3 と GCC Runtime Library Exception version 3.1
- リリース: https://github.com/rpa-s/oss-sources/releases/tag/gcc-11.2.0-msys2-8

## 添付ファイル

| ファイル | 内容 |
|---|---|
| gcc-11.2.0.tar.xz | GCC 11.2.0 のソース（https://ftp.gnu.org/gnu/gcc/gcc-11.2.0/gcc-11.2.0.tar.xz 。SHA-256: d08edc536b54c372a1010ff6619dd274c0f1603aa49212ba20f7aa2cda36fa8b） |
| gcc-11.2.0.tar.xz.sig | 上記の GNU の署名ファイル |
| msys2-mingw-w64-gcc-11.2.0-8-buildfiles.tar.gz | MSYS2 のビルド定義（PKGBUILD）とパッチ一式。https://github.com/msys2/MINGW-packages の コミット edf2fbbeb87e73cbd3c15bd097b653597e3a59a9 の `mingw-w64-gcc` フォルダ（pkgver=11.2.0、pkgrel=8） |
