# FFmpeg N-123852-g7fd2be97b9-20261218

- 同梱しているファイル: ffmpeg.exe、ffprobe.exe、avcodec-62.dll、avdevice-62.dll、avfilter-11.dll、avformat-62.dll、avutil-60.dll、swresample-6.dll、swscale-9.dll
- ビルド: https://github.com/BtbN/FFmpeg-Builds のスクリプトから zvbi を外して当社でビルドした win64 LGPL 共有ライブラリ版（`win64-lgpl-shared`）。スクリプトは https://github.com/rpa-s/FFmpeg-Builds のコミット 645be906b2d7456a8646f186e99f5c740662b8d3、ビルドは GitHub Actions の run 50290025857。`ffmpeg -version` は `N-123852-g7fd2be97b9-20261218`
- ライセンス: FFmpeg は GNU Lesser General Public License version 3（`--enable-version3`）。このビルドには GNU General Public License version 2 以降の FFTW が組み込まれているため、ビルドしたファイルは GNU General Public License version 3 に基づいて配布しています。組み込まれている各ライブラリのライセンスは、各ソースに含まれるライセンスファイルを参照してください
- リリース: https://github.com/rpa-s/oss-sources/releases/tag/ffmpeg-N-123852-g7fd2be97b9-20261218

## ビルドに使われたスクリプト

このビルドは、https://github.com/rpa-s/FFmpeg-Builds のコミット 645be906b2d7456a8646f186e99f5c740662b8d3 のスクリプトで作られています。このコミットは、BtbN/FFmpeg-Builds のコミット 355b3973a084fb86969c32c00e64dd978d0ce405（2026-04-06）に、zvbi を外す変更などを加えた 1 コミットです。ビルドの手順・設定・適用されたパッチ（`patches/`）は `FFmpeg-Builds-645be906b2d7.tar.xz` に含まれています。下の表は、そのスクリプト（`scripts.d/`）のうち `win64-lgpl-shared` で使われるもので、スクリプトに書かれたコミット（またはタグ）のソースです。

