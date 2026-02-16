# New Feature Command

**Usage:** `/new-feature <feature-slug>`

**Example:** `/new-feature project-setup`

## Purpose
Read the feature specification, create a detailed implementation spec file with trackable checkboxes, and prepare for implementation. This command analyzes requirements and generates comprehensive documentation for the `/execute` command.

## Important Paths
- **Django Project (WRITE HERE):** `spreetail-listing-optimizer/`
- **Streamlit Reference (READ ONLY):** `spreetail-listing-optimizer-streamlit/`
- **Feature Spec:** `spreetail-listing-optimizer/feature-specification.md`
- **Detailed Specs:** `spreetail-listing-optimizer/docs/features/<feature-slug>.md`

---

## ⚠️ CRITICAL: USE THE TEMPLATE FILE

**BEFORE creating a new spec file, READ the template:**
```
spreetail-listing-optimizer/docs/features/_TEMPLATE.md
```

**Copy the template structure EXACTLY** and fill in the placeholders. Your spec file MUST have:
1. Header with `**Feature Slug:**`, `**Status:**`, `**Priority:**`
2. `## Progress Tracking` table with `| Sub-Feature | Status | Tests |` columns
3. `**Overall Progress:** 0/X sub-features implemented`
4. `**Tests Passed:**` section with checkbox list
5. Each sub-feature with `- [ ] **IMPLEMENTATION STATUS: Pending**`
6. Each sub-feature with `**Tests to Write:**` section
7. `## Implementation Order` section

**DO NOT deviate from this format. The template is the source of truth.**

---

## Execution Steps

### Step 1: Read Feature Specification
- Read `spreetail-listing-optimizer/feature-specification.md`
- Find the feature matching the `<feature-slug>` (e.g., "project-setup" matches "Feature 1: Django Project Setup & Configuration")

### Step 2: Extract Feature Details
- Feature number and name
- Brief overview
- All sub-features with their descriptions
- Note which sub-features are already completed `[x]` vs pending `[ ]`

### Step 3: Reference Streamlit Implementation (READ ONLY)

#### ⚠️ IMPORTANT: UI Features Exception
**For UI features (Features 19-26):** Do NOT reference the Streamlit UI patterns. This is a NEW SaaS application built with Bootstrap 5, not a port of the Streamlit app. Design the UI fresh using modern SaaS patterns, Bootstrap 5 components, and vanilla JavaScript.

#### For Backend Features (Features 1-18):
- Look at corresponding implementation in `spreetail-listing-optimizer-streamlit/` for reference
- **DO NOT modify any files in spreetail-listing-optimizer-streamlit**
- **DO NOT run any git commands in spreetail-listing-optimizer-streamlit**
- Identify relevant files to reference:
  - For data models: `database.py`, `processors.py`
  - For optimization: `Optimizers/`, `optimization_processor.py`
  - For scoring: `scoring.py`, `amazon_copy_grading.py`
  - For configuration: `env_template.txt`, `requirements.txt`, `pyproject.toml`
- Extract logic, validation rules, prompts, and patterns to port

#### For UI Features (Features 19-26):
- Design UI from scratch as a modern SaaS application
- Use Bootstrap 5 components and utilities
- Use Chart.js for charts (not Plotly)
- Use vanilla JavaScript (no jQuery)
- Follow modern SaaS dashboard patterns
- Reference only the backend APIs from Django, NOT Streamlit UI code

### Step 4: Check/Create Detailed Spec File
- Create directory if needed: `mkdir -p spreetail-listing-optimizer/docs/features/`
- Check if `spreetail-listing-optimizer/docs/features/<feature-slug>.md` exists

**If spec file does NOT exist → CREATE IT using the template:**

⚠️ **MANDATORY**: First read `docs/features/_TEMPLATE.md` and copy its structure exactly!

```markdown
# Feature X: <Feature Name>

**Feature Slug:** `<feature-slug>`
**Status:** In Progress
**Priority:** <Critical/High/Medium/Low>

---

## Overview
<Expanded description of what this feature does and why>

**Key Principles:**
- <Principle 1>
- <Principle 2>

---

## Progress Tracking

| Sub-Feature | Status | Tests |
|-------------|--------|-------|
| X.1 <Name> | [ ] Pending | [ ] Unit [ ] Integration [ ] E2E |
| X.2 <Name> | [ ] Pending | [ ] Unit [ ] Integration [ ] E2E |
| X.3 <Name> | [ ] Pending | [ ] Unit [ ] Integration [ ] E2E |

**Overall Progress:** 0/X sub-features implemented

**Tests Passed:**
- [ ] Unit Tests: <path> - Pending
- [ ] Integration Tests: <path> - Pending
- [ ] Playwright E2E Tests: <path> - Pending (or N/A if no UI)

---

## Project Structure
<Show directory/file structure after implementation - paths only, no code>

---

## Sub-Feature Specifications

### X.1 <Sub-feature Name>
- [ ] **IMPLEMENTATION STATUS: Pending**

**Description:** <What this sub-feature does>

**Files to Create/Modify:**
- `path/to/file.py` - <purpose>

**Requirements:**
- <Requirement 1>
- <Requirement 2>

**Environment Variables:** (if applicable)
- `VAR_NAME`: Description (default: value)

**Acceptance Criteria:**
- [ ] Criteria 1
- [ ] Criteria 2

**Tests to Write:**
- [ ] Unit Tests: <what to test>
- [ ] Integration Tests: <what to test>
- [ ] Playwright E2E Tests: <what to test> (if UI, else N/A)

---

### X.2 <Sub-feature Name>
- [ ] **IMPLEMENTATION STATUS: Pending**

<Repeat EXACT structure for each sub-feature>

---

## Implementation Order
<Numbered list showing dependency order>

1. X.1 - <Name> (no dependencies)
2. X.2 - <Name> (depends on X.1)
3. X.3 - <Name> (depends on X.1, X.2)

---

## Testing Checklist
<What to verify - not actual commands>

---

## Reference from Streamlit App (Backend Features Only)
**Files to reference (READ ONLY):**
- `spreetail-listing-optimizer-streamlit/<file>` - <what logic to extract>

**NOTE:** For UI features (19-26), omit this section and replace with:
## Design Reference
- Color palette, typography, spacing guidelines
- Component patterns using Bootstrap 5
- Chart.js configuration patterns
```

