# N scale bullet train shell for the Kato 11-106 chassis

A 3D-printable 1:160 bullet train body, plus the adapter that holds it on a Kato 11-106 powered chassis.

![Front of the body](images/front.png)

## Files

| Part | Model | Ready-to-print file |
|---|---|---|
| Train body | `bullet_train_body.stl` | `bullet_train_body_neptune4pro.gcode` (about 1 h 16 min) |
| Chassis adapter | `kato_11-106_adapter.stl` | `kato_11-106_adapter_neptune4pro.gcode` (about 9 min) |

The G-code is for an Elegoo Neptune 4 Pro with PLA (nozzle 220 °C, bed 65 °C). For any other printer, slice the STL files yourself.

Print settings used:
- **Body:** upright, 0.2 mm layers, tree supports and an 8 mm brim.
- **Adapter:** upside down as it sits in the file, no supports.

## The body

![Side view with the chassis](images/side_with_chassis.png)

- 111.5 mm long and 20.8 mm wide. The roof is 23 mm above the rail, which is 3.7 m at 1:160.
- The nose tip is 58.6 mm in front of the chassis centre and the rear is 52.9 mm behind it.
- Bogie openings are 23.2 mm long with centres 32 mm apart. The bogies can turn 12°, so it should clear curves down to about 130 mm radius.
- Five raised windows on each side, a rear door and angled rear corners.
- 2 mm light holes front and rear for 1.8 mm LEDs, joined by a wire tunnel inside the body.
- A 3 mm coupling pin under the rear, for a link bar that joins two units back to back.

## The adapter

![Adapter dimensions](images/adapter_dimensions.png)

![Adapter on the chassis](images/adapter_on_chassis.png)

- It fits around the chassis top block: 44.9 mm long, 15 mm wide in the middle and 13.8 mm at the shoulders.
- Four steps 2.7 mm above the feet let the chassis's own clips hook on.
- Both ends snap into the body.

## Putting it together
1. Remove the brim and supports from the body. Go gently around the coupling pin.
2. Turn the adapter over so the small feet point down, and press it onto the chassis until the clips snap in.
3. Fit any LED wires, then press the body down over the adapter until both ends click.

## Not tested yet
Everything was checked on a computer model first. The adapter sizes come from measurements of one chassis, and the clip positions from a hand drawing. Fit on a real chassis and running on tight curves have not been confirmed yet.
