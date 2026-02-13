# RE_Kenshi Plugin Plan: KO / Unconscious HUD Highlight (Tasked, Test-After-Each)

## Scope Lock (confirmed)
- Windows only, RE_Kenshi **plugin**
- v1: HUD marker, strict KO/unconscious only, radius-limited (B)
- v2: hold-key gate (C), no toggle
- KISS, performance-first, fail-safe

---

## Task 0 — Baseline plugin skeleton + safe logging
**Change**
- Ensure plugin loads/unloads cleanly.
- Add a small logging helper (info/warn/error) with rate-limit support.
- Add config loader stub (even if it only reads `enabled=true` initially).

**In-game test**
- Launch Kenshi with the plugin installed.
- Verify:
  - No crash on startup.
  - A single log line confirms plugin init (“KOHighlight: loaded”).
  - Optional: a config value is printed (enabled=true).

**Done when**
- You can reliably see plugin init log every run.

---

## Task 1 — Minimal “is KO/unconscious” probe (log-only, no scanning)
**Change**
- Implement a function: `bool is_unconscious(Character* c)` (or your RE_Kenshi equivalent).
- Do NOT scan the world yet.
- Choose one known character reference you can safely access (e.g., player character handle if exposed).
- Log the unconscious status at a low frequency (e.g., once per second).

**In-game test**
- Start the game, stand still.
- Verify:
  - Logs show “player unconscious=false” (normally).
  - If you get knocked out (or load a save where you are down), it flips to true.

**Done when**
- The KO predicate returns sensible results without crashing.

---

## Task 2 — Add a rate-limited update tick (still log-only)
**Change**
- Add a small scheduler:
  - `update_interval_ms` default 150ms
  - Track `last_update_time`
- Hook a reliable “game update” or “per-frame” point and run your update tick only when interval elapses.
- For now, log only: “update tick ran” at a very low rate (e.g., once per second) to confirm cadence.

**In-game test**
- Verify:
  - The tick runs repeatedly and stably.
  - No performance impact.
  - No spam (rate limit works).

**Done when**
- You have a stable place to run periodic work.

---

## Task 3 — Collect active/loaded characters (no filter yet), count-only
**Change**
- Find the safest way to iterate “active/loaded” characters exposed by RE_Kenshi.
- In the update tick, iterate and count them.
- Log: “active characters: N” (rate-limited to e.g. once per 2 seconds).

**In-game test**
- Go to a town and then out into wilderness.
- Verify:
  - N increases in towns, decreases outside.
  - No stutter/crash during iteration.

**Done when**
- You can safely iterate active characters without world-wide scanning.

---

## Task 4 — Add radius filtering (B) + KO filtering, still log-only
**Change**
- Add camera position query (or closest equivalent).
- In update tick:
  - Filter active characters by `dist² <= radius²`
  - Filter by `is_unconscious == true`
- Log: “KO in radius: K” (rate-limited).

**In-game test**
- Knock out an NPC near you (or find one).
- Verify:
  - K goes from 0 → 1 when a KO body is nearby.
  - Walk away beyond radius → K returns to 0 after next tick.

**Done when**
- The correct targets are detected in radius with no crashes.

---

## Task 5 — Introduce target cache (no rendering yet)
**Change**
- Implement `std::vector<HighlightTarget> targets`.
- In update tick:
  - Refresh targets list (either rebuild each tick for KISS, or refresh + cleanup).
  - Store `entity handle` + `world_pos` anchor + `last_seen`.
- Log: list size K (rate-limited).

**In-game test**
- Same as Task 4, but now validate:
  - Targets persist across frames until removed.
  - No invalid handles kept (no crashes after NPC despawns / you leave area).

**Done when**
- You have a stable cached list that tracks nearby KO characters safely.

---

## Task 6 — Prove you can draw *anything* on HUD (static marker)
**Change**
- Hook a per-frame UI/HUD draw point (MyGUI path preferred).
- Draw a **static** marker at a fixed screen position (e.g. top-left).
  - If using MyGUI: create one widget once (lazy init), keep it visible.

**In-game test**
- Verify:
  - A marker appears consistently.
  - No flicker.
  - No crash on entering/exiting menus or loading a save.

**Done when**
- You have a reliable drawing surface (HUD/UI).

---

## Task 7 — World→screen projection probe (debug-only)
**Change**
- Implement or locate `world_to_screen(Vec3 world) -> optional<Vec2 screen>`.
- Test with a known position:
  - player position + offset upward
- Log projected coordinates occasionally, OR move the static HUD marker based on projection.

**In-game test**
- Verify:
  - Marker moves as you rotate camera / move character.
  - It disappears or clamps when behind camera (either behavior is fine for probe).

**Done when**
- Projection works consistently.

---

## Task 8 — Render real KO markers from cached targets (v1 complete)
**Change**
- In render loop:
  - For each `HighlightTarget`:
    - Validate handle
    - Compute/refresh `world_pos` anchor
    - Project to screen
    - Position a marker
- KISS approach: start with a small pool of widgets:
  - If K targets, show K widgets; hide extras.

**In-game test**
- KO someone nearby.
- Verify:
  - Marker appears above them.
  - Multiple KO bodies show multiple markers.
  - Leaving radius hides markers after update tick.

**Done when**
- v1 works end-to-end (B: radius limited).

---

## Task 9 — Add v2 hold-key gate (C)
**Change**
- Add `only_when_key_held` + `hold_key` (ALT).
- In both loops:
  - If key not held: skip update and hide all markers.
  - If held: run normal.

**In-game test**
- Verify:
  - No markers when not holding ALT.
  - Hold ALT → markers appear.
  - Release ALT → markers disappear immediately.

**Done when**
- v2 works and reduces idle overhead to near-zero.

---

## Task 10 — Polish & safety hardening (no new features)
**Change**
- Rate-limit logs (ensure no hot-path spam).
- Clamp config values.
- Add “feature disabled” fallback when hooks fail.
- Ensure widget creation is lazy and survives UI reloads.

**In-game test**
- Stress:
  - Towns, fast camera movement, multiple load screens.
- Verify:
  - No crashes.
  - No memory/widget leaks.
  - Stable FPS.

**Done when**
- Ready to ship to your own setup.

---

## Notes (KISS defaults)
- Rebuild target list each update tick initially (simpler than incremental bookkeeping).
- Update tick at 150–250ms is plenty for “highlight bodies” UX.
- No textures/animations until after core stability is proven.
