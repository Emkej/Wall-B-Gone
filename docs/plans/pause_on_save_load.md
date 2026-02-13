# RE_Kenshi Plugin Plan: Pause After Save Load (Force Paused) — Tasked + Testable

## Goal
When a **save game finishes loading**, the plugin will **force the game into a paused state** so characters **do not start acting** immediately.

## Scope
- Windows only
- RE_Kenshi plugin
- Trigger only: **loading a save game**
- Action: **force paused = true** (not toggle)
- KISS + performance-first + fail-safe

## Success Criteria
- After loading a save from main menu (or in-game load), the game is paused before any AI/simulation actions occur.
- Trigger occurs **exactly once per save load**.
- No pauses during normal zone streaming.
- No crash if hooks/flags are missing; feature disables itself cleanly.

---

## Configuration (v1)
Single config file (ini/json/toml — whichever your plugin framework already uses):

- `enabled = true`
- `pause_on_save_load = true`
- `pause_debounce_ms = 2000`
- `log_level = info` (optional)
- `debug_log_transitions = false` (optional)

Defaults:
- Enabled by default (can be turned off quickly if it misbehaves).

---

## Core State Machine (Minimal)

### State variables
- `bool load_in_progress = false`
- `bool pause_armed = false`
- `uint64_t last_pause_ms = 0`

### Definitions
- **Load start**: we detect the game entering a “loading a save” phase.
- **Playable tick**: first tick where simulation is active again (loading finished).

### Rules
- On load start → `pause_armed = true`
- On first playable tick after a load → if armed and debounce ok → **force pause**
- After firing → `pause_armed = false`

Fail-safe:
- If we can’t confidently detect save-load lifecycle → do nothing (feature disabled with log).

---

## Hook Points (Conceptual)

You need two capabilities:
1) A **tick** or recurring callback (per-frame or similar) to evaluate state transitions.
2) Access to either:
   - A reliable flag/function: “is loading save / in loading screen / in save load”, AND
   - A way to **force paused state**.

Preferred (KISS):
- Use a single tick hook; inside it:
  - detect transitions using available flags
  - set paused once

---

## Task Breakdown (each task has a clear in-game test)

---

### Task 0 — Feature skeleton + config + rate-limited logging
**Change**
- Add a feature module: `PauseOnSaveLoad`
- Read config keys:
  - `enabled`
  - `pause_on_save_load`
  - `pause_debounce_ms`
- Implement logging:
  - `log_info_once(key, message)` or rate-limited log helper

**Implementation details**
- Initialize defaults if config missing.
- On plugin init, log:
  - `PauseOnSaveLoad: enabled=<...> debounce_ms=<...>`

**In-game test**
- Start Kenshi with plugin enabled.
- Verify one init log line appears and no crash.

**Done when**
- You can enable/disable feature via config and see it reflected in logs.

---

### Task 1 — Find a stable tick/update hook (no load detection yet)
**Change**
- Hook a reliable place that runs frequently:
  - per-frame game update OR UI update OR main loop callback (whatever RE_Kenshi plugin gives you)
- Add a lightweight tick function:
  - `PauseOnSaveLoad::on_tick(now_ms)`

**Implementation details**
- Ensure `on_tick` is called continuously.
- Add a rate-limited log (e.g. once every 5 seconds):
  - `PauseOnSaveLoad: tick alive`

**In-game test**
- Run the game for ~20 seconds.
- Confirm you see the “tick alive” message at the expected interval.

**Done when**
- You have a safe recurring callback without performance impact.

---

### Task 2 — Detect “save load started” (log-only)
**Change**
- Implement a function:
  - `bool is_loading_save()` OR `bool is_in_loading_screen()` (use the best available)
- In `on_tick`, detect transition:
  - `if (!load_in_progress && is_loading_save()) { load_in_progress=true; ... }`

**Implementation details**
- On transition, log:
  - `PauseOnSaveLoad: load started`
- Do NOT arm pause yet; only detect.

**In-game test**
- From main menu, load a save.
- Verify you get exactly one “load started” log.

**Done when**
- You reliably detect the start of a save load.

---

### Task 3 — Detect “save load finished / first playable tick” (log-only)
**Change**
- In `on_tick`, detect transition:
  - `if (load_in_progress && !is_loading_save()) { load_in_progress=false; ... }`
