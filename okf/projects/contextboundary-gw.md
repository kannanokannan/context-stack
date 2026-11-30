---
type: project
title: contextboundary-gw
description: "contextboundary-gw, the reference gateway and conformance suite for ContextBoundary."
resource: https://github.com/kannanokannan/contextboundary-gw
sources:
  - id: repo-map
    resource: https://github.com/kannanokannan/context-stack/blob/main/REPO_MAP.md
    title: REPO_MAP.md
    author: "human:kannanokannan"
  - id: composition
    resource: https://github.com/kannanokannan/context-stack/blob/main/COMPOSITION.md
    title: COMPOSITION.md
    author: "human:kannanokannan"
  - id: aarm-gap-analysis
    resource: https://github.com/kannanokannan/ContextBoundary/blob/main/aarm-conformance-gap-analysis_v1.0.md
    title: ContextBoundary aarm-conformance-gap-analysis_v1.0.md
    author: "human:kannanokannan"
generated: { by: "chanakya/claude-opus-5-5", at: "2026-11-29T00:00:00Z" }
status: stable
stale_after: "2027-05-28T00:00:00Z"
x-contextops-owner: "human:kannanokannan"
---

# contextboundary-gw

contextboundary-gw is a reference implementation: the reference gateway and conformance suite for ContextBoundary.

It owns:

- reference gateway implementation
- compiled policy artifacts
- sealed receipt generation
- conformance scenarios and their runner
- generated conformance report

It does not own Egress Tier definitions, jurisdictional audit profiles, or framework doctrine. Those belong to ContextBoundary.

Claim ceiling: AARM-aligned strict-determinism profile — all Core requirements (R1–R6) implemented and CI-verified; independent conformance review not yet undertaken.

## Related

- [ContextBoundary](./contextboundary.md)
- [Egress Tier](../terms/egress-tier.md)
