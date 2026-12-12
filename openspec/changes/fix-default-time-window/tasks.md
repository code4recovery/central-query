# Tasks

## 1. Coordinate validation

- [ ] 1.1 #42 and #48 have been reconciled with the agreed `limit` contract; verify the plans still agree before release

## 2. Implement the agreed behavior

- [ ] 2.1 Extract and implement the scheduled time-window defaults, treating `scheduled=true` as redundant and unknown parameters as ignored; verify the rules with table-driven Jest tests for the revised scenario matrix
- [ ] 2.2 Remove public `limit` handling and ignore its presence when applying defaults; verify requests that send `limit` follow the finalized contract
- [ ] 2.3 Keep scheduled `timeUTC` and ordering relative to now for MVP: windowed requests return and order by the matched occurrence, and filter-only requests keep the view's next occurrence and most-recently-updated tie-break; verify a future-dated weekly search returns an occurrence relative to now, and that unscheduled ordering is unchanged
- [ ] 2.4 Enforce the 1,000-meeting maximum after filtering and ordering for scheduled and unscheduled queries; verify focused tests cover both query types and cap boundaries
- [ ] 2.5 Set `Results-Truncated: true|false` on every successful response, based on whether more than 1,000 matches exist, and expose it to browsers; verify focused tests distinguish exactly 1,000 matches from more than 1,000
- [ ] 2.6 Implement the agreed validation with #42 and #48; require a valid named `timezone` with a supplied local `start`, verify integer `hours` at range boundaries succeed, and verify missing or invalid timezone, malformed `start`, fractional, malformed or out-of-range `hours` and empty supported filters return 400 with a problem document
- [ ] 2.7 Match the effective window on each meeting's next two occurrences: for windowed requests, append stages after the view that build `[nextEventUTC, nextEventUTC + 1 week]` (the week added with `$dateAdd` in the meeting's `timezone`), `$unwind` it, match it at or after the start minus the lookback (that lower bound rounded down to the minute) and at or before the end, replace `nextEventUTC` with the matched value so `preparedMeetings` emits it as `timeUTC`, and sort by it; filter-only requests skip these stages; remove the weekday-and-time range construction and `rtc` window matching in `dates.ts` and `pipelineFromQuery.ts`; verify deterministic tests cover same-day, two-day and three-UTC-day windows (the 24-hour window starting within nine minutes after UTC midnight), Sunday-to-Monday wraparound, inclusive lower and upper bounds including the lookback, a window near the end of the week that matches a meeting's following occurrence, and that no meeting is returned twice; include a nonzero-seconds regression showing that a 12:00:45 start includes an 11:51:00 meeting; confirm in the e2e server that the stages run against the unchanged view and that the January 19 following-occurrence scenario returns `timeUTC` equal to January 19, 2026 at 12:00 UTC, not January 12
- [ ] 2.8 Resolve a supplied local `start` to its effective weekly occurrence, using the named timezone and the offset on that effective date: compute the local calendar-week distance arithmetically and resolve the candidate and neighboring occurrences with bounded work, rather than iterating through every intervening week; preserve the effective-window rules for moving back, rolling ended windows forward, keeping the requested occurrence, and keeping an in-progress window's end while beginning it at now; build the UTC window bounds from that effective window; verify bounded work for a valid distant date such as `9999-12-31T09:00:00` in UTC; verify elapsed-hour durations, skipped and repeated local times, offset changes across DST, the far-future (March 7), day-before-clock-change (March 14), in-progress (March 7) and fall-back (October 31) scenarios, including a meeting in a different timezone from the request, a window that has just ended, a requested slot later in the week while its previous occurrence is in progress (January 18, 2026), a requested slot just over 168 elapsed hours ahead but within one local week across a fall-back (kept as requested, not moved into the past), a far-future request whose brought-back occurrence would fall in a repeated local hour and has already ended (stops one week later instead), and a just-ended slot that rolls into a 169-hour week (London, October 24, 2026)
- [ ] 2.9 Omit the time-range match for filter-only requests without `hours`; verify filter-only queries return matching meetings at every weekday and time, including the former one-minute gap, ordered by the view
- [ ] 2.10 Verify the following occurrence is one local week later in the meeting's own timezone, by substituting fixed dates for `$$NOW` (as in `views.next-event-dst.spec.ts`): cover weeks of 166 and 170 elapsed hours (`Antarctica/Troll`), 167 and 169 (`America/Los_Angeles`, `Europe/London`), 167.5 and 168.5 (`Australia/Lord_Howe`), and a 168-hour control
- [ ] 2.11 Pin the MVP behavior for a meeting whose next occurrence falls in a skipped local time: for a Sunday 02:30 `America/New_York` meeting with now on March 13, 2027, record the view's `nextEventUTC` for March 14 and verify the following occurrence is exactly one local week later, so a change in MongoDB's gap handling fails the test

## 3. Verify end-to-end behavior

- [ ] 3.1 Update Cypress tests for the revised time-window and filter matrix; verify returned meetings meet the finalized time-window, lookback and filter requirements
- [ ] 3.1a Make e2e time fully deterministic: the e2e server's `Date` is fixed by `scripts/setup-e2e-time.ts`, but the scheduled view reads MongoDB's `$$NOW`, which that mock cannot move. Substitute the fixed time for `$$NOW` in the view pipelines the e2e server creates (as `managed-view-pipelines.spec.ts` does); verify `timeUTC` and ordering in e2e responses follow the fixed time, then add exact-date e2e tests for the past-start, future-start and in-progress window scenarios
- [ ] 3.2 Test scheduled and unscheduled queries below, at and above 1,000 matches; verify result counts, filtering, ordering and truncation signaling
- [ ] 3.3 Update tests for requests containing `limit`, including malformed and duplicate values; verify they are ignored and clients cannot set the cap

## 4. Documentation and integration

- [ ] 4.1 Update the meetings API documentation and relevant type diagrams to remove the public `limit` option and describe the cap, compatibility behavior, local `start` and `timezone`, time-window defaults, now-relative `timeUTC` and validation; verify documented examples against the e2e server
- [ ] 4.2 Run `npm test`, `npm run lint`, `npm run typecheck` and `npm run e2e:run`; verify all pass
- [ ] 4.3 Before production deployment, coordinate OIAA-Direct's local `start` and named `timezone` requests; OIAA-Direct has confirmed it does not need meetings that started before the lookback, so have its maintainers exercise in-progress windows, DST transitions and other queries against staging and verify the dates and results are acceptable

## Workflow follow-up

- After implementation, review the outcomes of issues #45 and #62.
- After MVP, revisit request-relative scheduled occurrence timestamps and ordering.
- After MVP, revisit deterministic truncation for meetings tied on all ordering keys and for unscheduled meetings.
- After MVP, derive the following occurrence from the meeting's local `day` and `time` rather than from `nextEventUTC`, so a skipped-time adjustment does not carry into the next week (Copilot review on PR #64); this needs the view to keep `time`.
- Fix the scheduled view's grace across local midnight (#65); the lookback depends on it.
- Decide the tie-break for windowed results; the view removes `updatedAt` before Central-Query's stages run.
- Before each deployment, check that the timezone data in Node and in MongoDB are current, since the request's `start` is resolved in one and occurrences in the other.
- Archive the completed change so its specification is incorporated into `openspec/specs/meetings-time-window/`.