- Log:
  - `PauseOnSaveLoad: load finished`

**Implementation details**
- If the flag bounces, you will address it in debounce later, but for now validate the signal.
- Optionally add a guard: only log “finished” if we previously saw “started”.

**In-game test**
- Load a save.
- Verify you see:
  - “load started”
  - then “load finished”
- Confirm there are no repeats after you’re in the world.

**Done when**
- You can identify a clean end-of-load moment.

---

### Task 4 — Arm the pause trigger on load start (still no pausing)
**Change**
- On “load started”:
  - `pause_armed = true`
- On “load finished”:
  - log `PauseOnSaveLoad: armed=<pause_armed>`

**Implementation details**
- Add a “one-shot per load” contract:
  - If a new load starts, re-arm regardless of previous state.

**In-game test**
- Load a save.
- Confirm:
  - armed becomes true during the load
  - remains true until load finished event

**Done when**
- Pause is armed exactly once per save load lifecycle.

---

### Task 5 — Implement “force paused = true” action (manual trigger first)
**Change**
- Implement a function:
  - `bool force_pause_enabled()` that sets **paused = true** (not toggle)
- Add a temporary debug key (or config flag) to trigger pause manually, once:
  - e.g. press F9 → force pause

**Implementation details**
- Preferred:
  - Call the internal “set paused” API if exposed.
- Fallback:
  - Write to a known pause state if RE exposes it safely.
- Return success/failure and log once:
  - `PauseOnSaveLoad: force_pause success=<...>`

**In-game test**
- Load into the world normally.
- Press the debug key.
- Verify:
  - Game pauses immediately.
  - Press again (or attempt again) does not unpause (since we force true).

**Done when**
- You can reliably force the game into paused state on demand.

---

### Task 6 — Connect pause trigger to “first playable tick after load”
**Change**
- On “load finished” (or the first tick immediately after it), if `pause_armed`:
  - If `now_ms - last_pause_ms >= pause_debounce_ms`:
    - Call `force_pause_enabled()`
    - `last_pause_ms = now_ms`
  - `pause_armed = false`

**Implementation details**
- Fire exactly once after each load.
- Log once per load:
  - `PauseOnSaveLoad: paused_after_load=true`

**In-game test**
- Load a save from menu.
- Expected:
  - You appear in the world and the game is paused.
  - Your characters do not start moving/doing jobs.
- Load again:
  - same behavior

**Done when**
- The feature works end-to-end in normal use.

---

### Task 7 — Debounce + bounce-proofing + streaming protection
**Change**
- Add guardrails:
  1) Only arm pause when a “save load started” event is detected (not general streaming).
  2) Debounce pause firing using `pause_debounce_ms`.
  3) Require the sequence: started → finished before firing.
- Optional: add a “min load duration” threshold:
  - If load started and finished in < X ms, ignore (helps reject non-save transitions).

**Implementation details**
- Track:
  - `uint64_t load_started_ms`
- Only accept “finished” if:
  - `load_started_ms != 0`

**In-game test**
- Walk around the world (streaming).
- Verify:
  - No pause triggers.
- Load a save:
  - Pause triggers once.
- Load rapidly twice:
  - Still one pause per load.

**Done when**
- It never pauses during normal play/streaming, only after save load.

---

### Task 8 — Final polish + disable paths
**Change**
- If any required signal is missing:
  - disable feature and log:
    - “PauseOnSaveLoad disabled: missing load detection”
- Add config:
  - `pause_on_save_load=false` disables the feature cleanly.
- Remove the temporary debug key trigger (or keep behind `debug=true`).

**In-game test**
- Set `pause_on_save_load=false`:
  - Load save → no auto pause
- Re-enable:
  - works again
- Verify no crash in either mode.

**Done when**
- Ship-ready: stable, predictable, easy to turn off.

---

## Notes (KISS decisions)
- Use a simple state machine (started/finished/armed).
- No polling beyond the tick you already have.
- No heavy work, no allocations in tick.
- Force paused state (never toggle).

---

## Optional Extensions (not in v1)
- On-screen toast: “Paused after load”
- Configurable “pause delay” (e.g. pause 250ms after playable tick)
- Pause only if not already paused (pure QoL preference)
