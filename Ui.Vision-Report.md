# UI.Vision Desktop Automation Report

## 1. How UI.Vision Works

UI.Vision is a browser-based automation tool that extends into desktop automation through a native companion program called **XModules**.

The system operates in three layers:

1. **Macro Layer (Browser Extension)**
   - Parses commands (click, type, if, while, etc.)
   - Handles logic and flow control
   - Sends execution instructions to XModules

2. **Execution Layer (XModules)**
   - Injects mouse and keyboard input using Windows APIs (e.g., SendInput)
   - Captures screen images
   - Performs template matching (OpenCV-style)
   - Performs OCR using Tesseract
   - Launches applications via system-level calls

3. **Operating System Layer**
   - Receives input events
   - Executes applications
   - Renders UI for image recognition

UI.Vision does not inspect application internals or access the Windows UI hierarchy. It interacts purely with visible screen pixels and simulated input events.

---

## 2. Usage of Recordings

UI.Vision allows users to record workflows:

- Mouse clicks
- Text input
- Navigation steps
- Visual targets (screenshots)

Recordings are stored as deterministic macros (JSON-based command sequences).

Example:
- `XClick | play_button.png`
- `XType | Hello`
- `visualSearch | accept.png | found`

These recordings:
- Work fully offline
- Replay the same steps reliably
- Depend on visual stability
- May break if UI changes significantly

Recordings are not semantic representations of intent. They are procedural action sequences tied to visual references.

---

## 3. Usage of LLMs in UI.Vision

UI.Vision includes the `aiPrompt` command, which enables integration with Large Language Models.

How it works:

- A prompt is sent to an external AI API (e.g., OpenAI).
- The response is stored in a macro variable.
- Macro logic can use the response for decision-making.

Example:
- Analyze a screenshot.
- Decide whether a specific button is visible.
- Generate dynamic instructions.
- Parse text or logs.

Important characteristics:

- LLMs are not part of the core execution engine.
- They do not control the mouse or keyboard directly.
- They provide reasoning and decision support.
- Internet connection is required unless a local LLM server is configured.

This creates a hybrid system:
- Deterministic execution via XModules.
- Probabilistic reasoning via LLM.

---

## 4. How These Tools Can Be Improved

Current limitations:

- Image matching is sensitive to UI changes.
- Resolution and DPI scaling affect reliability.
- OCR can be slow and inaccurate.
- No semantic understanding of UI elements.
- LLM decisions may be inconsistent or hallucinate.

Possible improvements:

- Hybrid pixel + Windows UI Automation integration.
- Feature-based image matching instead of simple template matching.
- State modeling to track application status.
- Local LLM integration for offline reasoning.
- Semantic recording (e.g., "Click button labeled Play" instead of static image match).
- Robust fallback strategies and self-healing logic.

---

## 5. Offline Capability

Deterministic macros:
- Work fully offline.
- Require no internet.
- Rely only on recorded commands and image matching.

AI-based macros:
- Require internet access (unless using a local LLM).
- Add latency and cost.
- Increase flexibility but reduce predictability.

Thus:
- Pure recordings → fully offline.
- LLM-enhanced automation → dependent on model access.

---

## 6. Relation to Our Project

Our graduation project aims to build an LLM-based desktop workflow automation system that:

1. Understands natural language instructions.
2. Executes tasks on a desktop.
3. Records workflows semantically.
4. Reuses recorded executions for repeated tasks.

UI.Vision relates to this project in the following ways:

### Similarities
- Both rely on desktop interaction through simulated input.
- Both can record workflows.
- Both aim to automate repetitive tasks.

### Differences
- UI.Vision recordings are procedural and pixel-based.
- Our project aims for semantic recording (intent-aware).
- UI.Vision uses LLMs only as optional decision support.
- Our project uses LLMs as the primary planner and learning component.

### Architectural Insight
UI.Vision can be viewed as:
- A deterministic execution engine.

Our project aims to extend this idea by:
- Using LLMs as teachers or planners.
- Converting one-time executions into reusable structured workflows.
- Detecting similarity between tasks.
- Reducing repeated LLM reasoning by reusing learned behavior.

In summary:

UI.Vision demonstrates how desktop automation can be achieved through vision and input simulation.  
Our project builds on this concept by integrating LLM-based reasoning and reusable semantic workflow learning to improve adaptability and efficiency.