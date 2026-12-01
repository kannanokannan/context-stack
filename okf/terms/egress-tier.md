---
type: term
title: Egress Tier
description: "Egress Tier: the locked classification of where data may flow."
sources:
  - id: glossary
    resource: https://github.com/kannanokannan/context-stack/blob/main/GLOSSARY.md
    title: GLOSSARY.md
    author: "human:kannanokannan"
generated: { by: "chanakya/claude-opus-5-5", at: "2026-12-01T00:00:00Z" }
status: stable
stale_after: "2027-11-28T00:00:00Z"
x-contextops-owner: "human:kannanokannan"
---

# Egress Tier

Egress Tier classifies where data is permitted to flow.

Locked tier numbering:

- Tier I: never leaves the system by default; exceptions are governed crossings; most restrictive.
- Tier II: anonymised or aggregated only, with consent or contractual basis.
- Tier III: explicit per-call API escalation; least restrictive.

Use `Egress Tier`. Do not use `Privacy Tier`.

## Related

- [ContextBoundary](../projects/contextboundary.md)
- [ContextBoundary and Sthala](../relationships/contextboundary-sthala.md)
