# Development workflow

How an AI agent works in this repository. [AGENTS.md](AGENTS.md) holds the permanent rules; this file holds the
procedure. If the two disagree, stop and resolve the conflict before changing code.

Repository facts this workflow starts from (checked 2026-12-17):

- Horizon is Minecraft: Java Edition 26.3 in Rust (wgpu). Upstream: `https://github.com/horizon-rust/horizon`.
- This checkout is a **shallow clone** of upstream `main`. `origin` is the personal fork
  `https://github.com/elCDP1/horizon.git`; `upstream` is `https://github.com/horizon-rust/horizon.git`.
  All pushes go to `origin`; never push to `upstream`.
- The game workspace is the root `Cargo.toml`. `launcher/`, `crates/horizon-telemetry-server`,
  `crates/horizon-mod-registry`, `third_party/*` and `tools/fixtures/paper-trace-mod` are separate workspaces or
  patched code and are excluded from the root workspace.
- There is no `.local/` prepared data and no `target/` build directory in this checkout. The game and most vanilla
  harnesses therefore cannot run until resources are prepared ([docs/native-client.md](docs/native-client.md)) and
  the game builds.
- Architecture and file map: [docs/architecture.md](docs/architecture.md). Layers: [docs/layers.md](docs/layers.md).
  Vanilla parity: [docs/parity-workflow.md](docs/parity-workflow.md). Upstream contribution rules:
  [CONTRIBUTING.md](CONTRIBUTING.md).

## Phase A: Repository inspection

Before any code change:

1. Run `git status --short --branch`, `git log --oneline -5`, `git remote -v` and `git diff --stat`. Read any
   uncommitted change with `git diff` (and untracked files). Never overwrite or discard it; ask the user if it is
   unclear what belongs to the current task.
2. Read the task and name the exact behaviour expected and the actual behaviour.
3. Locate the area: search [docs/architecture.md](docs/architecture.md), then find the module and its callers.
   For vanilla semantics use `python3 tools/port_ledger.py where <Class.method>` and `python3 tools/port_ledger.py issue <N>`.
4. Read the relevant tests, examples and benches that already exist before writing new ones. A harness is
   `tools/test_<name>_parity.py` plus an oracle under `mods/horizon/src/test/java/dev/horizonlab/parity/`.
5. Check for an existing GitHub issue (local or upstream) and any linked or open pull request that already handles
   it. There is no `gh` CLI installed here; use the GitHub API through `curl` or Python `urllib` if needed.
6. Establish a baseline with the cheapest check that covers the area: `cargo check -p <crate>` and the focused
   existing test. Record the command and its result. If the game must be run and `.local/horizon-client/26.3` is
   missing, say so instead of guessing.

Local working rules for this checkout:

- Work on a feature branch cut from `main`, not directly on `main` (see Phase E).
- Before touching anything, check whether `origin/main` has moved: `git fetch origin` (shallow-safe).

## Phase B: Bug investigation

For every reported bug, write down these answers before editing code:

