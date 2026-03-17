# Franz Plumbing — Autonomous Agent Platform

> A platform where vision-language models physically control a Windows 11 PC
> by looking at screenshots, thinking about what they see, and moving the mouse.
> Intelligence lives in VLM calls. Everything else is dumb plumbing.

---

## What This Is (For Non-Programmers)

Imagine you could sit a very smart robot in front of your computer, let it look at the screen
through a camera, think about what it sees, and then move the mouse and type on the keyboard
to accomplish tasks. That's what this project does — except the "robot" is a vision-language
model (a type of AI that understands images) running on your own PC.

The project is built like plumbing in a house:
- **Pipes** carry messages between components (the panel server)
- **Faucets** do physical actions on screen (the Win32 controller)
- **A window** shows you what's flowing through the pipes in real time (the dashboard)
- **Brains** are the smart parts that decide what to do (VLM calls)

The pipes don't care what flows through them. The faucets don't care who turned them on.
Each piece works independently. You can replace any brain with a completely different one —
chess, web browsing, form filling, game playing — and the plumbing just works.

---

## Architecture

### The Complete System — Every Component, Every Wire, Every Endpoint

This is the full picture. Every file, every HTTP endpoint, every subprocess call, every
data path. Nothing is hidden.

```mermaid
graph TB
    subgraph "Brain Process (any brain_*.py)"
        BRAIN_CHESS["🧠 brain.chess<br/>Chess Analysis Agent"]
        BRAIN_PARSER["🧠 brain.parser<br/>UCI Extraction Agent"]
        BRAIN_SDK["📦 brain_util.py<br/>route() capture() annotate()<br/>vlm_text() device() overlay()"]
    end

    subgraph "Panel Server (panel.py — HTTP Router + Sole Logger)"
        ROUTER["📡 POST /route<br/>{agent, recipients:[target], ...}"]
        LOGGER["📝 JSONL Logger<br/>_log() → runs/timestamp/log_NNNN.jsonl<br/>Zero truncation, every field"]
        SSE["📡 GET /events<br/>SSE: connected, update, keepalive"]
        LOGS_EP["📋 GET /logs<br/>?batch=&after= → JSONL lines"]
        READY_EP["✅ GET /ready<br/>{region, scale, run_dir}"]
        IMG_EP["🖼️ GET /images/filename.png"]
        ANN_REQ_EP["📎 GET /annotate-request?rid=<br/>Returns {image, overlays}"]
        RESULT_EP["📮 POST /result<br/>{request_id, image_b64}"]
        HTML_EP["🌐 GET / → panel.html"]

        CAP_H["📸 _handle_capture<br/>subprocess → win32.py capture"]
        ANN_H["🎨 _handle_annotate<br/>Write request JSON, wait 19s"]
        VLM_H["🤖 _handle_vlm<br/>Forward to LM Studio"]
        DEV_H["🖱️ _handle_device<br/>subprocess → win32.py actions"]
        LOG_H["📝 _handle_log<br/>(dead code — unused)"]
    end

    subgraph "Browser Dashboard (panel.html)"
        DASH["📊 PCB Diagram<br/>IC components + wires + trace"]
        CANVAS["🖼️ OffscreenCanvas<br/>Annotation Renderer<br/>drawPoly() → PNG base64"]
        REPLAY["⏯️ Replay Controls<br/>Play/Pause/Step/Scrub/Speed"]
        ELK_LAYOUT["📐 ELK.js Layered Layout"]
        GSAP_ANIM["✨ GSAP Wire Animations"]
    end

    subgraph "Win32 Subprocess (win32.py)"
        SCREEN["📸 capture --region --scale"]
        MOUSE["🖱️ click/drag/double_click/right_click"]
        KBD["⌨️ type_text/press_key/hotkey"]
        SCROLL["🔄 scroll_up/scroll_down"]
        CURSOR["📍 cursor_pos --region"]
        SELECT["🔲 select_region"]
    end

    subgraph "LM Studio (localhost:1235)"
        VLM["🤖 POST /v1/chat/completions<br/>OpenAI-compatible API"]
    end

    BRAIN_CHESS --> BRAIN_SDK
    BRAIN_PARSER --> BRAIN_SDK
    BRAIN_SDK -->|"HTTP POST"| ROUTER

    ROUTER --> CAP_H
    ROUTER --> ANN_H
    ROUTER --> VLM_H
    ROUTER --> DEV_H
    ROUTER --> LOG_H
    ROUTER -->|"every message"| LOGGER

    CAP_H -->|"subprocess.run()"| SCREEN
    DEV_H -->|"subprocess.run()"| MOUSE
    DEV_H -->|"subprocess.run()"| KBD
    DEV_H -->|"subprocess.run()"| SCROLL
    DEV_H -->|"subprocess.run()"| CURSOR
    VLM_H -->|"HTTP POST"| VLM

    SCREEN -->|"PNG on stdout"| CAP_H
    VLM -->|"JSON response"| VLM_H

    LOGGER -->|"event.set()"| SSE
    SSE -->|"event stream"| DASH
    DASH -->|"poll"| LOGS_EP
    DASH -->|"fetch"| IMG_EP
    DASH -->|"fetch"| ANN_REQ_EP
    CANVAS -->|"POST"| RESULT_EP
    RESULT_EP -->|"slot.event.set()"| ANN_H

    ELK_LAYOUT --> DASH
    GSAP_ANIM --> DASH
    REPLAY --> DASH

    style BRAIN_CHESS fill:#1a1a2e,stroke:#a3e635,stroke-width:2px,color:#e0e0ea
    style BRAIN_PARSER fill:#1a1a2e,stroke:#a3e635,stroke-width:2px,color:#e0e0ea
    style BRAIN_SDK fill:#1a1a2e,stroke:#a3e635,stroke-width:1px,color:#e0e0ea
    style ROUTER fill:#1a1a2e,stroke:#4a9eff,stroke-width:2px,color:#e0e0ea
    style LOGGER fill:#1a1a2e,stroke:#4a9eff,stroke-width:1px,color:#e0e0ea
    style VLM fill:#1a1a2e,stroke:#f97316,stroke-width:2px,color:#e0e0ea
    style DASH fill:#1a1a2e,stroke:#c084fc,stroke-width:2px,color:#e0e0ea
    style CANVAS fill:#1a1a2e,stroke:#c084fc,stroke-width:1px,color:#e0e0ea
    style SCREEN fill:#1a1a2e,stroke:#3ecf8e,stroke-width:2px,color:#e0e0ea
```

