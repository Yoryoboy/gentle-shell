---
name: gentle-ai-ecosystem-update
description: "Trigger: Gentle AI ecosystem update, actualizar ecosistema gentle ai, actualizar todo gentle ai, sync upstream, update fork, actualizar fork, traer cambios de upstream, actualizar gentle shell, actualizar gentle shell gpui. Update the whole Gentle AI ecosystem on the three machines (yoryo-linux, omarchy, yoryo-server): merge upstream into the Gentle Shell and GPUI forks keeping fork-only work, rebuild the desktop app and server, update Pi, extensions, model catalogs, gentle-ai, engram and the stable Shell, verify, and push origin."
license: Apache-2.0
metadata:
  author: Yoryoboy
  version: "2.0"
---

## Activation Contract

Use this skill to bring the whole Gentle AI ecosystem up to date on the user's three machines: **yoryo-linux** (this PC, where the flow runs), **omarchy** (laptop) and **yoryo-server** (always-on phone host). It covers:

- the Gentle Shell fork (`origin` = `Yoryoboy/gentle-shell`, `upstream` = `Gentleman-Programming/gentle-shell`), its Pi runtime, extensions and model catalogs (`gsm`);
- the Gentle Shell GPUI fork (`~/apps/gentle-shell-gpui`): desktop app and `gentle-shell-server`;
- `gentle-ai`, `engram`, `gga` and the stable `gentle-shell`.

Invoking it authorizes the whole flow on the three machines: pushing both forks' `main`, merging `upstream/main` into whatever branch is checked out in GPUI, updating the installed tools over SSH, and restarting the three servers. Never stop to ask whether to include GPUI or a machine. If the user names only a part ("solo el fork"), run only that part. Other tailnet machines are out of scope.

The fork carries fork-only commits (`git log upstream/main..main`) that upstream will never have. They must survive every sync.

## Hard Rules

- Integrate with `git merge --no-ff upstream/main`; never rebase `main` and never force push: `main` is published.
- Never resolve a conflict by taking upstream's side wholesale in a file that a fork-only commit touches. Combine both sides so the fork behavior and the upstream change both remain.
- Create a backup branch before merging.
- A merge must never delete a fork-local file (`.agents/**`). This already happened once: PR #3170 was branched from the fork's `main`, so it carried 11 fork-only commits (this skill included) into upstream; upstream then deleted the skill in `1e8640220`, and the next sync applied that deletion cleanly. Git was right, the leak was the cause.
- Branches for upstream PRs start from `upstream/main` (`git switch -c <branch> upstream/main`), never from the fork's `main`.
- `upstream` is fetch-only: its push URL stays `DISABLED`.
- Never stage or commit `odd/work/`: stage only explicit paths (`git add <file>`), never `git add -A` or `git add .`.
- The other machines only consume what was pushed or released: never merge upstream, commit or push from them.
- One machine or component failing never blocks the rest: finish the others and report it as pending.
- Never read or copy credentials between machines (`auth.json`, `.env`, keys).
- Do not push while typecheck or tests fail, or while a conflict is unresolved.
- Report in the user's language; commit messages stay in English.

## Decision Gates

