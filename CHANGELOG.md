# Changelog

## 0.4.2 (prepared 2026-11-02, not yet tagged)

- MCP server without the `mcp` package (the built-in stdio server): tool arguments with non-ASCII
  text, such as a board in a folder with a Chinese name, work on Windows. The server read stdin in
  the Windows code page (cp950, cp1252, ...) instead of UTF-8, so the path arrived garbled. Then
  either the server stopped while writing its reply (the client saw "Connection closed"), or the
  request no longer parsed and the reply was a parse error without the request's id, so the
  client waited for an answer that never came (seen with `測試_風扇板`). stdin and stdout are
  now UTF-8 with bare `\n` line ends, and invalid input bytes no longer stop the server. The CLI
  and the server on the official `mcp` SDK were not affected.

## 0.4.1 (prepared 2026-11-01, not yet tagged)

- `kcp doctor` finds the `claude` command for plugin updates: on PATH, or else the copy the Claude
  desktop app runs, which is not on PATH (Windows: `%APPDATA%\Claude\claude-code\<version>\<build>\claude.exe`).
  The update advice for an outdated plugin now has both steps (marketplace, then plugin) with a
  command that works on that machine.
- `kcp doctor --no-kicad` says kicad-cli was not checked instead of "not found".
- README: updating the plugin from the Claude desktop app, with a PowerShell snippet.

## 0.4.0 (prepared 2026-10-30, not yet tagged)

Fixes from a second cold-start trial (0.3.0: 20 friction points, none blocking; these are the
five that slowed the agent down).

- `kcp doctor` (MCP `check_setup`): the running version, every copy of the skill on the machine
  (Claude Code plugin and cache, `~/.claude/skills`, `~/.agents/skills`, `~/.codex/skills`,
  project folders) with its version, Python and kicad-cli; exit 1 with what to update or remove.
  It catches an outdated plugin, which the old version check could not see. Every MCP result now
  carries `kcp_version`. README: an "Updating" section (Claude Code does not auto-update plugins
  from third-party marketplaces by default).
- `kcp new`: `kcp_path.py` records the kcp version that made the project, skips older copies, and
  fails with the versions it found instead of importing an old copy. `python kcp_path.py` prints
  the copy in use.
- `kcp place edge --entry auto|left|right|top|bottom` (MCP `place_edge(entry=...)`) and
  `kcp.place.to_edge`: turn a connector so the wire or plug goes in from outside the board. Entry
  sides of stock KiCad 10 footprints (`kcp.place.ENTRY_SIDES`) were checked with 3D renders:
  Phoenix MKDS, MPT, PT and MSTBA, JST PH and XH face +y, JST EH faces −y, the barrel jack −x.
  Footprints with a "PCB Edge" mark use the mark, and the result reports how far the mark is
  from the board edge (`edge_mark.inside_mm`).
- `kcp new`'s placement script has an `EDGE` table that calls `to_edge`.
- `kcp drc` lists every violation, unconnected item and parity issue in `details`: the parts, what
  each item is ("R1 Reference text (F.SilkS)", "J1 pad 2 [GND]") and its position, named from the
  board file's uuids so the list reads the same in any KiCad UI language (`--markdown` prints a
  table; `kcp.kicad_cli.list_violations` in scripts). The `kcp new` rebuild prints them when DRC
  fails.

## 0.3.0 (prepared 2026-10-30, not yet tagged)

Fixes from a cold-start trial: an agent with no development context built a new 2-layer board
from the skill's docs alone and recorded where it got stuck.

- `kcp new <folder> [--copper 2|4]`: a generator project (build, place, route and rebuild scripts,
  `kcp_path.py` to find the skill, `layer_plan.json`) for a placeholder board that passes ERC,
  the netlist check, the fit check, DRC with parity, lint (preset T) and the Gerber readback.
- `kcp fab` (MCP `export_fab`): Gerbers + drill, a zip with README.txt and SHA256SUMS.txt, and a
  readback of the zip against the board. Library: `kcp.fab`.
- `kcp drc --refill --save` (MCP `run_drc(save=True)`) and `kcp.kicad_cli.refill_zones`: KiCad
  fills the zones and saves the board file.
