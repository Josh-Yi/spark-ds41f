# 2026-12-09: Site upgrade from spark-ds41f:1126-site1 to spark-ds41f:1209-site1

Promotion of the site profile from the 1126-era recipe to the released
`spark-ds41f-1209` (`releases/spark-ds41f-1209`, tag `spark-ds41f-1209` =
`dd884172`, published 2026-12-09 06:40 UTC). This is a release promotion, not a
single-variable tuning experiment: the runtime is rebased onto canonical
`vllm-project/vllm` `main` (`de7cf7f8cb5d`, 19 seam patches) with the
`packages/spark_ds41` runtime wheel, on the official ARM64 `cu135-nightly`
base (CUDA 13.5.37, Python 3.14.10, PyTorch 2.16), TileLang v0.1.16 and
NCCL v2.32.3-1, so the comparison below is version-to-version and each claim is
reported against the release's recorded reference runs. The site's 1126
promotion is in `experiments/2026-11-27-site-upgrade-1126/`.

## Base and variables

- Base commit: `dd884172` ("Merge main into spark-ds41f-1209 release branch"),
  the `spark-ds41f-1209` release tag. Not `upstream/main` head.
- Site changes kept on top of the release (the same set the 1126 branch kept):
  the deployment block (`Josh-Yi/spark-ds41f`, branch `site-1209`,
  `{home}/Projects/Scripts/spark-ds41f`), `--limit-mm-per-prompt {"image":256}`
  (`manifests/runtime-defaults/2026-12-09-images-256.json`), GLP-39 steering at
  alpha 0.75 with no generation defaults
  (`manifests/runtime-defaults/2026-12-09-glp-39-site.json`),
  `--mm-processor-cache-gb 2` and the 2 GiB steady guard with its 5 GiB warn
  line (`manifests/runtime-defaults/2026-12-09-mm-processor-cache-2.json`,
  `2026-12-09-memguard-2.json`, carried from the site's 2026-12-07 repair in
  `experiments/2026-12-07-memguard-mm-cache/`), the site image tag
  (`spark-ds41f:1209-site1`, so `build image` never overwrites the released
  `spark-ds41f:1209`), and the docs renderer's recipe-driven guard/cache rows.
- What the promotion brings for `tp4-ring` (the release's recorded numbers,
  `manifests/suites/2026-12-09-spark-ds41f-1209-tp4`): engine decode grid
  `-2.22% ±0.10%`, single-stream `c1` `+0.68%` (`90.06 tok/s`), sampled `c16`
  `+0.79%` (`277.28 tok/s`), 131K prefill-stall decode `p99`
  `-3.23%..-3.87%`, source-text prefill `32K..1M` within `0.15%..0.50%` of
  1126, warm boot `67.9 s` vs `78.5 s`, `0` token/logprob diffs (bit-identical
  golden hashes to 1120/1126). Larger gains are recorded on `tp1`/`tp2`
  (`+45%..+114%`), `pp2-tp2-ring` (`+17.1%..+22.4%`) and the switched shapes.
- Of particular interest to this site: the release quarantines
  `SinkOutcome.CORRUPTED` single requests **without prefix-cache pollution**.
  The site's image-heavy conversations lose their cached prefix on about 1.2%
  of requests (recorded in `experiments/2026-12-07-memguard-mm-cache/`), so the
  upgrade is the first thing to watch with
  `/home/josh/Service/llm-observer/compare_digests.py` on josh-matebook.

## Preconditions

- Host stack is unchanged between 1126 and 1209 and matches the 1209 baseline
  manifest's `hosts` block exactly: kernel `7.0.0-1019-nvidia-64k` (`kho=off`),
  driver `580.178.04`, memory-saver `0.4.1`, 64 KiB pages,
  `vm.watermark_boost_factor=0`. No host change is required by this promotion.
