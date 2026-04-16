<!--
TEMPLATE INSTRUCTIONS (do not include in output):

- Fill all {{PLACEHOLDER}} values with concrete content from the workflow.
- {{ISSUE_TYPE}}: Derive from issue labels (bug, enhancement, feature). Default to "Task" if no label maps.
- {{KEY_FILES_TABLE}}: Use columns | File | Purpose | Current Behavior |
- {{FUNCTIONS_TABLE}}: Use columns | Function | File | What It Does Now |
- {{IMPLEMENTATION_STEPS}}: Each step uses the format shown below (Step N heading, Function, What to do, Verify).
- {{LINKED_CONTEXT}}: Omit this entire section if no linked issues were incorporated.
- Remove this comment block from the final output.
-->

# {{ISSUE_TYPE}}: {{ISSUE_TITLE}}

**Issue:** {{ISSUE_URL}}
**Repository:** {{REPO}}
**Branch:** {{BRANCH_NAME}}
**Generated:** {{DATE}}

---

## Context

{{PROBLEM_SUMMARY}}

### Why This Change Is Needed

{{MOTIVATION}}

### Acceptance Criteria

{{ACCEPTANCE_CRITERIA}}

---

## Codebase Orientation

### Key Files

{{KEY_FILES_TABLE}}

### Functions/Methods Involved

{{FUNCTIONS_TABLE}}

### Dependencies

{{DEPENDENCY_DESCRIPTION}}

---

## Implementation Steps

### Step 1 — [Action] in `path/to/file`

**Function:** `ClassName::methodName()` (or `functionName()`)

**What to do:**
[Specific, unambiguous instruction]

**Verify:**
[How to confirm this step worked before moving on]

---

## Linked Context

{{LINKED_CONTEXT}}

---

## Notes

{{NOTES}}
