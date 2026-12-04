# Incidents

Incident record for this repo; the hard rules distilled from these events live in `AGENTS.md`.

- 2026-11-15 - session crash: the uncompressed proxy fallback body reached 59.7 MB, far past the ~800 KB ceiling a 200K window tolerates.
- 2026-12-02 - session crash: the body was 29,987,081 B (floor estimate 29,987,081B/4, window 200000), 37 times the ceiling.
- 2026-11-15 and 2026-12-02 - the two crashes so far; both failed on the stored transcript, not on a single giant read: the 59.7 MB session held 13,355 messages, median 2.9 KB, only 26 messages above 50 KB, ~4.5 KB per turn.
- session-d5f42829 - died before session-d5f796c8 on the same fallback path.
- session-d5f796c8 - died with `body ~7496771 tok`, floor `29987081B/4`, window `200000`; unrecoverable in place, recovered only by export and rotation.
- ~285K token reviewer session - reached that size after three audit rounds in the same session and died against the 200000 window (later recorded as ~285459 tok).
- ses_dc8007525f - child session died at ~481615 tok with no compression instruction, no state-on-disk instruction and a long tool output in context.
- ses_dca13d9beffeF74cpJMWto6lV5 - child session died at ~285459 tok for the same prompt-shape reason.
- 2026-12-02 11:15-12:22 - the parity debugger issued 17 `sleep` commands, the longest `sleep 480`, instead of ending its turn.
- 2026-12-02 - that debugger left `/bin/bash -c sleep 420; cat /mega/tmp/nqbw/parity/dcrem256.log` running until it was killed five hours later.
- 2026-12-02 - the orchestrator sent a second and a third round to the same parity debugger and the same dump builder; both survived only by luck.
- 2026-12-02 - a session already compressed to its floor was still many times over the window, because folded blocks remain stored.
- 2026-12-02 - a subagent whose proxy request had failed resumed later and finished, producing a duplicate exact-mode round.
- 2026-12-03 - the block-12/13 diff was delivered twice by a session already replaced.