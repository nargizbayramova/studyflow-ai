# StudyFlow — Assignment 2 Demo Video Script (3 Parts)

> **Before recording:** Start Docker (`cd backend && docker compose up --build -d`) and seed the accounts (`docker compose exec backend python -m scripts.seed_demo`).

---

## Part 1 — Nargiz Bayramova (~1 min 30 sec)

_Covers: HTML Greeting Page + Tasks CRUD (`GET`, `POST`, `PUT`, `DELETE`)_

- **[Open `http://localhost:8000/api/v1/greeting`]**

  > "Hi everyone, I'm Nargiz from Group 6, and I worked on the backend API and database setup for StudyFlow. StudyFlow is an academic planner that helps university students organize their courses, deadlines, and study schedules."

- **[Scroll down the greeting page, then click `Swagger UI (/docs)`]**

  > "Here is our `/api/v1/greeting` page. It shows the project description, our team members with student IDs, all available endpoints, and confirms that version 1 of the API is running. Let's open Swagger UI."

- **[Click `Authorize` → enter `nbayramova12029@ada.edu.az` / `12345678` → `Authorize` → `Close`]**

  > "I'll log in with my student account using JWT bearer authentication."

- **[Open `GET /api/v1/tasks` → `Try it out` → `Execute`]**

  > "First, `GET /api/v1/tasks` returns `200 OK` with our standard envelope: `success`, `message`, `data`, and pagination `meta`."

- **[Open `POST /api/v1/tasks` → `Try it out` → paste body (use one of Nargiz's `course_id`s, e.g. `1`) → `Execute`]**

  ```json
  {
    "course_id": 1,
    "title": "Demo Assignment",
    "due_date": "2026-11-25T23:59:00Z",
    "estimated_hours": 2,
    "weight_percent": 10,
    "priority": "high"
  }
  ```

  > "Next, `POST /api/v1/tasks` creates a new task and returns `201 Created` with the new task ID."

- **[Open `GET /api/v1/tasks/{task_id}` → enter that `id` → `Execute`]**

  > "We can fetch that single task with `GET /tasks/{id}`."

- **[Open `PUT /api/v1/tasks/{task_id}` → enter that `id`, change `"title"` to `"Updated Demo Assignment"` → `Execute`]**

  > "Update it with `PUT /tasks/{id}`, which returns `200 OK`."

- **[Open `DELETE /api/v1/tasks/{task_id}` → enter that `id` → `Execute`]**
  > "And delete it with `DELETE /tasks/{id}`, which returns `200 OK` with `data: null`. Now Sumaya will show authentication and validation errors."

---

## Part 2 — Sumaya Gafarova (~1 min 15 sec)

_Covers: `401 Unauthorized` + `400` Validation Errors + `404 Not Found`_

- **[In Swagger UI, click `Authorize` → `Logout` → `Close`]**

  > "Hi, I'm Sumaya. I worked on the requirements, architecture, and validation rules. Let's see how the API handles missing authentication and invalid data."

- **[Open `GET /api/v1/tasks` → `Try it out` → `Execute`]**

  > "Right now I'm logged out, so there's no bearer token. Calling `GET /api/v1/tasks` immediately returns `401 Unauthorized` in our standard error envelope."

- **[Click `Authorize` → log in as `sgafarova18004@ada.edu.az` / `password123` → `Authorize` → `Close`]**

  > "Now I'll log in with my own student account and test input validation."

- **[Open `POST /api/v1/tasks` → `Try it out` → paste invalid body → `Execute`]**

  ```json
  {
    "course_id": 1,
    "title": "string",
    "description": "string",
    "type": "assignment",
    "status": "pending",
    "priority": "medium",
    "due_date": "2026-11-21T19:19:48.936Z",
    "estimated_hours": 1,
    "weight_percent": 0
  }
  ```

  > "Here I'm sending a title that's too short along with an unknown field. Because our schemas enforce length limits and forbid extra fields, the API returns `400 Bad Request` with `VALIDATION_ERROR` and a `details` array explaining each field."

- **[Open `GET /api/v1/tasks/{task_id}` → enter `999999` → `Execute`]**
  > "And if I request a task ID that doesn't exist—like `999999`—the API returns `404 Not Found`. Next, Maryam will show role-based access control."

---

## Part 3 — Maryam Aliyeva (~1 min 15 sec)

_Covers: `403 Forbidden` (Cross-User) + `200 OK` (Admin Access)_

- **[Logged in as Sumaya (`sgafarova18004@ada.edu.az`), open `GET /api/v1/tasks` → `Execute` → copy one of Sumaya's task `id`s]**

  > "Hi, I'm Maryam. I worked on the frontend UI and API integration, and I'll demonstrate role-based access control. First, while logged in as Sumaya, we grab the ID of one of her tasks."

- **[Click `Authorize` → `Logout` → log in as Nargiz (`nbayramova12029@ada.edu.az` / `12345678`) → `Close`]**

  > "Now I'll switch to another regular user, Nargiz."

- **[Open `GET /api/v1/tasks/{task_id}` → paste Sumaya's task ID → `Execute`]**

  > "When Nargiz tries to read Sumaya's task, the API blocks it with `403 Forbidden`, because regular users can only manage their own resources. The same applies to `PUT` and `DELETE`."

- **[Click `Authorize` → `Logout` → log in as Maryam (`maliyeva23162@ada.edu.az` / `password123`) → `Close`]**

  > "Now let's log in as an administrator using my admin account."

- **[Open `GET /api/v1/tasks/{task_id}` → paste Sumaya's task ID → `Execute`]**

  > "When the admin requests that exact same task ID from Sumaya's account, it succeeds with `200 OK`."

- **[Open `GET /api/v1/tasks` → `Execute`]**
  > "And `GET /api/v1/tasks` lets the admin view resources across all users. That covers our CRUD operations, validation, authorization, and greeting page—thanks for watching!"
