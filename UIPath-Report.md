# Mini Report — UiPath + Ui.Vision (How They Work, LLM Usage, Recordings, Offline, and Relation to Our Project)

## 1) UiPath: How It Works (Internal Mechanics)

### 1.1 Workflow-first architecture
- UiPath Studio is a visual editor that produces **XAML workflows** (Windows Workflow Foundation style).
- The **Robot** loads the workflow graph and executes activities deterministically (timeouts, retries, exception handling, logging).

### 1.2 UI interaction layers (how elements are found)
UiPath typically interacts with UI using:
- **Windows UI Automation (UIA) / accessibility tree** for desktop apps (selectors describe windows + controls).
- **Browser extension + native messaging host** for Chrome/Edge/Firefox to locate DOM elements and execute actions.
- **Computer Vision (CV)** (image-based targeting) when selectors are unreliable (Citrix/RDP/remote surfaces).

### 1.3 Modern UI Automation (UIAutomationNext)
- Modern activities run parts of UI automation through an **out-of-process host** for isolation/stability.
- This is why missing/incorrect runtime components can break execution even when Studio opens fine.

---

## 2) UiPath: Where LLMs Fit (and where they don’t)

### 2.1 Not used in core “click/type/selectors”
- Standard UI automation (selectors/CV/OCR-based steps you design) is **not LLM-driven**.
- It is deterministic matching + OS/browser driver calls.

### 2.2 Used in “GenAI” features and connectors
UiPath uses LLMs in optional product layers (examples):
- **Autopilot / GenAI assistants** (prompt → suggestions, workflow generation, text generation).
- **Integration Service – OpenAI connector** (cloud API calls to OpenAI models inside automations).
  - Source: UiPath docs (OpenAI connector)  
    https://docs.uipath.com/integration-service/automation-cloud/latest/user-guide/uipath-openai-openai

**Key point:** LLMs are typically an *add-on* service for generation/extraction—not the core UI driver.

---

## 3) UiPath: Offline & “Recordings”

### 3.1 Does it work offline?
Often **yes**, if:
- You run locally (Attended) and don’t rely on cloud services (Orchestrator, cloud AI, external APIs).
- Required packages are already installed/cached.

### 3.2 What “recording” means in UiPath
- Recording is mainly a **macro-style authoring aid**: it generates a sequence of activities + selectors.
- Replay robustness depends on selector quality; UI drift (dynamic IDs/layout changes) can still break replays.

---

## 4) Ui.Vision RPA: How It Works (Internal Mechanics)

### 4.1 Macro engine (Selenium IDE style + flow control)
- Ui.Vision runs macros consisting of commands (open, click, type, storeText, if/while, etc.).
- It supports **flow control** (if/else, while, gotoIf) within the macro language.
  - Source: Ui.Vision manual  
    https://ui.vision/rpa/docs

### 4.2 Web vs “Real user” interaction modes
- For web automation it can operate:
  - via DOM-level actions (Selenium-style)
  - or **real user simulation** commands like **XClick/XMove** (mouse events that behave like a human click)
  - Source: XClick docs  
    https://ui.vision/rpa/docs/xclick

### 4.3 Desktop automation via XModules
- For image/OCR/desktop-level operations, Ui.Vision uses **XModules** (native helper modules).
  - Source: XModules overview  
    https://ui.vision/rpa/x

### 4.4 OCR and local processing
- Ui.Vision includes **local OCR engines** and states OCR can run locally (no data sent to cloud) for its OCR commands.
  - Source: OCR docs  
    https://ui.vision/rpa/docs/ocr

---

## 5) Ui.Vision: LLM Usage (AI Commands) + Recordings

### 5.1 Built-in AI commands (LLM integration)
Ui.Vision introduced AI commands such as:
- **aiPrompt** (LLM text prompting within a macro)
- **aiScreenXY** and newer “computer use” style AI commands (model-assisted UI actions)
Ui.Vision’s AI page states these AI commands use **Anthropic Claude API** and require an API key.
- Source: AI commands overview  
  https://ui.vision/ai
- Source: aiPrompt documentation  
  https://ui.vision/ai/prompt

**Important:** This is not the default macro engine; it’s an **optional AI layer** that calls a hosted LLM service.

### 5.2 Recordings in Ui.Vision
- Ui.Vision is a macro recorder: it records browser steps into a command list and replays them.
- Users often refine recordings by editing recorded commands, images, and targets (record → edit → replay).
  - (See also Ui.Vision’s “record/replay” tooling ecosystem pages such as SeeShell docs)  
    https://ui.vision/seeshell/docs

---

## 6) Ui.Vision: Offline execution & recordings

### 6.1 Can Ui.Vision run offline?
- Macros can run locally without cloud services, **but** capabilities depend on:
  - whether you need **XModules** (desktop/OCR/image commands)
  - whether you use **AI commands** (these require an internet connection to the LLM API)
- The Ui.Vision forum includes guidance on offline installation and challenges around XModules offline setup.
  - Source: offline installation discussion  
    https://forum.ui.vision/t/offline-use-how-to-install-ui-vision-rpa-on-a-machine-without-internet-access/9270

### 6.2 Offline vs AI
- **Recorded macros (selectors/images/OCR) → can be offline**
- **aiPrompt / AI “computer use” → online** (needs API access)

---

## 7) How These Relate to *Our Project* (LLM-based Desktop Workflow Automation)

### 7.1 Our project goal (what we add)
We want a system that:
1) Takes a **natural language task prompt** (intent)
2) Uses an **LLM to plan actions** (a tool-using agent)
3) Executes actions on the desktop
4) **Records the successful workflow**
5) On future similar prompts, **reuses the recording** (fast + cheap + reliable), with fallback to the agent when the replay fails.

### 7.2 Relationship to UiPath
- UiPath excels at deterministic execution once the workflow is explicitly defined.
- LLM usage in UiPath is usually “sidecar” (generation/extraction), not the default driver.
**What we borrow:**
- Robust execution primitives, retries/timeouts, clear activity model.
**What we extend:**
- Intent-to-plan layer + memory + automatic reuse of successful executions.

### 7.3 Relationship to Ui.Vision
- Ui.Vision is closer to the “record → replay” idea (macro recorder).
- It also has explicit AI commands (aiPrompt / AI computer-use features) that resemble agentic assistance.
**What we borrow:**
- Fast recording UX, editable step lists, lightweight replay model.
**What we extend:**
- Smarter generalization: parameterizing recordings, detecting variants, and auto-repairing steps.
- A retrieval layer: map new prompts to best-matching past recordings.

### 7.4 Improvement direction (core novelty)
Compared to both tools, our project’s “thesis hook” is:
- **LLM as planner + recording as cache**
- **Self-healing replay**: use multi-signal matching (UIA + OCR + vision) and update stored steps safely
- **Offline-first option**: keep replay local; only call LLM when needed (and optionally run local models)

---

## 8) Summary Table

| Tool      | Core Engine | Recording | LLM Use | Works Offline via Recordings? |
|-----------|------------|-----------|---------|-------------------------------|
| UiPath    | Workflow + selectors + drivers | Yes (authoring aid) | Yes (Autopilot/GenAI connectors; optional) | Often yes (if no cloud dependencies) |
| Ui.Vision | Macro runner + DOM + XModules | Yes (macro recorder) | Yes (aiPrompt / AI commands via Claude API; optional) | Yes for replay; AI features require internet |
| Our Project | LLM planner + executor + recording reuse | Yes (first-class “cache”) | Yes (core planning/repair) | Goal: yes (replay offline; LLM only on demand) |