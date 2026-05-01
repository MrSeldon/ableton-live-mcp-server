# RUNBOOK — Ableton MCP Cold Start

Goal: from a freshly booted machine to Claude Desktop calling `get_session_info` and getting real Live data, in under 30 seconds.

Three processes have to be alive: **Ableton Live** (with AbletonOSC as a Control Surface), **`osc_daemon.py`** (this repo, listens for the MCP server and forwards to Live over OSC), and **Claude Desktop** (auto-spawns `mcp_ableton_server.py` on launch via the entry in `claude_desktop_config.json`).

---

## Quickstart

1. **Live** — open Ableton Live and load any Set.
2. **Confirm AbletonOSC is active.** Preferences → Link, Tempo & MIDI → in one of the Control Surface slots, dropdown shows `AbletonOSC`. Input/Output should be `None`. Installing the script (drop into `~/Music/Ableton/User Library/Remote Scripts/`) is *not enough*; it has to be selected here.
3. **Daemon** — in a terminal:
   ```
   cd ~/_slipstream/ableton-osc/ableton-mcp-server
   uv run osc_daemon.py
   ```
   Foreground is fine; leave the terminal open. Expect three startup lines:
   ```
   Ableton OSC Daemon listening on 127.0.0.1:65432
   OSC Server receiving on 127.0.0.1:11001
   Sending to Ableton on 127.0.0.1:11000
   ```
   If you want it backgrounded: `nohup uv run osc_daemon.py > /tmp/osc_daemon.log 2>&1 &`
4. **Claude Desktop** — **Cmd+Q** any running Desktop instance (closing the window is not enough; the MCP server child process keeps a stale TCP connection to the daemon's old PID). Relaunch.
5. **Smoke test** — in a new chat, call `get_session_info` (or `get_tempo`). Real session data confirms the chain.

---

## What success looks like

- Daemon log shows `Client connected from ('127.0.0.1', …)` shortly after Desktop launches (the MCP server connecting in).
- `get_tempo` returns the actual project tempo.
- `get_session_info` returns tempo, playback state, metronome, song time, loop settings, and track names.
- Round-trip latency: ~10–100 ms per call.

---

## Common failure modes

Listed in order of frequency:

1. **AbletonOSC not selected as Control Surface.** Most common. The remote script is installed but not active. Tool calls return `Timeout waiting for response to /live/song/get/...`. Fix: Preferences → MIDI → set AbletonOSC in a Control Surface slot.
2. **Daemon not running.** Tool calls fail with connection errors from the MCP server. Fix: start the daemon (step 3).
3. **Claude Desktop not fully quit before relaunch.** Closing the window leaves the previous MCP server alive holding a dead TCP socket to a previous daemon PID. Fix: `Cmd+Q`, confirm in Activity Monitor that no Claude process remains, relaunch.
4. **Port already bound by zombie daemon.** Daemon startup fails with `OSError: [Errno 48] Address already in use` on 65432 or 11001. Find and kill cleanly:
   ```
   lsof -nP -iTCP:65432 -iUDP:11001
   kill <PID>
   ```
   Don't `kill -9` first — let it shut down cleanly so it releases the ports.
5. **Wrong project loaded.** AbletonOSC binds to whichever Set is currently open. Switching Sets in Live mid-session works without a daemon restart, but if Live was relaunched, AbletonOSC's Control Surface selection persists.
6. **macOS firewall prompt blocked silently.** First-time daemon launch may trigger a network-access prompt for Python; if dismissed, Live↔daemon UDP gets dropped. Fix: System Settings → Network → Firewall → allow incoming connections for Python (or disable the firewall temporarily to test).

If a tool call fails and the daemon is up, check Live's own log for AbletonOSC initialization:
```
~/Library/Preferences/Ableton/Live*/Log.txt
```
Search for `AbletonOSC` — successful init prints version and port info.

---

## Ports reference

| Port | Protocol | Direction | Held by |
|---|---|---|---|
| 11000 | UDP | daemon → Live | Live (AbletonOSC) listens |
| 11001 | UDP | Live → daemon | daemon listens |
| 65432 | TCP | MCP server → daemon | daemon listens |

All on `127.0.0.1` only. No external network exposure.

---

## Process map

```
Claude Desktop ──spawns──► mcp_ableton_server.py ──TCP 65432──► osc_daemon.py
                                                                  │
                                                          UDP 11000│ ▲ UDP 11001
                                                                  ▼ │
                                                              Ableton Live
                                                              (AbletonOSC)
```

Desktop spawns the MCP server automatically per `claude_desktop_config.json`. The daemon is the only piece you have to start by hand.

---

## Verifying without Desktop

If something is wrong and you want to isolate which leg of the chain is broken, you can talk to the daemon directly with raw JSON over TCP — bypasses Desktop and the MCP server entirely:

```python
import json, socket
s = socket.create_connection(("127.0.0.1", 65432), timeout=5)
s.sendall(json.dumps({"command":"send_message","address":"/live/song/get/tempo","args":[]}).encode())
print(s.recv(65536).decode())
```

Returns `{"status": "success", "address": "/live/song/get/tempo", "data": [<bpm>]}` if daemon ↔ Live works. If this passes but Desktop tools time out, the issue is on the MCP-server side (Desktop didn't fully quit, stale child process, etc.).
