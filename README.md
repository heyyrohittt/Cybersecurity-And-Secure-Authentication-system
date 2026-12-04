# SecureAuth – Secure Authentication & Access Control

## Features
- Registration and sign-in with Werkzeug password hashing (passwords are not stored in plaintext).
- Parameterized SQL queries and SQLite storage.
- Session clearing at login; HTTP-only and SameSite cookie settings.
- CSRF protection on forms and rate limits on registration/login.
- Login-protected dashboard and admin-only page (role-based access control).
- Public registration cannot choose an admin role.

## Run locally (Python 3.10+)
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```
Set a unique development secret key:
```powershell
# Windows PowerShell
$env:SECRET_KEY = "replace-with-a-long-random-secret"
```
```bash
# macOS/Linux
export SECRET_KEY="replace-with-a-long-random-secret"
```
Initialize and run:
```bash
python -c "from app import init_db; init_db()"
python app.py
```
Open http://127.0.0.1:5000 and register a fictional test account with a password of at least 12 characters.

## Demonstrate role-based access
After registering, stop the server and run:
```bash
flask --app app make-admin
```
Enter your existing test username. Restart, sign in again and open `/admin`. A normal user should receive a 403 page there.

## Security notes
This is an educational local demo, not production software and not connected to UIDAI/Aadhaar. Do not use real passwords or personal data. For HTTPS deployment set `COOKIE_SECURE=1`, use a strong secret from environment variables, persistent rate-limit storage, monitoring and a professional security review. Never deploy with the sample development key.
