# docs/architecture/

System design documentation and Architecture Decision Records (ADRs).

Expected documents:
- `overview.md` — High-level system architecture diagram and narrative
- `data-flow.md` — How data moves between services (event flows)
- `security.md` — Encryption, auth, and data protection decisions
- `adr/` — Numbered ADR files, e.g. `001-monorepo.md`, `002-postgresql.md`

ADR format:
```
# ADR-NNN: Title
**Status**: Accepted | Superseded | Deprecated
**Date**: YYYY-MM-DD
**Context**: Why this decision was needed
**Decision**: What was decided
**Consequences**: Trade-offs and implications
```
