# Workflow Examples

This document shows how different types of issues flow through the Agentic Server system.

---

## Workflow Types

| Workflow | Trigger | Phases | Duration | Best For |
|----------|---------|--------|----------|----------|
| Full SDLC | `adw_sdlc` | 6 phases | 10-30 min | Features, complex changes |
| Quick Patch | `adw_patch` | 2 phases | 2-5 min | Bug fixes, typos |
| Plan Only | `adw_plan` | 1 phase | 3-5 min | Architecture exploration |
| Scout Scan | `adw_scout` | 2 phases | 5-15 min | Proactive analysis |

---

## Example 1: New Feature (Full SDLC)

### Issue Created
```markdown
Title: Add export button to dashboard

## Description
Users need to export dashboard data to CSV format.

## Acceptance Criteria
- [ ] Export button in top-right corner
- [ ] Exports currently visible data
- [ ] CSV format with headers
- [ ] Shows loading state during export
```

### Phase 1: Planning
```
🤖 Agent: Starting planning phase...
📋 Analyzing issue requirements
📁 Scanning codebase for relevant files
📝 Generating implementation spec
```

**Output:** `specs/issue-42-adw-abc123-export-button.md`
```markdown
# Implementation Plan: Export Button

## Overview
Add CSV export functionality to the dashboard component.

## Files to Modify
- `frontend/components/Dashboard.vue` - Add export button
- `frontend/utils/export.ts` - Export logic (new file)
- `frontend/components/Dashboard.test.ts` - Tests

## Implementation Steps
1. Create export utility function
2. Add button to Dashboard header
3. Wire up click handler
4. Add loading state
5. Write tests
```

### Phase 2: Implementation
```
🤖 Agent: Implementing plan...
✏️  Creating frontend/utils/export.ts
✏️  Modifying frontend/components/Dashboard.vue
✏️  Adding tests
💾 Committing changes
```

### Phase 3: Testing
```
🤖 Agent: Running tests...
✅ 47 tests passed
✅ No type errors
✅ Lint clean
```

### Phase 4: Review
```
🤖 Agent: Self-reviewing changes...
✅ Code follows project patterns
✅ No security issues detected
✅ Tests cover new functionality
```

### Phase 5: Documentation
```
🤖 Agent: Updating documentation...
📝 Added JSDoc comments
📝 Updated component README
```

### Phase 6: Ship
```
🤖 Agent: Creating pull request...
🌿 Branch: feat/issue-42-export-button
📤 Pushed to origin
🔗 PR #43 created
```

### Final Result
- Branch with clean commits
- Passing CI/CD
- PR ready for human review
- Issue updated with progress

---

## Example 2: Bug Fix (Quick Patch)

### Issue Created
```markdown
Title: Fix typo in error message

"Uanble to connect" should be "Unable to connect"
in `src/utils/connection.ts` line 42
```

### Auto-Detection
System detects:
- Short issue ✓
- Contains "fix" and "typo" ✓
- Single file mentioned ✓
- **Route to: Quick Patch workflow**

### Phase 1: Implementation
```
🤖 Agent: Applying fix...
✏️  Fixing typo in src/utils/connection.ts
💾 Committed: "fix: correct typo in error message"
```

### Phase 2: Testing
```
🤖 Agent: Verifying fix...
✅ Tests pass
✅ No regressions
📤 Creating PR
```

### Total Time: ~3 minutes

---

## Example 3: Architecture Exploration (Plan Only)

### Issue Created
```markdown
Title: Evaluate caching strategies for API

## Context
API response times are slow for repeated requests.
Need to evaluate caching options.

## Questions
- Redis vs in-memory?
- Cache invalidation strategy?
- Which endpoints to cache?
```

### Triggered with `adw_plan`

### Planning Phase
```
🤖 Agent: Analyzing caching requirements...
📊 Reviewing current API performance
🔍 Examining data access patterns
📝 Generating recommendations
```

### Output: Detailed Analysis
```markdown
# Caching Strategy Analysis

## Current State
- Average API response: 450ms
- Database queries: 3-5 per request
- No caching layer

## Recommendation: Redis

### Why Redis over in-memory:
1. Survives server restarts
2. Shared across instances
3. Built-in TTL support
4. Pub/sub for invalidation

### Endpoints to Cache
| Endpoint | TTL | Invalidation |
|----------|-----|--------------|
| GET /users/:id | 5min | On user update |
| GET /dashboard | 1min | On data change |
| GET /config | 1hr | Manual |

### Implementation Estimate
- Redis setup: 2 hours
- Endpoint caching: 4 hours
- Testing: 2 hours

## Next Steps
Create implementation issues for:
1. Redis infrastructure setup
2. Caching middleware
3. Per-endpoint configuration
```

