# DevOps TP – Application CI/CD

## Project Overview

This project demonstrates the implementation of a DevOps workflow for a Python application. It integrates automated testing, code quality checks, and security scanning using GitHub Actions.

## CI Pipeline Status

![CI Pipeline](https://github.com/haanae5/devops-tp-equipe1/actions/workflows/ci.yml/badge.svg?branch=develop)

## CI Pipeline Architecture

The pipeline is automatically executed through GitHub Actions. It contains two main jobs:

```mermaid
flowchart TD
    A[Push or Pull Request] --> B[GitHub Actions]
    B --> C[Quality Job]
    B --> D[Security Job]

    C --> E[Ruff]
    C --> F[Pytest + Coverage]
    C --> G[Bandit]
    C --> H[pip-audit]

    D --> I[Gitleaks]
    D --> J[Trivy]

    E --> K[Pipeline Result]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

## Pipeline Jobs

### 1. Quality Job

This job checks the quality and reliability of the application.

| Tool | Role |
|---|---|
| Ruff | Detects code quality issues and style errors. |
| Pytest | Runs automated tests with a minimum coverage of 70%. |
| Bandit | Detects potential security issues in Python code. |
| pip-audit | Checks Python dependencies for known vulnerabilities. |

### 2. Security Job

This job scans the repository for security risks.

| Tool | Role |
|---|---|
| Gitleaks | Detects exposed secrets and sensitive information. |
| Trivy | Scans the filesystem for HIGH and CRITICAL vulnerabilities. |

## Pipeline Execution

The pipeline runs automatically on the configured GitHub events. If a quality or security check fails, the corresponding job reports an error, helping prevent problematic changes from being integrated into the `develop` branch.

## Team Contribution

This project is developed collaboratively, with responsibilities divided between application development, infrastructure, CI/CD and security, and deployment.