# Architecture Diagrams

Visual representations of the Agentic Server architecture.

---

## System Overview

```mermaid
flowchart TB
    subgraph Triggers["Trigger Layer"]
        GH[GitHub Webhooks]
        NT[Notion Polling]
        CR[Cron Scheduler]
    end

    subgraph Core["Workflow Engine"]
        DM[Domain Manager]
        WE[Workflow Engine]
        AR[Agent Runtime]
    end

    subgraph Output["Output"]
        BR[Git Branches]
        PR[Pull Requests]
        CM[Issue Comments]
    end

    GH --> DM
    NT --> DM
    CR --> DM
    DM --> WE
    WE --> AR
    AR --> BR
    AR --> PR
    AR --> CM
```

---

## Workflow Phases

```mermaid
flowchart LR
    A[Issue Created] --> B[Planning]
    B --> C[Implementation]
    C --> D[Testing]
    D --> E[Review]
    E --> F[Documentation]
    F --> G[Ship/PR]

    style A fill:#e1f5fe
    style G fill:#c8e6c9
```

---

## Domain Queue Flow

```mermaid
sequenceDiagram
    participant I as Issue
    participant D as Domain Manager
    participant Q as Queue
    participant W as Workflow

    I->>D: New issue arrives
    D->>D: Detect domain
    alt Domain available
        D->>W: Start workflow
        W->>D: Mark active
    else Domain busy
        D->>Q: Add to queue
        D->>I: Post "queued" comment
    end

    W->>D: Workflow complete
    D->>Q: Check queue
    Q->>D: Next issue
    D->>W: Start next workflow
```

---

## State Machine

```mermaid
stateDiagram-v2
    [*] --> Queued: Issue detected
    Queued --> Planning: Domain available
    Planning --> Building: Spec complete
    Building --> Testing: Code written
    Testing --> Building: Tests fail
    Testing --> Reviewing: Tests pass
    Reviewing --> Documenting: Review pass
    Documenting --> Shipping: Docs updated
    Shipping --> [*]: PR created

    Planning --> Failed: Error
    Building --> Failed: Error
    Testing --> Failed: Error
    Failed --> Planning: Retry
```

---

## Component Architecture

```mermaid
graph TB
    subgraph Triggers
        TW[trigger_webhook.py]
        TC[trigger_cron.py]
        TN[trigger_notion.py]
    end

    subgraph Modules
        AL[auto_labeling.py]
        CD[conflict_detection.py]
        DQ[domain_queue.py]
        GH[github.py]
        ST[state.py]
        AG[agent.py]
    end

    subgraph Workflows
        SDLC[adw_sdlc_iso.py]
        PATCH[adw_patch_iso.py]
        MULTI[adw_multi_repo_iso.py]
        SCOUT[adw_scout_iso.py]
    end

    TW --> AL
    TW --> CD
    TW --> DQ

    DQ --> SDLC
    DQ --> PATCH
    DQ --> MULTI
    DQ --> SCOUT

    SDLC --> AG
    PATCH --> AG
    MULTI --> AG
    SCOUT --> AG

    AG --> GH
    AG --> ST
```

---

## Data Flow: Issue to PR

```mermaid
flowchart TD
    A[GitHub Issue] --> B{Bot Comment?}
    B -->|Yes| Z[Ignore]
    B -->|No| C[Auto-Label]
    C --> D{Domain Available?}
    D -->|No| E[Add to Queue]
    E --> F[Wait for Release]
    F --> D
    D -->|Yes| G[Conflict Check]
    G --> H{Conflicts?}
    H -->|Yes| I[Post Warning]
    I --> J[Start Workflow]
    H -->|No| J
    J --> K[Create Worktree]
    K --> L[Run Phases]
    L --> M[Create PR]
    M --> N[Release Domain]
    N --> O[Trigger Next in Queue]
```

---

## Worktree Isolation

```mermaid
graph TB
    subgraph Main["Main Repository"]
        M[main branch]
    end

    subgraph W1["Worktree: adw-123"]
        B1[feat/issue-10]
        F1[Agent working on Issue #10]
    end

    subgraph W2["Worktree: adw-456"]
        B2[feat/issue-15]
        F2[Agent working on Issue #15]
    end

    subgraph W3["Worktree: adw-789"]
        B3[fix/issue-20]
        F3[Agent working on Issue #20]
    end

    M -.-> W1
    M -.-> W2
    M -.-> W3

    style W1 fill:#e3f2fd
    style W2 fill:#f3e5f5
    style W3 fill:#e8f5e9
```

---

## Failure Recovery

```mermaid
flowchart TD
    A[Phase Execution] --> B{Success?}
    B -->|Yes| C[Next Phase]
    B -->|No| D{Retry Count < 3?}
    D -->|Yes| E[Log Error]
    E --> F[Attempt Fix]
    F --> A
    D -->|No| G[Save State]
    G --> H[Post Error Comment]
    H --> I[Add Retry Label]
    I --> J[Release Domain]
    J --> K[Wait for Human/Retry]
    K --> A
```

---

## Multi-Repository Flow

```mermaid
sequenceDiagram
    participant E as External Repo
    participant W as Webhook
    participant R as Registry
    participant A as Agent
    participant G as Git

    E->>W: Issue created
    W->>R: Lookup repo config
    R->>W: Return clone URL, settings
    W->>A: Start multi-repo workflow
    A->>G: Clone external repo
    A->>A: Run SDLC phases
    A->>G: Push to external repo
    A->>E: Create PR
```

---

## Auto-Labeling Logic

```mermaid
flowchart TD
    A[New Issue] --> B[Extract Title + Body]
    B --> C{Contains Domain Keywords?}
    C -->|dashboard, ui, chart| D[domain:dashboard]
    C -->|webhook, cron, trigger| E[domain:triggers]
    C -->|workflow, adw, agent| F[domain:workflows]
    C -->|api, database, backend| G[domain:backend]

    B --> H{Complexity Signals?}
    H -->|fix, typo, small| I[simple]
    H -->|feature, implement| J[medium]
    H -->|architecture, migrate| K[complex]

    B --> L{Has Clear Structure?}
    L -->|Acceptance criteria, tasks| M[agent-ready]
    L -->|Questions, discussion| N[No label]

    D --> O[Apply Labels]
    E --> O
    F --> O
    G --> O
    I --> O
    J --> O
    K --> O
    M --> O
```

---

*Note: These diagrams use Mermaid syntax and render on GitHub automatically.*
