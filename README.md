# StudySphere – Smart Student Planning and Performance Management System
Django 5.2 · Bootstrap 5 · Chart.js · SQLite (PostgreSQL optional in production)

## Run locally
```bash
python -m venv venv
venv\Scripts\activate          # Windows   (Mac/Linux: source venv/bin/activate)
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_demo      # optional: demo user  demo / demo12345
python manage.py createsuperuser  # optional: admin at /admin/
python manage.py runserver
```
Open http://127.0.0.1:8000/ . Run tests: `python manage.py test`

## How to use (click in this order)
1. Open the site: you see the welcome page. Click **Sign up** (new user) or **Log in**.
2. **Subjects** (step 1): add your subjects.
3. **Study planner** (step 2): plan sessions, tick them done. **Calendar** shows them by month.
4. **Exam marks** (step 3): add marks for each exam.
5. **Analytics** (step 4): charts, recommendations, streak.
The **Dashboard** (Home) summarises everything and shows a roadmap until all four steps are done.
Closing the browser logs you out, so the welcome page appears again next time.

## Features (mapped to synopsis)
| Synopsis module | Where |
|---|---|
| Registration / login / logout | `/register/`, `/accounts/login/`, Logout button (Django auth, hashed passwords) |
| Subjects | `/subjects/` |
| Calendar view of sessions | `/calendar/` |
| Study Planner (create, edit, delete, complete, pending view) | `/sessions/` |
| Exam marks + auto percentage | `/marks/` |
| Performance analytics (bar + trend charts) | `/analytics/` |
| Smart recommendations (rule-based) | `/analytics/`, dashboard "Focus Subjects" |
| Study streak (current, longest, total active days) | Dashboard + `/analytics/` |
| Data isolation per student | every query filtered by `request.user` (covered by tests) |

## Recommendation rules (`core/services.py`)
Average % of all exams in a subject: **< 40 High**, **40–59 Medium**, **60–74 Low**, **≥ 75 Strong**.

## Streak rules
Completing a session records one activity row for that day. Current streak = consecutive days ending today
(or yesterday, if you haven't studied yet today). Longest streak and total active days come from the same table.
