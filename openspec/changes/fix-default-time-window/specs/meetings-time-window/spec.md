# Spec Delta

## Purpose

Defines how `GET /api/v1/meetings` chooses a query's time window and bounds the number of meeting results.

The temporal parameters are `start`, `timezone` and `hours`. Other supported filters include `formats`, `features`, `communities`, `languages`, `type` and `nameQuery`. The time-window requirements below apply to scheduled meetings. The existing nine-minute lookback adjustment and its minute-based boundaries are retained for explicit and default starts.

## ADDED Requirements

### Requirement: Default window for a query without parameters

When a request carries no supported query parameters other than an optional `scheduled=true` and an optional `timezone`, the system SHALL use a 1-hour window starting at the time the request is received, subject to the existing lookback. A timezone supplied without `start` does not change the default window.

#### Scenario: Row 1 - empty query

- **WHEN** a client requests `/api/v1/meetings` with no query parameters
- **THEN** the system uses the request time as the start and 1 hour as the duration

#### Scenario: Row 9 - explicitly scheduled

- **GIVEN** the same request time and meeting data for both requests
- **WHEN** a client requests `/api/v1/meetings?scheduled=true`
- **THEN** the system uses the request time as the start and 1 hour as the duration, just as for `/api/v1/meetings`

### Requirement: Default duration when only start is given

When `start` and its required `timezone` are the only supported parameters other than an optional `scheduled=true`, the system SHALL apply a duration of 1 hour beginning at the effective start, subject to the existing lookback.

#### Scenario: Row 2 - start only

- **WHEN** a client requests `/api/v1/meetings?start=X&timezone=UTC`
- **THEN** the system uses X's effective weekly start and 1 hour as the duration

#### Scenario: Row 10 - start and explicitly scheduled

- **WHEN** a client requests `/api/v1/meetings?start=X&timezone=UTC&scheduled=true`
- **THEN** the system uses X's effective weekly start and 1 hour as the duration

#### Scenario: Start-only window and result maximum

- **GIVEN** the request time is December 10, 2026 at 08:00 UTC
- **AND** 1,000 meetings match within the one-hour window beginning at 09:00 UTC
- **AND** another meeting occurs at 11:00 UTC
- **WHEN** a client requests `/api/v1/meetings?start=2026-12-10T09:00:00&timezone=UTC`
- **THEN** the response contains the 1,000 meetings within the window and excludes the 11:00 meeting
- **AND** the `Results-Truncated` response header is `false`

#### Scenario: Start-only window exceeds the result maximum

- **GIVEN** the request time is December 10, 2026 at 08:00 UTC
- **AND** more than 1,000 meetings match within the one-hour window beginning at 09:00 UTC
- **WHEN** a client requests `/api/v1/meetings?start=2026-12-10T09:00:00&timezone=UTC`
- **THEN** the response contains 1,000 meetings from the window
- **AND** the `Results-Truncated` response header is `true`

### Requirement: Default start when hours is given without start

When `hours` is present and `start` is absent, the system SHALL use the time the request is received as the start, whether or not supported filters are present.

#### Scenario: Row 3 - hours only

- **WHEN** a client requests `/api/v1/meetings?hours=24`
- **THEN** the system uses the request time as the start and 24 hours as the duration

#### Scenario: Row 8 - hours and filter

- **WHEN** a client requests `/api/v1/meetings?hours=24&formats=D`
- **THEN** the system uses the request time as the start and 24 hours as the duration
- **AND** every returned meeting has format D

### Requirement: Explicit start and hours are honored

When both `start` and `hours` are present, the system SHALL use the effective weekly start and the supplied number of elapsed hours for the time window, subject to the existing lookback, whether or not supported filters are present.

#### Scenario: Row 4 - start and hours

- **WHEN** a client requests `/api/v1/meetings?start=X&timezone=UTC&hours=24`
- **THEN** the system uses X's effective weekly start and 24 elapsed hours as the duration

