# Instructions

#### Session and context budget (hard rules)

Rotate on the limit `N` the usage tool reports at the time; the stored transcript, including
compressed originals, is what the fallback sends when the proxy fails.

- Rotate at fractions of `N`: compress at 40 percent, rotate at 60, hard-stop at 75 even mid-task; state
  limit, stored total and percent first; rotate means rewrite `docs/nanoquant/RESUME.md` with running
  work, pids/ids, last committed state, next step and files touched, then start a fresh session.
- Rotate on non-numeric triggers when the usage tool prints no limit or prints unknown: end of a work
  arm, or one working day in the same session.
- Write anything above 64 KB to the work item's scratch dir (`/mega/tmp/nqbw` for NanoQuant, else a
  fresh `mktemp -d /mega/tmp/nq.XXXXXX`), read it back with `tail`, `head` or `grep -c`; never `cat` a
  full log, never open `session-*.json` or `session-*.md`, never read a file above 1 MB whole, never
  write to another project's dir, in particular not `/mega/tmp/bloomery`.
- Keep reasoning to a few hundred words per turn: it is stored and re-sent every turn, so never restate
  log lines, tables or code inside it.
- Call `acp_status` every 10 or so tool calls; compress at 40 percent; after each compress confirm the
  block count rose and re-issue any failed compress in the same turn.
- Recover by digest, never by load, in this order: `tools/nanoquant/session_digest.sh <export>`, then
  `tail -n 80 docs/nanoquant/HISTORY.md` plus the plan yaml, then write `RESUME.md`.
- Give one subagent session per task and a fresh session per round, naming files, criteria and output
  paths, never a transcript or the parent's summary; take findings in a file and only 12-20 verdict
  lines back.
- Restart a subagent that died on a proxy or window error fresh from its files; never retry it in place.
- Avoid waiting on a delegated session: no `sleep`, no polling loop, no periodic status check; start it,
  state in one line what is running, then do non-overlapping work or end the turn.
- Restate the ban on waiting in every delegation prompt in one line, name the banned shape
  `sleep N; tail <log>`, and require the delegate to kill its own leftovers with
  `ps -eo pid,etime,args | grep -E "sleep [0-9]+;"` before ending a turn.
- Handle an error in the turn it arrives: read the exact line, log it verbatim, classify it, then fix
  and re-issue, restart fresh, or escalate that turn; never carry it as a status line.
- Rotate at the end of a GPU arm and after more than one working day in a session, regardless of percentage.
- Record the current session total and the live subagent count before dispatching, and prefer a short
  session over a long-lived one.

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
- Push every remote that carries the branch explicitly: `git push origin main` and `git push github main` (origin is polaris, github is GuramDuka/tinycoder); plain `git push` reaches only the tracked remote, so check both exit codes.

## Git Remotes (mandatory)

- `upstream` is read-only: `git fetch upstream && git merge upstream/main`. Never push to `upstream`, never force, never rewrite its history.
- Push only to `origin` and `github`, explicitly and both: `git push origin main && git push github main`. Never push to any other remote, never `--force` or `--force-with-lease`.
- If `upstream` or `upstream/main` is missing, or a push exits nonzero, report the exact `git remote -v` output and the error as a blocker; never guess a remote name and never rebase to clear a rejection.
