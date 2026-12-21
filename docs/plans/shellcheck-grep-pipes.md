# Plan: fix the scripts' grep checks that shellcheck 0.12 flags (shellcheck-grep-pipes)

## What Sean asked for

"3 team jobs": fix the new shellcheck warnings that stop Renovate's #125 from merging, one job per repo.

## What we found

- #125 updates shellcheck, the tool that checks the shell scripts, from 0.11 to 0.12. The new version adds warning SC2337, and CI fails on 2 lines here.
- Each line hands a command's output to `grep -q` through a pipe. `grep -q` stops reading at its first match, so the command before it can be cut off and fail. The scripts treat a failure anywhere in a pipe as a failure (`set -o pipefail`), so a check that did find what it looked for can, now and then, report that it didn't. It's rare with short output, but it's a real bug.
- The flagged lines:
- `scripts/restore.sh` line 95 (whether a folder is one the backup skips).
- `scripts/smoke-test.sh` line 454 (whether autoheal logged its restart).

## What we'll change

1. In each flagged line, hand `grep` the output directly instead of through a pipe: `grep -q PATTERN < <(command)` for a command's output, and `grep -q PATTERN <<< "$variable"` for text already in a variable. Each check keeps exactly what it looks for, and what it does when found or not found.
   *Checked by:* shellcheck 0.12 (and 0.11, on `main` today) passing on every script, the repo's tests, and for each changed line a small side-by-side test showing the old and new forms give the same answer for a match, no match, and empty output.
2. Record the job in the repo's notes (pass map and decisions log).

A merge deploys: the server's pull agent applies `main` within a couple of minutes. These scripts only run when someone runs a restore or the smoke test, so nothing runs differently on its own.

## Who's on it

Engineer, Security Officer, Auditor, and a second security reviewer, because these scripts run on the server.

## Risks

- A check whose command fails outright (for example `docker inspect` on a missing container) now gives grep empty input instead of failing the pipe. The Engineer checks each line still gives the same answer in that case.

## Out of scope

- Other scripts and repos (each repo with this warning is its own job).
- The rest of #125's updates.
