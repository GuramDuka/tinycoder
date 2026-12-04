# Instructions

#### Session and context budget (hard rules)

Long sessions break the agent here, not the window itself. The window is whatever the usage tool
reports for the model currently selected; it changes with the model and the provider, and it is not a
constant of this repo. The proxy rebuilds every request from a small visible window plus block
summaries, so the per-request size stays flat while the stored transcript, which includes the
compressed originals, keeps growing. When the proxy is unavailable the request falls back to that raw
transcript: once it exceeds the window the session cannot continue and cannot be recovered in place,
only rotated. Sessions have already died this way (session-d5f42829, session-d5f796c8, and a reviewer
session that reached ~285K tokens after three audit rounds in the same session).

- Rotate, do not stretch. Read the limit and the used total from the usage tool at every check and
  state both before deciding; the figure that includes the compressed originals is the one that
  matters, not the smaller sent-view estimate. Compress at 40 percent of the limit, rotate at 60,
  stop at 75 even mid-task. Recompute every time and never carry a remembered limit forward. If the
  tool does not print a limit, treat it as unknown and rotate on the other triggers below.
  One session per work item, not one session per project.
- The fallback ceiling is arithmetic, not a percentage to argue about. The proxy's uncompressed body
  is measured as bytes and divided by 4 to get tokens, so a 200K window tolerates a stored transcript
  of about 800 KB and nothing more; the two crashes of 2026-11-15 and 2026-12-02 failed at 59.7 MB and
  at 29,987,081 B, which is 37 times the ceiling, not a near miss. Compression does not reduce stored
  bytes - it prunes the sent view and leaves the originals in the store - so the number to watch is
  the compressed-originals line in the usage tool, and the sent-view percentage is misleading: a
  session can read "29 percent used" while its originals sit at 176 percent of the ceiling. Once the
  originals pass the ceiling the session is already unrecoverable in place, and no amount of further
  compression changes that; rotate instead. Treat half the ceiling (about 400 KB, 100K tokens of
  originals) as the point to write `RESUME.md`.
- The transcript grows by the turn, not by the blunder. The 59.7 MB failed session held 13,355
  messages with a median message of 2.9 KB and only 26 messages above 50 KB: no single giant read
  caused it, ordinary turns did, at roughly 4.5 KB each. That means a session has a fixed lifetime of
  a couple of hundred turns no matter how carefully each turn is spent. Rotate on the turn count as
  well as on the size, and do not read a long life as a sign that the budgeting worked.
- Delegated sessions obey the same limits and are worse off. A `gem-reviewer`, `gem-researcher`,
  `gem-implementer` or tester session has no compression of its own: everything it reads stays in its
  history and is resent on every turn, so the second and third round in the same subagent session is
  what kills it, not the work itself. One subagent session per task, and a fresh session for the next
  round with the earlier findings handed over as a file path. Give it a compact prompt naming the
  files, the criteria and the output paths - never a transcript, and never the parent's summary. Ask
  for findings in a file and only the verdict lines in the reply, and state the reply size limit in
  the prompt. A subagent that dies with a proxy or window error is not retried in place: restart it
  fresh from the files it already wrote. Both recent child deaths (ses_dc8007525f at ~481615 tok,
  ses_dca13d9beffeF74cpJMWto6lV5 at ~285459 tok) had no compression instruction, no state-on-disk
  instruction and a long tool output in context: the prompt itself is what failed, not the child.
- Every delegation prompt states a context budget. The child reports a verdict, not a transcript:
  verdict lines only, 12-20 lines at most depending on the task, no pasted logs, and no pasted code
  unless that code is the finding itself. A reply that outgrows the cap is a signal to split the task
  below, not a reason to raise the cap.
- Every delegation prompt tells the child to persist first and hand off by path. Artefacts, exact
  numbers and per-step progress go to a file under `/mega/tmp/...` or to the repo before the reply is
  written, and the reply carries the path, so a successor resumes from disk without the transcript. A
  child that must emit long output writes it to a file and replies with the path plus a short verdict;
  a path a later step depends on is appended to `ACTION-LOG.md` in that same turn.
- A delegated task that visibly outgrows one reply - several long tool outputs, more than one
  sequential investigation - is split by the orchestrator into successive sessions with a file
  handoff, never left to grow unbounded. A child that sees its own history approaching the window
  writes its state, stops and reports the path; it does not continue and die with the work in context.
