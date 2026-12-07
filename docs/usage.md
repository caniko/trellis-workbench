# Usage

## Backend (GPU host, NixOS)

Run ComfyUI 0.44.0's native TRELLIS.2 nodes on official PyTorch wheels; never compile torch.
In Canix, use `canix.trellisWorkbench` (`root/modules/services/trellis_workbench.nix`).
Elsewhere on NixOS, import `nixosModules.trellis-workbench`, set
`services.trellisWorkbench.enable = true` (and `gpuVendor = "xpu"` for Intel
when it is not inferred), or use the flake packages directly:
- `packages.x86_64-linux.comfyui-rocm` for AMD.
- `packages.x86_64-linux.comfyui-xpu` for Intel Arc.

**Upgrading torch.** nix-cache-pin wheel-pins pins wheel versions and hashes:

```sh
nix run .#cache-pin-wheel-pins -- --check-current   # pinned / allowed / newest per package
# edit the constraints in flake.nix (cache-pin.wheel-pins.{rocm,xpu}.packages), then:
nix run .#cache-pin-wheel-pins                      # rewrite nix/wheels/{rocm,xpu}.json
nix flake check                                     # coverage checks + tests
```

**One-time, online model bootstrap.** Before fetching DINOv3, accept its license
and enable it on the host: include `"dinov3"` in
`canix.trellisWorkbench.acceptedLicenses` (Canix) or set
`services.trellisWorkbench.acceptDinov3License = true` (standalone module).

On Canix hosts (which disable `services.trellisWorkbench.modelFetch.enable` and
pass `resolvedModelPins` to `services.infernix.modelFetch.jobs`), start the
generated manual fetch units sequentially (pinned repository, revision, size
and sha256; they share `modelsDir` under Infernix's nonblocking exclusive lock,
so starting both together can fail one):

```sh
sudo systemctl start model-fetch-trellis-birefnet \
  && sudo systemctl start model-fetch-trellis2
```

Everything after this runs offline. `services.trellisWorkbench.resolvedModelPins`
is read-only data: on standalone NixOS hosts, the standalone
`nixosModules.trellis-workbench` supplies job specs via
`services.modelFetch.jobs`, not systemd units—either enable
`services.trellisWorkbench.modelFetch.enable` with a fetch provider consuming
`services.modelFetch.jobs` and start that provider's generated unit names, or
provision those pinned files under `modelsDir` yourself.

**GPU self-test with the service's torch:**

```sh
sudo -u comfyui trellis-workbench-runtime-doctor
```

Reports device nodes, ROCm/XPU torch build, GPU name and vendor-specific details, free VRAM, and
GPU results for matmul and TRELLIS sparse primitives (`index_add`, SDPA).

**Exposure.** ComfyUI listens on `127.0.0.1:8188`. When the `wg-home` proxy is
enabled, peers connect to `http://<host wg-home IP>:8190`:
- Canix Intel XPU desktop host: `<host wg-home IP>:8190`, `wg-home` proxy
  enabled, starts on the first request and stops after 20 idle minutes (the
  first request waits for startup);
- `atlas`: Canix disables the `wg-home` proxy and binds the on-demand proxy to
  `127.0.0.1:8190` with a 15-minute idle timeout.

ComfyUI's browser UI is at the same URL and accepts API-format files directly: load
`src/trellis_workbench/workflows/trellis2.api.json`, then choose or upload your image in
**TW Reference** (the shipped file uses a placeholder filename, and CLI stage, profile and mask
bindings are not applied by importing the JSON).

## Client CLI

Home Manager's `programs.trellis-workbench` writes `~/.config/trellis-workbench/config.toml`.
Standalone Home Manager installs default to an empty backend map, so configure a
backend (for a same-host standalone install, set
`programs.trellis-workbench.backends.local = "http://127.0.0.1:8188"` and
`programs.trellis-workbench.defaultBackend = "local"`, or point to the reachable
proxy URL where applicable).
Before generating, accept the DINOv3 license, enable it on the NixOS host
(`canix.trellisWorkbench.acceptedLicenses` containing `"dinov3"` in Canix, or
`services.trellisWorkbench.acceptDinov3License = true` in the standalone
module), and configure the client with
`programs.trellis-workbench.licenseProfile = "mixed"` (Home Manager) or
`license_profile = "mixed"` in a manually managed `config.toml`; otherwise
`submit` refuses to generate under the default `strict-foss` profile.

```sh
trellis-workbench doctor                    # config, backend GPU, node schema, models, all workflow combinations
trellis-workbench workflows validate        # every stage/mode/profile against the live /object_info
trellis-workbench workflows object-info out.json   # record the backend schema

trellis-workbench submit --mode accessory --image helmet.png              # full textured GLB
trellis-workbench submit --mode garment --image coat.png --stage shape    # geometry only
trellis-workbench submit --mode human --image ref.png --mask ref_mask.png --profile low-memory \
    --reference-rights "own photo"
trellis-workbench status                    # recent jobs
trellis-workbench status <job> --watch      # follow / reconcile one job
trellis-workbench cancel <job>              # dequeue or request interruption by prompt ID
trellis-workbench bundle list
trellis-workbench bundle inspect <bundle dir>   # verify checksums, print the manifest
trellis-workbench bench --mode accessory --image ref.png --runs 3 --out bench.jsonl
```