### Chess Benchmark — Full Round Trip

This shows exactly what happens during one chess move, from screenshot to physical drag:

```mermaid
sequenceDiagram
    participant C as brain.chess
    participant P as brain.parser
    participant SDK as brain_util.py
    participant R as Panel Router
    participant W as Win32
    participant BR as Browser
    participant V as LM Studio

    Note over C: Loop starts

    C->>SDK: capture("chess", region, scale)
    SDK->>R: POST /route {agent:"chess", recipients:["win32_capture"]}
    R->>R: _log("route")
    R->>W: subprocess: capture --region --scale
    W-->>R: PNG bytes on stdout
    R->>R: _save_png(), _log("capture_done")
    R-->>SDK: {image_b64: "..."}
    SDK-->>C: base64 string

    C->>SDK: annotate("chess", image, overlays=[grid+arrows])
    SDK->>R: POST /route {agent:"chess", recipients:["annotate"]}
    R->>R: write {rid}_annotate_request.json
    R->>R: _log("annotate_request"), slot.event.wait(19s) ⏳
    R-->>BR: SSE update
    BR->>R: GET /annotate-request?rid=...
    R-->>BR: {image, overlays}
    BR->>R: GET /images/..._input.png
    BR->>BR: OffscreenCanvas: drawImage + drawPoly
    BR->>R: POST /result {request_id, image_b64}
    R->>R: slot.event.set() ✅, _log("annotate_done")
    R-->>SDK: {image_b64: "annotated..."}
    SDK-->>C: annotated base64

    C->>SDK: vlm_text("chess", {system, user, image})
    SDK->>R: POST /route {agent:"chess", recipients:["vlm"]}
    R->>R: _log("vlm_forward")
    R->>V: POST /v1/chat/completions
    V-->>R: {choices, usage}
    R->>R: _log("vlm_response")
    R-->>SDK: full VLM response
    SDK-->>C: "Based on the board, White should play Nf3..."

    Note over C,P: Parser agent receives chess reply as text

    C->>SDK: vlm_text("parser", {system:PARSER, user:chess_reply})
    SDK->>R: POST /route {agent:"parser", recipients:["vlm"]}
    R->>V: POST /v1/chat/completions
    V-->>R: "g1f3"
    R-->>SDK: VLM response
    SDK-->>P: "g1f3"

    Note over C: _parse_uci("g1f3") → "g1f3" ✓

    C->>SDK: device("chess", region, [{type:"drag", x1,y1,x2,y2}])
    SDK->>R: POST /route {agent:"chess", recipients:["win32_device"]}
    R->>R: _log("action_dispatch")
    R->>W: subprocess: drag --from_pos --to_pos --region
    W-->>R: exit code 0
    R->>R: _log("device_done")
    R-->>SDK: {ok: true}

    Note over C: sleep(post_move_delay), then loop
```