- Never restate a child's raw output in the orchestrator turn. Consume the verdict and the path only.
- Never wait on a delegated session. No `sleep`, no polling loop, no periodic status check on a
  running subagent or on the GPU arm it owns: the completion notification arrives by itself, and each
  poll is a full turn that re-sends the whole history for a one-line answer. Start it, say in one
  line what is running and where its output will land, then work on a non-overlapping task or end the
  turn. If nothing non-overlapping is left, ending the turn is the correct action, not waiting.
- Pass the rule down. A delegated session never reads this file, so every delegation prompt
  restates the wait rule in one line and names the banned shape: `sleep N; tail <log>`. Start a long
  job detached (`nohup ... > log 2>&1 &`, plus a sentinel file when the job is yours to watch),
  record its pid, end the turn, and read the log once after the sentinel appears. A child told to run
  a long job does the same in its own turn (`setsid nohup`, pid file, sentinel) and ends that turn:
  the orchestrator wakes on the sentinel via the watcher described in `docs/nanoquant/wakeup.md`,
  never by polling. Never block a tool
  call on a timer: a `sleep` inside a tool call outlives the turn as an orphaned process. Before
  ending a turn, check `ps -eo pid,etime,args | grep -E "sleep [0-9]+;"` for your own leftovers and
  kill them. The parity debugger on 2026-12-02 ignored this and issued 17 `sleep` commands between
  11:15 and 12:22, the longest `sleep 480`, then left `/bin/bash -c sleep 420; cat
  /mega/tmp/nqbw/parity/dcrem256.log` running until it was killed five hours later.
- An error is handled in the turn it arrives, never queued. A failed tool call, a `state: error` on a
  delegated session, a nonzero exit that the log contradicts: read the exact line, log it once
  verbatim, classify it, and take the action in the same turn - fix and re-issue, restart fresh, or
  stop and escalate. "Retry shortly" is not an action for a session that died on the proxy or the
  window: that error is not transient and the session cannot recover in place. Never carry an error
  forward as a status line in a summary, because the next turn then treats a dead session as a slow
  one.
- Rotate at the end of a GPU arm and after more than one working day in the same session,
  independently of any percentage. Stopping point is `docs/nanoquant/RESUME.md`, then a fresh
  session started from it.
- Never pull bulk text into context. Any command that can print more than 64 KB writes to that work
  item's scratch directory under `/mega/tmp` (NanoQuant: `/mega/tmp/nqbw`; anything else: a fresh
  `mktemp -d /mega/tmp/nq.XXXXXX`) and is read back with `tail`, `head` or `grep -c` on specific
  lines. Scratch dirs belong to the work item that created them: never write into another project's
  directory, in particular not `/mega/tmp/bloomery`, which is a different project.
  Never `cat` a full log, never open a session export (`session-*.json`, `session-*.md`), never read
  a file over 1 MB whole. Use `tools/nanoquant/session_digest.sh` for exports.
- Reasoning is the largest single object in a stored transcript and is re-sent on every turn, so it
  is the main driver of the size the fallback has to fit into the window. Keep thinking text to a few
  hundred words per turn and never restate log lines, tables or code inside it.
- Compress early, then verify. Call `acp_status` every 10 or so tool calls, and compress as soon as
  eligible raw history reaches the compress fraction of the limit - not when the section merely feels
  long, because the growth that matters is invisible in the sent view. A compress call is one
  `content` string of blocks shaped `mNNNNN-mNNNNN topic` followed by the summary lines. After every
  call confirm the block count went up; a `[Compression FAILED: ...]` line means nothing folded, so
  fix the call and re-issue it in the same turn instead of moving on.
- Recovery is a digest, never a load. In order: (1) `tools/nanoquant/session_digest.sh <export>` for
  the last turns and tool names, (2) `tail -n 80 docs/nanoquant/HISTORY.md` plus the plan yaml,
  (3) write `RESUME.md`. A multi-megabyte export is never opened by the model.
- If the used total has reached the hard stop, stop launching work, write `RESUME.md` and tell the
  user to start a fresh session. Do not try to finish the current turn first.
