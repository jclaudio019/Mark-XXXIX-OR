# Architecture Overview

## High-Level Purpose
MARK XXXIX-OR is a multi-modal, cross-platform personal AI assistant designed for autonomous desktop execution. It acts as an integration layer between LLMs (OpenRouter/Gemini) and the host operating system, translating natural language into concrete system actions.

Its primary focus is **local execution and automation** rather than server-side cognitive orchestration. It is a "doer" built to control the local machine directly.

## Main Entry Points
- **`main.py`**: The central execution script. Initializes the UI, loads the API keys, builds the tool descriptions, and starts the real-time Gemini Live audio session.
- **`ui.py`**: A PyQt6-based custom UI with a JARVIS aesthetic, providing a visual overlay, metrics (CPU/RAM/GPU), logging, and a drag-and-drop file upload zone.
- **`or_client.py`**: An OpenRouter client managing fallback mechanisms across multiple free-tier LLMs for text and vision tasks, used for background planning and specific actions to save Gemini credits.

## Runtime Architecture
The system operates using a **hybrid model architecture**:
1. **Real-time Engine**: Uses `gemini-2.5-flash-native-audio-preview-12-2025` via the Live API to process incoming microphone audio, generate spoken responses, and identify tool calls in real-time.
2. **Background Engine**: Uses OpenRouter (with multiple fallback models) via `or_client.py` for text processing, complex planning, file summaries, and background vision tasks.

The assistant runs entirely locally, directly calling Python modules that wrap OS-level binaries, APIs, or GUI automation tools (`pyautogui`, `playwright`).

## Folder / Module Map
- **`core/`**: Contains core configurations (like the `prompt.txt` system prompt).
- **`config/`**: Stores API keys (`api_keys.json`) and other local configurations.
- **`agent/`**: Contains the planning and orchestration logic:
  - `planner.py`: Breaks down complex tasks into tool sequences using Gemini.
  - `executor.py`: Executes tool sequences, writes custom Python code if needed, and handles errors.
  - `task_queue.py`: Manages background task execution.
  - `error_handler.py`: Analyzes execution errors and suggests fixes.
- **`actions/`**: The largest directory, containing standalone tool modules (e.g., `browser_control.py`, `desktop.py`, `file_controller.py`, `code_helper.py`, `dev_agent.py`, `send_message.py`).
- **`memory/`**: Manages persistent state:
  - `memory_manager.py`: Extracts and updates JSON-based memory about the user's identity, preferences, and projects.

## Execution Flow (User Input to Output)
1. **Input**: User speaks into the microphone or types a command in the UI.
2. **Audio Processing**: `main.py` captures audio via `sounddevice` and sends it to the Gemini Live session.
3. **Intent / Tool Calling**: Gemini identifies the intent. If a direct response is sufficient, it streams audio back. If an action is required, it triggers a `tool_call`.
4. **Execution**: `main.py` routes the tool call to the corresponding module in `actions/`.
   - *Simple Action*: `open_app`, `weather_report`, `browser_control`.
   - *Complex Action*: `agent_task` triggers the `agent/task_queue.py` which uses `agent/planner.py` to break the task down and `agent/executor.py` to run it.
5. **Output**: The tool returns a text result. Gemini receives the tool response, synthesizes a final spoken audio reply, and streams it back to the user via `sounddevice`.

## System Classification
This repository is primarily an **agent runtime and automation layer**. It provides the "hands and eyes" on a local machine, heavily reliant on direct OS interaction (PyAutoGUI, file system, command line) and local UI manipulation. It is *not* a high-level cognitive orchestrator, but rather a highly capable endpoint executor.