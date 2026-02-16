# Plan Feature Command

**Usage:** `/plan <feature-slug>`

**Example:** `/plan optimization-jobs`

## Purpose
Create a detailed implementation plan for a feature by analyzing the feature specification and designing the architecture, patterns, and code structure. The plan serves as a concrete implementation guide for the `/execute` command.

**Note:** This command creates implementation plans but does NOT write code. Use `/execute` to implement the feature using the plan.

---

## Important Paths
- **Django Project (WRITE HERE):** `spreetail-listing-optimizer/`
- **Streamlit Reference (READ ONLY):** `spreetail-listing-optimizer-streamlit/`
- **Feature Spec (INPUT):** `spreetail-listing-optimizer/docs/features/<feature-slug>.md`
- **Plan File (OUTPUT):** `spreetail-listing-optimizer/docs/plans/<feature-slug>.md`
- **Plan Template:** `spreetail-listing-optimizer/docs/plans/_TEMPLATE.md`

---

## Real-Time Status Updates

If a `--status-file=<path>` is provided in the arguments, write status updates using Bash tool:

**Before starting planning:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') PLANNING: <feature-slug> - Starting implementation plan" >> <status-file>
```

**After completing the plan:**
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') PLANNED: <feature-slug> - Plan created at docs/plans/<feature-slug>.md" >> <status-file>
```

---

## Execution Flow

```
1. Read docs/features/<feature-slug>.md (feature specification)
2. If spec doesn't exist → Error: run /new-feature first
3. Read docs/plans/_TEMPLATE.md (plan template)
4. For backend features (1-18): Read referenced Streamlit files to understand existing logic
   For UI features (19-26): Design fresh SaaS UI architecture (no Streamlit reference)
5. Analyze requirements and design implementation approach
6. Create implementation plan with:
   - Architecture decisions
   - Code patterns and snippets
   - Model structures (backend) / Template structures (UI)
   - Service patterns (backend) / JavaScript modules (UI)
   - API/View patterns
   - Step-by-step implementation guide per sub-feature
7. Save plan to docs/plans/<feature-slug>.md
8. Display summary with next step
```

---

## Detailed Steps

### Step 1: Read Feature Specification (INPUT)
- **FIRST** read `spreetail-listing-optimizer/docs/features/<feature-slug>.md`
- This file contains:
  - Feature requirements and sub-features
  - Files to create/modify
  - Acceptance criteria
  - Implementation order
  - Reference files from Streamlit

**If spec file does NOT exist:**
```
❌ Spec file not found: docs/features/<feature-slug>.md

Please run first: /new-feature <feature-slug>
This will create the detailed specification needed for planning.
```

### Step 2: Read Plan Template
- Read `spreetail-listing-optimizer/docs/plans/_TEMPLATE.md`
- Use this structure for the plan file

### Step 3: Analyze Reference Materials

#### ⚠️ IMPORTANT: UI Features Exception
**For UI features (Features 19-26):** Do NOT reference the Streamlit UI patterns. This is a NEW SaaS application built with Bootstrap 5, not a port of the Streamlit app. Design the UI fresh using modern SaaS patterns.

#### For Backend Features (Features 1-18):
- Read the Streamlit reference files listed in the feature spec
- Extract:
  - Logic patterns to port
  - Data structures and models
  - Validation rules
  - Processing workflows
- **DO NOT modify any Streamlit files**

#### For UI Features (Features 19-26):
- Design UI architecture from scratch
- Plan Bootstrap 5 component usage
- Plan Chart.js integration for charts
- Plan vanilla JavaScript modules
- Reference only existing Django APIs and models
- Follow modern SaaS dashboard UX patterns

### Step 4: Design Implementation Architecture
Consider and document:
- **Model relationships** - How models relate to each other
- **Service layer patterns** - Business logic organization
- **API/View patterns** - REST endpoints and views
- **Serializer patterns** - Data validation and transformation
- **Error handling** - How errors are handled
- **Testing strategy** - What to test and how

### Step 5: Create Implementation Plan
Create `docs/plans/<feature-slug>.md` with:

#### Required Sections:

**Overview & Strategy**
- High-level approach description
- Key architectural decisions rationale

**Architecture Decisions**
- Models with code examples showing structure and relationships
- Services with code examples showing patterns
- API/Views with code examples showing patterns

**Implementation Guide (Per Sub-feature)**
- For each sub-feature in implementation order:
  - Approach description
  - Code patterns with example snippets
  - Key considerations and gotchas
  - Dependencies on other sub-features

