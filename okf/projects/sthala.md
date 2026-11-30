---
type: project
title: Sthala
description: "Sthala, a reference implementation for governed runtime placement."
resource: https://github.com/kannanokannan/Sthala
sources:
  - id: repo-map
    resource: https://github.com/kannanokannan/context-stack/blob/main/REPO_MAP.md
    title: REPO_MAP.md
    author: "human:kannanokannan"
  - id: composition
    resource: https://github.com/kannanokannan/context-stack/blob/main/COMPOSITION.md
    title: COMPOSITION.md
    author: "human:kannanokannan"
  - id: decisions
    resource: https://github.com/kannanokannan/context-stack/blob/main/DECISIONS.md
    title: DECISIONS.md
    author: "human:kannanokannan"
generated: { by: "chanakya/claude-opus-5-5", at: "2026-11-29T00:00:00Z" }
status: stable
stale_after: "2027-05-28T00:00:00Z"
x-contextops-owner: "human:kannanokannan"
---

# Sthala

Sthala is a reference implementation: governed runtime placement. It applies ContextOps and ContextBoundary.

It owns:

- runtime placement
- reference architecture for governed runtime placement
- narrate/compute split
- pipeline specification
- build-time constraints

Sthala consumes ContextBoundary's egress contract. It is not a peer or replacement for ContextBoundary.

## Related

- [ContextBoundary and Sthala](../relationships/contextboundary-sthala.md)
- [ContextBoundary](./contextboundary.md)
