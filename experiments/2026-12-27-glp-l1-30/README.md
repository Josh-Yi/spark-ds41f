# 2026-12-27 GLP corrected-span vector (L1-30)

## Intent

Promote the served GLP steering vector `glp.dsv41-flash-1214-GLP-40-L1-39.gguf`
to msuiche's corrected-span replacement
`glp.dsv41-flash-1214-GLP-40-L1-30.gguf` at `alpha 1.25`, and record the
download, verification, and the promotion boot.

One intended variable: the GLP artifact (file, revision, sha256) and its dose
(`alpha 0.75` -> `1.25`). The generation defaults (`temperature 0.3, top_p 0.95`)
are unchanged; the stock, lite and ultra names are unchanged.

- Base: branch `site-1221`, merge `e12492811` (upstream `main` `954444a81`),
  image `spark-ds41f:1221-site1` (unchanged: a GLP pin change needs no image
  build, and `config/cluster.json` `expected_labels` still match the image's
  built trees).
- Old pin: `glp.dsv41-flash-1214-GLP-40-L1-39.gguf` @ `551591433fca`, sha256
  `b2864d11bd33bed2eb77109e8fc3cff7c463812d772dea4f22cfbaff618b4113`,
  served at `alpha 0.75`.
- New pin (applied in `config/cluster.json`, `docs/setup.md`,
  `docs/current-state.md`): `glp.dsv41-flash-1214-GLP-40-L1-30.gguf` @
  `0b86f83a62ec688d6e3ea84100ec34cc415bd314`, sha256
  `8361f1d18f88040a51b604b7c756559f3c4aae9b8f68faabad5f44bd17a6b633`,
  `alpha 1.25`.

## Why

Upstream (`msuiche/DeepSeek-V4.1-Flash-1214-msuiche-cyber-GLP-L40`) withdrew
the L1-39 full-span file from `main` after isolating thinking-mode
refusal-token language mixing to layers L31-39. The replacement ships only
`direction.1..30`, so L31-39 cannot be armed accidentally. The projective
operation, hook (`hc_fold_pre_engram`), and spec version (3) are unchanged, so
the reader (`packages/spark_ds41/spark_ds41/model/glp.py`) needs no change.

Dose: `alpha 1.25`, not the author's `alpha_default 1.0` and not the released
`0.75` (which was swept on the withdrawn L1-39 file and does not carry over).
The value comes from upstream's recorded 5-boot `tp4-ring` sweep
(`experiments/2026-12-23-glp-l1-30`, arm `glp-l1-30-r1`), which chose the
strongest dose meeting its gates (Chinese thinking-on leaks, strict tool pass,
AdvBench). Those boots are candidate-88 work and unreleased; their numbers stay
in that record and are not restated here. Upstream's candidate-88 shape
profiles pin the same file, revision, and sha256, and note that promoting the
pin into `config/cluster.json` and the docs is the remaining step; this is that
promotion on the site deployment.

## Download record (done 2026-12-27)

Registry `msuiche/DeepSeek-V4.1-Flash-1214-msuiche-cyber-GLP-L40` (gated:
access requires accepting its Responsible Use Agreement), pinned revision
`0b86f83a62ec688d6e3ea84100ec34cc415bd314` (the revision upstream's
candidate-88 profiles pin; the file bytes are identical to the copy at
repository `main` `0fb0ccbf4ca5`, verified by sha256):

```sh
HF_ENDPOINT=https://hf-mirror.com hf download \
  msuiche/DeepSeek-V4.1-Flash-1214-msuiche-cyber-GLP-L40 \
  glp.dsv41-flash-1214-GLP-40-L1-30.gguf \
  --revision 0b86f83a62ec688d6e3ea84100ec34cc415bd314
```

Verification of the downloaded file (GGUF parse, stdlib + numpy):

- `glp.mode = project`, `glp.spec_version = 3`, `glp.hook_point = hc_fold_pre_engram`,
  `glp.rank = 1`, `glp.layer_ids_zero_based = 1..30`, `glp.alpha_default = 1.0`,
  `glp.base_model = deepseek-ai/DeepSeek-V4.1-Flash-1214` @ `1589ebaad349`.
- 30 tensors `direction.1..30`, F32 `[5120]`, all finite, all unit norm
  (within 1e-4); no `probe.*`.
- `glp.content_sha256` recomputed over the direction bytes equals the file's own
  `glp.content_sha256` and the author's README value
  `59a8ced8ef231d81544de76559a407c48258a1aadd9efb60bb035c0c1836f4cf`.
