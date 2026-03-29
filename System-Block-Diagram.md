# System Block Diagram

This page presents a high-level block diagram of the system, focusing on the main components and their relationships.

```mermaid
flowchart LR
    U[User] --> CLI[CLI / Runner]
    CLI --> AG[Iterative Desktop Agent]
  AG --> LLM[LLM Backend / GPT 5.1]
    AG --> PER[Perception & Screenshot Capture]
    AG --> OPS[Desktop Operators]

    OPS --> NUTJS[NutJsDesktopOperator]
    OPS --> REC[RecordingDesktopOperator]

    NUTJS --> OS[Windows OS & Apps]
    REC --> WF[Recorded Workflows]

    AG --> WF_STORE[(Workflow Store & Retrieval)]
    AG --> LOGS[(Logs / Reports)]
```

## Description

- **User** issues natural language tasks via the CLI.
- **CLI / Runner** invokes the **Iterative Desktop Agent** for each task.
- The **Iterative Desktop Agent**:
  - Calls the **LLM Backend (GPT-5.1)** for planning.
  - Uses **Perception & Screenshot Capture** to observe the desktop.
  - Sends actions to **Desktop Operators**.
- **NutJsDesktopOperator** executes low-level keyboard/mouse actions against **Windows OS & Apps**.
- **RecordingDesktopOperator** wraps another operator to record steps as **Recorded Workflows**.
- **Workflow Store & Retrieval** provides previously recorded workflows for reuse.
- **Logs / Reports** capture execution traces and experiment reports available in the wiki.

For a more detailed, layered architecture view, see the [System-Architecture-Diagram](System-Architecture-Diagram.md) page.
