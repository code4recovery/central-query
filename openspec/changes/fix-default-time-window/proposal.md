# Proposal

Tracks GitHub issues [#45](https://github.com/code4recovery/central-query/issues/45) and [#62](https://github.com/code4recovery/central-query/issues/62) (milestone: Online Intergroup Release).

## Why

The meetings endpoint's time-window defaults need a clear, tested contract. The team has also decided to remove the public `limit` parameter while retaining a server-enforced maximum to protect against overly broad results.

## What Changes

- Specify when `start` and `hours` receive defaults, including filter-only requests.
- **BREAKING:** Interpret a supplied `start` as a local date-time with a required named `timezone`; resolve it to the first weekly occurrence that has not ended (rolling expired windows forward and bringing far-future windows back to the week nearest now) and resolve clock changes consistently.
- Retain scheduled meeting-list `timeUTC` values and ordering relative to now for MVP; revisit request-relative occurrences and ordering after MVP.
- **BREAKING:** Reduce the maximum `hours` from 168 to 24; the API does not provide full weekly schedules.
- **BREAKING:** Remove `limit` as a public query parameter.
- Enforce a server-controlled maximum of 1,000 meetings and report truncation using the `Results-Truncated: true|false` response header.
- Treat `limit` like any other unknown query parameter: ignore it without allowing it to affect defaults, and document this behavior.
- Test the agreed behavior and update the README.

## Capabilities

### New Capabilities

- `meetings-time-window`: time-window defaults and their interaction with the server-enforced result maximum.

### Modified Capabilities

None; there are no existing main specs.

## Impact

- **Code, tests and docs:** The meetings controller, options and query pipeline; associated tests and documentation.
- **API consumers:** No client is deployed; coordinate the `start` and `timezone` contract and the server-enforced cap with OIAA-Direct development.
- **Related issues:** #45 and #62; validation and ordering decisions may also interact with #42, #48 and #2.