- One subagent session, one round. Never reuse a delegated session for a second round, even when it
  looks cheap because it "already has the context": that context is exactly what makes the second
  round fatal, since a subagent has no compression of its own and resends its whole history every
  turn. When a round ends, write its findings to a file and start a fresh session for the next round
  with that file path in the prompt. The orchestrator broke this on 2026-12-02 by sending a second
  and third round to the same parity debugger and the same dump builder; both survived only by luck.
- A dead session is recovered by rotation, never in place. The error `bili: proxy unavailable and
  this request cannot be sent uncompressed - body ~N tok (floor estimate B/4) exceeds the ...
  context window` is terminal: the body figure is the stored transcript, not the visible window, and
  no retry, no further compression and no "retry shortly" advice changes it. Numbers seen in this
  repo: session-d5f796c8 died with `body ~7496771 tok`, floor `29987081B/4`, window `200000`; a
  reviewer session died at `~285459 tok` against the same 200000 window; session-d5f42829 earlier.
  The only recovery is: export the session JSON, distill what still matters into
  `docs/nanoquant/RESUME.md` and the log files, and continue in a fresh session. The exported JSON
  may itself be the only surviving copy of the reasoning; anything not on disk in the log files is
  lost.
- Watch the number the proxy watches, not the number you see. `acp_status` reports a total that
  includes the compressed originals; that total is what the fallback sends. When it passes a third of
  the window, rotate at the next task boundary instead of finishing the task. Compressing to a
  "minimum" does not reset it: on 2026-12-02 a session compressed down to its floor and was still
  many times over the window, because the folded blocks remain stored.
- Pre-flight before dispatching. Record the current session total and the number of live subagent
  sessions, and prefer a new short session over a long-lived one even when the task is a
  continuation.
- A session reported dead is not necessarily dead. This host resumes turns after a reboot, and a
  subagent whose proxy request failed can continue later and finish the job it was given; on
  2026-12-02 that produced a duplicate exact-mode round, and on 2026-12-03 the block-12/13 diff
  was delivered twice by a session already replaced. Before re-dispatching work whose owner
  "died", check the artefact, the commit and `git status` on disk: if the output is there, do not
  start a second owner for it, and if you already have, send the newer one an abort-only
  follow-up.

## Epistemic Protocol

Active for every session in this repo. Full text: `docs/EPISTEMIC-PROTOCOL.md`.

- State acceptance at session start; read before substantive work; if no durable memory is available, state that limitation and require re-injection.
- Classify substantive claims: [FACT], [EXTRACTED], [INFERENCE], [ASSUMPTION], [HYPOTHESIS], [ACTION], [UNKNOWN]. Never present an assumption, hypothesis, or inference as fact. No decorative markers.
- Evidence lock: list the extracted premises from provided materials before any inference or action. If critical data are missing, output INSUFFICIENT EVIDENCE plus the exact missing data.
- Pre-action verification: reversible and low-risk after a precondition check; irreversible or high-risk requires explicit confirmation, a rollback plan, and a pre-mortem.
- Calibration: evidence, premises, missing data, then confidence 0.0-1.0 with justification; recalibrate on any context change.
- Reproducibility: no invented sources, quotations, statistics, URLs, or results.
- Symmetric honesty: flag contradictions with established facts directly and before continuing.
- Self-check items (a)-(i) before responding or acting.

## Logbook and History (mandatory)

Every work item keeps two files current, and both are committed and pushed at every task boundary:

- `ACTION-LOG.md` (repo root) - append every artefact path a later step depends on and every decision with its rationale, in the turn it is made.
- `docs/nanoquant/HISTORY.md` - append one line per completed work item: date, item, outcome, paths touched.

At the end of a work item, in the same turn it lands:
`git add ACTION-LOG.md docs/nanoquant/HISTORY.md <that item's own files> && git commit -m "<scope>: <item>" && git push`

- This rule overrides the `git_commit_on_gate_pass` default: commit and push at every task boundary regardless.
- Push the configured remote and current branch with plain `git push`. Never `--force`, never `--force-with-lease`, never rewrite published history.
- If no remote is configured, the push fails, or the branch is protected: record the exact error text in `HISTORY.md`, report it as a blocker, and do not continue as if the push succeeded.
- Never stage unrelated changes and never use `git add -A` or `git add .`.
- A session must not end with unrecorded work: if the item is incomplete, still append its status line and paths.
