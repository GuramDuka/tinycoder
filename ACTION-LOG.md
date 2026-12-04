# Action Log

Append-only: artefact paths later steps depend on, and decisions with rationale, written in the turn they are made.

| 2026-12-04 | epistemic protocol | docs/EPISTEMIC-PROTOCOL.md | full protocol text verbatim; AGENTS.md section points to it |
| 2026-12-04 | logbook rule | AGENTS.md "Logbook and History (mandatory)" | user required logbook + history and always push; files ACTION-LOG.md and docs/nanoquant/HISTORY.md; push at task boundary, never force |
| 2026-12-04 | session budget section | AGENTS.md lines 1-139 (pre-existing) | found already present; condense-to-35-lines decision pending |
| 2026-12-04 | session budget condense | AGENTS.md, docs/nanoquant/incidents.md | budget section cut to 34 lines / 13 rules; incident narrative moved to incidents.md; added explicit dual-remote push bullet |
| 2026-12-04 | git remotes rule | AGENTS.md "Git Remotes (mandatory)" | upstream fetch-only; push only origin and github explicitly; report remote output and error as blocker, never guess or rebase |
| 2026-12-04 | remove dead plain-push bullet | AGENTS.md "Logbook and History (mandatory)" | deleted stale plain `git push` bullet; appended no-force clause to explicit dual-remote push bullet; verified greps 0/1 and ASCII-only |
| 2026-12-04 | forward CMAKE_CUDA_ARCHITECTURES | CMakeLists.txt | new cache var TINYCODER_CUDA_ARCHITECTURES (default 60;61;70;75;80;86;89;90) sets CMAKE_CUDA_ARCHITECTURES under ENABLE_CUDA when not user-defined, placed before FetchContent; user -D wins; STATUS print; 10-line diff |
| 2026-12-04 | CUDA arch override + CUDA bridge include | CMakeLists.txt:52-82, src/cpp/bridge/Bridge.cpp:35-38 | capture and restore requested CMAKE_CUDA_ARCHITECTURES after fetched Globals.cmake:97 shadow; TINYCODER default empty keeps 75;80;86; proof TINYCODER=75;80;89 -> compute_89 in flags.make (engine floor drops <sm_75, so 60;61;70 probe yields no compute_60); include cuda_runtime.h under USE_CUDA; npm install fails on text-table 0.3.0 E404, npm install --no-package-lock works |
| 2026-12-04 | tinycoder-inference fork | https://polaris.root.sx/code/duka/tinycoder-inference.git; clone at /mega/tmp/nq.Ucdza6/engine; origin=polaris, upstream=github | unmodified fork of mgorshkov/tinycoder-inference at e64d20980cde5f9eae902003ffbc393060e00a75 (main), ls-remote match; created so a later step can patch the arch floor at engine CMakeLists.txt:169 per user decision m00132; GIT_REPOSITORY deliberately not repointed yet |