### Annotation Round-Trip — The Non-Obvious Part

The annotation system is the most complex data flow. The brain needs overlays drawn on
a screenshot, but the rendering happens in the browser (because OffscreenCanvas is the
simplest way to composite images with vector overlays). Here's exactly how it works:

```mermaid
sequenceDiagram
    participant Brain
    participant Panel
    participant Disk
    participant SSE
    participant Browser

    Brain->>Panel: POST /route {annotate, image_b64, overlays}
    Panel->>Disk: save {rid}_annotate_input.png
    Panel->>Disk: write {rid}_annotate_request.json
    Panel->>Panel: _log("annotate_request")
    Panel->>SSE: _notify_html() → event.set()
    Panel->>Panel: slot.event.wait(19s) ⏳

    SSE->>Browser: event: update
    Browser->>Panel: GET /logs?batch=...&after=...
    Panel-->>Browser: [{event:"annotate_request", request_id:"..."}]
    Browser->>Browser: processEntry → handleAnnotation(rid)
    Browser->>Panel: GET /annotate-request?rid=...
    Panel-->>Browser: {image:"..._input.png", overlays:[...]}
    Browser->>Panel: GET /images/..._input.png
    Panel-->>Browser: PNG bytes
    Browser->>Browser: OffscreenCanvas: drawImage + drawPoly
    Browser->>Browser: convertToBlob → FileReader → base64
    Browser->>Panel: POST /result {request_id, image_b64}

    Panel->>Panel: slot.event.set() ✅
    Panel->>Disk: save {rid}_annotate_output.png
    Panel->>Panel: _log("annotate_done")
    Panel-->>Brain: {image_b64: "annotated..."}
```

### File Independence — Process Boundaries

Every file is isolated by a process boundary. They communicate only through HTTP or
subprocess stdio. You can replace any one file without touching the others.

```mermaid
graph LR
    subgraph "Process Boundaries"
        A["panel.py<br/>🔵 HTTP Server Process<br/>748 lines"]
        B["brain_*.py<br/>🟢 Brain Process<br/>217 lines"]
        C["win32.py<br/>🟡 Subprocess per call<br/>854 lines"]
        D["panel.html<br/>🟣 Browser Tab<br/>913 lines"]
        E["LM Studio<br/>🟠 Separate Process"]
        F["brain_util.py<br/>🟢 SDK (imported by brain)<br/>180 lines"]
    end

    F -.->|"import"| B
    B ---|"HTTP POST /route"| A
    A ---|"subprocess.run()"| C
    A ---|"HTTP POST /v1/chat/completions"| E
    A ---|"SSE + HTTP GET/POST"| D
    D ---|"HTTP POST /result"| A

    style A fill:#131318,stroke:#4a9eff,stroke-width:2px,color:#e0e0ea
    style B fill:#131318,stroke:#3ecf8e,stroke-width:2px,color:#e0e0ea
    style C fill:#131318,stroke:#f97316,stroke-width:2px,color:#e0e0ea
    style D fill:#131318,stroke:#c084fc,stroke-width:2px,color:#e0e0ea
    style E fill:#131318,stroke:#ff4455,stroke-width:2px,color:#e0e0ea
    style F fill:#131318,stroke:#3ecf8e,stroke-width:1px,color:#e0e0ea
```

