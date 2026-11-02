# Handoff — dev flow

## Repository shape

- The local wiki lives as a sibling clone (`../DaemonCores-VE.wiki`) exposed
 through the `docs -> ../DaemonCores-VE.wiki` symlink — the docs model of the
 compressed-llm reference, no dependency on it.
- Repository-level hooks live in `.git/hooks` (the global
 `core.hooksPath` delegator runs them; the global commit-msg guard already
 rejects AI attribution lines). Two doc-sync hooks are installed here:
 - `post-commit` marks `docs-sync-pending` when a commit touches source
 paths without touching docs/wiki, and prints the reminder;
 - `pre-push` refuses a main push when the marker exists, when the wiki is
 dirty, or when the newest pushed commit is fresher than the last dated
 entry of the wiki `Handoff-Changes.md`. Update the wiki handoff pages
 in the same effort, commit the wiki, remove the marker, then push.
- The wiki clone itself carries a `pre-commit` hook (commit on main only)
 and a `.gitattributes` with `merge=union` on the pages that two lanes
 prepend to.

## Commit rules

- Zero AI attribution anywhere in a commit (message, author, body). The
 "why" of a fix goes into the body.
- British spelling in prose and documentation.
- The handoff pages are updated in the same commit as the change they
 describe; never "later" (state → Current-State, feature → Features,
 design choice → Decisions, bug/trap → Known-Issues, everything →
 Changes with a dated entry).
- Packages manifests keep the Debian-bootc house format: 2-space indents,
 `build: |` block scalars, blank line between entries; dedup exclusively
 via variants, a helper script is never the dedup mechanism.
- Before rewriting any house manifest, read the project git reference
 and copy its shape; prove semantic equivalence after the rewrite. A
 revert is not a fix.

## Validation gates used by this repo

- `bash -n` and a YAML parse for any workflow/manifest touched.
- Overlays: dry-run ALL patches on a fresh `dpkg-deb -R` tree before
 applying, all-or-nothing; `patch_guard.py` for the sha256 lock; drift
 exits 3 with a summary.
- Binary edits (`pvect-ostree`, `compose2bootc`) are synced manually to
 `/usr/sbin` on the host with an md5/sha256 note in the handoff.

## Worktree and lanes

- Multi-lane work keeps one ordered master state file on disk
 (`~/.hermes/plans/lxc-migration-state.md`); a lane never reopens a
 deliberate trade-off (DÉLIBÉRÉ sections).
- Lanes stop before any boundary that needs a human GO (cutover, data
 removal, network changes).