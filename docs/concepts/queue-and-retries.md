---
type: concept
title: "Queue and retries"
description: "How pending captures are kept, limited and expired, why a retry never stores a source twice, and when a retry is refused."
tags: ["queue", "idempotency", "retention", "storage"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:07:25.553Z
sources:
  - id: openwiki-source-f22365b596e25ba4bf7c6003
    resource: repo://background.js
  - id: openwiki-source-6930b04ba0da4b803d6ea44a
    resource: repo://capture.js
  - id: openwiki-source-5569177133859c89b94e512e
    resource: repo://core.js
  - id: openwiki-source-3504fe894d627eb70711c74e
    resource: repo://queue.js
generated: { by: "claude-code", at: "2026-12-24T00:07:25.553Z" }
---

# Queue and retries

A pending capture holds its content, a random key, the endpoint and namespace it was made for, and an expiry date. The
key makes retries safe:

- The Noesis session is started with the capture's key as `request_key`.
- Source number *i* of a batch is sent with the command key `KEY:i` and the expected revision *i + 1*.

If the answer to a request is lost, a retry sends the same keys and revisions, and Noesis answers with what it already
stored. A batch that stopped halfway continues the same way: the sources that arrived are replayed, the rest are added.

Only after Noesis, and Modulo if chosen, have answered are the receipt stored and the pending content removed, in one
write. If Modulo fails, the capture stays in the queue; the retry replays Noesis first.

## When a retry is refused

| Reason | What to do |
| --- | --- |
| the endpoint or the namespace changed | restore them, or discard the capture |
| the Noesis or the Modulo token changed | restore it, or discard and capture again |
| the Modulo origin changed | restore it |
| seven days have passed | capture again |

Tokens are not stored with a capture. The queue keeps a SHA-256 hash of both and compares it.

## Limits

At most 20 pending captures, 4 MB together, and 20 receipts. Both expire after seven days. Expired entries are removed
at every operation, at browser start and once an hour while Firefox runs; a closed Firefox cannot remove anything.

Captures of version 0.1 are stored under another key, `pending`, and have their own retry (`send-legacy`), which keeps
their old request key.
