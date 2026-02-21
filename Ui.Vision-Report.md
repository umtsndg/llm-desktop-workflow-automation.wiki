# UI.Vision Desktop Automation Report

## 1. How These Tools Work

UI.Vision performs desktop automation through a companion native component called **XModules**.  
The browser extension sends commands to XModules, which then interacts with the operating system.

Desktop automation works using:

- **Mouse & keyboard injection** via Windows OS APIs (e.g., SendInput).
- **Image-based template matching** using OpenCV-style correlation.
- **OCR (Optical Character Recognition)** using Tesseract to detect on-screen text.
- **Process execution** using system-level calls (e.g., launching applications).

The system does not inspect application internals. It interacts only with visible pixels and simulated input events.

When the `aiPrompt` command is used, UI.Vision sends a request to an external LLM API and stores the response in a macro variable. The LLM is not part of the execution engine; it is used only for reasoning and decision support.

---

## 2. How They Can Be Improved

Current limitations:

- Image matching is sensitive to UI changes.
- DPI scaling and resolution changes reduce reliability.
- Animations can interfere with template detection.
- OCR can be slow and error-prone.
- No direct access to UI element hierarchy (no Windows UI Automation tree).

Possible improvements:

- Hybrid automation combining pixel vision with Windows UI Automation APIs.
- Adaptive template matching with dynamic threshold adjustment.
- State-aware execution (tracking application states explicitly).
- Local LLM integration to avoid API dependency and latency.
- Smarter retry and fallback mechanisms.
- Feature-based matching instead of pure template matching for robustness.

---

## 3. Do They Work Offline via Recordings?

Yes, deterministic macros work completely offline.

Recorded workflows:
- Store commands such as XClick, XType, and visualSearch.
- Replay input events and image searches without internet connection.
- Do not require external services unless `aiPrompt` is used.

However:
- Vision-based recordings rely on visual similarity.
- Any UI change may require re-recording screenshots.
- Recordings do not adapt unless conditional logic is added.

If `aiPrompt` is used:
- Internet access (or local LLM server) is required.
- Execution is no longer fully offline.

In summary:
- Basic desktop automation works offline.
- AI-enhanced automation depends on external model access unless a local model is configured.