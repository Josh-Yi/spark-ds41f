# 2026-12-27 sync the site branch to upstream main (1226)

## Intent

Align the site deployment branch `site-1221` with the latest
`christopherowen/spark-ds41f` `main` (`954444a81`, 2026-12-25 21:28 +0100),
keeping the site delta intact.

One intended variable: the deployment base (the carried upstream main).
The GLP vector change is a separate record (`experiments/2026-12-27-glp-l1-30`).

- Base: branch `site-1221`, HEAD `9c3ad86e3` (1221 site upgrade + 12-24 outage
  record), image `spark-ds41f:1221-site1`.
- Target: `upstream/main` `954444a81` — 293 commits ahead of HEAD: candidate-89
  and candidate-90 work merged to main (scheduler-picked draft depth and vLLM
  seam patch 0060, trained-block adaptive budget kernels, saved-end tail page
  eviction on numerical fault, cached prompt-block and NVMe-slab eviction,
  262,144-row Engram cache on expert_offload shapes, mhc read-ahead probes),
  `fix/2026-12-25-memory-saver-580.196.07` (memory saver 0.4.2, per-driver
  kernel prep with `archive_sets` for the 580.196.07 driver), and a
  `upstreams.lock.json` watchlist refresh.

## What this does not change

- `upstreams.lock.json` `sources` are identical (vLLM `f07ca06331e1`, TileLang
  `v0.1.16`, NCCL `v2.32.3-1`, sparknet `6838c9b796f3`, model `8108c1f477ea`):
  no new upstream source downloads, no change to build inputs. Only the
  `references` watchlist moved (several GLM/Mia entries retired, new
  looped/tensorfold and NVIDIA self-speculation entries).
- Same weights as before (`deepseek-v4.1-Flash-1214` @ `8108c1f4`); no model
  download. The GLP and LoRA pins are untouched by this sync.
- `config/kernel-trial.json` changes affect node kernel preparation only:
  memory saver `0.4.1` -> `0.4.2` (revision `e44dce88f42e`) and `archive_sets`
  package pins for the `580.196.07` driver. No node is re-kernelled by this
  sync; the running `7.0.0-1019-nvidia-64k` / `580.178.04` profile stays as is.

## Site delta to preserve through the merge

Recorded here because the merge resolves these files by hand:

- `config/cluster.json`: image `spark-ds41f:1221-site1`, `{"image":256}` request
  limit, `--mm-processor-cache-gb 2`, memguard 2 GiB / warn 5 GiB, shapes
  `pp2-tp2-ring` and `pp2-tp2-switched` (nodes configs
  `config/nodes-pp2-tp2.local.json`, `config/nodes-switched.local.json`), and
  the deployment pointer (`Josh-Yi/spark-ds41f`, branch `site-1221`,
  `{home}/Projects/Scripts/spark-ds41f`).
- `config/nodes-ring4.local.json` and other `*.local.json` node maps (never
  copied into Git-wide paths).
- Site experiment records under `experiments/` and the site manifests.

## Method (pending)

1. `git merge upstream/main` on `site-1221`; resolve `config/cluster.json` and
   `upstreams.lock.json` toward upstream's structure with the site delta above
   re-applied. One merge commit, no rebase of recorded history.
2. Regenerate derived docs (`scripts/render_docs.py`), then
   `bin/spark doctor`, `bin/spark build check`, and `git diff --check`.
3. Build the next site image (e.g. `spark-ds41f:1226-site1`) on the head from
   prepared trees, throttled and niced while production stays up. `packages/spark_ds41`
   and the seam series moved in upstream main, so the 1221-site1 image does not
   represent the merged tree.
4. Only with explicit authorization and the hold file written: one window with
   `bin/spark --cluster-config config/cluster.json cluster stop --apply`,
   `sync --apply`, `start --replace --apply`, `doctor --live`, then one
   completion per served name.

## Workload identity

Same site gates as the 1221 upgrade: stock and weightless chat completions, a
vision prompt per name where applicable, `tool_gate`, and the `doctor` suite;
`tp4-ring` shape.

## Runs

(none yet; scheduled under step 4. Numbers measured on this unreleased merge
stay local or in this repository.)

## Conclusion

(pending)
