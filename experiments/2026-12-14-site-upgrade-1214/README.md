# 2026-12-15: Site upgrade from spark-ds41f:1126-site1 to spark-ds41f:1214-site1

Promotion of the site profile to the released
`spark-ds41f-1214` (`releases/spark-ds41f-1214`, tag `spark-ds41f-1214` =
`585cf27c`, published 2026-12-14 16:02 UTC). This is a release promotion, not a
single-variable tuning experiment: it is the release's rapid checkpoint
promotion for **DeepSeek-V4.1-Flash-1214** (`deepseek-ai/DeepSeek-V4.1-Flash-1214`
@ `8108c1f477ea07125394e8be834696f6f9b13cfe`, native weights, nothing
re-quantized), and the runtime advances onto canonical `vllm-project/vllm` `0.35`
(`f07ca06331e1`, 24 seam patches) with the `packages/spark_ds41` runtime wheel
on the official ARM64 `cu135-nightly` base (CUDA `13.5.79`, Python `3.14`,
PyTorch `2.16`, FlashInfer `0.7.6.post1`), TileLang `v0.1.16`, NCCL `v2.32.3-1`
and `sparknet v0.6.0`, so the comparison below is version-to-version and each
claim is reported against the release's recorded reference runs. The site's 1209
promotion is in `experiments/2026-12-09-site-upgrade-1209/`.

The plan was recorded 2026-12-14 (this directory's date); the window ran
2026-12-15. **The service at the window was still `spark-ds41f:1126-site1`**: the
1209 promotion's window never ran here (its record's Runs table is empty and no
`spark-ds41f:1209-site1` image was ever built on the head), so this window
passes over the 1209 image and takes the 1126-era service directly to
`1214-site1`. The recipe and baseline comparisons below are still the 1214
release's own.

## Base and variables