| Situation | Action |
| --- | --- |
| Only untracked `odd/work/` in `git status` | Session runtime artifacts (herdr activity): not dirty, proceed and leave them untouched |
| Working tree dirty (anything besides untracked `odd/work/`) or not on `main` | Stop and ask; do not stash or switch on your own |
| `upstream` remote missing | Add `https://github.com/Gentleman-Programming/gentle-shell.git` as `upstream`, then `git remote set-url --push upstream DISABLED` |
| `git remote get-url --push upstream` is not `DISABLED` | `git remote set-url --push upstream DISABLED` before anything else |
| Step 7 deletion guard lists any file | Stop: do not push. Restore each file with `git checkout ORIG_HEAD -- <file>`, commit, rerun the guard, and report which commit deleted it |
| `origin/main` is ahead of `HEAD` (pushed from another machine) | `git merge --ff-only origin/main` before merging upstream |
| `HEAD..upstream/main` is empty | Report "Git up to date", skip steps 4–7, still run steps 8–15 |
| Conflict whose intent on either side is unclear | Ask one focused question naming the file and both intents |
| `pnpm-lock.yaml` conflicts | Take upstream's lockfile, then let steps 8–9 regenerate it; the fork's lockfile only carries the Pi bump |
| `gentle-shell update --all` refuses Pi with "ownership could not be verified" | Expected for this source checkout: Pi comes from its `node_modules`, so step 9 updates it with pnpm |
| Step 9 lands a Pi newer than the last entry of `AUDITED_PI_EDITOR_VERSIONS` (`lib/vim-editor-adapter.ts`) | Do not keep it: the vim editor adapter rejects it (`Unsupported Pi editor layout/version`, ~120 failing tests, broken `gsm` editor). Undo the bump (`git reset --soft HEAD~1`, `git restore --staged --worktree pnpm-lock.yaml`), move `node_modules/.pnpm-workspace-state-v1.json` aside and rerun `install --frozen-lockfile` so pnpm actually downgrades; report Pi as held back until upstream audits it |
| The fork already carries a Pi newer than the audited list (Pi 1.11.0, commit `0218adce5`) | Accepted by the user on 2026-12-22: do not undo it. About 142 editor tests fail because of it. Before merging, save the failing test names as a baseline; push only if the merge adds no failure outside it. Drop this row once upstream audits that Pi |
| Only `tests/built-web-guard.test.ts` fails, with `ERR_INTERNAL_ASSERTION: Unreachable code` | Environmental: its `cpSync` of the checkout hits the live CodeGraph socket `.codegraph/daemon.sock`. Not a merge regression; report it and proceed |
| A test fails after the merge | Fix it when the fork/upstream interaction causes it; otherwise stop and report it with its output |
| `origin/main` moved during the sync (push rejected, or `main..origin/main` non-empty after the fetch) | Another session may have pushed the same merge: compare with `git diff --stat <local-merge> origin/main`. Identical tree and parents: `git rebase --onto origin/main <local-merge> main` to keep only the local commits on top, then push. Otherwise stop and report; never force push |
| RDD stop hook flags the merge | Run `gentle_review` assess with `baseRef` = pre-merge `HEAD` and `committedOnly: true`; inspect only if `reviewDue` is true |
| An extension update replaced `pi-claude-bridge` | Check `MEASURED_ONE_M` in `<agent home>/npm/node_modules/pi-claude-bridge/src/models.ts` on each updated home: if `claude-opus-5-6` and `claude-sonnet-5-6` are missing, those models drop to 200K context. Add both ids again and report it |
| `gsm update --models` fails with an OAuth `invalid_grant` | Report the provider; the user must log in again (`/login` inside `gsm`). It never blocks the sync |
| `~/apps/gentle-shell-gpui/target/release/gentle-shell-server` is missing (after `cargo clean`) | yoryo-linux's remote-access service runs that exact path: rebuild it (`cargo build --release --locked -p gentle-shell-server` in `~/apps/gentle-shell-gpui`), then `systemctl --user restart gentle-shell-server`. Never `cargo clean` there without rebuilding |
| GPUI checkout is on a local feature branch (not `main`) | Expected: the user runs their feature build. Never stop or ask: sync its `main`, merge `upstream/main` into the feature branch (step 13), rebuild, restart. Push the feature branch only if it already tracks a remote branch (no force) |
| GPUI conflicts on `Workspace { … }` / `WorkspacesFile` struct literals or fields | Both sides added fields: keep both sets, and give every field its own attributes and doc comment: a `#[serde(default)]` or `///` just above the hunk belonged to one side's first field only, so after concatenating, the other side's field needs its own copy (a missing one fails `workspaces::tests` with `missing field ...`). Upstream may also add new `Workspace { … }` literals (mostly tests) outside the conflict hunks: `cargo test` names each missing fork field; add it with its default |
| GPUI build fails after a clean merge with `lifetime may not live long enough` on a fork closure returning a row | Upstream changed a row builder to return `impl IntoElement`, which in edition 2024 captures `&self`/`cx` lifetimes. Fix on the fork side: end the closure with `.into_any_element()` |
| GPUI conflict whose intent is unclear | Same rule as here: read both sides and the fork commit, combine; only ask if the two intents truly exclude each other |
| A machine is offline or SSH fails | Try once more at the end of step 14, then report it as pending with its section of `references/machines.md`. Never bypass a host key failure |
| omarchy's `~/apps/gentle-shell` is dirty, not on `main`, or not a fast-forward | Do not stash, switch or merge: skip its fork update, report it, continue with its other components |
| The final check shows servers on different versions | Update the older one; never leave the host (yoryo-server) older than the others |

