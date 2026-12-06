# AUTOKURE

Starter project for the Autokure car detailing, PPF and modifications business system.

## Open in PyCharm
1. Extract the `AUTOKURE` folder.
2. In PyCharm, choose **Open** and select this folder.
3. Configure a Python 3.11+ interpreter (a project virtual environment is recommended).

## Install dependencies
Open the PyCharm terminal and run:

```bash
python -m venv .venv
```

Windows PowerShell:
```powershell
.venv\Scripts\Activate.ps1
```

Then:
```bash
python -m pip install -r requirements.txt
```

## Run the starter website
```bash
python app.py
```

Open `http://127.0.0.1:5000` in your browser.

This is only the initial scaffold. Database models, customer booking, employee access,
admin dashboard, payments and production security will be implemented in later steps.
Do not use the development server or the example secret key in production.