#### Scenario: Row 7 - start, hours and filter

- **WHEN** a client requests `/api/v1/meetings?start=X&timezone=UTC&hours=24&formats=D`
- **THEN** the system uses X's effective weekly start and 24 elapsed hours as the duration
- **AND** every returned meeting has format D

#### Scenario: Window spanning three UTC days

- **GIVEN** the request time is Wednesday, December 9, 2026 at 12:00 UTC
- **AND** UTC meetings occur on Wednesday at 23:55, Thursday at 12:00, Friday at 00:00 and Friday at 00:01
- **AND** the server maximum permits all matching meetings
- **WHEN** a client requests `/api/v1/meetings?start=2026-12-10T00:00:00&timezone=UTC&hours=24`
- **THEN** the Wednesday 23:55 meeting is included by the lookback
- **AND** the Thursday 12:00 and Friday 00:00 meetings are included
- **AND** the Friday 00:01 meeting is excluded

### Requirement: No implicit duration when filters are present

When a request carries a supported filter and no `hours`, the system SHALL NOT apply a default duration.

#### Scenario: Row 5 - filter only

- **WHEN** a client requests `/api/v1/meetings?formats=D`
- **THEN** the system does not apply a default 1-hour duration
- **AND** every returned meeting has format D

#### Scenario: Row 6 - start and filter

- **WHEN** a client requests `/api/v1/meetings?start=X&timezone=UTC&formats=D`
- **THEN** the system does not apply a default 1-hour duration
- **AND** every returned meeting has format D

### Requirement: Server-enforced meeting result maximum

The system SHALL enforce a server-controlled maximum of 1,000 meeting results for scheduled and unscheduled queries, with or without a time window. The client SHALL NOT choose the maximum through a `limit` query parameter. Every successful meetings response SHALL include a `Results-Truncated` header with value `true` if more than 1,000 meetings matched and `false` otherwise. The header SHALL be exposed to browser clients.

#### Scenario: Broad scheduled query

- **WHEN** a scheduled meetings query matches more than 1,000 meetings
- **THEN** the response contains 1,000 meetings
- **AND** the `Results-Truncated` response header is `true`

#### Scenario: Broad unscheduled query

- **WHEN** an unscheduled meetings query matches more than 1,000 meetings
- **THEN** the response contains 1,000 meetings
- **AND** the `Results-Truncated` response header is `true`

#### Scenario: Exactly at the maximum

- **WHEN** a meetings query matches exactly 1,000 meetings
- **THEN** the response contains 1,000 meetings
- **AND** the `Results-Truncated` response header is `false`

#### Scenario: Fewer than the maximum

- **WHEN** a meetings query matches fewer than 1,000 meetings
- **THEN** the `Results-Truncated` response header is `false`

### Requirement: Ignored query parameters

The system SHALL ignore the removed `limit` parameter and unknown query parameters, including when determining the time-window defaults.

#### Scenario: Removed limit parameter

- **GIVEN** a fixed request time and two matching meetings
- **WHEN** a client requests `/api/v1/meetings?limit=1`
- **THEN** the system applies the same default window and server maximum as a request without query parameters
- **AND** both matching meetings are returned

#### Scenario: Unknown parameter

- **WHEN** a client requests `/api/v1/meetings?foo=1`
- **THEN** the system applies the same default window as a request without query parameters

### Requirement: Empty supported filters

The system SHALL reject an empty supported filter with a 400 response containing a problem document.

#### Scenario: Empty format filter

- **WHEN** a client requests `/api/v1/meetings?formats=`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying the invalid parameter

### Requirement: Temporal parameter validation

When supplied, `start` SHALL be a valid local ISO 8601 date-time without an offset and SHALL be accompanied by a valid named IANA `timezone`. A supplied `timezone` SHALL be valid. `hours` SHALL be an integer between 1 and 24 inclusive and SHALL measure elapsed hours. Missing required timezones and malformed, fractional or out-of-range temporal parameters SHALL receive a 400 response containing a problem document identifying the invalid parameter. A timezone is not required when `start` is omitted.