- `kcp.project.write_project`: the `.kicad_pro` with design rules and netclasses (moved out of
  the example's build script).
- `kcp tracedrop`: pads sharing a number (both clips of a fuse holder) count as one pin; before,
  only the last pad was used and the net could read as not connected.
- `kcp previews`: copper layers drawn bottom first, so a B.Cu pour no longer hides the top-layer
  tracks of a 2-layer board; one page per outer layer when an outer layer has a pour.
- `kcp place edge` puts the courtyard and the silkscreen lines flush with the edge
  (`--courtyard-only` for the old behaviour); `place fit-check` reports silkscreen past the edge
  (`silk_edge`), which KiCad's DRC flags as `silk_edge_clearance`.
- `SKILL.md`: a version check at the start, where the skill lives after a plugin install, the
  CLI ↔ MCP tool table, and what needs Python rather than MCP alone. README: pick one install
  method and remove an older copied skill folder; `python` vs `python3` for the MCP server.
- The example's rebuild uses `kcp.project`, `kcp.kicad_cli.refill_zones` and `kcp.fab`; its board
  is unchanged.

## 0.2.0 (prepared 2026-10-29, not yet tagged)

- `kcp` board tools, standard-library Python 3.9+, no `pcbnew`:
  - `inspect`: the board as JSON (outline, layers, stackup, footprints, pads, nets, tracks, vias,
    zones; unconnected items from kicad-cli with `--drc`).
  - `lint`: tidiness score per preset (T/C/R) with pass/warn/fail; thresholds in
    `kcp/presets/lint.json`. Metrics: segments per mm and per connection, off-angle segments,
    turns per 10 mm, S-bend jogs, vias on power nets and per signal connection, layer
    main-direction conformity (with a layer plan), tracks on GND plane layers, non-GND pours,
    dangling ends, silkscreen over pads, part-row alignment.
  - `decisions`: blank rows in `PCB_DECISIONS.md` in any language; `--checkpoint` readiness.
  - `drc` / `erc`: kicad-cli reports summarised; DRC runs on a temporary copy.
  - Reads KiCad 10 boards (nets by name) and the older numbered-net format.
- `SKILL.md`: which stage calls which tool; layer plan saved as JSON for the lint.
- `examples/`: saved Part A defaults, layer plans (4L-S1, 4L-S2, 2L-a).
- `pyproject.toml` for an optional `pip install` (console script `kcp`).
- Board building on the file backend: `kcp.wiring` (schematic from a wiring plan; KiCad's own
  netlist read back for nets and parity), `kcp.board`, `kcp.footprints`, `kcp.place` (move, rows,
  arrays, edge placement, fit check), `kcp.route` (0/45/90 paths checked for clearance before
  writing, `bus` fan-outs, `lane_order`, `cleanup`), `kcp.previews`, `kcp.tracedrop`.
- `scripts/export_previews.py` and `scripts/trace_drop.py` ported to the file backend: same options,
  any Python 3.9+, no `pcbnew`. Nothing bundled imports `pcbnew` any more.
- MCP server (`kcp mcp`, registered in `plugin.json`): 16 tools, one per command; official SDK when
  installed (mcp 1.x FastMCP or 2.x MCPServer), built-in stdio server otherwise.
- Live mode through KiCad's IPC API (`kicad-python`): pass `live` instead of a board file; every
  edit is one KiCad commit that Ctrl+Z undoes. Tested against a stand-in for `kipy` only.
- Example `examples/stepper-carrier-2axis/`: NUCLEO-F446ZE + 2 × TMC2209 carrier generated from the
  wiring plan to the fab zip by one rebuild script; ERC/DRC/parity 0, no vias, lint passes preset
  T, Gerber readback matches. Decision file, brief, order spec and bring-up sheet included.
- References: rules the tools enforce now name the tool; `kicad-scripting.md` rewritten for the
  file backend; regenerated-energy check stresses driver voltage margin; pull-up placement tip.
- Fixes: the Gerber scripts print UTF-8 on any console (they crashed on cp950 Windows consoles).
- Tests: s-expression round trip, geometry, board model, all tools, building, routing, MCP and
  live backend (74 in total), plus a hand-written 4-layer test board that KiCad's own DRC confirms.

## 0.1.0 (first public release)

- Seven-stage KiCad workflow with four user checkpoints; no routing before placement is
  confirmed on a 1:1 printout.
- Design presets (Tidy, Compact, Robust) and 17 adjustable preference axes.
- `PCB_DECISIONS.md` handshake template: scope check, preferences, yes/no decisions for add-on
  circuits and technical checks, checkpoint sign-off, change log.
- Layout rules per style, circuit policy (add-on classes A–D, ratings, reverse-polarity options,
  regenerated energy), routing playbook with stackup options, verification and order-spec guide,
  Taiwan ordering notes, KiCad 10 scripting notes.
- Scripts: `export_previews.py`, `trace_drop.py` (voltage drop + IPC-2221 temperature rise,
  arcs, parallel paths, temperature-corrected copper), `gerber_readback.py` (layer order from X2
  attributes, outline, PTH/NPTH counts), `compare_gerbers.py` (geometry diff incl. arcs and slots).
- Unit tests for the parts of the scripts that run without KiCad.
