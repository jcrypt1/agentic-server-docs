# Architecture Deep Dive

This document explains the technical architecture of Agentic Server and the reasoning behind key design decisions.

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              AGENTIC SERVER                                   │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐      │
│  │   GitHub    │   │   Notion    │   │    Cron     │   │  Webhooks   │      │
│  │  Webhooks   │   │  Polling    │   │  Scheduler  │   │   (8001)    │      │
│  └──────┬──────┘   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘      │
│         │                 │                 │                 │              │
│         └────────────────┬┴─────────────────┴─────────────────┘              │
│                          │                                                   │
│                          ▼                                                   │
│              ┌───────────────────────┐                                       │
│              │    DOMAIN MANAGER     │                                       │
│              │  ┌─────────────────┐  │                                       │
│              │  │ Queue per domain│  │                                       │
│              │  │ Conflict detect │  │                                       │
│              │  │ Auto-sequencing │  │                                       │
│              │  └─────────────────┘  │                                       │
│              └───────────┬───────────┘                                       │
│                          │                                                   │
│                          ▼                                                   │
│              ┌───────────────────────┐                                       │
│              │   WORKFLOW ENGINE     │                                       │
│              │  ┌─────────────────┐  │                                       │
│              │  │ adw_sdlc_iso    │  │  Full SDLC pipeline                   │
│              │  │ adw_patch_iso   │  │  Quick fixes                          │
│              │  │ adw_multi_repo  │  │  External repositories                │
│              │  │ adw_scout_iso   │  │  Proactive scanning                   │
│              │  └─────────────────┘  │                                       │
│              └───────────┬───────────┘                                       │
│                          │                                                   │
│                          ▼                                                   │
│              ┌───────────────────────┐                                       │
│              │    AGENT RUNTIME      │                                       │
│              │  ┌─────────────────┐  │                                       │
│              │  │ Git worktree    │  │  Isolated execution                   │
│              │  │ State machine   │  │  Progress tracking                    │
│              │  │ Template engine │  │  Slash commands                       │
│              │  │ Tool access     │  │  Bash, files, git                     │
│              │  └─────────────────┘  │                                       │
│              └───────────┬───────────┘                                       │
│                          │                                                   │
│                          ▼                                                   │
│              ┌───────────────────────┐                                       │
│              │       OUTPUT          │                                       │
│              │  • Git branches       │                                       │
│              │  • Pull requests      │                                       │
│              │  • Issue comments     │                                       │
│              │  • Spec documents     │                                       │
│              └───────────────────────┘                                       │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Key Components

### 1. Trigger Layer

The system watches for work through multiple channels:

| Trigger | Port | Mechanism | Use Case |
|---------|------|-----------|----------|
| Webhook | 8001 | GitHub POST events | Real-time issue/comment detection |
| Cron | - | Polling every 20s | Fallback for missed webhooks |
| Notion | - | API polling every 15s | Task management integration |

**Design Decision:** We support multiple trigger mechanisms because webhooks can be unreliable (GitHub occasionally drops events). Cron polling acts as a safety net.

### 2. Domain Manager

Prevents merge conflicts by queuing issues that touch the same code areas:

```
Domain: "backend"
├── Active: Issue #42 (in progress)
└── Queue: [Issue #45, Issue #47]

Domain: "frontend"
└── Active: Issue #43 (in progress)
```

**Domains are detected automatically** from:
- Issue labels (`domain:backend`, `domain:frontend`)
- Keywords in title/body
- File paths mentioned in issue

**Design Decision:** Domain-based queuing is simpler than file-level locking and catches most real conflicts. We chose advisory warnings over hard blocking for edge cases.

### 3. Workflow Engine

Routes issues to appropriate execution patterns:

| Workflow | Phases | Best For |
|----------|--------|----------|
| `adw_sdlc_iso` | Plan → Build → Test → Review → Document → Ship | New features, complex changes |
| `adw_patch_iso` | Build → Test | Quick fixes, typos |
| `adw_plan_iso` | Plan only | Architecture exploration |
| `adw_multi_repo_iso` | Full SDLC | External repositories |
| `adw_scout_iso` | Scan → Report | Proactive codebase analysis |

**Design Decision:** Isolated workflows (`_iso` suffix) run in separate git worktrees. This allows parallel execution without conflicts but requires more disk space.

### 4. Agent Runtime

Each agent instance:

1. **Creates isolated worktree** - Fresh copy of repo at specific commit
2. **Loads state machine** - Tracks progress through phases
3. **Executes templates** - Slash commands define agent behavior
4. **Manages git operations** - Commits, pushes, creates PRs

**State is persisted** to `agents/{adw_id}/adw_state.json` allowing:
- Resume after interruption
- Progress monitoring
- Failure analysis

