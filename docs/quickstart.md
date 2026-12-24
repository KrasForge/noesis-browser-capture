---
type: guide
title: "Capture to Noesis: quickstart"
description: "What the Firefox extension does, how to load, connect, test and build it, and which page answers which question."
tags: ["quickstart", "firefox", "setup"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:07:25.553Z
sources:
  - id: openwiki-source-b25e71362ad2d0521bb4e04c
    resource: repo://manifest.json
  - id: openwiki-source-0f91d6c7ca99e6aed75ca7fc
    resource: repo://options.js
generated: { by: "claude-code", at: "2026-12-24T00:07:25.553Z" }
---

# Capture to Noesis: quickstart

This Firefox extension (142 or newer) sends a page, a text selection, a PDF link or a group of tabs to a Noesis
knowledge engine, after the user has reviewed exactly what is sent. It can also leave a pointer to the capture in a
Modulo project, area, note or task. It stores sources and research *requests*. It does not do research.

## Load and connect

1. In `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on** and select `manifest.json`. It stays
   until Firefox restarts. A permanent installation needs signing by Mozilla.
2. Open **Connection settings** and enter the MCP endpoint, the namespace and a token, or load a connection file with
   `url`, `namespace` and `token`. Saving asks for access to that one host.
3. For Modulo, enter its origin and a token as well. Both or neither.

## Develop

Node.js 22 or newer. The extension itself has no npm dependencies; `web-ext` is the only development dependency.

```sh
npm ci
npm test          # unit tests; the two integration tests are skipped unless they are switched on
npm run lint
npm run build     # unsigned package in dist/
```

## Where to go

| Question | Page |
| --- | --- |
| Which file does what, and what happens on **Save**? | [Capture flow](architecture/capture-flow.md) |
| Why is nothing captured twice, and when is a retry refused? | [Queue and retries](concepts/queue-and-retries.md) |
| What is never collected? | [Privacy and limits](concepts/privacy.md) |
| What do Noesis and Modulo receive? | [Noesis and Modulo](integrations/noesis-and-modulo.md) |
| How do I run the server beside the browser? | [Local service](operations/local-service.md) |
| What do the tests cover? | [Tests](testing/tests.md) |

The meaning of each action for a later research run is specified in [ACTIONS.md](../ACTIONS.md).
