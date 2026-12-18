# oss-sources

EzRobot と EzRobot の拡張機能に同梱しているオープンソースソフトウェアのうち、ライセンス（GPL・LGPL・MPL）の条件としてソースコードの提供が必要なものについて、同梱している版のソースコードを公開しています。

ソースコードは、各リリースの添付ファイル（Assets）からダウンロードしてください。

| ソフトウェア | 同梱しているファイル | 版 | ライセンス | ソースコード |
|---|---|---|---|---|
| FFmpeg と、このビルドに組み込まれているライブラリ | ffmpeg.exe、ffprobe.exe、avcodec-62.dll ほか | N-123852-g7fd2be97b9-20260406（BtbN/FFmpeg-Builds の win64 LGPL 共有ライブラリ版） | LGPL v3 ほか（ライブラリごとのライセンスは各ソースに同梱） | [ffmpeg-N-123852-g7fd2be97b9-20260406](https://github.com/rpa-s/oss-sources/releases/tag/ffmpeg-N-123852-g7fd2be97b9-20260406) |
| geckodriver | geckodriver.exe | 0.26.0（e9783a644016） | MPL 2.0 | [geckodriver-0.26.0](https://github.com/rpa-s/oss-sources/releases/tag/geckodriver-0.26.0) |
| GCC ランタイムライブラリ（libgcc・libstdc++） | libgcc_s_dw2-1.dll、libstdc++-6.dll | 11.2.0（MSYS2 mingw-w64-i686-gcc-libs 11.2.0-8） | GPL v3 と GCC Runtime Library Exception 3.1 | [gcc-11.2.0-msys2-8](https://github.com/rpa-s/oss-sources/releases/tag/gcc-11.2.0-msys2-8) |
| iTextSharp | iTextSharp.dll | 4.1.6（NuGet: iTextSharp-LGPL 4.1.6） | MPL 1.1 / LGPL v2 以降 | [itextsharp-4.1.6](https://github.com/rpa-s/oss-sources/releases/tag/itextsharp-4.1.6) |

- ソースコードは、各プロジェクトの公開場所から、同梱している版を取得したものです。内容は変更していません。
- 同梱しているバイナリは、各プロジェクト・配布元がビルドしたものです（FFmpeg は BtbN/FFmpeg-Builds、GCC ランタイムは MSYS2、iTextSharp は NuGet パッケージ、geckodriver は Mozilla）。当社が加えた変更はコード署名だけです。
- 取得元のリポジトリとコミットは、各フォルダの `SOURCES.md` に記載しています。
- 同梱しているオープンソースソフトウェアの一覧・著作権表示・ライセンスは、EzRobot の「ライセンス情報」画面で確認できます。

## English

This repository provides the source code of the open source software bundled with EzRobot and its extensions, where the license (GPL, LGPL or MPL) requires the source code to be made available. Download the source archives from the assets of each release listed above. The sources are unmodified copies of the exact versions we distribute; see `SOURCES.md` in each folder for the upstream repositories and commits.