| 名前 | 取得元 | コミット | 添付ファイル | 一緒に含めたソース |
|---|---|---|---|---|
| FFmpeg | https://github.com/FFmpeg/FFmpeg.git | 7fd2be97b95cf2b1690b5c0881e791a2bfe9d785 | FFmpeg-7fd2be97b95c.tar.xz |  |
| FFmpeg-Builds | https://github.com/rpa-s/FFmpeg-Builds.git | 645be906b2d7456a8646f186e99f5c740662b8d3 | FFmpeg-Builds-645be906b2d7.tar.xz |  |
| mingw-std-threads | https://github.com/meganz/mingw-std-threads.git | c931bac289dd431f1dd30fc4a5d1a7be36668073 | mingw-std-threads-c931bac289dd.tar.xz |  |
| mingw-w64 | https://git.code.sf.net/p/mingw-w64/mingw-w64.git | 59cd5ce805b12cdefced08ce567d3518c6053b40 | mingw-w64-59cd5ce805b1.tar.xz |  |
| libiconv | https://git.savannah.gnu.org/git/libiconv.git | a8850dc314a906b7bbe49a7c60424c7b10f57236 | libiconv-a8850dc314a9.tar.xz | `gnulib`: https://github.com/coreutils/gnulib.git 4e11e3d07a79 |
| zlib | https://github.com/madler/zlib.git | 09a1572aa624e5ddb6c075dc013880de70b1b9b9 | zlib-09a1572aa624.tar.xz |  |
| fftw3 | https://github.com/FFTW/fftw3.git | 6c8f5c3e620ebc38262cd80ca6f65e9f85783d9e | fftw3-6c8f5c3e620e.tar.xz |  |
| fribidi | https://github.com/fribidi/fribidi.git | b28f43bd3e8e31a5967830f721bab218c1aa114c | fribidi-b28f43bd3e8e.tar.xz |  |
| gmp | https://github.com/BtbN/gmplib.git | 9994908f090c694f8a152d660dc6852e0c48557a | gmp-9994908f090c.tar.xz |  |
| libogg | https://github.com/xiph/ogg.git | 06a5e0262cdc28aa4ae6797627a783b5010440f0 | libogg-06a5e0262cdc.tar.xz |  |
| libxml2 | https://github.com/GNOME/libxml2.git | 8f5f02ba295a20dfc5ddd8de03894918c5870ec8 | libxml2-8f5f02ba295a.tar.xz |  |
| openssl | https://github.com/openssl/openssl.git | 67b5686b4419b4cb8caa502711c41815f5279751（openssl-3.5.5） | openssl-67b5686b4419.tar.xz | サブモジュールすべて |
| xz | https://github.com/tukaani-project/xz.git | bfc5f12a84a2a9df774ed16cd6eb58fd5ab24646 | xz-bfc5f12a84a2.tar.xz |  |
| freetype | https://gitlab.freedesktop.org/freetype/freetype.git | 264b5fbf5b912b39f98d038bf75d39be0a73f21b | freetype-264b5fbf5b91.tar.xz |  |
| fontconfig | https://gitlab.freedesktop.org/fontconfig/fontconfig.git | bf0ff2ce21f45596d078f3a9573abc9d9453d1e0 | fontconfig-bf0ff2ce21f4.tar.xz |  |
| harfbuzz | https://github.com/harfbuzz/harfbuzz.git | 5fc1d612f9327fe550d0f10efd2bbaf4cd8ebeeb | harfbuzz-5fc1d612f932.tar.xz |  |
| libsamplerate | https://github.com/libsndfile/libsamplerate.git | 2ccde9568cca73c7b32c97fefca2e418c16ae5e3 | libsamplerate-2ccde9568cca.tar.xz |  |
| libudfread | https://code.videolan.org/videolan/libudfread.git | 139a2194525f2745b98a98e4d8fa627d07440176 | libudfread-139a2194525f.tar.xz |  |
| libunibreak | https://github.com/adah1972/libunibreak.git | e8760630e8b73cf0187fc781383c2be136aa462d | libunibreak-e8760630e8b7.tar.xz |  |
| libvorbis | https://github.com/xiph/vorbis.git | 8de7001691d9177e30ff16a98b37b1e6fd15f7af | libvorbis-8de7001691d9.tar.xz |  |
| OpenCL-Headers | https://github.com/KhronosGroup/OpenCL-Headers.git | e55138572c81dce15ffe402bd1142d9652ec5cb5 | OpenCL-Headers-e55138572c81.tar.xz |  |
| OpenCL-ICD-Loader | https://github.com/KhronosGroup/OpenCL-ICD-Loader.git | b1c57534df7ac82519b04606f51b71fb5d4053c3 | OpenCL-ICD-Loader-b1c57534df7a.tar.xz |  |
| vmaf | https://github.com/Netflix/vmaf.git | 7e16db0a2ccdd8547680b9ed0b3e52691e8ecee7 | vmaf-7e16db0a2ccd.tar.xz |  |
| Vulkan-Headers | https://github.com/KhronosGroup/Vulkan-Headers.git | 29184b98984f6169a5e83e97557a77cff1e5b0ca（v1.4.346） | Vulkan-Headers-29184b98984f.tar.xz |  |
| Vulkan-Shim-Loader | https://github.com/BtbN/Vulkan-Shim-Loader.git | 65b3936528cd92eb4ea3de485d03f858a3850484 | Vulkan-Shim-Loader-65b3936528cd.tar.xz |  |
| SPIRV-Cross | https://github.com/KhronosGroup/SPIRV-Cross.git | 4d4b79bd7b69b07fabdeb06f849334ba79ea7cee | SPIRV-Cross-4d4b79bd7b69.tar.xz |  |
| SPIRV-Headers | https://github.com/KhronosGroup/SPIRV-Headers.git | 00898b201b4153d7198c3e0134dbf953c83bbfd7 | SPIRV-Headers-00898b201b41.tar.xz |  |
| AMF | https://github.com/GPUOpen-LibrariesAndSDKs/AMF.git | d0b3e6dd544a5f207bb6a12a1ecb98532491176a | AMF-d0b3e6dd544a.tar.xz |  |
| aom | https://aomedia.googlesource.com/aom | 399a9541cdda09e6217498e6b0476bcd62fddb79 | aom-399a9541cdda.tar.xz |  |
| libpng | https://github.com/glennrp/libpng.git | 28cb99fe65f09e79703ac2c3008649e14c7b0844 | libpng-28cb99fe65f0.tar.xz |  |
| aribb24 | https://github.com/nkoriyama/aribb24.git | 5e9be272f96e00f15a2f3c5f8ba7e124862aec38 | aribb24-5e9be272f96e.tar.xz |  |
| chromaprint | https://github.com/acoustid/chromaprint.git | 6b13ce3a81ae931e7477c4856a86bece99157cd8 | chromaprint-6b13ce3a81ae.tar.xz |  |
| dav1d | https://code.videolan.org/videolan/dav1d.git | 594d1601ff5a83b565a75cb96eff37db6de82ffa | dav1d-594d1601ff5a.tar.xz |  |
| nv-codec-headers | https://github.com/FFmpeg/nv-codec-headers.git | 33a9ede8d9914299d9262539c576a15bd0a19621 | nv-codec-headers-33a9ede8d991.tar.xz | `sdk-12.0`: https://github.com/FFmpeg/nv-codec-headers.git fe32761e7a8b<br>`sdk-12.1`: https://github.com/FFmpeg/nv-codec-headers.git bafcf66bf6f9<br>`sdk-12.2`: https://github.com/FFmpeg/nv-codec-headers.git f8339c06648f |
| game-music-emu | https://github.com/libgme/game-music-emu.git | a034a917c80b2a206c8eaecaa1898605b4a639c1 | game-music-emu-a034a917c80b.tar.xz |  |
| kvazaar | https://github.com/ultravideo/kvazaar.git | c5bab996d340ffd78943a6456f981278bc7474d5 | kvazaar-c5bab996d340.tar.xz |  |
| LCEVCdec | https://github.com/v-novaltd/LCEVCdec.git | 655f029d0008f00da9c976567ea159437aa86a36 | LCEVCdec-655f029d0008.tar.xz |  |
| libaribcaption | https://github.com/xqq/libaribcaption.git | 27cf3cab26084d636905335d92c375ecbc3633ea | libaribcaption-27cf3cab2608.tar.xz |  |
| libass | https://github.com/libass/libass.git | fadc390583f24eb5cf98f16925fd3adee50bca88 | libass-fadc390583f2.tar.xz |  |
| libbluray | https://code.videolan.org/videolan/libbluray.git | 4dfb9b0123b006ce5d66592dc8058f61e5c0cdc8 | libbluray-4dfb9b0123b0.tar.xz |  |
| brotli | https://github.com/google/brotli.git | 408457d9c5d2ae8a0b3a4889298bf0bab16089b1 | brotli-408457d9c5d2.tar.xz |  |
| Little-CMS | https://github.com/mm2/Little-CMS.git | e0641b1828d0a1af5ecb1b11fe22f24fceefd4bc | Little-CMS-e0641b1828d0.tar.xz |  |
| libjxl | https://github.com/libjxl/libjxl.git | 58e60a059ea5700628585c4ed785e13480065b65 | libjxl-58e60a059ea5.tar.xz | サブモジュール `third_party/highway` |
| opus | https://github.com/xiph/opus.git | 2d862ea14b233e5a3f3afaf74d96050691af3cd5 | opus-2d862ea14b23.tar.xz |  |
| libplacebo | https://code.videolan.org/videolan/libplacebo.git | 33b5dfada6a84692912e4d41f673f895df79479e | libplacebo-33b5dfada6a8.tar.xz | サブモジュールすべて |
| mbedtls | https://github.com/ARMmbed/mbedtls.git | e185d7fd85499c8ce5ca2a54f5cf8fe7dbe3f8df（v3.6.5） | mbedtls-e185d7fd8549.tar.xz | サブモジュールすべて |
| librist | https://code.videolan.org/rist/librist.git | 6cb9b99f55076dffb84fe4a31c773aeb2d7e52ca | librist-6cb9b99f5507.tar.xz |  |
| libssh | https://gitlab.com/libssh/libssh-mirror.git | 3154a4ab8d3277d1cabe028cd3c0841e945f6863 | libssh-3154a4ab8d32.tar.xz |  |
| theora | https://github.com/xiph/theora.git | edfba372beb02ff70a1e2797d8cf561c242d0e0b | theora-edfba372beb0.tar.xz |  |
| libvpx | https://chromium.googlesource.com/webm/libvpx | 42d580255a7b842c66f655f035ff3038c0c71d14 | libvpx-42d580255a7b.tar.xz |  |
| libwebp | https://chromium.googlesource.com/webm/libwebp | d25c11493a69cb81452db4f0d4d762a9a2da685e | libwebp-d25c11493a69.tar.xz |  |
| libzmq | https://github.com/zeromq/libzmq.git | 66f512b432e3862bf691cd0a196a1fa80a31c230 | libzmq-66f512b432e3.tar.xz |  |
| lv2 | https://github.com/lv2/lv2.git | c19da82eb31164004e92648c40a52ec7dc428130 | lv2-c19da82eb311.tar.xz |  |
| serd | https://github.com/drobilla/serd.git | 24474530f8acef5c6cdcefa00b0049367e5d3079 | serd-24474530f8ac.tar.xz |  |
| zix | https://github.com/drobilla/zix.git | 12e39bee28be568a38b83863f43e7250fa0fd3f6 | zix-12e39bee28be.tar.xz |  |
| sord | https://github.com/drobilla/sord.git | 5ab719fdae9b6db1204974f749dc64e62d2029af | sord-5ab719fdae9b.tar.xz |  |
| sratom | https://github.com/lv2/sratom.git | 68bd465f0de009d58ae39e89eb029c728e74751f | sratom-68bd465f0de0.tar.xz |  |
| lilv | https://github.com/lv2/lilv.git | 2fd992e28d1032287b656a97566bedb1caed0000 | lilv-2fd992e28d10.tar.xz |  |
| libvpl | https://github.com/intel/libvpl.git | 778a66d6c6537f08eabb91955dbbf1bce3812894 | libvpl-778a66d6c653.tar.xz |  |
| openal-soft | https://github.com/kcat/openal-soft.git | e091b6486e3e779263068389533caa1ba299b641 | openal-soft-e091b6486e3e.tar.xz |  |
| openapv | https://github.com/AcademySoftwareFoundation/openapv.git | 4974f041917b09f01150264f98cda0089dabfc57 | openapv-4974f041917b.tar.xz |  |
| opencore-amr | https://git.code.sf.net/p/opencore-amr/code | 7dba8c32238418ce0b316a852b2224df586ca896 | opencore-amr-7dba8c322384.tar.xz |  |
| openh264 | https://github.com/cisco/openh264.git | cf568c83f71a18778f9a16e344effaf40c11b752 | openh264-cf568c83f71a.tar.xz |  |
| openjpeg | https://github.com/uclouvain/openjpeg.git | d33cbecc148d3affcdf403211fddc2cc5d442379 | openjpeg-d33cbecc148d.tar.xz |  |
| openmpt | https://github.com/OpenMPT/openmpt.git | d2d91049d6bb4cc817965d52278a48293ea488f9 | openmpt-d2d91049d6bb.tar.xz |  |
| rav1e | https://github.com/xiph/rav1e.git | 564ae3b0007ae2b06893fd7166bf88c5a84c5b63 | rav1e-564ae3b0007a.tar.xz |  |
| SDL | https://github.com/libsdl-org/SDL.git | e0307aa05e79284a45a535b3e78728e7c42239cf | SDL-e0307aa05e79.tar.xz |  |
| snappy | https://github.com/google/snappy.git | 6281a07b7e08629884ec93a89fea6e05c62e599c | snappy-6281a07b7e08.tar.xz |  |
| soxr | https://git.code.sf.net/p/soxr/code | 945b592b70470e29f917f4de89b4281fbbd540c0 | soxr-945b592b7047.tar.xz |  |
| srt | https://github.com/Haivision/srt.git | f04c00cdd7a04a0f57b0bd8efb68d934c7d1b4ec | srt-f04c00cdd7a0.tar.xz |  |
| SVT-AV1 | https://gitlab.com/AOMediaCodec/SVT-AV1.git | d0701ba0972df777d36a525d229a948d09a522ba | SVT-AV1-d0701ba0972d.tar.xz |  |
| twolame | https://github.com/njh/twolame.git | 6fced852d4d5cfad58cf9dbe3ea619b08e87d398 | twolame-6fced852d4d5.tar.xz |  |
| uavs3d | https://github.com/uavs3/uavs3d.git | 0e20d2c291853f196c68922a264bcd8471d75b68 | uavs3d-0e20d2c29185.tar.xz |  |
| libva | https://github.com/intel/libva.git | 9b1db46a3a11b6152a4fa2c3b3f1e93da2cb5edf | libva-9b1db46a3a11.tar.xz |  |
| vvenc | https://github.com/fraunhoferhhi/vvenc.git | f4c746c6fe8359e236da42e6fc5985d450c66213 | vvenc-f4c746c6fe83.tar.xz |  |
| whisper.cpp | https://github.com/ggml-org/whisper.cpp.git | dc9611662265870df22a7230b7586176a99c1955 | whisper.cpp-dc9611662265.tar.xz |  |
| zimg | https://github.com/sekrit-twc/zimg.git | bf3f425fc758dc8247924e3ea00afc93afd4ed7d | zimg-bf3f425fc758.tar.xz | サブモジュールすべて |
| shaderc | https://github.com/google/shaderc.git | 42c364eb27982ecfc9e00e384df205730e65b90c | shaderc-42c364eb2798.tar.xz | `third_party/abseil_cpp`: https://github.com/abseil/abseil-cpp.git 1315c900e1dd<br>`third_party/effcee`: https://github.com/google/effcee.git 08da24ec245a<br>`third_party/googletest`: https://github.com/google/googletest.git 1d17ea141d2c<br>`third_party/glslang`: https://github.com/KhronosGroup/glslang.git 09c541ee5b22<br>`third_party/re2`: https://github.com/google/re2.git 4a8cee3dd3c3<br>`third_party/spirv-headers`: https://github.com/KhronosGroup/SPIRV-Headers.git 465055f6c912<br>`third_party/spirv-tools`: https://github.com/KhronosGroup/SPIRV-Tools.git e4bceacf59fd |
| LAME | https://svn.code.sf.net/p/lame/svn/trunk/lame | SVN r6531 | lame-svn-r6531.tar.xz | |
| rav1e の依存クレート | https://crates.io/ | rav1e の `Cargo.lock` に記載の版 | rav1e-564ae3b0007a-crates.tar | `Cargo.lock` と各 `.crate`（crates.io の checksum と一致を確認） |

## 補足

- zvbi（`src/packet-830.c` が GNU General Public License version 2 のみ）は、ほかのライブラリのライセンスと両立しないため、このビルドでは外しています（`--disable-libzvbi`）。
- FFmpeg-Builds のスクリプトのうち、Linux 向けのもの（X11、PulseAudio、libdrm など）と、GPL・nonfree 版だけで使うもの（x264、x265、xvid、davs2、xavs2、AviSynth、frei0r、Rubber Band、vid.stab、DVD 関連、fdk-aac）は、このビルドには含まれないため除いています。
- rav1e のビルドでは `cargo update cc` が実行されます。`cc` はビルド時だけ使うツールで、生成物には含まれません。
- コンパイラー（GCC 15.2.0、crosstool-NG）のランタイムは GCC Runtime Library Exception 3.1 に基づいて組み込まれています。
