# Windows CUDA wheels for gsplat

Unofficial, prebuilt Windows x86-64 wheels for [gsplat](https://github.com/nerfstudio-project/gsplat), built against specific CPython and PyTorch/CUDA combinations. Useful for ComfyUI and other Windows applications that cannot compile the CUDA extension locally.

> **Unofficial builds:** maintained by Enndee, not by the upstream gsplat maintainers. Upstream gsplat and its PyPI package remain authoritative.

## Available slim wheels

All wheels use **CUDA 13.0 PyTorch (`cu130`)** and are compiled for **`sm_75` SASS + `compute_75` PTX**. They run natively on Turing (GeForce RTX 20-series) and use NVIDIA driver PTX JIT on Ampere/Ada/Hopper/Blackwell and later GPUs. A recent NVIDIA driver is required. The first launch on a newer architecture can take longer while the driver JITs and caches kernels.

`BUILD_EXPERIMENTAL=0`: the core `gsplat.csrc` extension is included; the separate experimental inference extension is not.

| Python | PyTorch build | Wheel asset | Size | SHA-256 |
|---|---|---|---:|---|
| 3.12 | 2.12.1+cu130 | [`gsplat-1.5.3+cu130torch2.12.1-cp312-cp312-win_amd64.whl`](https://github.com/Enndee/Gsplat_Windows_Wheels/releases/download/Wheel/gsplat-1.5.3%2Bcu130torch2.12.1-cp312-cp312-win_amd64.whl) | 109,898,230 B | `D8EB81D114EEB97BF4D3FC7D086045D8B8D090FDEE4D49006CF523229295C192` |
| 3.12 | 2.14.1+cu130 | [`gsplat-1.5.3+cu130torch2.14.1-cp312-cp312-win_amd64.whl`](https://github.com/Enndee/Gsplat_Windows_Wheels/releases/download/Wheel/gsplat-1.5.3%2Bcu130torch2.14.1-cp312-cp312-win_amd64.whl) | 109,896,266 B | `41E928CE1305457A111D19DF0228592FF3A200BC32A10DBCD2535E1FB7BCDE09` |
| 3.13 | 2.12.1+cu130 | [`gsplat-1.5.3+cu130torch2.12.1-cp313-cp313-win_amd64.whl`](https://github.com/Enndee/Gsplat_Windows_Wheels/releases/download/Wheel/gsplat-1.5.3%2Bcu130torch2.12.1-cp313-cp313-win_amd64.whl) | 109,898,101 B | `FD2F7531E655B48807547B13C64BD4243A6F410B6EC88C30D4044EAFD844E89C` |
| 3.13 | 2.14.1+cu130 | [`gsplat-1.5.3+cu130torch2.14.1-cp313-cp313-win_amd64.whl`](https://github.com/Enndee/Gsplat_Windows_Wheels/releases/download/Wheel/gsplat-1.5.3%2Bcu130torch2.14.1-cp313-cp313-win_amd64.whl) | 109,896,135 B | `0ECC6FDBF2EB3FFAAB9BB50AD8E5EAE331DAA4A68493FDC9965365E689594F32` |

Each combination was built with its target interpreter/PyTorch, checked for `sm_75` SASS and PTX sections, installed to an isolated target directory, and smoke-tested with forward/backward rasterization on an RTX 5090. Release assets are hosted at [GitHub Releases](https://github.com/Enndee/Gsplat_Windows_Wheels/releases/tag/Wheel).

## Install

Install PyTorch **first**, matching the wheel exactly. Download the matching wheel from the table and install it with the same Python executable used by your application:

```powershell
& 'C:\path\to\your\python.exe' -m pip install 'C:\path\to\gsplat-1.5.3+cu130torch2.14.1-cp313-cp313-win_amd64.whl'
```

For PyTorch, use the [official PyTorch CUDA 13.0 wheel index](https://download.pytorch.org/whl/cu130). Example for Python 3.13 / torch 2.14.1:

```powershell
& 'C:\path\to\python.exe' -m pip install torch==2.14.1 --index-url https://download.pytorch.org/whl/cu130
& 'C:\path\to\python.exe' -m pip install 'C:\path\to\gsplat-1.5.3+cu130torch2.14.1-cp313-cp313-win_amd64.whl'
```

The `cp312`/`cp313` tag must match CPython. Do **not** use a wheel built for another PyTorch version: PyTorch's C++ extension ABI is not stable across versions. The `+cu130torch...` local version label documents the tested PyTorch/CUDA build.

## Integrity

Verify a downloaded file before installing:

```powershell
Get-FileHash .\gsplat-1.5.3+cu130torch2.14.1-cp313-cp313-win_amd64.whl -Algorithm SHA256
```

Compare against the SHA-256 in the table above.

## Hugging Face mirror

A Hugging Face mirror is **not published yet**. GitHub Release assets are the current download source. The Hugging Face credential available to the maintainer at publication time was read-only, so it could not create or upload a mirror. The mirror URL will be added here once available.

## Build provenance and upstream work

- Built from gsplat 1.5.3 on Windows 11, CUDA Toolkit 13.3, VS2022 Build Tools / MSVC 14.44.
- RTX 5090 (sm_120) used for build and runtime smoke tests; shipped PTX supports driver JIT on sm_75 and newer GPUs.
- CUDA 13/MSVC portability fixes and the build guide were submitted upstream in [nerfstudio-project/gsplat#1085](https://github.com/nerfstudio-project/gsplat/pull/1085).
- Upstream gsplat is Apache-2.0; see upstream and bundled dependency license files.