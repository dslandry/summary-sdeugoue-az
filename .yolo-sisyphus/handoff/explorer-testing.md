# Gruinard Project - Testing Strategy Analysis

## Packages & Structure

The project has 6 source packages under `src/`:
- **AWS_Gruinard** — Main backend (Python, Lambda handlers)
- **AWS_Gruinard_Client** — Python client library
- **AWS_GruinardCDK** — CDK infrastructure (TypeScript)
- **AWS_Gruinard_Frontend** — React frontend (TypeScript)
- **AWS_Gruinard_SandboxCDK** — Sandbox CDK infrastructure
- **AWS_GruinardTests** — Integration/canary tests (Python)

## Frameworks

| Package | Framework | Runner | Language |
|---------|-----------|--------|----------|
| AWS_Gruinard | pytest + pytest-cov | brazilpython_pytest | Python |
| AWS_Gruinard_Client | pytest + pytest-cov | brazilpython_pytest | Python |
| AWS_GruinardTests | pytest + Hydra Test Platform | brazilpython_pytest | Python |
| AWS_Gruinard_Frontend | Jest + @testing-library/react | jest | TypeScript |
| AWS_GruinardCDK | None found (project-level) | — | TypeScript |
| AWS_Gruinard_SandboxCDK | None found | — | — |

## Test Types

### 1. Unit Tests (AWS_Gruinard — `src/AWS_Gruinard/test/`)
- **12 test files**, ~73 test functions total
- Coverage: Lambda handlers (analysis, metadata, URL, AMI creation, sandbox CRUD, AL4), auth, BRASS integration
- **Patterns**: `monkeypatch` for env vars, `unittest.mock.patch` for AWS service mocking, `pytest.fixture` for setup, `pytest.mark.parametrize` for data-driven tests
- **Coverage config**: Branch coverage enabled, HTML+XML+terminal reports, omits `utils.py`
- **Static analysis**: mypy + flake8 enforced at build time
- **Formatting**: black + isort enforced

### 2. Canary/Integration Tests (AWS_GruinardTests — `src/AWS_GruinardTests/src/aws_gruinard_tests/`)
- **1 main test file**: `test_invoke_function.py` with **17 canary-marked tests**
- All tests marked `@pytest.mark.canary`
- Tests real API endpoints (beta/gamma/prod) via `requests` + AWS SigV4 auth
- **conftest.py** provides session-scoped fixtures: `api_host`, `region`, `lambda_client`, `auth`
- Uses `amzn_hydra_test_platform_pytest` and `amzn_hydra_test_platform_core` for test orchestration
- Tests cover: upload URLs, download URLs, auth enforcement (403 on no-auth), Lambda invocation
- Stage-aware: configurable via `STAGE` env var (beta/gamma/prod)

### 3. Client Unit Tests (AWS_Gruinard_Client — `src/AWS_Gruinard_Client/test/`)
- **Minimal**: 1 file with placeholder `xfail` test + import test
- Coverage configured but no real tests written yet

### 4. Frontend Tests (AWS_Gruinard_Frontend)
- **Framework**: Jest 29 + @testing-library/react + @testing-library/jest-dom + @testing-library/user-event
- **Config**: `--passWithNoTests` flag (no tests currently required)
- **No project test files found** outside node_modules
- Coverage script available: `npm run test:coverage`

## Test Utilities & Fixtures

| File | Purpose |
|------|---------|
| `AWS_GruinardTests/src/aws_gruinard_tests/conftest.py` | Session fixtures: API host, region, Lambda client, AWS SigV4 auth |
| `AWS_GruinardTests/configuration/aws_lambda/handlers.py` | Lambda handler config for Hydra test platform |
| `AWS_Gruinard/test/test_handler_analysis.py` (inline fixtures) | `mock_os_environ` fixture using monkeypatch |

## Quality Gates

- **pytest-cov**: Coverage reports (HTML, XML, terminal) for AWS_Gruinard and AWS_Gruinard_Client
- **mypy**: Static type checking enabled for AWS_Gruinard and AWS_Gruinard_Client
- **flake8**: Linting enforced on src + test directories
- **black + isort**: Code formatting enforced
- **Coverage threshold**: Commented out (`--cov-fail-under 50`) — not enforced

## Key Observations

1. **Strong unit test coverage** for the main backend package (12 files, 73 tests covering all handlers)
2. **Canary tests** run against live environments via Hydra Test Platform — proper integration testing
3. **Frontend has zero tests** despite Jest infrastructure being set up
4. **Client library has no real tests** — only a placeholder
5. **CDK packages have no project-level tests** (only dependency tests in node_modules)
6. **No e2e browser tests** (no Cypress, Playwright, or Selenium found)
7. **Mocking is pervasive** in unit tests — all 12 test files use mock/patch/monkeypatch
