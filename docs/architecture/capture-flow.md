---
type: architecture
title: "Capture flow"
description: "The modules of the extension and the path of one capture from the popup through the background queue to Noesis and Modulo."
tags: ["architecture", "popup", "background", "event-page"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:07:25.553Z
sources:
  - id: openwiki-source-f22365b596e25ba4bf7c6003
    resource: repo://background.js
  - id: openwiki-source-cd0c3fefdf29225f7aad9e3a
    resource: repo://extraction.js
  - id: openwiki-source-dda1dc9054b73bb09bf02f85
    resource: repo://popup.js
  - id: openwiki-source-3504fe894d627eb70711c74e
    resource: repo://queue.js
generated: { by: "claude-code", at: "2026-12-24T00:07:25.553Z" }
---

# Capture flow

| File | Responsibility |
| --- | --- |
| `popup.js`, `popup.html` | the form: choose a unit and an action, review, confirm, show the receipt and the queue |
| `extraction.js` | two functions that run inside the page and return its article or its selection |
| `background.js` | the event page: takes messages and runs them one after the other |
| `queue.js` | the operations on the stored state |
| `capture.js` | what a valid capture is, limits, and the pending request |
| `core.js` | the MCP client and the calls to Noesis |
| `modulo.js` | reading targets from Modulo and adding the pointer |
| `options.js`, `options.html` | the connection |

## One capture

1. Opening the popup fills in the title and the cleaned URL of the active tab. It does not read the page. Text is read
   only when the user picks **Selection** or presses the article button; `scripting.executeScript` then runs one
   function of `extraction.js` in the tab.
2. **Save** sends an `enqueue` message. `queue.js` validates the capture, gives it a random key, and writes it to
   `storage.local` before anything goes over the network.
3. The popup then sends `send` with that key. The background page submits the capture to Noesis, adds the pointer in
   Modulo if that was asked for, and stores a receipt while removing the pending request.

Because the background page does the sending, a capture continues when the popup closes.

`background.js` only accepts messages from the extension's own pages, and it runs all operations in one chain, so two
messages never change the stored queue at the same time. Its listeners are registered before any import, since Firefox
wakes an event page only for listeners that exist right at the start.

## Functions that run in the page

`readSelection` and `readArticle` are turned into text and executed in the page. They may not use imports or variables
from outside. `readArticle` reads the first `article` or `main` element and leaves out scripts, form fields, editable
and hidden parts. Both refuse a page that has a password field.
