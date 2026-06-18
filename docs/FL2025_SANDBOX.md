# FL Studio 2025 sub-interpreter sandbox — bridge incompatibility

**TL;DR:** On **FL Studio 2025, build 25.2.5** (Windows, Python "MIDI scripting
version 40"), control-surface scripts run inside a CPython **sub-interpreter
that forbids creating both OS threads and sockets**. The current TCP-server
bridge therefore cannot open its port. A move to **file-based IPC** is required
to support this build.

Reproduced end-to-end on a clean install (FL Studio 2025 trial) on 2026-06-18.

## Setup notes (these work and are worth documenting for users)

- The bridge `device_*.py` is correctly discovered when placed in
  `Documents\Image-Line\FL Studio\Settings\Hardware\<folder>\` — it appears in
  the MIDI **Controller type** dropdown under a **"Scripts"** section near the
  **top** of the list (NOT alphabetically among the built-in controllers — this
  trips people up).
- With no physical MIDI device, **loopMIDI** + a virtual port is required so FL
  has an input line to bind the script to. FL auto-detects the loopMIDI port in
  the Input list (no "Refresh device list" needed).
- New controller scripts are only scanned at **FL startup** — "Update MIDI
  scripts" does *not* pick them up.
- The controller-type assignment for a virtual loopMIDI port is **not persisted**
  across FL restarts (it reverts to "(generic controller)").

## The blocker — three layered failures in `OnInit`

Observed in FL's **View > Script output** (loopMIDI Port tab), in order, as the
bridge code was fixed:

1. **Daemon thread (original code):**
   ```
   RuntimeError: daemon threads are disabled in this (sub)interpreter
       OnInit -> threading.Thread(..., daemon=True).start()
   ```
2. **Non-daemon thread (after removing `daemon=True`):**
   ```
   SystemError: <built-in function start_new_thread> returned NULL without setting an exception
       OnInit -> threading.Thread(...).start()
   ```
   → the sub-interpreter forbids starting *any* OS thread.
3. **Socket (after moving to a threadless, OnIdle-pumped design):**
   ```
   failed to bind bridge port: <slot wrapper '__init__' of '_socket.socket' objects> returned NULL without setting an exception
       OnInit -> socket.socket(AF_INET, SOCK_STREAM)
   ```
   → the sub-interpreter also forbids creating a socket.

Both `start_new_thread` and `_socket.socket.__init__` returning **"NULL without
setting an exception"** are the signature of C-extension slot wrappers that are
not usable in this CPython sub-interpreter context (multi-phase-init / per-
interpreter isolation in 3.12+).

## What this PR changes

Refactors the FL-side bridge from a **background server thread** to a
**threadless, non-blocking socket pumped from `OnIdle`** (FL's main thread):

- `OnInit` opens a non-blocking listening socket (no thread).
- `OnIdle` does `accept()` / buffered `recv()` / frame-parse / `send()` each tick.
- Per-client recv buffers handle partial frames.
- `OnDeInit` closes the socket + clients (no thread join).

This **fixes the thread crashes (#1, #2)** and makes the script **fail
gracefully** instead of aborting `OnInit` when the socket can't be created — so
the bridge keeps working on FL builds that *do* allow sockets, and no longer
hard-crashes on those that don't.

## Still required for build 25.2.5: file-based IPC

Because this build blocks sockets too, full functionality here needs a
transport that uses **neither threads nor sockets**:

- FL script: in `OnIdle`, poll a request file (e.g. `fLMCP_rpc_request.json`),
  execute the action on the main thread, write `fLMCP_rpc_response.json`.
- MCP server (`src/`): swap the TCP client for a file-write + poll-for-response
  transport (a `--transport file` option, keeping TCP as default).

The piano-roll path already uses file staging, so the pattern is proven.

## Environment
- FL Studio 2025, **build 25.2.5** (trial), Windows 11
- FL "MIDI scripting version: 40"
- loopMIDI virtual port; bridge at `...\Settings\Hardware\fLMCP Bridge\`