#### Scenario: Missing timezone

- **WHEN** a client requests `/api/v1/meetings?start=2026-12-10T09:00:00`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `timezone`

#### Scenario: Invalid timezone

- **WHEN** a client requests `/api/v1/meetings?start=2026-12-10T09:00:00&timezone=Invalid/Zone`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `timezone`

#### Scenario: Fractional hours within the range

- **WHEN** a client requests `/api/v1/meetings?hours=1.5`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `hours`

#### Scenario: Range boundaries

- **WHEN** a client requests meetings with `hours=1` or `hours=24`
- **THEN** the request succeeds and the system uses the supplied duration

#### Scenario: Hours below the minimum

- **WHEN** a client requests `/api/v1/meetings?hours=0.75`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `hours`

#### Scenario: Hours above the maximum

- **WHEN** a client requests `/api/v1/meetings?hours=25`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `hours`

#### Scenario: Malformed hours

- **WHEN** a client requests `/api/v1/meetings?hours=abc`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `hours`

#### Scenario: Malformed start

- **WHEN** a client requests `/api/v1/meetings?start=garbage&timezone=UTC`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `start`

### Requirement: Effective weekly window

For a scheduled request with a supplied `start` and a duration, the system SHALL interpret the local start and timezone as a weekly slot (local weekday and wall-clock time) and resolve it as follows. While the window begins a week or more after now and the occurrence one local calendar week earlier has not ended, it SHALL move back one week. While the window has ended, it SHALL advance one local calendar week. Otherwise it SHALL be kept as requested, even when the slot's previous occurrence is still in progress. The effective window SHALL never be one that has ended, including when a repeated local start time resolves to its earlier occurrence. A week after now SHALL mean the same local wall-clock time seven calendar days later in the named timezone, not 168 elapsed hours. If the effective window is in progress, it SHALL keep its end and begin at now, so that no meeting that started before the lookback is returned. Each weekly start SHALL be resolved in the named timezone using the offset in effect on that effective date and the clock-change rules below. A scheduled meeting SHALL match the effective window when its next occurrence, or the occurrence one local week after it in the meeting's timezone, is at or after the effective start minus the lookback, rounded down to the minute, and at or before the effective end. The matched occurrence SHALL be returned as `timeUTC`. The system SHALL NOT match windows against a weekday-and-time pattern. A request with a supported filter and no `hours` has no implicit duration.

#### Scenario: Expired window rolls forward

- **GIVEN** it is Monday, January 12, 2026 at 12:00 UTC
- **WHEN** a client requests `/api/v1/meetings?start=2026-01-05T09:00:00&timezone=UTC&hours=2`
- **THEN** the effective window begins Monday, January 19 at 09:00 UTC and lasts 2 elapsed hours

#### Scenario: Window in progress

- **GIVEN** it is Monday, January 12, 2026 at 10:00 UTC
- **WHEN** a client requests `/api/v1/meetings?start=2026-01-05T09:00:00&timezone=UTC&hours=2`
- **THEN** the effective window begins Monday, January 12 at 10:00 UTC and ends at 11:00 UTC

#### Scenario: In-progress window excludes meetings that already started

- **GIVEN** it is Sunday, March 7, 2027 at 12:00 UTC
- **AND** meetings recur every Sunday at 06:00 and at 07:30 in `America/New_York`
- **WHEN** a client requests `/api/v1/meetings?start=2027-03-07T05:45:00&timezone=America/New_York&hours=2`
- **THEN** the effective window begins at 12:00 UTC and ends at 12:45 UTC
- **AND** the 07:30 meeting (12:30 UTC) is returned
- **AND** the 06:00 meeting, which started at 11:00 UTC, is not returned

#### Scenario: Already-started meeting in the week before a fall-back

