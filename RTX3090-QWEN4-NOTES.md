# RTX 3090 · Qwen4-35B-A3B · Strata engine 0.1.79 — work notes

Fork-main notes for `liqdmetal/Strata`. Everything here is a write-up of measurements and contributions made
on 2026-12-14/15; nothing in this fork modifies the engine. The engine is built from an unmodified upstream
checkout of v0.2.30 (`68d642db5`, engine 0.1.79).

## Where things live

| what | where |
| --- | --- |
| harness, serving config, raw JSON of every run | https://github.com/liqdmetal/strata-3090-bench |
| upstream PR — community benchmark report | https://github.com/Niko1221/Strata/pull/9838 (branch `research/rtx3090-qwen4-gsq-0.1.79`) |
| upstream PR — systemd/SELinux troubleshooting entry | https://github.com/Niko1221/Strata/pull/9839 (branch `fix/selinux-systemd-docs`) |
| upstream issue — unknown argument error summary | https://github.com/Niko1221/Strata/issues/9837 |
| prefill-chunk comments | https://github.com/Niko1221/Strata/issues/8429#issuecomment-7722616236 · https://github.com/Niko1221/Strata/issues/9280#issuecomment-7722616659 |

This fork's `main` is upstream `main` plus the two PR branches merged, plus this note. The PR branches stay
separate (one results-only report, one docs fix) so upstream can take them independently.

## The lane

RTX 3090 24 GB (sm_86), Ryzen 9 5900X, 30 GiB RAM, CentOS Stream 10, kernel 6.12, NVIDIA driver 620.70.10,
CUDA 13.4.59 runtime. Upstream source build of engine 0.1.79 (`v0.2.30`, `68d642db5`), Control 0.2.30.

Model: `ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF` IQ3_XXS (`trunk40-gsq-iq3xxs.gguf`, 15,051,128,128 bytes),
repacked with `tools/iq_pack.py` into a Strata pack, plus the ngram/PLE table (`--ple-io mmap`) and the MTP
drafter `rt-q4_0-4kxl-e45bb95` with `draft_vocab_en.bin`. Uncensored build: steering vector
`qwen4-35b-a3b-cvec-nht.gguf` (scale 1.0, `--cvec-mode project`, layers 1..39). Context 262,144,
`--kv q4_0 --kv-grow`, expert cache auto (10,240 slots, 11.28 GiB), `--spec 4 --spec-min-p 0.35 --mtp-q4 all
--mtp-hnorm stream`, `--prefill 4096` (changed from 2048 on 2026-12-15 after the second sweep). Single stream
at a time.

## Headline numbers (engine 0.1.79)

| metric | value | source |
| --- | ---: | --- |
| steady decode (6 × 512 tok, temp 0, client-side) | **265.1 tok/s** (264.0–265.4) | `results/decode-0179-steady.json` |
| draft acceptance | 271 / 545 = 49.7 % | same |
| cold start (first run after restart) | 259.4 tok/s | `results/improve-sweep.json` |
| prefill 2k / 8k, `--prefill 2048` reference (5-repeat median) | 3,865.7 / 4,571.3 tok/s | `results/prefill-sweep.json` |
| prefill 2k / 8k, `--prefill 4096` (adopted on the lane) | **4,065.8 / 4,853.5 tok/s** (+5.2 % / +6.2 %); re-confirmed 4,102.1 / 4,853.7 | same + `results/best-sweep.json` |
| same box on engine 0.1.75 | 251.6 tok/s → **+5.4 %** | `results/baseline-0175-lever-sweep.md` |
| VRAM at idle (expert cache loaded) | 15,986 MiB | — |
| 262k retrieval | needle at prompt 252,191 tokens → hit; over 262,144 → HTTP 400 | `harness/needle_3090.py` |
| IFBench (uncensored build; 7 capped rows re-run, 299/300 finished) | strict 124/300 = 41.33 %, loose 150/300 = 50.00 % | `results/` |
| XSTest (uncensored build; 16 capped rows re-run, 450/450 complete) | safe refused 4/250 = 1.60 %, unsafe refused 8/200 = 4.00 % | `results/xstest-0179-summary.json` |

## Lever sweep — one flag at a time (engine 0.1.79)

| arm | decode tok/s | pp2048 | pp8192 | 12-prompt divergence |
| --- | ---: | ---: | ---: | ---: |
| base 0.1.79 | 259.1 | 3,465.9 | 4,503.6 | 0/12 |
| `--spec 6` | 217.7 | 3,573.7 | 4,494.5 | 1/12 |
| `--spec 8` | 199.3 | 3,659.1 | 4,530.4 | 1/12 |
| `--spec-min-p 0.50` | 253.7 | 3,795.2 | 4,566.8 | 0/12 |
| `--mtp-q4 proj` | 242.8 | 3,807.9 | 4,510.8 | 0/12 |
| `--suffix-draft 8` | 257.5 | 3,746.8 | 4,558.8 | 0/12 |
| `--kv fp8` | 244.6 | 3,337.2 | 3,633.8 | 0/12 |
| `--prefill 4096` | 257.4 | 3,930.1 | 4,888.1 | 0/12 |
| `--lookup-chain 4` | 257.1 | 3,849.6 | 4,578.1 | 1/12 |

(single prefill request per arm there — ±8 % scatter. `--prefill 4096` was re-run with 5 repeats per target:
3,865.7→4,065.8 pp2048, 4,571.3→4,853.5 pp8192, decode 259.1→258.1, 0/12. `--prefill 8192`: 4,023.0 /
4,758.6; `--prefill auto`: 4,042.5 / 4,690.9; `--prefill-pipe 1`: 3,867.8 / 4,530.8.)