### Coordinate System

All coordinates pass through NORM-space (0–1000) as the universal language. The brain
never knows screen resolution. Win32 never knows chess squares. The panel just passes
numbers through.

```mermaid
graph LR
    UCI["UCI Square<br/>e.g. e2"] -->|"_uci_to_norm()"| NORM["NORM Space<br/>0–1000<br/>e.g. (562, 813)"]
    NORM -->|"device() payload"| PANEL["Panel Router"]
    PANEL -->|"--from_pos 562,813"| WIN32["win32.py"]
    WIN32 -->|"_norm_to_screen_pixel()"| PIXEL["Screen Pixel<br/>e.g. (487, 623)"]
    PIXEL -->|"SetCursorPos()"| SCREEN["Physical Screen"]

    style NORM fill:#131318,stroke:#3ecf8e,stroke-width:2px,color:#e0e0ea
```


### Dashboard — PCB-Style Electronic Diagram

The browser dashboard (`panel.html`) renders the entire system as an interactive
printed circuit board. Every component is an IC package. Every message is a wire.
Every event is visible in real time.

```mermaid
graph TB
    subgraph "Browser Dashboard — panel.html (913 lines)"
        subgraph "Canvas Layer"
            IC_PANEL["📡 PANEL IC<br/>pins: brain_in, result_in,<br/>capture, annotate, vlm, device"]
            IC_VLM["🤖 VLM IC<br/>pins: request, response"]
            IC_WIN32["🖥️ WIN32 IC<br/>pins: capture_cmd, device_cmd,<br/>capture_out, device_out"]
            IC_BROWSER["🌐 BROWSER IC<br/>pins: annotate_req, result"]
            IC_CHESS["🧠 BRAIN.CHESS IC<br/>sub-diagram: RAW img, VLM img,<br/>SYS prompt, USR prompt, REPLY"]
            IC_PARSER["🧠 BRAIN.PARSER IC<br/>sub-diagram: SYS prompt,<br/>USR prompt, REPLY"]
        end

        subgraph "Wire Layer (SVG)"
            WIRES["Cubic Bezier Wires<br/>+ Arrow Markers<br/>+ Traveling Dots (GSAP)<br/>+ Event Labels"]
        end

        subgraph "Layout Engine"
            ELK["ELK.js Layered Layout<br/>direction: RIGHT<br/>uses actual DOM dimensions"]
        end

        subgraph "Signal Trace (fixed bottom 140px)"
            TRACE["Clickable Log Rows<br/>timestamp | event | agent | label<br/>+ expandable fields JSON"]
            REPLAY_BAR["Replay Bar<br/>◀ STEP | ▶ PLAY | STEP ▶<br/>Scrubber Slider<br/>Speed: 0.25× to 16×"]
        end

        subgraph "Cross-Reference System"
            XREF["Click trace row → highlight request_id + flash wire<br/>Click IC → highlight all trace rows for component"]
        end

        subgraph "Annotation Pipeline"
            ANN["handleAnnotation(rid)<br/>→ fetch /annotate-request<br/>→ fetch /images/input.png<br/>→ OffscreenCanvas drawPoly<br/>→ POST /result {image_b64}"]
        end
    end

    IC_PANEL -->|"wire"| IC_VLM
    IC_PANEL -->|"wire"| IC_WIN32
    IC_PANEL -->|"wire"| IC_BROWSER
    IC_CHESS -->|"wire"| IC_PANEL
    IC_PARSER -->|"wire"| IC_PANEL

    ELK -->|"positions"| IC_PANEL
    ELK -->|"positions"| IC_VLM
    ELK -->|"positions"| IC_WIN32
    ELK -->|"positions"| IC_BROWSER
    ELK -->|"positions"| IC_CHESS
    ELK -->|"positions"| IC_PARSER

    WIRES -->|"animations"| TRACE
    XREF -->|"bidirectional"| TRACE
    XREF -->|"bidirectional"| WIRES

    style IC_PANEL fill:#131318,stroke:#4a9eff,stroke-width:2px,color:#e0e0ea
    style IC_VLM fill:#131318,stroke:#f97316,stroke-width:2px,color:#e0e0ea
    style IC_WIN32 fill:#131318,stroke:#3ecf8e,stroke-width:2px,color:#e0e0ea
    style IC_BROWSER fill:#131318,stroke:#c084fc,stroke-width:2px,color:#e0e0ea
    style IC_CHESS fill:#131318,stroke:#a3e635,stroke-width:2px,color:#e0e0ea
    style IC_PARSER fill:#131318,stroke:#a3e635,stroke-width:2px,color:#e0e0ea
```

