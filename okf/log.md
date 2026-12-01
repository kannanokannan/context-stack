# OKF Bridge Log

## 2026-12-01

- **Update**: [Egress Tier](terms/egress-tier.md) follows the 2026-12-01 decision: Tier I never leaves by default; Tier II is anonymised or aggregated, with consent or contractual basis.

## 2026-11-29

- **Update**: Added the sources that substantiate four concepts, from the A-02 provenance review: control-plane (REPO_MAP, COMPOSITION), contextboundary-gw (the AARM gap analysis, which states the claim ceiling), contextboundary (its README), sthala (DECISIONS).

## 2026-11-28

- **Update**: Moved the bundle to OKF v0.3. Bundle metadata in the root `index.md`; external links are absolute URLs.
- **Update**: Every concept carries `description`, `sources`, `generated`, `status`, `stale_after` and `x-contextops-owner`. Custom keys follow the `x-` convention.
- **Update**: `related` frontmatter lists became `## Related` body links, so they are edges in the bundle graph.
- **Creation**: Added the missing [contextboundary-gw](projects/contextboundary-gw.md) project concept.

## 2026-06-19

- Added the initial OKF bridge for context-stack.
- Kept existing control-plane docs as canonical sources.
- Added concept pages for doctrine, repo roles, ContextBoundary/Sthala relationship, and Egress Tier.
