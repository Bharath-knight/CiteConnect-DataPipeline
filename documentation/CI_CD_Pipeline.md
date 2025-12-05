# CI/CD Pipeline Documentation

## Overview

The CiteConnect data pipeline uses automated CI/CD to ensure code quality, validate components, and maintain data integrity. The CI/CD pipeline runs automatically on every push and pull request.

## CI/CD Components

### 1. GitHub Actions Workflow

**Location:** `.github/workflows/data-pipeline-ci.yml`

**Triggers:**
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop`
- Manual workflow dispatch

**Jobs:**

1. **Code Quality Checks**
   - Black code formatting validation
   - isort import sorting validation
   - flake8 linting

2. **Unit Tests**
   - Runs all unit tests in `tests/unit/`
   - Generates test coverage reports
   - Uploads test artifacts

3. **Integration Tests**
   - Runs integration tests in `tests/integration/`
   - Validates end-to-end pipeline components

4. **Test Coverage**
   - Generates coverage reports
   - Uploads to Codecov (if configured)
   - Maintains coverage artifacts

5. **Airflow DAG Validation**
   - Validates DAG syntax
   - Checks for import errors
   - Ensures DAGs are deployable

6. **Pipeline Validation** (Manual)
   - Comprehensive pipeline component validation
   - Module import checks
   - Component functionality tests

8. **Docker Build** (Main branch only)
   - Builds Docker image for deployment
   - Tags with commit SHA and `latest`

9. **Notifications**
   - Sends success/failure notifications
   - Can be extended with email/Slack integration

### 2. Cloud Build (GCP Alternative)

**Location:** `cloudbuild.yaml`

**Usage:**
```bash
# Submit build to Cloud Build
gcloud builds submit --config cloudbuild.yaml

# Trigger from Cloud Build UI
# Or set up automatic triggers on repository push
```

**Features:**
- GCP-native CI/CD
- Automatic Docker image building and pushing
- Integration with GCP services
- Can trigger Airflow DAG deployments

## Validation Scripts

### 1. `scripts/validate_dags.py`

Validates Airflow DAGs for syntax and import errors.

**Usage:**
```bash
python scripts/validate_dags.py
```

**What it checks:**
- DAG file syntax
- Import dependencies
- DAG object definition
- Python syntax errors

### 2. `scripts/validate_pipeline.py`

Comprehensive pipeline validation.

**Usage:**
```bash
python scripts/validate_pipeline.py
```

**What it checks:**
- Module imports
- Data acquisition components
- Preprocessing components
- Embedding components
- Schema validation
- Airflow DAG loading
- Critical test execution

## Running CI/CD Locally

### Prerequisites

```bash
# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Install CI/CD tools
pip install flake8 black isort mypy
```

### Run Individual Checks

```bash
# Code quality
black --check src/ dags/ tests/
isort --check-only src/ dags/ tests/
flake8 src/ dags/ tests/

# Tests
pytest tests/unit/ -v
pytest tests/integration/ -v
pytest tests/ --cov=src --cov-report=html

# Validations
python scripts/validate_dags.py
python scripts/validate_pipeline.py
```

### Run Full CI Pipeline Locally

```bash
# Using act (GitHub Actions local runner)
act -j unit-tests
act -j validate-dags

# Or manually run all checks
./scripts/run_ci_checks.sh  # (if created)
```

## CI/CD Workflow

### Automatic Triggers

1. **On Push to Main/Develop:**
   ```
   Push → Code Quality → Unit Tests → Integration Tests → 
   Coverage → DAG Validation → DVC Validation → Docker Build → Notify
   ```

2. **On Pull Request:**
   ```
   PR → Code Quality → Unit Tests → Integration Tests → 
   Coverage → DAG Validation → DVC Validation → Notify
   ```

3. **Manual Workflow Dispatch:**
   ```
   Manual Trigger → All checks + Full Pipeline Validation
   ```

### Workflow Status

Check workflow status:
- GitHub Actions: `https://github.com/YOUR_REPO/actions`
- Cloud Build: `https://console.cloud.google.com/cloud-build`

## Deployment Integration

### Option 1: GitHub Actions → Airflow

The CI/CD pipeline can be extended to automatically deploy to Airflow:

```yaml
# Add to .github/workflows/data-pipeline-ci.yml
deploy-airflow:
  needs: [unit-tests, validate-dags]
  if: github.ref == 'refs/heads/main'
  steps:
    - name: Deploy to Airflow
      run: |
        # Deploy DAGs to Airflow instance
        # Update Airflow configuration
        # Restart Airflow services
```

### Option 2: Cloud Build → Cloud Composer

Deploy to Google Cloud Composer (managed Airflow):

```yaml
# Add to cloudbuild.yaml
- name: 'gcr.io/cloud-builders/gcloud'
  args:
    - 'composer'
    - 'environments'
    - 'update'
    - 'ENVIRONMENT_NAME'
    - '--location=LOCATION'
    - '--update-dags'
```

## Monitoring and Notifications

### Current Notifications

- GitHub Actions: Built-in status checks
- Cloud Build: Build status in console

### Extending Notifications

**Email Notifications:**
```yaml
# Add to workflow
- name: Send Email
  uses: dawidd6/action-send-mail@v3
  with:
    to: team@example.com
    subject: CI/CD Status
    body: ${{ job.status }}
```

**Slack Notifications:**
```yaml
# Add to workflow
- name: Slack Notification
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

## Troubleshooting

### Common Issues

1. **Tests Failing:**
   - Check test logs in GitHub Actions
   - Run tests locally: `pytest tests/ -v`
   - Verify dependencies: `pip install -r requirements-dev.txt`

2. **DAG Validation Failing:**
   - Run locally: `python scripts/validate_dags.py`
   - Check for missing imports
   - Verify Airflow version compatibility

3. **DVC Validation Warnings:**
   - DVC warnings are non-critical
   - Ensure `.dvc` files are committed
   - Check DVC remote configuration

4. **Docker Build Failing:**
   - Check Dockerfile syntax
   - Verify base image availability
   - Check build context

### Debugging CI/CD

```bash
# Run validation scripts locally
python scripts/validate_dags.py
python scripts/validate_dvc.py
python scripts/validate_pipeline.py

# Check GitHub Actions logs
# Navigate to: https://github.com/YOUR_REPO/actions

# Check Cloud Build logs
gcloud builds log BUILD_ID
```

## Best Practices

1. **Always run tests locally before pushing**
2. **Keep test coverage above 80%**
3. **Validate DAGs before committing**
4. **Use feature branches for development**
5. **Review CI/CD status before merging PRs**
6. **Monitor build times and optimize slow steps**

## Future Enhancements

- [ ] Automated Airflow DAG deployment
- [ ] Integration with model registry
- [ ] Automated data pipeline triggering
- [ ] Performance benchmarking
- [ ] Security scanning
- [ ] Dependency vulnerability checks

