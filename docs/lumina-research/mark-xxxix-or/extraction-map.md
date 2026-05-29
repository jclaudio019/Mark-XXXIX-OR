# Extraction Map

This document outlines components of the `Mark-XXXIX-OR` repository that are valuable to Lumina.

## High-value extraction candidates
*Components Lumina may want to internalize later into its core libraries.*

- **`or_client.py`**
  - **Purpose:** Robust OpenRouter client with automatic fallback across multiple free-tier models and rate-limit backoff.
  - **Dependencies:** `requests`.
  - **Extraction Difficulty:** Low. Highly modular and self-contained.
  - **Strategic Value:** Provides a resilient way for Lumina to handle cheap background reasoning tasks without consuming premium model credits.

- **`memory/memory_manager.py`**
  - **Purpose:** Strategy for extracting structured JSON memory (Identity, Preferences, Projects, etc.) from raw conversation logs.
  - **Dependencies:** `or_client.py`
  - **Extraction Difficulty:** Low.
  - **Strategic Value:** While Lumina will own state, the *prompting technique* used here to extract and categorize memory is excellent and should be adapted.

## Adapter candidates
*Components Lumina should call externally via a local execution provider interface.*

- **`actions/browser_control.py`**
  - **Purpose:** Headful Playwright browser control, executing natural language commands ("smart_click", "fill_form").
  - **Dependencies:** `playwright`, `asyncio`, platform-specific registry/CLI calls to find default browsers.
  - **Extraction Difficulty:** High (requires maintaining browser lifecycle state).
  - **Strategic Value:** Essential for web automation. Should be wrapped in an API/MCP server so Lumina can send commands.

- **`actions/file_controller.py` & `actions/file_processor.py`**
  - **Purpose:** Comprehensive local file manipulation, formatting, and analysis.
  - **Dependencies:** `shutil`, `send2trash`, `Pathlib`.
  - **Extraction Difficulty:** Medium.
  - **Strategic Value:** Offloads risky local disk manipulation to a dedicated, sandboxed execution environment.

- **`actions/dev_agent.py` & `actions/code_helper.py`**
  - **Purpose:** Autonomous coding, execution, and error-recovery loop.
  - **Dependencies:** `subprocess`, Gemini API.
  - **Extraction Difficulty:** High.
  - **Strategic Value:** Extremely valuable for generating and running scripts locally. Lumina should command this module, wait for it to finish its internal loop, and receive the final output.

## Reference-only patterns
*Ideas worth copying conceptually, but not code.*

- **`actions/game_updater.py`**
  - **Purpose:** Automates Steam/Epic game updates using UI automation and registry scanning.
  - **Why Reference Only:** The code is incredibly brittle (pixel counting, window title regexes). However, the *concept* of writing dedicated wrapper scripts for complex, closed-ecosystem desktop apps is a pattern Lumina's execution environments should adopt.
- **`actions/send_message.py`**
  - **Purpose:** Uses PyAutoGUI to search and send messages in WhatsApp/Telegram desktop apps.
  - **Why Reference Only:** Brittle UI automation. Concept is good for circumventing API restrictions.
- **`ui.py` (SysMetrics)**
  - **Purpose:** The `_SysMetrics` class uses platform-specific CLI commands (`nvidia-smi`, `powermetrics`, `psutil`) to get CPU/RAM/GPU/Temp.
  - **Why Reference Only:** Useful commands to reference if Lumina needs to build an environment health-check tool.

## Ignore
*Parts that are not relevant to Lumina.*

- **`main.py` & `ui.py` (GUI components)**: Lumina is not a desktop GUI application in this sense; it uses a decoupled frontend.
- **Voice / Audio stream handling**: Lumina delegates voice interfacing to specialized clients.
- **`agent/planner.py` & `agent/task_queue.py`**: Lumina will handle its own cognitive planning and task queuing at a higher level.