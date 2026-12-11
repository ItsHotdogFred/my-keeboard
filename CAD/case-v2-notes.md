# Case v2 – fitted to the hall-effect PCB (gerbers from 2026-11-28)

Files: `case-v2.step` (assembly: bottom-tray, top-frame, plate) and `v2-stl/*.stl`.
The original Onshape export `case.step` is left untouched. All parts keep the same
coordinate frame as `case.step`, so v2 drops straight into the Onshape assembly.

## What changed in the board

| | Old PCB | New PCB |
|---|---|---|
| Outline | 355.70 x 122.00 mm | 355.66 x 131.83 mm (+9.83 mm deep) |
| Layout | F-row directly above number row, 2-column nav cluster | 0.5u gap under the F-row, full 3-column nav cluster |
| Controller | Raspberry Pi Pico on top, top-right, micro-USB | RP2040-Zero-style module on the **underside**, top-left, USB-C |
| Encoders | 2x EC11 top-right | 2x EC11 top-right (moved to new key grid) |
| Mounting holes | none (plate-mount) | none (plate-mount) |
| New on top side | – | 3 indicator LEDs (D1–D3) at the right of the home row |

## What changed in the case

- **Bottom tray and top frame**: stretched 9.825 mm front-to-back (cut at y = -90 mm,
  so corners, screw holes and walls are unchanged). Same 4.7–5.3 mm gap around the PCB as before.
- **Bottom tray**: 3 mm deeper (floor top now 5.3 mm below the PCB instead of 2.3 mm)
  so the underside controller module and its USB-C port clear the floor. Overall height
  goes from 16.5 mm to 19.5 mm.
- **USB opening**: old 8 x 4 mm slot (top-right, in tray + frame) filled in. New 12 x 7 mm
  slot in the tray's back wall, centred on the module's USB-C (x = 45.74, z = -2.6).
- **Plate**: regenerated for the new layout – 80 x 14 mm switch cutouts, 4x 2u and the
  6.25u stabiliser cutouts (same shapes as the v1 plate), 14 x 14 mm encoder openings,
  a 15 x 8 mm window over the indicator LEDs, and the 8 M2 plate screw holes (front row
  moved back 9.825 mm). The Pico notch is gone.

## Assumptions to check before printing

- The module is taken as an RP2040-Zero (18 x 23.5 mm) hanging at most 4.5 mm below the
  PCB, with the USB-C centre 2.6 mm below the PCB underside. Measure yours; the slot is
  easy to move in Onshape.
- The 12 x 7 mm slot is sized for a typical USB-C plug overmold. Check your coiled cable.
- Underside parts (SOIC-24 muxes, SOT-23 sensors, caps, reverse-mount LEDs) are assumed
  ≤ 2 mm tall; there is 5.3 mm under the PCB.
- Corner screws through the tray are now 3 mm longer.
