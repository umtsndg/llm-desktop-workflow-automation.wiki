# UiPath Report

## 1) How UiPath Works (Internal View)

### 1.1 Studio → Workflows
- UiPath Studio is a low-code authoring tool that produces automation logic as **workflows** (internally stored as workflow definitions such as XAML).
- The design-time “activities” you drag into the canvas become an executable workflow graph.

### 1.2 Robot → Execution Engine
- The UiPath Robot runs the workflow deterministically: it executes activities in order, manages variables, handles exceptions/retries/timeouts, and emits logs/telemetry.

### 1.3 UI Automation Layer (How it finds and clicks things)
UiPath interacts with applications mainly via:
- **Selectors (UI tree / accessibility)** for desktop apps: it queries the Windows UI Automation tree and matches elements by attributes.
- **Browser automation** via a browser extension + native messaging host (for Chrome/Edge/Firefox) to locate DOM elements and perform actions.
- **Computer Vision (CV)** as a fallback when selectors are unreliable (e.g., remote desktops/Citrix), using image-based detection rather than DOM/UI trees.

### 1.4 Recording (How “recording” works internally)
- UiPath “Recording” captures a user’s actions on screen and converts them into **sequences of UI Automation activities** (low-code) or code for coded automations. :contentReference[oaicite:0]{index=0}
- There are different recording types (automatic multi-action recording vs manual single-action recording), but the output is still the same idea: **explicit steps + targets** that you can edit and parameterize. :contentReference[oaicite:1]{index=1}

---

## 2) Where UiPath Uses LLMs (and where it doesn’t)

### 2.1 Not in the core “click/type/selectors” engine
- Classic UI automation (selectors/CV/OCR-based activities you build) is not fundamentally LLM-driven; it’s deterministic matching + driver execution.

### 2.2 LLM-backed capabilities exist as add-ons (GenAI / Autopilot / Connectors)
- **Autopilot (Text-to-Workflow / Text-to-Code)**: you can generate next steps / workflows by prompting Autopilot, which generates automation structure for you to review. :contentReference[oaicite:2]{index=2}
- **OpenAI integration** (via UiPath Integration Service / marketplace connectors): enables OpenAI activities/connectors so workflows can call LLMs for tasks like generation/summarization/classification, etc. :contentReference[oaicite:3]{index=3}

**Key distinction:** In UiPath, LLMs are usually used to *assist building automations* (Autopilot) or to *process text/data inside an automation* (connectors). They are not the primary mechanism that “drives the mouse.”

---

## 3) Offline Execution and “Recordings”

### 3.1 Can UiPath run offline?
- **Attended** runs do not inherently require Orchestrator; you can run published processes locally as long as your process itself doesn’t need the internet (e.g., web calls, cloud AI). :contentReference[oaicite:4]{index=4}

### 3.2 Do recordings work offline?
- If the automation is purely local UI automation and the target applications/resources are available locally, then a recorded workflow can usually be replayed **offline**.
- Limitations are mostly about **robustness**, not connectivity: UI changes, dynamic selectors, timing issues, or different window states can break replays even offline.

---

## 4) How This Relates to Our Project (LLM-based Desktop Workflow Automation)

### 4.1 What UiPath already covers well
- A strong deterministic execution engine.
- Mature UI targeting primitives (selectors, browser extension, CV fallback).
- Recording as a fast “authoring accelerator” (record → editable step sequence). :contentReference[oaicite:5]{index=5}

### 4.2 What our project is adding (the novelty layer)
Our project is essentially an **agent + memory** layer on top of UI automation:

1) **Prompt (intent)** → LLM interprets goal  
2) LLM **plans** a sequence of actions/tool calls  
3) System executes actions on the desktop  
4) System stores a **recording as a reusable asset** (a “cache” of successful behavior)  
5) For future prompts, system **retrieves and replays** the best-matching recording first; if replay fails, it falls back to LLM repair/re-planning.

### 4.3 How UiPath maps to our architecture
- UiPath is strongest at steps (2–3) *after* the workflow is explicit.
- Autopilot helps partially with step (1–2) (text → workflow scaffolding), but it’s still typically “generate once, then you maintain.”
- Our focus is **continuous reuse + automatic replay selection + self-healing** (treat recordings as first-class, searchable, and repairable).

### 4.4 Offline angle in our project
- We can aim for “offline-first replay”: recordings run locally (fast, cheap, private).
- Only call an online LLM when needed (or optionally run a local model) — a more explicit “recording as offline cache” strategy than typical UiPath usage.

---