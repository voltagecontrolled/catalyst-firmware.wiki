# New Features - voltagecontrolled/catalyst-firmware

This page covers features added beyond the stock 4ms Catalyst Sequencer firmware. All features are Sequencer mode only unless noted.

---

## Phase Scrub Lock (v1.4.1)

**Combo:** COPY + GLIDE

Locks the Phase Scrub slider at its current position, preventing accidental playhead jumps during performance.

- Press **COPY + GLIDE** to lock. Encoder 8 LED blinks red while locked.
- Press **COPY + GLIDE** again to unlock. The slider uses **pickup behavior** - it resumes control only after physically reaching the locked position, so the playhead never jumps on unlock.
- Encoder 8 continues blinking during pickup; stops once the slider catches up.

---

## Extended Ratchets (v1.4.2)

Ratchet count on gate tracks has been extended from **4x maximum to 8x maximum**.

Everything else about ratchet behavior is unchanged. Hold **Glide (Ratchet)** and turn a step encoder CW to set ratchet count. LED color scales from dim salmon (low) to bright red (high).

---

## Step Repeats (v1.4.2)

**Combo:** Hold GLIDE, turn step encoder CCW

A new per-step mode, mutually exclusive with ratchets. Instead of subdividing a step, repeats fire the step an additional N times at the current clock division, **extending the effective pattern length**.

- An 8-step pattern with one step set to Repeat ×3 becomes 11 clock ticks long.
- Repeat count scales from dim teal (low) to bright blue (high).
- Play/Reset clears all repeat counters.

---

## Sub-Step Editor (v1.4.3)

**Combo:** GLIDE + TAP TEMPO (toggle)

A per-step mask editor for gate tracks. Lets you turn individual sub-steps within a ratchet or repeat pattern on or off, adding rhythmic variation without changing the overall step count.

### Entering and Exiting
- Press **GLIDE + TAP TEMPO** to enter sub-step edit mode.
- Press **GLIDE + TAP TEMPO** again to exit. **Play/Reset** also exits.

### Focusing a Step
- Touch any step encoder to focus it.
- The focused step's sub-step mask displays on the **Page buttons**:
  - **Lit** = sub-step fires
  - **Unlit** = sub-step silent
- Focus stays on that step until you touch another encoder or exit the mode.
- The focused step encoder **blinks yellow**.

### Editing Sub-Steps
- Press any **Page button** to toggle that sub-step on or off.
- **Sub-step 1 (Button 1) always fires** and cannot be toggled off.
- Only Page buttons up to the current ratchet/repeat count are active. Remaining buttons are unlit and non-interactive.

### Adjusting Ratchet/Repeat Count in Edit Mode
- After focusing a step, **continue turning the encoder within 300ms** to adjust its ratchet or repeat count:
  - **CW** - increase ratchet count (red feedback)
  - **CCW** - increase repeat count (blue feedback)
- The Page buttons update in real time as the count changes - sub-steps expand or contract accordingly.
- After 300ms of no turning, the next encoder touch re-focuses without changing the count.

### Default Behavior
Sub-step masks default to all sub-steps firing, so steps with no mask set behave identically to stock firmware.

---

## Tips

- Phase Scrub Lock is most useful mapped to a performable moment - lock before a breakdown, unlock on the drop.
- Repeats are particularly effective on the last step of a pattern to create odd-length phrases that shift against other tracks.
- In the sub-step editor, setting a ratcheted step to `x o x o` produces a pattern that feels half the ratchet rate without changing the clock division.
- Mixing ratchets and repeats across steps in the same pattern produces complex polyrhythmic structures from a short base sequence.