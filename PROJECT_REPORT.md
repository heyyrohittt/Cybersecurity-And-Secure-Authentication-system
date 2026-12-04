# Project Report – Secure Authentication & Access Control System

**Objective:** Demonstrate safer registration, login, session handling and role-based authorization in a local web application.

**Stack:** Python, Flask, SQLite, Werkzeug password hashing, Flask-WTF CSRF protection, Flask-Limiter, HTML/CSS.

**Modules:**
1. Registration validates username and password length; stores a password hash, not the original password.
2. Login retrieves the user with a parameterized SQL query and verifies the password hash.
3. Session handling clears old session data on successful login.
4. Access control protects the dashboard and restricts the admin route to admin-role accounts.
5. CSRF tokens and request rate limits protect form submissions.

**Demo checklist:**
- Register a fictional test account with a 12+ character test password.
- Sign in and view the dashboard.
- Visit `/admin` as a normal user and confirm access is denied.
- Promote the test user locally using `flask --app app make-admin`.
- Sign in again and confirm the admin page is available.
- Sign out and confirm the dashboard requires login.

**Learning outcomes:** Difference between hashing and encryption; authentication vs authorization; parameterized SQL; sessions; CSRF and rate limiting.

**CV entry (use after you run and test it):**
Secure Authentication & Role-Based Access Control System | Python, Flask, SQLite
- Built a local authentication demo using password hashing, CSRF protection and login rate limiting.
- Implemented session-based sign-in, parameterized database queries and role-based access control.
- Documented privacy-aware handling of account credentials.

Only call this project completed after testing the demo checklist.
