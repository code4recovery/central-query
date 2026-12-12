# Design

## Context

See proposal.md for motivation. The following observations describe `main` at `5b2c231`; they were derived by reading the code, not by running it:

- `validateTemporalParams` in `src/meetings.controller.ts` already implements most of the rules. For a scheduled query it always sets `start` (to the request time when absent) and sets `hours` to 1 only for an empty query or a start-only query.
- When `start` is set and `hours` is not, `lowerUpperLimits` in `src/utils/dates.ts` falls back to 168 hours, so "no time window" is implemented today as "one full week from `start`".
- Meetings recur weekly. The `scheduled-meetings` view computes each meeting's next occurrence relative to the current time (`nextEventUTC`), derives a weekday-and-time key from it (`rtc`), and sorts by `nextEventUTC` ascending. Time windows are matched against `rtc`.
- For non-weekly windows spanning three or more UTC days, the range builder includes only the first and last days and omits the intervening days.
- `rtc` carries the UTC offset in effect at the meeting's next occurrence, while the window ranges carry the offset in effect on the `start` date. When a clock change falls between the two, for example a `start` more than a week away, a meeting inside the window can fall outside its `rtc` range and be excluded.
- The public `limit` is currently applied after that sort. Scheduled results are ordered by next occurrence from **now**, not from `start`.
- When `limit` is omitted, the current controller uses 1000 for scheduled and unscheduled queries. The scheduled fallback of 300 is unreachable because `start` is always set.
- `validateTemporalParams` is not exported, so it has no unit test.
- An unmerged branch on the upstream repository, `fix/42-45-meetings-query-validation-temporal-defaults`, already contains work on this issue: validation for #42 and the default rules for #45 in one module, with unit and Cypress tests. The conformance columns in the matrix describe `main`, not that branch.

Since baseline `5b2c231`, `main` has updated the managed meeting views to add days in the meeting's timezone and added clock-change tests. For MVP, the views continue to calculate occurrences relative to now. On 2026-12-11, adding one week to `nextEventUTC` with `$dateAdd` in the meeting's `timezone` was checked in Compass: for an America/Los_Angeles meeting it keeps noon local time across the US spring-forward change, 167 elapsed hours later.

## Goals / Non-Goals

**Goals:**

- Make the scenario matrix a checked-in, tested artifact.
- Bring the rows that diverge on `main` in line with the specification.
- Remove the public `limit` parameter while retaining a server-enforced maximum.

**Non-Goals:**

