# RESUME - Tinycoder SM60/61/70 and EXL3

Session rotated 2026-12-04 after the proxy refused the request: `body ~202796 tok`
(floor `811182B/4`) against a 200000 window. That is terminal; do not retry in place.

## Objectives (still open)

1. m00070: make the project build and run on SM60, SM61, SM70.
2. m00132: patch the engine in our own fork (`duka/tinycoder-inference`), not locally.
3. m00271 (user decision, verbatim: "Сначала веса, потом порт"): EXL3 on Pascal after
   real weights exist and quality can be measured.

## Achieved and verified

- sm_60/61/70 build: `BUILD60: PASS`; the blocker was ptxas
  `Instruction 'dp4a' requires .target sm_61` (`include/gpu/GpuGemvPQ2_0.hpp`);
  9 files got arch guards/scalar fallbacks; fork `0dd62be`, our commit `5eb4fa1`.
- P100 and V100 both run the Q8_0 0.5B model with identical tokens
  (`[82334,198,2,997]`); P100 46.03 tok/s, V100 183.66 tok/s (128 tokens, mean of 3,
  commit `a6a807c`). V100 requires `TINYCODER_GPU_GRAPH=0` - CUDA-graph capture
  still SIGSEGVs on sm_70 (unfixed).
- The intermittent SIGSEGV was a host bug, not arch: `src/cpp/bridge/Bridge.cpp:277`
  captured a stack `bool shouldContinue` into a `ThreadSafeFunction`. Fix `9a9f4b0`,
  fork `66b60a9`: 62/150 SIGSEGV before, 0/300 after.
- Maya EXL3 win path fixed and reproduced on disk: `/mega/tmp/nq.EXL3REPRO/`
  (`ok (0 failures, 0 launch errors)`), commit `024f9da`.

## EXL3 on Pascal - state at rotation

- Loader proven on real weights: `Volko76/Qwen2.5-Coder-0.5B-Instruct-exl3` at
  `/mega/tmp/nq.EXL3W/models/`; 169 matrices (168x K=4, `lm_head` K=6), codebook
  3INST. The engine loads exllamav3 checkpoints natively as an HF directory; no
  converter is needed (`src/cpp/core/EXL3Loader.cpp:668-731`).
- Gate narrowed in the fork: `requireSm75 -> requireSm60` at `uploadLinear`,
  `reconstruct`, `gemv`, `materializeF16Ex`, `gemvFused`; `gemmFusedRawLaunch` keeps
  `requireSm75` (mma prefill, already off). Fork commit `d878bc0` (LOCAL, NOT PUSHED).
- Per-matrix parity PASSES on P100 and V100: 324 `[PASS]`, K=4 and K=6
  `matrix parity maxAbsDiff=0.000000`, `fused gemv output is non-zero (maxAbs=17.511600)`.
  Logs `/mega/tmp/nq.EXL3PORT/parity_both.log`, `geom70.log`.
- MODEL-LEVEL FAILURE (AC4): greedy generation locks onto token id 79360 ("MSN") on
  BOTH arches; logits finite, range [-99.86, 104.43]. Also slow: P100 38.32 tok/s
  (vs 46.03 Q8_0), V100 63.46 (vs 183.66). Same failure on two arches means the cause
  is arch-independent - suspect the matrix-to-model glue (single `exl3F16_` scratch at
  `GPUComputeForward.cu:160-166`, overwritten per matrix; sign/mask buffers
  `leftH128:991-1029`, `rightH128:1015-1029`, `uploadSigns` ~2857).
- Our repo is NOT broken and NOT pinned to this: commit `2e8cca3` only records WIP in
  `docs/nanoquant/HISTORY.md`; the engine pin is unchanged at `66b60a9`.
- Debugger `ses_dbdf4073bffeRdFjCoiXvBFlQh` was dispatched to discriminate: force the
  decode path through materialised F16 + cuBLAS; if coherent there, the defect is in
  the fused-gemv glue. Deliverable `/mega/tmp/nq.EXL3DBG/root-cause.md`. CHECK THAT
  FILE FIRST - it may already contain the root cause.

## EXL3 ROOT CAUSE (found by the debugger, report
## `/mega/tmp/nq.EXL3DBG/root-cause.md`, conf 0.88)

