# PR Review Command

**Usage:** `/pr-review <feature-slug>`

**Example:** `/pr-review product-management`

## Purpose
Create a Pull Request to `dev` branch, wait for Gemini Code Assist review, address review comments, and push changes.

## Important Paths
- **Django Project (GIT HERE):** `spreetail-listing-optimizer/`
- **Streamlit Reference (NO GIT):** `spreetail-listing-optimizer-streamlit/`

**CRITICAL:** All git commands run in `spreetail-listing-optimizer/` ONLY!

## Pre-Conditions (Verify Before Running)
- [ ] `/git-post <feature-slug>` has been run successfully
- [ ] On correct feature branch: `feature/<feature-slug>`
- [ ] Branch is pushed to remote
- [ ] GitHub CLI is authenticated (`gh auth status`)

## Execution Steps

### Step 1: Verify Branch and Remote
```bash
cd /home/shivatechjays/spreetail/spreetail-listing-optimizer
git branch --show-current
git log origin/feature/<feature-slug> -1 --oneline
```
- Confirm you're on `feature/<feature-slug>`
- Confirm branch is pushed to remote

### Step 2: Check for Existing PR
```bash
gh pr list --head feature/<feature-slug> --state open
```
- If PR already exists, skip to Step 4
- If no PR, continue to Step 3

### Step 3: Create Pull Request
```bash
gh pr create --base dev --head feature/<feature-slug> \
  --title "feat(<feature-slug>): Implement <Feature Name>" \
  --body "## Summary
<Brief description of the feature>

## Changes
- <List of major changes>

## Test Plan
- [ ] Unit tests passing
- [ ] Integration tests passing
- [ ] Manual testing completed

Generated with [Claude Code](https://claude.ai/code)"
```

### Step 4: Wait for Gemini Code Assist Review
- **Wait 10 minutes** for Gemini Code Assist to analyze and add review comments
- Display countdown or inform user of wait time
```bash
echo "Waiting 10 minutes for Gemini Code Assist review..."
sleep 600
```

### Step 5: Fetch PR Review Comments with IDs
```bash
# Get PR number
PR_NUMBER=$(gh pr list --head feature/<feature-slug> --json number -q '.[0].number')

# Get review comments with IDs (save for later replies)
PR_COMMENTS=$(gh api repos/{owner}/{repo}/pulls/${PR_NUMBER}/comments)

# Parse to get comment IDs and bodies for reference
echo "$PR_COMMENTS" | jq -r '.[] | "ID \(.id): \(.body | .[0:100])..."'

# Also view in readable format
gh pr view ${PR_NUMBER} --comments
```

**Important:** Note each comment's ID - you'll need it to reply after addressing.

### Step 6: Analyze, Address, and Reply to Each Comment
For each review comment:

1. **Read the comment** - Note the comment ID and understand what Gemini is suggesting
2. **Evaluate relevance** - Is this change needed for our application?
3. **Decision & Action:**

   **IF IMPLEMENTING:**
   - Make the code changes
   - Document what was changed and why
   - Reply to the comment on GitHub:
     ```bash
     gh api repos/{owner}/{repo}/pulls/${PR_NUMBER}/comments \
       -X POST \
       -f body="✅ Addressed: <brief description of the fix made>" \
       -F in_reply_to=<COMMENT_ID>
     ```

   **IF RESOLVING (not implementing):**
   - Note the reason for not implementing
   - Reply to the comment on GitHub with explanation:
     ```bash
     gh api repos/{owner}/{repo}/pulls/${PR_NUMBER}/comments \
       -X POST \
       -f body="ℹ️ Resolved: <reason for not implementing>" \
       -F in_reply_to=<COMMENT_ID>
     ```

**Note:** The `in_reply_to` parameter creates a threaded reply under the original comment.

### Step 7: Run Tests After Changes
```bash
source .venv/bin/activate
pytest tests/ -v -k "<feature_slug>" --tb=short
```
- If any test fails, fix the issue before continuing
- ALL tests must pass

### Step 8: Commit and Push Changes (If Any)
If changes were made:
```bash
git add <changed-files>
git commit -m "fix(<feature-slug>): Address code review feedback

- <List changes made>
- Resolved: <List resolved comments with reasons>

Co-Authored-By: Claude <noreply@anthropic.com>"

git push origin feature/<feature-slug>
```

### Step 9: Final Status
```bash
gh pr view --web  # Optional: Open PR in browser
```

## Output - Success (With Changes)
```
PR Review Complete!

PR: #<number> - feat(<feature-slug>): <title>
URL: https://github.com/<owner>/<repo>/pull/<number>

Review Comments: X total
- Implemented: Y changes (replied ✅)
- Resolved: Z comments (replied ℹ️)

Changes Made:
- <file1>: <description>
- <file2>: <description>

Tests: All passing (XX tests)
Pushed to: origin/feature/<feature-slug>

PR is ready for human review and merge.
```

## Output - Success (No Changes Needed)
```
PR Review Complete!

PR: #<number> - feat(<feature-slug>): <title>
URL: https://github.com/<owner>/<repo>/pull/<number>

Review Comments: 0 (or all resolved as not applicable)
No code changes required.

PR is ready for human review and merge.
```

## Output - Failure (Tests Failing After Changes)
```
PR Review - Tests Failing!

Changes made to address review:
- <list of changes>

Failing tests:
- <test names>

Please fix the failing tests manually and push again.
```

## Comment Evaluation Guidelines

### IMPLEMENT These Types of Comments:
- Security vulnerabilities (SQL injection, XSS, etc.)
- Actual bugs or logic errors
- Missing error handling for edge cases that can occur
- Performance issues with real impact
- Missing input validation at API boundaries
- Incorrect type hints that could cause runtime errors

### RESOLVE/IGNORE These Types of Comments:
- Adding user-based filtering when shared data model is intended
- Stylistic preferences (unless egregious)
- Adding excessive documentation/comments
- Over-engineering suggestions (extra abstractions, design patterns)
- Features not in requirements ("you should also add...")
- Hypothetical edge cases that won't occur in practice

## Reply Templates

### Implemented Changes
- `✅ Addressed: Added input validation for {field}`
- `✅ Addressed: Improved error handling for {scenario}`
- `✅ Addressed: Added null check as suggested`
- `✅ Addressed: Updated type hints`
- `✅ Addressed: Fixed potential {issue type}`

### Resolved Without Changes
- `ℹ️ Resolved: This is a shared data model - Any user in the system can access`
- `ℹ️ Resolved: Added complexity not warranted for this use case`
- `ℹ️ Resolved: Follows existing codebase patterns`
- `ℹ️ Resolved: Feature not in current requirements scope`
- `ℹ️ Resolved: Edge case cannot occur in our application context`

## Important Rules
1. **ALL git commands in** `spreetail-listing-optimizer/` ONLY
2. **NEVER merge the PR** - Only push changes, human will merge
3. **Always run tests** after making changes
4. **Document decisions** - Note why comments were resolved without changes
5. **Wait the full 10 minutes** - Gemini needs time to analyze
