# Proposal: a reviewer's probes are integrated before its worktree is removed, 2026-11-22

> **2026-11-29 — wording landed; the guard is still open.** `modules/review.md` ▸ Fixes now treats a reviewer's probes *and quick fixes* as its deliverable (reviewers may now fix small findings themselves, which raises the stakes of losing a worktree), and `delegation.md` steps 3 and 8 make removal wait on the `status --porcelain` check. The removal script below is not built; it belongs to the `agents` CLI.

**Status:** proposed, not yet in `modules/`. It came from a managed repo, a compiler toolchain run by one integrating main thread with several worktree subagents at a time; there the matching `rule:` entry is in its `project/gotchas.md` (2026-11-22). Touches `modules/review.md` ▸ Fixes and `modules/delegation.md` ▸ Workflow steps 3 and 8.

## What happened

Twice in two consecutive sessions, the integrator removed a reviewer's worktree with `git worktree remove --force` while the reviewer's probe tests sat in it untracked, and `--force` deleted them:

- **First session:** two of a reviewer's interpreter probes were lost. A fixer had already read the rest and rebuilt them, but those two were gone.
- **Second session:** eleven probes were lost, three of them red. The integrator had just told a running fixer to copy them from that worktree, then removed it before the fixer got to them. The fixer had to rewrite the cases from the reviewer's prose description.

Both times the integrator had landed the reviewer's other files and counted the review as done, so removing the worktree looked like routine cleanup.

## Why the modules invite it

- **`review.md` names the probe as valuable but gives it no owner.** The probe "becomes the fix's red test", and the reviewer is told to keep it. Nothing says who carries it to main or to the fixer, or when.
- **`delegation.md`'s integration steps cover a builder's branch only.** Step 7 is snapshot, squash, read the diff. A reviewer returns a report and some untracked files, not work to merge, so step 7 doesn't obviously apply.
- **Step 8 and step 3 make removal unconditional.** Step 8 lists "remove the worktrees and their branches" as cleanup after the suite and the push. Step 3 gives the command as `git worktree remove --force`, whose `--force` exists precisely to delete untracked files without asking.
- **A probe the integrator means to hand to a fixer has no prescribed route.** "Copy it from the reviewer's worktree" leaves the probe's survival depending on the order of two parties' actions.

## Proposed wording

**`review.md` ▸ Fixes, a new first bullet:**

> - **A reviewer's probes are its deliverable.** Integrate them as you would a builder's branch: squash them into main before the review counts as integrated, a red one ignored with its leaf named (the repo's convention for a red probe), so it stays the fix's red test. A probe meant for a fixer is copied by the integrator into the fixer's worktree; never point an agent at where it lies.

**`delegation.md` ▸ Workflow step 8**, replacing "remove the worktrees and their branches":

> remove each worktree once `git -C <worktree> status --porcelain` lists nothing you have not integrated or chosen to discard (a reviewer's probes included), and its branch

**`delegation.md` ▸ Workflow step 3:** the same condition beside the removal command, or the guard below in its place.

## A guard, because wording alone wasn't enough

The status check in step 8 is one the integrator could already have run, and both times didn't. Cleanup runs on autopilot late in a session, when the integrator's context is fullest. So the rule should be backed by a tool that makes the slip impossible rather than unlikely:

- **A worktree-removal script** (for example `scripts/worktree-rm <name>`, or a verb of the `agents` CLI so every managed repo gets it). It refuses when the worktree holds an untracked or modified file whose contents main lacks, and prints those files. A `--discard` flag deletes on purpose.
- **Point step 3, step 8 and the briefing guidance at the script** instead of `git worktree remove --force`.
- **Compare by content, not path.** A file the integrator copied into main under the same path counts as integrated when its bytes match; a file the integrator edited after copying (formatted, an ignore added) should match by path and be reported as "changed since copied", not refused.

## What would show it worked

No reviewer probe is lost across a few sessions of a repo that adopts it, and no session's gotchas records another loss.
