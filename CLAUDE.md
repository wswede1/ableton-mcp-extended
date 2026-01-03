# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Ableton MCP Extended is a Model Context Protocol (MCP) server that enables AI assistants to control Ableton Live through natural language. The system has three main components:

1. **MCP Server** (`MCP_Server/server.py`) - Python-based MCP server exposing Ableton control tools
2. **Remote Script** (`AbletonMCP_Remote_Script/__init__.py`) - Python 2.7 script running inside Ableton Live
3. **Musical Knowledge Layer** (`MCP_Server/preset_manager.py` + `presets/`) - Semantic tone preset system

Communication flow: AI Assistant → MCP Server → TCP Socket (port 9877) → Remote Script → Ableton Live API

## Development Commands

### Installation & Setup
```bash
# Install package in editable mode
pip install -e .

# Install with optional dependencies
pip install -e ".[dev]"              # Development tools (pytest)
pip install -e ".[xy_controller]"    # XY controller dependencies
```

### Testing
```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_preset_manager.py

# Run with verbose output
pytest -v
```

### Running the Server
```bash
# Standard method
python MCP_Server/server.py

# Alternative (after pip install)
ableton-mcp-extended
```

## Architecture

### MCP Server (`MCP_Server/server.py`)

The MCP server uses FastMCP and maintains a persistent TCP connection to Ableton Live on port 9877. Key patterns:

- **Connection Management**: Single persistent `AbletonConnection` instance via `get_ableton_connection()`
- **Thread-Safe Commands**: State-modifying commands are queued and executed on Ableton's main thread
- **Response Handling**: `receive_full_response()` handles chunked JSON responses
- **Command Flow**: MCP tool → `send_command()` → JSON over socket → Remote Script → Ableton API

**Critical Commands** (require main thread execution):
- Track creation/modification: `create_midi_track`, `set_track_name`
- Clip operations: `create_clip`, `add_notes_to_clip`, `set_clip_name`
- Device control: `load_browser_item`, `set_device_parameter`
- Playback: `start_playback`, `stop_playback`, `fire_clip`, `stop_clip`

### Remote Script (`AbletonMCP_Remote_Script/__init__.py`)

Runs inside Ableton Live using Python 2.7 and Live's `_Framework` API:

- **Socket Server**: Listens on port 9877, accepts multiple client connections
- **Command Router**: `_process_command()` dispatches commands to handler methods
- **Thread Safety**: Uses `schedule_message()` to execute state-changing operations on main thread
- **Browser API**: Provides hierarchical navigation of Ableton's device/sample browser

**Python 2 Compatibility Notes**:
- Use `Queue` module (not `queue`)
- String/bytes handling differs from Python 3
- No type hints available
- Format strings use `"string {0}".format(var)` syntax

### Musical Knowledge Layer

**PresetManager** (`MCP_Server/preset_manager.py`):
- Loads tone presets from JSON files in `presets/` directory
- Semantic search using fuzzy matching and tag scoring
- Automated device chain loading and parameter configuration

**Preset JSON Structure** (`presets/*.json`):
```json
{
  "preset_id": "unique_identifier",
  "name": "Display Name",
  "category": "guitar_lead|guitar_clean|bass|etc",
  "artist": "Artist Name",
  "song": "Song Title",
  "description": "Brief description",
  "tags": ["searchable", "keywords"],
  "device_chain": [
    {
      "device_name": "Amp",
      "device_uri": "query:...",
      "browser_path": "audio_effects/Amp",
      "parameters": {
        "Gain": {"value": 0.5, "note": "Normalized 0.0-1.0"}
      }
    }
  ]
}
```

### Device Parameter Control

All device parameters use **normalized values (0.0-1.0)**:
- MCP tool receives normalized value
- Remote Script converts to actual parameter range: `actual = min + (normalized * (max - min))`
- Parameter lookup supports both name (case-insensitive) and index

## Common Development Tasks

### Adding a New MCP Tool

1. Add `@mcp.tool()` decorated function in `MCP_Server/server.py`
2. Call `ableton.send_command(command_type, params)`
3. If command modifies Ableton state, add command type to router in Remote Script line ~229
4. Implement handler method in Remote Script (e.g., `_new_command_handler`)

