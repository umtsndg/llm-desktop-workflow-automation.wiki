# Project Plan  

## Important Dates

- **Milestone 1 – Midterm Report:** 30 March 2026  
- **Milestone 2 – Final Report & Poster Presentation:** 11 June 2026  

---

# Milestone 1 — Architecture & Initial Prototype  
**Deadline: 30 March 2026**

## Objective
Define the system clearly and demonstrate a basic working prototype.

## What Must Be Completed

### 1. Research & Problem Definition
- Clear problem statement
- Literature and tool review (LLM agents, RPA, UI automation)
- Comparison with tools like UI-TARS, Bytebot, UiPath, UI.Vision

### 2. System Architecture Design
- Modular architecture:
  - LLM Reasoning Layer
  - Execution Layer
  - Recording Layer
  - Memory / Retrieval Layer
- Defined action schema (structured format for actions)
- Defined workflow storage format

### 3. Initial Working Prototype
- Prompt → LLM plan → Desktop execution
- At least **1 working workflow**
- Basic logging system

### 4. Evaluation Plan
- Define measurable metrics:
  - Execution time
  - Success rate
  - Number of LLM calls
- Define experimental setup for final phase

## Midterm Deliverables
- Midterm report
- Architecture diagram
- Initial prototype demo
- Clear roadmap to final system

---

# Milestone 2 — Workflow Learning, Reuse & Evaluation  
**Deadline: 11 June 2026**

## Objective
Demonstrate reusable workflow learning and measurable performance improvement.

## What Must Be Completed

### 1. Semantic Workflow Recording
- Store structured workflows persistently
- Avoid raw coordinate-only storage
- Robust to minor UI changes

### 2. Deterministic Replay Engine
- Replay recorded workflows
- Detect execution failure
- Fallback to LLM if replay fails

### 3. Task Similarity Matching
- Implement embedding-based or structured similarity detection
- Retrieve best matching workflow
- Define confidence threshold

### 4. Hybrid Execution Strategy
- Replay-first approach
- LLM fallback
- Update recordings after successful repair

### 5. Experimental Evaluation
- Test on at least **3 representative workflows**
- Compare:
  - LLM-only execution
  - Replay-based execution
- Provide quantitative results:
  - Speed improvement
  - LLM call reduction
  - Reliability comparison

### 6. Final Documentation & Presentation
- Final thesis/report
- Poster with:
  - Architecture overview
  - Workflow lifecycle
  - Performance comparison
  - Research contribution summary

---

# Success Criteria

The project is considered successful if:

- The system executes multiple desktop workflows reliably.
- Previously executed tasks are reused automatically.
- Replay is measurably faster than full LLM reasoning.
- The system clearly demonstrates learning-from-execution capability.