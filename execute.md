# Execute Feature Command

**Usage:** `/execute <feature-slug>`

**Example:** `/execute project-setup`

## Purpose
Implement the feature by reading the detailed specification file and executing sub-feature by sub-feature, writing tests alongside code. Progress is tracked **immediately** in the detailed spec file after each sub-feature is **implemented**.

**DO NOT RUN TEST:** This command implements and writes tests but does NOT run them.

---

## ⚠️ CRITICAL: CHECKBOX UPDATES ARE MANDATORY

After implementing EACH sub-feature, you MUST update:

1. **Sub-feature status**: `- [ ] **IMPLEMENTATION STATUS: Pending**` → `- [x] **IMPLEMENTATION STATUS: Implemented**`
2. **Progress table row**: `[ ] Pending` → `[x] Implemented` in the Status column
3. **Overall Progress count**: Increment `X/Y sub-features implemented`
4. **Tests Written checkboxes**: Mark `[x]` for tests written under each sub-feature

**Reference `docs/features/_TEMPLATE.md` for the correct format structure.**

---

## Important Paths
- **Django Project (WRITE HERE):** `spreetail-listing-optimizer/`
- **Streamlit Reference (READ ONLY):** `spreetail-listing-optimizer-streamlit/`
- **Implementation Plan (GUIDE):** `spreetail-listing-optimizer/docs/plans/<feature-slug>.md`
- **Detailed Spec (PRIMARY SOURCE + TRACKING):** `spreetail-listing-optimizer/docs/features/<feature-slug>.md`
- **Progress Tracker (SECONDARY):** `spreetail-listing-optimizer/feature-specification.md`
- **Tests:** `spreetail-listing-optimizer/tests/`

## Real-Time Status Updates

If a `--status-file=<path>` is provided in the arguments, write status updates using Bash tool:

**Before starting each sub-feature:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') IMPLEMENTING: X.Y <sub-feature-name>" >> <status-file>
```

**After completing and marking each sub-feature:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') COMPLETED: X.Y <sub-feature-name> [x] Implemented" >> <status-file>
```

## Execution Flow

```
1. Read implementation plan from docs/plans/<feature-slug>.md (IMPLEMENTATION GUIDE)
   - If plan doesn't exist, tell user to run /plan <feature-slug> first
2. Read detailed spec from docs/features/<feature-slug>.md (PRIMARY SOURCE)
3. For each pending sub-feature (in Implementation Order from spec):
   a. Read the sub-feature specification
   b. Implement exactly as specified
   c. Write test cases (100% coverage - unit, integration, AND Playwright for UI)
   d. ⚡ IMMEDIATELY mark sub-feature as "Implemented" in docs/features/<feature-slug>.md
   e. Update progress table in detailed spec
   f. Mark in feature-specification.md (secondary tracking)
   g. Move to next sub-feature
3. After ALL sub-features and test cases are implemented stop
```

## Detailed Steps

### Step 1: Read Implementation Plan (IMPLEMENTATION GUIDE)
- **FIRST** read `spreetail-listing-optimizer/docs/plans/<feature-slug>.md`
- This file contains:
  - Architecture decisions and code patterns
  - Model structures and relationships
  - Service layer patterns
  - API/View patterns with examples
  - Step-by-step implementation guide per sub-feature
  - Potential challenges and mitigations
- **If plan file does NOT exist**: STOP and tell user to run `/plan <feature-slug>` first

### Step 2: Read Detailed Specification (PRIMARY SOURCE)
- Read `spreetail-listing-optimizer/docs/features/<feature-slug>.md`
- This file contains:
  - Progress tracking table (update this!)
  - Requirements for each sub-feature with status checkboxes
  - File paths and structures to create
  - Environment variables needed
  - Acceptance criteria per sub-feature
  - Implementation order (follow this order!)
  - Reference files from Streamlit to extract logic from
- **If spec file does NOT exist**: STOP and tell user to run `/new-feature <feature-slug>` first

### Step 3: Read Progress State
- Check the **Progress Tracking** table in the detailed spec file
- Find sub-features with `[ ] Pending` status
- Start from the FIRST pending sub-feature in the Implementation Order

### Step 4: Implement Sub-Feature
For each sub-feature, follow the detailed spec:

1. **Read the sub-feature section** in `docs/features/<feature-slug>.md`
2. **Check the status** - Skip if already `[x] Implemented`
3. **Read referenced Streamlit files** listed in the spec (READ ONLY) to understand the logic
4. **Create/modify files** as specified in "Files to Create/Modify"
5. **Implement requirements** listed for each sub-feature
6. **Configure environment variables** as documented
7. **Write code** in `spreetail-listing-optimizer/` ONLY

