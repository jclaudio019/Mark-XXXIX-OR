# Capability Inventory

| Capability | Status | Source / Files | Notes |
| :--- | :---: | :--- | :--- |
| **Voice Input** | Present | `main.py` | Uses `sounddevice` to stream raw audio to Gemini Live API. |
| **Text-to-Speech** | Present | `main.py` | Receives raw audio chunks from Gemini Live API and plays via `sounddevice`. |
| **Wake Word** | Absent | N/A | Always listening or toggled via UI mute button. No local wake word detection. |
| **Chat Interface** | Present | `ui.py` | Custom PyQt6 JARVIS-style UI with log output and text input. |
| **Local Model Support** | Partial | `or_client.py` | Relies on OpenRouter free tier and Gemini. No direct Ollama/LMStudio integration is apparent in the code. |
| **API Model Support** | Present | `main.py`, `or_client.py` | Gemini (Live API) and OpenRouter (Text/Vision). |
| **Tool Calling** | Present | `main.py` | Defines tools as JSON schemas and maps them to Python functions. |
| **Terminal Execution** | Present | `actions/code_helper.py`, `actions/dev_agent.py`, `agent/executor.py` | Executes generated code via `subprocess`. |
| **Browser Automation** | Present | `actions/browser_control.py` | Uses `playwright` (async) for navigation, clicking, typing, and scraping. |
| **File Operations** | Present | `actions/file_controller.py`, `actions/file_processor.py` | Extensive support: create, move, list, read, write, organize, summarize (PDF/Docx), format convert. |
| **Memory / Persistence** | Present | `memory/memory_manager.py` | Extracts facts via LLM into a structured JSON file (`long_term.json`) categorized by identity, preferences, projects, etc. |
| **Planning / Task Decomposition** | Present | `agent/planner.py` | Uses LLM to break goals into up to 5 discrete steps. |
| **Agent Delegation** | Absent | N/A | It is a single-agent system. Tasks are queued but not delegated to distinct persona agents. |
| **Coding Workflow Support** | Present | `actions/dev_agent.py`, `actions/code_helper.py` | Can write, execute, analyze output, and iteratively fix Python code up to N times. |
| **GitHub Integration** | Absent | N/A | No explicit Git/GitHub tools defined. |
| **VS Code Integration** | Present | `actions/dev_agent.py` | Explicitly opens generated project directories in VS Code via CLI commands. |
| **Scheduling / Background Tasks** | Present | `actions/game_updater.py`, `actions/reminder.py` | Uses Windows Task Scheduler (`schtasks`) to schedule game updates and reminders. |
| **Permissions / Approval Gates** | Absent | N/A | Executes commands (including running generated code) without explicit user approval prompts. High risk. |
| **Logging / Observability** | Partial | `ui.py`, various | Logs to custom UI and stdout. No structured telemetry or distinct log files. |
| **Tests / Validation** | Absent | N/A | No `pytest` suite or unit tests found in the repository. |