# Design

## Context

See proposal.md for motivation. The following observations describe `main` at `5b2c231`; they were derived by reading the code, not by running it:

- `validateTemporalParams` in `src/meetings.controller.ts` already implements most of the rules. For a scheduled query it always sets `start` (to the request time when absent) and sets `hours` to 1 only for an empty query or a start-only query.
- When `start` is set and `hours` is not, `lowerUpperLimits` in `src/utils/dates.ts` falls back to 168 hours, so "no time window" is implemented today as "one full week from `start`".
- Meetings recur weekly. The `scheduled-meetings` view computes each meeting's next occurrence relative to the current time (`nextEventUTC`), derives a weekday-and-time key from it (`rtc`), and sorts by `nextEventUTC` ascending. Time windows are matched against `rtc`.
- For non-weekly windows spanning three or more UTC days, the range builder includes only the first and last days and omits the intervening days.
- The public `limit` is currently applied after that sort. Scheduled results are ordered by next occurrence from **now**, not from `start`.
- When `limit` is omitted, the current controller uses 1000 for scheduled and unscheduled queries. The scheduled fallback of 300 is unreachable because `start` is always set.
- `validateTemporalParams` is not exported, so it has no unit test.
- An unmerged branch on the upstream repository, `fix/42-45-meetings-query-validation-temporal-defaults`, already contains work on this issue: validation for #42 and the default rules for #45 in one module, with unit and Cypress tests. The conformance columns in the matrix describe `main`, not that branch.
- The rules on `main` are deployed to the staging site only. They are not live in production, so production clients have not yet seen the change in behavior.
- No current clients send `limit`, according to the team.

Since baseline `5b2c231`, `main` has updated the managed meeting views to add days in the meeting's timezone and added clock-change tests. The views still calculate occurrences relative to now; request-start-relative occurrences remain part of this change.

## Goals / Non-Goals

**Goals:**

- Make the scenario matrix a checked-in, tested artifact.
- Bring the rows that diverge on `main` in line with the specification.
- Remove the public `limit` parameter while retaining a server-enforced maximum.

**Non-Goals:**

