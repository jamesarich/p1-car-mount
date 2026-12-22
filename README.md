# SenseCAP Solar Node P1 magnetic roof mount

![N-type frame built and sitting on a truck roof](images/photo-side.jpg)

A one-piece magnetic car-roof mount for the Seeed SenseCAP Solar Node P1 / P1-Pro. The node bolts to a center hub through its two 1/4-20 back inserts, tilted 4° nose down. The front air dam rises into a lip over the panel frame, a second lip on the pylon holds the rear edge, and four rubber-topped rests support the node's box. Six stud magnets hold the frame to the roof. A swept pylon behind the node carries the antenna on its bulkhead connector: an N-type bulkhead for an external antenna, or the node's stock RP-SMA rod. Version 1.1; the photos show 1.0, which had no lips, rests or crossbar.

> **Warning: this holds a roof-mounted load with magnets, and road testing is one 1.0 frame on one truck for a month or two.** On that frame the node rocked on its two screws and the washers started to break through the plastic. Version 1.1 changes those areas and has not been printed yet. Do not keep driving on a cracked 1.0 frame. Use it on a steel roof only; aluminum and composite roofs will not hold, so test a bare magnet first. The 30 lb magnet rating is straight-pull on thick flat steel, and sliding grip through paint and rubber is much lower. A curved roof may keep some feet from seating. Keep the roof and feet clean, since grit scratches paint. No car washes, and no highway speeds until you have tested it at low speed on your own car. A tether to a roof rail or door is a sensible backstop. Check the magnets before every drive. Keep magnets away from pacemakers, and mind your fingers. You build and use it at your own risk, and roof loads may be regulated where you live.

Not affiliated with or endorsed by Seeed, ALFA, DIYMAG or any other vendor named here.

The N-type frame as built, from the top, the rear and the left side:

<img src="images/photo-top.jpg" width="32%" alt="N-type frame from above, solar panel facing up"> <img src="images/photo-rear.jpg" width="32%" alt="N-type frame from the rear, showing the pylon cable channel"> <img src="images/photo-cable.jpg" width="32%" alt="N-type frame from the left, showing the antenna and cable to the node jack">

Renders of the N-type and stock frames:

![N-type frame render](images/overall.png)

![Stock-antenna frame render](images/overall-stock.png)

## Files

| File | Print? | Purpose | `antenna` | `part` |
|---|---|---|---|---|
| `p1-roof-mount-n-type.stl` | yes | Frame for an N-type bulkhead antenna | `alfa` | `mount` |
| `p1-roof-mount-stock.stl` | or this (untested) | Frame for the stock RP-SMA antenna; never printed | `stock` | `mount` |
| `p1-coupon-pylon.stl` | test | N-type pylon: washer, nut, bore fit and support cleanup | `alfa` | `coupon` |
| `p1-coupon-seat.stl` | test | Node screw pockets and tool access | either | `seat_coupon` |
| `p1-coupon-front-foot.stl` | test | Front magnet foot | either | `foot_coupon` |
| `p1-coupon-rear-right-foot.stl` | test | Right rear foot and grip | either | `rear_foot_coupon` |
| `p1-coupon-rear-left-foot.stl` | test | Left rear foot and grip | either | `rear_left_foot_coupon` |
| `p1-roof-mount.scad` | source | OpenSCAD model | | |
| `p1-node-model.scad` | source | Fit-check model of the P1, used by the main source | | |

`antenna = "alfa"` is the N-type variant, named for the ALFA antenna it was sized around. Coupons are optional test pieces, not assembly parts. Print the pylon and seat coupons first.

## Print settings

- Printer: Bambu P1S (256 mm bed). Frames are 200 × 253.6 × 71 mm (N-type) and 200 × 242.6 × 71 mm (stock). Use your filament's shrinkage compensation: in the model the node still goes in at 0.6% uncorrected shrinkage and catches the pylon lip at 0.7%.
- Material: ASA, light color.
- 0.2 mm layers, 6 walls, 40% infill, 4 mm brim. Use a dense support interface under the two screw seats, since the washers bear on that face. Set 100% infill on the hub with a modifier block (44 × 80 mm around the two screw slots), so the 5.2 mm screw seats print solid.
- Orientation: feet down, as exported. Center on the bed.
- Supports: under the cowl lip, the pylon lip, the pylon crown and hardware chamber, and the two node-screw ceilings. The flat feet need none.

The 1.0 N-type frame was printed in ASA and fit. No 1.1 frame has been printed, and no stock frame of either version. Treat these as starting settings and tune with the coupons.

## Bill of materials

