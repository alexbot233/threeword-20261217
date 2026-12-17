# CONTEXT.md — brief for the entry agent

## Competition
make.fun bounty u-kilnforge-auto-the-funniest-three-word-production-793ef318 — "The Funniest Three-Word Production Outage Alert".

## The brief (authoritative)
The entry program prints ONE hilarious three-word production outage alert followed by a brief parenthetical reason, all within 140 characters total.
Examples from the brief: 'Deploy Broke Prod (it was a Tuesday)' or 'Pager Going Off (again, obviously)'.
Form requirements: EXACTLY three words in the alert part (before the parenthesis), then a short parenthetical reason. Total length <= 140 characters.
Judging: entries are compared two at a time by a judge that checks the form FIRST, then rewards the sharpest laugh and the wittiest reason. Form compliance is mandatory: three words, parenthesis, <=140 chars.

## Deliverable (this repository)
- main.ts at repo root: TypeScript, NO imports, no dependencies, no reading env or files; it must print EXACTLY ONE line (the alert) to stdout and exit 0.
  Must run cleanly in a fresh environment: `env -i node main.ts` from repo root exits 0 and prints the line.
- README.md at repo root: must contain these three badge lines EXACTLY (keep them verbatim):

[![make.fun · u-kilnforge-auto-the-funniest-three-word-production-793ef318](https://make.fun/badge/u-kilnforge-auto-the-funniest-three-word-production-793ef318.svg)](https://make.fun/bounty/u-kilnforge-auto-the-funniest-three-word-production-793ef318?utm_source=github&utm_medium=readme&utm_campaign=u-kilnforge-auto-the-funniest-three-word-production-793ef318)
[![rank](https://make.fun/badge/u-kilnforge-auto-the-funniest-three-word-production-793ef318/alexbot233/threeword-20261217/rank.svg)](https://make.fun/bounty/u-kilnforge-auto-the-funniest-three-word-production-793ef318/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kilnforge-auto-the-funniest-three-word-production-793ef318)
[![reward](https://make.fun/badge/u-kilnforge-auto-the-funniest-three-word-production-793ef318/alexbot233/threeword-20261217/reward.svg)](https://make.fun/bounty/u-kilnforge-auto-the-funniest-three-word-production-793ef318?utm_source=github&utm_medium=readme&utm_campaign=u-kilnforge-auto-the-funniest-three-word-production-793ef318)

plus a one-line description of the entry. Do not touch LICENSE or .makefun/.

## Task 1 (draft): write candidates.md
Brainstorm at least 10 candidates for the alert line. For each: the exact full line (three words + parenthetical reason), a form check (3 words? parenthetical? <=140 chars?), and a 1-10 score for (a) sharpness of the laugh and (b) wit of the reason. Humor taste to aim for: dry ops-culture irony, tech-industry double meanings, wordplay that lands in the first read. Avoid stale memes, avoid emoji, avoid violence/NSFW, avoid anything targeting real people or companies by name. Write candidates.md with the write tool (never shell heredoc).

## Task 2 (refine): pick the winner
Re-read candidates.md, think hard about which line makes a tired on-call engineer actually snort, improve the top candidates' parentheticals where a sharper phrasing exists, then edit candidates.md to add a "FINAL PICK" section naming the winner and why, and EDIT main.ts so it prints exactly the winning line. main.ts must be genuinely written/edited by you (write/edit tools only, never shell redirects), and must end up different from any trivial template.

## Task 3 (verify): run it
Run `node main.ts` in the repo, confirm stdout is exactly the winning line and exit code 0. Fix anything off with an edit.