### Adding Remote Script Commands

1. Add command type to router in `_process_command()` (line ~222)
2. For state-modifying commands:
   - Add to thread-safe execution block (line ~229-318)
   - Add handler case in `main_thread_task()` function
3. Implement handler method (prefix with `_`)
4. Return dict result

### Creating New Presets

1. Create/edit JSON file in `presets/` directory (must end with `_tones.json`)
2. Follow schema in `presets/schema.json`
3. Use `get_browser_items_at_path()` to discover device URIs
4. Use `get_device_parameters()` to find parameter names
5. All parameter values must be normalized (0.0-1.0)
6. Test with `find_tone()` and `apply_tone()` MCP tools

## Critical Implementation Details

### Connection Reliability

The MCP server implements connection resilience:
- Automatic reconnection with 3 retry attempts
- Connection validation via `get_session_info` test command
- Socket timeouts: 15s for state-modifying commands, 10s for queries
- Deliberate 100ms delays after state-modifying commands to ensure stability

### Browser API Navigation

The Remote Script provides two approaches:
- `get_browser_tree()`: Hierarchical tree structure of all categories
- `get_browser_items_at_path()`: Items at specific path (e.g., "audio_effects/Amp")

Categories: `instruments`, `sounds`, `drums`, `audio_effects`, `midi_effects`

### Thread Safety in Remote Script

**Critical**: Ableton's API can only be modified from the main thread. Commands are queued:
```python
response_queue = queue.Queue()
def main_thread_task():
    result = self._some_operation()
    response_queue.put({"status": "success", "result": result})

self.schedule_message(0, main_thread_task)
task_response = response_queue.get(timeout=10.0)
```

## Testing

The codebase uses pytest for testing:
- `tests/test_preset_manager.py`: Preset search and loading tests
- Tests are isolated and don't require running Ableton
- Mock the `AbletonConnection` when testing preset loading

## Project Structure

```
ableton-mcp-extended/
├── MCP_Server/
│   ├── server.py           # MCP server with tool definitions
│   └── preset_manager.py   # Preset search and loading logic
├── AbletonMCP_Remote_Script/
│   └── __init__.py         # Remote Script (Python 2.7, runs in Ableton)
├── presets/
│   ├── schema.json         # Preset JSON schema
│   └── *_tones.json        # Tone preset files
├── docs/
│   ├── PRESET_GUIDE.md     # User guide for preset system
│   └── COMMON_TASKS.md     # Common production workflows
├── tests/
│   └── test_preset_manager.py
├── elevenlabs_mcp/         # ElevenLabs voice integration (separate MCP server)
├── experimental_tools/      # Example custom controllers (XY mouse)
└── Ableton-MCP_hybrid-server/  # UDP version for ultra-low latency

Dependencies: mcp[cli] >=1.3.0, elevenlabs >=0.2.26, python-dotenv >=1.0.0
```

## Current Branch Context

Working on `feature/musical-knowledge-layer` - implementing semantic tone preset system. Recent work includes:
- Device parameter control (`set_device_parameter`, `get_device_parameters`)
- Preset manager with fuzzy search
- MCP tools: `find_tone`, `apply_tone`, `list_tones`
- 5 guitar tone presets in `presets/guitar_tones.json`

## Important Constraints

- **Remote Script Python Version**: Must be Python 2.7 compatible (no f-strings, type hints, or modern syntax)
- **Port**: Default TCP socket port is 9877 (hardcoded in both server and remote script)
- **Parameter Values**: Always use normalized 0.0-1.0 range for device parameters
- **Automation Points**: Known issue - automation point placement has bugs (noted in README)
- **VST Plugin Support**: Limited - use "Configure" parameter instead of direct VST control

## UDP Server (Optional)

For real-time parameter control, a UDP version exists:
- Located in `Ableton-MCP_hybrid-server/AbletonMCP_UDP/`
- Ultra-low latency for live performance
- Example: `experimental_tools/xy_mouse_controller/`
- Can coexist with TCP server
