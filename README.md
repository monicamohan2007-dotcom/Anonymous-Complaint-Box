# Anonymous Complaint Box (Django)

## Run on Windows (PowerShell, in the project folder; Python 3.10+)
    py -m venv venv
    .\venv\Scripts\python -m pip install -r requirements.txt
    .\venv\Scripts\python manage.py migrate
    .\venv\Scripts\python manage.py createsuperuser
    .\venv\Scripts\python manage.py runserver --insecure

`createsuperuser` asks for a username, email (optional) and password.
`--insecure` lets the local server serve CSS/JS while debug pages stay off.

- Students: http://127.0.0.1:8080/
- Admin dashboard: http://127.0.0.1:8080/dashboard/
- Django admin: http://127.0.0.1:8080/django-admin/

Tests: `.\venv\Scripts\python manage.py test`

## Student accounts
Register at /register/, log in at /student/login/, see your complaints at /my-complaints/.
Anonymous complaints are never linked to an account, so they are not listed there.

## Limitations
- No password reset or email verification.
- Local use only. Public hosting needs a production server, HTTPS, secure cookies and static file serving.
- Anonymous means no name is stored. Server or network logs can still record IP addresses, and complaint text can identify its author.
- No spam rate limiting, login attempt limit, attachments.
