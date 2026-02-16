# Checklist Command

**Usage:** `/checklist <feature-slug>`

**Example:** `/checklist optimizer-engine`

## Purpose
Verify that all documentation is properly updated after tests pass and before committing. This is a validation step to ensure consistency across all tracking files.

## Important Paths
- **Feature Specification (Main):** `spreetail-listing-optimizer/feature-specification.md`
- **Detailed Feature Spec:** `spreetail-listing-optimizer/docs/features/<feature-slug>.md`
- **Test Tracking:** `spreetail-listing-optimizer/tests/TEST_TRACKING.md`

## Checklist Items

### 1. Feature Specification (feature-specification.md)
Check the main feature-specification.md file:
- [ ] Feature status is `✅ Complete` (not `🚧 Pending`)
- [ ] All sub-features are marked `[x]` (not `[ ]`)

### 2. Detailed Feature Spec (docs/features/<feature-slug>.md)
Check the detailed specification file:
- [ ] Status shows `Complete ✅` or `✅ Complete`
- [ ] Progress tracking table shows all sub-features as `[x] Complete`
- [ ] Test columns show `[x] Unit [x] Integration` (as applicable)
- [ ] Tests Passed section shows `✅` with test counts
- [ ] Implementation status for each sub-feature shows `Complete ✅`

### 3. Test Tracking (tests/TEST_TRACKING.md)
Check the test tracking file:
- [ ] Feature section exists with all test results
- [ ] All tests marked as `[x] ... - PASSED`
- [ ] Sub-feature sections show `✅ PASSED`

## Execution Flow

```
1. Read feature-specification.md
   - Find the feature section by slug/name
   - Verify status is ✅ Complete
   - Verify all sub-features are [x] checked

2. Read docs/features/<feature-slug>.md
   - Verify status is Complete
   - Verify progress tracking table is updated
   - Verify test columns are marked
   - Verify Tests Passed section exists

3. Read tests/TEST_TRACKING.md
   - Find the feature section
   - Verify all tests are marked PASSED

4. Report any missing items
```

## Detailed Steps

### Step 1: Check Main Feature Specification
```bash
# Read the feature-specification.md and find the feature
grep -A 30 "## Feature.*<feature-name>" spreetail-listing-optimizer/feature-specification.md
```

**Verify:**
- Status line shows: `**Status**: ✅ Complete`
- All sub-feature lines show: `- [x] **X.Y ...**`

**If NOT complete:**
- Update status from `🚧 Pending` to `✅ Complete`
- Mark all implemented sub-features with `[x]`

### Step 2: Check Detailed Feature Spec
```bash
# Read the detailed spec file
cat spreetail-listing-optimizer/docs/features/<feature-slug>.md
```

**Verify:**
- Header shows: `**Status:** Complete ✅` or similar
- Progress tracking table has `[x] Complete` for implemented sub-features
- Test columns show `[x] Unit [x] Integration` where applicable
- "Tests Passed" section exists with `✅` and test counts
- Each sub-feature has: `**IMPLEMENTATION STATUS: Complete** ✅`

**If NOT complete:**
- Update status to Complete
- Mark test columns in progress table
- Add/update Tests Passed section
- Update sub-feature implementation status

### Step 3: Check Test Tracking
```bash
# Read TEST_TRACKING.md and find the feature
grep -A 50 "## Feature.*<feature-name>" spreetail-listing-optimizer/tests/TEST_TRACKING.md
```

**Verify:**
- Feature section exists
- Sub-feature sections show: `### Sub-feature X.Y: ... - ✅ PASSED`
- All test lines show: `- [x] test_name - PASSED`

**If NOT complete:**
- Add feature section if missing
- Add all test results with PASSED status

## Output - All Checks Pass
```
✅ CHECKLIST PASSED for feature: <feature-slug>

Verification Summary:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
feature-specification.md    ✅ Complete, all sub-features marked
docs/features/<slug>.md     ✅ Complete, tests marked, status updated
tests/TEST_TRACKING.md      ✅ All tests marked as PASSED
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

All documentation is in sync. Ready for /git-post
```

## Output - Checks Fail
```
❌ CHECKLIST FAILED for feature: <feature-slug>

Issues Found:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. feature-specification.md
   - Status still shows 🚧 Pending
   - Sub-features 6.3, 6.5 not marked [x]

2. docs/features/<slug>.md
   - Tests Passed section missing
   - Sub-feature 6.3 status not updated

3. tests/TEST_TRACKING.md
   - Feature section not found
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Fixing issues...

(After fixes)
✅ CHECKLIST PASSED - All issues resolved
```

## Auto-Fix Behavior

When issues are found, automatically fix them:

1. **feature-specification.md** - Update status and mark sub-features
2. **docs/features/<slug>.md** - Update status, test columns, and Tests Passed section
3. **tests/TEST_TRACKING.md** - Add feature section with test results if missing

## Important Rules

1. **Run AFTER /tests** - Only run checklist after all tests pass
2. **Run BEFORE /git-post** - Ensures documentation is complete before commit
3. **Auto-fix when possible** - Don't just report issues, fix them
4. **Verify fixes** - Re-check after fixing to confirm resolution
5. **Report clearly** - Show exactly what was checked and what was fixed

## File Locations Reference

| File | Purpose | Key Markers |
|------|---------|-------------|
| `feature-specification.md` | Main progress tracker | `**Status**: ✅ Complete`, `- [x]` |
| `docs/features/<slug>.md` | Detailed spec | `Status: Complete ✅`, `Tests Passed: ✅` |
| `tests/TEST_TRACKING.md` | Test results | `✅ PASSED`, `- [x] ... - PASSED` |

## Workflow Position

```
/execute <feature-slug>  → Implements code, writes tests
/tests <feature-slug>    → Runs tests, marks "Tests Passed"
/checklist <feature-slug> → Verifies all docs updated ← THIS COMMAND
/git-post <feature-slug> → Commits only if checklist passes
```

ARGUMENTS: $ARGUMENTS
