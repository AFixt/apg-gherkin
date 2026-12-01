# apg-gherkin — Backlog plan

As of 2026-11-28, facts re-verified against origin on 2026-12-01.
Tier 5 (product registry: Honu/Revenant ecosystem).
Tracker: GitHub AFixt/apg-gherkin.

Sources: 1 open issue (#83), 1 open PR (this plan, #85),
`claude-memory/memory/backlog/github/AFixt__apg-gherkin.md`, README,
fetched `origin/main`@430fd61 (2026-04-10) and `origin/develop`@8f5795c
(2026-10-30), and the upstream w3c/aria-practices tooltip page via `gh api`.

## Goal

Keep `features/` correct against the APG. The only open item, #83, is an
upstream watch. The plan keeps it as a watch and gets the merged develop
work (#81, #82, #84) onto `main`.

## Definition of Done

- [ ] The #83 trigger is re-checked once with Command A below. The result
  is on #83.
- [ ] Karl answers Decision 1 (develop -> main release).
- [ ] If Decision 1 is yes: Command B below prints 3.
- [ ] No open PR remains.

Nothing outside this list is required for Done.

## Current state

- Repo holds Gherkin `.feature` files only. No package.json, no tests,
  no `.github/` workflows, no CI gate.
- measured (origin, 2026-12-01): `origin/main..origin/develop` holds #81,
  #82 and #84. None of them is on `main`, so the default branch still
  shows the pre-#82 `tooltip.feature`.
- measured (origin, 2026-12-01): `origin/main` is 2026-04-10;
  `origin/develop` is 2026-10-30.
- measured (2026-12-01): #83's trigger has not fired. The upstream page
  still has the work-in-progress banner (count 1), and
  w3c/aria-practices#128 is open.
- No unmerged local work found.

## Finish first: existing work

No open PRs besides this plan (#85). WIP rule: at most 1 open PR.

## Work items (in order)

### Milestone 1: watch and release

| Ref | Done when | Verify | Size | Depends on |
|---|---|---|---|---|
| #83 trigger | Dated comment on #83: fired or not. | Command A | S | none |
| Release | `main` holds #81, #82, #84. | Command B | S | Decision 1 |

Command A prints 1 while the trigger has not fired:

```sh
P=content/patterns/tooltip/tooltip-pattern.html
gh api "repos/w3c/aria-practices/contents/$P" --jq .content \
  | base64 -d | grep -c 'work in progress'
```

Command B prints 3 once the release has landed (0 on 2026-12-01):

```sh
git fetch origin main
git log --oneline origin/main | grep -cE '#8[124]([^0-9]|$)'
```

If the trigger has fired, #83 becomes real work: rewrite the three removed
scenarios from the consensus text. That is a new plan revision, not part
of this one.

## Close or defer (not in this plan)

- Defer #83: valid upstream watch. It returns when the APG tooltip page
  loses its work-in-progress banner.

## Decisions needed from Karl

1. Release `develop` to `main` so #81, #82 and #84 reach the default
   branch? **Recommended: yes.** No code ships: it changes `.feature`
   files only. Those files are the canonical pattern list for the
   downstream apg-* repos, so they get the corrected patterns from `main`.
   It blocks the third Done line.

## Guardrails against drift

- New issues filed after 2026-11-28 do not enter this plan unless they
  block a Done line. They go to the tracker, not here.
- No refactors, upgrades or "while I'm here" changes beyond the listed
  items.
- Each PR maps to one listed item and says "Closes #N" or "Part of #N".
- Change this plan only by editing it with a dated Change log line
  stating why.
- Stop condition: when every Done line is checked, stop and report. Do
  not keep polishing.
- Do not restore the removed tooltip scenarios before the trigger fires
  (#83 body).
- Never restore "Implementing Tooltip with JavaScript and CSS" in its old
  form (#83 body).

## Risks

- hypothesis: a drain re-picks #83 each sweep and wastes a slot.
  Mitigation: #83 carries the `blocked` label, which drains skip.

## Change log

- 2026-11-28: Created from the backlog (1 issue, 0 PRs, no Jira).
- 2026-12-01: Review fixes. Re-verified facts against origin; added #81
  to the release scope; corrected the Done-line reference and the
  "docs-only" wording; wrapped for markdownlint.
