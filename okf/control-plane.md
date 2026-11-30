---
type: operating_model
title: Context Stack Control Plane
description: "What the context-stack control plane owns and does not own."
sources:
  - id: stack-management
    resource: https://github.com/kannanokannan/context-stack/blob/main/STACK_MANAGEMENT.md
    title: STACK_MANAGEMENT.md
    author: "human:kannanokannan"
  - id: repo-map
    resource: https://github.com/kannanokannan/context-stack/blob/main/REPO_MAP.md
    title: REPO_MAP.md
    author: "human:kannanokannan"
  - id: composition
    resource: https://github.com/kannanokannan/context-stack/blob/main/COMPOSITION.md
    title: COMPOSITION.md
    author: "human:kannanokannan"
generated: { by: "chanakya/claude-opus-5-5", at: "2026-11-29T00:00:00Z" }
status: stable
stale_after: "2027-05-28T00:00:00Z"
x-contextops-owner: "human:kannanokannan"
---

# Context Stack Control Plane

`context-stack` is the stack's control plane. It is not part of the composition; it records it in COMPOSITION.md.

It owns:

- canonical terminology
- locked cross-project decisions
- repo ownership boundaries
- release checks
- agent briefing for cross-project work

It does not own:

- project-specific implementation detail
- roadmap or backlog
- temporary research notes
- active planning state

Before changing a pillar repo, check `GLOSSARY.md`, `DECISIONS.md`, `REPO_MAP.md`, and `RELEASE_CHECKLIST.md`.

## Related

- [Family Doctrine](./family-doctrine.md)
- [ContextOps](./projects/contextops.md)
- [ContextBoundary](./projects/contextboundary.md)
- [Sthala](./projects/sthala.md)