---

## Data Flow: Issue to Pull Request

```
1. Issue Created          GitHub sends webhook to /gh-webhook
         │
         ▼
2. Auto-Labeling          Analyze title/body, add domain/complexity labels
         │
         ▼
3. Domain Check           Is domain available? Queue if busy
         │
         ▼
4. Conflict Detection     Predict files, check against active workflows
         │
         ▼
5. Workflow Selection     Based on labels, content, or explicit trigger
         │
         ▼
6. Worktree Creation      git worktree add agents/{adw_id}/worktree
         │
         ▼
7. Planning Phase         Claude analyzes issue, creates spec
         │
         ▼
8. Implementation         Claude writes code following spec
         │
         ▼
9. Testing Phase          Run tests, fix failures
         │
         ▼
10. Review Phase          Self-review for quality
         │
         ▼
11. PR Creation           git push, gh pr create
         │
         ▼
12. Cleanup               Remove worktree, release domain
```

---

## File Structure

```
/opt/agentic_server/
├── adws/                      # AI Developer Workflow system
│   ├── adw_modules/           # Core modules
│   │   ├── agent.py           # Template execution
│   │   ├── auto_labeling.py   # Issue analysis
│   │   ├── conflict_detection.py
│   │   ├── domain_queue.py    # Domain management
│   │   ├── github.py          # GitHub API wrapper
│   │   ├── state.py           # ADW state machine
│   │   └── workflow_*.py      # Workflow operations
│   ├── adw_triggers/          # Event handlers
│   │   ├── trigger_webhook.py # FastAPI webhook server
│   │   ├── trigger_cron.py    # Polling scheduler
│   │   └── trigger_notion.py  # Notion integration
│   ├── adw_tests/             # Test suite
│   └── *.py                   # Workflow scripts
├── .claude/
│   └── commands/              # Slash command templates
├── agents/                    # Runtime agent directories
│   └── {adw_id}/
│       ├── adw_state.json     # State persistence
│       ├── worktree/          # Git worktree
│       └── logs/              # Execution logs
├── specs/                     # Generated specifications
└── registry.yaml              # External repo configuration
```

---

## Design Decisions

### Why Git Worktrees?

**Problem:** Multiple agents working on same repo = merge conflicts and race conditions.

**Considered:**
1. Sequential processing only
2. File-level locking
3. Git worktrees

**Chose worktrees because:**
- True isolation - each agent has complete repo copy
- Parallel execution - multiple agents work simultaneously
- Standard git - no custom tooling needed
- Easy cleanup - `git worktree remove`

**Tradeoff:** Uses more disk space (~50-100MB per active agent)

### Why Domain-Based Queuing?

**Problem:** Two agents modifying same files = merge conflicts.

**Considered:**
1. No coordination (let conflicts happen)
2. File-level locking
3. Domain/area-based queuing

**Chose domain queuing because:**
- Simple to implement and understand
- Catches 90%+ of real conflicts
- Allows parallel work on unrelated areas
- Labels provide explicit control

**Tradeoff:** Coarse granularity may over-queue sometimes

### Why Claude as the Agent Engine?

**Considered:**
1. GPT-4
2. Claude
3. Open source models
4. Hybrid approach

**Chose Claude because:**
- Best code generation quality in testing
- Excellent at following complex instructions
- Strong reasoning for planning phase
- Reliable API with good rate limits

**Tradeoff:** API costs, vendor lock-in

### Why Isolated Workflows?

**Problem:** Original workflows modified main repo directly = dangerous.

**Solution:** All production workflows end with `_iso` and:
- Create dedicated worktree
- Never modify main working directory
- Clean up on completion

**Benefit:** Can safely interrupt or kill any workflow without repo corruption.

---

## Scaling Considerations

### Current Limits
- ~3-5 concurrent agents (disk I/O bound)
- Single server deployment
- Sequential processing per domain

### Future Scaling Options
1. **Worker Pool** - Distribute agents across multiple machines
2. **Cloud Worktrees** - Use cloud storage for worktrees
3. **Smarter Queuing** - File-level conflict detection
4. **Caching** - Share common dependencies across worktrees

---

## Security Model

### Agent Capabilities
- Read/write files in worktree only
- Execute bash commands (sandboxed)
- Git operations (push to feature branches)
- GitHub API (issue comments, PR creation)

### Restrictions
- Cannot push to main/master directly
- Cannot access secrets outside .env
- Cannot modify system files
- Cannot access network beyond allowed APIs

### Audit Trail
- All changes via git commits
- Issue comments document progress
- State files record decisions
- Logs capture execution details

---

*For implementation details, see the source code in the private repository.*
