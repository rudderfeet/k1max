## K1 Max Configuration Backup

Authoritative source of truth for printer configuration.

**Current stack (since 2026-12-13):** Creality 1.3.5.22 base firmware + **SimpleAF** (pellcorp) with stock **load cells** as the probe.
Tag `simpleaf-baseline` = first known-good config after the migration.
Full rebuild procedure: see the *K1 Max — SimpleAF Rebuild Runbook* (project notes).

### Backup procedure
1. Clone repo
2. Run backup script: `backup_k1max.sh`
3. Commit and push

Manual equivalent, from the Mac (uses the `k1max` SSH alias, ECDSA key auth):
```sh
scp -r k1max:/usr/data/printer_data/config ./k1max-backup/
```
- SimpleAF ships an SFTP server, so the old `scp -O` (legacy protocol) flag should no longer be needed. Keep it in the script if you prefer belt-and-braces.
- Optional one-time snapshot of the Moonraker environment, run on the printer:
  `curl http://127.0.0.1:7125/server/info > /usr/data/printer_data/config/baseline_server_info.json`

### Printer notes
- **Never take Creality OTA firmware updates.** Small updates have always invalidated assumptions, and under SimpleAF an update in stock mode will most likely remove SimpleAF entirely.
- OS is Creality's Buildroot (2020-era) with a read-only squashfs root plus a writable overlay. **Mods, keys, and passwords survive OTA updates**; only a factory reset clears them.
- SSH is Dropbear 2019.78: no ed25519, SHA-1-only RSA. Use ECDSA keys.
- Primary Klipper config: `/usr/data/printer_data/config/`. SimpleAF itself: `/usr/data/pellcorp`.
- Custom macros live in `scott_mccrory_macros.cfg`, included at the end of SimpleAF's includes in `printer.cfg`. **Re-check that include after any `installer.sh --update`.**
- Still a multi-MCU layout (main `mcu`, `nozzle_mcu`, `leveling_mcu`). Creality's `prtouch_v2` is gone; probing is SimpleAF's load-cell implementation.
- Skew correction profile `Califlower` lives in the `SAVE_CONFIG` block. It's loaded by `SCOTT_START_PRINT` *after* `START_PRINT` (post-purge) and cleared by `SCOTT_END_PRINT`.
- Chamber fan fume extraction: on the old stock config the rear chamber fan was `fan1`, so ~5% was `SET_PIN PIN=fan1 VALUE=12` (scale 255). **TODO: verify the fan's name/control method under SimpleAF before relying on this.**

### Slicer notes (PrusaSlicer)
- Create one printer profile which points to an IP-reserved physical machine (`192.168.4.183`, static in Eero)
- Create one print profile for each quality (layer height) and nozzle, and go as fast as the printer will allow
- Create one filament profile for each significantly different material, and limit speed using max volumetric rate
  - ABS, ASA: 12 mm3/s, 250C nozzle, 90C bed
  - PCTG: 14 mm3/s, 260C nozzle, 90C bed
  - PETG: 12 mm3/s, 250C nozzle, 90C bed
  - PA: 7 mm3/s, 275C nozzle, 100C bed
  - PC: 7 mm3/s, 275C nozzle, 100C bed
  - PLA: 20 mm3/s, 200C nozzle, 50C bed
  - TPU: 1.2-3 mm3/s, 200C nozzle, ambient-to-50C bed
- Printer profile settings required by SimpleAF:
  - Start G-code: `SCOTT_START_PRINT BED_TEMP=[first_layer_bed_temperature] EXTRUDER_TEMP=[first_layer_temperature] FILAMENT=[filament_type] NOZZLE={nozzle_diameter[0]}`
  - End G-code: `SCOTT_END_PRINT`
  - G-code flavor: **Klipper**
  - Label objects: **Firmware-specific** (needed for adaptive bed mesh; without it every print gets a slow full-bed load-cell mesh)
  - Layer-change G-code: remove `TIMELAPSE_TAKE_FRAME` unless timelapse is enabled in Moonraker

### Bed leveling notes
- Mechanical tramming matters *more* now: the load-cell docs warn that a badly trammed bed (one side significantly high) risks bed damage during probing.
- Original method: https://www.reddit.com/r/crealityk1/comments/17htfug/traming_your_k1_bed_2_electric_boogaloo/. If it involves adding helper scripts, remove them afterward, and prefer a SimpleAF-native screws-tilt macro if one is available.

### Filament calibration
*Original pass: mid-January 2026, on stock Creality Klipper. Re-validated status noted per step.*

1. **Pressure advance.** Previously done through the touchscreen (Creality's flow calibration). **Must be redone** under SimpleAF with a Klipper PA test per material. Old values don't carry over.
2. **Volumetric ceiling per material** (see Slicer notes above). Still valid.
3. **Temperature window sanity check** (lack of stringing confirms this). Still valid.
4. **Extrusion multiplier per material** (https://teachingtechyt.github.io/calibration.html#flow, use 50 mm/s speeds)
   - ASA / ABS = 1.025x
   - PCTG = 1.00x
   - PETG = 0.98x
   - PC = 0.925x
   - PLA = 1.0x
   - TPU = 1.15x
   - **Check once:** these assume the old extruder `rotation_distance: 6.9`. If SimpleAF's `printer.cfg` uses a different value, either match it or re-run one EM test (PETG) to confirm.
5. **Shrinkage compensation XY** (dimensional accuracy) from Califlower tests, only after #4!
   - ASA / ABS = 0.41%
   - PCTG = 0.39%
   - PETG = 0.32%
   - PC = 0.51%
   - PLA = **?** (old note said "1.0x", which looks like a copy error from the EM list; PLA shrinkage is usually ~0%. Verify.)
   - TPU = 0.0%
6. **Optional micro-optimizations** (holes, elephant foot, etc.)
   - Top surface improvements
     - Monotonic top infill
     - Top solid flow ratio ~0.96–0.98
     - Top solid speed ≤ 22 mm/s

### Retired notes (pre-SimpleAF, kept for history)
- Moonraker + Mainsail were hand-installed on stock firmware (guide: https://github.com/Mariusjuvet1/creality-k1-setup, which needed heavy correction). Superseded by SimpleAF.
- Stock read-only paths (`/usr/share/klipper`, `/usr/share/klippy-env`, `/etc/init.d/S55klipper_service`) applied to Creality's Klipper and no longer describe the running stack.