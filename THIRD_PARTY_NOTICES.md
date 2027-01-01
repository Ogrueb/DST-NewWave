# Third-party software in DST NewWave

DST NewWave includes the software below. Each part keeps its own licence; the full licence texts are
installed with the game (Windows: the `licences` folder; Linux: beside the program and in the
AppImage's `usr/share/doc`).

| Component | Version | Licence | Used for | Where |
|---|---|---|---|---|
| [SDL](https://libsdl.org) | 3.4.2 (Windows), 3.4.8 (Linux) | zlib | window, input, timer, folder dialog | `SDL3.dll`, `lib/libSDL3.so.0` |
| [DXVK](https://github.com/doitsujin/dxvk) | 3.1.1, with two patches (below) | zlib | Direct3D 8/9 on Vulkan (64-bit Windows and Linux) | `d3d8.dll`, `d3d9.dll`, `lib/libdxvk_d3d8.so.0`, `lib/libdxvk_d3d9.so.0` |
| [OpenAL Soft](https://github.com/kcat/openal-soft) | 1.24.3, unmodified | GNU LGPL 2 | sound output | `OpenAL32.dll` (upstream binary), `lib/libopenal.so.1` |
| [FFmpeg](https://ffmpeg.org) | 7.1.2, unmodified, Linux only | GNU LGPL 2.1 or later | decoding the original WMA music | `lib/libavformat.so.61`, `lib/libavcodec.so.61`, `lib/libavutil.so.59` |
| [libogg](https://xiph.org/ogg/) / [libvorbis](https://xiph.org/vorbis/) | 1.3.5 / 1.3.7 | BSD 3-clause | the Windows installer's music converter (`dst_musicconv.exe`) | inside the converter |
| [stb_vorbis](https://github.com/nothings/stb) | | MIT or public domain | playing Ogg music and sounds | inside the game program |
| [stb_truetype](https://github.com/nothings/stb) | | MIT or public domain | text at any size (Linux) | inside the game program |
| [Rust](https://github.com/rust-lang/rust) `core` and `compiler_builtins` | 1.97.0, unmodified | MIT ([text below](#rusts-library)) | parts of the Rust language's own library | inside the game program |
| [Liberation Sans](https://github.com/liberationfonts/liberation-fonts) | 2.1.5, unmodified | SIL Open Font Licence 1.1 | the options window's and the game's text | inside the program; `fonts/LiberationSans-Regular.ttf` on Linux |

## Backdrop pictures

The backdrop pictures included with the game come from wallpapers whose authors could not be traced;
they were cropped and tinted for the game. No licence is claimed for them. If you are the author of
one and want it credited or removed, please [open an issue](../../issues).

## Rust's library

The game is written in Rust, so parts of Rust's own library are compiled into it. The core library is
copyright (c) The Rust Project Developers, offered under MIT or Apache 2.0 and used here under MIT.
`compiler_builtins` is under MIT and, for the parts taken from LLVM's compiler-rt after January 2019,
Apache 2.0 with the LLVM exception; copyright (c) 2009-2016 by the contributors listed in compiler-rt's
CREDITS.TXT, (c) 2018 Jorge Aparicio and (c) 2005-2020 Rich Felker, et al.

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

The core library's tables of Unicode character data are under this licence:

```
UNICODE LICENSE V3

COPYRIGHT AND PERMISSION NOTICE

Copyright (c) 1991-2024 Unicode, Inc.

NOTICE TO USER: Carefully read the following legal agreement. BY
DOWNLOADING, INSTALLING, COPYING OR OTHERWISE USING DATA FILES, AND/OR
SOFTWARE, YOU UNEQUIVOCALLY ACCEPT, AND AGREE TO BE BOUND BY, ALL OF THE
TERMS AND CONDITIONS OF THIS AGREEMENT. IF YOU DO NOT AGREE, DO NOT
DOWNLOAD, INSTALL, COPY, DISTRIBUTE OR USE THE DATA FILES OR SOFTWARE.

Permission is hereby granted, free of charge, to any person obtaining a
copy of data files and any associated documentation (the "Data Files") or
software and any associated documentation (the "Software") to deal in the
Data Files or Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, and/or sell
copies of the Data Files or Software, and to permit persons to whom the
Data Files or Software are furnished to do so, provided that either (a)
this copyright and permission notice appear with all copies of the Data
Files or Software, or (b) this copyright and permission notice appear in
associated Documentation.

THE DATA FILES AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY
KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF
THIRD PARTY RIGHTS.

IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED IN THIS NOTICE
BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR CONSEQUENTIAL DAMAGES,
OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS,
WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION,
ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THE DATA
FILES OR SOFTWARE.

Except as contained in this notice, the name of a copyright holder shall
not be used in advertising or otherwise to promote the sale, use or other
dealings in these Data Files or Software without prior written
authorization of the copyright holder.
```

## Source of the LGPL libraries

OpenAL Soft and FFmpeg are separate shared libraries that the game loads at run time. You may replace
them with your own builds of the same libraries (same file names and interfaces), for example a
modified version. Their corresponding source, unmodified upstream in both cases, is in this
repository's [`third-party-source/`](third-party-source/) folder, with SHA-256 hashes:

- **OpenAL Soft 1.24.3**: `openal-soft-1.24.3.tar.bz2`; upstream https://github.com/kcat/openal-soft, tag `1.24.3`
- **FFmpeg 7.1.2**: `ffmpeg-n7.1.2.tar.xz`; upstream https://github.com/FFmpeg/FFmpeg, tag `n7.1.2` (also https://ffmpeg.org/releases/),
  configured with
  `--disable-everything --enable-decoder=wmav2 --enable-demuxer=asf --enable-protocol=file
  --enable-shared --disable-static --disable-programs --disable-doc --disable-x86asm
  --disable-autodetect --disable-network --disable-swscale --disable-swresample --disable-postproc
  --disable-avfilter --disable-avdevice`

This software uses code of FFmpeg (https://ffmpeg.org) licensed under the LGPLv2.1.

## DXVK patches

DXVK is built from its `v3.1.1` tag with two small patches, published in this repository under
[`dxvk-patches/`](dxvk-patches/):

- `0002-d3d9-ff-tweening-without-blendweight.patch`: vertex tweening in the fixed-function pipeline
  when the vertex declaration has no blend weight (animated models).
- `0003-d3d9-swvp-typed-output-buffer.patch`: the `ProcessVertices` output buffer on drivers that
  use a typed buffer view (Nvidia, Intel, lavapipe).

The numbers continue the project's own series; patch 0001 was only for a 32-bit Linux build and is
not used in any release.
