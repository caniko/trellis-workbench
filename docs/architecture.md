# Architecture

## Boundaries

```
reference image (+ optional mask)
  → trellis-workbench CLI / Blender add-on helper   (client host, plain Python, no torch)
      HTTP + /ws, documented ComfyUI routes only
  → ComfyUI 0.44.0 native TRELLIS.2 nodes          (GPU host: ROCm, or XPU on demand)
  → artifacts fetched through /view, validated, published as an immutable bundle
  → Blender add-on imports a verified bundle into the open project; fitting/attachment operators
```

| Process | Owns | Never does |
|---|---|---|
| ComfyUI (systemd `comfyui.service`, loopback) | generation queue, model loading, GPU | write into user asset roots |
| `trellis-workbench` CLI / `serve-addon` helper | journal, submission, reconciliation, cancellation, bundle staging and publication | load torch or models |
| Blender add-on | main-thread scene changes via operators/timers | network, inference, background threads touching `bpy` |

Add-on helper messages and bundle manifests use versioned JSON (`schema.py`), not pickled objects;
the client talks to ComfyUI using ComfyUI's own JSON payloads and multipart uploads. SQLite records
asset id, prompt id, request and events; only ComfyUI queues jobs.

## Decision 1 — one generation implementation: ComfyUI's native TRELLIS.2 nodes