### ⚠️ VALIDATION CHECKLIST - Verify BEFORE saving the spec file:
- [ ] File starts with `# Feature X: <Name>` header
- [ ] Has `**Feature Slug:**`, `**Status:**`, `**Priority:**` lines
- [ ] Has `## Progress Tracking` table with checkbox columns
- [ ] Has `**Overall Progress:** 0/X sub-features implemented`
- [ ] Has `**Tests Passed:**` section under Progress Tracking
- [ ] Each sub-feature has `- [ ] **IMPLEMENTATION STATUS: Pending**`
- [ ] Each sub-feature has `**Tests to Write:**` section
- [ ] Has `## Implementation Order` section
- [ ] Format matches `docs/features/_TEMPLATE.md`

**If spec file EXISTS → Read and verify it's complete**

### Step 5: Create Implementation Plan
- List all pending sub-features in order
- Identify dependencies between sub-features
- Note any files that need to be created/modified in `spreetail-listing-optimizer/`

### Step 6: Display Summary
```
📋 Feature: <Feature Name>
📁 Django Project: spreetail-listing-optimizer/
📁 Reference: spreetail-listing-optimizer-streamlit/ (Backend features only)
   OR
🎨 Design: Fresh SaaS UI with Bootstrap 5 (UI features 19-26)

✅ Created: docs/features/<feature-slug>.md (Detailed specification with tracking)
   OR
✅ Found: docs/features/<feature-slug>.md (Existing specification)

Progress Tracking:
┌─────────────┬──────────┬─────────────────────────┐
│ Sub-Feature │ Status   │ Tests                   │
├─────────────┼──────────┼─────────────────────────┤
│ X.1 <Name>  │ [ ] Pending │ [ ] Unit [ ] Int [ ] E2E │
│ X.2 <Name>  │ [ ] Pending │ [ ] Unit [ ] Int [ ] E2E │
└─────────────┴──────────┴─────────────────────────┘

Implementation Order:
X.1 → X.2 → X.3 ...

Spec file location: docs/features/<feature-slug>.md
(Progress will be tracked in this file during /execute)

Ready to run: /execute <feature-slug>
```

## Important Rules
- **NEVER** modify files in `spreetail-listing-optimizer-streamlit/`
- **FOR BACKEND FEATURES (1-18):** Reference Streamlit app for logic understanding
- **FOR UI FEATURES (19-26):** Do NOT reference Streamlit UI - design fresh SaaS UI with Bootstrap 5
- **ALWAYS** create detailed spec file if it doesn't exist
- **ALWAYS** include checkboxes for progress tracking
- **ALWAYS** include test checkboxes (Unit, Integration, E2E) per sub-feature
- The spec file is the single source of truth for `/execute` command
- DO NOT implement any code in this command - only create documentation

## Spec File Guidelines

The detailed spec file should be comprehensive enough that:
1. `/execute` command can implement each sub-feature by reading requirements
2. All environment variables are documented
3. All file paths and structures are defined (paths only, NO code snippets)
4. Acceptance criteria are testable
5. Dependencies between sub-features are clear
6. **For backend features:** Reference files from Streamlit are listed for logic extraction
7. **For UI features:** Design reference section with Bootstrap 5 patterns and color guidelines
8. **Progress is trackable** with checkboxes for each sub-feature
9. **Test coverage is trackable** with checkboxes for each test type

**DO NOT include:**
- Code snippets or implementation code
- Bash commands
- Configuration file contents
- The `/execute` command will figure out the implementation

## Checkbox Format for Tracking

Each sub-feature MUST have:
```markdown
### X.Y <Sub-feature Name>
- [ ] **IMPLEMENTATION STATUS: Pending**
```

When implemented by `/execute`, it becomes:
```markdown
### X.Y <Sub-feature Name>
- [x] **IMPLEMENTATION STATUS: Completed** ✅
```

Progress table at top MUST show:
```markdown
| X.Y <Name> | [ ] Pending | [ ] Unit [ ] Integration [ ] E2E |
```

When complete:
```markdown
| X.Y <Name> | [x] Complete ✅ | [x] Unit [x] Integration [x] E2E |
```

ARGUMENTS: $ARGUMENTS
