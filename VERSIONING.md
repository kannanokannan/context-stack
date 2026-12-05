# Versioning

How Context Stack documents and releases are versioned, what a version number promises, and what a consumer may rely on.

Adopted 2026-11-29. This file is the policy; it does not cut a release.

---

## 1. Each document carries its own version

Every normative document states its own version in its header, as `MAJOR.MINOR.PATCH`, and records each change in its own changelog. Documents version independently. `boundary-policy-spec.md` moving to 0.3.0 says nothing about `boundary-audit-spec.md`.

A software artifact versions as software. `contextboundary-gw` follows semantic versioning for its code and its git tags. **The gateway's version is not a specification version.** `v1.1.0` on the gateway does not mean any specification is at 1.x.

## 2. What counts as a change

For a specification document:

| Change | Examples | Bump |
|---|---|---|
| **Breaking** | A requirement removed, renamed or made stricter (SHOULD to MUST); an enum value, field or schema changed incompatibly; a conformance scenario's expected outcome changed | MAJOR |
| **Additive** | A new optional requirement (MAY); a new scenario that existing conformant implementations already pass; a new extension point | MINOR |
| **Editorial** | Wording, examples, links, typos, with no change to what is required | PATCH |

When a change could be read as either breaking or additive, it is breaking.

**Below 1.0, nothing is promised.** A `0.x` document may change incompatibly at any minor version. Every specification document in the stack is `0.x` today.

## 3. Core releases

A **Core release** is a manifest, not a document. It pins one exact version of each specification document, by version and commit, plus the gateway tag used as the reference implementation. A consumer who cites "Core 1.0" cites that manifest, and nothing else.

```yaml
core: "1.0.0"
date: YYYY-MM-DD
documents:                      # every normative document, each pinned
  - repo: ContextBoundary
    path: boundary-policy-spec.md
    version: "1.0.0"
    commit: <40-hex>
  # ...
reference_implementation:
  repo: contextboundary-gw
  tag: vX.Y.Z
out_of_scope:                   # named, so absence is not read as coverage
  - ContextBoundary intent-envelope subsystem
```

Manifests will live in `core/` in this repository, one file per release, and are never edited after release.

**Core 1.0.0 is cut** (2026-12-05): `core/1.0.0.yaml`. It pins ContextBoundary 1.1.0 (tag `v1.1.0`) and ContextOps 1.0.0 (tag `v1.0.0`), document by document and commit by commit, with the ContextBoundary corpus at `contextboundary-gw` v2.1.1 and ContextOps conformance by declaration only. Each specification also keeps its own release record (`RELEASES.md`); a single-specification release is not a Core release.

Core 1.0 is a specification claim. It is not an AARM conformance claim and is never stated next to one as though it were.

## 4. Out of Core 1.0 scope

Named so that silence is not read as coverage:

- **The ContextBoundary intent-envelope subsystem.** Implemented and tested in `contextboundary-gw`; not specified in ContextBoundary. See the ContextBoundary README, "Normative status of each document".
- The reference implementations, the MCP server and the site. They have their own versions and are not pinned as specifications.

## 5. What a consumer may rely on

- A document's version, its changelog and its commit identify exactly what it said.
- Within one MAJOR version at 1.0 or above, nothing that conformed stops conforming.
- A `0.x` document carries no stability promise.
- Nothing carries a production-readiness or adoption claim by virtue of its version.

## 6. Version stories in use today

Reconciled 2026-12-05, when Core 1.0.0 was cut:

| Surface | Says | Meaning under this policy |
|---|---|---|
| ContextBoundary document headers | 1.0.0, scenarios 1.1.0 (tag `v1.1.0`, `RELEASES.md`) | Document versions. Authoritative |
| ContextOps document headers and `framework.yaml` | 1.0.0 (tag `v1.0.0`, `RELEASES.md`) | Document versions. Authoritative |
| `contextboundary-gw` | `v2.1.1` (git tag) | Software version of the reference gateway. Not a specification version |
| This repository's README and `llms.txt` | "Current release: Core 1.0.0" | Points at the manifest |
| Core | 1.0.0 (`core/1.0.0.yaml`, tag `core-v1.0.0`) | The specification release a consumer cites |
