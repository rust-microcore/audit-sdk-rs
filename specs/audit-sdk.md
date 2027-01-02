> Russian version: [audit-sdk.ru.md](audit-sdk.ru.md)

# audit-sdk — spec (draft)

> Status: draft
> Draft. Implementation begins once the spec is approved. Length — one page.
> Statuses: draft → approved (set by the maintainer once the spec is approved) → tests-ready
> (after the tests are committed). The hooks read this line — see specs/project.md.

## Purpose
Let a Rust service write audit records: who did what, with which result, and from where.

## What it does
The original has one part, the folder `client`. A record is sent to the audit service as a bus
message; there are two ways to write it:
- **write** — returns an error to the caller if the record could not be sent;
- **log** — returns nothing; a failure goes to the log.

| Field of the record | Where it comes from |
|---|---|
| operation | given by the caller, otherwise the current operation from `controller-sdk` |
| actor | given by the caller, otherwise the account or service from `auth-sdk` |
| metadata, result, status | given by the caller |
| client (address, place, browser, system) | the client info of the gRPC request, if there is any |
| trace and span id | the current trace, if there is any |
| id, creation time | set by the SDK |

The message goes to the `Audit` channel with the descriptor `Logs` / `Log` / `Create`, the
body is `CreateLogRequest`, and the service token is sent in the `authorization` header.

## What it takes from the runtime
- a request context that carries typed data from one layer to the next;
- the client info of a gRPC request and the ids of the current trace;
- the bus: a shared manager, publishing a message with headers and a protobuf body;
- logging and errors.

Besides the runtime: `controller-sdk` (the current operation), `auth-sdk` (the actor) and
`audit-contract` `v1.2.0` (`.proto`).

## Public interface (sketch)
Not fixed in this draft: it depends on the runtime's interface spec. Signatures are added
here once that spec is approved, before this one is approved.

## What it does not do
- It does not store or search records — that is the audit service, it stays in Go.
- It does not write records by itself: the service decides what to record.

## Hidden / exposed
Exposed: the client and the data of a record, as in the original. Hidden: the channel, the
descriptor and how the record is put together.

## Open questions
1. **Crate split.** The plan is the crate `client` plus an umbrella crate, as in the other
   SDKs. With a single part, one crate without an umbrella is also possible.

## Scenarios (Gherkin)
```gherkin
Feature: writing an audit record

  Scenario: a record from a request handler
    Given a traced gRPC request with a known operation and a checked token
    When the service writes a record with the status success
    Then a message is published to the Audit channel
    And it holds the operation, the actor, the client info and the trace ids

  Scenario: the operation and the actor are given explicitly
    Given the caller passes its own operation and actor
    When the service writes a record
    Then the record holds the given values, not those from the context

  Scenario: the operation is unknown
    Given there is no operation in the context and none is given
    When the service writes a record
    Then an error is returned and nothing is published

  Scenario: sending fails in log mode
    Given the bus is unavailable
    When the service logs a record
    Then the caller gets no error
    And the failure is written to the log
```

> Expected values in the tests are taken from the behavior of the original (Microcore, Go).
