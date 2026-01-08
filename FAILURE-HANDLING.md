# Failure Handling

This document explains how Agentic Server handles failures, errors, and edge cases throughout the workflow lifecycle.

---

## Failure Philosophy

> "Fail gracefully, log everything, enable recovery."

Key principles:
1. **Never lose work** - All progress is committed before continuing
2. **Always notify** - Issues get comments explaining what happened
3. **Enable retry** - Labels and state allow resumption
4. **Learn from failures** - Centralized logging for pattern analysis

---

## Failure Categories

### 1. Agent Execution Failures

When Claude fails to complete a task:

```
┌─────────────────────────────────────────────┐
│ Agent Failure                               │
├─────────────────────────────────────────────┤
│ Causes:                                     │
│ • API timeout                               │
│ • Rate limiting                             │
│ • Invalid response                          │
│ • Context overflow                          │
├─────────────────────────────────────────────┤
│ Response:                                   │
│ 1. Log error details                        │
│ 2. Save partial progress                    │
│ 3. Post issue comment                       │
│ 4. Add retry label                          │
│ 5. Release domain                           │
└─────────────────────────────────────────────┘
```

**Example Issue Comment:**
```markdown
❌ **Workflow Failed: Agent Error**

Phase: Implementation
Error: API request timed out after 120s

**What happened:**
The agent was implementing the feature but the API
request took too long and timed out.

**Progress saved:**
- ✅ Planning complete
- ⏸️ Implementation partial (2/5 files)
- Branch: feat/issue-42-abc123

**To retry:**
Add the `needs-build` label or comment `adw_sdlc`
```

### 2. Subprocess Failures

When external commands fail (git, tests, etc.):

```
┌─────────────────────────────────────────────┐
│ Subprocess Failure                          │
├─────────────────────────────────────────────┤
│ Causes:                                     │
│ • Test failures                             │
│ • Build errors                              │
│ • Git conflicts                             │
│ • Permission denied                         │
├─────────────────────────────────────────────┤
│ Response:                                   │
│ 1. Capture stdout/stderr                    │
│ 2. Log with exit code                       │
│ 3. Attempt self-fix (for tests)             │
│ 4. Post detailed error                      │
│ 5. Add appropriate label                    │
└─────────────────────────────────────────────┘
```

**Example: Test Failure**
```markdown
❌ **Tests Failed**

```
FAILED tests/test_user.py::test_create_user
  AssertionError: Expected 201, got 400

  Response: {"error": "email already exists"}
```

**Agent attempting fix...**

The agent will try to fix failing tests up to 3 times.
If still failing, human intervention needed.
```

### 3. Validation Failures

When input or output doesn't meet requirements:

```
┌─────────────────────────────────────────────┐
│ Validation Failure                          │
├─────────────────────────────────────────────┤
│ Causes:                                     │
│ • Missing required fields                   │
│ • Invalid state transition                  │
│ • Conflict detected                         │
│ • Spec validation failed                    │
├─────────────────────────────────────────────┤
│ Response:                                   │
│ 1. Reject invalid operation                 │
│ 2. Log validation details                   │
│ 3. Return clear error message               │
│ 4. Suggest corrective action                │
└─────────────────────────────────────────────┘
```

### 4. Infrastructure Failures

When system components fail:

```
┌─────────────────────────────────────────────┐
│ Infrastructure Failure                      │
├─────────────────────────────────────────────┤
│ Causes:                                     │
│ • Disk full                                 │
│ • Network unreachable                       │
│ • GitHub API down                           │
│ • Process killed (OOM)                      │
├─────────────────────────────────────────────┤
│ Response:                                   │
│ 1. Log system state                         │
│ 2. Attempt graceful shutdown                │
│ 3. Preserve state file                      │
│ 4. Alert (if configured)                    │
└─────────────────────────────────────────────┘
```

---

## Failure Logging System

All failures are logged to: `agents/failures/`

### Log Format
```json
{
  "adw_id": "adw-abc12345",
  "issue_number": 42,
  "timestamp": "2024-01-15T10:30:00Z",
  "phase": "build",
  "failure_type": "agent_error",
  "error_message": "API timeout after 120s",
  "branch_name": "feat/issue-42-abc12345",
  "spec_file": "specs/issue-42-adw-abc12345-feature.md",
  "session_id": "sess-xyz789",
  "stack_trace": "...",
  "context": {
    "files_modified": ["src/api.py", "src/utils.py"],
    "last_successful_step": "Created utility function",
    "retry_count": 0
  }
}
```

### Analyzing Failures
```bash
./scripts/analyze_failures.sh

# Output:
Failure Summary (last 7 days)
─────────────────────────────
Total failures: 12

By Phase:
  planning:       2 (17%)
  build:          5 (42%)
  test:           4 (33%)
  review:         1 (8%)

By Type:
  agent_error:    6 (50%)
  timeout:        3 (25%)
  subprocess:     2 (17%)
  validation:     1 (8%)

Recent Failures:
  #45 - build - agent_error - "Context length exceeded"
  #43 - test  - subprocess  - "npm test exit code 1"
  #41 - build - timeout     - "API timeout after 120s"
```

