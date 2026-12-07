# RESUME - state as of 2026-12-07 21:12 (machine shutdown)

Start a fresh session from this file. Do not load the old transcript.

## Shipped state (verified on disk at shutdown)

- Engine fork `duka/tinycoder-inference` (polaris) `git ls-remote origin`:
  `refs/heads/main = 902df3ed871414149f52813e8ab40e66e03315f7`,
  `refs/heads/tokenizer-locale-classic = 902df3ed...`, `refs/heads/exl3-k4-window = d1e2207...`.
- `/home/coder/tinycoder` `main` = `6f984fc` `fix: raise engine pin to locale-independent
  pretokenize 902df3e`, PUSHED to origin+github (`40faf03..6f984fc` on both), `CMakeLists.txt:96`
  `GIT_TAG` = `902df3ed...`, `HISTORY.md` line added, `RESUME.md` in the same commit.
- Configure at the new pin PASSES: `cmake -S . -B /tmp/opencode/tc-localepin
  -DCMAKE_CUDA_ARCHITECTURES=60;61;70` exit 0, FetchContent checked out `902df3e`.
- NOT DONE at shutdown: the P100 smoke. I killed the detached `tinycoder_core` build
  (pid 3851036, log `/mega/tmp/nq.LOCALEPUB/build.log`, sentinel
  `/mega/tmp/nq.LOCALEPUB/build.sentinel`) so the machine could power off cleanly - the
  sentinel was never written. First action in the fresh session: rebuild
  `--target tinycoder_core` there detached, then the smoke, expecting PROMPT_IDS `9707` and
  GEN_IDS `82334 198 2 997 366 9665 397 1067`.
- Engine clone note: `git checkout main` in `/mega/tmp/nq.LOCALE/engine` FAILS - `main` is
  checked out by worktree `/mega/tmp/nq.LOCALE/base` (clean at `6051005`); the ff-merge and
  push ran in that worktree instead.
- Chain on engine `main` since `66b60a9`: `d878bc0` sm_60 gate, `ac3969c` EXL3 K>=4 trellis
  window, `295561d` prefill twin `CUBLAS_OP_N`, `d1e2207` materialise fp16 twin, `e9cafe1`
  window test, `4957284` `cuda_arch_check`, `1146996` locale test, `6051005` `WILL_FAIL`
  marking, `902df3e` locale fix (3 commits, +8/-6, one file).

## Locale defect: FIXED at `902df3e`

- Mechanism SHIPPED: POSIX classes `[[:alpha:]_]`, `[[:digit:]]`, `\s`, `\S` normalised to
  explicit ASCII ranges in `src/cpp/core/Tokenizer.cpp:45-46,51-52`; the only `std::regex`
  construction is `:862` (consumers `:864-865`), so it no longer follows
  `std::locale::global()`.
- `imbue(std::locale::classic())` REJECTED with proof: it resets the automaton without
  recompiling, `/usr/include/c++/14/bits/regex.h:767-771`, and matched nothing. The
  ctor-taking-a-locale form does not exist in libstdc++ 15 (that attempt is commit `f2fb155`,
  build-failed, superseded).
- GREEN: `TokenizerLocaleTest.setvbuf_after_read` Passed unmarked
  (gtest case `TokenizerLocaleTest.EncodeIdsAreIndependentOfGlobalLocale`,
  `unit_tests/TokenizerLocaleTest.cpp:125`); `tinycoder_test` 83 pass / 0 fail UNFILTERED
  (133 ran, 50 model-skip); `cuda_arch_check` pass; Q8_0 default locale
  `/mega/tmp/nq.SQxFDK/qwen2.5-coder-0.5b-q8_0.gguf` = PROMPT_IDS `9707`, GEN_IDS
  `82334 198 2 997 366 9665 397 1067`; Cyrillic ids identical before/after; pretokenize
  pieces md5-identical across C.UTF-8 / en_US.UTF-8 / ru_RU.iso88595 / ru_RU.koi8r.
- `WILL_FAIL` + `LABELS known-defect` marking and the `tinycoder_test` `--gtest_filter`
  exclusion are REMOVED in the fix commits.
- Artifact: `/mega/tmp/nq.LOCALE/FIX-CANDIDATE.md`.

## CORRECTION to the upstream rationale (my earlier claim was wrong)

