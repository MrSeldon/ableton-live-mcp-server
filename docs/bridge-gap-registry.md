# Ableton Bridge — Gap Registry (v1.3 · reconciled)

*Updated 260521 at GATE 2 (Phase 2 complete). This v1.3 is a **merge** of two diverged copies: the in-repo copy Claude Code maintained, and the outputs copy carrying chat-only items (GAP-10, strategy sections). It resolves an OPS-numbering collision and is intended to become the **single canonical** registry — see "Canonical location" at the end.*

**Reconciliation notes:** Claude Code's repo copy assigned OPS-02 to the slot-toggle finding; the outputs copy assigned OPS-02 to daemon-reboot-persistence. **Resolved here:** OPS-02 = persistence (original), OPS-03 = slot-toggle (renumbered from Claude Code's OPS-02). Added from chat: GAP-10. Added from Claude Code's GATE 2: the `/live/device/get/type` doc bug.

---

## Headline status

- **Bridge healed and proven.** OPS-01 closed; `get_ableton_version` → `12.4` from Cowork.
- **GAP-01 (load device) CLOSED** — end-to-end across all three layers, all 15 browser categories, order-independent zoning, read-back verification in the tool. **92 MCP tools** now (was 89).
- **GAP-02 (macro mapping creation) CLOSED — permanent-manual**, settled by runtime LOM probe.
- **Buildable next:** GAP-03 (macro count), GAP-08 (variations), GAP-09 (chains) — a natural one-restart batch. GAP-04 gated on a micro-probe. GAP-10 (controller auto-map) is a separate verify-then-build thread.

---

## The three-layer model (mapped to the install)

- **L1 · AbletonOSC** — `~/Music/Ableton/User Library/Remote Scripts/AbletonOSC/`. New handler family = edit `manager.py` init list + `__init__.py` import + `reload_imports()`. **Editing an existing submodule body hot-reloads via `/live/api/reload`; editing `manager.py` or top-level `__init__.py` requires a full Live restart** (OPS-03). Browser handler now lives at `abletonosc/browser.py` (singleton pattern).
- **L2 · daemon** — `osc_daemon.py`. Send side: dynamic passthrough (no allowlist) — fire-and-forget actions need no L2 change (confirmed for `load_device`). Receive/wait: GET-prefix allowlist (line 126) — only matters for new GET introspection addresses.
- **L3 · MCP fork** — `/Users/ahxel/_slipstream/ableton-osc/ableton-mcp-server/mcp_ableton_server.py`, 92 tools. New tools follow the established pattern; add to `OSC_REFERENCE`. MCP server is auto-spawned by Claude Desktop → **new/changed tools require a Desktop Cmd+Q + relaunch** to load.

---

## Operational issues