1. **Expected behaviour:** what the game should do (vanilla reference, or the Horizon feature's contract).
2. **Actual behaviour:** the symptom, with its exact log lines, timings, world settings and platform.
3. **Reproduction:** steps, world/settings (render distance, singleplayer/LAN/dedicated), mods, resource packs.
   For this checkout: prefer the control socket (`cargo build --profile fast -p horizon-game`, then
   `horizon-ctl launch --world W --offscreen --wait`), an existing probe/bench, or a focused unit test. Always run
   with isolated `HORIZON_HOME`, `HORIZON_LAUNCHER_HOME`, `XDG_DATA_HOME`, `XDG_CONFIG_HOME` scratch folders and
   `HORIZON_NO_AUDIO=1` ([AGENTS.md](AGENTS.md)).
4. **Related code and history:** search for the same logic, comments naming issues, and look at recent commits that
   touched the files. In this shallow clone history is missing; run `git fetch origin --deepen=200` (or
   `git fetch --unshallow` once, when the network allows) to inspect commits before assuming it never changed.
5. **Upstream:** search upstream commits and issues for the same bug or its fix. Prefer taking an upstream fix
   over writing a new one when it applies cleanly.
6. **Root cause:** name the function and line where the wrong state is produced. A fix that does not name the
   cause is not ready.
7. **Risk list:** which other systems read this state (client, server thread, LAN, dedicated server, save/load,
   vanilla parity, mods, rendering), and which existing tests cover them.
8. **Smallest correction:** design the minimal edit. If the cause is unclear or needs data (a log, a profile, a
   resource file) that this checkout does not have, ask for it or state the limitation; do not invent behaviour.

Example of what this looks like for the save-near-hang report: the singleplayer log
(`%APPDATA%\horizon\logs\latest.log`) shows `Saving and pausing game...` at each pause on the server thread and
`Changing view distance to 32, from 128` after a run at 128 chunks, with no error or crash. That narrows the
suspects, but it is not yet proof of which step blocks the window; do not "fix" it without measuring the
blocking step.

## Phase C: Implementation

- Edit existing files before creating new ones. Keep the change inside the owning crate and module.
- Preserve existing architecture and sealed layers: engine never depends on platform or Horizon; platform never
  depends on Horizon; all player-facing code is Rust. New Horizon-only features stay behind `horizon-extras`.
- No unrelated cleanup, renaming, formatting churn or dependency bumps in the same change.
- Handle errors explicitly; avoid new `unsafe`; avoid hardcoded user-facing strings (use `tr`/`Text::tr`).
- Do not touch generated files by hand; change the generator and run it if one exists.
- Add or extend the regression test that would fail without the fix, following the test rules in
  [AGENTS.md](AGENTS.md#tests): observable behaviour, independent expected values, one test per changed behaviour.
  Vanilla-behaviour changes need a harness; in-game visible changes need in-game proof on the final commit.
- Keep the diff reviewable and easy to carry upstream: a title such as
  `bug(saves): keep /attribute modifiers through a save` for upstream, issue references in the report, no
  unrelated edits in the same files.
- New `#[ignore = "daily"]` tests go in a focused `tools/ci/ignored-tests/<area>.txt` file.

## Phase D: Verification

Run the cheapest check that covers the change, then wider checks when the risk justifies them.

```sh
cargo check -p <crate>                      # while editing
python3 tools/check_changed.py --dry-run    # see which crates/checks your diff selects
python3 tools/check_changed.py              # fmt, clippy and tests for changed crates and dependents
python3 tools/pr_ready.py                   # full self-check + paste block (runs rustfmt, clippy -D warnings, tests, Python tests)
python3 tools/pr_ready.py --quick           # same, never runs vanilla harnesses locally
python3 tools/pr_ready.py --harnesses       # also run affected vanilla harnesses (needs prepared .local/)
python3 tools/check_layers.py               # layer/dependency rules
python3 tools/check_public_tree.py          # no Mojang/game files committed
cargo test -p horizon-client -p horizon-client-lib --lib --bins --tests   # focused gameplay tests
cargo test -p horizon-client-render --lib <filter>                        # focused renderer unit test
(cd launcher && cargo test)                 # launcher is its own workspace
python3 -m unittest discover -s tests       # repo Python tests
cargo fmt --all -- --check                  # formatting only
cargo clippy -p <crate> --all-targets -- -D warnings   # single-crate lint while iterating
```

Rules for verifying:

- Report exactly what ran, on which commit, and its exit status. Paste failing output instead of summarising it
  away.
- Never weaken a test, delete an assertion or skip a failing test to get a pass.
- If a full check cannot run here (no prepared `.local/`, no JDK 25, no prepared resources, long build), say which
  one and why, and run the closest check that does work.
- For performance fixes, give before/after numbers from the existing tool (`tools/perf_bench.py`, an example bench,
  or a targeted measurement) on the same machine and settings; for in-game visual changes, give the commands or
  screenshots that show the result on the final commit.
- Run clippy/fmt/tests once at the end rather than after every edit; never run a full game build after each edit.
- Do not poll background commands; start them in the background or wait once.

## Phase E: Git and GitHub

Current remotes in this checkout:

```text
origin    https://github.com/elCDP1/horizon.git         (personal fork: all pushes and PRs)
upstream  https://github.com/horizon-rust/horizon.git   (original project: fetch only)
```

Branches:

- `main`: the fork's main line. It only contains verified work merged into the fork.
- `sync/upstream-main-YYYYMMDD`: branch from `origin/main` that merges `upstream/main` with `--no-ff`, pushed to
  `origin` and merged into the fork with a PR after verification.
- `fix/issue-<number>-<short-description>`: one branch per bug fix, from the latest `origin/main`; pushed to
  `origin` and merged into the fork with a PR after verification.
- `docs/<topic>`: documentation-only changes, same PR flow.

Branch and commit policy for this personal copy:

- Never commit or push without the user asking. Leave the working tree clean of stray temp files when done.
- Commits, when requested: small and focused, one topic per commit, message style like upstream
  (`kind(area): what changes`, e.g. `bug(saves): ...`, `perf(rendering): ...`), why in the body, `Fixes #N` when an
  issue exists.
- Do not amend, rebase or force-push commits the user or upstream has seen; do not delete branches or discard
  work without explicit authorization.
- Never commit Mojang files, `.local/`, `target/`, logs, saves, credentials or generated artifacts. The pre-commit
  hook checks this: `git config core.hooksPath .githooks`.
- Public GitHub posts (only when the user asks for them) follow the upstream agent rules in
  [AGENTS.md](AGENTS.md): claim the issue, prefix posts with `🤖 Agent:`, and do not add `Co-Authored-By:`/generated
  lines for agent posts. No `gh` CLI is installed; use the GitHub API with a token the user provides in the
  environment, never in a committed file.
- Agent-created commits in this personal repo follow the global tool footer unless the user asks otherwise.

End-of-task report format (every task, even when not committing):

```text
Starting commit: <sha> (branch <branch>)
Final commit:    <sha> (or "uncommitted working tree changes")
Files changed:   <list, with new/modified/deleted>
What changed:    <one or two sentences per fix, and its issue link if any>
Checks run:      <command -> pass/fail; note anything not run and why>
Known issues:    <remaining problems, unverified behaviour, follow-ups>
Issues:          <GitHub issue numbers involved>
```

Do not merge unverified changes into `main`. A change counts as verified only when its check ran and passed on the
final tree; in-game claims need in-game evidence.

## Upstream synchronization

Goal: keep this personal fork's work while regularly taking upstream fixes. The remotes are already configured:

- `upstream` = `https://github.com/horizon-rust/horizon.git` (read-only source of truth for upstream).
- `origin` = `https://github.com/elCDP1/horizon.git` (the user's fork; every push and pull request goes here).
- `main` tracks `origin/main`. Personal work lives on `sync/...`, `fix/...` and `docs/...` branches and reaches
  `main` through a pull request to `elCDP1/horizon:main` after verification.
- Authentication is interactive through the system credential manager; never put tokens in remote URLs or files.
  If `git push` asks for login, let the user authenticate in the credential manager, while the command waits.

Shallow-clone note: this checkout uses `--depth` fetches. To deepen history when a merge base is missing, run
`git fetch upstream --deepen=100` (or `git fetch --unshallow upstream` once, when the network allows).

Suggested setup, once the user agrees and creates a fork:
Normal upstream sync procedure (when `upstream/main` has commits not yet in `origin/main`):

1. `git fetch origin` and `git fetch upstream`. Make sure the working tree is clean.
2. Start from the latest `origin/main`: `git switch main && git merge --ff-only origin/main` (or use a fresh
   `git switch -c sync/upstream-main-YYYYMMDD origin/main`).
3. `git merge --no-ff upstream/main` on that branch. Resolve conflicts carefully (rules below).
4. Run the relevant checks (`cargo check -p <crate>`, `python3 tools/check_changed.py`, `python3 tools/pr_ready.py --quick`
   when practical) and inspect the complete diff.
5. Push the sync branch to `origin`, open a pull request to `elCDP1/horizon:main` with the upstream range and test
   results, and merge it with a merge commit after the checks pass.
6. If `origin/main` and `upstream/main` are identical, do nothing: do not make an empty sync commit.

Commands for reference:

```sh
git fetch origin
git fetch upstream
git log --oneline origin/main..upstream/main
git log --oneline upstream/main..origin/main
git switch -c sync/upstream-main-$(date +%Y%m%d) origin/main
git merge --no-ff upstream/main
```

Periodic sync procedure:

1. `git status` must be clean; if not, stop and ask. Create a backup branch for the personal branch being synced.
2. `git fetch upstream`. Review what arrived: `git log --oneline HEAD..upstream/main` and
   `git log --oneline upstream/main..HEAD` (what is local and would be preserved).
3. Look for upstream fixes that match open local bugs or issues (`git log --grep="#<issue>"`, read the PR list).
   Prefer taking an upstream fix over writing a new one. If upstream changed the same code, read its diff and
   adapt it instead of copying blindly; upstream may have refactored files this copy still has in old paths.
4. Choose the technique:
   - **`git cherry-pick <sha>`**: take one specific upstream fix onto a topic branch. Best for a single bug fix
     when local work does not need the rest of upstream. Resolve conflicts, then rerun the focused tests and
     `python3 tools/check_changed.py`.
   - **`git merge upstream/main`** into a personal topic branch: bring in a batch of upstream changes while keeping
     local commits and their history. This is the safe default for a branch the user or someone else has seen;
     resolve conflicts once, then rerun the affected tests. Recommended for `main` if it must carry personal
     commits.
   - **`git rebase upstream/main`**: only on a private, never-pushed or single-author topic branch, to put local
     commits on top of new upstream. Never rebase a branch that upstream or the user has already based work on.
   - **Fast-forward `main`** (`git merge --ff-only upstream/main`) when `main` has no local commits, then rebase or
     merge personal topic branches onto it yourself.
5. Resolve conflicts by understanding both sides; never accept "ours" or "theirs" wholesale. If a conflict is in
   architecture or ownership, stop and ask.
6. After syncing, verify: `cargo check -p <affected crate>`, the focused tests for the local changes, and
   `python3 tools/pr_ready.py --quick` (or `python3 tools/check_changed.py`). Run harnesses only if prepared data
   exists. Record the upstream commits taken and the test results in the report.

Hard restrictions:

- Never replace this repository with a fresh upstream clone, never `reset --hard` to upstream, never force-push.
- Never discard local commits or uncommitted work. Never run a destructive sync automatically; the user must ask
  for a sync and approve remote/branch changes first.
- Never assume upstream and this copy have identical architecture. Read the upstream diff before applying it.
- Shallow clones lack old history and merge bases: run `git fetch --unshallow` (or `--deepen`) before merging with
  upstream if Git reports missing history/merge-base problems.

## Quick reference

| Situation | Do this |
|---|---|
| Small fix in one crate | Branch, `cargo check -p <crate>`, focused test, `check_changed.py` or `pr_ready.py` |
| Unknown root cause | Add logging or use existing bench/probe on isolated scratch homes; read the log (`logs/latest.log`) |
| Bug has an upstream issue/fix | Check upstream first; cherry-pick or adapt into the fix |
| Change affects singleplayer | Also check LAN/dedicated paths and save/load round trip; they share the server thread code |
| Change is visual/in-game | Proof on final commit via `horizon-ctl` or harness; screenshots/commands in report |
| Upstream moved | Fetch, inspect, merge/cherry-pick on a backed-up branch, rerun tests; never blind overwrite |
| Need to change a remote, rewrite history, or remove a feature | Stop and ask the user first |
