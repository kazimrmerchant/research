# Local-first MCP: the core loop should not need an API key

**Date:** 2026-08-12  
**Status:** working claim

## Claim

An MCP server that exists to make a coding agent *useful* should keep its **core loop** runnable with no cloud credentials. Keys belong on optional edges (embedders, hosted models, telemetry), not on “can I list tools and get an answer.”

## Why this matters

Most agent demos fail the stranger test: clone, run, then a missing `OPENAI_API_KEY` and a blank screen. That is not a product problem. It is an architecture tell — the interesting work was never local.

For tools that sit next to an editor (Cursor, Claude Desktop, VS Code, Zed), the host already has a model. The MCP server’s job is to give that model **grounded actions**: read a playbook, cite a page, run a tutor turn, return structured results. None of that requires a second billed API if the data is on disk.

## Evidence so far

- [book-guide-mcp](https://github.com/kazimrmerchant/book-guide-mcp) is built this way: playbooks and tutors run against local books; the README treats “no API keys for the core loop” as a feature, not a footnote.
- MCP hosts already authenticate to *their* model. Duplicating that in every server multiplies cost, failure modes, and “works on my machine.”
- Offline / air-gapped / privacy-sensitive users are not a niche if the tool is about *their* files.

## What would falsify it

- A core loop that is *inherently* a remote capability (the data or the compute cannot live on the laptop) and still belongs in the same server.
- Users who consistently prefer a hosted-only path even when a local path exists and is documented.

## Open follow-ups

- Where is the line between “optional cloud edge” and “the product is the cloud”?
- How do you test the stranger path on Windows without pretending everyone has `uv` and a GPU?
