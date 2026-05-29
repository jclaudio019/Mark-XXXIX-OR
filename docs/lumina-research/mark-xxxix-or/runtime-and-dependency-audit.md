# Runtime and Dependency Audit

## Installation Requirements
- **Language:** Python 3.11 or 3.12 (specified in README).
- **Required API Keys:** Gemini API Key, OpenRouter API Key (both are hard-required by the `SetupOverlay` in `ui.py`).
- **Optional API Keys:** None strictly required by the code, though external tools (like search) rely on OpenRouter models that may require paid credits depending on usage.

## Runtime Characteristics
- **Local-only mode:** **No.** The system fundamentally requires cloud LLM providers (Gemini for voice/logic, OpenRouter for background tasks) to function.
- **GPU/Model requirements:** None required locally. Inference is done via cloud APIs.
- **OS Assumptions:** Highly cross-platform. Extensive `if platform.system() == ...` checks exist for Windows, macOS, and Linux, particularly in file management, desktop control, and browser detection.

## External Services
- Google Gemini API (Live Voice API and standard text generation).
- OpenRouter API (Fallback model pool for text/vision).
- Google Flights (scraped via browser).
- YouTube (scraped via `requests` and `youtube_transcript_api`).

## Key Package Dependencies
*(Based on `requirements.txt` and module inspection)*
- **Core AI:** `google-genai`, `google-generativeai`
- **Automation:** `playwright` (Web), `pyautogui`, `pywinauto` (Windows Desktop), `pyscreeze` (Vision)
- **System:** `psutil`, `mss` (Screenshots), `sounddevice` (Audio in/out), `opencv-python` (Webcam)
- **UI:** `PyQt6`

## Security Risks
- **Arbitrary Code Execution:** The `_execute_generated_code` in `desktop.py` uses `exec()`. The `code_helper` and `dev_agent` write Python files to disk and execute them via `subprocess.run()`. There is no sandboxing or user approval gate.
- **Data Privacy:** Local screenshots and webcam captures are sent to Gemini for vision processing. File contents are read and sent to LLMs for summarization/editing.

## Maintenance Risks
- **Brittle Automation:** High reliance on `pyautogui` for apps like WhatsApp, Steam, and Epic Games. Any UI update to these apps will break the automation scripts.
- **Scraping Changes:** Uses `requests` and regex to parse YouTube search results and Google Flights. These will break if the DOM structure changes.

## Lumina Integration Answers

**Explicitly answer:**
- **Can this run fully locally?** No. Requires Google/OpenRouter APIs.
- **Does it require paid APIs?** No. Designed to work with free-tier OpenRouter models and Gemini.
- **Does it require cloud services?** Yes.
- **Can Lumina call it through CLI?** No. It is currently built as a persistent GUI application running a background event loop.
- **Can Lumina call it through API?** No. It does not expose a local HTTP server.
- **Can Lumina call it through MCP?** No. It does not currently implement the Model Context Protocol.

*To use this repository, Lumina must build an adapter (API or MCP server) around the `actions/` modules.*