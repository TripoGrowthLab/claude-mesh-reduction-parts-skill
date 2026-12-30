# Check bores after reducing a mechanical part

This is a workflow for Claude Code with a local file system and a shell. The recorded run used the Tripo Studio MCP tools via Codex and Blender 5.2.2 on macOS. Claude Code itself was not part of that run. You can do all measurements offline.

## Compare the provided meshes

```sh
blender -b --factory-startup --python-exit-code 1 \
  --python scripts/bores.py -- \
  examples/source.glb examples/target-10000.glb \
  examples/target-4000.glb examples/target-1000.glb --expect 5
```

The default command replaces only `out/report.json` and `out/comparison.svg`. Set `--out` to a new directory for each run. Add `--require-pass` for a nonzero exit if no lighter mesh passes. Supply uncompressed GLBs that share the same orientation, origin and units.

## Read the result

A bore is an enclosed cluster of rays that **never hit the mesh**. The test projects from positive Blender Z through the complete part. A surface dimple stays filled. Each original hole is matched to one candidate hole by maximum mask IoU, starting with the largest source hole. Computation uses 4-connected air regions of at least 16 pixels. The script requires the same number of holes and a match for each, at least 85% IoU and at most 15% relative area error. Use `--axis x` or `--axis y` if a different Blender axis follows the bore. Set `--expect` to the correct count for your own part or omit it.

This is an orthographic screen test. It cannot measure tolerances in millimetres, angled channels, counterbores, hidden cracks, wall thickness or manifoldness. For a fitted part use nominal CAD dimensions and a physical gauge.

### Tighten the area check

```sh
blender -b --factory-startup --python-exit-code 1 \
  --python scripts/bores.py -- \
  examples/source.glb examples/target-10000.glb \
  examples/target-4000.glb examples/target-1000.glb --expect 5 \
  --minimum .95 --area .04 --require-pass --out out/tight
```

The secondary setting is a sensitivity test chosen after inspecting the first run. Change both numbers to match the actual requirement. The lightest result changed bore area by up to 4.21% and scored as low as 93.98% IoU. The 4,590-triangle model passed both tighter limits. A blocked-hole control is built into each run. A second negative test with `--axis x --expect 5` rejects the incorrectly oriented source.

## Reduce your own file with an agent

1. Tell the agent which features matter, the budget and the maximum error. First run the local test on the supplied model. Keep the source unchanged.
2. If you want cloud processing, connect via the [setup prompt](../README.md). Inspect the live tool list and entitlement. Ask for estimated credit use and confirm rights to upload.
3. For a model already in Studio use its original HD/imported ID. For a local file call `tripo_create_model_upload_grant` with the exact format and byte count. PUT the unchanged bytes with the required headers and `application/octet-stream`, then call `tripo_import_model` with `resource_key` set to the returned object key. Stop on upload errors. Keep signed URLs private.
4. Generate **each** candidate from the original via `tripo_smart_low_poly_model`. Our P2 settings were `model_version=P-v4.0-20261209`, `do_bake=false`, `quad=false` and targets 10,000, 4,000, 1,000. This version requires a supported plan. Skip variants you do not need. Targets can differ from the exported count.
5. Check each task before exporting the chosen model as GLB. For an EXT_meshopt_compression export, decode a copy with the [glTF Transform CLI](https://gltf-transform.dev/cli) using `gltf-transform dequantize input.glb output.glb` if needed. Our samples are pre-decoded.
6. Substitute your actual filenames in the command. Reject candidates outside the source frame. Choose the lowest measured triangle count that passes. Leave the source in place when none do. Animated characters need separate deformation tests.

## Troubleshooting

If the result looks unstable, run again with `--grid 768 --out out/fine`. Increase resolution for small features. A view that is clipped, empty, shifted or scaled can invalidate the result. Inspect your working units and origins before changing the thresholds. [Open the measured report](results.md).

## Using the task skill

Download this repository, or clone it into a new directory.

```sh
git clone https://github.com/TripoGrowthLab/claude-mesh-reduction-parts-skill.git
```

Open the folder in a coding agent that supports local files and ask it to read [SKILL.md](../SKILL.md) and run only the bundled sample first. To register it permanently, follow your client's skill installation instructions and keep the example files alongside the skill. The Studio connector and this local project are separate installations. A chat that cannot access local files can still help you follow the steps manually.