---

## What Changed — Before vs After

### The Dashboard (panel.html)

**Before:** Three stacked panels — a flat topology graph, a separate agent state panel,
and a separate event log. Nodes were plain boxes. No cross-referencing. No replay.
No wire labels. No IC packages. No pin system. interact.js dependency for panel resizing.

**After:** One unified PCB-style electronic diagram. Every component is an IC package
with typed pins, colored by role. Brain agents have full sub-diagrams inside their IC
showing images, prompts, and replies — always visible, never collapsed. Wires show
event labels with duration and token counts. Traveling dots animate along wires during
data flow. A signal trace bar at the bottom shows every event as a clickable row.
Clicking a trace row highlights all events in the same request and flashes the
corresponding wire. Clicking an IC highlights all trace rows involving that component.
Full replay controls with step forward/back, play/pause, scrubber, and speed control
from 0.25× to 16×.

| Feature | Before | After |
|---------|--------|-------|
| Layout | 3 separate panels | 1 unified PCB diagram |
| Components | Flat boxes | IC packages with pins |
| Component types | All same style | 5 types: panel 📡, vlm 🤖, win32 🖥️, browser 🌐, brain 🧠 |
| Brain agents | Separate panel | Sub-diagrams inside IC (images + prompts + reply) |
| Grouping | None | Dashed "BRAIN PROCESS" boundary box |
| Wires | Plain lines | Cubic beziers + arrow markers + traveling dots + labels |
| Wire labels | None | Event name + duration + tokens + 📷 |
| Event log | Separate panel | Signal trace bar (fixed bottom, always visible) |
| Cross-reference | None | Bidirectional: trace↔wire, trace↔IC |
| Replay | None | Play/Pause/Step/Scrub/Speed (0.25×–16×) |
| Node sizing | Hardcoded 90×32 | Actual DOM offsetWidth/offsetHeight |
| Drag | interact.js library | Native pointer events |
| Auto-layout | ELK with wrong sizes | ELK with real dimensions |
| Resize | Manual panel resize | ResizeObserver auto-relayout |
| Error visibility | Silent | Red borders, red pin dots, red trace rows |
| Magic values | `N = 1000` inline | `const NORM = 1000` named constant |
| Error handling | Empty `catch(e){}` | All catch blocks log to `console.error` |
| CDN dependencies | GSAP + MotionPath + ELK + interact.js | GSAP + MotionPath + ELK (removed interact.js) |

### The Python Backend (panel.py, brain_util.py, brain_chess_players.py, win32.py)

These files were audited and hardened in a previous session. Key fixes that remain in place:

| Fix | What Changed |
|-----|-------------|
| Annotation timeout handling | `handleAnnotation` now logs errors instead of silently failing |
| Annotate-then-VLM safety | Brain returns early on empty annotate (VLM never sees raw image) |
| VLM max_tokens | Chess agent: 200 → 1024 tokens |
| `_vlm_params` zero bug | `match/case` replaced with `is None or is False` identity checks |
| Error logging | All `_handle_*` functions log failures with full context |
| CRLF line endings | All files normalized to LF |

