# Proposal

Tracks GitHub issues [#45](https://github.com/code4recovery/central-query/issues/45) and [#62](https://github.com/code4recovery/central-query/issues/62) (milestone: Online Intergroup Release).

## Why

The meetings endpoint's time-window defaults need a clear, tested contract. The team has also decided to remove the public `limit` parameter while retaining a server-enforced maximum to protect against overly broad results.

## What Changes

- Specify when `start` and `hours` receive defaults, including filter-only requests.
- **BREAKING:** Return scheduled meeting-list `timeUTC` values relative to the supplied `start`, or the request time when `start` is omitted.
- **BREAKING:** Remove `limit` as a public query parameter.
- Enforce a server-controlled maximum of 1,000 meetings and report truncation using the `Results-Truncated: true|false` response header.
- Ignore requests' `limit` parameters without allowing them to affect defaults, and document this compatibility behavior.
- Test the agreed behavior and update the README.

## Capabilities

### New Capabilities

- `meetings-time-window`: time-window defaults and their interaction with the server-enforced result maximum.

### Modified Capabilities

None; there are no existing main specs.

## Impact

- **Code, tests and docs:** The meetings controller, options and query pipeline; associated tests and documentation.
- **API consumers:** No current clients send `limit`. Changes to time-window defaults, `timeUTC` values and server-enforced caps may still affect consumers.
- **Related issues:** #45 and #62; validation and ordering decisions may also interact with #42, #48 and #2.
