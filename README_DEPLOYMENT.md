# AUTOKURE — arranged deployment package

This package keeps the original AUTOKURE starter pages and places them in the Flask structure expected by the app:

```text
AutoKure/
├── app.py
├── requirements.txt
├── Procfile
├── runtime.txt
├── config.py
├── extensions.py
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── services.html
│   ├── about.html
│   └── contact.html
└── static/
    ├── css/style.css
    ├── js/main.js
    └── images/
```

## Run locally on Windows

```powershell
py -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000`.

## Deploy on a compatible Python host

- Build/install command: `pip install -r requirements.txt`
- WSGI application entry point: `app:app`
- Gunicorn start command (for hosts that support Procfile/Gunicorn): `gunicorn app:app`
- Health-check path: `/health`

For PythonAnywhere, create a **Flask** web app in the Web tab, set the source code directory to the directory containing `app.py`, and configure the WSGI file to import `app` from that directory. Install the requirements in the virtualenv shown on the Web tab, then reload the web app. PythonAnywhere's WSGI file must use the exact account-specific path it displays; do not copy a placeholder path blindly.

## Important project status

This is the original starter website with deployment configuration and a health-check route. It has Home, Services, About and Contact pages. It does **not** yet include working customer submissions, email/WhatsApp delivery, database-backed bookings, authentication, payments or an admin dashboard. The contact page is informational only.

Set a strong `SECRET_KEY` environment variable on the hosting service before using sessions or adding login functionality. Never commit real passwords, API keys or `.env` files.
