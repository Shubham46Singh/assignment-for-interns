# Assignment 1 — Build a CRUD Application with a Functioning REST API

**Level:** 2nd / 3rd Year
**Estimated effort:** 15–20 hours
**Submission:** Git repository (GitHub/GitLab) link + short demo video (optional)

---

## 1. Objective

Design and build a small but complete **CRUD application** (Create, Read, Update, Delete) backed by a **functioning REST API** and a persistent database. You may pick any domain you like — the goal is to demonstrate that you understand how a front end, an API layer, and a database fit together.

> **Example domains** (pick one or invent your own): Task/To-Do manager, Personal Library/Bookshelf, Student Records, Recipe Book, Expense Tracker, Movie Watchlist.

---

## 2. What You Will Build

A single application made of **three layers**:

| Layer | Responsibility |
|-------|----------------|
| **Database** | Persist your data (one main entity, minimum). |
| **API (backend)** | Expose REST endpoints to create/read/update/delete records. |
| **Client (frontend)** | Let a user perform all CRUD operations through a UI. |

A command-line client is acceptable **only** if you also expose a documented HTTP API — but a simple web UI is strongly preferred.

---

## 3. Functional Requirements (Mandatory)

Your chosen entity (e.g., a "Task") must support **all four** operations:

- [ ] **Create** — add a new record (with input validation).
- [ ] **Read** — list all records **and** fetch a single record by ID.
- [ ] **Update** — edit an existing record.
- [ ] **Delete** — remove a record (with a confirmation step in the UI).

### Required API Endpoints

Follow REST conventions. Using a `Task` entity as the example:

| Method | Endpoint | Purpose | Success Code |
|--------|----------|---------|--------------|
| `POST` | `/api/tasks` | Create a new task | `201 Created` |
| `GET` | `/api/tasks` | List all tasks | `200 OK` |
| `GET` | `/api/tasks/{id}` | Get one task | `200 OK` |
| `PUT` / `PATCH` | `/api/tasks/{id}` | Update a task | `200 OK` |
| `DELETE` | `/api/tasks/{id}` | Delete a task | `204 No Content` |

### Required Behaviours

- [ ] Return correct **HTTP status codes** (e.g., `404` when an ID does not exist, `400` for bad input).
- [ ] Validate input on the server (e.g., required fields, field length, type checks).
- [ ] Return **JSON** request/response bodies.
- [ ] Data **persists** across restarts (use a real database, not an in-memory array).

---

## 4. Technical Requirements

- **Language / Framework:** Your choice. Examples:
  - Node.js + Express, Python + Flask/FastAPI/Django, Java + Spring Boot, Go + Gin, Ruby on Rails.
- **Database:** Any relational or NoSQL DB — SQLite, PostgreSQL, MySQL, MongoDB. (SQLite is fine and easiest to submit.)
- **Frontend:** Plain HTML/CSS/JS, or any framework (React, Vue, etc.). Keep it simple.
- **Version control:** Git, with **meaningful commit messages** and regular commits (not one giant "final" commit).

---

## 5. Deliverables

1. **Source code** in a Git repository.
2. **`README.md`** containing:
   - Project description and the entity you chose.
   - Setup & run instructions (how to install deps, start the DB, start the server).
   - A table or list of all API endpoints with example requests/responses.
   - Tech stack used.
3. **API documentation** — either inside the README, a Postman/Insomnia collection, or auto-generated (e.g., Swagger/OpenAPI).
4. **A short `.env.example`** if your app needs configuration (never commit real secrets).

---

## 6. Bonus / Stretch Goals (Optional — extra credit)

- [ ] Input validation library + clean error-response format.
- [ ] Pagination, search, or filtering on the list endpoint.
- [ ] A second related entity with a relationship (e.g., Tasks belong to a Project).
- [ ] Basic authentication (login + protected routes).
- [ ] Automated tests (unit or integration).
- [ ] Containerise with Docker (`docker-compose up` to run everything).
- [ ] Deploy it live (Render, Railway, Vercel, Fly.io) and share the URL.

---

## 7. Grading Rubric (100 points)

| Criteria | Points |
|----------|--------|
| All 4 CRUD operations work end-to-end | 25 |
| Correct REST design & HTTP status codes | 15 |
| Data persistence with a real database | 15 |
| Input validation & error handling | 10 |
| Working, usable frontend/client | 15 |
| Code quality (structure, naming, readability) | 10 |
| README & API documentation | 10 |
| **Bonus features** | up to +15 |

**Passing mark:** 50/100.

---

## 8. Expectations & Rules

- ✅ Work **individually** (or in pairs if instructor allows — declare it in the README).
- ✅ You may use frameworks, libraries, and online docs.
- ✅ You may use AI assistants **as a learning aid**, but you must understand and be able to **explain every line** in a viva/demo.
- ❌ Do **not** submit copied repositories. Plagiarism = zero.
- ❌ Do **not** commit secrets, API keys, or `node_modules`/`venv` (use `.gitignore`).
- 📅 **Submit before the deadline.** Late submissions lose 10% per day.

---

## 9. Submission Checklist

- [ ] Repo is public (or instructor is added as a collaborator).
- [ ] `README.md` with setup steps that actually work on a clean machine.
- [ ] All four CRUD operations demonstrated.
- [ ] API endpoints documented.
- [ ] `.gitignore` present; no secrets committed.
- [ ] Repo link submitted on the portal.

---

*Good luck — focus on getting all four operations working cleanly before attempting bonus features.*
