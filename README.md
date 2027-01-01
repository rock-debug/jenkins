# Practical 4 — Jenkins + GitHub Webhook + Bandit + Docker
Pipeline: GitHub push → webhook → Jenkins → checkout → Bandit scan → Docker build.

## Prerequisites (Windows 11)
Install Git for Windows, Python 3 (`py` command), Docker Desktop, and Jenkins. Open Jenkins at http://localhost:8080. Install/enable Jenkins plugins: Git, Pipeline, GitHub and GitHub Integration if available. Ensure the Jenkins agent/service account can run `git`, `py` and `docker`; restart Jenkins after PATH changes.

## GitHub repository
Create a GitHub repository and push all files in this folder to its root. Do not commit secrets.

## Jenkins job
New Item → Pipeline. Select “Pipeline script from SCM”, SCM Git, enter your repository HTTPS URL, branch `*/main` (adjust if needed), script path `Jenkinsfile`. Under Build Triggers, check “GitHub hook trigger for GITScm polling”. Save.

## Webhook for local Jenkins
GitHub cannot call localhost. Run `ngrok http 8080` in a separate PowerShell window. In GitHub → repository Settings → Webhooks → Add webhook, use `https://YOUR-NGROK-DOMAIN.ngrok-free.app/github-webhook/`, content type `application/json`, and “Just the push event”. Keep ngrok running. Do not expose Jenkins without access controls. Push a commit and inspect GitHub webhook Recent Deliveries and Jenkins build history.

## Local test
```powershell
py -m pip install -r requirements.txt
py -m pip install bandit
py -m bandit -c bandit.yaml -r . -x .venv,venv
docker build -t jenkins-bandit-demo .
```

The Jenkinsfile archives `bandit-report.json` and builds the Docker image only if Bandit passes. If the scan fails, inspect the report and fix findings. Troubleshoot missing `py`/`docker` by checking PATH and service-account access. Stop ngrok with Ctrl+C.
