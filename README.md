# RCA Antenna Rotator Controller — Firmware Modernisation

> Modernisation project for the RCA-class electronic antenna rotator controller,
> used in shortwave (HAM radio) stations. The goal was to replace the original
> binary (on/off) control method with smooth, precise rotation and full computer
> control via USB.

---

## Project Goals

The original RCA rotator controller offered only manual control with no
computer connectivity, no memory for predefined directions, and no precise
heading control.

The project aimed to deliver:

- **Smooth antenna control** — continuous real-time heading tracking and
  automatic stop at a commanded position with ±1° accuracy.
- **Computer control via USB** — ability to control the antenna from logging
  software (e.g. Ham Radio Deluxe, AC Log, N1MM+) or any serial terminal.
- **Preset memory** — 12 programmable headings stored in non-volatile memory,
  restored after power loss.
- **Position memory** — after a restart the controller resumes the last saved
  position without requiring recalibration.

---

## Hardware Modernisation

The original **AT89S51** (4 kB Flash) processor proved too small to fit the
new firmware with UART handling, EEPROM management, rotator state machine and
display multiplexing. It was replaced with the **AT89S8253**
(8 kB Flash + 2 kB on-chip EEPROM), which provides:

- 8 kB program Flash — twice as much as the AT89S51,
- hardware Watchdog timer (automatic reset on firmware hang),
- additional Timer2 (used for precise display multiplexing),
- the same hardware footprint (pin-compatible with the AT89Sx family).

Completely new firmware was written for the new processor in C, compiled with
the SDCC (Small Device C Compiler) toolchain.

---

## Connecting to a Computer (USB)

A **USB–UART converter** is required to connect the controller to a computer
(e.g. based on CH340, CP2102 or FT232 chips). Connect the converter to the
controller's UART header (TXD / RXD / GND).

### Serial Port Settings

| Parameter | Value |
|---|---|
| Baud rate | **57600 bps** |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Flow control | None |

### Recommended Terminal Software

- **Windows:** PuTTY, TeraTerm, HTerm
- **Linux / Mac:** minicom, screen, picocom
- **HAM software:** Ham Radio Deluxe (Rotator Control), PstRotator, N1MM+

---

## User Guide — Front Panel

### Keypad Layout

The controller has a matrix keypad with the following key assignments:

| Key | Function |
|---|---|
| `<` | Rotate antenna **left** (manual — hold to rotate) |
| `>` | Rotate antenna **right** (manual — hold to rotate) |
| `0` | **Stop** — immediate halt |
| `Z` | **INIT** — return antenna to 0° (North / reference point) |
| `M` | **MEMORY** — enter preset save/recall mode |
| `A`–`J` | Preset buttons 1–10 |
| `U` | Preset 11 |
| `L` | Preset 12 |

### Display

The 3-digit LED display shows the current antenna heading in
**tenths of a degree** (e.g. `1 8 0` = 180.0°, `0 9 5` = 95.0°).

Special display states:

| Display state | Meaning |
|---|---|
| Number (e.g. `123`) | Current antenna heading in degrees |
| Letter + two digits (e.g. `A 9 0`) | Active preset letter and its stored heading |
| Fast blink (~100 ms) | INIT homing or calibration in progress |
| Slow blink (~166 ms) | Preset MEMORY save mode active |
| Off | Waiting for a calibration step |

### Manual Rotation

1. Press and **hold** the `<` or `>` key.
2. The antenna rotates in the chosen direction — the display shows the live heading.
3. Release the key — the antenna stops.
4. After 1 second of inactivity the position is automatically saved to memory.

### Recalling a Preset

1. Press a preset key (e.g. `A`).
2. The antenna automatically rotates to the stored heading.
3. After arriving, the display alternates between the preset letter and the angle.
4. To abort the move at any time, press `0`, `<` or `>`.

### Saving a New Preset

1. Manually rotate the antenna to the desired heading using `<` / `>`.
2. Press `M` (MEMORY) — the display starts blinking (save mode active).
3. Within **10 seconds**, press the chosen preset key (e.g. `B`).
4. The display confirms the save by showing the letter and heading.
5. Pressing `M` again cancels save mode at any time.

### INIT Procedure (Return to 0°)

Press `Z` — the antenna drives to 0° (North / reference). The display blinks
during movement and stops automatically on arrival.

Pressing `<`, `>` or `0` during INIT aborts the procedure immediately.

---

## Rotation Time Calibration

> Calibration is performed once at first use, or after any mechanical change
> (different motor, different gearing).

Calibration lets the controller accurately calculate heading from elapsed time.

**Calibration sequence: INIT → MEM → INIT**

1. Press `Z` (INIT) — the antenna returns to 0°, the display starts blinking.
2. Press `M` (MEM) — the controller enters measurement-wait mode
   (display goes off).
