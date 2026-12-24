---
type: operations
title: "Local service"
description: "How to run a loopback-only Noesis knowledge engine for the extension with systemd, and how the package is built."
tags: ["systemd", "deployment", "build"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:07:25.553Z
sources:
  - id: openwiki-source-f8ca585591bcd15f737d002f
    resource: repo://deploy/noesis-capture.service.example
  - id: openwiki-source-1d4cce176bb10a47797c7933
    resource: repo://web-ext-config.mjs
generated: { by: "claude-code", at: "2026-12-24T00:07:25.553Z" }
---

# Local service

The extension needs a Noesis knowledge engine that speaks MCP over HTTP. `deploy/noesis-capture.service.example` is a
systemd user unit for one on the same computer. It is not part of this repository: the unit starts
`tools/knowledge_engine_mcp/server.py` from a separate checkout of Noesis.

| Setting | Value in the example |
| --- | --- |
| address | `127.0.0.1:8129`, not reachable from other computers |
| database | `~/.local/share/noesis-capture/intake.duckdb` |
| callers and tokens | `~/.config/noesis-capture/callers.json`; keep it readable by the owner only |
| Python | a virtual environment under `~/.local/share/noesis-capture/venv`, from `deploy/requirements.lock` |

The unit mounts the file system read-only, except for the database directory. Give the extension's token only the
intake scopes and its own namespace; the integration test shows such a caller entry.

Stop the service before copying the database for a backup. From another device, use an SSH tunnel and do not open the
port.

## Package

`npm run build` writes an unsigned ZIP to `dist/`. `web-ext-config.mjs` leaves out tests, `deploy/`, this wiki, Markdown files at
the top level, and files that could hold credentials or data, such as `connection.json`, `callers.json`, `*.duckdb`
and `.env*`.
