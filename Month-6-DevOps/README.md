# CI Pipeline

This project uses GitHub Actions to implement a Continuous Integration (CI) pipeline. Whenever code is pushed to the GitHub repository, the workflow automatically runs a series of checks to validate the application.

## CI Workflow

The CI pipeline performs the following steps:

1. **Checkout Repository:** Retrieves the latest project code from GitHub.
2. **Setup Python:** Configures the Python environment on the GitHub-hosted runner.
3. **Install Dependencies:** Installs the required Python packages from `requirements.txt`.
4. **Syntax Validation:** Uses `python -m py_compile` to check Python files for syntax errors.
5. **Automated Testing:** Runs `pytest` to verify application behavior through automated tests.
6. **Docker Image Build:** Builds a Docker image to verify that the Dockerfile and build context are configured correctly.

## CI Workflow Diagram

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["GitHub Actions Trigger"]
    B --> C["Checkout Repository"]
    C --> D["Setup Python"]
    D --> E["Install Dependencies"]
    E --> F["Python Syntax Check"]
    F --> G["Run Pytest"]
    G --> H["Build Docker Image"]
    H --> I["CI Pipeline Passed"]
```

## What I Learned

- Understanding Continuous Integration and GitHub Actions.
- Creating workflows using YAML configuration.
- Understanding runners, jobs, steps, and workflow triggers.
- Automating Python syntax validation.
- Writing and executing automated tests using `pytest`.
- Building Docker images as part of a CI workflow.
- Reading GitHub Actions logs to identify errors.
- Troubleshooting syntax, test, and Docker build failures.
- Understanding how automated checks help maintain code quality.

## Troubleshooting Experience

During this project, I intentionally introduced errors in Python code, automated tests, and the Dockerfile. I pushed the changes to GitHub, inspected the GitHub Actions logs, identified the root causes, and fixed the issues.

This helped me understand how to debug CI pipeline failures instead of relying only on successful workflow runs.
