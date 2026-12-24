---
type: concept
title: "Privacy and limits"
description: "Which pages and data are excluded, what the user must confirm, and how URLs, credentials and requests are restricted."
tags: ["privacy", "security", "validation"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:07:25.553Z
sources:
  - id: openwiki-source-6930b04ba0da4b803d6ea44a
    resource: repo://capture.js
  - id: openwiki-source-5569177133859c89b94e512e
    resource: repo://core.js
  - id: openwiki-source-0f91d6c7ca99e6aed75ca7fc
    resource: repo://options.js
generated: { by: "claude-code", at: "2026-12-24T00:07:25.553Z" }
---

# Privacy and limits

The extension cannot know whether a page is private. The rule is therefore that the user confirms, for every capture,
that the content is public. `validateCapture` rejects a capture without that confirmation.

## Which URLs are accepted

`cleanURL` accepts only `https:` without a user name or password. It rejects `localhost`, names that end in
`.localhost`, `.local` or `.internal`, names without a dot, and every IP address. It removes the fragment, and the
query too unless the user chooses to keep it.

## What each unit sends

| Unit | Sent |
| --- | --- |
| page | URL, title, and the text if the user loaded it |
| selection | URL, title and the selected text, which may not be empty |
| pdf | the URL only, never the content of the viewer |
| tab | URL and title of each checked tab, no text |

Text is cut at 100,000 characters per source, and the popup says so. Question and note may have 10,000 characters
each, and one capture has at most 20 sources. **Verify claim** needs a selection.

## Requests and credentials

- Requests to Noesis and Modulo send no cookies, refuse redirects and time out after 30 and 15 seconds.
- An endpoint has to use HTTPS. HTTP is allowed for `localhost` and `127.0.0.1` only.
- Tokens are in the extension's local storage, which is not encrypted. They are never handed to a page.
- Tab access is an optional permission that is requested when the user first chooses tabs. **Forget connection**
  removes the settings and gives the granted permissions back.