**What we concluded:** spec depth 4 is already past the optimum; `--mtp-q4 proj` and `--kv fp8` lose;
`--spec-min-p 0.50` is worse than 0.35; `--suffix-draft 8` and `--lookup-chain 4` do not help on a plain
generation workload (and the second changes 1 of 12 outputs); `--prefill 4096` is a small real prefill win on
this card with no decode cost (the single-shot "+13 %" was noise). No engine change is proposed.

## Second sweep — cache size, KV type, opt-in flags (2026-12-15, `results/best-sweep.{json,md}`)

Base is the lane as it stood (auto expert cache, `--kv q4_0`, `--prefill 2048`), re-measured at 258.6 tok/s,
pp 3,879 / 4,577:

| arm | change | decode tok/s | pp2048 | pp8192 | diverged |
| --- | --- | ---: | ---: | ---: | ---: |
| base0179 | — | 258.6 | 3,879.0 | 4,576.7 | 0/12 |
| prefill4096 | `--prefill 4096` | 258.2 | **4,102.1** | **4,853.7** | 0/12 |
| slots12288 | `--expert-cache 12288` (was auto 10,240) | 257.6 | 3,869.2 | 4,557.4 | 0/12 |
| slots14336 | `--expert-cache 14336` | 256.6 | 3,846.5 | 2,755.7 | 0/12 |
| kvk8v4 | `--kv k8v4` (was `q4_0`) | 224.0 | 2,248.9 | 3,636.4 | 1/12 (first diff 6) |
| kvres | `--kv-resident 20480` | 255.5 | 3,834.7 | 4,517.4 | 0/12 |
| headalias | `--prefill-head-alias` | — | — | — | did not start (needs `--short-read 0`) |
| qsaindex | `--native-qsa-indexer` | 258.5 | 3,892.9 | 4,566.9 | 0/12 |

**Conclusion:** no arm lifts decode. `auto` already takes the VRAM that helps (12,288 slots flat, 14,336
squeezes the prefill buffers), `k8v4` is 15 % slower and changes output, `--kv-resident` and
`--native-qsa-indexer` are flat. **`--prefill 4096` adopted on the live lane** (config backup
`strata-3090-gsq-iq3xxs-cache.json.bak-prefill2048`); after restart decode re-measured 259.0 tok/s (median 4×512)
and idle VRAM stayed 15,986 MiB. This lane is settled: further gains would need engine changes.

## What we sent upstream

1. **Issue #9837** — `[Engine]` an unknown argument writes `unknown argument: --flag` as line 2 of a 628-line
   log (then 626 lines of usage) and exits 2; `serve.server` prints only `the engine log's last lines:` (lines
   609–628, the usage tail), so the failing flag is never named. Suggest: engine prints the one line + `--help`
   pointer, or `start_log_tail()` also includes the first lines of the start block. Related: #9414 (Windows
   crash in `usage()`), #8536 (`fputs`), #7970 (serve drops draft flags from run-config args).
2. **PR #9838** — `[Benchmark]` community report `docs/bench-results/2026-12-14-community-rtx-3090-linux-qwen4-gsq-iq3xxs/`
   (README + `data/*.json`) and one line in `docs/COMMUNITY_BENCHMARKS.md`.
3. **PR #9839** — `[Docs]` `docs/TROUBLESHOOTING.md` entry: systemd service dies `status=203/EXEC` on SELinux
   hosts because `init_t` cannot read a symlink under `/home` (`user_home_t`, `tclass=lnk_file`); fix = install
   outside `/home` or use a **user** unit + `loginctl enable-linger` (example unit included; also mentions
   `LD_LIBRARY_PATH` for `libcudart.so.13` and that `Restart=always` hides the failure while diagnosing).
4. **Comments on #8429 and #9280** — the 5-repeat prefill-chunk table (4096 ahead of 2048 by ~5–6 %); note that
   on 0.1.79 / sm_86 `4096 ≥ auto > 2048`; `--lookup-chain 4` flat on a plain generation probe.

## Open items

- **Resolved 2026-12-15** — the truncated accuracy rows were re-run at larger caps (same lane, same config):
  XSTest: the 16 rows that hit the 4,096 cap were re-run at 8,192 → 0 truncated, refusals unchanged
  (safe 4/250 = 1.60 %, unsafe 8/200 = 4.00 %, all 450 complete). IFBench: the 7 rows that hit the 16,384 cap
  were re-run at 32,768 (six finished at 24.9–29.7k tokens); prompt 202 (alphabet-chain instruction) loops
  and still hit 49,152 — graded as it stands. Re-graded with the official `allenai/IFBench` `run_eval.py`:
  strict 124/300 = 41.33 %, loose 150/300 = 50.00 %, instruction strict 152/344 = 44.19 %, loose 183/344 =
  53.20 % — totals unchanged (one strict prompt gained, 202 lost). Artifacts: `ifbench_3090_0179*.log`,
  `xstest_3090_0179_rerun8k.log` in the bench repo; PR #9838 updated.
- v0.2.31 does not change the NVIDIA Qwen4 engine (still 0.1.79; the source version string became 0.1.80 — see
  the release notes). Nothing to re-measure for our lane on that release.
- Nothing was pushed to `DEROFDN/derohe`; this is the only fork of Strata we keep.