**`cancel` on a shared backend.** Cancelling a running job sends its prompt ID
to `/interrupt`, but ComfyUI's prompt-ID check is not atomic: if the queue
advances during cancellation, the next job can still be interrupted.

**`submit` exit codes.** 3: deferred (insufficient free VRAM). 4: typed OOM (`detail` starts with
`oom:`). 1: other failure.

**OOM behaviour.** By default, a recognized out-of-memory failure on a profile other than
`low-memory` retries once with the `low-memory` profile, recording the retry in the journal and
bundle (a backend crash without prompt history does not retry; while the backend is unreachable,
following can fail without updating the journal, and reconciliation marks the job `lost` only once
the backend responds and the prompt is absent from both queue and history—rerun
`trellis-workbench status <job> --reconcile` after recovery). The retry
also defaults back to `--stage full` and can reuse image alpha even if the initial submission set
`--ignore-alpha`; pass `--no-oom-fallback` when those settings must be preserved. Passing
`--no-oom-fallback` disables fallback for that submitted request; when following a saved job, the
follower uses the `config.toml` loaded at startup (`no_oom_fallback = true`) and checks that config
and `TRELLIS_WORKBENCH_NO_OOM_FALLBACK=1` at OOM time, overriding the saved request. When fallback
is not selected (for example on `low-memory` or when fallback is disabled), a recognized OOM fails
as typed `oom:` without lowering quality; an attempted fallback can still exit 3 (`deferred`) if
free VRAM is below `low-memory`'s preflight threshold. Deployment adapters set the environment
variable.

**`--profile`**

| Profile | Diffusion model | Upsample | Texture | Face budget |
|---|---|---|---|---|
| `standard` | bf16 | 1024 | 2048 | 200k |
| `low-memory` | int8_convrot | 1024 | 1024 | 100k |
| `high` | bf16 | 1536 | 4096 | 500k |

**`--mode`**

| Mode | Category and mesh path |
|---|---|
| `accessory` | Remeshed |
| `garment` | Skips the volumetric remesh to keep thin cloth single-layer |
| `human` | Remeshed |
| `animal` | Remeshed |

**Preprocessing**
- An explicit `--mask` (white in the red channel marks the subject) wins; otherwise use non-opaque
  alpha unless `--ignore-alpha` is set; otherwise use BiRefNet background removal.
- The bundle stores the crop as `input/processed.png`.

**Bundles** are written to `<asset_root>/<asset_id>/rNNNN/`:
- `manifest.json`;
- `input/` (reference, processed crop, mask);
- `source/high_detail.glb`;
- `working/model.glb`;
- `textures/`;
- `reports/mesh.json`;
- `logs/job.jsonl`.

A revision is never overwritten; a new generation for the same `--asset-id` becomes the next revision.

## Blender add-on

1. Enable **TRELLIS Workbench** once in Preferences → Add-ons. Home Manager exposes it as an
   extension in Blender's *System* repository.
2. Open the sidebar (N) → **TRELLIS**.

**Generate.** Choose reference, optional mask, mode, quality and backend. Press *Generate*;
the helper reports progress. *Refresh* lists jobs and bundles.

**Import.** Click a bundle or choose a folder to import it into a new collection
`TW <name> <id> rNNNN`; nothing existing is replaced. Import restores the
previous active object, so select the newly imported mesh and make it active
before running *Set real-world height* or *Align by landmarks* (otherwise those
operators act on whichever scene object was previously active). Generated scale
is unreliable, so run *Set real-world height* after activating the imported mesh.

**Rigid accessory**
1. Press *Add landmark pairs*, then place `TW_A1..3` on the accessory and `TW_T1..3` on the target.
2. Reselect the accessory mesh and make it active (placing empties can leave an empty active, which would move the empty instead of the mesh). Turn off *Allow uniform scale* (enabled by default) if you already calibrated real-world height and want to preserve that scale, then run *Align by landmarks*.
3. Select target, then accessory. Set *Bone* (empty for object parenting), then *Attach to target*.

Both garment paths require a body mesh with an Armature modifier targeting its rig. Weight transfer also requires vertex groups named after the rig's deform bones.

**Garment from the body (preferred for animation)**
1. In Edit Mode, select body faces to cover.
2. *Garment from selected body faces*. Adjust *Clearance* (Displace) and *Thickness* (Solidify).

**Generated garment**
1. Import, make the newly imported garment mesh active, set height, place landmarks, reselect the garment mesh as active, turn off *Allow uniform scale* if you want to preserve the calibrated scale (alignment can still rotate the garment and change its measured world-Z height), and run *Align by landmarks*.
2. Select body, then garment, and *Fit generated garment*. The rest-pose fitted copy (`… Fitted`)
   preserves loose regions beyond *Fit distance* but is not automatically selected. *Fit distance*
   is measured in the body mesh's local coordinates, so if the body has unapplied object scale the
   cutoff does not match the same world-space distance.
3. Deselect the original garment, select the body, and make the `… Fitted` copy active; then run
   *Transfer weights from body* and *Check penetration (poses)*. Skip *Check penetration (poses)*
   if any bone uses axis-angle rotation; the check does not restore those rotations.

**Status label.** `static` and `retopology-needed` reflect the operations performed. Only an artist
sets `tw_deformation_validated` after checking deformation.