- Implementing general invalid-value validation independently of issues #42 and #48. Empty supported filters are to be rejected with 400 responses in coordination with that work.
- Changing the bounds of `hours` (1 to 168).
- Randomized ordering (issue #2).
- Changing how `scheduled=false` handles temporal parameters; unscheduled queries remain subject to a server-enforced maximum.

## Scenario matrix

This matrix adapts the examples from issue #45 to supported parameters; it is not the unchanged issue matrix. X is any valid timestamp. The cap applies to each response, so "matching" does not mean every match is returned.

| Row | Query                         | start | hours | Result                                                        | Rationale                          | On `main`                             | Tested today          |
| --- | ----------------------------- | ----- | ----- | ------------------------------------------------------------- | ---------------------------------- | ------------------------------------- | --------------------- |
| 1   | (empty)                       | now   | 1     | Next hour                                                     | Default for casual queries         | Conforms                              | Yes (Cypress)         |
| 2   | `?start=X`                    | X     | 1     | 1 hour from X                                                 | User specified time, assume window | Defaults conform; ordering may differ | No                    |
| 3   | `?hours=24`                   | now   | 24    | Next 24 hours                                                 | Auto-add start for time window     | Defaults conform; window may omit days (see note C) | Partly (bounds tests) |
| 4   | `?start=X&hours=24`           | X     | 24    | 24 hours from X                                               | Both explicit                      | Defaults conform; ordering and window may differ (see note C) | No |
| 5   | `?formats=D`                  | -     | -     | Matching D-format meetings                                    | Filter only; no default hour       | Conforms in effect (see note A)       | No                    |
| 6   | `?start=X&formats=D`          | X     | -     | Matching D-format meetings, ordered by next occurrence from X | No default hour                    | Ordering may differ (see note B)      | No                    |
| 7   | `?start=X&hours=24&formats=D` | X     | 24    | Matching D-format meetings in the window                      | Explicit window and filter         | Defaults conform; ordering and window may differ (see note C) | No |
| 8   | `?hours=24&formats=D`         | now   | 24    | Matching D-format meetings in the window                      | Default start and filter           | Defaults conform; window may omit days (see note C) | No |
| 9   | `?scheduled=true`             | now   | 1     | Next hour                                                     | Explicit default schedule          | No default hour                       | No                    |
| 10  | `?start=X&scheduled=true`     | X     | 1     | 1 hour from X                                                 | Explicit default schedule          | No default hour                       | No                    |

**Note A.** Although the intended filter-only behavior has no default hour, `main` applies a one-week filter starting 9 minutes before now. Because meetings recur weekly, this approximates no time filter, except for meetings whose weekday-and-time falls in the one-minute gap between 10 and 9 minutes ago.

**Note B.** With `start=X` and no `hours`, `main` orders by next occurrence from now; the agreed behavior orders from X.

**Note C.** When a non-weekly window, including the lookback, spans three or more UTC days, `main` omits intermediate days from the matching ranges. For example, a 24-hour window starting at midnight can omit the entire start day.

## Logic rules

Adapted from issue #45 for supported parameters. Ignore `limit` and other unknown parameters. Treat `scheduled=true` as redundant for these rules. `scheduled=false` retains its existing handling and ignores temporal parameters.

```
IF no supported query params other than scheduled=true:
    start = now, hours = 1
ELSE IF hours provided AND start NOT provided:
    start = now, use provided hours
ELSE IF start provided AND no other params except hours and scheduled=true:
    use provided start; IF hours NOT provided: hours = 1
ELSE (other supported params exist: formats, languages, ...):
    do NOT apply default hours; use start/hours only if explicitly provided
```

## Decisions

1. **Extract the default rules into an exported pure function.** Move the logic out of the controller into a function that takes the parsed parameters and the request time and returns `{ start, hours }`. _Why:_ the rules can then be covered by a table-driven Jest test with one case per matrix row, which makes the test file the executable matrix. _Alternative considered:_ Cypress only. Rejected because time-dependent end-to-end assertions are slow and harder to make exact.
2. **Pass the request time in as an argument.** _Why:_ deterministic tests without faking the clock.
3. **Keep one Cypress test per matrix row as well.** _Why:_ the divergences in notes A and B come from the interaction between the controller, the range builder and the view's sort order, which a unit test of the rules cannot see.
4. **Ship validation with the time-window change.** Coordinate with #42 and #48 so malformed `start`, malformed, fractional or out-of-range `hours`, and empty supported filters return 400 with a problem document. Accept integer `hours` from 1 through 168. Continue to ignore `limit`. Support for durations below one hour is deferred.
5. **Remove the public `limit` parameter and retain a server-enforced maximum.** Ignore `limit` entirely, including when determining time-window defaults. Apply a maximum of 1,000 meetings to scheduled and unscheduled queries, with or without a time window. _Why:_ no current clients send `limit`, but broad queries still need a result-size bound. Review the cap against response sizes and performance after deployment.
6. **Order scheduled results relative to the request start.** Order scheduled meetings by their next occurrence relative to the supplied `start`, or relative to the request time when no explicit start is supplied. For meetings included by the lookback, use the just-started occurrence for ordering. Do not add a tie-breaker; retain the database order for ties. Unscheduled meetings retain database order.
7. **Signal truncation with `Results-Truncated`.** Return at most 1,000 matching meetings and set `Results-Truncated: true` when more than 1,000 match, or `Results-Truncated: false` otherwise. Set the header on every successful meetings response and expose it to browser clients. Apply a pipeline limit of 1,001 so the extra match identifies truncation in the same aggregation; return only the first 1,000 in the response.
8. **Treat `scheduled=true` as redundant for default-window rules.** A request with only `scheduled=true` gets the same default window as an empty query; adding it to `start=X` retains the one-hour default. `scheduled=false` continues to ignore temporal parameters.
9. **Preserve the current lookback for now.** Keep the existing nine-minute adjustment for both explicit and default starts, including its minute-based boundaries; test it alongside the view's ten-minute grace logic. A standardized ten-minute lookback can be considered separately.
10. **Ignore unknown parameters for default-window rules.** They do not change which defaults apply.
11. **Require integer hours.** Accept whole-hour values from 1 through 168; consider support for fractional hours, including durations below one hour, separately.
12. **Return scheduled list occurrences relative to the request start.** For `GET /api/v1/meetings`, `timeUTC` represents the meeting occurrence relative to the supplied `start`, or the request time when `start` is omitted. For meetings included by the lookback, use the just-started occurrence rather than the next weekly occurrence. Calculate the occurrence using the meeting's local schedule and timezone, including the offset on the occurrence date. Detail and group-info endpoints have no `start` parameter and retain their current next-occurrence-from-now values.

## Risks / Trade-offs

- [Filter-only queries can return more than one hour's worth of meetings] → Apply the 1,000-meeting cap and verify OIAA-Direct against staging before the production rollout.
- [Removing a documented parameter changes the public contract] → Document that `limit` is ignored.
- [Results may be truncated] → Set `Results-Truncated` on every successful response and expose it to browser clients.
- [A list result's `timeUTC` may differ from its detail or group-info value, and may refer to a past or future occurrence] → Document the list endpoint's request-relative meaning and verify consumers against staging.
- [OIAA-Direct may send a next-week `start` when the visitor selects a time frame that has already begun today, causing list results to carry next-week dates] → Coordinate the client fix and verify the affected queries against staging before production deployment. Central Query honors the supplied `start` rather than inferring the visitor's intent.
- [Timezone offsets can change between the request time and the requested occurrence] → Test occurrence calculations across daylight-saving transitions.
- [Validation changes the response for invalid inputs] → Coordinate #42 and #48, update the affected tests, and document the new 400 responses.
