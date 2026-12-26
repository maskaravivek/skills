# Deep project cleanup

Run this pass for cleanup requests and scheduled cleanup. An audit stays read-only.
The skill's existing scope and iCloud exclusions apply throughout. This procedure
removes generated files; it does not authorize whole checkout, source, history,
model, database or volume deletion.

## Find the folders routine cleaners miss

- Record current Android SDK/AVD inventory and project requirements, including
  inherited defaults from installed dependencies, before removing project caches.
- Read local `cleanup_roots`; use only verified local project/container paths.
  If unset, discover named/current project roots and existing local agent roots.
  Scope does not automatically expand to every personal folder or the whole home.
- Include nested `.claude/worktrees`, `.codex/worktrees`, `.cursor/worktrees` and
  other agent checkouts, including linked Git worktrees at different depths.
  Do not assume all projects live directly below one conventional directory.
- Traverse each root once without following symlinks, aliases or cloud-backed
  paths. Prune `.git` and candidate generated directories during discovery;
  measure each disjoint candidate once and save the inventory. Names such as
  `build`, `dist` or `venv` are discovery hints, never deletion authority.
- Rank verified candidates by allocated size. APFS clones/hardlinks can make
  summed folder sizes exceed actual recovery. Do not repeat overlapping scans.

## Establish disposal before deletion

For each candidate, identify the owning Git checkout; skip unresolved ownership,
invalid Git metadata, unresolved locks or managed worktree ownership. Save its
HEAD and tracked working-state baseline. Keep modified, untracked and non-build
ignored source files, credentials, manifests, lockfiles, refs and Git metadata.

Exclude repositories with open files/cwd, running servers, builds, installs,
watchers, tests, interpreters or other processes referencing that checkout or its
environment. Use current process/open-file evidence, not age, size or a clean
Git status alone. Re-check activity immediately before handling each repository
group; skip a repository that became active. Never stop services to make it idle.
If evidence is incomplete, preserve it and continue independent cleanup.

Delete only exact, resolved candidate paths that are wholly Git-ignored and have
no tracked descendants, with a concrete recreation route:

| Candidate | Required evidence |
| --- | --- |
| `node_modules` | Owning package manifest and applicable dependency lockfile; no active use |
| `.next`, `.turbo` | Relevant package manifest and known generated build/cache ownership |
| Project `.gradle`, `.cxx`, Gradle `build` | Current Gradle/native build manifests establishing that output |
| `.venv`, `venv` | Python project manifest and a lockfile, with the environment unused |
| `cdk.out` | CDK configuration identifying generated deployment output |
| Other `build`/`dist` | Build configuration proving generated ownership and reproducibility; otherwise retain |

A parent repository can be active while a linked nested worktree is idle; assess
the owning checkout separately. Preserve each checkout itself and all unique
work. No force-removal of locked/managed checkouts or blind Git metadata pruning.

## Execute and verify

- Finish the reviewed candidates with a bounded pool (up to four) of disjoint
  deletions, largest first. Reject symlink redirections and unintended ancestors
  again immediately before deletion. Do not read paths from an old run as fresh
  deletion authority or copy a one-off bulk-delete script without these checks.
- Save exact actions, sizes, skips and errors as work progresses. Wait for every
  command/worker to finish. Resolve interrupted/partial deletions within scope;
  if new activity appears, preserve it and report the partial result.
- Verify removed paths and source/Git baselines. Concurrent source changes must
  be reported and preserved, never reverted. Regrowing caches are live activity,
  not a reason to repeatedly delete them. Do not run full builds to refill caches.
- Compare same-container APFS snapshots and report net GB/GiB, folders/checkouts
  cleaned, exclusions, failures and restoration needs (`yarn install`, `uv sync`,
  or the project's own locked dependency manager). Record missing SDK/emulator
  components from the initial inventory; do not infer this run removed them.

## Additional verified downloads

Prefer native managers for Conda, Cypress, SwiftPM and editor/updater caches.
When a manager is unavailable or returns no reliable inventory, retain extracted
packages, linked environments and runtime state. Inactive, identified download
archives can be removed separately after path/activity checks. Never guess that
an app's VM bundle or Application Support directory is a disposable cache.

Skip updater downloads while their updater/installation is active, even if only
the launcher executable is open. Preserve browser profiles, chat history,
databases, model stores and every Docker volume under generic deep cleanup.