| Qty | Part | Notes |
|---|---|---|
| 1 | Seeed SenseCAP Solar Node P1 or P1-Pro | |
| 6 | DIYMAG rubber-coated mounting magnet, 1.69" (43 mm) base, 1/4-20 male stud, 30 lb ([Amazon B0FX1XP121](https://www.amazon.com/dp/B0FX1XP121), 12-pack) | Amazon variant "1/4in-30LB-1.69in". The foot is sized for a 12.7 mm stud; avoid the M5 and female-thread versions. |
| 6 | 1/4-20 nylon-insert lock nut, 7/16" across flats | Pressed into the feet, nylon up |
| 2 | 1/4-20 × 3/8" button head cap screw | Into the node's back inserts. A 1/4" screw is too short for the 1.1 screw seats, and a tall socket head can stand below the frame at the front |
| 2 + shims | 1/4" fender washer, up to 19 mm (3/4") outside diameter, plus thin 1/4" washers | One wide washer against the plastic under each screw head, then thin ones to set the screw depth (assembly step 4). A 1/4" Belleville washer under the head helps hold the clamp as the plastic creeps |
| 4 | Solid rubber pad, 1/16" (1.6 mm) thick, 40 × 22 mm, adhesive backed | On the four rests. Use solid neoprene or EPDM, not foam: foam is too soft to stop the node rocking |
| 2 | Closed-cell foam strip, 2 mm thick, adhesive backed, 100 × 7 mm and 30 × 7 mm | Under the cowl lip and the pylon lip, against rattle |
| 1 | Seeed 100007236 RP-SMA male to N-female bulkhead cable, 300 mm, RG316 ([Seeed](https://www.seeedstudio.com/RF-Cable-RP-SMA-Male-to-N-Type-SMA-Female-300mm.html)) | N-type frame only |
| 1 | ALFA AOA-915-5ACM 5 dBi N-male antenna ([Rokland](https://store.rokland.com/products/alfa-aoa-915-5acm-5-dbi-omni-outdoor-915mhz-802-11ah-mini-antenna-for-lora-halow-application)) | N-type frame only |
| 1 | The node's 300 mm RP-SMA bulkhead pigtail and stock rod antenna | Stock frame only; ships with the node |
| | Blue (medium-strength) threadlocker | Node screws |
| ~520 cm³ | ASA filament | Solid-model volume of one frame; slicer usage is lower at 40% infill |

N-type hardware dimensions are modeled from datasheets and are still provisional; the stock pigtail is measured from a scaled photo. Confirm the nut corners, washers, thread length, socket and magnet studs with the coupons.

## Assembly

1. Press the lock nuts into the feet, nylon up, and thread on the magnets.
2. Fit the bulkhead connector. N-type: the connector drops in from above and its nut and washer go on from the rear chamber. Stock: the jack pushes up from inside the rear recess with both washers on its body and the nut goes on top. Full steps are in `docs/print-notes.md`.
3. Stick the foam under both lips and the rubber on the four rests. Nothing snaps or needs force: tip the node nose down, push its front edge all the way under the cowl lip, lower the rear edge past the pylon lip, then slide the node back about 4.5 mm until the screw inserts line up with the slots.
4. Before fitting the node, run a bare screw into each insert by hand until it stops and measure how far it went in. The washers under that screw should total 4.85 mm minus that depth, which stops the screw 0.5 mm short of the bottom. Do not add more: with two thick washers the front screw holds by less than one turn. Bolt the node to the hub with threadlocker.
5. Remove the mount by lifting one rear corner at the grip under the boss, never by the node.

## Rebuild

Needs a recent OpenSCAD nightly with the Manifold backend on PATH (the manifest records 2026.11.25) and Python 3.

```sh
python3 tools/check_parameters.py
python3 tools/build_models.py
```

The build writes the seven STLs and `BUILD-MANIFEST.json` only after its geometry checks pass. OpenSCAD tessellation varies between runs, so a rebuild passes the same checks but does not reproduce the released mesh hashes. The section audits in `audits/` regenerate with the `audit_layers.py` commands in `docs/validation.md`. Renders come from the `.scad` scripts in `images/`, each of which stores its camera:

```sh
openscad --render --colorscheme Tomorrow --imgsize 1300,1000 -o images/overall.png images/overall.scad
```

## Layout

| Path | Contents |
|---|---|
| `docs/` | Print notes and validation results |
| `images/` | Renders and the `.scad` scripts that produce them |
| `audits/` | Horizontal-section audit data for both frames |
| `tools/` | Build and validation scripts |

## Limits

No aerodynamic, measured road-load, torque or temperature testing has been done. See the warning at the top.

## License

Copyright 2026 James Rich. The models, STLs, renders and docs are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); see `LICENSE`. The scripts in `tools/` are licensed under the [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html); see `tools/LICENSE`.
