# Citations vs invention

**Date:** 2026-08-12  
**Status:** working claim

## Claim

Coding agents invent “best practices” because nothing in the default loop *forces a source*. If the user owns books, notes, or playbooks, the tool’s job is to make those the callable context — with citations — not to let the model paraphrase a memory of the internet.

## The failure mode

Ask an agent how to design an MCP server and you often get a fluent, generic answer. It sounds like expertise. It is usually a blend of blog posts, half-remembered docs, and pattern completion. That is fine for brainstorming. It is a bug if the user asked “what does *this* book say to do next.”

## Design pressure

A useful citation is:

1. **Retrievable** — a path, chapter, or page the user can open
2. **Scoped** — not “the book,” but the passage that justified the step
3. **Honest on miss** — if the corpus does not say it, the tool says so instead of filling the gap

Socratic / tutor loops make this sharper: the agent should ask from the source, not lecture from the model.

## Evidence so far

- This is the reason [book-guide-mcp](https://github.com/kazimrmerchant/book-guide-mcp) exists: owned books → skills the agent can run, with citations.
- Upstream work I care about is the same shape: make the tool tell the truth (schema types, log IDs, packaging) instead of silently substituting something nearby.

## What would falsify it

- Users who have the books and still prefer uncited answers because citations add friction without changing outcomes.
- A retrieval design where citations look precise but do not match what the model actually used.

## Open follow-ups

- What is the smallest citation unit that an editor UI will actually show?
- When the book and the model disagree, who wins by default — and how do you show the conflict instead of averaging it away?
