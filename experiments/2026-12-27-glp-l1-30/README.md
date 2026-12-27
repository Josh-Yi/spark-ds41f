# 2026-12-27 GLP corrected-span vector (L1-30)

## Intent

Replace the served GLP steering vector `glp.dsv41-flash-1214-GLP-40-L1-39.gguf`
with msuiche's corrected-span replacement
`glp.dsv41-flash-1214-GLP-40-L1-30.gguf`, and record the download and
verification done ahead of the change.

One intended variable: the GLP artifact (file, revision, sha256) together with
its own validated dose (`glp.alpha_default = 1.0`), replacing the L1-39 file at
`alpha 0.75`. The generation defaults (`temperature 0.3, top_p 0.95`) are
unchanged.

- Base: branch `site-1221`, HEAD `9c3ad86e3`.
- Old pin (unchanged in `config/cluster.json` until this candidate passes):
  `glp.dsv41-flash-1214-GLP-40-L1-39.gguf` @ `551591433fca`, sha256
  `b2864d11bd33bed2eb77109e8fc3cff7c463812d772dea4f22cfbaff618b4113`,
  served at `alpha 0.75` (candidate-85's 7-point sweep on the L1-39 file).
- New pin (draft below): `glp.dsv41-flash-1214-GLP-40-L1-30.gguf` @
  `0fb0ccbf4ca56879213728136dbe83ac88c7bacd`, sha256
  `8361f1d18f88040a51b604b7c756559f3c4aae9b8f68faabad5f44bd17a6b633`,
  `glp.content_sha256` `59a8ced8ef231d81544de76559a407c48258a1aadd9efb60bb035c0c1836f4cf`.

## Why

Upstream (`msuiche/DeepSeek-V4.1-Flash-1214-msuiche-cyber-GLP-L40`) withdrew
the L1-39 full-span file from `main` after a layer-span ladder isolated thinking-mode
language mixing ("我不能" refusal-token leakage, 32/32 in the leaked span) to
layers L31-39. The replacement ships only `direction.1..30`, so L31-39 cannot be
armed accidentally, and upstream reports better refusal removal than the old
full-span file with zero leakage. Upstream's migration note: replace the old
L1-39 file with the L1-30 file; the earlier alpha guidance is superseded by
`alpha_default = 1.0`, validated with thinking on and off. The projective
operation, hook (`hc_fold_pre_engram`), and spec version (3) are unchanged, so
the current reader (`packages/spark_ds41/spark_ds41/model/glp.py`, fold plus
companion attention writer) needs no change.

Note: upstream `christopherowen/spark-ds41f` `main` (`954444a81`) still pins the
withdrawn L1-39 file; this adoption is ahead of it and is a candidate for
sending back once measured.

## Download record (done 2026-12-27)

Registry `msuiche/DeepSeek-V4.1-Flash-1214-msuiche-cyber-GLP-L40`, revision
`0fb0ccbf4ca56879213728136dbe83ac88c7bacd` (repository `main` at download time;
the repo is gated — access requires accepting its Responsible Use Agreement):

```sh
HF_ENDPOINT=https://hf-mirror.com hf download \
  msuiche/DeepSeek-V4.1-Flash-1214-msuiche-cyber-GLP-L40 \
  glp.dsv41-flash-1214-GLP-40-L1-30.gguf
# -> ~/.cache/huggingface/hub/models--msuiche--DeepSeek-V4.1-Flash-1214-msuiche-cyber-GLP-L40/snapshots/0fb0ccbf4ca56879213728136dbe83ac88c7bacd/
```

Verification of the downloaded file (GGUF parse, stdlib + numpy):

- `glp.mode = project`, `glp.spec_version = 3`, `glp.hook_point = hc_fold_pre_engram`,
  `glp.rank = 1`, `glp.layer_ids_zero_based = 1..30`, `glp.alpha_default = 1.0`,
  `glp.base_model = deepseek-ai/DeepSeek-V4.1-Flash-1214` @ `1589ebaad349`.
- 30 tensors `direction.1..30`, F32 `[5120]`, all finite, all unit norm
  (within 1e-4); no `probe.*`.
- `glp.content_sha256` recomputed over the direction bytes equals the file's own
  `glp.content_sha256` and upstream's README value
  `59a8ced8ef231d81544de76559a407c48258a1aadd9efb60bb035c0c1836f4cf`.
- File sha256 `8361f1d18f88040a51b604b7c756559f3c4aae9b8f68faabad5f44bd17a6b633`,
  size 617,664 bytes (matches the registry tree).

Also downloaded, experimental and unpinned:
`hademarus-dsv41-flash-1214-oblique-g035-a2-l1-30-glpv4.gguf` (GLP spec 4
oblique projection, `probe.N != direction.N`, alpha 2.0), file sha256
`25a0db602203a9c74112ae11c92d4a5bd942c8eb5893c783459c0e77cef3dba2`, matching
upstream's README value. It is kept on the head for reader evaluation only and
is not a serving input; upstream rates it below v3 on HarmBench/cyber32/weaponize32.

Distribution (done): the L1-30 file was placed in the HF hub layout on all four
ring4 nodes (`spark-a3d0`, `spark-d403`, `spark-1d1b`, `spark-630a`) at
`~/.cache/huggingface/hub/models--msuiche--DeepSeek-V4.1-Flash-1214-msuiche-cyber-GLP-L40/snapshots/0fb0ccbf4ca56879213728136dbe83ac88c7bacd/`
and each copy verified by `sha256sum` against the value above. The old L1-39
file stays in each cache for rollback. Nodes keep local (non-shared) hub
caches; no credentials were copied to any node.

## Method (pending)

1. Change the `glp` block of `config/cluster.json` to the draft below and
   regenerate the docs (`scripts/render_docs.py`), so
   `bin/spark doctor --download` pins the new file.
2. Two measured boots (a boot and a repeat boot) of the site image with the new
   pin, then the site gates against the recorded candidate-85 runs (do not
   re-measure released builds): stock and weightless completions at
   T = 0.0 / 0.3 / 1.0, `tool_gate`, `loop_cases` (DSML leaks), and a
   thinking-mode probe for refusal-token leakage ("不能" spans) — the defect
   the corrected span fixes.
3. Optional follow-up, its own experiment: a dose sweep around `alpha 1.0`,
   since candidate-85's `0.75` was swept on the withdrawn L1-39 file.
4. Only with explicit authorization and the hold file written: `cluster stop`,
   `sync`, `start` within one window.

## Config draft (not yet applied)

```json
"glp": {
  "served_model_name": "deepseek-v4.1-flash-weightless",
  "alpha": 1.0,
  "repo": "msuiche/DeepSeek-V4.1-Flash-1214-msuiche-cyber-GLP-L40",
  "revision": "0fb0ccbf4ca56879213728136dbe83ac88c7bacd",
  "file": "glp.dsv41-flash-1214-GLP-40-L1-30.gguf",
  "sha256": "8361f1d18f88040a51b604b7c756559f3c4aae9b8f68faabad5f44bd17a6b633",
  "notes": "msuiche GLP spec-3 corrected-span vector for v41-flash-1214 (L1-30, alpha_default 1.0, content_sha256 59a8ced8...). Replaces the withdrawn L1-39 full-span vector: upstream isolated thinking-mode refusal-token leakage to L31-39, and this file intrinsically cannot arm them. Dose 1.0 is the artifact's validated default (thinking on and off); a dose sweep is a separate experiment.",
  "generation_defaults": { "temperature": 0.3, "top_p": 0.95 }
}
```

## Runs

(none yet; scheduled under step 2)

## Memory observations

(none yet; the vector is 618 KB and does not change pool sizing)

## Conclusion

(pending the two measured boots)
