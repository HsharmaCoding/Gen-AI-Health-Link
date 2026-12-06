# HealthLink -- Setup, Local Development, Docker & GCP Deployment

This guide explains how to set up the HealthLink project locally, run
the frontend and backend, build the Docker image, and deploy the API to
Google Cloud Run using GitHub Actions.

## 1. Create a Virtual Environment

From the project root directory, create a Python virtual environment:

``` powershell
python -m venv .venv
```

## 2. Configure PowerShell Execution Policy (If Required)

If you encounter an authorization or execution-policy error while
activating the virtual environment, run:

``` powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## 3. Activate the Virtual Environment

In PowerShell, run:

``` powershell
.\.venv\Scripts\Activate
```

After activation, the terminal prompt should show `(.venv)`.

## 4. Install Project Dependencies

Make sure `requirements.txt` is present in the project root, then
install the dependencies:

``` powershell
pip install -r requirements.txt
```

## 5. Run the Backend API

Open a terminal in the project root, activate the virtual environment,
and start the backend:

``` powershell
python main.py
```

## 6. Run the Streamlit Frontend

Open a second terminal, navigate to the project root, and activate the
virtual environment:

``` powershell
.\.venv\Scripts\Activate
```

Start the Streamlit UI:

``` powershell
streamlit run ui/streamlit_app.py
```

## 7. Frontend and Backend URLs

The Streamlit frontend communicates with the backend API. The frontend
and backend run at separate URLs.

Local API Swagger documentation:

-   `http://localhost:8000/docs`

## 8. Build and Run with Docker Compose

The project includes these Docker configuration files:

-   `Dockerfile`
-   `docker-compose.yml`

Build the Docker image and start the services:

``` powershell
docker compose up --build
```

Docker Compose uses the configuration in `docker-compose.yml`. The
required environment configuration is read from `.env` as configured by
the Docker files.

You can view the built image and running containers in Docker Desktop.

API documentation:

-   `http://localhost:8000/docs`

## 9. Create an Artifact Registry Repository in Google Cloud

1.  Open the Google Cloud Console.
2.  Navigate to **Artifact Registry**.
3.  Create a repository named `healthlink`.

## 10. Push the Project Code to GitHub

Push the project source code to the GitHub repository.

Do not commit or push the `.env` file. It contains application
credentials and configuration values.

## 11. Configure the Local Streamlit UI to Use the Deployed API

The API is deployed to Google Cloud Run. The Streamlit UI is not
deployed as part of this setup; it runs locally and communicates with
the deployed API.

After deployment:

1.  Copy the generated Cloud Run API URL.
2.  Update the `API_BASE_URL` value used by the local Streamlit
    application.
3.  Set it to the deployed API URL.

Current deployed API URL:

``` text
https://healthlink-451158903429.asia-south1.run.app
```

## 12. Verify the Deployment in Google Cloud Run

1.  Open the Google Cloud Console.
2.  Navigate to **Cloud Run**.
3.  Find the `healthlink` service.
4.  Open the service to view its deployed URL.

Use the Cloud Run URL as the API base URL for the locally running
Streamlit UI.

## 13. Continuous Integration and Continuous Deployment (CI/CD)

The project uses GitHub Actions for CI/CD.

When code changes are pushed to GitHub, the configured GitHub Actions
workflow runs and deploys the updated API to Google Cloud.

## 14. Important CI/CD Files

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `Dockerfile`                        Defines how the application Docker
                                      image is built.

  `docker-compose.yml`                Defines how application services
                                      are configured and run with Docker
                                      Compose.

  `.github/workflows/deploy.yaml`     GitHub Actions workflow used for
                                      deployment.
  -----------------------------------------------------------------------

## 15. Configure GitHub Repository Secrets

The `.env` file should not be pushed to GitHub.

Instead, add the environment variables required by the application as
GitHub repository secrets:

1.  Open the GitHub repository.
2.  Go to **Settings**.
3.  Select **Secrets and variables** → **Actions**.
4.  Under **Repository secrets**, select **New repository secret**.
5.  Create a separate secret for each required environment variable from
    `.env`.
6.  Use the exact variable names expected by the application and
    deployment workflow.

The GitHub Actions workflow should read these repository secrets
securely when building or deploying the application.

> **Security note:** Never commit `.env` or expose API keys in source
> code, screenshots, logs, or public repositories. If a credential has
> been exposed, revoke or rotate it.
