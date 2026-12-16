# Hash Lab — optimize, update, better design

## Intent / why
Hash Lab is the public showcase of ПСМ lab 2 (variant 5): a Qt6/C++ GUI driving a
Python (`multiprocessing`) and a Rust (threads) brute-force engine that speak a
`RATE/PROGRESS/DONE/ERROR` text protocol. The owner wants it to look and run
better without changing the lab's teaching point (processes vs threads) or the
protocol.

## Goals
- Real engine speedups, measured before/after on a reproducible throughput test.
- A sharper GUI: tighter type scale and spacing, a proper highlighted result
  panel (found password + elapsed time + copy affordance), a live throughput
  readout. Stays one-file Qt, same dark theme.
- Remove the vertical scrollbar on the right of the window (user request).

## Non-goals / anti-goals
- No change to the stdout protocol or the process-vs-thread design.
- No new runtime dependencies for the engines (keep std threads / stdlib mp).
- Not pushing to the public repo or opening a PR without asking (local branch only).
- No GPU/rayon rewrite — the lab is about manual parallelism.

## Constraints
- Build on Fedora via the zig-cc shim for Qt; Rust via the zig link shim.
- One game/heavy process at a time; benchmarks are CPU-bound, single process.

## Approaches considered
1. **Micro-tune buffer reuse only** — the earlier attempt; ~1%, not worth it alone.
2. **Hoist algorithm dispatch out of the hot loop** (chosen) — resolve the hash
   algorithm once to a typed function (Rust) / direct constructor (Python) so the
   ~2e9 inner iterations stop re-matching the algorithm string. Combine with
   candidate buffer reuse + odometer increment in Rust. Real, measurable, keeps
   the architecture.
3. Full rewrite with SIMD/GPU — rejected: off-topic for the lab, heavy deps.

## The how (decided)
- **Rust**: resolve `algorithm` once to a `fn(&[u8], &[u8]) -> bool` (or enum);
  reuse one `Vec<u8>`/`String` candidate buffer per thread and mutate only the
  changed positions (odometer) instead of re-building from scratch each step.
- **Python**: resolve the hash constructor once (`hashlib.new(name)` → bound
  constructor like `hashlib.blake2s`) outside the loop; keep `multiprocessing`
  and the first-character keyspace split unchanged.
- **Measure**: time each engine over a fixed keyspace with a target not in the
  space (full sweep) and report `checked / elapsed` h/s before vs after.
- **GUI** (`src/main.cpp`): remove the vertical scrollbar
  (`setVerticalScrollBarPolicy(AlwaysOff)`); refine spacing/type; make the result
  (password + elapsed) a highlighted panel with a copy button; show a live
  hashes/s figure. Keep theme, layout order, and widgets otherwise intact.

## Left to the builder
- Exact QSS values and the result-panel layout, within the existing dark theme.
- Benchmark keyspace size (small enough to run quickly, large enough to be stable).
