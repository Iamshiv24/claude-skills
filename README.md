# Claude Commands - Feature Development Workflow

This directory contains custom Claude commands for implementing features in the Spreetail Listing Optimizer Django project.

## Project Structure

```
spreetail/
├── .claude/commands/              # THIS DIRECTORY - Command definitions
├── spreetail-listing-optimizer/   # Django Project (WRITE HERE, GIT HERE)
│   ├── feature-specification.md   # Feature specs
│   ├── tests/                     # All tests
│   └── ...
└── spreetail-listing-optimizer-streamlit/  # Reference ONLY (READ, NO GIT)
    └── ...
```

## Important Rules

| Directory | Read | Write | Git |
|-----------|------|-------|-----|
| `spreetail-listing-optimizer/` | ✅ Yes | ✅ Yes | ✅ Yes |
| `spreetail-listing-optimizer-streamlit/` | ✅ Yes | ❌ NO | ❌ NO |

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                    FEATURE DEVELOPMENT WORKFLOW                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  /git-pre <feature-slug>                                            │
│      │   (in spreetail-listing-optimizer/)                          │
│      ├── Checkout dev branch                                        │
│      ├── Pull latest changes                                        │
│      └── Create feature branch                                      │
│      │                                                               │
│      ▼                                                               │
│  /new-feature <feature-slug>                                        │
│      │                                                               │
│      ├── Read feature-specification.md                              │
│      ├── Reference streamlit app (READ ONLY)                        │
│      └── Create detailed spec in docs/features/                     │
│      │                                                               │
│      ▼                                                               │
│  /plan <feature-slug>                                               │
│      │                                                               │
│      ├── Read feature spec from docs/features/                      │
│      ├── Analyze Streamlit reference implementation                 │
│      ├── Design architecture and code patterns                      │
│      └── Create implementation plan in docs/plans/                  │
│      │                                                               │
│      ▼                                                               │
│  /execute <feature-slug>                                            │
│      │   (write in spreetail-listing-optimizer/ ONLY)               │
│      ├── Read plan from docs/plans/ (implementation guide)          │
│      ├── For each sub-feature:                                      │
│      │   ├── Implement code following plan patterns                 │
│      │   ├── Write tests                                            │
│      │   └── Mark sub-feature [x] complete                          │
│      └── Repeat until all sub-features done                         │
│      │                                                               │
│      ▼                                                               │
│  /tests <feature-slug>                                              │
│      │   (in spreetail-listing-optimizer/)                          │
│      ├── Run ALL tests (unit, integration, playwright)              │
│      ├── If fail: fix code → re-run                                 │
│      ├── Update docs/features/<slug>.md with test results           │
│      └── Update tests/TEST_TRACKING.md                              │
│      │                                                               │
│      ▼                                                               │
│  /checklist <feature-slug>                                          │
│      │   (verification step)                                         │
│      ├── Verify feature-specification.md updated                    │
│      ├── Verify docs/features/<slug>.md updated                     │
│      ├── Verify tests/TEST_TRACKING.md updated                      │
│      └── Auto-fix any missing updates                               │
│      │                                                               │
│      ▼                                                               │
│  /git-post <feature-slug>                                           │
│      │   (in spreetail-listing-optimizer/ ONLY)                     │
│      ├── Verify all tests pass                                      │
│      ├── Verify all sub-features complete                           │
│      ├── Commit with detailed message                               │
│      └── Push to feature branch                                     │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

## Commands Summary

| Command | Purpose | Git Operations |
|---------|---------|----------------|
| `/git-pre <slug>` | Setup feature branch | In `spreetail-listing-optimizer/` |
| `/new-feature <slug>` | Create detailed spec in docs/features/ | None |
| `/plan <slug>` | Create implementation plan in docs/plans/ | None |
| `/execute <slug>` | Implement using plan + mark complete | None |
| `/tests <slug>` | Run tests, update tracking docs | None |
| `/checklist <slug>` | Verify all docs updated | None |
| `/git-post <slug>` | Commit & push | In `spreetail-listing-optimizer/` |
| `/pr-review <slug>` | Create PR, address reviews | In `spreetail-listing-optimizer/` |
| `/full-workflow <slug>` | Run all steps automatically | In `spreetail-listing-optimizer/` |

## Feature Slug Mapping

| Feature # | Feature Name | Slug |
|-----------|--------------|------|
| 1 | Django Project Setup & Configuration | `project-setup` |
| 2 | User Authentication & Authorization | `authentication` |
| 3 | Product Data Management | `product-management` |
| 4 | Optimization Templates & Versioning | `templates-versioning` |
| 5 | Prompt Templates & Versioning | `prompts-versioning` |
| 6 | Restricted Words Management | `restricted-words` |
| 7 | Optimizer Engine (Core) | `optimizer-engine` |
| 8 | Brand Optimizer Generator | `brand-generator` |
| 9 | Optimization Jobs & Processing | `optimization-jobs` |
| 10 | LQS Scoring System | `lqs-scoring` |
| 11 | Amazon Copy Grading | `copy-grading` |
| 12 | Excel Report Generation | `excel-reports` |
| 13 | Copy Review Workflow | `copy-review` |
| 14 | Auto-Save & Crash Recovery | `auto-save-recovery` |
| 15 | Process Tracking & Monitoring | `process-tracking` |
| 16 | Execution Tracing & Audit | `execution-tracing` |
| 17 | Quality Examples & Feedback | `quality-examples` |
| 18 | Analysis History & Saved Runs | `analysis-history` |
| 19 | Web UI - SaaS Dashboard & Layout | `ui-dashboard` |
| 20 | Web UI - File Upload Wizard | `ui-file-upload` |
| 21 | Web UI - Optimization Progress | `ui-optimization-progress` |
| 22 | Web UI - Results & Export | `ui-results-export` |
| 23 | Web UI - Template Management | `ui-template-management` |
| 24 | Web UI - Review Workflow | `ui-review-workflow` |
| 25 | API Documentation & Testing | `api-documentation` |
| 26 | Web UI - Settings & System Configuration | `ui-settings` |

## Test Structure

```
spreetail-listing-optimizer/
└── tests/
    ├── unit/                    # Unit tests
    │   ├── test_models.py
    │   ├── test_services.py
    │   └── test_utils.py
    ├── integration/             # Integration tests
    │   ├── test_api_endpoints.py
    │   └── test_celery_tasks.py
    ├── e2e/                     # Playwright E2E tests
    │   ├── test_login_flow.py
    │   └── test_upload_wizard.py
    ├── conftest.py              # Pytest fixtures
    └── TEST_TRACKING.md         # Test tracking document
```

## Critical Reminders

⚠️ **NEVER modify** `spreetail-listing-optimizer-streamlit/` - It's reference only!

⚠️ **NEVER run git commands** in `spreetail-listing-optimizer-streamlit/`

⚠️ **ALL code changes** go in `spreetail-listing-optimizer/`

⚠️ **ALL git commands** run in `spreetail-listing-optimizer/`
