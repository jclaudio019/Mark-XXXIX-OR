# Migration Roadmap

Proposing a 3-phase roadmap to safely integrate and evaluate `Mark-XXXIX-OR` components within Lumina.

## Phase A — Read-only Provider Experiment
**Goal:** Prove the reliability of Mark-XXXIX's extraction and automation logic without risking system integrity. Lumina will use the repo strictly for fetching data.

- **Files Likely Involved:**
  - `actions/flight_finder.py`
  - `actions/youtube_video.py`
  - `actions/file_controller.py` (read/list actions only)
- **Risks:** The scraping logic (YouTube, Flights) is brittle and may fail if UI elements change.
- **Tests Needed:**
  - Unit tests mocking HTTP responses for the scrapers.
  - Integration tests calling the read-only tools via a minimal test adapter.
- **Success Criteria:** Lumina can successfully request flight data or YouTube summaries via the adapter with >90% success rate over a 1-week evaluation period.

## Phase B — Controlled Execution Provider
**Goal:** Enable safe, gated desktop execution. Lumina will command Mark-XXXIX to manipulate the local system, requiring human approval for destructive actions.

- **Files Likely Involved:**
  - `actions/browser_control.py`
  - `actions/desktop.py` (organize, set wallpaper)
  - `actions/send_message.py`
- **Risks:** `pyautogui` scripts failing due to resolution changes or unexpected window popups.
- **Tests Needed:**
  - Robustness tests for the Playwright integration.
  - E2E tests executing UI automation on standard VMs.
- **Success Criteria:** Users can successfully execute web navigation and desktop organization commands through Lumina, with safety gates triggering appropriately.

## Phase C — Deeper Integration or Extraction
**Goal:** Bring high-value components directly into Lumina's core architecture or expand the MCP adapter to handle complex, iterative tasks.

- **Files Likely Involved:**
  - `actions/dev_agent.py`
  - `actions/code_helper.py`
  - `or_client.py`
- **Risks:** The autonomous coding loop generating malicious or highly destructive code that escapes the orchestrator's oversight.
- **Tests Needed:**
  - Strict sandboxing evaluation for generated code execution.
- **Success Criteria:** Lumina can reliably use the `dev_agent` loop to scaffold entire projects locally, securely, and open them seamlessly in the user's IDE.