---

## Replay Feature

### How It Works Today

When the SSE connection drops (either because the brain process finished or you're viewing
a past run), the replay bar appears at the bottom of the signal trace. It lets you:

1. **Step forward** (STEP ▶) — advance one event, highlight the trace row, flash the wire
2. **Step backward** (◀ STEP) — go back one event
3. **Play/Pause** (▶ PLAY / ⏸ PAUSE) — auto-advance through events
4. **Scrub** — drag the slider to jump to any point in the log
5. **Speed control** — 0.25× (slow motion) to 16× (fast forward)

To replay a past run:
```bash
python panel.py --replay runs/20260317_143022
```

### Future Replay Improvements

These are planned but not yet implemented:

- **Timeline heatmap** — color the scrubber bar by event density and error rate
- **Breakpoints** — pause replay when a specific event type or agent is hit
- **Filter by agent** — replay only events involving a specific brain agent
- **Side-by-side diff** — compare two runs visually
- **Export replay as video** — render the PCB animation to MP4
- **Bookmark events** — mark interesting moments during replay for later review
- **Replay speed curves** — slow down automatically around errors, speed up during idle
- **Persistent IC positions** — save/restore IC layout positions across sessions (currently resets on reload)

---

## Running

### Live Mode
```bash
python panel.py brain_chess_players.py
```
This will:
1. Ask you to select a screen region (drag a rectangle)
2. Ask you to select a horizontal scale reference
3. Start the panel server on `http://127.0.0.1:1236`
4. Open the dashboard in your browser
5. Launch the brain process

### Replay Mode
```bash
python panel.py --replay runs/20260317_143022
```
Opens the dashboard with all logged events from that run. Use the replay controls
to step through what happened.

---

## File Map

| File | Lines | Role | Process Boundary |
|------|-------|------|-----------------|
| `panel.py` | 748 | HTTP router + sole logger | Server process |
| `brain_util.py` | 180 | SDK for brain→panel communication | Imported by brain |
| `brain_chess_players.py` | 217 | Chess playing brain (example) | Brain process |
| `win32.py` | 854 | Screen capture + mouse/keyboard | Subprocess per call |
| `panel.html` | 913 | PCB dashboard + annotation renderer | Browser tab |

Total: **2,912 lines** across 5 files. No frameworks. No build step. No node_modules.

---

## Known Issues

These are real bugs or gaps found during the latest codebase audit (2026-03-17):

### Logging Gaps in panel.py

| Location | Issue | Impact |
|----------|-------|--------|
| `_handle_capture` line 253 | No `_log()` when capture returns early due to missing `capture_scale`/`capture_size` | Silent failure — brain gets error but log has no record |
| Unknown route target line 653 | No `_log()` when `recipients[0]` doesn't match any handler | Unknown targets vanish from the log |
| Orphaned `/result` POST line 666 | No `_log()` when `_pending` has no matching slot (browser sends result for expired/unknown rid) | Orphaned annotations invisible |
| `_log()` lines 125-127 | `duration=0` and `tokens=0` are omitted from log entries | Loses the information that a call completed with zero duration/tokens vs field being absent |

### Silent Failures in Brain Code

| Location | Issue | Impact |
|----------|-------|--------|
| `brain_chess_players.py` line 206 | `except Exception: result = ""` — catches everything, logs nothing | Brain crashes are invisible; loop just retries |
| `brain_util.py` lines 119, 122 | `vlm_text()` returns `""` on error, discards error details from response | Brain can't distinguish "VLM returned empty" from "VLM returned HTTP 500" |

### Dashboard Limitations

| Issue | Detail |
|-------|--------|
| IC positions reset on reload | No `localStorage` persistence — ELK re-layouts from scratch every time |
| `_handle_log` is dead code | Nothing in `brain_util.py` or any brain calls the `"log"` target |
| NORM defined in 3 places | `brain_util.py:12`, `win32.py:29`, `panel.html:160` — all say 1000, but if one changes the others won't know |


---

