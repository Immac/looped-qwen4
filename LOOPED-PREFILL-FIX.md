# Looped-Qwen4 fork — adaptive early-exit + shared-weight expert copy (2026-12-28)

Branch: `looped-prefill-fix-20261228` (base: llama.cpp 4066b9d + qwen4exp-loop.patch,
diverged from internet-projects/looped-qwen4 main which carries release tooling).

## What's in it

1. **Adaptive loop (Rapid-MLX port)** — per-token pass selection from a pass-0
   syndrome (`hc - ||sum_a unit(stream_a)||^2 / hc`, hc=4), Schmitt hysteresis
   ±0.25, prefill chunks pick passes from the previous chunk's mean syndrome.
   Knobs: `--override-kv qwen4exp.loop.adaptive=int:1,qwen4exp.loop.tau1=float:X,qwen4exp.loop.tau2=float:Y`.
   Telemetry every 64 tokens at ERROR level. T=1 is bit-identical to stock.
   Bench (Dell P40, Qwen4-35B-A3B UD-Q2_K_XL + looped adapter v2.2, taus 2.65/2.72):
   decode 34-41 t/s (stock T=1: 34), prefill 235-455 (stock: 537), tools 9/10,
   tasks 7/8 at identical tokens-per-correct, needle-16k PASS.

2. **Shared-weight expert copy fix** — `sched_copy_experts` used to bail out
   (`return false`) for models with shared loop weights, forcing synchronous
   per-split expert copies during prefill. Now: shared-weight models treat every
   expert as used (sound across loop passes, since the callback only sees the
   first split's ids); non-shared keeps the original single-ids path.
   Combined with `--moe-cache-mib 8000` (prefill never reads the moe cache;
   the 14 GiB default + 72-slot caches overcommit 24 GiB VRAM under UVM),
   loop prefill went 126-170 -> 235-455 t/s.

## Known broken / open

- **Plain-graph (`--loop 1`) prefill regressed 560 -> 57 t/s** in this tree, and
  survives a verbatim revert of the ids logic — cause not localized. Bisect from
  here: `ea5f67b03` is the first commit with the regression present.
- Loop-build repeat-run prefill collapses (455 first run -> 42-43 after);
  happens with `--moe-cache-mib 0` too.
- `--loop 1` without `--loop-file` SIGFPEs (upstream fork bug, untouched).
- INFO-level logs from qwen4exp.cpp never reach the server log (telemetry is
  ERROR-level on purpose).

## Update 2026-12-28 (post a7b4ab907)
- Repeat-run prefill collapse: RESOLVED as bench artifact + bank warmth. speed_chat now
  nonce'd; steady state flat (soak 556-564 x5). Container cold starts can land ~38
  (UVM residency at startup); warm starts match host (517-558).
- Promoted to llama-swap roster as looped-qwen4-35b (np2, q4_0 KV, 14 GiB bank).
  Do NOT add --mmproj here: it pins ~2 GiB and evicts the MoE bank on a 24 GiB card.

## Final findings (2026-12-29)

- Roster: looped-qwen4-35b is an ON-DEMAND lane (long-context retrieval / throughput);
  stock qwen4-35b-a3b is the default/pi lane. Config: -ctk q8_0 -ctv q8_0 -c 262144
  -np 2 --moe-cache-mib 14336 --loop 3 + adaptive taus 2.65/2.72. NO --mmproj (pins
  ~2 GiB, evicts the MoE bank on a 24 GiB card).
- Bench (2026-12-28): prefill 742.8 / decode 40.7 t/s; needle-16k PASS 23.8s;
  needle-64k PASS 305.9 t/s; tools 9/10 (c5 judgement coin flip); tasks 7/8 in 57.8s.
  Stock: 679.8 / 38.8; needle-16k 32s; needle-64k PASS 213s; tools 10/10; tasks 33.9s.
- Adaptive early-exit == fixed-3-pass quality (7/8, needle PASS) at 4.7x less wall.
- Published controlled re-test (tiltastech, Dec 7): looped ties stock overall
  (82.6 vs 82.0), halves thinking tokens on structured tasks, no hard-math gain.
  The P40 pays the per-pass tax (cpu-moe + UVM, no MTP): tasks wall 57.8 vs 33.9.
- Judgement probe (8 incidents): looped escalate 3 / approve 5 (defensible);
  stock approve 6 / escalate 2 and answers APPROVE on c5's twin. Without an explicit
  "one tool call" instruction the looped arm sometimes answers in prose.
- Ops: systemd-oomd kills on swap pressure and poisons mid-bench numbers (274s tasks
  run was an oom corpse); speed_chat must nonce prompts (LCP cache tail faked a 10x
  regression); cold-start slowness is MoE-bank residency, mitigated by a 60s host
  warm timer (post-reload first request 549.9 t/s).