- The GLP-39 vector is in the hub cache on all four nodes, sha256
  `9c66d47701e0ceb4...` verified on each before the window (the sites's copy is
  the `2715ffd5` snapshot; its blob is byte-identical to the pinned `f14422af`,
  as the recipe's `glp.notes` records).
- The release freshly qualifies `tp4-ring` on this image
  (`manifests/suites/2026-12-09-spark-ds41f-1209-tp4`), so
  `cluster start` accepts the profile without `--unqualified-shape`.

## Exact commands (to run under a cluster window)

```sh
# local, before touching the cluster
bin/spark doctor
git diff --check

# beside the live service: build prepare and check only. build image and
# build smoke refuse a host that is not idle (require_idle_build_host).
bin/spark build prepare
bin/spark build check

# window (hold file written by hand in the documented format: lab.py's window
# open refuses deployment windows, as in the 1126 record)
bin/spark cluster stop --apply --cluster-config config/cluster.json   # read live:/shape: first
bin/spark build image --apply        # -> spark-ds41f:1209-site1
bin/spark build check
bin/spark build distribute --apply
bin/spark cluster sync --apply --cluster-config config/cluster.json   # read live:/shape: first
bin/spark --cluster-config config/cluster.json cluster start --apply
bin/spark doctor --live
```

The JIT caches are kept (not cleared) so the first boot stays warm; a cold-JIT
boot is a measurement, not part of this promotion.

## Runs

| # | when (UTC) | what | ready | notes |
| - | ---------- | ---- | ----- | ----- |
|   |            |      |       | to be filled in the window |

## Operational findings

Carried from `experiments/2026-11-27-site-upgrade-1126/`, still in force:

- `bin/spark build prepare --only <part>` unlinks the build directory's
  `inputs.json`; a full `bin/spark build prepare` repairs it. This promotion
  runs the full prepare.
- `cluster sync` detaches the head's own checkout at the deployment commit;
  commit before sync, or re-attach after (`git checkout -B site-1209`).
- `scripts/lab.py window open` refuses deployment windows (its publish guard
  wants `origin/main`); the hold file is written by hand.
- The fan-curve daemon must not be left running: the bench starts it around its
  measurements, and this promotion runs no bench.

## Known divergences from the release recipe

The same five recipe-invariant checks that fail on `site-1126` fail here and
pass at the release tag; they encode "`config/cluster.json` is the owner's
release", which a site fork breaks by naming its own deployment and image:

- `tests/test_releases.py::test_production_is_the_newest_release` (the
  whitelist covers `serve_options` for `--limit-mm-per-prompt` and `site_fields`
  for `host.home`; the profile also changes `deployment.*`, `container.image`,
  the `glp` block, `--mm-processor-cache-gb` and the guard thresholds, and the
  records that document the last three use the same custom keys the GLP-39
  record does).
- `tests/test_site_defaults.py::NodeHomeTest.test_checkout_and_mounts_follow_it`
  (the recipe's `{home}/projects/spark-ds41f`).
- `tests/test_topology.py::TopologyTest::test_former_repository_url_names_the_renamed_repository`
  (the recipe's `deployment.repository`).
- `tests/test_agentx.py::ArmTest::test_the_arm_is_production_but_its_port_and_usage_details`
  (the committed arm shows the 256-image cap and the site image tag).
- `tests/test_releases.py::test_generated_docs_and_pages_match_manifests`
  (passes once the generated pages are regenerated; site-only by construction).

Verified before the window: `python3 -m unittest tests.test_releases
tests.test_site_defaults tests.test_topology tests.test_agentx` reports exactly
these five failures and no others (70 tests). The clean fix is for
`site_fields`/`serve_options` to cover the deployment keys, the image tag and
the carried defaults; that belongs in a pull request to the owner rather than
carried here.

## To measure (open)

- The site's own `bin/spark bench` quality gate and decode numbers on
  `spark-ds41f:1209-site1`, against `manifests/benchmarks/2026-12-09-spark-ds41f-1209-tp4.json`
  (the release's numbers are recorded above and are not re-measured; the site's
  own numbers stay local until a release of this fork carries them).
- The prefix-cache collapse rate on the site's image-heavy conversations with
  `compare_digests.py` (expect the 1.2% rate to fall if the
  `SinkOutcome.CORRUPTED` quarantine was the cause).
- The multi-image host-memory behaviour at the site's 256-image cap under
  `spark-ds41f:1209-site1` (carried from the 1126 record's open items).

## Conclusion

To be completed after the window.
