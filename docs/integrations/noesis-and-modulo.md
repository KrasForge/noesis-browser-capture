---
type: integration
title: "Noesis and Modulo"
description: "The MCP calls to Noesis, what a research action stores, and how a pointer to the capture is added to Modulo without overwriting anything."
tags: ["noesis", "mcp", "modulo", "integration"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:07:25.553Z
sources:
  - id: openwiki-source-6930b04ba0da4b803d6ea44a
    resource: repo://capture.js
  - id: openwiki-source-5569177133859c89b94e512e
    resource: repo://core.js
  - id: openwiki-source-465c9a6c48482b8aca3dffac
    resource: repo://modulo.js
generated: { by: "claude-code", at: "2026-12-24T00:07:25.553Z" }
---

# Noesis and Modulo

## Noesis

`MCP` in `core.js` is a small client for MCP over streamable HTTP. It accepts a JSON answer or an event stream and stops
reading as soon as its own answer has arrived. A capture makes these tool calls:

1. `start_intake_mode` opens an `Exploration` session. Its `inputs.capture` holds the action, the question, the
   context, the number of sources and the time.
2. `capture_exploration_page`, once per source, with `fetch_readable: false`: Noesis stores what was sent and does not
   load the page itself.

A failure of HTTP, of the protocol, of the tool, or an answer with `ok: false` is an error, never a success.

**Save source** is complete after that. All other actions (research, verify, original, related, counterarguments,
explain, deep, monitor) only store a request, marked `research_request_only`. Nothing is researched or monitored until
something in Noesis picks the request up.

## Modulo

With routing on, the extension adds one resource to the workspace's PARA data. It names the session, revision, action,
question and target, and contains no text of the source.

- The target must exist and may not be archived.
- The resource ID is `noesis-capture-KEY`. If it is already there with the same session, the retry does nothing; with
  another session, it fails.
- The write carries the version that was read, so Modulo can refuse it after an edit in between. The rest of the data
  is sent back unchanged.

Projects, notes and tasks are also passed to Noesis as `workspace_links`. Areas are not, since that contract has no area
link; they are only in `inputs.capture.context`.