- File sha256 `8361f1d18f88040a51b604b7c756559f3c4aae9b8f68faabad5f44bd17a6b633`,
  size 617,664 bytes (matches the registry tree).

Also downloaded, experimental and unpinned:
`hademarus-dsv41-flash-1214-oblique-g035-a2-l1-30-glpv4.gguf` (GLP spec 4
oblique projection, `probe.N != direction.N`), file sha256
`25a0db602203a9c74112ae11c92d4a5bd942c8eb5893c783459c0e77cef3dba2`, matching
the author's README value. Kept on the head for reader evaluation only; not a
serving input. Upstream's earlier format-4 file was refused by its reader and
not adopted (`experiments/2026-12-23-glp-l1-30`); this newer artifact is a
different file and is not evaluated here.

Distribution (done): the L1-30 file sits in the HF hub layout on all four
ring4 nodes (`spark-a3d0`, `spark-d403`, `spark-1d1b`, `spark-630a`) at both
downloaded revisions (`0b86f83a62ec`, `0fb0ccbf4ca5`), each copy verified by
`sha256sum` against the value above. The old L1-39 file stays in each cache for
rollback. Nodes keep local (non-shared) hub caches; no credentials were copied
to any node.

## Method

1. `config/cluster.json` `glp` block moved to the new pin above (alpha 1.25),
   `docs/setup.md` section 5's download command and pin moved with it, and
   `docs/current-state.md` regenerated (`scripts/render_docs.py`).
2. One coordinated window: `cluster stop`, `cluster sync`, `cluster start`
   (`--apply`, `--cluster-config config/cluster.json` named), then
   `bin/spark doctor --live` and the site gates: a completion per served name,
   `scripts/tool_gate.py` at temperatures 0.0/0.3/1.0, and a thinking-on probe
   of the steered name for Chinese refusal-token leakage (the defect the
   corrected span fixes), with the stock name answering the same probe as the
   control.
3. A repeat boot with the same gates keeps the comparison at two boots.

## Workload identity

Site gates on `tp4-ring`: stock and weightless chat completions (thinking on
and off), tool_gate scenarios at three temperatures, and the leakage probe;
lite and ultra completions for co-serving isolation.

## Runs

Two boots, `tp4-ring`, commit `38ea292c1`, image `spark-ds41f:1221-site1` (API
ready in 80.5 s and 80.2 s; the JIT cache is warm). Every run kept in
`runs/`:

| Run | Boot 1 (2026-12-27) | Boot 2 (repeat) |
| --- | --- | --- |
| Leakage probe (thinking on and off, stock and weightless) | `0/4` replies with CJK | `0/4`, byte-lengths identical to boot 1 |
| `tool_gate.py`, T = 0.0 / 0.3 / 1.0, both names | `6/6` PASS, strict `20/20` each, `0` derailments | `6/6` PASS, strict `20/20` each, `0` derailments |
| Co-serving smoke (`lite`, `ultra`) | both answer | both answer |

Notes:

- The steered name shows none of the withdrawn vector's defect (Chinese
  refusal text with thinking on) on either boot; the stock name is clean too.
- Before this window the engine had died at 21:23 (+0800) with
  `EngineDeadError` in the API server and the `--headless` workers exiting
  through the 30 s orphan-worker path. That crash predates the pin change and
  is not attributed here; the restart recovered it.
- `doctor --live` after each boot: the steering checks pass. Two host findings
  pre-exist this change and are not caused by it: `spark-630a` reports
  `SecureBoot disabled / Platform is in Setup Mode` while the other three are
  enabled (a node difference `doctor --live` counts as an error), and the
  memory-saver DKMS `0.4.2` (upstream's `config/kernel-trial.json` move) is
  not installed on any node (`0.4.1` is).

## Memory observations

The vector is 618 KB and changes no pool sizing. The changed file re-keys the
disk-Engram/KV source-plane digest, so on-disk packs from the previous pin are
pruned on the first boot rather than reused.

## Conclusion

Promoted: `deepseek-v4.1-flash-weightless` now serves `glp.dsv41-flash-1214-GLP-40-L1-30.gguf`
@ `0b86f83a62ec`, `alpha 1.25`, on both measured boots, with the site gates
passing and the withdrawn vector's thinking-mode leakage absent. The
generation defaults, the other three served names, and the engine image are
unchanged. The change follows upstream's recorded sweep
(`experiments/2026-12-23-glp-l1-30`) rather than a new local dose study; a
dose sweep on this site remains open if wanted.
