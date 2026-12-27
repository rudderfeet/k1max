# K1 Max — SimpleAF Rebuild Runbook

*Written 2026-12-13 after migrating from stock + Guilouz Helper Script to SimpleAF (pellcorp) with stock load cells. Updated 2026-12-14 with the homing-drift fix and `SCOTT_SOAK`. Updated 2026-12-27 with the silicone brush nozzle wipe.*

## Baseline

| Item | Value |
|---|---|
| Printer | K1 Max, device name `K1Max-8D34` |
| Address | `192.168.4.183` (static mapping in Eero) |
| Base firmware | Creality 1.3.5.22 (S11 line) |
| Klipper stack | SimpleAF (`/usr/data/pellcorp`) running **Kalico** (Klipper fork), probe = `loadcells` |
| Screen UI | GrumpyScreen (replaces Creality's display server) |
| SSH server | Dropbear **2019.78** |
| Slicer | PrusaSlicer, via `SCOTT_START_PRINT` / `SCOTT_END_PRINT` wrappers |
| Config backup | GitHub repo of `printer_data/config`; tag `simpleaf-baseline` = first known-good |

**Key decisions:** SimpleAF instead of stock + Helper Script. LiDAR, AI, and cloud features aren't used, so losing them costs nothing. Kept the stock load cells; no aftermarket probe for now. If load-cell meshing turns out too slow, upgrade to a Cartographer V4 or Beacon and keep the load cells for Z-offset.

## Lessons learned (read these first)

1. **Firmware updates do NOT wipe your mods.** The K1 runs a read-only squashfs root (`/rom`) with a writable ext4 overlay (`/overlay/upper`). A Creality OTA update replaces only the squashfs, so old init scripts, Helper Script, Moonraker, Entware, `/usr/data/*`, and even the root password all survive.
   - Check: `mount | grep -E 'overlay|squash'`, `ls -la /overlay/upper/etc/init.d/`, `ls -la /usr/data/`
2. **Enabling root needs a reboot.** After accepting the Root Account Information disclaimer (wait out the full 30 s), port 22 refused connections until the printer was power-cycled.
3. **Factory reset: use SimpleAF's script, never the touchscreen reset**, and never an old `S58factoryreset` left over from the Helper Script era.
4. **Don't take Creality OTA updates once SimpleAF is installed.** An update in stock mode will most likely remove SimpleAF.
5. **1.3.5.22 broke the default webcam profile.** Fix: add a new webcam in Fluidd/Mainsail and set the dashboard to show only that one.
6. **The OpenSSH post-quantum warning is expected.** The printer's Dropbear can't do PQ key exchange. On a LAN with printer configs, the risk is negligible.
7. **"No trigger on z after full movement" = load-cell drift during a long, slow Z home on a hot bed.** It's not a travel limit: the Z range is −10…302 and unhomed homing allows more than that. What happens: Z homes at 2 mm/s, so starting from a low bed (after a tall print, `END_PRINT` parks at print height + 45 mm) means a move of up to ~2.5 min. The load cells tare at the start of the move, and with the bed at 100 °C and the heater cycling, drift can keep the contact force below the 160 g trigger.
   - **Fix:** home cold, then soak with the bed raised close to the nozzle (`SCOTT_SOAK`, below), and turn off PrusaSlicer's automatic temperature commands.
   - Quick diagnosis: did the bed actually reach the nozzle? Yes → drift. Stopped short → look at `_PRE_HOME_Z` / homing config.
   - Note "on **z**" (homing) vs "on **probe**" (tap/mesh) in the error text.
8. **`idle_timeout` is already 3600 s** (set in SimpleAF's `start_end.cfg`). Manual soaks under an hour are safe. Change it in SimpleAF's setting, not in a custom macro.
9. **The stock load-cell wipe can't clean engineering filaments.** It wipes at print temp − 50 °C, capped at 150 °C, and the final Z tap is also at 150 °C or less. Hard residue (0.1–0.2 mm) then throws off Z zero and hurts first-layer adhesion. **Don't raise the cap:** that wipe drags the nozzle up to 0.15 mm into the plate. Fix: the silicone brush wipe (step 8a).
10. **`END_PRINT` fast-cool is skipped when the bed is at 70 °C or above**, so it usually doesn't run on engineering prints. With `Bed_Warp_Stabilisation` on, the bed also stays hot after a print until the 1-hour idle timeout. Left that way on purpose, for back-to-back prints.

## Rebuild procedure

### 1. Back up
```sh
scp -r k1max:/usr/data/printer_data/config ./k1max-backup-$(date +%Y%m%d)/
```
Also commit the config to GitHub. The `SAVE_CONFIG` block (PID, input shaper, mesh, skew) is the most valuable part.

### 2. Root
Settings → Root Account Information → wait 30 s → OK → **power-cycle** → confirm with `nmap -p 22 192.168.4.183`.

### 3. Factory reset (if any old mods are present)
```sh
wget --no-check-certificate https://raw.githubusercontent.com/pellcorp/creality/main/k1/services/S58factoryreset -O /tmp/S58factoryreset
chmod +x /tmp/S58factoryreset
/tmp/S58factoryreset reset
```
- Keep the SSH session open until the completion message appears.
- Can take up to 5 min. **Do not power-cycle until the stock screen returns** (bricking risk).
- Afterward, `/usr/data` should hold only stock folders. A zero-byte `S58factoryreset` left in `/overlay/upper/etc/init.d/` is harmless.
- Root password reverts to the factory default. Change it again (step 6).

### 4. Install SimpleAF
Use the clone command from the [Getting Started](https://pellcorp.github.io/creality-wiki/getting-started/) page as written (it turns off git SSL verification because of the printer's old cert store), then:
```sh
/usr/data/pellcorp/installer.sh --install loadcells
```
Power-cycle if it reports pending MCU updates.

### 5. Calibrate (hand on the power switch for the first taps)
1. `LOAD_CELL_DIAGNOSTIC`
2. Known-weight calibration (~6 kg)
3. `LOAD_CELL_TEST_TAP`
4. `PROBE_ACCURACY`, clean nozzle at ~140 °C
5. Bed + hotend PID, input shaping (no default input shaper config exists)
6. Restore skew (below), then `SAVE_CONFIG`
7. Re-tune pressure advance for each filament. Don't copy old values.

### 6. Secure SSH
- `passwd` (the factory default is public knowledge)
- Dropbear 2019.78 has **no ed25519**, and its RSA uses SHA-1 only, which modern OpenSSH rejects. **Use ECDSA:**
```sh
ssh-keygen -t ecdsa -b 521 -f ~/.ssh/k1max -C "k1max"
cat ~/.ssh/k1max.pub | ssh k1max 'mkdir -p /root/.ssh && chmod 700 /root/.ssh && cat >> /root/.ssh/authorized_keys && chmod 600 /root/.ssh/authorized_keys'
```
- `~/.ssh/config` on the Mac:
```
Host k1max 192.168.4.183
    HostName 192.168.4.183
    User root
    IdentityFile ~/.ssh/k1max
    IdentitiesOnly yes
    WarnWeakCrypto no
```
- If keys get ignored: `chmod 755 /root`. Keys live in the overlay: they survive OTA updates but **not** a factory reset.

### 7. Restore custom config
**Include the macro file.** `printer.cfg`, after the last SimpleAF include:
```
[include scott_mccrory_macros.cfg]
```
Check this line is still there after any `installer.sh --update`. Also check that `[include loadcells_wipe.cfg]` is still commented out, because the installer can add it back (step 8a).

**Skew profile (Califlower).** Add `[skew_correction]` to `printer.cfg`, and append to the `SAVE_CONFIG` block:
```
#*# [skew_correction Califlower]
#*# xy_skew = -0.0009031196193096155
#*# xz_skew = 0.0
#*# yz_skew = 0.0
```
Verify: `FIRMWARE_RESTART` → `SKEW_PROFILE LOAD=Califlower` → `GET_CURRENT_SKEW`.

**GrumpyScreen button.** Add a `SCOTT_SOAK` button to `grumpyscreen.ini`.

**Other legacy values to review against SimpleAF defaults:** extruder `run_current: 0.52` (stock 0.55), chamber fan target and limits.

### 8. Wrapper macros (`scott_mccrory_macros.cfg`)
`SCOTT_START_PRINT` only uses local variables (no global state). It prints the build plate, adhesive, and chamber suggestions for the filament type, then hands off to SimpleAF. The end of the start macro:
```
  # --- Hand off to SimpleAF (wipe, mesh, park, purge) ---
  START_PRINT {% if params.BED_TEMP is defined %}BED_TEMP={params.BED_TEMP}{% endif %} {% if params.EXTRUDER_TEMP is defined %}EXTRUDER_TEMP={params.EXTRUDER_TEMP}{% endif %}

  # Skew AFTER homing, mesh, and purge (per Klipper docs)
  SKEW_PROFILE LOAD=Califlower

[gcode_macro SCOTT_END_PRINT]
gcode:
  SET_SKEW CLEAR=1
  END_PRINT
```
Manual heat-soak helper for engineering filaments. It homes cold, then raises the bed so the re-home inside `START_PRINT` is short:
```
[gcode_macro SCOTT_SOAK]
description: Home cold, raise bed, start bed heat for a manual chamber soak
gcode:
  {% set bed = params.BED|default(100)|float %}
  {% set z = params.Z|default(15)|float %}
  # SET_IDLE_TIMEOUT TIMEOUT=3600   # redundant: SimpleAF already sets 3600 s
  G28                             # home while the load cells are still cold
  G90
  G0 X150 Y150 F6000
  G0 Z{z} F600                    # bed close to nozzle -> short re-home later
  M140 S{bed}                     # heat, don't wait
  RESPOND MSG="Soaking: bed {bed}C at Z={z}. Start your print when chamber_temp looks right."
```
Workflow: `SCOTT_SOAK` (or `SCOTT_SOAK BED=110` for PC) → go prep print files → start the print when the chamber is ready (typically 15–30 min for the 300³ volume).

Notes:
- SimpleAF `START_PRINT` takes `BED_TEMP` / `EXTRUDER_TEMP` (defaults 65 / 230). Pass them only when defined. Never pass `"n/a"`, which becomes 0.0 and means cold heaters.
- Order inside `START_PRINT`: nozzle wipe → bed mesh → final load-cell Z tap → smart park → line purge. Skew loads after all of these, as Klipper recommends.
- SimpleAF hooks for future customization (define the macro and it gets called): `_SAF_NOZZLE_WIPE`, `_SAF_START_PRINT_BEFORE_BED_MESH`, `_SAF_START_PRINT_AFTER_BED_MESH`, `_SAF_SMART_PARK`, `_SAF_START_PRINT_BEFORE_LINE_PURGE`, `_SAF_LINE_PURGE`.
- SimpleAF also has a built-in timed bed soak (`_WARP_STABILISE`, toggled by the `Bed_Warp_Stabilisation` pin). It isn't chamber-aware, so the manual `SCOTT_SOAK` is preferred.
- Old macro nit: the dashed entries (`pa-cf`, `pc-cf`, `petg-cf`) never match because the sanitizer strips dashes. Delete them.

### 8a. Silicone brush nozzle wipe (working 2026-12-27)
**Hardware:** Calin3D's K1 Max wiper mount, printed in PA612-CF, with a Bambu A1-style silicone brush. The brush fit the mount as designed; peel the adhesive backing and press it on firmly. It sits at the front right, wiped along X300–306, Y0–38. Travel limits: X `position_max` 306.5, Y 306.

**Config:**
- Comment out `[include loadcells_wipe.cfg]` in `printer.cfg`. SimpleAF's docs warn of a collision risk if the stock wipe is used with a silicone brush on a non-K1C plate.
- Exactly one wipe should be active: the stock include **or** the `_SAF_NOZZLE_WIPE` override below. If the brush comes off, swap back. With neither, `START_PRINT` silently skips the wipe.
- The macro must finish with the nozzle at 150 °C or below, because the load-cell mesh taps the plate next.

In `scott_mccrory_macros.cfg`:
```
[gcode_macro SCOTT_WIPE_NOZZLE]
description: Hot wipe on the silicone brush (Calin3D design). Plate must be EMPTY.
variable_wipe_z: 1.0    # tuned 2026-12-27; start at 5 and work down for a new brush
gcode:
  {% set print_temp = params.EXTRUDER_TEMP|default(270)|float %}
  {% set wipe_z = printer["gcode_macro SCOTT_WIPE_NOZZLE"].wipe_z|float %}
  {% set resume = printer.extruder.target|float %}
  {% set tap = [resume, 150.0]|min if resume > 0 else 150.0 %}
  {% set old_accel = printer.toolhead.max_accel %}

  {% if "xyz" not in printer.toolhead.homed_axes %}
    G28
  {% endif %}
  SAVE_GCODE_STATE NAME=scott_wipe
  SET_VELOCITY_LIMIT ACCEL=8000

  # park beside the brush BEFORE heating, so ooze misses the plate
  G90
  {% if printer.toolhead.position.z < 15 %}
    G1 Z15 F1200
  {% endif %}
  G1 X306 Y45 F7000
  RESPOND MSG="Wipe: heating nozzle to {print_temp - 35}"
  M109 S{print_temp - 35}

  # hot wipe, cooling as it goes
  G1 Z{wipe_z} F600
  M104 S{tap}
  M106 S255
  G4 P500
  {% for i in range(5) %}
    G1 X300 F15000
    G1 X306 F15000
    G1 Y32 F15000
    G1 Y0 F15000
  {% endfor %}
  {% for i in range(4) %}
    G1 Y38 F5000
    G1 Y0 F5000
  {% endfor %}

  # second wipe as the plastic firms up
  TEMPERATURE_WAIT SENSOR=extruder MAXIMUM={print_temp - 70}
  G1 Y38 F5000
  G1 Y0 F5000

  # final wipe at tap temperature
  TEMPERATURE_WAIT SENSOR=extruder MAXIMUM={tap + 5}
  G1 Y38 F5000
  G1 Y0 F5000
  G1 Y45 F5000

  G1 Z15 F1200
  M106 S0
  M104 S{tap if resume > 0 else 0}
  SET_VELOCITY_LIMIT ACCEL={old_accel}
  RESTORE_GCODE_STATE NAME=scott_wipe
  RESPOND MSG="Wipe: done"

[gcode_macro _SAF_NOZZLE_WIPE]
gcode:
  SCOTT_WIPE_NOZZLE {rawparams}
```
Live height tuning, no restart (lost at the next restart, so copy the final value into `variable_wipe_z`):
```
SET_GCODE_VARIABLE MACRO=SCOTT_WIPE_NOZZLE VARIABLE=wipe_z VALUE=1.0
SCOTT_WIPE_NOZZLE
```
**Limit:** the wipe temperature comes from the *next* print, so it won't melt leftover engineering filament before a PLA print. Clean the nozzle by hand at every filament swap.

### 9. PrusaSlicer
- Start G-code: `SCOTT_START_PRINT BED_TEMP=[first_layer_bed_temperature] EXTRUDER_TEMP=[first_layer_temperature] FILAMENT=[filament_type] NOZZLE={nozzle_diameter[0]}`
- End G-code: `SCOTT_END_PRINT`
- G-code flavor: **Klipper**
- Label objects: **Firmware-specific**. Required for adaptive bed mesh. Without it, every print gets a slow full-bed load-cell mesh.
- **Custom G-code → "Emit temperature commands automatically": OFF.** Otherwise PrusaSlicer puts an `M190` heat-and-wait ahead of `SCOTT_START_PRINT`, which fully heats the bed before homing (see lesson 7) and bypasses SimpleAF's own heating order.
- Timelapse: works out of the box with SimpleAF. `TIMELAPSE_TAKE_FRAME` in the layer-change G-code is fine (first timelapse recorded 2026-12-14).

### 10. Validate
Small test print (first one: PETG money clip, 2026-12-13, clean). In the console, check for the info lines, the adaptive mesh message, and an error-free skew load. Then commit and tag.

## References
- SimpleAF wiki: https://pellcorp.github.io/creality-wiki/
- Load cells: https://pellcorp.github.io/creality-wiki/loadcells/
- Nozzle wipe: https://pellcorp.github.io/creality-wiki/nozzle_wipe/
- K1 Max silicone wiper mount (Calin3D): https://makerworld.com/en/models/1547901-creality-k1-max-silicone-nozzle-wiper
- Factory reset: https://pellcorp.github.io/creality-wiki/factory_reset/
- Klipper skew correction: https://www.klipper3d.org/Skew_Correction.html