### Step 5: Write Test Cases (100% Coverage Required)

**CRITICAL: Every sub-feature MUST have comprehensive tests covering ALL functionality.**

For each sub-feature, write tests in `spreetail-listing-optimizer/tests/`:

#### Unit Tests (`tests/unit/`) - REQUIRED for ALL sub-features
- Test individual functions, methods, classes, services
- Test all code paths (success, error, edge cases)
- Test model methods and properties
- Test form validation
- Test permission classes
- Test serializers
- Mock external dependencies (OpenAI, external APIs)
- File naming: `test_<module_name>.py`

**Unit Test Coverage Requirements:**
- Every model: test creation, validation, methods, properties, str representation
- Every form: test valid data, invalid data, field validation, custom clean methods
- Every permission class: test allow and deny scenarios
- Every serializer: test serialization, deserialization, validation
- Every utility function: test all branches and edge cases

#### Integration Tests (`tests/integration/`) - REQUIRED for API/DB features
- Test API endpoints (all HTTP methods)
- Test request/response formats
- Test authentication/authorization on endpoints
- Test database operations
- Test service integrations
- File naming: `test_<feature>_integration.py`

**Integration Test Coverage Requirements:**
- Every API endpoint: test GET, POST, PUT, PATCH, DELETE as applicable
- Test authenticated vs unauthenticated access
- Test authorized vs unauthorized access (permission checks)
- Test valid and invalid request data
- Test error responses

#### Playwright Tests (`tests/e2e/`) - REQUIRED for ALL UI features
**ANY sub-feature that has a template/page/UI component MUST have Playwright tests.**

- Test complete user flows in browser
- Test page loads correctly
- Test form submissions
- Test navigation
- Test UI state changes
- Test error message displays
- Test responsive behavior (if applicable)
- File naming: `test_<feature>_e2e.py`

**Playwright Test Coverage Requirements:**
- Every page: test page loads, title correct, key elements visible
- Every form: test successful submission, validation errors display
- Every button/link: test click behavior and navigation
- Every user flow: test complete happy path and error paths
- Login/Logout: test full authentication flow
- Protected pages: test redirect when not authenticated

**Playwright Test Structure:**
```python
import pytest
from playwright.sync_api import Page, expect

class Test<Feature>E2E:
    """End-to-end tests for <feature> UI."""

    def test_page_loads(self, page: Page, live_server):
        """Test <page> loads correctly."""
        page.goto(f"{live_server.url}/<path>/")
        expect(page).to_have_title("<expected title>")
        expect(page.locator("h1")).to_contain_text("<expected heading>")

    def test_form_submission_success(self, page: Page, live_server):
        """Test form submits successfully with valid data."""
        page.goto(f"{live_server.url}/<path>/")
        page.fill("input[name='field']", "value")
        page.click("button[type='submit']")
        expect(page).to_have_url(f"{live_server.url}/<success-path>/")

    def test_form_validation_error(self, page: Page, live_server):
        """Test form shows validation errors."""
        page.goto(f"{live_server.url}/<path>/")
        page.click("button[type='submit']")
        expect(page.locator(".error")).to_be_visible()
```

### Step 6: ⚡ IMMEDIATELY Mark Sub-Feature as IMPLEMENTED

**⚠️ DO NOT PROCEED TO NEXT SUB-FEATURE UNTIL THIS STEP IS COMPLETE!**

**This is the PRIMARY tracking location. Do this IMMEDIATELY after writing code and tests.**

