# ◆ Academe LMS — v2 (Dark Editorial Theme)

A redesigned Mini LMS with a **dark forest-green & gold editorial aesthetic**, using Playfair Display + DM Mono fonts. Same full backend as v1 — only the frontend design is changed.

---

## 🎨 Design Theme

| Element      | Details                                              |
|--------------|------------------------------------------------------|
| Background   | Near-black `#0d1117` + layered dark surfaces         |
| Accent       | Warm gold `#c8a96e` for CTAs, numbers, highlights    |
| Secondary    | Forest green `#2a6e4e` for success states & accents  |
| Text         | Warm cream `#f0e6d3` on dark                        |
| Heading font | **Playfair Display** (serif, editorial)              |
| Body font    | **DM Mono** (monospace, precise)                    |

---

## 🚀 Quick Start

```bash
cd mini_lms_v2
python -m venv venv && source venv/bin/activate
bash setup.sh
```

Open **http://localhost:8000**

---

## 🔑 Demo Credentials

| Role       | Username   | Password  |
|------------|------------|-----------|
| Admin      | admin      | admin123  |
| Instructor | instructor | pass123   |
| Student    | student    | pass123   |

---

## 📡 API — same as v1

- `POST /api/token/` — Login
- `POST /api/accounts/register/` — Register
- `GET/POST /api/courses/` — Courses
- `POST /api/courses/<id>/enroll/` — Enroll
- `GET/POST /api/courses/assignments/` — Assignments
- `GET/POST /api/courses/submissions/` — Submissions
- `PATCH /api/courses/submissions/<id>/` — Grade