| ID | Symptom | Fix | Status |
|----|---------|-----|--------|
| OPS-01 | `Not connected to daemon` | Daemon was dead + stale MCP socket. Start daemon; relaunch Desktop. | **CLOSED 260521** |
| OPS-02 | Daemon dies on reboot | Launch agent / login item to auto-start `osc_daemon.py`. | OPEN — tail task |
| OPS-03 | Changes to `manager.py` / top-level `__init__.py` not picked up by Control-Surface slot toggle (Live 12.4 doesn't purge `sys.modules` on toggle) | Full Live restart. Submodule bodies under `abletonosc/` can hot-reload via `/live/api/reload`. RUNBOOK failure-mode #1 corrected. | DOCUMENTED — known behavior, not a bug to fix |

---

## Capability gaps

| ID | Use case | LOM (12.4) | Layer | Priority | Status |
|----|----------|-----------|-------|----------|--------|
| GAP-01 | **Load device / preset / saved rack** onto a track | YES — `browser.load_item`; 15 categories; items expose `name`/`uri`/`is_loadable`/`iter_children` | L1→L3 | Critical | **CLOSED 260521** — `insert_device(track, category, name_or_uri)`. Order-independent (Live auto-zones MIDI/instrument/audio). Case-insensitive, extension-tolerant (`.adg/.adv/.alc/.ams/.adp/.amxd`). Reads chain back to verify. `.adg` instrument-racks **replace** the instrument slot (documented in docstring). |
| GAP-02 | **Create** a macro→parameter mapping | NO — zero mapping-creation verbs on RackDevice; UI-only gesture | — | — | **CLOSED — permanent-manual.** Routed around via primitives + `.adg` (below). |
| GAP-03 | Set macro count (8↔16) | YES — `add_macro()` / `remove_macro()` | L1→L3 | Medium | BUILDABLE — next batch |
| GAP-04 | Rename a macro | Partial — macros are `rack.parameters[0..n]`; `parameter.name` writability unconfirmed | L1→L3 | Low | PENDING 2-line micro-probe |
| GAP-05 | Load M4L device + map modulation target | Load = GAP-01 (works); mapping shares GAP-02 wall | L1→L3 | High | PARTIAL — load works, mapping likely permanent-manual |
| GAP-06 | Group existing devices into a rack | Uncertain; see GAP-09 | L1 | Low | OPEN — verify |
| GAP-07 | Set enum/dropdown params (Arp Style, Scale mode) | Quantized; numeric set may not land cleanly | L1 | Medium | OPEN — verify |
| GAP-08 | **Rack variations** (snapshot/recall macro states) | YES — `store_variation`, `recall_selected_variation`, `randomize_macros`, `variation_count`, etc. | L1→L3 | High | BUILDABLE — next batch. Lever for "evolving by default" + performance presets. |
| GAP-09 | **Chain manipulation** | YES — `chains`, `insert_chain`, `return_chains`, `chain_selector` | L1→L3 | Medium | BUILDABLE — next batch. Racks assembled from a description. |
| GAP-10 | **Controller auto-map** — on instrument load, bind a controller's knobs/pads (MiniLab 3, also LCXL) to the instrument's most relevant parameters | LEAD — AbletonOSC README indicates a **MIDI-CC→parameter assignment** capability, a *different* mechanism than macros and **not** behind the GAP-02 wall. Read params via existing device API; assign CCs to chosen params on load. | L1→L3 | High (daily value) | OPEN — **verify the CC-assignment endpoint behaves as documented** (introspection handler / probe), then design the "which params matter" heuristic (curated maps for go-to synths + generic fallback). |

### Known bugs / cleanup
- **`/live/device/get/type` doc inversion** — `OSC_REFERENCE` says `1=audio_effect, 2=instrument`; Live actually returns `1=instrument, 2=audio_effect` (verified). Pre-existing in the fork, not introduced. One-line doc fix in next cleanup pass.
- **Probe cosmetic** — `legacy_libraries`/`colors` are `BrowserItemVector` shape; probe logs `<attr-error>`. Cosmetic only; 3-line fix to `_category_roots()` deferred.

---

## Routing around the one wall (GAP-02) — the primitives pattern

Macro-mapping *creation* isn't scriptable, but device/preset/rack *loading* is. So for any reusable instrument (the Fun Rack included):

1. **Build each rack-part once by hand** at the console — devices, macro mappings, names. (The irreducible climb.)
2. **Save as `.adg`** in the User Library — mappings baked into the file.
3. **Load programmatically via GAP-01** — one call instantiates the whole pre-mapped part. Proven for `.adg` at GATE 2.
4. **Tweak/compose via the value + variation + chain APIs** (GAP-08/09 once built).

The climb is one-time per part and compounds. See the separate build guide: `260521-blnkrd-primitives-library-build-guide-v1.md` (P1 Generative Engine, P2 Fragments, P3 Air & Color, Voice shelf).

### Multi-target macros + columnar surface (design principle)
A macro can drive **several** parameters at once → 16 macros = 16 *gestures*, each a constellation, not 16 single wires. The LCXL is 24 knobs + 8 faders + 16 buttons, naturally columnar (8 strips of 3 knobs + fader + 2 buttons, ×2 banks = 16 strips) — Allen-&-Heath-style block control. Design primitive macros as multi-target gestures laid out as surface blocks. (Detailed LCXL columnar layout to be drafted when the climb begins, at the controller.)

### The horizon — `.adg`-XML authoring (research track)
`.adg` = gzip XML; mappings live in the XML. Cowork could *author* arbitrary mappings by templating known-good `.adg` and dropping them in the User Library for GAP-01 to load — bypassing the GAP-02 wall entirely. Complex/undocumented/version-specific schema → genuine R&D, templating not blind generation. The path from "compose from parts" to "conjure arbitrary." Its own investigation; not a prerequisite for playing.

---

## Verification discipline (all bridge work)
- No fix is "done" until proven end-to-end against a live set, not asserted.
- A `doesn't exist` / `not supported` result must be **corroborated** before it drives a decision (the v1.1 position-property error and the slot-toggle assumption are the cautionary cases — both were doc claims the system contradicted).
- Build order within a gap: L1 → L2 → L3, tested at each layer. Never touch `.env`; never overwrite working config.

---

## Canonical location (to stop the drift)
Going forward, the **in-repo copy is canonical** — it lives next to the code, version-controlled, and Claude Code updates it as it builds. This v1.3 is the merge to install there as the single source of truth (it supersedes the outputs-side v1.1/v1.2 and Claude Code's repo v1). Major consolidations may still be snapshotted to outputs for reading, but there is one canonical file, not two.