- Base commit: `585cf27c` ("Promote spark-ds41f-1214 (candidate-83) for
  DeepSeek-V4.1-Flash-1214"), the `spark-ds41f-1214` release tag. Not
  `upstream/main` head.
- Site changes kept on top of the release (the same set the 1209 branch kept,
  minus GLP): the deployment block (`Josh-Yi/spark-ds41f`, branch `site-1214`,
  `{home}/Projects/Scripts/spark-ds41f`), `--limit-mm-per-prompt {"image":256}`
  (`manifests/runtime-defaults/2026-12-14-images-256.json`),
  `--mm-processor-cache-gb 2` and the 2 GiB steady guard with its 5 GiB warn
  line (`manifests/runtime-defaults/2026-12-14-mm-processor-cache-2.json`,
  `2026-12-14-memguard-2.json`), the site image tag (`spark-ds41f:1214-site1`,
  so `build image` never overwrites the released `spark-ds41f:1214`), and the
  docs renderer's recipe-driven guard/cache rows.
- **Not carried: GLP-39 steering.** The release omits the `glp` block from the
  `1214` recipe until a GLP vector for the `1214` checkpoint is published and
  qualified (open PR `#1415` pins a msuiche vector), and the site's GLP-39
  vector is the `1017` checkpoint's. The weightless name
  `deepseek-v4.1-flash-weightless` is therefore not served on this recipe; the
  stock `deepseek-v4.1-flash` name alone is served. The `1017` recipe and its
  GLP-39 pin stay defined in `config/cluster.json`.
- What the promotion brings for `tp4-ring`: the release ships rapidly for the
  new checkpoint without a new 16-shape release-suite benchmark run, so every
  shape retains its recorded `spark-ds41f-1209` reference
  (`benchmark_reference: manifests/suites/2026-12-09-spark-ds41f-1209-tp4`)
  until a dedicated `1214` qualification round is measured. `tp4-ring` is a
  qualified arm of the `1214` baseline (candidate-83's `tp4.json`), so
  `cluster start` accepts the profile without `--unqualified-shape`.
- Checkpoint deltas that matter here (`1214` vs `1017`), verified from the two
  repositories' metadata on 2026-12-14: `config.json` byte-identical after
  formatting, the same `96,085` tensor names with identical shapes, the same
  FP8 block-32x32 / FP4-expert quantization, and a byte-identical
  `tokenizer.json`; the shipped `chat_template.jinja` **changes** (prompt
  formatting is the checkpoint's own), the tensors are re-shuffled among the 48
  shards (byte sizes unchanged), and the release's `0009` tokenizer patch keeps
  the 8 visual/GUI grounding control tokens for token-ID parity with the
  checkpoint's `encoding/encoding.py`. The Engram tensors keep `1017`'s shapes
  and byte lengths, so the release keys the packed disk-Engram cache by
  checkpoint digest (fixes `#1407`): the first `1214` boot repacks
  `cache/ds41_engram/engram-layer{1,14}-tp*-rank*-<digest>.packed` and prunes
  the stale `1017` files. BOS attention-sink stays enabled (typed
  `"sink": {"enabled": true}`).
- Of particular interest to this site: the release quarantines
  `SinkOutcome.CORRUPTED` single requests **without prefix-cache pollution**.
  The site's image-heavy conversations lose their cached prefix on about 1.2%
  of requests (recorded in `experiments/2026-12-07-memguard-mm-cache/`), so the
  upgrade is again the first thing to watch with
  `/home/josh/Service/llm-observer/compare_digests.py` on josh-matebook, now on
  a new checkpoint and a new prompt encoding.

## Preconditions

- Host stack is unchanged between 1209 and 1214 and matches the 1214 baseline
  manifest's `hosts` block: kernel `7.0.0-1019-nvidia-64k` (`kho=off`), driver
  `580.178.04`, memory-saver `0.4.1`, 64 KiB pages,
  `vm.watermark_boost_factor=0`. No host change is required by this promotion.
- The `DeepSeek-V4.1-Flash-1214` checkpoint (`8108c1f4`) is in the hub cache on
  all four nodes (`models--deepseek-ai--DeepSeek-V4.1-Flash-1214`, `85` files,
  `510,311,325,576` bytes, HF hub layout): downloaded 2026-12-14 from the
  ModelScope mirror with per-file verification against the HF manifest (LFS
  sha256 and git blob sha1; the two mirror-rewritten text files `README.md` and
  `.gitattributes` came from `hf-mirror.com` and verified), then distributed
  from `spark-a3d0` over the direct 200G links (`rsync -aW` to `10.10.10.2`,
  `10.10.40.4`, and `10.10.20.3` through the ring route). Byte counts and spot
  sha256 samples (`model-00024`, `model-00047`) are equal on every node.
- The GLP-39 vector stays in the hub on all four nodes for the `1017` recipe;
  the `1214` recipe names no vector and mounts none.
- Build inputs prepared and checked on the head before the window
  (`bin/spark build prepare`, `bin/spark build check`); the base image
  `cu135-nightly-f07ca06331e1` (`sha256:3b2e7471...`) is pulled on the head.

## Exact commands (to run under a cluster window)

```sh
# local, before touching the cluster
bin/spark doctor
git diff --check

# beside the live service: build prepare and check only (already run). build
# image and build smoke refuse a host that is not idle (require_idle_build_host).
bin/spark build prepare
bin/spark build check

# window (hold file written by hand in the documented format: lab.py's window
# open refuses deployment windows, as in the 1126 record)
bin/spark cluster stop --apply --cluster-config config/cluster.json   # read live:/shape: first
bin/spark build image --apply        # -> spark-ds41f:1214-site1
bin/spark build check
bin/spark build distribute --apply
bin/spark cluster sync --apply --cluster-config config/cluster.json   # read live:/shape: first
bin/spark --cluster-config config/cluster.json cluster start --replace --apply   # --replace: stopped containers are left by the stop
bin/spark doctor --live
```

The JIT caches are kept (not cleared) so the first boot stays warm; the first
`1214` boot still repacks the disk-Engram cache for the new checkpoint digest,
which is part of this promotion and not a cold-JIT measurement.

## Runs

| # | when (UTC) | what | ready | notes |
| - | ---------- | ---- | ----- | ----- |
| 1 | 12-15 01:36-02:13 | window: stop 1126-site1, build, distribute, sync `ff03c8b0`, start 1214-site1 | first boot ~12 min | image `spark-ds41f:1214-site1` = `sha256:5dde01bd...` on all four nodes (digests compared); build 550 s, lowest MemAvailable 108.1 GiB; GPU, TileLang and sparknet import smokes passed. First boot repacked the disk-Engram cache for the new checkpoint digest (`engram-layer{1,14}-tp4-rank0-<digest>.packed`, 10.0 s and 22.3 s, `reused=False`; the stale `1017` packed files were pruned) and then ran a full CUDA-graph and DSpark capture; the API answered from 02:12:39 |
| 2 | 12-15 02:17 | `bin/spark doctor --live` | - | the sole ERROR is the pre-existing `secure_boot` inconsistency (spark-630a in Setup Mode; firmware level, not this upgrade, recorded in the 1126 run). The `fan-control` recommend WARN is deliberately not followed: the site's cooling is solved physically and the fan-curve daemon is not installed (owner, 2026-12-15) |
| 3 | 12-15 after 02:13 | owner-verified completions on `deepseek-v4.1-flash` | - | stock name only; `deepseek-v4.1-flash-weightless` is not served until a `1214` GLP vector is published and qualified |
| 4 | 12-17 13:20-13:25 | GLP window: adopt PR `#1415`'s pin ahead of the merge (commit `eb1254a83`), stop, sync `ca3e63eb0`, start | warm boot 80 s | the vector (`glp.dsv41-flash-1214-GLP-40-L1-39.gguf`, sha256 `b2864d11...`) is gated on HF; downloaded after the owner's account gained approval, placed in the hub on all four nodes and verified by `doctor --download`. Both names serve; a weightless completion verified. Replace the carried pin with the merged upstream pin when PR `#1415` lands |

## Operational findings

Carried from `experiments/2026-11-27-site-upgrade-1126/`, still in force:

- `bin/spark build prepare --only <part>` unlinks the build directory's
  `inputs.json`; a full `bin/spark build prepare` repairs it. This promotion
  runs the full prepare.
- `cluster sync` detaches the head's own checkout at the deployment commit;
  commit before sync, or re-attach after (`git checkout -B site-1214`).
- `scripts/lab.py window open` refuses deployment windows (its publish guard
  wants `origin/main`); the hold file is written by hand.
- `cluster start` refuses a stopped container left by `cluster stop`; the
  upgrade path is `cluster start --replace --apply`, which the release recipe
  also uses. It is not a shape change.
- The fan-curve daemon is not installed on this site (cooling solved
  physically); `doctor --live`'s `fan-control` recommend WARN is expected and
  ignored.
- The fan-curve daemon must not be left running: the bench starts it around its
  measurements, and this promotion runs no bench.

## Known divergences from the release recipe

The same five recipe-invariant checks that fail on `site-1126` and `site-1209`
fail here and pass at the release tag; they encode "`config/cluster.json` is the
owner's release", which a site fork breaks by naming its own deployment and
image:

- `tests/test_releases.py::test_production_is_the_newest_release`
- `tests/test_site_defaults.py::NodeHomeTest.test_checkout_and_mounts_follow_it`
- `tests/test_topology.py::TopologyTest::test_former_repository_url_names_the_renamed_repository`
- `tests/test_agentx.py::ArmTest::test_the_arm_is_production_but_its_port_and_usage_details`
- `tests/test_releases.py::test_generated_docs_and_pages_match_manifests`
  (passes once the generated pages are regenerated; site-only by construction)

Verified before the window: `python3 -m unittest tests.test_releases
tests.test_site_defaults tests.test_topology tests.test_agentx` reports exactly
these five failures and no others. The clean fix is for `site_fields`/
`serve_options` to cover the deployment keys, the image tag and the carried
defaults; that belongs in a pull request to the owner rather than carried here.

## To measure (open)

- The site's own `bin/spark bench` quality gate and decode numbers on
  `spark-ds41f:1214-site1`, against
  `manifests/benchmarks/2026-12-09-spark-ds41f-1209-tp4.json` (the release's
  recorded numbers are not re-measured; the site's own numbers stay local until
  a release of this fork carries them).
- The prefix-cache collapse rate on the site's image-heavy conversations with
  `compare_digests.py` (expect the 1.2% rate to fall if the
  `SinkOutcome.CORRUPTED` quarantine was the cause), and any prompt-encoding
  drift from the `1214` chat template and the `0009` tokenizer patch.
- The multi-image host-memory behaviour at the site's 256-image cap under
  `spark-ds41f:1214-site1` (carried from the 1126 record's open items).
- GLP for `1214`: when a vector for the new checkpoint is published and
  qualified (PR `#1415` is open), pin it in its own record and restore the
  weightless name beside the stock one.

## Conclusion

The window completed: `spark-ds41f:1214-site1` (`sha256:5dde01bd...`) serves
`DeepSeek-V4.1-Flash-1214` (`8108c1f4`) on all four nodes at the deployment
commit `ff03c8b0`, with one identical OCI digest on every rank and the Engram
cache repacked under the new checkpoint digests. The owner verified
completions on the stock name. The weightless name is absent by design until a
`1214` GLP vector is qualified (PR `#1415`). `doctor --live`'s only ERROR is
the pre-existing spark-630a `secure_boot` firmware state. The benches under
"To measure" remain open; this promotion ran none, and the shapes keep their
recorded `spark-ds41f-1209` references until the release's dedicated `1214`
qualification round. This record commit lands on `site-1214` after the window;
the nodes stay pinned at `ff03c8b0` until the next `cluster sync`.
