# trellis-workbench vision

`trellis-workbench` is a local image-to-3D workflow for props, accessories,
characters and garments: choose a reference image, generate a mesh with
TRELLIS.2 in ComfyUI, inspect the validated, immutable asset bundle, then
import it into an existing Blender project without touching existing data and
fit it there.

## Problem

Image-to-3D models leave a directory of outputs with no identity, validation, or
path into a scene, on a GPU stack that only works on one vendor. Jobs here have
durable state. Checksummed output is reviewed before it enters the asset
library, and Blender fits it to the user's existing rig and landmarks instead
of assuming a template.

## Principles

- **One generation path.** AMD and Intel share ComfyUI's native TRELLIS.2
  generation code in plain PyTorch, not HIP/SYCL forks, using different PyTorch
  wheels and wrapper defaults.
- **Nix-native, no torch builds.** Use nixpkgs ComfyUI as-is and replace its
  torch stack through `pythonPackagesExtensions` with official pytorch.org
  wheels pinned per vendor.
- **Bundles are the import contract.** Validate and checksum before publishing
  atomically.
- **Separate process responsibilities.** ComfyUI alone queues jobs, loads
  models and owns the GPU. The CLI owns the SQLite journal, job submission,
  reconciliation, cancellation and publication, and never loads torch. The
  add-on changes scenes only on Blender's main thread and never uses the
  network.
- **Versioned JSON for helper and bundle formats.** Add-on helper messages and
  bundle manifests use versioned JSON schemas, never pickled objects.
- **Measure on hardware.** `docs/compatibility.md` gives wall time and, where
  sampled, peak VRAM per reference on RX 7900 XTX and Arc A770, and marks unrun
  rows. Document limitations.
- **Test without models or a GPU.** Use fake ComfyUI for unit and contract tests
  and headless Blender for acceptance tests. Report hardware runs separately.
- **Track terms per artifact.** `docs/inventory.json` covers code, add-on,
  runtime software and models; bundle manifests record `reference_rights` per
  reference image. The DINOv3 encoder makes the default `strict-foss` profile
  refuse generation.

## Scope

- `comfyui-rocm` and `comfyui-xpu` with pinned wheels and vendor defaults.
- `trellis-workbench` CLI: submit, follow, reconcile, cancel, stage and publish
  bundles; `serve-addon` for Blender.
- Verified import, landmark alignment, bone attachment for rigid accessories,
  and body-derived or generated-then-fitted garments with weight transfer.
- Mesh validation reports, never silent repairs.
- Usage, architecture and rejected alternatives, licensing inventory, tested
  compatibility and limitations.

## Non-goals

- Multi-view or text conditioning, or text-to-image generation.
- Animation topology, automatic quad remeshing, deformation retopology, blend
  shapes, or editable hair and fur.
- Cloth simulation or tailoring; fitting is an aid, and weight transfer is an
  initial binding that still needs manual painting.
- Training or fine-tuning models, or shipping model weights in the flake.
- Providing a humanoid template for quadrupeds, wings or tails.

## Direction

After the initial workbench and wheel pins, commits fixed job control and mesh
validation on real ROCm runs. Measured results for RX 7900 XTX, then Arc A770,
were recorded and corrected after review. Two XPU follow-ups shipped the Level
Zero driver and pinned its OpenCL ICD; one A770 remesh abort remains unexplained.
Simit-generated CI runs grouped Nix checks and an Attic prebuild on trunk.

## Place in the fleet

Canix consumes the repository as the `trellis-workbench` flake input and runs
`canix.trellisWorkbench` on `atlas` (ROCm, loopback `127.0.0.1:8190` on-demand
with a 15-minute idle timeout and the `wg-home` proxy disabled) and on its
Intel XPU desktop host (`wg-home` proxy on-demand with a 20-minute idle exit);
the `trellis-3d-asset` skill routes local GLB generation through those backends,
and the Paperclip graphics company owns the repository's work.
