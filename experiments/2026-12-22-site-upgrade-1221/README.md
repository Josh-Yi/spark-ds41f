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
| 1 | | | | |

## Conclusion

To be filled after the window.
