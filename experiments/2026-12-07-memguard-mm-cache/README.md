# 2026-12-07 memguard kill: image re-decode bursts and the kill margin

Operational repair of two memguard kills of the production engine, not a
performance experiment. Three variables change together because the incident
has three parts: the repeated work that produced the bursts, the host-side
accumulation beside it, and the guard line the bursts crossed. This record
names all three and does not separate their effects.

## Base commit

`260e6fc8` (the deployment head on `origin/site-1126` at the time of the
incident). The repair commit is the one this directory ships with.

## Incident

The engine container on the head (`spark-a3d0`) exited 137 at
2026-12-07 02:55:18Z with the container healthy in its last log lines. It was
the site's own steady memguard (`scripts/memguard.sh`), which kills on the
first sample below the line:

```
12月 07 10:55:17 spark-a3d0 spark-memguard: killing spark-ds41f during steady:
  MemAvailable 2945536 KiB below 3145728 KiB (short by 200192 KiB);
  previous sample 4710080 KiB 2s earlier (down 1764544 KiB)
```

Evidence: `/var/log/spark-memguard/spark-ds41f-20261207T025518Z/` (`meminfo.txt`,
`ps-rss.txt`, `inspect.json`, `container.log`). The same kill happened at
2026-11-28 05:09:34Z (evidence
`/var/log/spark-memguard/spark-ds41f-20261128T050934Z/`, MemAvailable down
1.27 GiB in one sample).

## What produced the bursts

Workload identity: one client (`192.168.31.22`) through the capture proxy and
litellm, models `spark-latest` and `spark-latest-weightless`, streaming chat
completions every 10-20 s. Every request carries the whole conversation
history: captured prompts are 200-207 KB of JSON with inline base64 images,
290K-530K prompt tokens (99-99.9% from the prefix cache), 3.7K-116K image
tokens, `max_completion_tokens: 128000`, `reasoning_effort: ultra`. About 205
requests and 63M prompt tokens in the hour before the kill, four concurrent.

`docs/current-state.md` ("Images per request") already records the mechanism:
the API server decodes and preprocesses every image in host memory, which on
GB10 is the unified memory the steady guard watches. With
`--mm-processor-cache-gb 0` every resent image is decoded again, so each
request's decode of its 22-280 images is a host-memory burst. The two kills are
two such bursts landing on a low sample.

Host samples (`nvidia-memguard` in the journal, 19,661 readings over the week
before): 93% at 8-11 GiB MemAvailable, 137 at 5-8 GiB, four below 5 GiB, the
low readings only during decode-heavy traffic. The kill line was 1 GiB below a
reading the host takes every 30 s.

## Changes

1. `--mm-processor-cache-gb 0` -> `2` in `config/cluster.json`
   (`manifests/runtime-defaults/2026-12-07-mm-processor-cache-2.json`). The
   flag is a per-process budget duplicated for the API and engine-core
   processes: 2 GiB each, up to 4 GiB total, in practice the size of the
   repeating image set. Cached processor output replaces the repeated decodes.
2. `host.memguard_gib` 3 -> 2 and `host.memguard_warn_gib` 0 -> 5
   (`manifests/runtime-defaults/2026-12-07-memguard-2.json`). Read
   "raise the kill margin" as more headroom a burst may eat before the kill
   fires: the observed 1.27-1.72 GiB bursts no longer kill, and the warn line
   logs the approach. If the intent was the other direction (keep more host
   memory at the kill, kill earlier), the value goes to 4 or 5 instead and the
   service is then killed during every decode-heavy period, which the sample
   distribution above says is a normal state of this workload.
3. `~/llm-observer/observer.py`: rotate the capture log on every write instead
   of only at startup. The live `data/exchanges.jsonl` had grown to 10.7 GB
   (48,747 exchanges) against its 2 GiB cap. Site tooling, not this repository.

## Exact commands

```
bin/spark doctor
git diff --check
python3 scripts/render_docs.py
bin/spark --cluster-config config/cluster.json cluster stop --apply
bin/spark --cluster-config config/cluster.json cluster sync --apply
bin/spark --cluster-config config/cluster.json cluster start --apply
```

The stop, sync and start run as one coordinated operation under the head's
hold file, all four nodes together, the plan's `live:` and `shape:` lines read
before each `--apply`.

## Expected failing checks

As `experiments/2026-11-27-site-upgrade-1126/README.md` records for the branch:
`tests/test_releases.py::test_production_is_the_newest_release` fails here and
passes at the release tag. It already failed at the record-shape check
(`assertTrue` on the whitelisted keys) because of the GLP-39 record's `glp`
key; the two records here use the same pattern (`serve_changes`,
`host_fields`) and do not change the failure. The whitelist (`serve_options`
for `--limit-mm-per-prompt`, `site_fields` for `host.home`) covering the
processor-cache value and the guard thresholds, plus the `deployment` keys and
the image tag the site already sets, belongs in a pull request to the owner.
`test_generated_docs_and_pages_match_manifests` passes after the regeneration
above.

## Conclusion and watch items

Coordinated restart 2026-12-07 04:05-04:11Z under the head's hold file: the four
stopped containers kept as `spark-ds41f-pre-1796616xxx` backups, all ranks
launched, API and JIT ready at +113.5 s, steady guards on all four nodes at
2 GiB with the 5 GiB warn line, and a real completion through the engine after
it. `bin/spark doctor --live` reports only the host advisories that predate
this change (64 KiB kernel install recommendation on two nodes, idle desktop
services, nvidia-drm modeset, and `secure_boot` differing on `spark-630a`).
The observer restarted with its rotation fix, which rotated the 10.7 GB
capture log at startup.

- The cache must show its effect in the next decode-heavy traffic: the
  `low headroom on spark-ds41f during steady` warn lines should be rare, and no
  memguard kill.
- vLLM logs a warning when a single processed item exceeds the per-process
  budget and is served uncached; a rising count there means the budget is too
  small for this client's images.
- Processor-cache drift between the API and engine processes answers with a
  retryable error until the client resends the data. Retries that fail twice in
  a row are a reason to raise the budget or return to 0.
- The head's capture proxy keeps about 1.3 GiB RSS in its 2,000-exchange store
  and litellm about 1.5 GiB; both come out of the same margin and are the next
  place to reclaim if the warn line proves noisy.
