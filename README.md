
# Frauderio Nexus

Frauderio Nexus is a machine learning project for detecting suspicious financial transactions and investigating why they were flagged.

A payment can look normal on its own but unusual in context: the amount might be much higher than the account's usual spending, the device might be new, or several accounts might share the same device. The project combines these signals into a risk score and gives an analyst a way to review the transaction, inspect related activity and record a decision.

It uses synthetic data for training and demonstration. The results are useful for comparing the models, but they do not establish how well the system would perform on real banking data.

## How it works

When a transaction is recorded, the backend builds features from the account's history and the information available at that time. These include spending patterns, recent transaction frequency, device and location changes, and security events such as failed OTP attempts.

The scoring pipeline uses:

- **LightGBM** to classify transactions using their amount and account context.
- **Isolation Forest** to identify unusual behaviour relative to the account.
- **A second LightGBM model** to score network features, including shared devices and receiver activity.
- **A Hidden Markov Model and temporal classifier** to use recent security-event patterns.

A logistic stacking model combines the outputs, followed by calibration. The application displays the result as a score from 0 to 1000. Higher-risk transactions enter the alert queue for review.

SHAP explanations show which features influenced the transaction classifier. They explain that individual model, rather than the final combined score. The sequence model currently uses event sequences reconstructed from counts, so it does not capture every possible ordering of events.

Evaluation results are stored in `model_artifacts/metrics.json` and displayed on the Models page. Training, stacking, calibration and evaluation use separate data partitions.

## Using the application

You can record transactions with new or saved accounts, merchants and devices. Each account has its own transaction history. From a flagged transaction, you can inspect its score and explanation, explore account connections, open an investigation and add notes or feedback.

The network view shows connections worth investigating. A shared device or merchant is not, by itself, proof of fraud. The application records review decisions; it does not move money or block real payments.

Each organisation has a separate workspace. A new user can create an organisation or join an existing one with an invitation.

| Role | Access |
|---|---|
| Analyst | Investigate assigned accounts and cases, review alerts, and add notes and feedback. |
| Supervisor | Review the organisation's records, assign work, close cases, export transactions and run monitoring checks. |
| Admin | Supervisor access, plus member invitations, role management and risk settings. |

Choose Admin when setting up a new organisation. That role applies only to the new workspace. To join another organisation, use the email and role specified in its invitation. Invitations expire after seven days and can be used once. Each email belongs to one workspace in this version.

## Stack

- **ML and analysis:** Python, scikit-learn, LightGBM, hmmlearn and NetworkX
- **Backend:** FastAPI, SQLAlchemy and Alembic
- **Frontend:** React, TypeScript and Vite, with Plotly charts and Cytoscape graphs
- **Database:** SQLite for local use, PostgreSQL for deployment

## Run locally

Use Python 3.11 or 3.12 and Node.js 22.12 or later.

On Windows, open a terminal in the project folder containing `manage.py` and run:

```powershell
.\start.bat
```

The script installs Python dependencies, runs database migrations, trains the demonstration model if it is missing, and builds the frontend if no build exists. Then open **http://localhost:8000**.

SQLite is used when `DATABASE_URL` is not set. You do not need PostgreSQL for the local demo. On macOS or Linux, use `bash start.sh`.

After changing frontend code, rebuild it explicitly. Run npm commands inside `frontend`, where `package.json` is located:

```powershell
cd frontend
npm ci
npm run build
cd ..
.\start.bat
```

For development, run the backend and frontend in separate terminals after completing the initial setup:

```bash
# Project folder, with the Python virtual environment activated
python -m uvicorn backend.main:app --reload --port 8000
```

```bash
# frontend folder
npm run dev
```

Open **http://localhost:5173** for the development frontend. API documentation is available at **http://localhost:8000/docs**.

## Database and deployment

For PostgreSQL, set `DATABASE_URL` in your environment or a private `.env` file:

```text
DATABASE_URL=postgresql+psycopg://USER:PASSWORD@HOST:5432/DATABASE
```

Use the SSL settings required by your database host. Apply migrations before starting the API:

```bash
python manage.py init
```

The deployment setup uses Vercel for the frontend and Render for the Python API, with PostgreSQL for storage. Vercel's project root is `frontend`; its build command is `npm run build`, and its output directory is `dist`. The rewrite in `frontend/vercel.json` forwards `/api` requests to the backend.

On the backend, set `APP_ORIGIN` to the frontend URL and `COOKIE_SECURE=true` for HTTPS. `ALLOW_REGISTRATION` controls whether new users can register. The trained model must be available on the backend; if it is not included in the deployment, generate it during the build.

For upgrades from the older shared-database version, follow [WORKSPACE_UPDATE.md](WORKSPACE_UPDATE.md). Back up the database first. Old financial records without verified workspace ownership are retained but hidden until their ownership is resolved. The migration has been tested on SQLite; verify it against a backup before applying it to a hosted PostgreSQL database.

## Training and checks

From the project folder, with the Python environment activated:

```bash
python manage.py train --rows 20000
python -m pytest -q
```

Restart the backend after replacing the model files. Only load model files you trust.

To check the frontend and organisation workflow, run these from `frontend`:

```bash
npm run build
npx playwright install chromium
node workspace-check.mjs
```

The browser check uses a temporary database. Python must be on PATH, or the `PYTHON` environment variable must point to your virtual environment's interpreter.

Additional experiments are in `training/experiments.py`: anomaly-model comparisons, hyperparameter tuning, graph embeddings, online anomaly detection and counterfactual explanations. Their dependencies are listed in `requirements-experiments.txt`. These experiments do not automatically replace the model used by the application. The embeddings experiment requires `EXPERIMENT_USER_EMAIL` to identify the workspace member whose graph access it should use.

## Project structure

```text
backend/          API, database models and access controls
frontend/         React interface
fraud_ml/         Model training and prediction
training/         Optional ML experiments
data/             Synthetic data generation
migrations/       Database schema changes
tests/            API, access-control and migration tests
model_artifacts/  Saved model and evaluation results
manage.py         Database setup, training and role management
```
