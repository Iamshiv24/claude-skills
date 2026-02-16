# Tests Command

**Usage:** `/tests <feature-slug>`

**Example:** `/tests project-setup`

## Purpose
Run all tests for a feature (unit, integration, playwright), fix any failures, and **mark tests as PASSED** in the detailed spec file. This is a verification step before committing.

## Important Paths
- **Django Project:** `spreetail-listing-optimizer/`
- **Tests Directory:** `spreetail-listing-optimizer/tests/`
- **Detailed Spec (UPDATE HERE):** `spreetail-listing-optimizer/docs/features/<feature-slug>.md`
- **Test Tracking:** `spreetail-listing-optimizer/tests/TEST_TRACKING.md`

## Execution Flow

```
1. Activate virtual environment
2. Run ALL tests for the feature
3. If ANY test fails:
   a. Identify failing test(s)
   b. Analyze failure reason
   c. Fix the code (or test if test is incorrect)
   d. Re-run ALL tests
   e. Repeat until ALL pass
4. ⚡ Mark tests as PASSED in docs/features/<feature-slug>.md
5. Update TEST_TRACKING.md
6. Generate test report
```

## Detailed Steps

### Step 1: Activate Virtual Environment
```bash
cd /home/shivatechjays/spreetail/spreetail-listing-optimizer
source .venv/bin/activate
```

### Step 2: Run Unit Tests
```bash
pytest tests/unit/ -v --tb=short --cov=apps/<feature> --cov-report=term-missing -k "<feature_slug>"
```

### Step 3: Run Integration Tests
```bash
pytest tests/integration/ -v --tb=short --cov=apps/<feature> --cov-report=term-missing --cov-append -k "<feature_slug>"
```

### Step 4: Run Playwright E2E Tests (if applicable)
```bash
pytest tests/e2e/ -v --tb=short -k "<feature_slug>"
```

### Step 5: Run Full Test Suite for Feature
```bash
pytest tests/ -v --tb=short --cov=apps/<feature> --cov-report=term-missing -k "<feature_slug>"
```

## Handling Failures

### If Tests Fail:
1. **Read the failure output carefully**
   - What test failed?
   - What was expected vs actual?
   - What's the stack trace?

2. **Identify the root cause**
   - Is it a code bug?
   - Is it a test bug?
   - Is it a configuration issue?

3. **Fix the issue in `spreetail-listing-optimizer/`**
   - If code bug → Fix the source code
   - If test bug → Fix the test (rare, be careful)
   - If config issue → Fix configuration

4. **Re-run the specific failing test first**
   ```bash
   cd /home/shivatechjays/spreetail/spreetail-listing-optimizer
   source .venv/bin/activate
   pytest tests/path/to/test.py::test_function_name -v
   ```

5. **Then re-run ALL tests**
   ```bash
   pytest tests/ -v -k "<feature_slug>"
   ```

6. **Repeat until ALL pass**

## Step 6: ⚡ Mark Tests as PASSED in Detailed Spec

**After ALL tests pass, update the detailed spec file immediately.**

### 6a. Update the Progress Tracking table in `docs/features/<feature-slug>.md`:
Change:
```markdown
| X.Y <Name> | [x] Implemented | [ ] Unit [ ] Integration [ ] E2E |
```
To:
```markdown
| X.Y <Name> | [x] Implemented | [x] Unit [x] Integration [x] E2E |
```
(Mark only the test types that actually exist and passed)

### 6b. Update status from "Implemented" to "Complete":
Change:
```markdown
### X.Y <Sub-feature Name>
- [x] **IMPLEMENTATION STATUS: Implemented** (Tests written, pending verification)
```
To:
```markdown
### X.Y <Sub-feature Name>
- [x] **IMPLEMENTATION STATUS: Complete** ✅ (All tests passed)
```

### 6c. Mark Tests as Passed (not just Written):
Change:
```markdown
**Tests Written:**
- [x] Unit Tests: <what to test>
- [x] Integration Tests: <what to test>
- [x] Playwright E2E Tests: <what to test>
```
To:
```markdown
**Tests Passed:** ✅
- [x] Unit Tests: <what to test> - PASSED
- [x] Integration Tests: <what to test> - PASSED
- [x] Playwright E2E Tests: <what to test> - PASSED
```

