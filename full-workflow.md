# Full Feature Workflow Command

**Usage:** `/full-workflow <feature-slug> [--status-file=<path>]`

**Example:** `/full-workflow product-management --status-file=/tmp/workflow-product-management-status.log`

## Purpose
Execute the complete feature development workflow in a single session, maintaining full context across all steps.

## Important Paths
- **Django Project (GIT HERE):** `spreetail-listing-optimizer/`
- **Streamlit Reference (NO GIT):** `spreetail-listing-optimizer-streamlit/`

**CRITICAL:** All git commands run in `spreetail-listing-optimizer/` ONLY!

## Real-Time Status File Output

**CRITICAL FOR REAL-TIME MONITORING:** If a `--status-file=<path>` argument is provided, you MUST write status updates to that file using the Bash tool. This is the ONLY way to provide real-time feedback because Claude's stdout is buffered in print mode (`-p`).

**Before EACH step, write to the status file:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') EXECUTING: /<step-name> <feature-slug>" >> <status-file>
```

**After EACH step completes successfully:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') SUCCESS: /<step-name> <feature-slug>" >> <status-file>
```

**If a step fails:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') FAILED: /<step-name> <feature-slug>" >> <status-file>
```

**Example for Step 1 with status file `/tmp/workflow-test-status.log`:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') EXECUTING: /git-pre test" >> /tmp/workflow-test-status.log
```
*... execute the step ...*
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') SUCCESS: /git-pre test" >> /tmp/workflow-test-status.log
```

## Status Output Format (stdout - for log file)

**IMPORTANT:** Also output status lines to stdout for the log file:
```
EXECUTING: /<step-name> <feature-slug>
```

After completing each step, output:
```
SUCCESS: /<step-name> <feature-slug>
```

If a step fails:
```
FAILED: /<step-name> <feature-slug>
```

This allows monitoring progress in real-time.

## Workflow Steps

Execute these steps **in order**. For EACH step:
1. Write EXECUTING status to status file (if provided) using Bash tool
2. Execute the step
3. Write SUCCESS/FAILED status to status file (if provided) using Bash tool

### Step 1: Git Pre-Setup
**Status file write (if --status-file provided):**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') EXECUTING: /git-pre <feature-slug>" >> <status-file>
```

**Actions:**
- Verify clean working directory
- Create and checkout feature branch `feature/<feature-slug>`
- Push branch to remote

**On completion:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') SUCCESS: /git-pre <feature-slug>" >> <status-file>
```

### Step 2: New Feature Specification
**Status file write:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') EXECUTING: /new-feature <feature-slug>" >> <status-file>
```

**Actions:**
- Analyze the Streamlit reference implementation
- Create detailed feature specification in docs/features/

**On completion:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') SUCCESS: /new-feature <feature-slug>" >> <status-file>
```

### Step 3: Plan Implementation
**Status file write:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') EXECUTING: /plan <feature-slug>" >> <status-file>
```

**Actions:**
- Read the feature specification from docs/features/
- Analyze Streamlit reference for patterns
- Design architecture and code patterns
- Create implementation plan in docs/plans/

**On completion:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') SUCCESS: /plan <feature-slug>" >> <status-file>
```

### Step 4: Execute Implementation
**Status file write:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') EXECUTING: /execute <feature-slug>" >> <status-file>
```

**Actions:**
- Read implementation plan from docs/plans/
- Implement the feature following plan patterns
- Write comprehensive tests
- Follow Django best practices

**On completion:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') SUCCESS: /execute <feature-slug>" >> <status-file>
```

### Step 5: Run Tests
**Status file write:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') EXECUTING: /tests <feature-slug>" >> <status-file>
```

**Actions:**
- Execute all tests for the feature
- Ensure 100% pass rate
- Fix any failing tests before continuing
- Update docs/features/<feature-slug>.md with test results
- Update tests/TEST_TRACKING.md with test results

**On completion:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') SUCCESS: /tests <feature-slug>" >> <status-file>
```

### Step 6: Documentation Checklist
**Status file write:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') EXECUTING: /checklist <feature-slug>" >> <status-file>
```

**Actions:**
- Verify feature-specification.md is updated (status ✅ Complete, all sub-features [x])
- Verify docs/features/<feature-slug>.md is updated (status, tests, implementation status)
- Verify tests/TEST_TRACKING.md has all test results marked PASSED
- Auto-fix any missing updates

**On completion:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') SUCCESS: /checklist <feature-slug>" >> <status-file>
```

### Step 7: Git Post (Commit & Push)
**Status file write:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') EXECUTING: /git-post <feature-slug>" >> <status-file>
```

**Actions:**
- Stage all changes
- Create descriptive commit
- Push to remote

**On completion:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') SUCCESS: /git-post <feature-slug>" >> <status-file>
```

### Step 8: PR Review
**Status file write:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') EXECUTING: /pr-review <feature-slug>" >> <status-file>
```

**Actions:**
- Create Pull Request to `dev` branch
- Wait for Gemini Code Assist review
- Address review comments
- Reply to each comment on GitHub
- Push any fixes

**On completion:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') SUCCESS: /pr-review <feature-slug>" >> <status-file>
```

## Execution Rules

1. **Sequential execution** - Complete each step fully before moving to the next
2. **Maintain context** - Use knowledge from previous steps to inform later ones
3. **Stop on failure** - If any step fails, stop and report the issue
4. **Document progress** - Report completion of each step

## Progress Reporting

After each step, report:
```
✓ Step N/8 Complete: <step-name>
  - <brief summary of what was done>
```

## Output - Success
```
Full Workflow Complete!

Feature: <feature-slug>
Branch: feature/<feature-slug>

Steps Completed:
✓ 1. git-pre     - Branch created and pushed
✓ 2. new-feature - Specification created in docs/features/
✓ 3. plan        - Implementation plan created in docs/plans/
✓ 4. execute     - Feature implemented following plan
✓ 5. tests       - All tests passing (XX tests)
✓ 6. checklist   - All documentation verified/updated
✓ 7. git-post    - Changes committed and pushed
✓ 8. pr-review   - PR created, review comments addressed

PR URL: https://github.com/<owner>/<repo>/pull/<number>

PR is ready for human review and merge.
```

## Output - Failure
```
Workflow Stopped at Step N: <step-name>

Completed:
✓ 1. <step> - <summary>
...

Failed:
✗ N. <step> - <error description>

To resume, fix the issue and run:
/full-workflow <feature-slug> (will detect existing branch and continue)
```

## Important Notes
- This command runs ALL steps in a SINGLE session
- Full context is maintained throughout
- Each step builds on the previous
- The workflow can take significant time to complete
- Do NOT interrupt unless there's an error
