# RESUME - state as of 2026-12-07 20:10

Start a fresh session from this file. Do not load the old transcript.

## Shipped state (verified on disk)

- `/home/coder/tinycoder` `main` = `769bcc10262abf12103fde948776cc404b53af97`, pushed to
  `origin` (polaris) and `github`; both `ls-remote main` = `769bcc1`.
- Engine pin `CMakeLists.txt:96` `GIT_TAG` = `6051005053e0cbd58d9d44c5f50120db721acbc0`.
- Engine fork `duka/tinycoder-inference` on polaris: `main` = `6051005`,
  `exl3-k4-window` = `d1e2207`.
- Chain on engine `main` since the old pin `66b60a9`: `d878bc0` sm_60 gate, `ac3969c`
  K>=4 codebook window, `295561d` prefill twin read as `CUBLAS_OP_N`, `d1e2207`
  materialise the fp16 twin, `e9cafe1` EXL3 window test, `4957284` `cuda_arch_check`,
  `1146996` locale test, `6051005` mark locale case `WILL_FAIL` + `LABELS known-defect`.
- Configure at the new pin passes (`/tmp/opencode/tc-pin2`, arch `60;61;70`), FetchContent
  checks out `6051005`. `BUILD_TESTS` is forced OFF in tinycoder, so the engine tests run
  standalone in the engine repo, not from this build.
- Suite at the pin: `cuda_arch_check` pass (fatbin `sm_60 sm_61 sm_70`), `EXL3Test`
  11 pass / 1 skip, `TokenizerLocaleTest` 5 pass + 1 expected-fail, `ctest` 3/3,
  `tinycoder_test` 82 pass / 50 model-skip / 0 fail.
- Runtime at the pin: Q8_0 greedy begins `82334 198 2 997 366 9665 397 1067`, identical on
  P100 and V100; EXL3 prefill-vs-decode diffs 0 at prompt lengths 2/56/207/1030, text
  `return a + b` on both GPUs. Run with `TINYCODER_GPU_GRAPH=0` (V100 graph decode crashes).

## Open work, in priority order

1. Tokenizer locale defect, REAL mechanism (my earlier `setvbuf`/`EINVAL` framing is
   refuted): `src/cpp/core/Tokenizer.cpp:857` builds
   `std::regex pattern(pretokenizeRegex_, std::regex::ECMAScript)` with no imbued locale, so
   `[[:alpha:]]` in `QWEN2_PATTERN` (`Tokenizer.cpp:45-46`) follows `std::locale::global()`.
   Observed at `unit_tests/TokenizerLocaleTest.cpp:169`: `ru_RU.iso88595`/`koi8r` give
   `{258,176}` instead of `{97,208,176}`. Fix direction: construct the regex with an
   explicit classic/ASCII locale, independent of the global locale. Unmark `WILL_FAIL` when
   fixed. Detail: `/mega/tmp/nq.TESTS/defect.md`.
2. Deferred tests, not written: TSFN stress, CUDA-graph parity, sm_60 compile-time.
3. V100 CUDA-graph decode crash - root cause unknown; `TINYCODER_GPU_GRAPH=0` is the
   workaround, not a fix.
4. Prefill sublinearity at 4096 tokens - cause UNKNOWN, not measured since the pin bump.
5. sm_61 never executed (no sm_61 hardware here); it is compiled and present in the fatbin.

## Facts worth not re-deriving

- Attention: flash-style fused kernels exist on every arch, `include/gpu/GpuAttentionKernels.hpp`
  `kWarpAttention:212`, `kWarpAttentionPos:538`, `kWarpAttentionSplit:626`, online softmax
  `:35,734`, `__shfl_sync:43`, FMA via `fmaf:91-118,280`, NO `__CUDA_ARCH__` gate. Launched at
  `GPUComputeForward.cu:1407, 4039-4065`. sm_75 gate is int8 tensor-core GEMM only
  (`CMakeLists.txt:157-161`, `Int8Mma.cuh:121` Volta, `:882` Ampere). Tensor-core fp16 prefill
  `GPUComputeForward.cu:3943-3969` is shape-gated (`architecture==0 && hd==128 &&
  seqLen<=attnGemmCap`), sm_70+ is implicit via fp16 tensor cores, not a literal arch check.
  `README.md` lines 107/259/270 corrected in `9d9b3c7`.
- EXL3 checkpoints load as an HF safetensors DIRECTORY, not GGUF
  (`src/cpp/core/EXL3Loader.cpp:668-731`); weights at `/mega/tmp/nq.EXL3W/models/`.
- K>=4 codebook indexing needs the circular 16-bit trellis window; the CPU oracle
  `EXL3Codec.cpp:135` shared the same bug, which is why element parity passed while
  generation was garbage (`code=79360`).
- `cuda_arch_check` exists because `highest_compiled_arch`
  (`ggml/src/ggml-cuda/common.cuh:157-167`) silently lowers P100 to sm_50 when `60` is
  missing from `CMAKE_CUDA_ARCHITECTURES`.
- `std::simd` verdict: WATCH. GCC 17.0.0 at `/opt/gcc-latest` does not compile
  `std::simd<float>`; host has only `fma avx2`.

## Lessons from this session

- An agent's count against an assumed repo is not evidence: use `git apply --check` /
  `git merge-base` against the exact pinned HEAD.
- A test branch pushed to a local-path remote looks published: check `git ls-remote` on the
  real host before claiming a landing.
- My "materialiseF16 does not belong at `GpuGemmDispatch.hpp:328`" conclusion was wrong:
  the soup came from the layout fault, not from materialisation. Do not revert it.
- A talk's "within 10%" is a target, not a measurement.

## Remotes and rules

`origin` = polaris (`duka/tinycoder`), `github` = `GuramDuka/tinycoder`,
`upstream` = `mgorshkov/tinycoder` (fetch/merge only). Push only origin+github; never
rebase, never force, never `-A`. Commit and push at every task boundary. Devices: V100 = 0,
P100 = 1 and 2; driver 580.196.07, nvcc 12.8.93. Scratch: `/mega/tmp/nq.*`, never
`/mega/tmp/bloomery`.
