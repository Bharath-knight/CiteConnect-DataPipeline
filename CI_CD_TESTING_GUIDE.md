# CI/CD Testing Guide - Step by Step

## ✅ What We've Created

1. **GitHub Actions Workflow** (`.github/workflows/data-pipeline-ci.yml`)
   - Automated testing on every push/PR
   - Code quality checks
   - Unit & integration tests
   - DAG validation
   - Docker build

2. **Validation Scripts**
   - `scripts/validate_dags.py` - Validates Airflow DAGs
   - `scripts/validate_pipeline.py` - Validates all pipeline components

3. **Cloud Build Config** (`cloudbuild.yaml`) - Alternative for GCP

## 🧪 Step-by-Step Testing

### Step 1: Test Validation Scripts Locally

**On Windows:**
```powershell
# Navigate to project
cd "c:\Vichu\Mlops project - NEU\CiteConnect-DataPipeline"

# Test DAG validation
python scripts\validate_dags.py

# Test pipeline validation
python scripts\validate_pipeline.py
```

**Expected Output:**
- ✅ DAG validation: Should pass (may warn about Airflow not installed - that's okay)
- ✅ Pipeline validation: Should pass (may warn about TensorFlow - that's okay)

### Step 2: Verify Files Are in Place

```powershell
# Check GitHub Actions workflow exists
Test-Path .github\workflows\data-pipeline-ci.yml

# Check validation scripts exist
Test-Path scripts\validate_dags.py
Test-Path scripts\validate_pipeline.py
```

### Step 3: Commit and Push to GitHub

```powershell
# Add all new files
git add .github\workflows\data-pipeline-ci.yml
git add scripts\validate_dags.py
git add scripts\validate_pipeline.py
git add cloudbuild.yaml
git add documentation\CI_CD_Pipeline.md
git add CI_CD_TESTING_GUIDE.md

# Commit
git commit -m "Add CI/CD pipeline for data pipeline validation"

# Push to trigger CI
git push origin main
```

### Step 4: Check GitHub Actions

1. Go to your GitHub repository
2. Click on "Actions" tab
3. You should see "Data Pipeline CI/CD" workflow running
4. Click on it to see the progress

**Expected Jobs:**
- ✅ Code Quality Checks
- ✅ Unit Tests
- ✅ Integration Tests
- ✅ Test Coverage
- ✅ Validate Airflow DAGs
- ✅ Build Docker Image (on main branch)

### Step 5: Verify Results

**Success Indicators:**
- All jobs show green checkmarks ✅
- No failed steps
- Tests pass
- DAG validation passes

**If Something Fails:**
- Click on the failed job to see logs
- Check the error message
- Most common issues:
  - Missing dependencies (will be installed in CI)
  - Test failures (check test logs)
  - DAG import errors (may need Airflow installed in CI)

## 📋 What Gets Tested in CI

### Automatic Checks:
1. **Code Quality** - Black, isort, flake8 (non-blocking)
2. **Unit Tests** - All tests in `tests/unit/`
3. **Integration Tests** - Tests in `tests/integration/`
4. **Test Coverage** - Coverage reports generated
5. **DAG Validation** - Airflow DAGs syntax checked
6. **Docker Build** - Docker image built (main branch only)

### Manual Trigger:
- Full pipeline validation (workflow_dispatch)

## 🔧 Troubleshooting

### Local Validation Fails

**Issue:** "No module named 'airflow'"
- **Solution:** This is expected locally. CI will have Airflow installed.

**Issue:** "TensorFlow DLL error"
- **Solution:** This is expected on Windows. CI uses Linux where it works.

**Issue:** "pytest not found"
- **Solution:** Install: `pip install -r requirements-dev.txt`

### CI Fails

**Issue:** Tests failing in CI
- Check test logs in GitHub Actions
- Run tests locally: `pytest tests/ -v`

**Issue:** DAG validation fails
- Check DAG syntax
- Verify imports are correct
- Check Airflow version compatibility

**Issue:** Docker build fails
- Check Dockerfile syntax
- Verify base image exists
- Check build context

## ✅ Success Criteria

Your CI/CD is working if:
1. ✅ Validation scripts run locally without errors
2. ✅ GitHub Actions workflow triggers on push
3. ✅ All jobs complete successfully
4. ✅ Tests pass
5. ✅ DAG validation passes

## 🚀 Next Steps

Once CI/CD is working:
1. Monitor workflow runs
2. Fix any failing tests
3. Add more tests as needed
4. Extend with deployment automation (optional)

## 📝 Notes

- **Warnings are OK:** Scripts are lenient and will warn but not fail on missing optional dependencies
- **CI Environment:** GitHub Actions will have all dependencies installed
- **Local vs CI:** Some things work differently locally vs CI (that's expected)

