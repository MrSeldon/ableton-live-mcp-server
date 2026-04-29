# Ableton Live MCP Server

A comprehensive Model Context Protocol (MCP) server for controlling Ableton Live through AI assistants like Claude. Built on [AbletonOSC](https://github.com/ideoforms/AbletonOSC), this server exposes the full Ableton Live Object Model — ~190 OSC addresses mapped to 89 MCP tools — giving AI assistants complete control over your Ableton session.

Originally created by [Simon Kansara](https://github.com/Simon-Kansara), expanded to full API coverage by [Devin Maloney](https://github.com/TODO-your-username).

## What Can It Do?

With this server, an AI assistant can:

- **Mix your session** — adjust volumes, panning, sends, mute/solo any track
- **Control transport** — play, stop, set tempo, toggle metronome, undo/redo
- **Manipulate clips** — fire, stop, set gain, warping, pitch, loop points, launch modes
- **Write MIDI** — add and remove notes in MIDI clips programmatically
- **Tweak effects** — read and adjust any parameter on any device in your chain
- **Manage sessions** — create/delete tracks and scenes, rename, recolor, reroute
- **Reach anything** — a generic `send_osc` tool provides access to the entire AbletonOSC API, even addresses without dedicated tools

## Architecture

```
AI Assistant (MCP Client)
        ↕ MCP Protocol
mcp_ableton_server.py (89 tools + OSC reference)
        ↕ JSON-RPC over TCP (port 65432)
osc_daemon.py (OSC relay)
        ↕ OSC over UDP (ports 11000/11001)
AbletonOSC (Control Surface in Ableton Live)
        ↕ Live Object Model
Ableton Live
```

The server uses a three-layer design:

| Layer | What | Why |
|-------|------|-----|
| Generic tools | `send_osc` + `list_osc_addresses` | 100% API coverage, future-proof |
| Convenience tools | 87 purpose-built tools | Easy to use, validated, formatted responses |
| OSC reference | Embedded address dictionary | Self-documenting, powers the lookup tool |

## Requirements

- Python 3.8+
- Ableton Live 11 or above
- [AbletonOSC](https://github.com/ideoforms/AbletonOSC) installed as a Control Surface
- An MCP-compatible client (Claude Desktop, Claude Code, etc.)

## Installation

### 1. Install AbletonOSC

Follow the [AbletonOSC installation guide](https://github.com/ideoforms/AbletonOSC#installation):

1. Download the AbletonOSC release
2. Copy the `AbletonOSC` folder to your Ableton MIDI Remote Scripts directory:
   - **Mac:** `/Users/[username]/Music/Ableton/User Library/Remote Scripts/`
   - **Windows:** `\Users\[username]\Documents\Ableton\User Library\Remote Scripts\`
3. In Ableton: Preferences → Link/Tempo/MIDI → Control Surface → select "AbletonOSC"

### 2. Install the MCP Server

```bash
git clone https://github.com/TODO-your-fork-url/ableton-live-mcp-server.git
cd ableton-live-mcp-server
pip install python-osc fastmcp
```

Or using `uv`:
```bash
uv sync
```

### 3. Start the OSC Daemon

The daemon must be running for the server to communicate with Ableton:

```bash
python osc_daemon.py
```

Keep this running in the background. It relays messages between the MCP server (TCP) and Ableton (OSC/UDP).

### 4. Configure Your MCP Client

Add the server to your MCP client configuration. For Claude Desktop, add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "ableton-live": {
      "command": "python",
      "args": ["/path/to/ableton-live-mcp-server/mcp_ableton_server.py"]
    }
  }
}
```

For `uv`-based setup:
```json
{
  "mcpServers": {
    "ableton-live": {
      "command": "uv",
      "args": ["--directory", "/path/to/ableton-live-mcp-server", "run", "mcp_ableton_server.py"]
    }
  }
}
```

### 5. Verify

Open your MCP client and try:

> "What tracks do I have in my Ableton session?"

If you see your track names, everything is connected.

## Available Tools

### Generic Tools (2)

| Tool | Description |
|------|-------------|
| `send_osc` | Send any OSC address to Ableton — the universal escape hatch |
| `list_osc_addresses` | Browse the full AbletonOSC API reference by category |

### Transport & Song (9)

| Tool | Description |
|------|-------------|
| `get_session_info` | Comprehensive session overview (tempo, playing state, tracks, loop, etc.) |
| `start_playback` | Start playing |
| `stop_playback` | Stop playing |
| `continue_playback` | Continue from current position |
| `get_tempo` | Get current BPM |
| `set_tempo` | Set BPM (20-999) |
| `set_metronome` | Toggle metronome on/off |
| `undo` | Undo last action |
| `redo` | Redo last undone action |

### Song Properties (6)

| Tool | Description |
|------|-------------|
| `get_song_loop` | Get loop state, start, and length |
| `set_song_loop` | Enable/disable loop and set region |
| `set_record_mode` | Toggle session record mode |
| `set_arrangement_overdub` | Toggle arrangement overdub |
| `capture_midi` | Capture recently played MIDI |
| `set_groove_amount` | Set global groove (0.0-1.0) |

### Track Mixer (12)

| Tool | Description |
|------|-------------|
| `get_track_volume` / `set_track_volume` | Track volume (0.0-1.0, where 0.85 ≈ 0dB) |
| `get_track_panning` / `set_track_panning` | Pan position (-1.0 L to 1.0 R) |
| `get_track_mute` / `set_track_mute` | Mute state |
| `get_track_solo` / `set_track_solo` | Solo state |
| `get_track_send` / `set_track_send` | Send levels |
| `get_mixer_state` | Full mixer overview of all tracks |
| `get_track_meter_level` | Real-time output metering |

### Track Management (9)

| Tool | Description |
|------|-------------|
| `get_track_names` | List all track names |
| `get_track_info` | Detailed track info (volume, pan, devices, clips, routing) |
| `set_track_name` | Rename a track |
| `set_track_arm` | Arm/disarm for recording |
| `set_track_color` | Set track color (0-69) |
| `set_track_monitoring` | Set monitoring (In/Auto/Off) |
| `create_midi_track` / `create_audio_track` | Create new tracks |
| `delete_track` / `duplicate_track` | Delete or duplicate tracks |

### Clip Control (14)

| Tool | Description |
|------|-------------|
| `fire_clip` / `stop_clip` | Launch or stop a clip |
| `get_clip_info` | Detailed clip info (length, gain, warp, pitch, loop, launch settings) |
| `set_clip_gain` | Set clip gain |
| `set_clip_name` / `set_clip_color` | Rename or recolor clips |
| `set_clip_loop` | Set loop start and end points |
| `set_clip_muted` | Mute/unmute clip |
| `set_clip_warp_mode` | Set warp mode (Beats/Tones/Texture/Re-Pitch/Complex/Complex Pro) |
| `set_clip_pitch` | Transpose pitch (coarse + fine) |
| `set_clip_launch_mode` | Set launch mode (Trigger/Gate/Toggle/Repeat) |
| `set_clip_launch_quantization` | Set launch quantization (Global through 1/32) |
| `set_clip_markers` | Set start/end markers |
| `stop_all_clips_on_track` | Stop all clips on a track |

### Clip Slots (4)

| Tool | Description |
|------|-------------|
| `fire_clip_slot` | Fire a clip slot |
| `create_clip` | Create an empty MIDI clip |
| `delete_clip` | Delete a clip from a slot |
| `duplicate_clip_slot` | Duplicate a clip slot |

### MIDI Notes (3)

| Tool | Description |
|------|-------------|
| `get_clip_notes` | Read all MIDI notes in a clip |
| `add_notes_to_clip` | Write MIDI notes (pitch, time, duration, velocity) |
| `remove_notes_from_clip` | Remove notes within a pitch/time range |

### Devices & Effects (3)

| Tool | Description |
|------|-------------|
| `get_track_devices` | List all devices on a track |
| `get_device_parameters` | Get all parameters with name, value, min, max |
| `set_device_parameter` | Set any device parameter |

### Scenes (6)

| Tool | Description |
|------|-------------|
| `fire_scene` | Trigger a scene |
| `get_scene_info` | Scene info (name, tempo, time signature) |
| `set_scene_name` | Rename a scene |
| `set_scene_tempo` | Set per-scene tempo override |
| `create_scene` / `delete_scene` | Create or delete scenes |

### Routing (4)

| Tool | Description |
|------|-------------|
| `get_track_routing` | Get input/output routing |
| `get_available_routing` | List available routing options |
| `set_track_input_routing` | Set input routing |
| `set_track_output_routing` | Set output routing |

### View & Selection (4)

| Tool | Description |
|------|-------------|
| `get_selected_track` / `set_selected_track` | Track selection |
| `get_selected_scene` / `set_selected_scene` | Scene selection |

### Arrangement & Bulk Data (2)

| Tool | Description |
|------|-------------|
| `get_arrangement_clips` | Get arrangement clip names, lengths, and positions |
| `get_track_data` | Bulk query multiple properties across tracks |

### Application & Utilities (3)

| Tool | Description |
|------|-------------|
| `get_ableton_version` | Get Ableton Live version |
| `show_message` | Display a message in Ableton's status bar |
| `map_midi_cc` | Map a MIDI CC to a device parameter |

## The `send_osc` Escape Hatch

The `send_osc` tool can reach any AbletonOSC address, even those without a dedicated convenience tool. Combined with `list_osc_addresses`, this gives you 100% API coverage.

Example: To get a clip's file path (no dedicated tool exists):

> "Use send_osc with address '/live/clip/get/file_path' and args '0,0' to get the file path of the first clip on the first track."

To discover available addresses:

> "Use list_osc_addresses with category 'clip' to see all clip-related OSC addresses."

## Network Configuration

| Service | Protocol | Default Port |
|---------|----------|-------------|
| MCP Server ↔ OSC Daemon | TCP | 65432 |
| OSC Daemon → Ableton | UDP | 11000 |
| Ableton → OSC Daemon | UDP | 11001 |

## Troubleshooting

**"Error connecting to daemon"** — Make sure `osc_daemon.py` is running before starting the MCP server.

**"Request timed out"** — Check that AbletonOSC is selected as a Control Surface in Ableton's preferences (Link/Tempo/MIDI).

**Track indices** — Tracks are 0-indexed. Use `get_track_names` to see the mapping.

**Volume scale** — Volume uses a 0.0-1.0 scale where 0.85 ≈ 0dB (unity gain), not a linear dB scale.

## Credits

- **[AbletonOSC](https://github.com/ideoforms/AbletonOSC)** by Daniel Jones — the OSC interface to Ableton's Live Object Model that makes all of this possible
- **[Simon Kansara](https://github.com/Simon-Kansara)** — original MCP server architecture, OSC daemon, and project foundation
- **[Devin Maloney](https://github.com/TODO-your-username)** — expanded from 1 tool to full API coverage (89 tools, ~190 OSC addresses)
- Built with help from [Claude](https://claude.ai) by Anthropic

## License

MIT License — see [LICENSE](LICENSE) for details.
