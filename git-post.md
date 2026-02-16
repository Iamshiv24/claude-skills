# Git Post Command

**Usage:** `/git-post <feature-slug>`

**Example:** `/git-post project-setup`

## Purpose
Commit all changes and push to the feature branch after feature implementation is complete and all tests pass.

## Important Paths
- **Django Project (GIT HERE):** `spreetail-listing-optimizer/`
- **Streamlit Reference (NO GIT):** `spreetail-listing-optimizer-streamlit/`

**CRITICAL:** All git commands run in `spreetail-listing-optimizer/` ONLY!

## Pre-Conditions (Verify Before Running)
- [ ] All sub-features are marked `[x]` in feature-specification.md
- [ ] All tests pass (unit, integration, playwright)
- [ ] On correct feature branch: `feature/<feature-slug>`

## Execution Steps

### Step 1: Change to Django Project Directory
```bash
cd /home/shivatechjays/spreetail/spreetail-listing-optimizer
```

### Step 2: Verify Branch
```bash
git branch --show-current
```
- Confirm you're on `feature/<feature-slug>`
- If NOT on correct branch, STOP and warn user

### Step 3: Verify All Tests Pass
```bash
pytest tests/ -v -k "<feature_slug>" --tb=short
```
- If any test fails, STOP and tell user to run `/tests <feature-slug>` first

### Step 4: Check Feature Completion
- Read `feature-specification.md`
- Verify ALL sub-features for this feature are marked `[x]`
- If any are `[ ]`, STOP and warn user to complete them first

### Step 5: Stage Changes
```bash
git status
```
- Review all changed/added files
- Stage relevant files:
```bash
git add <specific-files>
```

### Step 6: Create Commit
Commit message format:
```
feat(<feature-slug>): Implement <Feature Name>

## Changes
- Sub-feature X.1: <description>
- Sub-feature X.2: <description>
...

## Tests
- Unit Tests: XX passed
- Integration Tests: XX passed
- Playwright Tests: XX passed (or N/A)

Co-Authored-By: Claude <noreply@anthropic.com>
```

### Step 7: Push to Remote
```bash
git push -u origin feature/<feature-slug>
```

### Step 8: Verify Push
```bash
git log origin/feature/<feature-slug> -1 --oneline
```

## Output - Success
```
✅ Git post complete!

Working Directory: spreetail-listing-optimizer/
Branch: feature/<feature-slug>
Commit: <commit-hash>
Message: feat(<feature-slug>): Implement <Feature Name>

Files committed: XX files changed
Tests: All passing

Pushed to: origin/feature/<feature-slug>

🎉 Feature branch is ready for Pull Request!

Next steps:
1. Create PR from feature/<feature-slug> → dev
2. Request code review
3. Merge after approval
```

## Output - Failure (Tests Failing)
```
❌ Cannot commit - Tests are failing!

Please run: /tests <feature-slug>
Fix all failing tests before committing.
```

## Output - Failure (Incomplete Feature)
```
❌ Cannot commit - Feature not complete!

Pending sub-features:
- [ ] X.3: <description>
- [ ] X.4: <description>

Please run: /execute <feature-slug>
Complete all sub-features before committing.
```

## Important Rules
1. **ALL git commands in** `spreetail-listing-optimizer/` ONLY
2. **NEVER run git in** `spreetail-listing-optimizer-streamlit/`
3. **Never commit with failing tests** - Tests must pass first
4. **Never commit incomplete features** - All sub-features must be done
5. **Never force push** - Use regular push only
