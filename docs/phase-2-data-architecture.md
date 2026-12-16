# Phase 2 — Data Architecture

**Project:** Personal Mission Control  
**Branch:** `phase-2/database-crud`  
**Reference:** Issue 01 (#27) — Setup and Data Architecture  
**Status:** Proposed implementation baseline; schema and migrations not yet implemented.

## 1. Objective and scope

Replace static Goal, Project and Task data with persistent PostgreSQL records through Prisma. Preserve the existing Next.js App Router, React components, TypeScript domain types and Tailwind styling wherever practical. Support one development User, CRUD, ownership and relational integrity. Authentication, Focus Session persistence, timer functionality, advanced analytics and automated scheduling are deferred.

## 2. Logical data model

```mermaid
erDiagram
    USER ||--o{ GOAL : owns
    USER ||--o{ PROJECT : owns
    USER ||--o{ TASK : owns
    GOAL ||--o{ PROJECT : contains
    PROJECT ||--o{ TASK : contains
```

Each Project requires a Goal; each Task requires a Project. All three entities have direct User ownership. Parent and child owners must match.

All four entities have a generated string primary key `id`, `createdAt` (creation timestamp) and `updatedAt` (managed on update). Fields below are required unless marked nullable. Types are logical, not Prisma syntax.

| Entity | Additional fields | Defaults / constraints |
| --- | --- | --- |
| User | `email: string`, `name: string?` | Unique email; nullable name |
| Goal | `userId: FK`, `title: string`, `description: string?`, `status: ProgressStatus`, `targetDate: date?`, `archivedAt: timestamp?` | ACTIVE; nullable fields default to null |
| Project | `userId: FK`, `goalId: FK`, `title: string`, `description: string?`, `status: ProgressStatus`, `archivedAt: timestamp?` | ACTIVE; nullable fields default to null |
| Task | `userId: FK`, `projectId: FK`, `title: string`, `status: TaskStatus`, `priority: TaskPriority`, `planningBucket: PlanningBucket`, `dueDate: date?`, `completedAt: timestamp?` | NOT_STARTED, MEDIUM, UPCOMING; nullable fields default to null |

Dates such as `targetDate` and `dueDate` represent calendar dates, not deadlines at a particular instant. Store event timestamps consistently in UTC. Final ID generation, column types and Prisma configuration are selected in Issues 02–03.

### Status values and defaults

| Enum | Values | Default |
| --- | --- | --- |
| ProgressStatus | ACTIVE, PAUSED, COMPLETED | ACTIVE |
| TaskStatus | NOT_STARTED, IN_PROGRESS, COMPLETED | NOT_STARTED |
| TaskPriority | LOW, MEDIUM, HIGH | MEDIUM |
| PlanningBucket | TODAY, UPCOMING | UPCOMING |

## 3. Business rules

- **Completion:** Task status is authoritative. On transition to COMPLETED, set `completedAt`; preserve the timestamp on repeated completion requests. Reopening clears it. The UI derives `completed` from status. Goal/Project completion is an intentional user decision, independent of calculated progress.
- **Progress:** Project progress = completed Tasks / total current Tasks × 100. Goal progress = equally weighted mean of non-archived Project progress, including paused and completed Projects. Empty sets return 0. Round for display; retain precision when averaging. Percentages measure planned work, not achievement of a life goal. No persisted progress percentages.
- **Archiving:** Goals and Projects use nullable `archivedAt`, separate from status. Archiving hides descendants from actionable views without changing their own status or archive fields. Restoring clears only that record's archive timestamp. Independently archived descendants remain archived.
- **Actionable work:** Only incomplete Tasks with active, non-archived parent Projects and Goals appear in Today/Upcoming. Management views can still retrieve completed, paused or archived work. Reject new work under archived parents. Validate ownership and eligible parents on reassignment.
- **Planning:** Today is the current intentional work queue; Upcoming is work reserved for later. Today Tasks carry forward until completed or moved. Due dates are independent of planning buckets. No automatic midnight reset.
- **Deletion:** Archive/restore Goals and Projects; no User deletion interface. Task hard deletion requires confirmation and ownership validation. Use restrictive parent foreign-key deletion policies. Revisit Task deletion before introducing persistent Focus Sessions to protect work history.

## 4. Data integrity and UI compatibility

Use primary keys, required foreign keys, unique email, enums, appropriate defaults and restrictive referential actions. Plan composite owner/parent foreign keys (`goalId`, `userId`) and (`projectId`, `userId`) referencing matching unique pairs to prevent cross-user associations; verify support and generated SQL in Issue 03. Server mutations also validate nonblank titles, supported input values, ownership, parent existence and lifecycle rules. Apply related updates atomically where needed.

Keep database credentials and ORM access server-only. Resolve the development User on the server, never trust a browser-supplied owner ID, and scope reads and writes accordingly. A fixed development identity is not authentication: keep the application private until authentication exists.

Retain existing UI-facing types in `app/types/domain.ts` initially. Map database enums to lowercase UI values (`IN_PROGRESS` → `in-progress`), derive the completion boolean and progress, and map nullable descriptions to empty strings where the current UI expects strings. Expose new date fields to UI types when needed. Do not pass unnecessary ownership metadata or raw database records to client components. During seeding, explicitly resolve the contradictory mock Task `task-initialize-project` (proposed status: COMPLETED, consistent with its existing completion flag; confirm before seeding).

## 5. Application architecture

| Layer | Responsibility |
| --- | --- |
| PostgreSQL | Authoritative records, relationships and constraints |
| Prisma ORM | Typed database operations |
| Server data-access layer (DAL) | Owner-scoped queries, business rules, persistence and UI mapping |
| Server Actions | Validate submitted input, call DAL mutations, handle feedback and revalidate affected routes |
| Next.js Server Components | Request data and compose feature components |
| React components | Display typed props; use small Client Components for browser interactivity |

**Read flow:** PostgreSQL → Prisma → DAL → async Next.js page → feature components. For example, `getActionableTasks()` returns owner-scoped, eligible Tasks mapped to the existing UI type. `TasksPage` groups them into Today and Upcoming; `TaskSection` and `TaskRow` render them.

**Mutation flow:** UI/form → Server Action → input validation → DAL ownership and business-rule checks → Prisma → PostgreSQL → success/error feedback → revalidation and updated UI. Completing a Task updates status and completion timestamp together; revalidate affected Tasks, Projects, Goals and Dashboard routes as applicable. Server Actions are callable endpoints and require server-side checks. No separate REST API or backend service is needed for Phase 2.

### Planned file structure

Introduce files only when their respective issues require them. Keep the existing `@/*` alias mapped to `./app/*`.

```text
app/
  data/            # goals.ts, projects.ts, tasks.ts; temporary mock-data.ts
  lib/             # prisma.ts, current-user.ts, progress.ts
  actions/         # goals.ts, projects.ts, tasks.ts (Server Actions)
  types/           # Existing domain and summary types
  components/      # Existing UI and feature components
  goals/ projects/ tasks/ dashboard/ focus/ analytics/  # Existing routes
prisma/            # Proposed schema, migrations and seed script locations
docs/
  phase-2-data-architecture.md
```

Prisma version, generated client location and configuration filenames are deferred to Issue 02. Commit migrations, not database credentials. Use server-only boundaries for private data-access modules. Follow `AGENTS.md` and consult the installed Next.js documentation before implementation.

## 6. Incremental implementation

| Issues | Deliverable |
| --- | --- |
| 02–04 | PostgreSQL, Prisma, schema, migration, development User and seed data |
| 05–08 | Goal reads, creation, editing, archive and restore |
| 09–11 | Project reads, creation, editing, archive and restore |
| 12–15 | Task reads, creation, editing, completion and safe deletion |
| 16 | Relationship and ownership validation, reassignment |
| 17 | Dashboard integration, persistence checks and Phase 2 closure |

During migration, separate mock Focus Sessions and focus-derived analytics from real entity data; generated IDs may not match old mock references. Label unsupported metrics as prototype-only or unavailable. A current-week completed Task count can use current status and `completedAt`; it is not a historical event log. Dashboard Task selection must handle missing records and empty states instead of assuming fixed mock IDs.

Validate ownership, archive/restore, progress edge cases, CRUD persistence after application restart, and migration reproducibility during implementation. Run TypeScript, lint and production build checks before issue closure.

## References

- [Next.js: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js: Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Next.js: Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data)
- [Next.js: Data Security](https://nextjs.org/docs/app/guides/data-security)
- [Prisma: Relational data modeling](https://www.prisma.io/docs/orm/data-modeling/relational-databases) (use the selected version's documentation during implementation)
