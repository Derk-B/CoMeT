# Handoff: CoMeT distance-based 3D-DRAM latency work

Context for an AI coding agent continuing this work. Branch: `dram-latency`. **Nothing below is committed yet.**

## Project
CoMeT = Sniper (perf sim) + CACTI-3DD (DRAM timing) + HotSpot (thermal). The research looks at 3D-stacked DRAM, and specifically at
how DRAM access latency changes with the **distance a signal travels** (vertical TSVs + horizontal wires, core → bank).
Out of scope: congestion, memory-controller scheduling (Sniper has no real MC/FR-FCFS; DRAM uses a constant
perf model plus a `history_list` queue model).

## Build/run environment
- Build and run **inside Docker** (`cd docker && make run`). The image is `ubuntu:20.04-sniper-derk`. Sniper's Makefiles need Python 2, which the host lacks.
- In the container you **must** `export HOME=/home/derk`, because `--user` sets HOME=/.
- Run experiments: `cd simulationcontrol && python3 run.py` (inside the container).
- Do not run simulations in parallel without staggering them. Every CACTI run rewrites the shared `config_cacti/cacti-customized.cfg`, so parallel runs race on it.
- Host CPU is hybrid Intel (P/E cores). For `perf`, use `taskset` to the P-cores and count `cpu_core/instructions/u`.

## Latency baseline (from CACTI, in ns)
t_RCD 5.43, t_RAS 12.11, t_RC 14.40, t_CAS 18.24, t_RP 2.99, TSV total 0.708 (8 dies, ≈0.088 per die),
horizontal center-stripe 2.692 and bank-bus 2.692 (worst case).
`simulator.cc` computes final DRAM latency as t_RC + TSV_latency + burst·(1000/bus_freq) ≈ 25.1 ns.
This is **not** a double count. t_RC includes the TSV once (command going up), and TSV_latency is the data coming back down.

## Changes made (uncommitted)
1. **CACTI** (git submodule `cacti/`, needs its own commit). The files are `uca.h/.cc`, `cacti_interface.h`, `Ucache.cc` and `io.cc`.
   They export `delay_hor_center_stripe` and `delay_hor_bank_bus` (from `membus_RAS->center_stripe/bank_bus->delay`) as the last two CSV columns.
2. `common/system/simulator.cc` `makeConfig` reads those columns (`keys[34]`, `keys[35]`) when `keys.size() >= 36`.
3. `common/performance_model/dram_perf_model_constant.{h,cc}`. This adds the feature flag `perf_model/dram/location_latency/mode`, with these modes:
   - `none`: baseline.
   - `tsv`: saving = 2·TSV·(1 − crossings/banks_in_z).
   - `tsv_horizontal`: the `tsv` saving, plus stripe_worst·(1−relDist(x)) and bus_worst·(1−relDist(y)), where relDist = |i+0.5−n/2|/((n−1)/2). TSVs are assumed to arrive at the die center, as in the CACTI paper figure.
   - `core_to_bank`: 3D stack only. Latency depends on the requesting core's (x,y,layer) and on the bank. It includes vertical + horizontal distance, computed per core×bank in `m_location_adjust_fs`.
   - Bank id = z·bx·by + x·by + y. Core id = z·cx·cy + x·cy + y.
   - Crossings: in a 3D stack (cores on top) it is banks_in_z − layer. In 3Dmem/2.5D (logic die below) it is layer+1.
   - Not applied to LOW_POWER banks. New stat: `dram.total-device-latency`.
   - The old PR #33 `xyz_latency` (multiplicative factor) is judged physically unsound and set to `enabled = false`.
4. `common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc`. `perf_model/dram/location_latency/force_layer`
   (−1 = off) remaps every bank to layer N: bank = N·banks_per_layer + bank % banks_per_layer. One layer is 128 MB.
5. `config/base.cfg`. It has config tags `locLatNone`, `locLatTSV`, `locLatTSVAndHorizontal`, `locLatCoreToBank` and `forceLayer0..7`.
   A run needs one `locLat*` tag, because no untagged default `mode` line is active.
6. **llama.cpp benchmark**:
   - `benchmarks/local/__init__.py` adds benchmark `llama`, with inputs test/small/medium.
     Env `LLAMA_BIN` defaults to `/home/derk/llama.cpp/build/bin/llama-simple`, and `LLAMA_MODEL` sets the model.
   - `/home/derk/llama.cpp/examples/simple/simple.cpp` has SimRoiStart/End (from `include/sim_api.h`) and a new `-t` threads option. It was built for Nehalem/SSE with no AVX.
   - `common/scheduler/scheduler_open.cc` and `simulationcontrol/runlib.py` add core-requirement entries for `local-llama` (4 or 8 threads).
     `runlib.run()` passes `--roi` for `local-llama*`.
   - `benchmarks/run-sniper`: fixed so a single app passes `--roi` to the backend. Before the fix, the ROI was ignored when started via run.py.
   - Harmless at the end of a run: the SIFT `emuClockGettime Assertion 'emulated' failed` message appears after ROI end, with rc=0.
7. **Architectures**:
   - `config/gainestown_3D_8core_2L.cfg` (shipped) gives 2×2×2 cores.
   - New `config/gainestown_3D_64core_4L.cfg` reproduces a paper setup: 4×4×4 cores over 8 DRAM layers, NUCA, 3D `emesh_hop_by_hop` "4:4:4", open scheduler with `preferred_core`.
   - New `config/hotspot/3D_64core_4L/` contains the floorplans, `stack.lcf` and `stack_hotspot.config`.
   - `simulationcontrol/config.py` selects the architecture, currently 4/4/4 + `gainestown_3D_64core_4L`.
8. `simulationcontrol/run.py`: `test_dyn_latency`, `test_llama_dyn_latency` (called from main).

## Key results so far
- blackscholes simsmall, 4 cores, avg DRAM latency: none 42.9 ns, tsv 42.3, tsv_horizontal 39.4–41.4, core_to_bank 39.4–43.0.
- llama medium-4, core_to_bank: device latency 23.57 vs 25.11 ns, so 1.54 ns saved (≈0.6 DRAM cycles @400 MHz, ≈5.5 CPU cycles).
- The 64-core config was validated with blackscholes simsmall-15 (rc=0, 277 s, temperatures 49–74 °C).
- canneal must be built first: `parsecmgmt -a build -p canneal -c gcc-sniper`. Only blackscholes, bodytrack, facesim, ferret and freqmine are built now.

## Open issues / possible next steps
- With `--roi`, the `3.0GHz constFreq` tag seems ignored and runs go at 3.6 GHz. Not investigated yet.
- With the mesh, `core_to_bank` might better measure from the memory-controller core instead of the requesting core.
- Parallelism tables stop at 16 (PARSEC/SPLASH) and at 4/8 (llama). Extend both `runlib.py` and `scheduler_open.cc` together.
- Research ideas discussed:
  - data placement trade-off of latency vs temperature
  - distance-aware thread mapping/migration
  - temperature-dependent wire latency
  - DTM-aware latency balancing
