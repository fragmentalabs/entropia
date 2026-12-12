# Manual · ENTROPÍA / 001 v0.2.0

## Install and try

Unzip the install ZIP, copy the whole **ENTROPIA-001-02** directory under **Patches**, and select it on the Organelle S2. Keep the 0.1.0 folder alongside it. Use the S2's line input for an external instrument and start at a low hardware volume. Hold AUX and tap the first G to load MUTANTE. Play one piano note. Wait until the display shows memory, tap AUX, and stop playing.

| Knob | Function |
|---|---|
| K1 MEMORY | Recent versus older fragments and how slowly the archive is renewed. |
| K2 MUTATION | Variable grain duration, reverse, speed and pitch (nominal range up to ±2 octaves), and how much transformed material can be recorded again. |
| K3 DISTANCE | Stereo scatter, short cross-channel reflections and spectral loss. |
| K4 MIX | 0% selected source only; 100% processed memory only. Forgetting remains in the engine, independent of MIX. |

| Gesture | Action |
|---|---|
| Tap and release AUX | Freeze or resume new source capture; memory can still play, erode and evolve. Dry monitoring, if mixed in, is unaffected. |
| Hold AUX alone for 1.4 seconds | Fade the wet return and clear the audio buffers. Keeps the source, knobs, preset and freeze setting. |
| Hold AUX and tap the lowest C | LINE / internal generator, without erasing memory. Tap the key before the long-hold threshold. |
| AUX + D / E / F / G / A / B / next C / next D | ORIGEN / FÓSIL / AMNESIA / MUTANTE / ABISMO / ESPECTRO / COLAPSO / RESIDUO. Use the physical lower row. |
| Keys without AUX, including enabled MIDI notes | Pitched grains relative to MIDI 60; INT adds a four-voice sustained tone generator. Other physical key chords cancel the pending AUX gesture without changing settings. |

**Soft takeover:** after loading a preset, turn a knob toward the on-screen value. It reconnects when it crosses that value or comes within four percentage points. The preset label shows the last loaded preset, including after editing. [PRESETS.json](PRESETS.json) documents the built-in bank; it is not an import file or a way to save audio.

**OLED/LED:** READY / EMPTY sends LED code 2; REC / EMPTY, REC + MEMORY and PLAY / STANDBY send 3; both FROZEN states send 4; CLEARING MEMORY sends 1 briefly. The patch sends no blinking patterns; use the screen to distinguish recording and playback. LINE/INT on row two identifies the selected source. At 100% MIX expect an initial gap of roughly 0.7 seconds while the first cell fills. Loss is real cell deletion, not simply muting a return. Approx. 5.46 seconds circular stereo memory at 48 kHz; no disk storage. Desktop Pure Data tests passed; the revision is pending a physical S2 test.
