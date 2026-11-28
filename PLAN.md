# apg-gherkin — Backlog plan

As of 2026-11-28. Tier 5 (product registry: Honu/Revenant ecosystem). Tracker: GitHub AFixt/apg-gherkin.
Sources read: 1 open issue, 0 open PRs, `claude-memory/memory/backlog/github/AFixt__apg-gherkin.md`,
README, local `origin/main`@430fd61 (2026-04-10) and `origin/develop`@8f5795c (2026-10-30), not fetched.
Not checked: the upstream APG tooltip page today; live GitHub state after the 2026-11-28 bundle.

## Goal

Keep `features/` correct against the APG. The only open item, #83, is an upstream watch. The plan
keeps it as a watch and gets the merged develop work onto `main`.

## Definition of Done

- [ ] The #83 trigger is re-checked once with the command in "Work items". The result is on #83.
- [ ] Karl answers Decision 1 (develop -> main release).
- [ ] If Decision 1 is yes: `git log origin/main` contains the #82 and #84 merges.
- [ ] No open PR remains.

Nothing outside this list is required for Done.

## Current state

- Repo holds Gherkin `.feature` files only. No package.json, no tests, no CI gate.
- measured (memory 2026-11-07): PR #84 merged into `develop`, not `main`. `main` still shows the
  pre-#82 `tooltip.feature`.
- measured (local refs): `origin/main` is 2026-04-10; `origin/develop` is 2026-10-30.
- measured (memory 2026-11-07): #83's trigger had not fired. The upstream page still had the
  work-in-progress banner, and w3c/aria-practices#128 was open.
- Local branches: `develop` and `main` only. No unmerged local work found.

## Finish first: existing work

No open PRs. WIP rule: at most 1 open PR.

## Work items (in order)

### Milestone 1: watch and release

| Ref | Done when | Verify | Size | Depends on |
|---|---|---|---|---|
| #83 trigger check | A dated comment on #83 says fired or not fired. | `gh api repos/w3c/aria-practices/contents/content/patterns/tooltip/tooltip-pattern.html --jq .content \| base64 -d \| grep -c 'work in progress'` (1 = not fired) | S | none |
| Release develop -> main | `main` holds #82 and #84. | `git log --oneline origin/main \| grep -E '#8[24]'` | S | Decision 1 |

If the trigger has fired, #83 becomes real work: rewrite the three removed scenarios from the
consensus text. That is a new plan revision, not part of this one.

## Close or defer (not in this plan)

- Defer #83: valid upstream watch. It returns when the APG tooltip page loses its
  work-in-progress banner.

## Decisions needed from Karl

1. Release `develop` to `main` so #82 and #84 reach the default branch? **Recommended: yes.**
   It is docs-only. It blocks the second Done line.

## Guardrails against drift

- New issues filed after 2026-11-28 do not enter this plan unless they block a Done line.
  They go to the tracker, not here.
- No refactors, upgrades or "while I'm here" changes beyond the listed items.
- Each PR maps to one listed item and says "Closes #N" or "Part of #N".
- Change this plan only by editing it with a dated Change log line stating why.
- Stop condition: when every Done line is checked, stop and report. Do not keep polishing.
- Do not restore the removed tooltip scenarios before the trigger fires (#83 body).
- Never restore "Implementing Tooltip with JavaScript and CSS" in its old form (#83 body).

## Risks

- hypothesis: the drain re-picks #83 each sweep and wastes a slot. Mitigation: memory already
  says exclude it until w3c/aria-practices#128 closes.

## Change log

- 2026-11-28: Created from the backlog (1 issue, 0 PRs, no Jira).