### 6d. Mark Acceptance Criteria as verified:
Change:
```markdown
**Acceptance Criteria:**
- [ ] Criteria 1
- [ ] Criteria 2
```
To:
```markdown
**Acceptance Criteria:** ✅ Verified
- [x] Criteria 1
- [x] Criteria 2
```

### 6e. Update Overall Progress to show tests passed:
If all sub-features have tests passed:
```markdown
**Overall Progress:** 7/7 sub-features implemented
**Test Status:** ✅ All tests passed
```

## Step 7: Update TEST_TRACKING.md

Update `tests/TEST_TRACKING.md` to mark tests as passed:
```markdown
## Sub-feature X.Y: <name>
### Unit Tests - ✅ PASSED
- [x] test_<name>.py::TestClass::test_function_1 - PASSED
- [x] test_<name>.py::TestClass::test_function_2 - PASSED

### Integration Tests - ✅ PASSED
- [x] test_<feature>_integration.py::test_api_endpoint - PASSED

### Playwright Tests - ✅ PASSED
- [x] test_<feature>_e2e.py::Test<Feature>E2E::test_page_loads - PASSED
```

## Test Categories

### Unit Tests (`tests/unit/`)
- Test functions and methods in isolation
- Mock external dependencies
- Fast execution

### Integration Tests (`tests/integration/`)
- Test component interactions
- Use real database (test database)
- Test API endpoints with DRF test client

### Playwright E2E Tests (`tests/e2e/`)
- Test full user flows in browser
- UI features only
- Slower but comprehensive

## Output - All Tests Pass
```
✅ ALL TESTS PASSED for feature: <feature-slug>

Test Summary:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Unit Tests:        XX passed, 0 failed
Integration Tests: XX passed, 0 failed
Playwright Tests:  XX passed, 0 failed
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total:             XX passed, 0 failed

Coverage:          XX%
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⚡ Updated: docs/features/<feature-slug>.md
- [x] All test columns marked as passed
- [x] Status changed to "Complete"
- [x] Acceptance criteria verified

⚡ Updated: tests/TEST_TRACKING.md
- [x] All tests marked as PASSED

Ready to run: /git-post <feature-slug>
```

## Output - Tests Fail
```
❌ TESTS FAILED for feature: <feature-slug>

Failed Tests:
1. tests/unit/test_example.py::test_function_name
   Error: AssertionError: expected X but got Y

Fixing issues and re-running...

(Tests will NOT be marked as passed until all pass)
```

## Important Rules
1. **All commands run in** `spreetail-listing-optimizer/` only
2. **Activate venv first** - `source .venv/bin/activate`
3. **Never commit with failing tests** - All tests must pass
4. **Fix code, not tests** - Unless the test itself is wrong
5. **Run full suite** - Don't just run the fixed test, run ALL tests
6. **⚡ Mark tests PASSED in detailed spec** - Only after ALL tests pass
7. **Update all tracking** - Both detailed spec and TEST_TRACKING.md

## Real-Time Status File Updates (Optional)

If a `--status-file` path is provided, write progress and coverage results to the file:

```bash
# Log test start
echo "$(date '+%Y-%m-%d %H:%M:%S') STARTING: Tests for <feature-slug>" >> <status-file>

# Log each test type completion
echo "$(date '+%Y-%m-%d %H:%M:%S') UNIT: XX passed, 0 failed" >> <status-file>
echo "$(date '+%Y-%m-%d %H:%M:%S') INTEGRATION: XX passed, 0 failed" >> <status-file>
echo "$(date '+%Y-%m-%d %H:%M:%S') E2E: XX passed, 0 failed" >> <status-file>

# Log coverage result
echo "$(date '+%Y-%m-%d %H:%M:%S') COVERAGE: XX% for <feature-slug>" >> <status-file>

# Log completion
echo "$(date '+%Y-%m-%d %H:%M:%S') COMPLETE: All tests passed for <feature-slug>" >> <status-file>
```

This allows external tools to monitor test progress in real-time.

## Workflow Summary
```
/execute <feature-slug>  → Implements code, writes tests, marks "Implemented"
/tests <feature-slug>    → Runs tests, fixes failures, marks "Tests Passed" ✅
/git-post <feature-slug> → Commits only if all tests passed
```

ARGUMENTS: $ARGUMENTS
