# Product Requirements Document: TaskFlow Local

## 1. Overview & Goals
- **Core Problem**: Individuals lack a fast, secure, self-hosted, and distraction-free task management utility for local productivity.
- **User Benefits**: Complete data privacy via local-only execution, instantaneous CRUD operations, and a minimal cognitive-load UI.
- **KPI Metrics**: <100ms API response time, 100% test coverage on auth/task flows, zero external telemetry data leaks.

## 2. Personas
- **The Local Minimalist**: [Privacy-conscious developer seeking a lightning-fast, self-hosted task runner to manage daily execution without cloud bloat.]

## 3. User Stories & Epics
- [Auth] As a user, I want to securely register and log in so that my tasks remain private.
  - AC: [1] Given valid credentials, When POST /auth/register, Then user is created and 201 returned. [2] Given correct password, When POST /auth/token, Then JWT access token is issued via HTTP-only cookie. [3] Given invalid login, When submitted, Then return 401 Unauthorized with error banner.
- [Task CRUD] As a user, I want to create, read, update, and delete tasks so that I can manage my workload.
  - AC: [1] Given a title, When POST /tasks, Then task is saved with `completed: false`. [2] Given active session, When GET /tasks, Then return user's task array sorted by creation date. [3] Given task ID, When PATCH /tasks/{id}, Then update fields and return 200. [4] Given task ID, When DELETE /tasks/{id}, Then remove record and return 204.
- [Task Completion] As a user, I want to toggle task completion status so that I can track progress instantly.
  - AC: [1] Given an incomplete task, When PUT /tasks/{id}/complete, Then `completed` flag updates to true. [2] Given completed UI state, When toggled, Then visually strike through text and persist state.

## 4. Functional Specs
- **Authentication Views (`/login`, `/register`)**
  - Form inputs: Email (string, RFC-compliant email), Password (string, min 8 chars).
  - Validation: Client-side Zod schema; Server-side FastAPI Pydantic validation.
  - *Login* -> Success: JWT set in HTTP-only cookie, redirect to `/dashboard`, Error: Display inline error banner "Invalid credentials".
- **Dashboard View (`/dashboard`)**
  - Components: Header (User email + Logout), TaskInputBar (Text input + Add button), TaskList (Virtualized/mapped rows), TaskItem (Checkbox, Editable Title, Delete Action).
  - Validations: Task title max length 255 chars, cannot be whitespace-only.
  - *Create Task* -> Success: Appends item to top of list, clears input, Error: Toast notification "Failed to create task".
  - *Delete Task* -> Success: Removes row with exit animation, Error: Toast notification "Failed to delete task".

## 5. Non-Functional Requirements
- **Performance**: API response times <100ms p95 for all CRUD endpoints against local PostgreSQL; Next.js SSR/App Router initial load <1.2s.
- **Security**: Passwords hashed using Argon2/Bcrypt; JWT access tokens signed via HS256 stored exclusively in secure, HttpOnly, SameSite=Strict cookies; CORS restricted strictly to local client origin.
- **Compatibility**: Modern browsers (Chrome, Firefox, Safari, Edge latest 2 major versions); Local execution via Docker Compose (Node.js 20+, Python 3.11+, PostgreSQL 16+).
- **Type Safety**: Full-stack type synchronization via automated OpenAPI-to-TypeScript code generation (OpenAPI generator / orval).

## 6. Out of Scope & Release Plan
- **Out of Scope**: 
  1. Multi-user sharing, collaboration, or team workspaces.
  2. Email notifications, push reminders, or calendar integrations.
  3. Cloud deployment configurations, managed DB services, or external OAuth providers (Google/GitHub login).
- **Release Plan**:
  1. *Phase 1 (Local Foundation)*: Spin up Docker Compose (PostgreSQL + FastAPI + Next.js), establish DB migrations via Alembic, and implement Auth flows.
  2. *Phase 2 (Core CRUD & Polish)*: Build out Task endpoints, TypeScript client generation, Tailwind dashboard UI, and local-only verification testing.