## Claude Opus 4.6 Continuation Prompt

Copy the block below into a new chat with Claude Opus 4.6 (or any capable model).
It contains everything needed to continue working on any single file in this project
without prior conversation history.

---

<details>
<summary><strong>Click to expand the full continuation prompt</strong></summary>

```
You are working on Franz Plumbing — an autonomous agent platform where VLMs physically
control a Windows 11 PC by looking at screenshots and moving the mouse. The codebase is
5 files, 2912 lines total, zero frameworks, zero build steps.

=== ARCHITECTURE ===

5 independent files, each isolated by process boundaries. They communicate ONLY through
HTTP or subprocess stdio. You can replace any one file without touching the others.

  panel.py (748 lines) — HTTP server + sole logger. All logging goes through _log().
    Endpoints: GET / (serves panel.html), GET /events (SSE), GET /logs?batch=&after=,
    GET /ready, GET /images/<file>, GET /annotate-request?rid=, POST /route, POST /result.
    POST /route dispatches to: _handle_capture (win32_capture), _handle_annotate (annotate),
    _handle_vlm (vlm), _handle_device (win32_device), _handle_log (log — dead code).
    Logs to runs/<timestamp>/log_NNNN.jsonl, rotates every 50 lines.
    Images saved to runs/<timestamp>/images/.

  brain_util.py (180 lines) — SDK imported by brain files. Functions: route(), capture(),
    annotate(), vlm_text(), device(), overlay(), make_vlm_request(), parse_brain_args().
    All communication goes through route() → POST /route on panel.py.

  brain_chess_players.py (217 lines) — Example brain. Loop: capture → annotate (grid+arrows)
    → vlm_text (chess analysis) → vlm_text (parser extracts UCI) → device (drag piece).
    Uses NORM-space coordinates (0-1000). _uci_to_norm() converts chess squares.

  win32.py (854 lines) — Windows-only subprocess. Commands: capture, click, double_click,
    right_click, type_text, press_key, hotkey, scroll_up, scroll_down, drag, cursor_pos,
    select_region. All coordinates in NORM-space, converted to screen pixels internally.
    Pure ctypes — no pywin32, no PIL.

  panel.html (913 lines) — Single-file browser dashboard. PCB-style electronic diagram.
    CDN deps: GSAP 3.12.7 + MotionPathPlugin, ELK.js 0.9.3. No interact.js.
    IC components with typed pins, cubic bezier wires with traveling dots, signal trace
    bar with replay controls, bidirectional cross-referencing, annotation rendering via
    OffscreenCanvas. All JS in one <script type="module"> block.

=== KEY PROTOCOLS ===

NORM-space: All coordinates are 0-1000. Brain never knows screen resolution. Win32
converts to pixels. panel.html uses NORM for drawPoly overlay rendering. Defined as
constant in 3 places: brain_util.py:12, win32.py:29, panel.html:160.

Annotation round-trip: Brain calls annotate() → panel.py writes request JSON + waits
19s → SSE notifies browser → browser fetches request + image → OffscreenCanvas renders
overlays via drawPoly() → POSTs base64 result → panel.py unblocks → returns to brain.
This is the most complex data flow. The browser is the renderer because OffscreenCanvas
is the simplest way to composite images with vector overlays.

SSE + polling: Browser opens EventSource to /events. On "connected" and "update" events,
it polls /logs?batch=<name>&after=<line>. Batches are log_0000.jsonl, log_0001.jsonl etc.
Polling advances through batches automatically.

Log entry format: {ts, event, from, to, agent, request_id, label, error, finish_reason,
duration, tokens, image, fields:{...extra}}. "from"/"to" values: brain.<agent>, panel,
win32, vlm, browser.

=== CODING RULES ===

- No comments in code. Zero. The code must be self-documenting.
- No frameworks, no build steps, no node_modules.
- Modern Python 3.12+ (match/case, dataclasses with slots, type hints).
- Modern JS (ES modules, async/await, template literals, destructuring).
- All files use LF line endings, never CRLF.
- All catch/except blocks must log errors, never silently swallow.
- Named constants instead of magic numbers (NORM, not 1000).
- Each file is independent — communicate only through HTTP or subprocess.
- panel.py is the SOLE logger. Brains and win32 never write logs directly.
- Minimal code only — absolute minimum needed to address requirements.

=== TECHNOLOGIES ===

Python: stdlib only (http.server, subprocess, threading, json, urllib, uuid, base64,
dataclasses, pathlib, zlib, ctypes). No pip dependencies.
JS: GSAP 3.12.7 (wire animations, traveling dots), ELK.js 0.9.3 (layered graph layout),
OffscreenCanvas (annotation rendering). No React, no Vue, no jQuery.
Win32: Pure ctypes against user32.dll, gdi32.dll, kernel32.dll. Manual PNG encoding
via zlib. No PIL, no pywin32.

=== HOW TO ANALYZE LOG FILES ===

Logs are in runs/<timestamp>/log_NNNN.jsonl. Each line is one JSON object.
To trace a full request: grep by request_id — all events in one round-trip share the
same UUID. The sequence for a chess move is:
  route → capture_done → annotate_request → annotate_done → vlm_forward → vlm_response
  → vlm_forward (parser) → vlm_response (parser) → action_dispatch → device_done

Key fields to check:
  - error: true means something failed
  - finish_reason: "stop" is normal, "length" means truncated, "error" means VLM failed
  - duration: seconds for the operation
  - tokens: completion tokens used
  - fields.vlm_reply: the actual VLM response text
  - fields.system_prompt / fields.user_message: what was sent to VLM
  - image: filename of saved PNG (in images/ subdirectory)

To find problems: grep for "error":true, check finish_reason:"length" (truncated output),
look for missing capture_done after route (capture failed silently), check for
annotate_timeout (browser didn't respond in 19s).

=== HOW TO WORK WITH THE SYSTEM ===

1. Read the single file you're modifying. Each file is self-contained.
2. Check the Known Issues section in README.md for current bugs.
3. If modifying panel.html: the JS is one continuous block (lines 157-911). Functions
   are organized: constants → IC management → agent rendering → wires/layout →
   trace/cross-ref → annotation → polling/replay.
4. If modifying panel.py: all handlers are _handle_* functions. _log() is the central
   logging function. PanelHandler.do_GET/do_POST dispatch by path.
5. If modifying brain code: use brain_util.py SDK functions only. Never import panel.py.
6. If modifying win32.py: it's a CLI tool, not a library. Test with subprocess.
7. Run with: python panel.py brain_chess_players.py (live) or
   python panel.py --replay runs/<dir> (replay past run).

=== REPLAY FEATURE ===

When SSE disconnects (brain finished or viewing past run), the replay bar appears.
Controls: ◀ STEP (back one event), ▶ PLAY/⏸ PAUSE (auto-advance), STEP ▶ (forward
one event), scrubber slider (jump to any point), speed control (0.25× to 16×).
Replay highlights trace rows and flashes corresponding wires.

Planned improvements not yet implemented: timeline heatmap on scrubber, breakpoints
by event type, agent filtering, side-by-side run comparison, video export, bookmarks,
auto-speed curves (slow on errors, fast on idle), persistent IC positions via localStorage.

=== KNOWN ISSUES (as of 2026-03-17) ===

panel.py:
  - Line 253: _handle_capture returns error without _log() when missing scale/size
  - Line 653: unknown route target returns error without _log()
  - Line 666: orphaned /result POST (no pending slot) not logged
  - Lines 125-127: _log() omits duration=0 and tokens=0 (loses zero vs absent distinction)

brain_chess_players.py:
  - Line 206: except Exception: result="" — catches everything, logs nothing

brain_util.py:
  - Lines 119,122: vlm_text() returns "" on error, discards error details

panel.html:
  - IC positions reset on every page reload (no localStorage persistence)

Dead code:
  - _handle_log in panel.py — nothing ever sends to the "log" target

NORM duplication:
  - Defined independently in brain_util.py:12, win32.py:29, panel.html:160
```

</details>

---

*Last updated: 2026-03-17*
