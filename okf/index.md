---
okf_version: "0.3"
title: Context Stack OKF Bridge
description: "Context Stack control-plane knowledge for agents: doctrine, the role of each repository, and locked terms. Use it to route a question to the right repository."
license: Apache-2.0
x-context-stack-canonical-sources:
  - https://github.com/kannanokannan/context-stack/blob/main/GLOSSARY.md
  - https://github.com/kannanokannan/context-stack/blob/main/DECISIONS.md
  - https://github.com/kannanokannan/context-stack/blob/main/REPO_MAP.md
  - https://github.com/kannanokannan/context-stack/blob/main/STACK_MANAGEMENT.md
---

# Context Stack OKF Bridge

This directory is an OKF v0.3 bundle of the Context Stack control-plane knowledge.

It is a bridge, not a second source of truth. Canonical definitions, decisions, and repo ownership still live in:

- [GLOSSARY.md](https://github.com/kannanokannan/context-stack/blob/main/GLOSSARY.md)
- [DECISIONS.md](https://github.com/kannanokannan/context-stack/blob/main/DECISIONS.md)
- [REPO_MAP.md](https://github.com/kannanokannan/context-stack/blob/main/REPO_MAP.md)
- [STACK_MANAGEMENT.md](https://github.com/kannanokannan/context-stack/blob/main/STACK_MANAGEMENT.md)

## Entry Points

- [Family doctrine](family-doctrine.md)
- [Control plane](control-plane.md)
- [ContextOps](projects/contextops.md)
- [ContextBoundary](projects/contextboundary.md)
- [contextboundary-gw](projects/contextboundary-gw.md)
- [Sthala](projects/sthala.md)
- [Griha](projects/griha.md)
- [ContextBoundary and Sthala relationship](relationships/contextboundary-sthala.md)
- [Egress Tier](terms/egress-tier.md)
- [Authority Over Action](authority-over-action.md)
- [Stack Maturity Snapshot](https://github.com/kannanokannan/context-stack/blob/main/stack-maturity-snapshot.md)

## Use

Agents may use this folder as a machine-readable navigation layer for the stack.

When a concept here conflicts with a canonical source, the canonical source wins.

## Trust

Every concept records where it came from (`sources`), who wrote it (`generated`), when it must be checked again (`stale_after`), and its ContextOps Context Owner (`x-contextops-owner`). No concept carries a `verified` event yet, so every concept reads as **unverified** until its owner reviews it. That is deliberate: under OKF v0.3 and under ContextOps Context Freshness Scoring, only a named human's review counts.