Both routes garbage (`ROUTE_MAT: garbage`, `ROUTE_FUSED: garbage`), so the defect is
not the fused-gemv glue. `EXL3Kernels.cu:1580-1581`
`sDec[warp][c_perm[j]] = decodeCode(unpackCode(tp,K,j),CB)` feeds a bare K-bit LSB
index where the codebook is a 16-bit-window hash: for K>=4 the index must be the
16-bit circular window (code + 16-K successor bits), as `decode_3inst` does. For K=4
and K=6 the decoded values have the right distribution and zero correlation with the
truth. The same error exists in the CPU decoder (`EXL3Codec.cpp:135` plus the K>3
early-out at `:140-142`), which is why CPU-vs-GPU parity passed - **the oracle shared
the bug, so my "matrix parity exact" evidence was self-consistency, not correctness.**
Consequence: both arches fail identically, exactly as observed.

- Same gap explains the slowness: no lane-fragment path for K>3 means 256 scalar
  `unpackCode`+`decodeCode` per tile with scattered shared stores - 15.8 ms/token
  against a 0.29 ms traffic floor (~55x).
- Kernel selection in-model: K=4 and K=6 both take `launchFusedSplit` ->
  `exl3FusedMatVec<CB,SP,true>` GENERIC (148 gemv/token); `gemvK1/V3/V2` are gated
  K<=3 and never run.
- FIX (not yet applied): `EXL3Kernels.cu:1580-1581` and `:373-374`, `EXL3Codec.cpp:135`,
  drop the `:140-142` K>3 early-out, generalise the K=3 window at `:158-168`
  (3->K, 21->7K, 12->4K, `nw=K*256/32`); also `GpuGemmDispatch.hpp:252`
  `kTypeEXL3` prefill zero-fill.

## pxa attention question (user pointer, m00346)

Verdict from `/mega/tmp/nq.PXAATTN/pxa-attn.md`: IGNORE (conf 0.88). Both paths are
unreachable for us, not merely suboptimal: volta-mma needs `cc==700` and
`DKQ in {128,256,512}` (`fattn-volta-mma.cu:148,587`), prefill only; `p60-attn.cu`
needs `cc==600` exactly, default off, hardcoded D=2048/NQ=16/NKV=2/HD=256 (`:354`).
Our model is 14 Q / 2 KV, hd=64, ctx 32768. sm_61 (GP10x) has no tensor cores and
`m8n8k4` needs `__CUDA_ARCH__==700`. Attention share of decode at our context is
<1 percent; prefill ~10 percent at S=1024, ~30 percent at S=4096 [INFERENCE] and
unmeasured. pxa has no hardware evidence, only registered-but-unrun tests.

## OPEN: documentation defect I introduced, awaiting the user's decision

`git show d16cd10 -- README.md` proves the commit I described as "corrected the docs"
ADDED `Flash attention (requires sm_75 or newer)` (`README.md:105`) and
`Tensor-core prefill needs sm_70 and flash attention needs sm_75`
(`README.md:257-259`). It was not a correction. `tinycoder-inference` has no separate
flash-attention kernel (attention runs on its own warp kernels), so the sentence
describes something that does not exist in our code.
QUESTION ASKED, NOT ANSWERED: drop the sentence, or replace it with an accurate
description of what the engine actually has? Do not edit those lines until answered.
Mirror change needed in `www/index.html` (`619-621`, `664-709`).

## Next actions in a fresh session

1. Read `/mega/tmp/nq.EXL3DBG/root-cause.md`; if absent, read
   `/mega/tmp/nq.EXL3PORT/final-report.md` and rerun the discriminating experiment.
2. Fix the model-level EXL3 decode defect, re-run generation on P100 and V100;
   commit the fork, push it, bump the pin in `CMakeLists.txt:96`, then update
   `docs/nanoquant/HISTORY.md` and `ACTION-LOG.md`.
3. Ask the README question above if it is still unanswered.
4. Still unmeasured: prefill throughput; sm_61 execution (no hardware); V100
   CUDA-graph decode crash.

## Remotes and rules

`origin` = polaris (`duka/tinycoder`), `github` = `GuramDuka/tinycoder`,
`upstream` = `mgorshkov/tinycoder` (fetch/merge only). Push only origin+github; never
rebase, never force. Commit and push at every task boundary. Devices: V100 = 0,
P100 = 1 and 2; driver 580.196.07, nvcc 12.8.93.