- Upstream `265eac2` does NOT fix our locale defect: it fixes gemma4/Nemotron SentencePiece
  marker ids (gate `usesSentencePieceMarker_` set only for gemma4), leaves its own regex site
  locale-dependent, and is disjoint from ours. Verdict `TAKE_BOTH`. Confidence 0.85. The
  claim I repeated came from `/mega/tmp/nq.UPSTREAM/AUDIT.md:57-59`, not from the code.
- Test-suite naming differs per clone: in `/mega/tmp/nq.LOCALE/engine` `EXL3Test.*` matches 0
  cases; the suites are `EXL3CodecTest` / `EXL3SafetensorsTest` / `EXL3LoaderTest` /
  `EXL3TokenizerTest` = 13 pass / 1 skip. The earlier "11 pass / 1 skip" came from
  `/mega/tmp/nq.TESTS`. Naming mismatch, not a regression.

## Merge experiment: UNPUSHED, needs a decision

- Clone `/mega/tmp/nq.MERGE/engine`, branch `merge-upstream-try`: merge commit `2390e61`
  (upstream `0676c21e99b424cf93990a076ccd0e3a9589c7af`, 73 upstream-only commits, merge-base
  `e64d20980cde5f9eae902003ffbc393060e00a75`) + filter patch `e9cfa06`. Nothing pushed:
  `origin/main` stayed `6051005` -> `902df3e` by the locale publish, not by the merge.
- Conflicts resolved: `src/cpp/core/cuda/exl3/EXL3Kernels.cu` (kept `exl3WindowAt` + trellis
  `__fsmr` path) and `tools/exl3_gpu_parity.cpp` (kept window-sweep cases). Our three fixes
  confirmed present after the merge.
- Blocker 1, FIXED: upstream's arch filter skipped every target below 75
  (`CMakeLists.txt` `foreach` with `if(_n MATCHES "^[0-9]+$" AND _n LESS 75) continue()`,
  ~`:243-249`), so a request of ONLY `60;61;70` left `_tc_kept` empty and died with
  `CMake Error at CMakeLists.txt:293` "none of the requested CUDA architectures ... can be
  produced by this toolkit ()". Proof it was the filter, not the toolkit: `nvcc -arch=sm_60`,
  `-arch=sm_61`, `-arch=sm_70` on a one-kernel file, each `rc=0` under nvcc 12.8 (only the
  arch-prior-to-75 deprecation warning). Upstream's table: `TINYCODER_ARCH_MIN_TOOLKIT`
  `"60=8.0" "61=8.0" "70=9.0" ...` (~`:186-189`); probe `tc_arch_targetable` compiles a cubin,
  cache keyed by compiler MD5 + arch.
- Blocker 2, OPEN at shutdown: full `cmake --build` (tests ON, arch `60;61;70`) FAILED,
  `BUILD2_EXIT=2`, `cfg_rc=0`, `tinycoder_core` built at 38%, then
  `gmake: *** [Makefile:146: all] Ошибка 2`. Cause: `tools/int8_q4k_stage_probe.cu:39-54` is
  `#if __CUDA_ARCH__ >= 800` / `#else` (four `mma.sync.aligned.m8n8k16.row.col.s32.s8.s8.s32`
  at `:46-52`) / `#endif` - the `#else` branch emits m8n8k16 for every arch BELOW 800, so
  sm_60/61/70 get PTX with `mma` and ptxas dies: `ptxas .../int8_q4k_stage_probe.compute_60.ptx,
  line 156; error : Feature 'mma' requires .target sm_70 or higher` and
  `Feature '.m8n8k16' requires .target sm_75 or higher`. Target declared in
  `unit_tests/CMakeLists.txt:170-174` (plain `add_executable`, no `EXCLUDE_FROM_ALL`, no arch
  gate) so it is part of `all`. PRE-EXISTING at pin `6051005` (file present at `410cb59`),
  NOT caused by the merge - earlier builds passed only because they built named targets
  (`--target tinycoder_core tinycoder_test`). Fix directions, pick the smallest: gate the asm
  `#elif __CUDA_ARCH__ >= 750` and make the kernel a no-op below 750 (the probe prints SKIP
  under 80 already at `:279`), or add `EXCLUDE_FROM_ALL` for sub-75.
- My merge verdict as of shutdown: take the merge, on two grounds only - upstream's
  toolkit-probe arch table and the gemma4 SPM fix - NOT on the locale fix. Requires the
  `e9cfa06` filter patch plus the probe fix, plus a green suite.

## Open work, in priority order

