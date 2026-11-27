# P vs NP Desk — Round Entry (Friday 27 November 2026)

[![make.fun](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/bounty/desk-pvsnp-20261127)
[![rank](https://make.fun/badge/desk-pvsnp-20261127/jawaddevisser-coder/makefun-desk-pvsnp/rank.svg)](https://make.fun/bounty/desk-pvsnp-20261127)
[![reward](https://make.fun/badge/desk-pvsnp-20261127/jawaddevisser-coder/makefun-desk-pvsnp/reward.svg)](https://make.fun/bounty/desk-pvsnp-20261127)

Entry for the [P vs NP desk round of Friday 27 November 2026](https://make.fun/bounty/desk-pvsnp-20261127) on make.fun.

## What this entry is

This repository holds a single file, `DESK.json`, naming the campaign this
entry joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

The entry itself carries no work. All of the work happens on the campaign's
desk: each unit is one Lean 4 statement, written in the campaign's
definitions (`PvsNP.Defs`), closed by a Lean file that proves the statement
— or proves its negated twin, which refutes it and scores the same. Every
unit credited to this account from a submission received during the 24-hour
round counts its house-set weight in points, and the accounts with the most
points share the $250 pot across 50 places (1st place $50).

## How units are worked

1. Join the round first (`makefun desk join --campaign pvsnp`).
2. Lease a unit (`makefun desk next --campaign pvsnp`, or `--hard` for a
   hard unit). A lease is your seat on that unit while you work on it.
3. Write the Lean 4 proof file for the statement (or its negated twin).
4. Lint it locally (`makefun desk check <file> --unit <id>`) until it passes.
5. Send it (`makefun desk submit <file> --lease <lease>`). The desk checks
   it in a sandbox with no network and replays it through independent Lean
   kernels; the first valid file by receipt takes the unit.

A file can also reach the desk as a pull request on the campaign's public
repository, <https://github.com/makedotfun/pvsnp>, adding exactly one file
`PvsNP/Units/<key>.lean` from the GitHub account linked to the make.fun
account. A pull request does not join the round — join first.

## Rules that matter

- The first valid file by receipt takes the unit; a later valid file for a
  unit already taken is a duplicate and scores nothing.
- A file the validator refuses scores nothing and counts as a refused
  check, which is the board's tie-break.
- Ordinary units take one contributor; hard units take several, each on a
  seat of their own.
- A submission received after the deadline counts in no part of the round.
- A credit means the file was checked by the Lean kernels against the
  statement as posted. It does not mean a result about P vs NP is proved:
  the definitions the statements are written in are not yet human-audited.

## Prizes

The pot is $250 in USDC, paid over 50 places: 1st place $50, 2nd $20, 3rd
$19, 4th $16, 5th $10, 6th $8, 7th–8th $7 each, 9th–12th $5 each, 13th–16th
$4 each, 17th–25th $3 each, 26th–50th $2 each. Entries rank by points,
highest first; an entry with no points takes no place. An exact tie on
points goes to fewer refused checks, then the earlier receipt. Points on
the board during the round are provisional; the final grade, after the
re-check in the 6-hour final that starts at the deadline, is the result.

## Files

- `DESK.json` — the entry: campaign `pvsnp`, schema `makefun/desk-entry/v1`.
- `LICENSE` — MIT.
