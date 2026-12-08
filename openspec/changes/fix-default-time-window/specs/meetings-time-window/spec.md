# Spec Delta

## Purpose

Defines how `GET /api/v1/meetings` chooses a query's time window and bounds the number of meeting results.

The temporal parameters are `start` and `hours`. Other supported filters include `formats`, `features`, `communities`, `languages`, `type` and `nameQuery`. The time-window requirements below apply to scheduled meetings. The existing nine-minute lookback adjustment and its minute-based boundaries are retained for explicit and default starts.

## ADDED Requirements

### Requirement: Default window for a query without parameters

When a request carries no supported query parameters other than an optional `scheduled=true`, the system SHALL use a 1-hour window starting at the time the request is received, subject to the existing lookback.

#### Scenario: Row 1 - empty query

- **WHEN** a client requests `/api/v1/meetings` with no query parameters
- **THEN** the system uses the request time as the start and 1 hour as the duration

#### Scenario: Row 9 - explicitly scheduled

- **GIVEN** the same request time and meeting data for both requests
- **WHEN** a client requests `/api/v1/meetings?scheduled=true`
- **THEN** the system uses the request time as the start and 1 hour as the duration, just as for `/api/v1/meetings`

### Requirement: Default duration when only start is given

When `start` is the only supported parameter other than an optional `scheduled=true`, the system SHALL apply a duration of 1 hour beginning at `start`, subject to the existing lookback.

#### Scenario: Row 2 - start only

- **WHEN** a client requests `/api/v1/meetings?start=X`
- **THEN** the system uses X as the start and 1 hour as the duration

#### Scenario: Row 10 - start and explicitly scheduled

- **WHEN** a client requests `/api/v1/meetings?start=X&scheduled=true`
- **THEN** the system uses X as the start and 1 hour as the duration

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

When both `start` and `hours` are present, the system SHALL use those values for the time window, subject to the existing lookback, whether or not supported filters are present.

#### Scenario: Row 4 - start and hours

- **WHEN** a client requests `/api/v1/meetings?start=X&hours=24`
- **THEN** the system uses X as the start and 24 hours as the duration

#### Scenario: Row 7 - start, hours and filter

- **WHEN** a client requests `/api/v1/meetings?start=X&hours=24&formats=D`
- **THEN** the system uses X as the start and 24 hours as the duration
- **AND** every returned meeting has format D

#### Scenario: Window spanning three UTC days

- **GIVEN** UTC meetings occur on Wednesday at 23:55, Thursday at 12:00, Friday at 00:00 and Friday at 00:01
- **AND** the server maximum permits all matching meetings
- **WHEN** a client requests `/api/v1/meetings?start=2026-12-10T00:00:00Z&hours=24`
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

- **WHEN** a client requests `/api/v1/meetings?start=X&formats=D`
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

When supplied, `start` SHALL be a valid ISO 8601 date-time. `hours` SHALL be an integer between 1 and 168 inclusive. Malformed, fractional or out-of-range temporal parameters SHALL receive a 400 response containing a problem document identifying the invalid parameter.

#### Scenario: Fractional hours within the range

- **WHEN** a client requests `/api/v1/meetings?hours=1.5`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `hours`

#### Scenario: Range boundaries

- **WHEN** a client requests meetings with `hours=1` or `hours=168`
- **THEN** the request succeeds and the system uses the supplied duration

#### Scenario: Hours below the minimum

- **WHEN** a client requests `/api/v1/meetings?hours=0.75`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `hours`

#### Scenario: Hours above the maximum

- **WHEN** a client requests `/api/v1/meetings?hours=169`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `hours`

#### Scenario: Malformed hours

- **WHEN** a client requests `/api/v1/meetings?hours=abc`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `hours`

#### Scenario: Malformed start

- **WHEN** a client requests `/api/v1/meetings?start=garbage`
- **THEN** the response status is 400
- **AND** the response contains a problem document identifying `start`

### Requirement: Unscheduled temporal parameters

For `scheduled=false`, the system SHALL retain the existing behavior of ignoring `start` and `hours`.

#### Scenario: Unscheduled query with temporal parameters

- **WHEN** a client requests `/api/v1/meetings?scheduled=false&start=X&hours=24`
- **THEN** the system does not apply those temporal parameters

### Requirement: Scheduled meeting order

The system SHALL order scheduled meetings by their occurrence relative
to the supplied `start`, or relative to the request time when `start` is absent.
For meetings included by the lookback, it SHALL use the just-started occurrence.
It SHALL apply the server maximum after ordering. For meetings tied on occurrence
time, the system SHALL retain database order without adding a tie-breaker.
Unscheduled meetings SHALL retain database order.

#### Scenario: Ordering from an explicit start

- **GIVEN** it is Monday at 09:00 UTC
- **AND** the only matching meetings occur weekly on Monday at 10:00 and 14:00 UTC
- **AND** the server maximum permits both meetings
- **WHEN** a client requests meetings with `start` set to Monday at 13:00 UTC
  and a matching filter, without `hours`
- **THEN** the 14:00 meeting appears before the 10:00 meeting

### Requirement: Scheduled meeting occurrence timestamp

For each scheduled meeting returned by `GET /api/v1/meetings`, the system SHALL set `timeUTC` to the occurrence relative to the supplied `start`, or the request time when `start` is absent, using the meeting's local schedule and timezone. For a meeting included by the lookback, it SHALL use the just-started occurrence rather than the next weekly occurrence.

#### Scenario: Occurrence in a future window

- **GIVEN** the request time is Monday, December 7, 2026 at 09:00 UTC
- **AND** a meeting recurs every Monday at 14:00 UTC
- **WHEN** a client requests `/api/v1/meetings?start=2026-12-21T13:00:00Z&hours=1`
- **THEN** the meeting is returned with `timeUTC` equal to December 21, 2026 at 14:00 UTC

#### Scenario: Explicit start in the following week

- **GIVEN** the request time is Monday, December 7, 2026 at 13:30 UTC
- **AND** a meeting recurs every Monday at 14:00 UTC
- **WHEN** a client requests `/api/v1/meetings?start=2026-12-14T13:00:00Z&hours=1`
- **THEN** the meeting is returned with `timeUTC` equal to December 14, 2026 at 14:00 UTC, not the occurrence on December 7

#### Scenario: Just-started meeting within the lookback

- **GIVEN** two meetings recur every Monday at 12:55 and 13:15 UTC
- **WHEN** a client requests `/api/v1/meetings?start=2026-12-21T13:00:00Z&hours=1`
- **THEN** the 12:55 meeting is returned with `timeUTC` equal to December 21, 2026 at 12:55 UTC
- **AND** it appears before the 13:15 meeting
