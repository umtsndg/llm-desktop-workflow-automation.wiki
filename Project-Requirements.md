# Desktop Workflow Automation with LLMs – Project Requirements

---

## 1. Functional Requirements

### 1.1 Natural Language Task Input
- The system shall accept desktop task descriptions in natural language.
- The system shall interpret user intent using an LLM.

### 1.2 Desktop Task Execution
- The system shall execute tasks on a Windows personal computer (may change later).
- The system shall interact with:
  - Mouse
  - Keyboard
  - UI elements (buttons, text fields, menus)
- The system shall support multi-step workflows across applications.

### 1.3 LLM-Based Planning
- The system shall use an LLM to:
  - Decompose high-level goals into actionable steps.
  - Reason about UI state.
  - Handle multi-step task logic.
- The LLM shall act as the planning and reasoning component.

### 1.4 Semantic Workflow Recording
- The system shall record successful task executions.
- Recordings must be semantic (e.g., “Click button labeled Download”).
- The system shall avoid storing raw screen coordinates as primary representation.
- Recordings must remain robust to:
  - Window resizing
  - Minor UI shifts
  - Small visual changes

### 1.5 Workflow Reuse
- The system shall detect when a new task is similar to a previously executed task.
- The system shall reuse recorded workflows when possible.
- Reused workflows shall execute deterministically without full LLM re-planning.

### 1.6 Fallback Mechanism
- If replay fails, the system shall:
  - Fall back to LLM reasoning.
  - Repair or update the workflow.
  - Store improved execution for future reuse.

---

## 2. Non-Functional Requirements

### 2.1 Target Platform
- The system shall operate on Windows OS.
- The system shall run on a personal desktop computer.

### 2.2 Performance
- Replayed workflows shall execute faster than LLM-planned workflows.
- Reuse shall reduce:
  - Latency
  - API cost
  - LLM dependency

### 2.3 Reliability
- The system shall handle minor UI changes.
- The system shall log execution traces.
- The system shall support deterministic replay for repeated tasks.

### 2.4 Modularity
The system shall be architected with clear separation of:
- Reasoning Layer (LLM)
- Execution Layer (Automation Engine)
- Recording & Memory Layer
- Matching / Retrieval Layer

---

## 3. Scope Constraints

### 3.1 In-Scope
- Repeated desktop workflows
- Limited number of representative task types
- Demonstration prototype

### 3.2 Out-of-Scope
- Arbitrary one-off tasks with no reuse objective
- Security-sensitive operations:
  - Password handling
  - Financial transactions
  - System-level configuration changes

---

## 4. Technical Requirements

### 4.1 LLM Integration
- The system shall support:
  - Cloud-based LLMs (e.g., OpenAI)
  - Optional local LLM backends
- The LLM shall generate structured action outputs.

### 4.2 Desktop Automation Interface
- The system shall use one or more of:
  - Windows UI Automation (UIA)
  - Python-based automation libraries
  - Mouse/keyboard event simulation as fallback

### 4.3 Workflow Storage
- Recorded workflows shall be:
  - Persistently stored
  - Searchable
  - Versionable (optional improvement)
- Workflows shall be represented in structured form (JSON or equivalent).

### 4.4 Task Similarity Detection
- The system shall implement:
  - Prompt embedding or similarity matching
  - Retrieval of best-matching recorded workflow

---

## 5. Evaluation Requirements

The project shall demonstrate:

1. Successful first-time LLM-driven execution.
2. Correct semantic recording of workflow.
3. Successful reuse of workflow on similar request.
4. Measurable improvement in:
   - Execution speed
   - Reliability
   - Reduced LLM usage

---

## 6. Deliverables

- Working prototype system
- Demonstration across multiple applications
- Evaluation results
- Technical documentation
- Graduation thesis/report

---

## 7. Core Research Requirement

The system must answer the central research question:

> Can an LLM-based system learn desktop workflows from execution and reliably reuse them for future tasks?

The implementation must clearly demonstrate:
- Learning from execution
- Workflow abstraction
- Reusable semantic automation