Native TRELLIS.2 landed on 2026-08-22 (PR #14718) and was present by nixpkgs' `comfyui` 0.34.1
(the current flake ships `comfyui` 0.44.0):
`comfy/ldm/trellis2`, `comfy_extras/nodes_trellis2.py`, `nodes_mesh_postprocess.py`, `nodes_save_3d.py`.
Plain PyTorch/SciPy handles sparse convolution (`flexgemm.py`, a `torch.searchsorted` hashmap),
attention, voxel-to-mesh conversion, UV unwrapping and texture/normal/AO baking (UV-space
point-in-triangle rasterization and a torch BVH).

- No native extensions to build: no HIP or SYCL ports of cumesh, flex_gemm, o_voxel, nvdiffrast or nvdiffrec.
- Pure torch baking needs no OpenGL/EGL and avoids headless-GL failures and silent CPU rasterizer fallback.
- AMD and Intel share the generation code path, using different wheels and wrapper defaults.

**Rejected:**
- **visualbruno/ComfyUI-Trellis2, the Aero-Ex GGUF fork, egore's ROCm patches and toastmanAu's guide.**
  Each needs six HIP extension builds (cumesh, flex_gemm, o_voxel, nvdiffrast, nvdiffrec_render,
  custom_rasterizer) pinned to one ROCm/PyTorch pair. None supports Intel; all pull in nvdiffrast and
  nvdiffrec under the non-commercial NVIDIA Source Code License.
- **ATLAS-0321/trellis2-amd.** Reference only; installing it adds a conflicting stack.
- **A "Kijai TRELLIS.2 wrapper".** Kijai authored the native PR; no separate wrapper was assumed or used.
- **Pixal3D.** Shares the template but needs MoGe and a separate model; out of scope.

## Decision 2 — Nix-native runtime on official prebuilt torch, never compiled

Use nixpkgs' `comfyui` (currently 0.44.0) as-is. Replace only torch's stack with official pytorch.org wheels
via `pythonPackagesExtensions` so nixpkgs' `torch.override` still composes.

| Variant | Host | Wheels |
|---|---|---|
| `rocm` | atlas, 7900 XTX | `torch 2.14.1+rocm7.2`, `torchvision 0.29.1+rocm7.2`, `torchaudio 2.11.0+rocm7.2`, `triton-rocm 3.8.0` |
| `xpu` | murph, Arc A770 | `torch 2.14.1+xpu`, `torchvision 0.29.1+xpu`, `torchaudio 2.11.0+xpu`, `triton-xpu 3.8.0`, plus the Intel oneAPI runtime wheels |

**Packaging**
- `nix/torch-bin.nix` patches wheel ELF files on install with `autoPatchelfHook`, like nixpkgs'
  CUDA `torch-bin`. No compilation.
- ROCm wheels bundle HIP/ROCm user space and use the host's `amdgpu` kernel driver.
- XPU uses the host's Level Zero loader and kernel driver (`hardware.graphics`). The `comfyui-xpu`
  wrapper sets `ZE_ENABLE_ALT_DRIVERS` and `OCL_ICD_FILENAMES` (OpenCL, needed by oneDNN) defaults
  via `--set-default` to point at its own intel-compute-runtime. The host driver may need a newer
  libstdc++ than the environment loads, leaving torch with 0 devices.

**Pinning**
- **nix-cache-pin wheel-pins** turns `flake.nix`'s `cache-pin.wheel-pins` declarations into
  `nix/wheels/{rocm,xpu}.json` sidecars pinning versions, files and sha256 hashes.
- Pure-Python dependencies come from nixpkgs (`providedExternally`).
- The `cache-pin-wheel-pins-<name>-coverage` flake checks fail when a sidecar drifts from its
  declaration.

**Upgrading**
1. `nix run .#cache-pin-wheel-pins -- --check-current` lists newer versions, even blocked ones.
2. Edit the constraints, then run `nix run .#cache-pin-wheel-pins` and `nix flake check`.

**Rejected:**
- **Building `pkgsRocm` torch.** Not allowed: uncached at revisions with ComfyUI ≥ 0.37, takes hours
  and exceeds the nix-daemon's 16 GiB build cap.
- **A pip/Ubuntu OCI image.** A second userspace duplicates nixpkgs.
- **Building XPU torch with `intel-llvm`.**
- **Manual wheel lists.** No upgrade path or drift check.

## Decision 3 — exposure to wg-home, on demand where useful

- `systemd-socket-proxyd` forwards the configured proxy socket (`<wgHomeIp>:8190`
  with `FreeBind=true` when the `wg-home` proxy is enabled, or `127.0.0.1:8190`
  when loopback-only) to ComfyUI, which listens only on `127.0.0.1:8188`. The
  firewall opens 8190 on `wg-home` only when the `wg-home` proxy is enabled.
- In `onDemand` mode (used by Canix's Intel XPU desktop host with the `wg-home`
  proxy and a 20-minute idle timeout, and by Canix's `atlas` host on loopback
  `127.0.0.1:8190` with the `wg-home` proxy disabled and a 15-minute idle
  timeout), the first connection starts ComfyUI. The proxy exits after the idle
  timeout and `StopWhenUnneeded` then stops ComfyUI, which releases VRAM.
- ComfyUI has no authentication; when the `wg-home` proxy is enabled, trust is
  limited to `wg-home` members.

**Rejected:**
- **A thething Caddy `*.vpn` site.** It would add a relay hop per backend host for no gain over direct
  wg-home access.
- **An API gateway, Redis, Kubernetes or a separate web frontend.** No demonstrated need.

## Decision 4 — workflows addressed by name, validated against the live schema

- `trellis2.api.json` adapts the TRELLIS.2 branch of the official `3d_pixal3d_trellis2_image_to_model`
  template (workflow-templates 0.11.66 for ComfyUI 0.37.0) to API format with titled nodes.
- `trellis2.presets.toml` maps roles (`seed`, `face_budget`, `mask_source`, …) to
  `{node title, input name}`; link bindings rewire a source node by title.
- `shape` and `full` select outputs, keeping only the nodes those outputs need.
- Every submission and `doctor` checks node types, required and unknown inputs, combo choices
  (including model presence) and numeric bounds against `/object_info`. Stale schemas fail before queuing.

Deliberate changes from the template:
- `pad_factor` is 1.0, as the TRELLIS.2 conditioning node specifies. The template's 1.1 is Pixal3D's value.
- `drop_small_components` is 0, so separate eyes, buttons and claws survive.
- Garments skip UDF remeshing (`mesh_source = "TW Decode Shape"`): unsigned distances would turn
  thin cloth into a two-layer shell.

The browser imports the shipped API JSON as-is; the CLI binds request settings and prunes the graph
to the selected stage before submitting.

## Decision 5 — jobs

**Submission**
- The client chooses the UUID `prompt_id` (which ComfyUI accepts in `POST /prompt`) and journals it
  before submitting. After a lost response or dropped websocket, it reconciles via `/history/{id}`
  and `/queue`, never resubmits.
- The sha256 fingerprint covers the bound workflow, the profile name and a hash of its canonical
  JSON, loaded checkpoint revisions and sha256s (`src/trellis_workbench/model_lock.json`, copied
  from the `inventory.json` model rows), effective OOM policy, backend ComfyUI and PyTorch
  versions, input sha256s, parameters and seed. Changing a revision, profile value or fallback
  policy misses the cache. An unpinned checkpoint name is an error.
- Reconcile matching in-flight jobs. Verify published bundles against their manifests before reuse;
  recompute missing or corrupt outputs.

**Completion**
- The history entry must contain an `execution_success` message or report both
  `status_str == "success"` and `completed: true`. A node-level `executed` event does not establish
  completion.

**Cancellation**
- Remove pending prompts with `POST /queue {"delete": [id]}`.
- Send `POST /interrupt {"prompt_id": id}` instead of a global interrupt. ComfyUI 0.37+ checks the
  current prompt ID before setting its process-wide interrupt flag, but that check is not atomic:
  if the running prompt changes between the queue snapshot and setting the flag, the next job can
  still be interrupted.

**Memory**
- Defer without submitting unless `/system_stats` reports at least `min_free_vram_gib` free for
  the profile. Never evict other apps.
- By default, a recognized out-of-memory failure on a profile other than `low-memory` retries once
  with the explicit `low-memory` profile (int8_convrot, 1024/1024 textures, smaller face budget)
  and records the retry; a second OOM fails. The retry defaults back to the `full` stage and can
  reuse image alpha despite `--ignore-alpha` (use `--no-oom-fallback` when those settings must be
  preserved). A backend crash without prompt history does not retry: while the backend is
  unreachable, following can fail without updating the journal, and reconciliation marks the job
  `lost` only once the backend responds and the prompt is absent from both queue and history (rerun
  `trellis-workbench status <job> --reconcile` after recovery).
- `--no-oom-fallback` disables fallback on the submitted request. When following or resuming a
  saved job, the follower uses the config loaded at startup (`no_oom_fallback = true`) and checks
  that config and `TRELLIS_WORKBENCH_NO_OOM_FALLBACK=1` at OOM time, overriding the saved request.
  When fallback is not selected (for example on `low-memory` or when fallback is disabled), a
  recognized OOM returns a typed `oom:` failure; an attempted fallback can still be `deferred`
  (exit code 3) if free VRAM is below `low-memory`'s preflight threshold.
- After a job, unload models with `/free` only if the queue is idle.

## Decision 6 — bundles

- Stage in `<root>/.staging/<uuid>`, checksum every file and validate the GLB.
- Claim `<root>/<asset_id>/rNNNN` with `renameat2(RENAME_NOREPLACE)`: no overwrites or visible partial bundles.
- `verify()` rejects missing, changed or unlisted files.
- Accept only a plain filename, relative subfolder and type `output`/`temp` from ComfyUI history.

## Decision 7 — Blender

**Import**
- Name the new import collection by asset id and revision. Store the id separately from display names.
- Restore selection, active object, active collection, and mesh Edit or armature
  Pose mode (import from Object Mode otherwise). On failure, remove every new
  datablock.
- Only the glTF importer converts axes (+Y→+Z), as verified by an asymmetric fixture.
- Update into new candidate collections, never replacing artist-edited objects.

**Rigid accessories**
- Fit landmarks with Umeyama, then parent to an object or bone without changing the world matrix.
  Add no weights or Armature modifier.

**Garment path B (preferred)**
- Duplicate selected body faces into a new object; identical topology preserves exact deform weights.
- Add editable Displace (clearance) and Solidify (thickness) modifiers and an Armature modifier
  targeting the existing rig.

**Garment path A (generated garment)**
- Mask shrinkwrap by rest-pose proximity to preserve loose hems. Evaluate with `pose_position = 'REST'`
  and bake into a copy instead of stacking live shrinkwrap on an Armature modifier.
- Transfer deform-bone weights with DataTransfer (`POLYINTERP_NEAREST`, max distance). Normalize
  weights and report unweighted and cross-side vertices.

**Diagnostics**
- Count penetration across temporary inspection poses for diagnostics only.
  Inspection restores the action, but does not restore axis-angle bone
  rotations. Do not run it on rigs that use them.

## Known follow-ups

- **Backend model identity is assumed.** The fingerprint carries revisions and sha256s from
  `model_lock.json`. ComfyUI exposes filenames (`/object_info` choices, `GET /models/{folder}`);
  `/view_metadata/{folder}` returns safetensors `__metadata__`, not a digest. A different file with
  the same name goes undetected. Today, `nix/model-pins.nix` is the provisioning source of HF
  revisions and sha256s, and Canix's `root/modules/services/trellis_workbench.nix` passes
  `resolvedModelPins` to its fetch provider, matching `docs/inventory.json` and the runtime lock.
  `tests/unit/test_model_lock.py` checks both JSON files agree. The follow-up is one table for Nix
  fetches and the client.
- **Backend config is not hashed.** The fingerprint covers ComfyUI and PyTorch versions, not launch
  flags, custom nodes or model paths. TRELLIS is experimental and off the production path. Config
  changes can reuse cache entries until versions change; hash the config alongside model identity.

## Not built (YAGNI, documented)

- **Text-to-image.** Optional; prove image-to-3D on hardware first.
- **A custom ComfyUI metadata node.** `/system_stats` and `/history` already give versions, device
  and the exact prompt.
- **Automatic retopology, quad remeshing and universal rigging.**
- **Multi-view.** Native TRELLIS.2 nodes are single-view; unrelated views are not geometric evidence.
