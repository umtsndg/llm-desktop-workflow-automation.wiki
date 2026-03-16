# System Architecture Diagram
The system architecture diagram and its code as follows:
<img width="1805" height="3754" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/96797a55-3b62-4de3-aa44-41dff155f759" />
```
flowchart TB
    A1[Application Layer]
    U[User Prompt / Natural Language Task] --> O[Orchestrator]
    O --> P[Task Preprocessor]
    P --> R[Memory and Retrieval]
    R --> S{Matching workflow found?}

    A2[Intelligence Layer]
    S -- Yes --> W[Workflow Selector]
    W --> RE[Deterministic Replay Engine]
    S -- No --> L[LLM Reasoning Engine]
    L --> V[UI Perception and Context Builder]
    V --> PL[Planner]
    PL --> AS[Action Schema Translator]

    A3[Execution and Learning Layer]
    RE --> EX[Execution Layer]
    AS --> EX
    EX --> AG[Desktop Automation Agent]
    AG --> OS[Operating System and Applications]
    OS --> FB[Runtime Feedback]
    FB --> MON[Execution Monitor]
    MON -- Replay failed --> L
    MON -- Planned action failed / UI changed --> V
    MON -- Success --> REC[Recording Layer]
    REC --> SW[Semantic Workflow Builder]
    SW --> DB[(Workflow Store)]
    FB --> LOG[(Logs and Traces)]
    LOG --> EVAL[Evaluation Module]
    DB --> EVAL
```