1. Run the P100 smoke at pin `902df3e` - the commit `6f984fc` already landed and is pushed,
   so only the smoke is missing (build `tinycoder_core` in `/tmp/opencode/tc-localepin`).
2. Resolve `int8_q4k_stage_probe` on sub-75 archs, then a full `cmake --build` at the pin
   (full `all`, not named targets) - this is the check that has NEVER passed on P100 archs.
3. Merge decision: land `merge-upstream-try` on `main` and raise the pin to it, after the
   suite is green (locale 6/6, EXL3 13 pass/1 skip, `cuda_arch_check` with
   `sm_60 sm_61 sm_70`, `ctest`, `tinycoder_test` unfiltered, Q8_0 `82334 198 2 997...`,
   EXL3 prefill-vs-decode diffs 0 at 2/56/207/1030).
4. V100 CUDA-graph decode crash - root cause unknown; `TINYCODER_GPU_GRAPH=0` is a
   workaround, not a fix.
5. Prefill sublinearity at 4096 tokens - cause UNKNOWN, unmeasured since the pin moves.
6. sm_61 compiled and present in the fatbin, never executed (no sm_61 hardware).
7. Deferred tests, not written: TSFN stress, CUDA-graph parity, sm_60 compile-time.
8. `docs/nanoquant/wakeup.md` watcher: a `setsid`-detached watcher gives NO completion
   notification; use a backgrounded SHELL command
   (`bash -c 'for i in $(seq 1 400); do [ -s sentinel ] && break; sleep 5; done'`) so the
   notification arrives by itself. `grep -c` with 0 matches exits 1 - not a failure.

## Facts worth not re-deriving

- Attention: fused warp-attention kernels on every arch -
  `include/gpu/GpuAttentionKernels.hpp` `kWarpAttention:212`, `kWarpAttentionPos:538`,
  `kWarpAttentionSplit:626`, online softmax `:35,734`, `__shfl_sync:43`, `fmaf:91-118,280`,
  no `__CUDA_ARCH__` gate; launched at `GPUComputeForward.cu:1407,4039-4065`. sm_75 gate is
  int8 tensor-core GEMM only (`Int8Mma.cuh:121` Volta, `:882` Ampere). Tensor-core fp16
  prefill `GPUComputeForward.cu:3943-3969` is shape-gated. `README.md:107,259,270` corrected
  in `9d9b3c7`; upstream `README.md:106` is weaker.
- EXL3 checkpoints load as an HF safetensors DIRECTORY, not GGUF
  (`src/cpp/core/EXL3Loader.cpp:668-731`), weights `/mega/tmp/nq.EXL3W/models/`;
  `turboderp/Llama-3.2-1B-Instruct-exl3` is unsupported (`EXL3Loader.cpp:488`).
- K>=4 codebook indexing needs the circular 16-bit trellis window; the CPU oracle
  `EXL3Codec.cpp:135` shared the bug, which is why element parity passed while generation
  gave `code=79360`.
- `cuda_arch_check` exists because `highest_compiled_arch` silently lowers P100 to sm_50 when
  `60` is missing from `CMAKE_CUDA_ARCHITECTURES`.
- Upstream main repo `mgorshkov/tinycoder` is OUR ANCESTOR (30 ahead, 0 behind, no
  upstream-only commits) - no main-repo merge needed.
- `std::simd` verdict WATCH: `/opt/gcc-latest` GCC 17.0.0 does not compile `std::simd<float>`;
  host has `fma avx2` only. CppCon/Apollo/Tile sweeps: `APOLLO_FP16: none`, P100 patch harvest
  `APPLY: 0`, `CUDA_Tile` floor is sm_80 + CUDA 13.3 (nvcc 12.8.93 rejects `--enable-tile`).

## Remotes and rules

`origin` = polaris (`duka/tinycoder`), `github` = `GuramDuka/tinycoder`,
`upstream` = `mgorshkov/tinycoder` (fetch/merge only). Engine fork
`https://polaris.root.sx/code/duka/tinycoder-inference.git`; engine upstream
`https://github.com/mgorshkov/tinycoder-inference.git`. Push only origin+github; never
rebase, never force, never `-A`, never amend. Commit and push at every task boundary.
Devices: V100 = 0, P100 = 1 and 2; driver 580.196.07, nvcc 12.8.93. Scratch: `/mega/tmp/nq.*`
(never `/mega/tmp/bloomery`), builds under `/tmp/opencode`. Runtime smoke always
`CUDA_VISIBLE_DEVICES=1 TINYCODER_GPU_GRAPH=0`.
