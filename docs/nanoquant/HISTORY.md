# History

One line per completed work item.

- 2026-12-04 | epistemic protocol | protocol persisted to docs/EPISTEMIC-PROTOCOL.md (90 lines) and AGENTS.md (11 rules) | PASS | AGENTS.md, docs/EPISTEMIC-PROTOCOL.md
- 2026-12-04 | logbook rule | mandatory Logbook and History section appended to AGENTS.md | PASS | AGENTS.md
- 2026-12-04 | session budget condense | AGENTS.md budget section 34 lines, docs/nanoquant/incidents.md added, dual-remote push bullet | PASS | AGENTS.md, docs/nanoquant/incidents.md, ACTION-LOG.md, docs/nanoquant/HISTORY.md
- 2026-12-04 | git remotes rule | upstream fetch-only section appended to AGENTS.md | PASS | AGENTS.md, ACTION-LOG.md, docs/nanoquant/HISTORY.md
- 2026-12-04 | remove dead plain-push bullet | AGENTS.md logbook section: stale plain-push bullet removed, no-force clause merged into dual-remote bullet | PASS | AGENTS.md, ACTION-LOG.md, docs/nanoquant/HISTORY.md
- 2026-12-04 | forward CMAKE_CUDA_ARCHITECTURES | TINYCODER_CUDA_ARCHITECTURES default 60;61;70;75;80;86;89;90 sets CMAKE_CUDA_ARCHITECTURES under ENABLE_CUDA before FetchContent, user -D wins | PASS | CMakeLists.txt, ACTION-LOG.md, docs/nanoquant/HISTORY.md
- 2026-12-04 | CUDA arch override + CUDA bridge include | CMakeLists.txt:52-82 restores -D/TINYCODER CMAKE_CUDA_ARCHITECTURES after Globals.cmake:97 (TINYCODER=75;80;89 -> compute_89; engine sm_75 floor rejects 60;61;70 probe); Bridge.cpp:35-38 cuda_runtime.h under USE_CUDA | PASS build EXIT=0, smoke ADDON_OK 3x V100 | CMakeLists.txt, src/cpp/bridge/Bridge.cpp, ACTION-LOG.md, docs/nanoquant/HISTORY.md
- 2026-12-04 | tinycoder-inference fork | polaris duka/tinycoder-inference created from github HEAD e64d20980cde5f9eae902003ffbc393060e00a75 unmodified, ls-remote match, clone kept at /mega/tmp/nq.Ucdza6/engine; purpose: later patch arch floor engine CMakeLists.txt:169 (m00132) | PASS API 201, push exit 0 | ACTION-LOG.md, docs/nanoquant/HISTORY.md
- 2026-12-04 | engine fork pinned + arch floor lowered | fork 5268601 CMakeLists.txt:169 75->60 (warnings state sm_60; :214 native gate unchanged), project pin polarity repo+sha; BUILD A sm_70 FAIL ptxas EXL3Kernels.cu unguarded tensor-core asm needs sm_75 (24 other CUDA objects OK); BUILD B 60;61 FAIL 274 errors / 9 files (EXL3Kernels.cu, FFNPersistentKernel.cu, GPUComputeForward.cu + 6 hpp); configure warning gone | PARTIAL | CMakeLists.txt, ACTION-LOG.md, docs/nanoquant/HISTORY.md