- **GIVEN** it is Sunday, October 31, 2027 at 10:30 UTC
- **AND** meetings recur every Sunday at 06:00 and at 07:00 in `America/New_York`
- **WHEN** a client requests `/api/v1/meetings?start=2027-10-31T05:45:00&timezone=America/New_York&hours=2`
- **THEN** the effective window begins at 10:30 UTC and ends at 11:45 UTC
- **AND** the 07:00 meeting is returned with `timeUTC` equal to October 31, 2027 at 11:00 UTC
- **AND** the 06:00 meeting, which started at 10:00 UTC and whose next occurrence is November 7 at 11:00 UTC, is not returned

#### Scenario: Lookback boundary with nonzero seconds

- **GIVEN** it is Monday, January 12, 2026 at 12:00:45 UTC
- **AND** meetings recur every Monday at 11:50 and at 11:51 UTC
- **WHEN** a client requests `/api/v1/meetings?hours=1`
- **THEN** the lower bound is 11:51:00 UTC
- **AND** the 11:51 meeting is returned with `timeUTC` equal to January 12, 2026 at 11:51 UTC
- **AND** the 11:50 meeting is not returned

#### Scenario: Window near the end of the week matches the following occurrence

- **GIVEN** it is Monday, January 12, 2026 at 10:00 UTC
- **AND** a meeting recurs every Monday at 12:00 UTC
- **WHEN** a client requests `/api/v1/meetings?start=2026-01-18T23:00:00&timezone=UTC&hours=24`
- **THEN** the effective window begins Sunday, January 18 at 23:00 UTC and ends Monday, January 19 at 23:00 UTC
- **AND** the meeting is returned with `timeUTC` equal to January 19, 2026 at 12:00 UTC, its following occurrence

#### Scenario: Just-ended slot rolls into a fall-back week

- **GIVEN** it is Saturday, October 24, 2026 at 09:05 UTC (10:05 in London, the day before the UK falls back)
- **AND** a meeting recurs every Saturday at 09:30 in `Europe/London`
- **WHEN** a client requests `/api/v1/meetings?start=2026-10-24T09:00:00&timezone=Europe/London&hours=1`
- **THEN** the effective window begins Saturday, October 31 at 09:00 UTC and ends at 10:00 UTC
- **AND** the meeting is returned with `timeUTC` equal to October 31, 2026 at 09:30 UTC, more than 168 hours after now

#### Scenario: Far-future start across a clock change

- **GIVEN** it is Monday, March 1, 2027 at 12:00 UTC
- **AND** a meeting recurs every Sunday at 06:30 in `America/New_York`
- **WHEN** a client requests `/api/v1/meetings?start=2027-03-21T06:00:00&timezone=America/New_York&hours=1`
- **THEN** the effective window begins Sunday, March 7 at 11:00 UTC and ends at 12:00 UTC, using the offset in effect on March 7
- **AND** the meeting is returned with `timeUTC` equal to March 7, 2027 at 11:30 UTC

#### Scenario: Request the day before a clock change

- **GIVEN** it is Saturday, March 13, 2027 at 12:00 UTC
- **AND** a meeting recurs every Sunday at 06:30 in `America/New_York`
- **WHEN** a client requests `/api/v1/meetings?start=2027-03-21T06:00:00&timezone=America/New_York&hours=1`
- **THEN** the effective window begins Sunday, March 14 at 10:00 UTC and ends at 11:00 UTC, using the offset in effect after the clock change
- **AND** the meeting is returned with `timeUTC` equal to March 14, 2027 at 10:30 UTC

### Requirement: Local clock changes

When a weekly local start falls in a skipped local time, the system SHALL use the first valid local time after the gap. When it falls in a repeated local time, it SHALL use the earlier occurrence. The duration SHALL be measured in elapsed hours from the resolved start. For MVP, a meeting's following occurrence is one local week after its next occurrence, so when the next occurrence falls in a skipped local time, the following occurrence keeps the adjusted local time.

