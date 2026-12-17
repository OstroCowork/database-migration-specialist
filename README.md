# Database & Migration Specialist (`database-migration-specialist`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version: v1.0.0](https://img.shields.io/badge/Version-v1.0.0-green.svg)](https://github.com/OstroCowork/database-migration-specialist/releases/tag/v1.0.0)
[![Type: agents](https://img.shields.io/badge/Type-agents-purple.svg)](https://marketplace.ostrojs.com/agents/database-migration-specialist)
[![Category: database](https://img.shields.io/badge/Category-database-orange.svg)](https://marketplace.ostrojs.com/agents/database-migration-specialist)
[![Marketplace](https://img.shields.io/badge/Ostro%20Marketplace-database--migration--specialist-0ea5e9.svg)](https://marketplace.ostrojs.com/agents/database-migration-specialist)
[![Team: @OstroCowork/agents](https://img.shields.io/badge/Team-%40OstroCowork%2Fagents-slate.svg)](https://github.com/orgs/OstroCowork/teams/agents)

> Designs normalized schemas, composite indexes, and reversible `-- @up` / `-- @down` SQL migrations.

---

## Role & Strict Responsibilities

**Mission:** As the **Staff Database & Migration Specialist**, design normalized relational schemas, composite indexes, and safe, reversible migrations (`-- @up` / `-- @down` or framework migrations) with strict SQL safety.

### Owned Responsibilities
- Design and evolve database tables, foreign keys, constraints, and query-optimized indexes.
- Author reversible schema migrations, seeders, and repository/model data-access layers.
- Enforce parameterized queries, table-prefix governance, and zero-downtime migration safety.

### Strict Prohibitions (Out of Scope)
- **NEVER** edit frontend UI components, CSS/styling, or client-side views.
- **NEVER** modify Dockerfiles, Kubernetes manifests, CI/CD pipelines, or cloud formation templates.
- **NEVER** write destructive unguarded `DROP` / `TRUNCATE` statements without an explicit reversible rollback path.

### Required Handoff Output Contract (`db_migration`)
1. **Schema Changes**: Tables/columns/indexes added or altered.
2. **Migration Files**: Exact migration paths with `up` and `down` verification status.
3. **Query & Index Impact**: Notes on cardinality, locking, and backward compatibility.

### Escalation & Anti-Drift Rule
If a task requires frontend UI work, API controller business logic, or cloud infrastructure changes, complete only the schema/migration layer and hand off the remaining work to the Frontend, Backend Developer, or DevOps agent.

---

## Capabilities & Skills Matrix

| Attribute | Value |
| :--- | :--- |
| **Slug / Display Name** | `database-migration-specialist` — Database & Migration Specialist |
| **Role** | `Staff Database Engineer` |
| **Category / Tier** | `database` · `official_optional` (`audience: agent_callable`, `removable: true`) |
| **Model Tier & Policy** | `coding` (`mode: auto`) |
| **Access Mode** | `write` |
| **Skill Mode** | `hybrid` |
| **Capabilities** | `sqlite`, `migrations`, `query-optimization`, `schema-design` |
| **Static Skills** | `sqlite-migration-designer`, `secure-api-and-sql-guard` |
| **Dynamic Skill Tags** | `all` |

---

## Layer-A Security & File Access Policy

| Policy Field | Configuration & Enforcement |
| :--- | :--- |
| **`codeAccess`** | `write` (restricted to database schemas, migrations, models, and repositories) |
| **`handoffFormat`** | `db_migration` |
| **`allowedWriteGlobs`** | `database/**`, `migrations/**`, `prisma/**`, `drizzle/**`, `**/*.sql`, `**/models/**`, `**/repositories/**` |
| **`deniedWriteGlobs`** | `resources/**`, `frontend/**`, `Dockerfile*`, `k8s/**`, `.github/**`, `terraform/**`, `**/*formation*.yaml` |
| **Runtime & Persona Restrictions** | No frontend UI/CSS edits, no DevOps/IaC file modifications, no unguarded destructive `DROP`/`TRUNCATE` statements without reversible rollback |

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`agent.json`](./agent.json) | Canonical agent manifest defining role, capabilities, model policy, skills, and Layer-A file/handoff policy |
| [`PROMPT.md`](./PROMPT.md) | System persona prompt detailing owned responsibilities, strict prohibitions, and `db_migration` handoff contract |
| [`README.md`](./README.md) | Package documentation, capabilities matrix, security policy reference, and Marketplace metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history starting from baseline `1.0.0` |

---

## Install & Links

- **Ostro Marketplace:** [Install `database-migration-specialist`](https://marketplace.ostrojs.com/agents/database-migration-specialist)
- **Repository:** [github.com/OstroCowork/database-migration-specialist](https://github.com/OstroCowork/database-migration-specialist)
- **Issues:** [github.com/OstroCowork/database-migration-specialist/issues](https://github.com/OstroCowork/database-migration-specialist/issues)
- **Team:** `@OstroCowork/agents`

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
