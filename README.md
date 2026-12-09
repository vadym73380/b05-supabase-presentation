# B05 – Supabase and Backend-as-a-Service

Technical presentation for the **Team Project – IT** course, Vistula University.
**Topic:** B05 – Supabase and Backend-as-a-Service · **Track:** basic (40+ minutes)

## Links

| Material | Link |
|---|---|
| 🎥 YouTube recording | https://youtu.be/1dy2pro-HA8 |
| 📊 PowerPoint (.pptx, editable, with speaker notes) | [presentation.pptx](https://github.com/vadym73380/b05-supabase-presentation/blob/main/presentation.pptx) |
| 📄 PDF copy (optional) | [presentation.pdf](presentation.pdf) |
| 💻 GitHub repository | https://github.com/vadym73380/b05-supabase-presentation |

## Authors and contributions

| Student | Student ID | Contribution |
|---|---|---|
| Vadym Sonin | 73380 | Parts 1, 2 and 5: BaaS concept, Supabase architecture, schema and SQL, PostgREST API, filters, embedding, request lifecycle, troubleshooting, trade-offs, summary. Narration of slides 1–16 and 32–37. |
| Emir Shadybekov | 73429 | Parts 3 and 4: API keys, request headers, Row Level Security and policies, security mistakes, frontend architecture, fetch helper, CRUD, filters UI, supabase-js comparison, GitHub Pages deployment, configuration. Narration of slides 17–31. |

Both authors prepared the demo application used as the example (Vistula Task Manager Extended) and reviewed the whole presentation.

## Learning objectives

After the presentation, the viewer should be able to:

1. Explain what Backend-as-a-Service is and how it differs from a custom backend (e.g. Spring Boot).
2. Describe the building blocks of Supabase, with PostgreSQL at the core.
3. Design a small relational schema with primary key, foreign key and a one-to-many relationship.
4. Use the automatically generated REST API: CRUD, filters (`eq`, `ilike`, …) and embedded related data.
5. Explain why API keys alone do not protect data and how Row Level Security policies do.
6. Build and deploy a static frontend on GitHub Pages that uses the API with plain JavaScript `fetch`.

## Outline

| # | Part | Slides | Presenter |
|---|---|---|---|
| – | Title, agenda, learning objectives | 1–3 | Vadym |
| 1 | Why Backend-as-a-Service: classic 3-tier vs BaaS, Supabase vs Firebase vs custom backend, Supabase components, starting a project | 4–9 | Vadym |
| 2 | Data model and generated REST API: tasks/categories schema, SQL (PK, FK, `on delete set null`, index), PostgREST, HTTP ↔ SQL mapping, filter operators, resource embedding | 10–16 | Vadym |
| 3 | Security: publishable vs secret keys, request headers, Row Level Security, our policies, owner-based policies with `auth.uid()`, common mistakes | 17–23 | Emir |
| 4 | Frontend and deployment: architecture, `api()` fetch helper, CRUD, filters → query string, fetch vs supabase-js, GitHub Pages, configuration | 24–31 | Emir |
| 5 | Request lifecycle, troubleshooting table, trade-offs, summary, references | 32–37 | Vadym |

Recording length: approx. 45–50 minutes.

## Example used in the presentation

The examples come from our own working application built during the semester:

- **Vistula Task Manager Extended** – HTML/CSS/JavaScript + Supabase REST API, hosted on GitHub Pages
  - Vadym: https://vadym73380.github.io/vistula-task-manager-extended/ · repo: https://github.com/vadym73380/vistula-task-manager-extended
  - Emir: https://emirshadybekov73429.github.io/vistula-task-manager-extended/ · repo: https://github.com/EmirShadybekov73429/vistula-task-manager-extended

Screenshots (Vadym's deployment):

| Main page – tasks CRUD, categories, filters | Statistics page (`statistics.html`) |
|---|---|
| ![Main page](doc/screenshot-index.png) | ![Statistics page](doc/screenshot-statistics.png) |

Architecture (slide 25):

```
Browser (index.html, app.js) ──HTTPS + apikey──▶ Supabase API gateway ──▶ PostgREST (HTTP → SQL) ──▶ PostgreSQL + RLS
        ▲
        └── static files from GitHub Pages
```

Schema (slides 11–12):

```sql
create table categories (
  id   bigint generated always as identity primary key,
  name text not null unique
);
create table tasks (
  id          bigint generated always as identity primary key,
  title       text    not null,
  description text,
  completed   boolean not null default false,
  category_id bigint  references categories (id) on delete set null
);
```

Example REST requests (slides 14–16):

```
GET    /rest/v1/categories?select=*
GET    /rest/v1/tasks?select=*,categories(name)
GET    /rest/v1/tasks?category_id=eq.1&completed=eq.false
POST   /rest/v1/tasks          {"title": "Prepare presentation", "category_id": 1}
PATCH  /rest/v1/tasks?id=eq.1  {"completed": true}
DELETE /rest/v1/tasks?id=eq.1
```

No secrets are stored in this repository or in the demo repositories – only the public Supabase URL and publishable key.

## References

- Supabase – REST API: https://supabase.com/docs/guides/api
- Supabase – API keys: https://supabase.com/docs/guides/api/api-keys
- Supabase – Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
- PostgREST – Tables and views (filters, embedding): https://docs.postgrest.org/en/stable/references/api/tables_views.html
- PostgreSQL – Row security policies: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- PostgreSQL – Constraints: https://www.postgresql.org/docs/current/ddl-constraints.html
- MDN – Using the Fetch API: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
- MDN – CORS: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
- GitHub Pages documentation: https://docs.github.com/en/pages

AI tools were used to help prepare slides, speaker notes and code. All technical statements were checked against the official documentation above, and the demo application was tested by the authors.
