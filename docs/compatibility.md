# Compatibility and measured results

Single hardware runs, not averages: atlas on 2026-10-21; atlas barrel and Arc A770 on 2026-11-01.
Untested cases are marked.

## Tested stack

| Component | Version |
|---|---|
| Host | atlas: AMD Radeon RX 7900 XTX (gfx1100, 24 GiB), 62 GiB RAM, Linux 7.2.8-cachyos-lto |
| ComfyUI | 0.37.0 (nixpkgs, the then-current `comfyui-rocm`) |
| PyTorch | 2.14.1+rocm7.2, official pytorch.org wheels pinned in `nix/wheels/rocm.json` (torch `e378baf9…`, torchvision `dae5573b…`, torchaudio `239f01c8…`, triton-rocm 3.8.0 `bb278907…`) |
| Python | 3.14.7 |
| Models | Comfy-Org/TRELLIS.2 and Comfy-Org/BiRefNet (revisions and sha256s in `inventory.json`) |
| Blender | 5.2.2 (previews and add-on import) |

ComfyUI ran on loopback with `ROCR_VISIBLE_DEVICES=0` and `HSA_OVERRIDE_GFX_VERSION=11.0.0`.
This card needs both `comfyui-rocm` defaults:

- `HIPBLAS_WORKSPACE_CONFIG=:65536:8` prevents UV unwrap failure (`HIPBLAS_STATUS_ALLOC_FAILED`
  in rocSOLVER's batched getrf).
- `--reserve-vram 3`. Without it, shoe texture decoding (standard, seed 7) exhausted VRAM.
  A ROCm GPU memory access fault killed ComfyUI: `lost`, no resubmission. With reserve, the same
  reference completed (seed 8).

## Generation runs (atlas, full stage unless noted)

Peak VRAM: device-wide samples once per second, desktop included. ComfyUI caches and offloads
models opportunistically; peaks are upper bounds, not requirements. Barrel timing: job creation
to publication or failure.

| Reference | Mode | Profile | Seed | Result | Wall time | Peak VRAM |
|---|---|---|---|---|---|---|
| viking_wolf_rune_axe (shape only; first job after startup) | accessory | standard | 7 | published | 60 s | 18.3 GiB |
| viking_wolf_rune_axe | accessory | standard | 7 | published | 87 s | 18.4 GiB |
| product_shoe | accessory | low-memory | 7 | published | 175 s | 18.5 GiB |
| product_shoe (no VRAM reserve) | accessory | standard | 7 | **backend crashed** (memory access fault) | | |
| product_shoe | accessory | standard | 8 | published | 215 s | 22.9 GiB |
| 3d_character_front_view | human | standard | 11 | published | 157 s | 20.2 GiB |
| funny_dog | animal | standard | 12 | published | 160 s | 21.3 GiB |
| clothing_shirt_flat | garment | standard | 13 | published | 122 s | 21.3 GiB |
| viking_wolf_rune_axe (repeat) | accessory | standard | 14 | published | 82 s | 17.7 GiB |
| viking_wolf_rune_axe (another process held 12 GiB) | accessory | low-memory | 33 | published | 105 s | 23.5 GiB (includes 12 GiB) |
| barrel (llama-swap held about 9 GB) | accessory | standard | 1406856676 | **out of memory** in shape decode; automatic retry | 326 s | not sampled |
| barrel (automatic retry, separate job) | accessory | low-memory | 1406856676 | published | 509 s | not sampled |

Cold and warm timing differ little (first full axe: 87 s, repeat: 82 s). The client attempts
`/free` after a job only when the queue is idle (and cleanup can fail), so a subsequent job may
reload models from the OS page cache after a successful idle cleanup.

## Generation runs (murph, Arc A770, full stage)

Murph, `comfyui-xpu`: ComfyUI 0.37.0, PyTorch 2.14.1+xpu, Python 3.14.7, 15.5 GiB RAM,
Linux 7.2.11-cachyos-lto (checked afterward), A770 (ComfyUI reports 15.1 GiB).
Only `low-memory` accessory jobs from one reference; no `standard` or `high` runs or peak VRAM
samples. Timing: job creation to publication or failure.

| Reference | Backend | Mode | Profile | Seed | Result | Wall time |
|---|---|---|---|---|---|---|
| barrel | production `comfyui.service`, before OpenCL ICD pin | accessory | low-memory | 1123286515 | **failed** in conditioning (`could not create a primitive`); pin fixed it | 8 s |
| barrel | test ComfyUI | accessory | low-memory | 1010229816 | **backend aborted** in remesh | |
| barrel | test ComfyUI, scatter-tracing hook loaded | accessory | low-memory | 1606065079 | published | 1045 s |
| barrel | production `comfyui.service` | accessory | low-memory | 650542645 | published | 788 s |

`remesh_narrow_band_dc` aborted with `ScatterGatherKernels.cpp:233 Assertion idx_dim >= 0 && idx_dim < index_size_`.
Cause unknown; no repeat in two later runs or standalone sphere remesh (resolutions 128 to 768).

## Mesh statistics (`model.glb` unless noted)

| Asset | Vertices | Faces | Parts | Open boundary loops | Non-manifold edges | Flipped UV faces |
|---|---|---|---|---|---|---|
| axe (shape-only `high_detail.glb`) | 2,467,202 | 5,018,126 | 12 | 31,987 | 173,614 | no UVs |
| axe | 143,840 | 198,828 | 23 | 27 | 690 | 49,547 |
| axe (repeat) | 146,895 | 198,892 | 56 | 2 | 513 | 54,290 |
| shoe, low-memory | 75,815 | 93,804 | 84 | 27 | 2,180 | 9,386 |
| shoe, standard | 152,438 | 196,616 | 94 | 33 | 1,700 | 26,585 |
| human | 156,178 | 195,457 | 107 | 45 | 1,925 | 39,260 |
| dog | 167,896 | 194,949 | 94 | 29 | 1,288 | 24,569 |
| shirt (garment) | 198,046 | 187,926 | 14 | 13,118 | 3,719 | 17,220 |
| axe under VRAM pressure, low-memory | 72,834 | 97,247 | 43 | 4 | 393 | 22,256 |
| barrel, atlas retry, low-memory | 67,448 | 100,000 | 15 | 1 | 0 | 26,495 |
| barrel, A770 test ComfyUI | 66,050 | 99,996 | 11 | 0 | 0 | 47,923 |
| barrel, A770 production | 68,024 | 99,998 | 8 | 0 | 0 | 28,956 |

All bundles: `warning`, never `error`; every measured full-stage `model.glb` export is within its
profile face budget (the `high_detail.glb` source mesh bypasses decimation and is exempt).

Cycles previews used the add-on import path (`blender_tools/render_preview.py`), except as noted.

- **Axe, human and dog:** match their references with correctly mapped textures.
- **Shirt:** flat-lay input yielded a flat, speckled shell. Skipping watertight remeshing explains
  the 13k open loops. Not wearable as-is; use a body-derived garment or a worn/mannequin reference.
- **Barrel (A770, production):** matches its reference; Blender glTF import, not add-on import.
- **Flipped UV faces:** TRELLIS's unwrapper mirrors whole UV charts; textures still render correctly. Informational.

## Job control

| Test | Result |
|---|---|
| Runtime doctor and `trellis-workbench doctor` (live `/object_info`) | Runtime doctor: passed local GPU checks. `trellis-workbench doctor`: validated all 24 workflow combinations against live `/object_info`. |
| Cancel a queued job | `dequeued`; only that prompt removed, running prompt continued |
| Cancel the running job | `interrupted` within 3 s; backend stayed up, queue emptied |
| Reconcile after backend crash or restart | mark `lost`; no resubmission |
| VRAM pressure: another process holding 12 GiB, standard profile | deferred before submission (`10.7 GiB free, needs 14.0`), exit code 3, nothing queued |
| VRAM held only by ComfyUI's cache | Idle `/free`, then submit (first live run exposed this; fixed and unit-tested) |
| Same pressure, low-memory | published (see above) |
| OOM → low-memory retry | Atlas, 2026-11-01: `torch.OutOfMemoryError` in shape decode; one low-memory retry published. `--no-oom-fallback` or `TRELLIS_WORKBENCH_NO_OOM_FALLBACK=1` gives typed `oom:` (exit code 4), no retry. VRAM exhaustion can also surface as a fatal memory access fault (the shoe run above), which kills ComfyUI without retry. |

## Profile thresholds

Before submission, check `min_free_vram_gib` against ComfyUI's reported free VRAM.

- **low-memory (8 GiB):** completed with 10.7 GiB free and in the barrel retry under llama-swap pressure.
- **standard (14 GiB):** completed with about 21 GiB free. At about 14.8 GiB it passed preflight
  but ran out of memory in shape decode; 14 GiB is too low if other processes hold VRAM.
- **high:** untested.
