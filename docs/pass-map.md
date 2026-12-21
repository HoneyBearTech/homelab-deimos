# Pass map

Each pass of planned, reviewed work on homelab-deimos: when, what shipped or was found, and where.

| Date | Pass | What shipped or was found | Pull request |
| --- | --- | --- | --- |
| 2026-12-16 | renovate-all-monday | Renovate's schedule is all of Monday instead of before 06:00 America/Chicago, because its hosted runs come only every few hours and missed the window. New major versions of the services wait for the maintainer to merge them. | This pull request |
| 2026-11-15 | deimos-renovate | Renovate config audit. The pre-commit hooks weren't tracked (the built-in manager is off by default and can't keep SHA pins), so they are now tracked by regex managers, along with their Node version. Runner major updates wait for Dependency Dashboard approval. Updates wait 3 days after release, with security updates exempt. The regex file patterns are anchored. The roadmap's open items need the host, a scratch machine or upstream. | [#98](https://github.com/HoneyBearTech/homelab-deimos/pull/98) |
| 2026-11-20 | renovate-automerge | Renovate merges its pull requests itself once every check passes, majors included; new versions wait 3 days, security fixes and image rebuilds don't. Tdarr and qBittorrent stay switched off in Renovate. `platformAutomerge` is true. The upgrading guide no longer promises a manual review before every merge. | #102 |
| 2026-12-21 | shellcheck-grep-pipes | The 2 checks in `scripts/restore.sh` and `scripts/smoke-test.sh` that piped a command into `grep -q` now hand grep the output directly (`< <(command)`, or `<<<` for a variable), so shellcheck 0.12 (SC2337, in Renovate's #125) passes. Under `pipefail`, a pipe could make a check that found its match report "not found" when grep stopped reading early; the new form can't. Same answers otherwise (tested side by side). Security review clear; second security review clear; code audit approved. | [#126](https://github.com/HoneyBearTech/homelab-deimos/pull/126) |
