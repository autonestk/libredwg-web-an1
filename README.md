# libredwg-web 0.7.15-an1 — modified LibreDWG WebAssembly build

This repository publishes the **modified source** of the DWG→DXF conversion engine that runs on the separate page
[autonest.co.kr/tools/dwg/](https://autonest.co.kr/tools/dwg/). [AUTONEST MultiViewer](https://autonest.co.kr/en/tools/viewer/)
(Korean: [AUTONEST 멀티뷰어](https://autonest.co.kr/tools/viewer/)), a free browser viewer for DWG/DXF drawings, uses that page to read DWG files.
This repository contains only the engine's modification (patch) and build notes.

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

이 저장소는 별도 페이지 [autonest.co.kr/tools/dwg/](https://autonest.co.kr/tools/dwg/) 에서 돌아가는 DWG→DXF 변환 엔진의
**수정본 소스**를 GPL-3.0-or-later 에 따라 공개합니다. [AUTONEST 멀티뷰어](https://autonest.co.kr/tools/viewer/)(무료 브라우저 도면 뷰어)는 DWG 를 읽을 때 이 페이지를 씁니다.
이 저장소에는 엔진 수정분(patch)과 빌드 메모만 있습니다.
바꾼 것은 위 3가지가 전부이며, 내용은 `libredwg-web-0.7.15-an1.patch`, 빌드 방법은 `BUILD.txt` 에 있습니다.

LibreDWG is free software by the Free Software Foundation; libredwg-web by mlightcad. All original copyright and license notices are retained in the upstream source.

Write-up of the fix: [A 4-byte check that stopped DWG files from opening in a WebAssembly build of LibreDWG](https://dev.to/autonestk/a-4-byte-check-that-stopped-dwg-files-from-opening-in-a-webassembly-build-of-libredwg-2b7g)