## Execution Steps

1. Preflight: `git status --porcelain`, current branch, `git remote -v`.
2. `git fetch upstream --prune && git fetch origin --prune`.
3. Report the news before changing anything:
   - `git log --oneline HEAD..upstream/main` grouped by theme (feat, fix by area, perf, ci, docs), one line per theme with the relevant PR numbers;
   - `git diff --shortstat HEAD...upstream/main`;
   - the fork-only commits: `git log --oneline upstream/main..HEAD --no-merges`;
   - the files both sides touched: intersect `git diff --name-only $(git merge-base HEAD upstream/main) HEAD` with the same diff for `upstream/main`. Flag them as conflict risk.
4. `git branch -f backup/main-pre-upstream-sync HEAD`.
5. `git merge --no-ff upstream/main -m "merge: integrate upstream/main"`.
6. For each conflict: read both sides and the fork commit that introduced the local side (`git log upstream/main..ORIG_HEAD -- <file>`), merge the intents, `git add`, then `git commit --no-edit`.
7. Preservation check, both parts mandatory before step 8:
   - Deletion guard: `git diff --diff-filter=D --name-only ORIG_HEAD HEAD -- .agents/` must print nothing. Then list every other deletion with `git diff --diff-filter=D --name-only ORIG_HEAD HEAD` and name, for each one, the upstream commit that deleted it (`git log --oneline -1 --diff-filter=D upstream/main -- <file>`); report them in the output.
   - Content check: for every file in the fork-only commits, `git diff <fork-commit> HEAD -- <file>` must still show the fork's added lines.
8. Dependencies: always run `npx -y pnpm@11.1.1 install`.
9. Pi runtime: `npx -y pnpm@11.1.1 update --no-save '@earendil-works/*'`, then read the version back with `node -p "require('./node_modules/@earendil-works/pi-coding-agent/package.json').version"`. `--no-save` is mandatory: without it pnpm rewrites the `package.json` ranges, a permanent fork drift. Only keep the bump when the new pi-tui version appears in `AUDITED_PI_EDITOR_VERSIONS` in `lib/vim-editor-adapter.ts` (see Decision Gates). pnpm's `minimumReleaseAge` (72 h) may hold back a fresh Pi release; that is policy, not a failure. If `pnpm-lock.yaml` changed, commit it alone: `chore(deps): update Pi runtime to <version>`. The running session loads Pi from this `node_modules`, so after a Pi bump its lazy-loaded tools (codemode) can break: prefer plain tools for the rest of the run and tell the user to restart `gsm`.
10. Verify: `npx -y pnpm@11.1.1 run typecheck` then `npx -y pnpm@11.1.1 test`. Use background execution; the suite takes about three minutes.

Run each of these commands as its own step, with `timeout` and `< /dev/null` (for example `timeout 300 npx -y pnpm@11.1.1 install < /dev/null`): `install` can print `Done` and then never exit, which stalls any chained command behind it. A timeout exit after `Done` is not an install failure; check `git status` for lockfile drift and continue.