**If --status-file is provided, write status update:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') MARKING COMPLETE: X.Y <sub-feature-name>" >> <status-file>
```

#### 5a. Update the sub-feature status in `docs/features/<feature-slug>.md`:
Change:
```markdown
### X.Y <Sub-feature Name>
- [ ] **IMPLEMENTATION STATUS: Pending**
```
To:
```markdown
### X.Y <Sub-feature Name>
- [x] **IMPLEMENTATION STATUS: Implemented** (Tests written, pending verification)
```

#### 5b. Update the Progress Tracking table at the top of the file:
Change:
```markdown
| X.Y <Name> | [ ] Pending | [ ] Unit [ ] Integration [ ] E2E |
```
To:
```markdown
| X.Y <Name> | [x] Implemented | [ ] Unit [ ] Integration [ ] E2E |
```
(Tests columns stay unchecked - will be marked by /tests command)

#### 5c. Update the Overall Progress count:
Change:
```markdown
**Overall Progress:** 2/7 sub-features implemented
```
To:
```markdown
**Overall Progress:** 3/7 sub-features implemented
```

#### 5d. Mark which tests were WRITTEN (not passed yet):
Change:
```markdown
**Tests Written:**
- [ ] Unit Tests: <what to test>
- [ ] Integration Tests: <what to test>
- [ ] Playwright E2E Tests: <what to test>
```
To:
```markdown
**Tests Written:**
- [x] Unit Tests: <what to test>
- [x] Integration Tests: <what to test>
- [x] Playwright E2E Tests: <what to test>
```

### Step 7: Update Secondary Tracking
- Edit `spreetail-listing-optimizer/feature-specification.md`
- Change `- [ ] **X.Y Sub-feature**` to `- [x] **X.Y Sub-feature**`

### Step 8: Update TEST_TRACKING.md
- Add the test cases written to `tests/TEST_TRACKING.md`
- Mark them as "Written" not "Passed"

### Step 9: Repeat for Next Sub-Feature

**⚠️ BEFORE moving to next sub-feature, VERIFY:**
- [ ] Current sub-feature marked `[x] Implemented` in spec file
- [ ] Progress table updated
- [ ] Overall Progress count incremented
- [ ] Tests Written checkboxes marked

**Then:**
- Find next pending `[ ]` sub-feature (following Implementation Order from spec)
- Repeat Steps 4-8
- Continue until all sub-features are implemented

## Output After Each Sub-Feature
```
✅ Sub-feature X.Y: <name> - IMPLEMENTED

   Code written:
   - <file1.py>
   - <file2.py>

   Tests written:
   - Unit Tests: X test cases
   - Integration Tests: X test cases
   - Playwright Tests: X test cases (or N/A if no UI)

   ⚡ Updated: docs/features/<feature-slug>.md
   - [x] Sub-feature X.Y marked as Implemented
   - [x] Progress table updated (Y/Z implemented)
   - [x] Tests written checkboxes marked

   Progress: X/Y sub-features implemented
   Next: X.Z - <next sub-feature name>
```

## Output After All Sub-Features Implemented
```
🎉 Feature <feature-name> FULLY IMPLEMENTED!
   All X sub-features code and tests written

   Implementation complete:
   ✅ docs/features/<feature-slug>.md - All sub-features marked [x] Implemented
   ✅ feature-specification.md - All sub-features marked
   ✅ tests/ - All test files created

   ⚠️  Tests have been WRITTEN but not yet RUN

   Next step: /tests <feature-slug>
   (This will run all tests and mark them as passed in the spec)
```

## Important Rules
1. **Read detailed spec FIRST** - `docs/features/<feature-slug>.md` is the PRIMARY source
2. **Follow Implementation Order** - Sub-features have dependencies, follow the order in spec
3. **Read Streamlit reference files** - Extract logic from files listed in the spec (READ ONLY)
4. **Write code ONLY in** `spreetail-listing-optimizer/`
5. **Reference ONLY** `spreetail-listing-optimizer-streamlit/` - NEVER modify it
6. **100% Test Coverage** - Every feature must have comprehensive tests WRITTEN
7. **Playwright for ALL UI** - Any template/page MUST have Playwright tests
8. **⚡ IMMEDIATE TRACKING** - Mark as "Implemented" RIGHT AFTER writing code and tests
9. **DO NOT RUN TESTS** - Just write them. `/tests` command will run them
10. **Incremental progress** - One sub-feature at a time
11. **Track everything** - Update all tracking files as you go

## UI Feature Detection

A sub-feature requires Playwright tests if it includes ANY of:
- Templates (`.html` files)
- Views that render templates (not just API views)
- Forms displayed to users
- Login/Logout pages
- Dashboard pages
- Any user-facing interface

## Error Handling

**If implementation plan doesn't exist:**
```
❌ Plan file not found: docs/plans/<feature-slug>.md

Please run first: /plan <feature-slug>
This will create the implementation plan needed for development.

The plan provides:
- Architecture decisions and code patterns
- Model structures and relationships
- Step-by-step implementation guide per sub-feature
```

**If detailed spec file doesn't exist:**
```
❌ Spec file not found: docs/features/<feature-slug>.md

Please run first: /new-feature <feature-slug>
This will create the detailed specification needed for implementation.
```

**If all sub-features already implemented:**
```
✅ Feature <feature-name> is already fully implemented!
   All sub-features marked as [x] Implemented in docs/features/<feature-slug>.md

Next step: /tests <feature-slug>
(Run tests and mark them as passed)
```

**If Playwright tests missing for UI feature:**
```
❌ Missing Playwright tests for UI components!

The following UI components need Playwright tests:
- templates/users/login.html → test_users_e2e.py::test_login_page
- templates/users/logout.html → test_users_e2e.py::test_logout_page

Write Playwright tests before marking as implemented.
```

ARGUMENTS: $ARGUMENTS
