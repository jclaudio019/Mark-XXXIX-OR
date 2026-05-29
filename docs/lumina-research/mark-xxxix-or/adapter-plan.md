# Adapter Plan

If Lumina adopts components of `Mark-XXXIX-OR` as an external execution provider, a dedicated adapter must be built. The original repository is a persistent GUI application, so it cannot be called natively.

## Recommended Adapter Type: MCP Server (Model Context Protocol)
Wrapping the `actions/` directory in a local Python MCP server is the most strategic approach. This allows Lumina to dynamically discover the tools available on the host machine and call them in a standardized, secure way over standard input/output streams.

## Proposed Lumina Interface
The MCP server will expose the capabilities of Mark-XXXIX as discrete tools.
Example exposed tools:
- `m39_browser_control`
- `m39_file_controller`
- `m39_desktop_control`
- `m39_dev_agent`

## Payload Shapes

### Request Payload Shape
Lumina sends standard MCP `callTool` requests. The arguments should match the schema expected by the underlying Mark-XXXIX action functions.

```json
{
  "method": "tools/call",
  "params": {
    "name": "m39_browser_control",
    "arguments": {
      "action": "go_to",
      "url": "https://github.com"
    }
  }
}
```

### Response Payload Shape
```json
{
  "content": [
    {
      "type": "text",
      "text": "Opened: https://github.com"
    }
  ],
  "isError": false
}
```

## Status / Error Handling
- Exceptions caught within the Mark-XXXIX action functions should be caught by the adapter and returned as MCP errors (`"isError": true`).
- The adapter must implement strict timeouts, especially for tools like `m39_dev_agent` or `m39_browser_control`, to prevent the orchestrator from hanging indefinitely.

## Logging Requirements
- The adapter should capture standard output and standard error from the Mark-XXXIX scripts and forward them to Lumina's centralized logging system.
- Tool usage must be logged locally on the executing machine for auditing.

## Approval / Permission Boundary
**CRITICAL:** Lumina must enforce permission boundaries *before* sending requests to the MCP server.
- **Safe Tools:** `file_controller (list, info)`, `browser_control (read-only)`, `desktop_control (stats)`. Can run autonomously.
- **Gated Tools:** `dev_agent`, `code_helper`, `cmd_control`, `file_controller (delete, write)`. Must prompt the user in the Lumina UI for explicit confirmation before the MCP request is transmitted.

## Memory Integration
- The Mark-XXXIX `memory_manager.py` should be **disabled** within the adapter.
- The results of the MCP tool calls should be returned to Lumina, which will persist the context in its central memory graph.

## VS Code Integration
- Mark-XXXIX's `dev_agent.py` already includes a function (`_open_vscode`) to launch VS Code in the generated project directory.
- Lumina should intercept the return path of generated projects. Instead of letting Mark-XXXIX open VS Code autonomously, the adapter should return the directory path to Lumina. Lumina can then use its own OS integrations to open the workspace, providing a consistent user experience.