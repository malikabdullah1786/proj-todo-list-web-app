## 2. Topology
- **Client (Browser / Next.js SSR)**: Runs on port `3000`. Communicates with API via REST over HTTP/1.1 or HTTP/2. Stores JWT exclusively in an HTTP-only, Secure, SameSite=Strict cookie.
- **API Server (FastAPI)**: Runs on port `8000`. Stateless application handling JWT validation via cookie dependency, input validation via Pydantic, and persistence via SQLAlchemy.
- **Database (PostgreSQL)**: Runs on port `5432`. Stores relational data (users, tasks) with connection pooling via SQLAlchemy.

## 5. Directory Tree
```text
taskflow-local/
├── docker-compose.yml
├── README.md
├── backend/
│   ├── Dockerfile
│   ├── pyproject.toml
│   ├── alembic.ini
│   ├── alembic/
│   │   ├── env.py
│   │   └── versions/
│   └── src/
│       ├── __init__.py
│       ├── main.py
│       ├── config.py
│       ├── database.py
│       ├── models/
│       │   ├── __init__.py
│       │   ├── user.py
│       │   └── task.py
│       ├── schemas/
│       │   ├── __init__.py
│       │   ├── auth.py
│       │   └── task.py
│       ├── routers/
│       │   ├── __init__.py
│       │   ├── auth.py
│       │   └── tasks.py
│       └── utils/
│           ├── __init__.py
│           └── security.py
└── frontend/
    ├── Dockerfile
    ├── package.json
    ├── tsconfig.json
    ├── tailwind.config.ts
    ├── postcss.config.js
    ├── next.config.mjs
    ├── orval.config.ts
    ├── public/
    └── src/
        ├── app/
        │   ├── layout.tsx
        │   ├── page.tsx
        │   ├── login/
        │   │   └── page.tsx
        │   ├── register/
        │   │   └── page.tsx
        │   └── dashboard/
        │       └── page.tsx
        ├── components/
        │   ├── Header.tsx
        │   ├── TaskInputBar.tsx
        │   ├── TaskList.tsx
        │   └── TaskItem.tsx
        ├── lib/
        │   ├── api.ts
        │   └── validations.ts
        └── generated/
            └── api.schemas.ts
```