---

## Recovery Mechanisms

### 1. State Persistence

Every phase saves progress:
```json
{
  "adw_id": "adw-abc12345",
  "issue_number": 42,
  "current_phase": "build",
  "completed_phases": ["classify", "plan"],
  "plan_file": "specs/issue-42-adw-abc12345.md",
  "branch_name": "feat/issue-42-abc12345",
  "worktree_path": "agents/adw-abc12345/worktree",
  "last_updated": "2024-01-15T10:30:00Z"
}
```

### 2. Continuation Labels

| Label | Triggers | Requires |
|-------|----------|----------|
| `needs-build` | Implementation phase | Valid spec |
| `needs-test` | Testing phase | Code changes |
| `needs-review` | Review phase | Passing tests |
| `needs-ship` | PR creation | Review complete |

### 3. Spec Caching

Valid specs are reused on retry:
- Saves planning time (~30%)
- Ensures consistency
- Invalidated if issue changes

### 4. Worktree Recovery

If worktree exists from failed run:
```
Existing worktree detected for adw-abc12345
├── Has uncommitted changes: Yes
├── Last commit: "feat: add export function"
└── Action: Resume from last commit
```

---

## Timeout Protection

### Phase Timeouts
| Phase | Default Timeout | Rationale |
|-------|-----------------|-----------|
| Planning | 5 min | Analysis shouldn't take long |
| Implementation | 15 min | Complex features need time |
| Testing | 10 min | Test suites vary |
| Review | 5 min | Quick quality check |
| Documentation | 5 min | Straightforward updates |

### Subprocess Timeouts
```python
# All subprocess calls have timeout protection
result = subprocess.run(
    cmd,
    timeout=300,  # 5 minute default
    capture_output=True
)
```

### Graceful Timeout Handling
```
Timeout reached for implementation phase
├── Saving current progress
├── Committing partial changes
├── Updating state file
├── Posting timeout notice
└── Adding needs-build label
```

---

## Self-Healing Behaviors

### Test Failure Auto-Fix
```
Test failed: test_user_creation
├── Analyzing failure message
├── Identifying likely cause
├── Attempting fix (attempt 1/3)
├── Re-running tests
└── Success! Continuing workflow
```

### Merge Conflict Resolution
```
Merge conflict detected
├── Pulling latest from main
├── Analyzing conflicts
├── Attempting auto-resolution
├── If simple: resolve and continue
└── If complex: notify human
```

### Lint/Format Auto-Fix
```
Lint errors detected
├── Running auto-formatter
├── Applying suggested fixes
├── Committing fixes
└── Continuing workflow
```

---

## Human Escalation

Some failures require human intervention:

### Automatic Escalation Triggers
- 3+ consecutive failures on same issue
- Security-related errors
- Merge conflicts on protected files
- Missing required permissions

### Escalation Actions
1. Add `needs-human` label
2. Post detailed summary
3. Tag repository maintainers
4. Stop automatic retries

### Example Escalation
```markdown
🚨 **Human Intervention Required**

This issue has failed 3 times with similar errors.

**Failure Pattern:**
All attempts fail at test phase with database
connection errors. This may indicate:
- Missing test database setup
- Environment configuration issue
- Network/firewall problem

**Suggested Actions:**
1. Check database connectivity
2. Verify test environment config
3. Review recent infrastructure changes

**To resume after fixing:**
Remove `needs-human` label and add `needs-test`
```

---

## Monitoring & Alerting

### Health Check Endpoint
```bash
curl http://localhost:8001/health

{
  "status": "healthy",
  "service": "adw-webhook-trigger",
  "health_check": {
    "success": true,
    "warnings": ["High failure rate in last hour"],
    "errors": []
  }
}
```

### Failure Rate Monitoring
```
Normal: < 10% failure rate
Warning: 10-25% failure rate
Critical: > 25% failure rate
```

### Alert Conditions
- Webhook server down
- GitHub API unreachable
- Disk space < 1GB
- Failure rate spike

---

## Best Practices for Resilient Issues

### Issue Authors Can Help
1. **Clear acceptance criteria** - Reduces planning failures
2. **Specific file references** - Helps conflict detection
3. **Appropriate scope** - Don't overload single issue
4. **Test instructions** - Helps testing phase

### Good Issue Example
```markdown
Title: Add email validation to signup form

## Description
Validate email format before submission.

## Files to Modify
- `src/components/SignupForm.tsx`
- `src/utils/validation.ts`

## Acceptance Criteria
- [ ] Email must contain @ symbol
- [ ] Show inline error message
- [ ] Disable submit until valid

## Test Cases
- Invalid: "notanemail"
- Invalid: "missing@"
- Valid: "user@example.com"
```

---

*For architecture details, see ARCHITECTURE.md*
