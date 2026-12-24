---
type: testing
title: "Tests"
description: "What the unit tests cover and how to switch on the three integration tests against Noesis, Firefox and Modulo."
tags: ["tests", "node-test", "integration"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:07:25.553Z
sources:
  - id: openwiki-source-c41a2b3381072be56d655f9b
    resource: repo://tests/e2e.test.js
  - id: openwiki-source-084926271ec7c54a38fbd318
    resource: repo://tests/live-server.py
  - id: openwiki-source-51cf2239a5f31cf98b2c55c5
    resource: repo://tests/oracle-routing.test.js
generated: { by: "claude-code", at: "2026-12-24T00:07:25.553Z" }
---

# Tests

`npm test` runs the files in `tests/*.test.js` with Node's own test runner. The modules take storage and `fetch` as
arguments, so the unit tests need no browser and no network.

| File | What it checks |
| --- | --- |
| `core.test.js` | endpoint rules, fixed keys on retry, the MCP handshake with an event stream, all kinds of failure |
| `capture.test.js` | URL cleaning, units and limits, outage and replay, expiry, caller changes, partial batches |
| `modulo.test.js` | reading targets, adding a pointer without touching other data, refusing another server |

Three tests need more and run only on request:

| Test | Needs |
| --- | --- |
| `e2e.test.js` | `NOESIS_TEST_PYTHON` and `NOESIS_SOURCE_DIR`: starts a real knowledge engine with a temporary database |
| `browser-smoke.py` | Selenium, `FIREFOX_BINARY` and `NOESIS_SOURCE_DIR`: a new Firefox profile |
| `oracle-routing.test.js` | `MODULO_ORACLE_TEST=1` and the SSH alias `oracle`: **writes to the live Modulo**, then removes its one resource |

Without its variable, `npm test` reports the first and the last as skipped. A green run says nothing about them.
