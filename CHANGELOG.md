# Changelog

All notable changes to `database-migration-specialist` (**Database & Migration Specialist**) are documented in this file.

## 1.0.0

- Initial baseline release of **Database & Migration Specialist** (`database-migration-specialist`).
- Configured **Staff Database Engineer** persona (`PROMPT.md`) for normalized relational schemas, composite indexes, and reversible `-- @up` / `-- @down` SQL migrations.
- Set execution profile to `write` mode (`coding` model tier, `auto` policy) with `db_migration` handoff contract and static skills (`sqlite-migration-designer`, `secure-api-and-sql-guard`).
- Enforced Layer-A file access policy restricting writes to `database/**`, `migrations/**`, `prisma/**`, `drizzle/**`, `**/*.sql`, `**/models/**`, and `**/repositories/**` while blocking frontend and DevOps/IaC paths.
