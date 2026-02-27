# Desktop Workflow Automation with LLMs

Welcome to the official wiki of the graduation project:

**Using Large Language Models for Desktop Workflow Automation**

---

## Project Overview

This project explores how Large Language Models (LLMs) can be used to automate desktop workflows in a way that is:

- Flexible
- Reusable
- Efficient
- Research-oriented

The system aims to:

1. Accept natural language desktop task descriptions.
2. Execute tasks using LLM reasoning.
3. Record successful executions semantically.
4. Reuse recorded workflows for similar future tasks.
5. Reduce repeated LLM reasoning through deterministic replay.

The core research question is:

> Can an LLM-based system learn desktop workflows from execution and reliably reuse them for future tasks?

---

## Architecture Vision

The system is designed as a modular architecture consisting of:

- **LLM Reasoning Layer**  
  Interprets user intent and generates structured action plans.

- **Execution Layer**  
  Executes structured actions using desktop automation tools.

- **Recording Layer**  
  Stores successful workflows in a semantic representation.

- **Memory & Retrieval Layer**  
  Matches new tasks with previously recorded workflows.

The long-term goal is to treat the LLM as a *teacher*, not a constant controller.

---

## Milestones

### Milestone 1 — Architecture & Initial Prototype  
**Due: 30 March 2026**

- Finalized requirements
- Architecture design
- Basic LLM → Desktop execution pipeline
- At least one working workflow

### Milestone 2 — Workflow Learning & Evaluation  
**Due: 11 June 2026**

- Semantic workflow recording
- Deterministic replay engine
- Task similarity matching
- Hybrid execution (Replay → LLM fallback)
- Experimental evaluation
- Final report and poster

---

## Scope

### In Scope
- Windows desktop automation
- Repeated workflows
- Research prototype implementation
- 3–5 representative workflows

### Out of Scope
- Security-sensitive operations
- Full enterprise RPA replacement
- Arbitrary one-off automation without reuse

---

## Evaluation Goals

The system will be evaluated based on:

- Execution success rate
- Speed improvement (Replay vs LLM-first)
- Reduction in LLM calls
- Robustness to minor UI changes

---


