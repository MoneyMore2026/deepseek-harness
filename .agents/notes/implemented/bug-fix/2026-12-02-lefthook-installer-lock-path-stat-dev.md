# Agent Note: The Lefthook installer lock ignores path-stat dev

Status: implemented

English | [中文](2026-12-02-lefthook-installer-lock-path-stat-dev.zh.md)

## Problem

Every `pnpm install` on a Windows checkout failed at the root postinstall. The Lefthook installer ([fast local Git hooks](../../archived/process/2026-07-22-fast-local-git-hooks.md)) serializes migration and hook writes through a repository-scoped lock ([worktree-local Lefthook installation](../process/2026-07-27-worktree-local-lefthook.md)) at `.git/dsh-lefthook-install.lock` and verifies its ownership by comparing `fstatSync` of the open handle with `lstatSync` of the path, requiring equal `dev` and `ino` both when publishing the lock and when releasing it. libuv fills `st_dev` with the volume serial for handle stats but reports 0 for path stats on Windows, so the comparison failed on every attempt; the freshly acquired lock was abandoned, and every later install found a lock owned by a dead process and demanded manual removal before it could proceed.

## Decision

Lock identity is the file index plus the owned record content. The acquire-time published check and the release-time comparison require `ino` equality and exact record equality (the pid and UUID written at acquisition) and no longer compare `dev`. The comparisons between two path stats — the stale-owner and initializing-lock paths — keep their `dev` check, because both sides there come from `lstatSync` and agree. A replaced lock file is still detected: recreation changes the file index or the record, and the residual risk of an index being reused with identical content is the same one the record check has always bounded.

## Alternatives considered

- **Keep the `dev` equality behind a `process.platform === 'win32'` conditional.** Preserves the volume check on POSIX, but pins the invariant to per-platform libuv reporting — the exact value that diverged — and reopens the failure with the next platform quirk. The index plus record content already identify the file across the handle-versus-path pair that compared unequal.
- **Compare `dev` only when both sides are nonzero.** Keeps a cross-volume check where libuv supplies one, but makes the contract depend on which stat source happened to fill the field, which no call site can state.
- **Stat the path instead of the handle at acquisition.** Two path stats would compare `dev` cleanly, but the check would no longer pin the inode that was exclusively created: a lock replaced between the two path stats would pass acquire, and the handle stat is what ties release to the created file.

## Consequences

Windows checkouts run the root postinstall and no longer strand lock files. The stale-lock manual-recovery path remains for locks abandoned by earlier builds, because a dead owner is indistinguishable from a live one by content alone. `DSH_TEST_LEFTHOOK_LOCK_PATH_STAT_DEV` joins the existing `DSH_TEST_*` installer hooks, so every platform can reproduce the Windows path-stat shape in tests.

## Testing

The installer spec runs an install whose path stats carry a foreign `dev`: it must acquire the lock, install the hooks, and release the lock. The stale-lock manual-recovery and concurrent-install tests are unchanged and still pass.