**Potential Challenges**
- Anticipated issues and mitigation strategies

**Dependencies**
- Sub-feature dependency graph

### Step 6: Save Plan File
- Save to `docs/plans/<feature-slug>.md`
- Verify file was created successfully

---

## Plan File Content Guidelines

The plan should provide **concrete guidance** for implementation:

### DO Include:
- **Actual code snippets** showing patterns to follow
- **Model definitions** with field types and relationships
- **Serializer examples** with validation patterns
- **View/Viewset patterns** with authentication and permissions
- **Service method signatures** and logic patterns
- **Example implementations** from similar features
- **Step-by-step guidance** for each sub-feature

### Example Model Section:
```python
# apps/feature/models.py
class MyModel(models.Model):
    """Description of what this model represents."""

    name = models.CharField(max_length=255)
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['-created_at']

    def __str__(self):
        return self.name
```

### Example Service Pattern:
```python
# apps/feature/services/feature_service.py
class FeatureService:
    """Service for handling feature business logic."""

    @staticmethod
    def create_item(user, data):
        """Create a new item with validation."""
        # Validate data
        # Create model instance
        # Return result
        pass
```

### Example Serializer Pattern:
```python
# apps/feature/serializers.py
class FeatureSerializer(serializers.ModelSerializer):
    class Meta:
        model = Feature
        fields = ['id', 'name', 'created_at']
        read_only_fields = ['id', 'created_at']

    def validate_name(self, value):
        # Custom validation
        return value
```

### Example UI Template Pattern (For UI Features 19-26):
```html
<!-- templates/feature/page.html -->
{% extends 'base_app.html' %}

{% block page_title %}Page Title{% endblock %}

{% block page_content %}
<div class="row g-4">
    <div class="col-lg-8">
        <div class="card">
            <div class="card-header">
                <h5 class="card-title mb-0">Widget Title</h5>
            </div>
            <div class="card-body">
                <!-- Content here -->
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

### Example JavaScript Module Pattern (For UI Features 19-26):
```javascript
// static/js/feature.js
const FeatureModule = {
    init() {
        this.bindEvents();
        this.loadData();
    },

    bindEvents() {
        document.querySelector('#action-btn')?.addEventListener('click', this.handleAction.bind(this));
    },

    async loadData() {
        const response = await fetch('/api/feature/data/');
        const data = await response.json();
        this.render(data);
    },

    render(data) {
        // Update DOM with data
    }
};

document.addEventListener('DOMContentLoaded', () => FeatureModule.init());
```

---

## Output After Planning

```
📋 Implementation Plan Created!

Feature: <feature-name>
Slug: <feature-slug>

Plan File: docs/plans/<feature-slug>.md

Plan Summary:
├── Architecture Decisions
│   ├── Models: X models defined
│   ├── Services: X service patterns
│   └── API: X endpoint patterns
├── Implementation Guide
│   ├── X.1: <sub-feature-1> - <approach summary>
│   ├── X.2: <sub-feature-2> - <approach summary>
│   └── ...
├── Potential Challenges: X identified
└── Dependencies: Mapped

The plan provides:
✓ Code patterns and snippets to follow
✓ Model structures with relationships
✓ Service layer patterns
✓ Step-by-step implementation guide

Next step: /execute <feature-slug>
```

---

## Important Rules

1. **Read spec FIRST** - `docs/features/<feature-slug>.md` is required input
2. **For backend features (1-18):** Read Streamlit reference - Extract logic from files listed in the spec
3. **For UI features (19-26):** Do NOT reference Streamlit UI - Design fresh SaaS UI with Bootstrap 5
4. **Include code snippets** - Plans should have concrete examples
5. **Follow template** - Use `docs/plans/_TEMPLATE.md` structure
6. **Strategic + Tactical** - Provide both high-level strategy and specific guidance
7. **DO NOT implement** - Only create the plan, don't write actual code
8. **Per sub-feature guidance** - Each sub-feature gets specific implementation steps

---

## Error Handling

**If feature spec doesn't exist:**
```
❌ Feature spec not found: docs/features/<feature-slug>.md

Please run first: /new-feature <feature-slug>
This will create the detailed specification needed for planning.
```

**If plan already exists:**
```
⚠️  Plan already exists: docs/plans/<feature-slug>.md

Options:
1. Continue to /execute <feature-slug> to implement
2. Delete the plan file and re-run /plan <feature-slug> to regenerate

Current plan created: <date>
```

ARGUMENTS: $ARGUMENTS
