---
type: relationship
title: ContextBoundary and Sthala
description: "How ContextBoundary and Sthala relate: Sthala consumes ContextBoundary's egress contract."
sources:
  - id: decisions
    resource: https://github.com/kannanokannan/context-stack/blob/main/DECISIONS.md
    title: DECISIONS.md
    author: "human:kannanokannan"
generated: { by: "chanakya/claude-opus-5-5", at: "2026-11-28T00:00:00Z" }
status: stable
stale_after: "2027-05-28T00:00:00Z"
x-contextops-owner: "human:kannanokannan"
---

# ContextBoundary and Sthala

ContextBoundary is the horizontal egress governance layer.

Sthala is a governed runtime placement reference that consumes ContextBoundary's egress contract.

Do not conflate them:

- ContextBoundary governs where data is allowed to flow.
- Sthala governs how a compliant runtime is placed and constrained.
- Sthala is a consumer of ContextBoundary, not a peer layer beside it.

## Related

- [ContextBoundary](../projects/contextboundary.md)
- [Sthala](../projects/sthala.md)
- [Egress Tier](../terms/egress-tier.md)