**No code changes** - just analysis and recommendations for human decision-making.

---

## Example 4: Scout Scan (Proactive Analysis)

### Triggered Manually or on Schedule

### Scan Phase
```
🤖 Scout: Scanning codebase...
🔍 Checking for security issues
🔍 Analyzing code quality
🔍 Finding missing tests
🔍 Reviewing documentation
```

### Findings Generated
```
📋 Found 7 items requiring attention:

HIGH PRIORITY:
- SQL injection risk in user search
- Hardcoded API key in config

MEDIUM PRIORITY:
- 3 functions missing error handling
- Deprecated dependency (lodash 4.17.15)

LOW PRIORITY:
- 12 files missing JSDoc comments
```

### Issues Created Automatically
Scout creates GitHub issues for each finding:
- `[Security] SQL injection risk in user search`
- `[Security] Remove hardcoded API key`
- `[Quality] Add error handling to payment module`
- etc.

These issues can then be picked up by other workflows!

---

## Workflow Selection Logic

```
Issue Received
     │
     ▼
┌─────────────────────┐
│ Check for explicit  │──── "adw_sdlc" ────▶ Full SDLC
│ workflow trigger    │──── "adw_patch" ───▶ Quick Patch
│ in body/comment     │──── "adw_plan" ────▶ Plan Only
└─────────────────────┘
     │ (no explicit trigger)
     ▼
┌─────────────────────┐
│ Analyze content     │
│ - Complexity labels │
│ - Keywords          │
│ - File count        │
└─────────────────────┘
     │
     ▼
┌─────────────────────┐
│ simple + "fix/typo" │────────────────────▶ Quick Patch
│ medium/complex      │────────────────────▶ Full SDLC
│ unclear             │────────────────────▶ Full SDLC (default)
└─────────────────────┘
```

---

## Domain Queuing in Action

### Scenario: Three Backend Issues

```
T+0:00  Issue #10 created (backend, complex)
        → Domain "backend" acquired
        → Full SDLC started

T+0:30  Issue #11 created (backend, simple)
        → Domain "backend" busy
        → Added to queue
        → Comment posted: "Queued - domain busy"

T+1:00  Issue #12 created (backend, medium)
        → Domain "backend" busy
        → Added to queue (position 2)

T+15:00 Issue #10 completed
        → Domain "backend" released
        → Issue #11 auto-triggered
        → Comment: "Starting workflow"

T+18:00 Issue #11 completed
        → Domain "backend" released
        → Issue #12 auto-triggered
```

### Queue Visibility
```
Domain: backend
├── Active: Issue #10 (Full SDLC, 45% complete)
└── Queue:
    1. Issue #11 (Quick Patch) - waiting 30s
    2. Issue #12 (Full SDLC) - waiting 1m
```

---

## Spec Caching

When an issue is re-triggered, the system checks for existing specs:

```
Issue #42 re-triggered with "adw_sdlc"
     │
     ▼
┌─────────────────────┐
│ Check for spec file │
│ specs/issue-42-*.md │
└─────────────────────┘
     │
     ▼
┌─────────────────────┐
│ Spec found?         │
│ Valid structure?    │
│ Issue unchanged?    │
└─────────────────────┘
     │
     ├── Yes ──▶ Skip planning, use cached spec (saves ~30%)
     │
     └── No ───▶ Run full planning phase
```

---

## Retry Behavior

### Automatic Retry
If a phase fails, the system:
1. Logs the failure
2. Posts comment explaining what happened
3. Adds appropriate label (`needs-build`, `needs-test`, etc.)
4. Human can re-trigger by removing/re-adding label

### Manual Retry
Comment on issue with workflow command:
```
adw_sdlc
```
This re-runs the full workflow from the beginning (with spec caching).

### Phase-Specific Retry
Add continuation label to retry specific phase:
- `needs-build` → Retry implementation
- `needs-test` → Retry testing
- `needs-review` → Retry review

---

*For more details, see ARCHITECTURE.md*