#### Scenario: Skipped local time

- **GIVEN** a weekly start of Sunday at 02:30 in `America/New_York`
- **WHEN** the effective start falls on March 14, 2027, when clocks advance
- **THEN** the effective start is 03:00 local time

#### Scenario: Repeated local time and elapsed duration

- **GIVEN** a weekly start of Sunday at 01:30 in `America/New_York` and `hours=2`
- **WHEN** the effective start falls on November 7, 2027, when clocks move back
- **THEN** the effective start is the earlier 01:30, at 05:30 UTC
- **AND** the window ends at 07:30 UTC, two elapsed hours later

### Requirement: Unscheduled temporal parameters

For `scheduled=false`, the system SHALL ignore `start` and `hours` for filtering. A supplied `start` still requires a valid `timezone`.

#### Scenario: Unscheduled query with temporal parameters

- **WHEN** a client requests `/api/v1/meetings?scheduled=false&start=X&timezone=UTC&hours=24`
- **THEN** the system does not apply those temporal parameters

#### Scenario: Unscheduled query missing a required timezone

- **WHEN** a client requests `/api/v1/meetings?scheduled=false&start=2026-12-10T09:00:00`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `timezone`

### Requirement: Scheduled meeting order

For a request without a time window, the system SHALL retain the existing scheduled view ordering by next occurrence relative to now, with meetings tied on that time ordered most recently updated first. For a windowed request, the system SHALL order meetings by the matched occurrence; the order of meetings tied on that time is not yet specified. The system SHALL apply the server maximum after ordering. Meetings tied on all ordering keys retain database order, and the subset kept at the server maximum among meetings tied on all ordering keys is not guaranteed to be the same across requests. Unscheduled meetings SHALL retain database order.

#### Scenario: Ordering remains relative to now

- **GIVEN** it is Monday at 09:00 UTC
- **AND** the only matching meetings occur weekly on Monday at 10:00 and 14:00 UTC
- **AND** the server maximum permits both meetings
- **WHEN** a client requests meetings with `start` set to Monday at 13:00 UTC
  and a matching filter, without `hours`
- **THEN** the 10:00 meeting appears before the 14:00 meeting

#### Scenario: Meetings tied on occurrence time

- **GIVEN** two matching meetings occur at the same time
- **AND** one was updated more recently than the other
- **WHEN** a client requests meetings that include both, with a filter and without `hours`
- **THEN** the more recently updated meeting appears first
- **AND** it is retained ahead of the other when the server maximum truncates the results

### Requirement: Scheduled meeting occurrence timestamp

For each scheduled meeting returned by `GET /api/v1/meetings`, `timeUTC` SHALL be calculated relative to now using the meeting's local schedule and timezone: for a windowed request it is the matched occurrence, and for a request without a time window it is the next occurrence. A future-dated `start` selects a weekly slot, resolved to the week nearest now, and does not select a specific future occurrence for `timeUTC`.

#### Scenario: Future-dated weekly window

- **GIVEN** the request time is Monday, December 7, 2026 at 09:00 UTC
- **AND** a meeting recurs every Monday at 14:00 UTC
- **WHEN** a client requests `/api/v1/meetings?start=2026-12-21T13:00:00&timezone=UTC&hours=1`
- **THEN** the meeting is returned with `timeUTC` equal to December 7, 2026 at 14:00 UTC

#### Scenario: Past start from a saved link

- **GIVEN** the request time is Thursday, December 10, 2026 at 08:00 UTC
- **AND** a meeting recurs every Monday at 12:30 UTC
- **WHEN** a client requests `/api/v1/meetings?start=2026-11-30T12:00:00&timezone=UTC&hours=2`
- **THEN** the meeting is returned with `timeUTC` equal to December 14, 2026 at 12:30 UTC
- **AND** no returned meeting has a `timeUTC` in the past
