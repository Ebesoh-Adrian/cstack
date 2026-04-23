---
name: codershub-db-schema
description: >
  Sub-skill for all Supabase/PostgreSQL database work at CodersHub. Use when
  writing migrations, designing new tables, RLS policies, TypeScript type
  generation, or DB debugging. Trigger on: "migration", "new table",
  "database", "RLS", "schema", "SQL", "query", "supabase", "db types".
---
# DB Schema Sub-Skill
## Migration Naming
`supabase/migrations/YYYYMMDDHHMMSS_description.sql`
## RLS Template
```sql
ALTER TABLE public.table_name ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users read own" ON public.table_name FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Admins read all" ON public.table_name FOR SELECT USING (auth.jwt() ->> 'role' IN ('super_admin','arm_admin'));
```
## Indexing Rules
- Always index foreign keys, `created_at` on high-volume tables, `status` on workflow tables, `arm` on shared tables.
## Naming Conventions
- Tables: `snake_case` plural. Columns: `snake_case`. FK: `table_singular_id`. Indexes: `idx_table_column`.
## Type Generation
```bash
pnpm db:types  # → packages/db/types/database.types.ts
```
