<div align="center">

# Student Performance Enhancement System

**A full-stack academic analytics platform for tracking student progress and supporting data-informed improvement.**

[![React](https://img.shields.io/badge/Frontend-React-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
[![Flask](https://img.shields.io/badge/Backend-Flask-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-Not%20specified-lightgrey)](#license)

</div>

---

## Overview

The **Student Performance Enhancement System** is a web application that brings student records, academic marks, attendance, and improvement recommendations into one place.

It is designed around two roles:

- **Administrator:** manages student records, creates student accounts, records marks and attendance, reviews performance, and generates reports.
- **Student:** views their own academic profile, marks, attendance, and improvement recommendations.

The project demonstrates a complete frontend-to-backend workflow using React, Flask, JWT authentication, and MySQL.

> **Portfolio / demonstration project:** use synthetic or anonymised records in public demos. Do not upload real student personal information to a public repository or demo environment.

## Live application

- **Frontend:** [Open the deployed application](https://student-performance-system-olive.vercel.app)
- **Backend API:** [Open the backend service](https://student-performance-system-tbpa.onrender.com)

The availability of hosted services may vary. The repository's local setup instructions are provided below.

## Key features

| Module | Capabilities |
| --- | --- |
| Authentication | JWT-based login, protected routes, role-based access, password change |
| Student management | Student directory, student profiles, administrator-managed records |
| Marks | Record and update marks, view subject-wise performance |
| Attendance | Record attendance and identify subjects below the configured threshold |
| Performance analysis | Calculate averages, identify weak subjects, and estimate academic risk using configurable rules |
| Recommendations | Generate structured study and attendance improvement suggestions |
| Dashboard | View aggregate academic statistics and charts |
| Reports | Generate downloadable PDF student reports |

## Screenshots

Add screenshots of your own running application here to make the repository easier to evaluate.

Suggested screenshots:
- Login page
- Administrator dashboard
- Student list and student profile
- Marks and attendance pages
- Recommendations page
- PDF report preview

For example, create a `screenshots/` folder and embed images with:

```md
![Administrator dashboard](screenshots/admin-dashboard.png)
```

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React, React Router, Axios |
| Charts | Chart.js |
| Backend | Python, Flask |
| Authentication | Flask-JWT-Extended |
| ORM | Flask-SQLAlchemy |
| Database | MySQL, PyMySQL |
| API access | Flask-CORS |
| PDF reports | ReportLab |
| Deployment | Vercel (frontend), Render (backend) |

## Architecture

```text
React frontend
     |
     | HTTPS / JSON API requests
     | JWT in Authorization header
     v
Flask REST API
     |
     +---- Authentication and role checks
     +---- Student management
     +---- Marks and attendance
     +---- Performance analysis
     +---- Recommendations and reports
     |
     v
SQLAlchemy ORM
     |
     v
MySQL database
```

## Repository structure

```text
student-performance-system/
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── extensions.py
│   ├── requirements.txt
│   ├── seed_db.py
│   ├── models/
│   │   └── models.py
│   ├── routes/
│   │   ├── auth.py
│   │   ├── students.py
│   │   ├── marks.py
│   │   ├── attendance.py
│   │   ├── recommendations.py
│   │   ├── dashboard.py
│   │   └── reports.py
│   └── utils/
│       └── analysis.py
├── database/
│   └── schema.sql
└── frontend/
    ├── public/
    ├── package.json
    └── src/
        ├── components/
        ├── pages/
        └── utils/
```

## Getting started

### Prerequisites

Install the following before running the project:

- Python 3.10 or later
- Node.js 18 or later
- npm 9 or later
- MySQL 8 or a compatible MySQL database

### 1. Clone the repository

```bash
git clone https://github.com/Ak-Siva/student-performance-system.git
cd student-performance-system
```

### 2. Create the database

Create a MySQL database:

```sql
CREATE DATABASE student_performance;
```

### 3. Configure and run the backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment.

**Windows PowerShell**
```powershell
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source venv/bin/activate
```

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Set your local environment variables. Example for Windows PowerShell:

```powershell
$env:DATABASE_URL="mysql+pymysql://YOUR_USER:YOUR_PASSWORD@localhost:3306/student_performance"
$env:JWT_SECRET_KEY="REPLACE_WITH_A_LONG_RANDOM_SECRET"
$env:SECRET_KEY="REPLACE_WITH_ANOTHER_RANDOM_SECRET"
$env:FLASK_DEBUG="1"
```

Use your own database username and password. Do not commit real credentials.

Initialise the database tables and optional demonstration data according to the seeder's current behaviour:

```bash
python seed_db.py
```

Start the backend:

```bash
python app.py
```

The local API is expected at `http://localhost:5000`.

### 4. Configure and run the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
```

Create a `.env.local` file inside `frontend/`:

```dotenv
REACT_APP_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm start
```

The local React application is expected at `http://localhost:3000`.

## Environment configuration

Configure deployment secrets in the hosting provider's environment-variable settings. Never store production credentials in source files.

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | SQLAlchemy connection URL for the MySQL database |
| `JWT_SECRET_KEY` | Secret used to sign JWT access tokens |
| `SECRET_KEY` | Flask application secret |
| `FLASK_DEBUG` | Debug setting; keep disabled in production |
| `REACT_APP_API_URL` | Frontend API base URL, including the `/api` suffix |

Example production frontend value:

```dotenv
REACT_APP_API_URL=https://YOUR-BACKEND-HOST/api
```

## API overview

All backend endpoints are grouped under the `/api` prefix.

| Area | Method | Endpoint | Purpose |
| --- | --- | --- | --- |
| Authentication | POST | `/api/auth/login` | Authenticate and receive a JWT |
| Authentication | GET | `/api/auth/me` | Get the current authenticated user |
| Authentication | POST | `/api/auth/register` | Create an account (administrator only) |
| Authentication | POST | `/api/auth/change-password` | Change the current user's password |
| Students | GET | `/api/students` | List students |
| Students | GET | `/api/students/:roll_no` | View a student profile |
| Students | POST | `/api/students` | Add a student |
| Marks | GET | `/api/marks/:roll_no` | View student marks |
| Marks | POST | `/api/marks` | Add a mark |
| Attendance | GET | `/api/attendance/:roll_no` | View attendance |
| Attendance | POST | `/api/attendance` | Add an attendance record |
| Recommendations | GET | `/api/recommendations/:roll_no` | View saved recommendations |
| Recommendations | POST | `/api/recommendations/generate/:roll_no` | Generate recommendations |
| Dashboard | GET | `/api/dashboard/stats` | Retrieve dashboard statistics |
| Reports | GET | `/api/reports/:roll_no/pdf` | Generate a PDF report |

Protected endpoints require:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

For exact request fields, validation rules, and response formats, refer to the corresponding files in `backend/routes/`.

## Performance analysis

The analysis logic is located in `backend/utils/analysis.py`.

The current rule-based analysis includes:

- Average marks and attendance calculations
- Identification of subjects below the configured marks threshold
- Identification of subjects below the attendance threshold
- A weighted academic risk score
- Study and attendance improvement suggestions

Default thresholds:

| Setting | Default |
| --- | ---: |
| Weak subject marks | Below 50 |
| Low attendance | Below 75% |
| At-risk average | Below 50 |

These are configurable rules, not a trained or independently validated machine-learning model. Recommendations should be reviewed by an educator before being used for decisions about a student.

## Security and responsible use

- Keep database credentials and secret keys in environment variables.
- Never commit `.env` files, passwords, tokens, or private student records.
- Use strong, unique secrets for deployed environments.
- Disable Flask debug mode in production.
- Restrict CORS to the frontend domains that need API access.
- Change or remove demonstration credentials before deploying a shared instance.
- Review database seeding scripts carefully before running them against any database containing important records.
- Apply appropriate privacy, access-control, backup, and security reviews before any real institutional use.

## Deployment

The project is structured for separate frontend and backend hosting.

**Frontend**
1. Import the repository into your frontend hosting provider.
2. Set the frontend project root to `frontend`.
3. Configure `REACT_APP_API_URL` with the deployed backend API URL.
4. Build using `npm run build`.

**Backend**
1. Configure the backend service with `backend` as its working directory.
2. Install dependencies from `requirements.txt`.
3. Configure `DATABASE_URL`, `JWT_SECRET_KEY`, and `SECRET_KEY` in the service environment.
4. Use a production WSGI server such as Gunicorn.

Example start command when the service root is `backend`:

```bash
gunicorn app:app
```

Confirm the actual build and start commands against the current hosting configuration before redeploying.

## Roadmap

- [ ] Add automated backend API tests
- [ ] Add frontend component and workflow tests
- [ ] Add CI checks for linting and build validation
- [ ] Add database migration management
- [ ] Improve audit logging and administrator activity history
- [ ] Add pagination and filtering for larger student datasets
- [ ] Add accessible UI and form-validation improvements
- [ ] Add documented API examples and sample screenshots

## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make a focused change.
4. Test the affected frontend or backend functionality.
5. Submit a pull request with a clear description and testing notes.

## License

No license is currently specified in this repository. Until a license is added, reuse and redistribution permissions are not explicitly granted.
