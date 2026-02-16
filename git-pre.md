# Git Pre-Setup Command

**Usage:** `/git-pre <feature-slug>`

**Example:** `/git-pre project-setup`

## Purpose
Prepare the git environment before starting work on a new feature. This ensures you're working from the latest dev branch and have a clean feature branch.

## Important Paths
- **Django Project (GIT HERE):** `spreetail-listing-optimizer/`
- **Streamlit Reference (READ ONLY, NO GIT):** `spreetail-listing-optimizer-streamlit/`

## Execution Steps

### Step 1: Change to Django Project Directory
```bash
cd /home/shivatechjays/spreetail/spreetail-listing-optimizer
```
**CRITICAL:** All git commands MUST run inside `spreetail-listing-optimizer/` only!

### Step 2: Verify Clean Working Directory
```bash
git status
```
- If there are uncommitted changes, STOP and warn the user to commit or stash them first

### Step 3: Checkout Dev Branch
```bash
git checkout dev
```
- If dev branch doesn't exist locally, fetch and checkout from origin:
```bash
git fetch origin dev
git checkout -b dev origin/dev
```

### Step 4: Pull Latest Changes
```bash
git pull origin dev
```

### Step 5: Create Feature Branch
- Branch naming convention: `feature/<feature-slug>`
- Example: `feature/project-setup`
```bash
git checkout -b feature/$FEATURE_SLUG
```

### Step 6: Confirm Branch Creation
```bash
git branch --show-current
```

## Output
```
✅ Git pre-setup complete!
   Working directory: spreetail-listing-optimizer/
   - Checked out dev branch
   - Pulled latest changes
   - Created feature branch: feature/<feature-slug>

Ready to run: /new-feature <feature-slug>
```

## Important Rules
- **NEVER** run git commands in `spreetail-listing-optimizer-streamlit/`
- **ALL** git operations happen in `spreetail-listing-optimizer/` only
- DO NOT make any code changes in this command
- This command only sets up the git environment