3. Press `Z` (INIT) again — the antenna starts rotating right from 0°.
   The controller measures elapsed time.
4. When the antenna completes a **full 360°** rotation and is back at the
   reference point, press `<` or `>` to confirm.
5. The measured time is saved to EEPROM. Calibration complete.

> **Note:** The procedure has a **3-minute timeout**. If calibration is not
> completed within that time, the controller cancels it automatically.

---

## Computer Control — UART / USB Commands

Commands are sent as **text lines** terminated with `Enter` (`\r` or `\n`).
Keywords are **case-insensitive** (`go a` = `GO A`).
All controller responses are terminated with `\r\n`.

### Motion Control

| Command | Description | Response |
|---|---|---|
| `<` | Rotate left (manual) | `LEFT` |
| `>` | Rotate right (manual) | `RIGHT` |
| `0` | Stop | `STOP` |
| `STOP` | Stop | `STOP` |

### Position Query

| Command | Description | Response |
|---|---|---|
| `POS?` | Current antenna heading | `POS=DDD.d` |
| `POSITION?` | Same (alias) | `POS=DDD.d` |
| `P?` | Same (short alias) | `POS=DDD.d` |

Position format: `DDD.d` — degrees with one decimal place.

Example:
```
> POS?
< POS=123.4
```

### Automatic Position Reporting

Useful for HAM software integration — the controller sends position updates
during rotation without being polled.

| Command | Description | Response |
|---|---|---|
| `TRACK 1` | Enable reporting | `TRACK=1` |
| `TRACK 0` | Disable reporting | `TRACK=0` |
| `TRACK?` | Query reporting state | `TRACK=0` or `TRACK=1` |
| `REPORT 1/0/?` | Alias for TRACK | same as above |

While reporting is enabled:
- Every ~200 ms while rotating: `POS=DDD.d`
- After stopping: `STOP POS=DDD.d`

Example session:
```
> TRACK 1
< TRACK=1
(rotate antenna right from computer)
> >
< RIGHT
< POS=10.5
< POS=22.0
< POS=35.2
< STOP POS=35.2
```

### Presets via Computer

Presets can be used from both the keypad and the computer.

**Slot notation:**

| Letter | Number (0–11) | Number (1–12) |
|---|---|---|
| A | 0 | 1 |
| B | 1 | 2 |
| … | … | … |
| J | 9 | 10 |
| U | 10 | 11 |
| L | 11 | 12 |

#### Rotate to a Stored Preset

```
GO <slot>
```

| Example | Description |
|---|---|
| `GO A` | Go to preset A |
| `GO 0` | Go to the first preset (A) |
| `GO 5` | Go to the fifth preset (E) |
| `GO 12` | Go to the twelfth preset (L) |

Response: `GO=A POS=123.4` (preset letter and its stored heading)

#### Save Current Position to a Preset

```
SAVE <slot>
```

| Example | Description |
|---|---|
| `SAVE A` | Save current heading as preset A |
| `SAVE 3` | Save as preset C |

Response: `SAVE=A R=0` (R=0 = success)

### Command Error

Unknown or malformed command: `ERR`

---

## Example Control Session

Full example of controlling the antenna from a terminal:

```
# Check current position
> POS?
< POS=0.0

# Manual rotation right
> >
< RIGHT

# Check position during rotation
> POS?
< POS=45.2

# Stop
> STOP
< STOP

# Save as preset A
> SAVE A
< SAVE=A R=0

# Go back to 0 via preset L
> GO L
< GO=L POS=0.0

# Recall preset A with position reporting enabled
> TRACK 1
< TRACK=1
> GO A
< GO=A POS=45.0
< POS=12.3
< POS=24.6
< POS=37.2
< POS=45.0
< STOP POS=45.0
```

---

## HAM Software Integration

The controller response format is compatible with **GS-232A/B** (Yaesu)
rotator controllers. Most rotator-aware programs (Ham Radio Deluxe, PstRotator,
N1MM+) support a custom protocol or a GS-232 mode. Configure them as follows:

- COM port matching your USB–UART converter
- Speed: **57600 bps**, 8N1
- Protocol: GS-232 or Custom with `POS=DDD.d` format

---

## Safety Notes

- The controller does **not** stop the antenna automatically on USB
  disconnection — if a manual rotation command (`<` / `>`) was sent, the
  antenna will keep rotating until `STOP` or `0` is received.
- The `STOP` command always takes effect immediately regardless of controller
  state.
- If the firmware crashes or hangs, the hardware **Watchdog** in the AT89S8253
  automatically resets the controller.
- The antenna position is saved to non-volatile EEPROM after every stop
  (with a 1-second delay). After a power cycle the controller restores the last
  known position.

---

## License

Open-source project. Source code released under the
[MIT License](LICENSE).