- Implementing general invalid-value validation independently of issues #42 and #48. Empty supported filters are to be rejected with 400 responses in coordination with that work.
- Full weekly schedules; clients that need another day request a new window starting at that weekday.
- Randomized ordering (issue #2).
- Applying temporal filters to `scheduled=false`; a supplied `start` still requires a valid `timezone`, and unscheduled queries remain subject to a server-enforced maximum.
- Request-relative scheduled occurrence timestamps and ordering; revisit both after MVP.
- Deterministic truncation among meetings tied on all ordering keys, and an explicit order for unscheduled meetings; the cap does not guarantee the same subset across requests. Revisit after MVP, once result sizes are known.

## Scenario matrix

This matrix adapts the examples from issue #45 to supported parameters; it is not the unchanged issue matrix. X is a valid local date-time, and Z is its required named timezone. The effective start keeps the requested occurrence when it has not ended and begins less than a week after now; otherwise it moves by whole local weeks, and it is never earlier than now (decision 14). The cap applies to each response, so "matching" does not mean every match is returned.

| Row | Query                                    | start | hours | Result                                                          | Rationale                          | On `main`                                                                        | Tested today          |
| --- | ---------------------------------------- | ----- | ----- | --------------------------------------------------------------- | ---------------------------------- | -------------------------------------------------------------------------------- | --------------------- |
| 1   | (empty)                                  | now   | 1     | Next hour                                                       | Default for casual queries         | Conforms                                                                         | Yes (Cypress)         |
| 2   | `?start=X&timezone=Z`                    | X     | 1     | 1 elapsed hour from the effective start                         | User specified time, assume window | Defaults conform; timezone and roll-forward differ; far-future matching differs (see note C) | No                    |
| 3   | `?hours=24`                              | now   | 24    | Next 24 hours                                                   | Auto-add start for time window     | Defaults conform; window may omit days (see note B)                              | Partly (bounds tests) |
| 4   | `?start=X&timezone=Z&hours=24`           | X     | 24    | 24 elapsed hours from the effective start                       | Both explicit                      | Defaults conform; timezone, roll-forward and window matching differ (see notes B, C) | No                    |
| 5   | `?formats=D`                             | -     | -     | Matching D-format meetings                                      | Filter only; no default hour       | Conforms in effect (see note A)                                                  | No                    |
| 6   | `?start=X&timezone=Z&formats=D`          | X     | -     | Matching D-format meetings, ordered by next occurrence from now | No default hour                    | Timezone handling differs; far-future matching differs (see note C)              | No                    |
| 7   | `?start=X&timezone=Z&hours=24&formats=D` | X     | 24    | Matching D-format meetings in the effective window              | Explicit window and filter         | Defaults conform; timezone, roll-forward and window matching differ (see notes B, C) | No                    |
| 8   | `?hours=24&formats=D`                    | now   | 24    | Matching D-format meetings in the window                        | Default start and filter           | Defaults conform; window may omit days (see note B)                              | No                    |
| 9   | `?scheduled=true`                        | now   | 1     | Next hour                                                       | Explicit default schedule          | No default hour                                                                  | No                    |
| 10  | `?start=X&timezone=Z&scheduled=true`     | X     | 1     | 1 elapsed hour from the effective start                         | Explicit default schedule          | No default hour                                                                  | No                    |
| 11  | `?timezone=Z` or `?timezone=Z&scheduled=true` | now | 1   | Next hour                                                       | `timezone` is redundant without `start` | Not checked                                                                 | No                    |
| 12  | `?hours=24&timezone=Z`                   | now   | 24    | Next 24 hours                                                   | `timezone` is redundant without `start` | Not checked                                                                 | No                    |
| 13  | `?start=X&timezone=Z&hours=24&scheduled=true` | X | 24    | 24 elapsed hours from the effective start                       | Explicit default schedule and window | Not checked                                                                   | No                    |
| 14  | `?scheduled=false` (with or without `start`, `hours`, `timezone`) | - | - | Unscheduled meetings; temporal filters ignored         | Unscheduled mode                   | Not checked                                                                      | No                    |

Row 14 still requires a valid `timezone` when `start` is supplied.

### Position of `start`

Rows 2, 4, 6, 7, 10 and 13 also depend on where the requested slot falls relative to now. Each case applies to every one of those rows that has a duration (decisions 14 and 17).

| Case                                                       | Effective window                                              |
| ---------------------------------------------------------- | ------------------------------------------------------------- |
| Slot already ended                                         | Rolls forward by whole local weeks                            |
| Slot in progress                                           | Begins at now and keeps its end                               |
| Slot later within the week                                 | Kept as requested                                             |
| Slot a week or more away                                   | Brought back to the last occurrence beginning less than a week after now |
| Requested slot later in the week while its previous occurrence is in progress | Kept as requested                            |
| Skipped or repeated local start                            | First valid time after the gap, or the earlier occurrence     |

**Note A.** The intended filter-only behavior has no default hour, but `main` applies a one-week range starting 9 minutes before now. Because meetings recur weekly, that approximates no time filter, except for meetings whose weekday-and-time falls in the one-minute gap between 10 and 9 minutes ago. This change omits the time-range match entirely instead.

**Note B.** `main` builds weekday-and-time ranges for only the first and last UTC day of the window, so a 24-hour window that starts within nine minutes after UTC midnight (counting the lookback) skips the whole middle day. Matching on instants (decision 17) removes this.

**Note C.** `main` matches the window's UTC weekday-and-time ranges against the view's `rtc`, which uses the offset at the meeting's next occurrence. A window whose date has a different offset, such as a `start` weeks away across a clock change, can miss meetings inside it unless windows are matched on occurrence instants within the coming week (decisions 14 and 17). For example, with now on March 1, 2027, a Sunday 06:30 New York meeting has `rtc` `7:11:30`, so a request for `start=2027-03-21T06:00:00&timezone=America/New_York&hours=1` (09:51 to 11:00 UTC) excludes it although it occurs at 10:30 UTC.

## Logic rules

Adapted from issue #45 for supported parameters. Ignore `limit` and other unknown parameters. Treat `scheduled=true` and `timezone` as redundant for default-window rules. `scheduled=false` ignores temporal filters but a supplied `start` requires a valid `timezone`.

```
IF no supported query params other than scheduled=true and timezone:
    start = now, hours = 1
ELSE IF hours provided AND start NOT provided:
    start = now, use provided hours
ELSE IF start provided AND no other params except hours, timezone and scheduled=true:
    use provided start; IF hours NOT provided: hours = 1
ELSE (other supported params exist: formats, languages, ...):
    do NOT apply default hours; use start/hours only if explicitly provided
```

## Decisions

1. **Extract the default rules into an exported pure function.** Move the logic out of the controller into a function that takes the parsed parameters and the request time and returns `{ start, hours }`. _Why:_ the rules can then be covered by a table-driven Jest test with one case per matrix row, which makes the test file the executable matrix. _Alternative considered:_ Cypress only. Rejected because time-dependent end-to-end assertions are slow and harder to make exact.
2. **Pass the request time in as an argument.** _Why:_ deterministic tests without faking the clock.
3. **Keep one Cypress test per matrix row as well.** _Why:_ interactions between the controller, window bounds and views cannot be covered by unit tests of the default rules alone.
4. **Ship validation with the time-window change.** Coordinate with #42 and #48 so malformed `start`, malformed, fractional or out-of-range `hours`, and empty supported filters return 400 with a problem document. Accept integer `hours` from 1 through 24. Continue to ignore `limit`. Support for durations below one hour is deferred.
5. **Remove the public `limit` parameter and retain a server-enforced maximum.** Ignore `limit` entirely, including when determining time-window defaults. Apply a maximum of 1,000 meetings to scheduled and unscheduled queries, with or without a time window. _Why:_ no current clients send `limit`, but broad queries still need a result-size bound. Review the cap against response sizes and performance after deployment.
6. **Order scheduled results by occurrence relative to now for MVP.** Filter-only requests keep the scheduled view's ordering by next occurrence, with ties ordered most recently updated first (the view's `updatedAt` sort). Windowed requests are ordered by the matched occurrence (decision 17); their tie-break is to be revisited, because the view removes `updatedAt`. Then apply the server maximum. Unscheduled meetings retain database order. Revisit request-relative ordering after MVP.
7. **Signal truncation with `Results-Truncated`.** Return at most 1,000 matching meetings and set `Results-Truncated: true` when more than 1,000 match, or `Results-Truncated: false` otherwise. Set the header on every successful meetings response and expose it to browser clients. Apply a pipeline limit of 1,001 so the extra match identifies truncation in the same aggregation; return only the first 1,000 in the response.
8. **Treat `scheduled=true` as redundant for default-window rules.** A request with only `scheduled=true` gets the same default window as an empty query; adding it to `start=X` retains the one-hour default. `scheduled=false` continues to ignore temporal parameters.
9. **Preserve the current lookback for now.** Keep the existing nine-minute adjustment for both explicit and default starts, including its minute-based boundaries; test it alongside the view's ten-minute grace logic. A standardized ten-minute lookback can be considered separately.
10. **Ignore unknown parameters for default-window rules.** They do not change which defaults apply.
11. **Require integer elapsed hours.** Accept whole-hour values from 1 through 24, measured as elapsed time across clock changes; consider fractional hours separately. _Why:_ the API does not provide full weekly schedules, and a client can request the next 24 hours from any weekday. A 24-elapsed-hour window can be shorter or longer than a local calendar day across a clock change; that is acceptable for MVP.
12. **Return the matched occurrence, relative to now, for MVP.** For a windowed request, `timeUTC` is the occurrence that matched the window (decision 17): the meeting's next occurrence or the one after it, both relative to now. For a filter-only request, `timeUTC` is the next occurrence. A future `start` selects a weekly window, not the date returned in `timeUTC`. Detail and group-info behavior remains unchanged. Revisit request-relative occurrence timestamps after MVP.
13. **Interpret a supplied start in a named timezone.** Require a local ISO 8601 date-time without an offset and a valid IANA `timezone`; a missing timezone is a 400 even on an unscheduled request with `start`. No timezone is required when `start` is omitted. Treat `timezone` as a companion to `start`, not a filter for default-window rules.
14. **Resolve a supplied `start` to a weekly window near the requested date.** Treat `start` and `timezone` as a weekly slot (local weekday and wall-clock time). The requested occurrence takes precedence. Starting from it: (1) while it begins a week or more after now, and the occurrence one local calendar week earlier has not ended, move back one week; (2) while it has ended, move forward one week; (3) otherwise keep it, even when the slot's previous occurrence is still in progress. A week after now means the same local wall-clock time seven calendar days later in the named timezone, not 168 elapsed hours. Never moving back onto an occurrence that has ended matters during a repeated local hour: decision 15 resolves a repeated start to its earlier occurrence, which can have ended even though its wall-clock time is later than now's. For a window in progress, keep its end and begin it at now, so the lookback reaches back at most nine minutes before now; do not return meetings that started before the lookback. Resolve the effective date's offset in the named timezone, keeping the requested local weekday and wall-clock time across offset changes. _Why:_ a client that asks for a date within the coming week gets that date, not an earlier overlapping occurrence of the same slot (Copilot review on PR #64). Meetings recur weekly and occurrences are already relative to now, so every effective window starts less than a week after now, ends at most 24 hours later, and lies within the occurrences decision 17 matches; OIAA Direct does not need meetings that started before the lookback. Filter-only requests without `hours` retain no implicit duration.
15. **Resolve clock changes explicitly.** For a skipped local start, use the first valid time after the gap; for a repeated local start, use the earlier occurrence. Verify these rules rather than assuming MongoDB's or a date library's default behavior matches them.
16. **Omit the time-range match when there is no duration.** A request with a supported filter and no `hours` applies no time-range match, instead of the one-week fallback on `main`; `start` has no windowing effect in that case. Remove the weekly-range special case from `lowerUpperLimits`, since `hours` is limited to 24 and windows are matched on occurrences (decision 17). _Why:_ every scheduled meeting recurs weekly, so a one-week range only approximated "no filter" and left a one-minute gap. Filter-only requests skip the occurrence stages; their ordering, tie-breaking and the server maximum come from the view and are unaffected.
17. **Match the effective window against each meeting's next two occurrences.** Compute the window's UTC bounds once per request from the effective window of decision 14: the upper bound is the retained effective end (the resolved weekly start plus `hours`, calculated before clamping an in-progress window's start to now), and the lower bound is the effective start, after any clamping to now, minus the lookback, rounded down to the minute to preserve the current minute-based boundary (decision 9). For windowed requests, Central-Query appends stages after the view: build `[nextEventUTC, nextEventUTC + 1 week]`, adding the week with `$dateAdd` in the meeting's `timezone`; `$unwind` it; match the bounds on that value (at or after the lower bound, at or before the upper bound); and replace `nextEventUTC` with the matched value, because the response mapping (`preparedMeetings` in `src/meetings.service.ts`) sets `timeUTC` from `nextEventUTC`. Do not build weekday-and-time ranges and do not match `rtc` for windows. Filter-only requests skip these stages. The view is unchanged. _Why:_ a local week is 166 to 170 elapsed hours across clock changes (Antarctica/Troll moves 2 hours, Lord Howe 30 minutes), so no single elapsed limit makes `nextEventUTC` alone correct: a window near the end of the week can need a meeting's second occurrence. Every effective window starts within a week of now and lasts at most 24 hours, and the two occurrences cover at least 332 hours ahead, so any meeting in the window has one of them inside it. A meeting cannot match twice, because its occurrences are at least 166 hours apart. Occurrences are absolute instants, so a clock change cannot move a meeting into or out of a window, for meetings in any timezone (note C). It also removes the range builder and the three-UTC-day defect (note B). The stages cost the same in Central-Query as in the view, because MongoDB runs the view's pipeline ahead of the query's on every request; keeping them in Central-Query leaves the hand-created views unchanged and keeps the logic in tested code. _Trade-off:_ a far-future `start` is answered for its weekly slot in the coming week, so across a clock change the result reflects that week's offsets, not the requested date's.

## Risks / Trade-offs

- [Filter-only queries can return more than one hour's worth of meetings] → Apply the 1,000-meeting cap and verify OIAA-Direct against staging before the production rollout.
- [Removing a documented parameter changes the public contract] → Document that `limit` is ignored.
- [Results may be truncated, and the subset kept among meetings tied on all ordering keys may vary between requests] → Set `Results-Truncated` on every successful response and expose it to browser clients; accept the variation for MVP.
- [A future-dated search selects a weekly window but `timeUTC` and order remain relative to now, not the requested future date] → Document this MVP behavior and revisit request-relative dates and ordering after MVP.
- [A local-time selection cannot be recovered reliably from an old URL without its named timezone] → Require `timezone` with `start` and coordinate the client contract and staging verification with OIAA-Direct.
- [A far-future `start` is answered for its weekly slot in the coming week, so across a clock change the result reflects that week's offsets, not the requested date's] → Accept and document this behavior (decisions 14 and 17).
- [Matching is correct only if the second occurrence is one local week later in the meeting's own timezone] → Test weeks of 166, 167, 167.5, 168.5, 169 and 170 elapsed hours (for example Antarctica/Troll, America/Los_Angeles, Australia/Lord_Howe, Europe/London), a window that has just ended, a window in the last day of the week, and a meeting that started 10 to 50 minutes ago in the week before a fall-back.
- [The following occurrence is derived from `nextEventUTC`, not from the meeting's local schedule, so when the next occurrence falls in a skipped local time (for example 02:30 on a spring-forward night) the view's adjusted time carries into the following week, one hour off for that week] → Accept for MVP: it affects only meetings that start inside a skipped hour, for one week. Pin the behavior in a test and revisit after MVP; deriving from `day` and `time` would require the view to keep `time`.
- [Across local midnight, the view's grace does not reach back, so a window in the first 10 minutes after local midnight misses meetings that started in the 10 minutes before it] → Pre-existing view bug, out of scope for this change; tracked in #65.
- [The request's `start` is resolved in Node and occurrences are computed in MongoDB, each with its own timezone data] → Keep both current; a rule change one has and the other lacks shifts results by the size of the change.
- [The nine-minute lookback differs from the view's ten-minute grace, so a meeting that started between nine and ten minutes ago appears in the view but not in a window] → Keep both for now (decision 9) and test the boundary.
- [Validation changes the response for invalid inputs] → Coordinate #42 and #48, update the affected tests, and document the new 400 responses.
