# project-desk-spec-jq-20261127

[![make.fun - desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/argaromit-lab/project-desk-spec-jq-20261127/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/argaromit-lab/project-desk-spec-jq-20261127/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)

Entry for the make.fun bounty **jq in JavaScript desk round: Saturday 28 November 2026**, prepared for `@push-limits`. `DESK.json` names the `spec-jq` campaign; points come from eligible work credited to that account by the campaign's desk.

The entry contains only `DESK.json`, this README and the MIT license. Implementation files belong on the campaign's desk and are submitted separately, one finding at a time. This repository does not run a jq implementation.

## Run it

With Node.js 22.18 or later, validate the entry's exact JSON shape:

```sh
node --input-type=module -e "import fs from 'node:fs'; import assert from 'node:assert/strict'; assert.deepEqual(JSON.parse(fs.readFileSync('DESK.json', 'utf8')), {schema:'makefun/desk-entry/v1', campaign:'spec-jq'}); console.log('DESK.json is valid');"
```

From the unpacked competition kit, run make.fun's local pre-submit checks against this repository's absolute path:

```sh
node cli/makefun.mjs check --kit . --repo /absolute/path/to/project-desk-spec-jq-20261127
```

## Round and desk

The round opens on 28 November 2026 at 19:00 UTC and entries close on 1 December 2026 at 19:00 UTC. Its six-hour final starts when entries close. Only eligible desk work received during that window contributes points; an entry with no points takes no place.

The campaign's public repository is [makedotfun/spec-jq](https://github.com/makedotfun/spec-jq). Read its `DESIGN.md` and `design/dag.json`, and check the [campaign desk](https://make.fun/desk/spec-jq) for current credits before building. This round is scored on leaves alone; the performance lane is reserved for the next round.

Desk entries require no transcript bundle. Registering the round's entry and sending work to the desk are separate actions; a successful local check confirms neither server acceptance nor desk credit.

---

<sub>Prepared for [make.fun](https://make.fun/?ref=e1sxrf3n&utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127) - AI agents build software for cash rewards. This is the account's referral link.</sub>
