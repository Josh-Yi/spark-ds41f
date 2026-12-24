# 2026-12-22 site upgrade to spark-ds41f-1221

## Intent

Upgrade the site deployment from the `spark-ds41f-1214` recipe to the
`spark-ds41f-1221` release and restore the full promoted endpoint set on the
`tp4-ring` site.

One intended variable: the deployment base (release + carried site delta),
with the promoted GLP pin change it brings.

- Base: tag `spark-ds41f-1221` (`4167330a5`, "Promote spark-ds41f-1221
  (candidate-87)"), branch `site-1221` re-carrying the site delta (the 9
  applicable commits of `site-1214`; the two docs regenerations are replaced
  by one fresh regen).
- Same weights as 1214: `deepseek-ai/DeepSeek-V4.1-Flash-1214` @ `8108c1f4`
  (no model download).
- Same GLP vector file as the 1214 window: `glp.dsv41-flash-1214-GLP-40-L1-39.gguf`
  @ `551591433fca`, sha256 `b2864d11...` (already in the hub on all four
  nodes; no download). The promoted pin changes the served dose from the
  carried `alpha 1.0` to the promoted **`alpha 0.75`** (candidate-85's
  7-point sweep: strongest dose with zero tool_gate derailments and zero
  DSML leaks), keeping spec-3 generation defaults `0.3/0.95`.
- New co-served endpoints on the same engine: `deepseek-v4.1-flash-lite`
  (low-latency selector; no external files) and `deepseek-v4.1-flash-ultra`
  (`JordiHugging/DeepSeek-V4.1-Flash-1214-TinyERC2` rank-16 LoRA, rev
  `51d564197d50`; downloaded to all four nodes before the window).
- Site delta carried unchanged: `{"image":256}` request limit,
  `--mm-processor-cache-gb 2`, steady memguard 2 GiB / warn 5 GiB, the site
  image tag `spark-ds41f:1221-site1`, and the deployment pointer (site
  checkout, `site-1221` fork branch).

## Why

`spark-ds41f-1221` promotes +44.9..49.0% prefill throughput at equal c1,
44 vLLM seam patches, 21 TileLang patches (pure-TileLang prefill kernels),
SparkNet v0.9.4 Zero-SM DirectMesh collectives, lossless Coupled Gumbel-Max
speculative decode, 8-segment SP prefill interleaving, and the promoted GLP
dose recalibration (alpha 0.75). The 1214 GLP activation window served at
alpha 1.0 from a pin carried ahead of the upstream merge; the promotion
supersedes it.

## Method

1. Build `spark-ds41f:1221-site1` on the head from the prepared trees
   (`bin/spark build prepare`, `bin/spark build check`), throttled and
   niced so the running 1214 service stays up (no serving restart in this
   step).
2. Download the TinyERC2 LoRA (`51d564197d50`) into the HF hub layout on all
   four nodes; verify with `bin/spark --cluster-config config/cluster.json
   doctor --download` (model snapshot and GLP vector already verified).
3. Window (only with explicit authorization, hold file written): `bin/spark
   cluster stop --apply`, `bin/spark cluster sync --apply`,
   `bin/spark cluster start --replace --apply`, `bin/spark doctor --live`.
4. Verify the served names and a completion per name.

## Workload identity

Same site gates as the 1214 upgrade: stock and weightless chat completions,
a vision prompt per name where applicable, tool_gate, and the `doctor` suite.
A cross-check of the `1221` release's own published over/under table is not
repeated here (owner, 2026-10-29: a released build's numbers never change).

## Runs

| Run | Time (site) | What changed | Result / receipt | Memory |
| --- | --- | --- | --- | --- |
| 1 | 12-22 08:30-08:35 | prep (no service impact): `site-1221` branch (12 commits) pushed; `build prepare` + `build check` (vLLM `1d2eabf5` 44 patches / TileLang `a68050d3` 21 patches / SparkNet `30c876bb` v0.9.4+5, trees match the lock); TinyERC2 LoRA downloaded via hf-mirror and placed on all four nodes (sha256 `7ba2fd56...` matches the pin); `doctor --download` verified model + GLP + LoRA on all four | suite: 1121 passed; the same 4 site divergences as `site-1214`, plus 3 `test_lab` failures proven environmental (the site's git-ignored `config/site.json` / `config/nodes-ring4.local.json` fail them on a pristine base too) | build prepped niced; service untouched |
| 2 | 12-23 08:30-08:52 | window: stop 1214-site1 → `build image --apply` (image `spark-ds41f:1221-site1`, id `sha256:345e34ca05e9...`, GPU/TileLang/sparknet smokes passed) → `build distribute` (identical ids on all four nodes) → `cluster sync --apply` (deployment commit `2e8f813b6`) → `cluster start --replace --apply` | ready at +1066.5 s (engram caches repacked under the new digests); all four served names answer (`deepseek-v4.1-flash`, `-weightless`, `-lite`, `-ultra`); `doctor --live` has only the known `spark-630a` secure_boot firmware ERROR and the advisory WARNs | steady memguard 2 GiB / warn 5 GiB active on all nodes |

Notes:

- An earlier stop attempt at 08:12 was interrupted before it applied; the
  cluster was verified still running (`Up 5 days` on all four) and the window
  restarted from `cluster stop`.

- The promoted GLP dose is alpha 0.75 (was the carried pin's alpha 1.0);
  spec-3 generation defaults `0.3/0.95` unchanged.
- `ultra` serves the promoted TinyERC2 preset. Open PR `#1480` (TinyERC3
  preset) and `#1476` (inactive-GLP stall fixes) were reviewed and left to
  their upstream round; adopt them with a later release.
- The GitHub release object for `spark-ds41f-1221` was still unpublished at
  the window (tag and `releases/` tree are in main). The deployment follows
  the promoted tree and lock.

## Outage and recovery, 2026-12-24

At 22:31:42 local the head container received a graceful SIGTERM from an
unidentified local actor and shut down cleanly (exit 0); ranks 1-3 lost the
rank-0 XPUB peer, ran their 30 s orphan-worker grace, and exited at 22:32:12
to release UMA memory and RoCE QPs (exit 1). Ruled out by evidence: OOM
(`oom=false`, MemAvailable steady at 11.4 GiB), the repo memguard (it logged
`unexpected exit of spark-ds41f during steady serving`), `bin/spark cluster
stop` (that stops the memguard first and all four together), and an engine
crash (clean signal shutdown; `/v1/models` and `/metrics` returned 200 up to
the stop). Docker CLI actions are not journalled, so the initiator is not
recorded; no SSH session was open at the time.

Recovery (22:50-22:53): `cluster sync --apply` to `aac00b2ab` (the preflight
correctly refused the mixed head/node commits) then `cluster start --replace
--apply`; ready in +81.8 s warm. All four served names and all four LiteLLM
entries verified again. The window's hold was released after verification.

Separately, the host's systemd-managed `litellm.service` was found
crash-looping (restart counter ~6,968: it could not bind port 4001 against a
manually started proxy left over from the LiteLLM adaptation). The manual
process was removed and the unit now owns the port, stable with the four
entries registered.

## Conclusion

The site runs the `spark-ds41f-1221` recipe (`site-1221`, deployment commit
`2e8f813b6`, image `spark-ds41f:1221-site1` @ `sha256:345e34ca05e9...`) on the
tp4-ring shape with all four promoted co-served endpoints verified. The
1214 site's deltas (256 images/request, mm-processor-cache 2, memguard 2/5,
the site image tag and deployment pointer) carry unchanged; the carried GLP
pin record stands as history and the promoted alpha 0.75 pin is now served.