Never call bare `pnpm` here: a machine whose global pnpm wrapper lost its `@pnpm/exe` engine fails the whole flow with `the installed pnpm wrapper is missing`. The `npx -y pnpm@<version>` invocation pins the version from `package.json`'s `packageManager` and works regardless of the local wrapper, which is also what `gsm-u` does.
11. `git fetch origin` right before pushing, then `git push origin main`. Delete the backup only when the push succeeded, as its own step after checking the push exit code: never chain it behind a pipe such as `git push ... | tail`, whose exit code hides a rejected push. Then `git branch -D backup/main-pre-upstream-sync`, unless anything needed manual resolution; in that case keep it and say so.
12. Refresh the `gsm` home (`~/.gentle-shell-main/agent`). `gsm` is a fish function, so call it through fish with stdin closed:
    - `fish -c 'gsm update --extensions' </dev/null` updates the installed Pi packages;
    - `fish -c 'gsm update --models' </dev/null` refreshes the model catalogs;
    - `fish -c 'gsm --version' </dev/null` reports the final Shell, Pi and home versions.
    Do not use `gsm update --all` or plain `gsm update`: on this checkout they refuse to change Pi (step 9 covers it).
13. Gentle Shell GPUI checkout (`~/apps/gentle-shell-gpui`; `origin` = `Yoryoboy/gentle-shell-gpui`, `upstream` = `Gentleman-Programming/gentle-shell-gpui`). Same Hard Rules as this repo (merge, never rebase or force push; never push to `upstream`; backup branch; combine both sides):
   1. `git fetch upstream --prune && git fetch origin --prune`; report `git log --oneline main..upstream/main` by theme and the branch's own commits (`git log --oneline upstream/main..HEAD --no-merges`).
   2. Fork `main`. When it is the checked-out branch, do not push yet: `git merge --ff-only upstream/main` (or substep 3 if it has own commits), then verify and build (substeps 4–5), then `git push origin main`. When another branch is checked out: if `main` has no own commits, `git fetch upstream main:main` (a fast-forward that leaves the checkout alone; do not use `git branch -f main upstream/main`, which rewires its tracking to `upstream`), then `git push origin main`. If it has own commits, merge as in steps 4–7.
   3. Checked-out branch with own commits (often a local feature branch such as `feat/remote-folders`): `git branch -f backup/<branch>-pre-sync HEAD`, `git merge --no-ff upstream/main -m "merge: integrate upstream/main"`, resolve per the Decision Gates, `git commit --no-edit`.
   4. Verify: `cargo fmt --all -- --check`, then `cargo test --workspace --locked` in the background (it takes several minutes). Fix merge-caused failures; never push or restart on red.
   5. `cargo build --release --locked` (background): it rebuilds both the desktop app (`gentle-shell-gpui`) and `gentle-shell-server`. Do not restart anything yet. Delete the backup branch only if no conflict needed resolving; otherwise keep it and say so.
14. Other machines: follow `references/machines.md` for **omarchy**, then **yoryo-server**.
15. yoryo-linux tools and final check: follow the same file to update `gentle-ai`, `engram`, `gga` and the stable Shell here, and compare versions across the three machines. Schedule the detached server restart as the very last action, right before the report.

## Output Contract

Return in this order: what is new upstream (by theme), the conflicts and how each was resolved, whether fork-only commits are intact, dependency changes and the Pi version (old → new, or held back by `minimumReleaseAge`), typecheck and test results (pass/fail counts), the push result (`old..new`), the backup branch status, the extension and model-catalog refresh results, and the GPUI checkout sync (news, conflicts and their resolution, test results, branch and push).

Then a table with one row per component and one column per machine, each cell `old → new`, `current`, `absent` or `pending (reason)`, plus each server's phone-access status. Close with what the user must do: reopen the desktop app, restart `gsm`, log in again, or turn on a machine that was offline.

## References

- `docs/skill-style-guide.md`: skill structure contract.
- `references/machines.md`: inventory, per-machine update commands and final check.
