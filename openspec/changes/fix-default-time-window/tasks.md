# Tasks

## 1. Coordinate validation

- [ ] 1.1 #42 and #48 have been reconciled with the agreed `limit` contract; verify the plans still agree before release

## 2. Implement the agreed behavior

- [ ] 2.1 Extract and implement the scheduled time-window defaults, treating `scheduled=true` as redundant and unknown parameters as ignored; verify the rules with table-driven Jest tests for the revised scenario matrix
- [ ] 2.2 Remove public `limit` handling and ignore its presence when applying defaults; verify requests that send `limit` follow the finalized contract
- [ ] 2.3 Calculate scheduled list `timeUTC` and order meetings relative to the supplied `start` or request time, retaining database order for ties and unscheduled meetings; verify focused tests cover future starts, timezone transitions and just-started occurrences within the lookback
- [ ] 2.4 Enforce the 1,000-meeting maximum after filtering and ordering for scheduled and unscheduled queries; verify focused tests cover both query types and cap boundaries
- [ ] 2.5 Set `Results-Truncated: true|false` on every successful response, based on whether more than 1,000 matches exist, and expose it to browsers; verify focused tests distinguish exactly 1,000 matches from more than 1,000
- [ ] 2.6 Implement the agreed validation with #42 and #48; verify integer `hours` at range boundaries succeed, while malformed `start`, fractional, malformed or out-of-range `hours` and empty supported filters return 400 with a problem document
- [ ] 2.7 Correct multi-day window matching; verify deterministic tests cover the three-UTC-day midnight scenario, longer windows and week wraparound, including lookback and window boundaries

## 3. Verify end-to-end behavior

- [ ] 3.1 Update Cypress tests for the revised time-window and filter matrix; verify returned meetings meet the finalized time-window, lookback and filter requirements
- [ ] 3.2 Test scheduled and unscheduled queries below, at and above 1,000 matches; verify result counts, filtering, ordering and truncation signaling
- [ ] 3.3 Update tests for requests containing `limit`, including malformed and duplicate values; verify they are ignored and clients cannot set the cap

## 4. Documentation and integration

- [ ] 4.1 Update the meetings API documentation and relevant type diagrams to remove the public `limit` option and describe the cap, compatibility behavior, time-window defaults, request-relative `timeUTC` and validation; verify documented examples against the e2e server
- [ ] 4.2 Run `npm test`, `npm run lint`, `npm run typecheck` and `npm run e2e:run`; verify all pass
- [ ] 4.3 Before production deployment, coordinate the OIAA-Direct fix for already-started time frames that incorrectly send a next-week `start`; have its maintainers exercise the affected and other queries against staging and verify the dates and results are acceptable

## Workflow follow-up

- After implementation, review the outcomes of issues #45 and #62.
- Archive the completed change so its specification is incorporated into `openspec/specs/meetings-time-window/`.
