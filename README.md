# libredwg-web 0.7.15-an1 — modified LibreDWG WebAssembly build

This repository publishes the **modified source** of the DWG reading engine used by
[AUTONEST MultiViewer](https://autonest.co.kr/en/tools/viewer/) (Korean: [AUTONEST 멀티뷰어](https://autonest.co.kr/tools/viewer/)),
a free viewer that opens DWG/DXF drawings in the browser without installation.

- License: **GPL-3.0-or-later**, same as upstream.
- Base: [@mlightcad/libredwg-web v0.7.15](https://github.com/mlightcad/libredwg-web/tree/v0.7.15) (commit 18588818), which contains the full LibreDWG source.
- Everything we changed is in [`libredwg-web-0.7.15-an1.patch`](libredwg-web-0.7.15-an1.patch).
- How to build: see [`BUILD.txt`](BUILD.txt).

## What was changed (from BUILD.txt)

1. `src/bits.c` `bit_read_H`: accept handles up to 8 bytes (was sizeof(pointer) = 4 on wasm32)
2. `src/bits.c` `bit_read_UMC`: read up to 10 bytes (was 8) so 64-bit handle offsets in the object map parse
3. `src/out_dxf.c`: the DXF "999" comment says "LibreDWG 0.13.3.7825.246_0c9ab+an1" to mark the modified build

Why: DWG files whose object handles are longer than 4 bytes could not be read in the browser build.

## Same files on our site

- Modified source: https://autonest.co.kr/tools/vendor/libredwg-web-0.7.15-an1/source/
- Original source copy: https://autonest.co.kr/tools/vendor/libredwg-web-0.7.15/source/

## 한국어

이 저장소는 [AUTONEST 멀티뷰어](https://autonest.co.kr/tools/viewer/)(설치 없이 브라우저에서 DWG·DXF 를 여는 무료 뷰어)가 쓰는
DWG 읽기 엔진의 **수정본 소스**를 GPL-3.0-or-later 에 따라 공개합니다.
바꾼 것은 위 3가지가 전부이며, 내용은 `libredwg-web-0.7.15-an1.patch`, 빌드 방법은 `BUILD.txt` 에 있습니다.

LibreDWG is free software by the Free Software Foundation; libredwg-web by mlightcad. All original copyright and license notices are retained in the upstream source.
