# RC-Rock-Racer

<p align="center">
<img src="https://github.com/user-attachments/assets/b6932c7f-b064-410e-bc1f-7a45936bb635" width="85%" alt="A - Full CAD assembly">
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/e65534f6-40d8-4a14-be31-0ef84e1d9355" width="42%" alt="B - Front view">
<img src="https://github.com/user-attachments/assets/ca530904-433d-439f-ad86-224dc3cacd41" width="42%" alt="C - Rear view">
</p>

## Description

A **3D-printed RC rock racer** built from scratch around a tube-frame chassis that looks like a welded cage. It is designed to be fast, run in snow and rough terrain, and still climb rocks. The cage, suspension arms, uprights, wheels, and gearbox housings are all printed at home in **ABS**. The gears, shafts, bearings, and shocks are metal and mostly off the shelf, so parts that wear out are easy to replace.

**Status: in design, not built yet.** Every performance number on this page is an estimate from the model.

| Spec | Value |
|---|---|
| Size (L × W × H) | 462 × 353 × 249 mm (18.2 × 13.9 × 9.8 in) |
| Wheelbase | 290 mm (11.4 in) |
| Weight | ~5.4 kg (11.9 lb) |
| Drive | 4WD, front axle can be disconnected for RWD |
| Overall gear ratio | 20.3:1 |
| Top speed | ~35 km/h (22 mph) |
| Clearance under the belly | ~82 mm (3.2 in) |
| Tires | 149 mm (5.85 in) |

---

## Mechanical Overview

### Tube-Frame Chassis

<table>
<tr>
<td width="46%" valign="top">
<strong>Printed Cage</strong><br><br>
The cage is split into a <strong>nose</strong>, <strong>center</strong>, <strong>rear</strong>, <strong>windshield hoop</strong>, and <strong>canopy</strong>, so every piece fits on a <strong>256 mm</strong> print bed.<br><br>
The nose and rear each bolt to the center with 12 screws. If one end breaks in a crash, only that section has to be reprinted.<br><br>
The white canopy opens forward to swap the batteries. Its hinge sleeves sit almost flush with the roof, and one <strong>quarter-turn latch</strong> locks it at the back.
</td>
<td width="54%" valign="top">
<img src="https://github.com/user-attachments/assets/c587865a-2cad-4122-a287-1e17308a0f6b" width="100%" alt="Exploded cage sections">
</td>
</tr>
</table>

### Independent Suspension

<table>
<tr>
<td width="54%" valign="top">
<img src="https://github.com/user-attachments/assets/78532cf2-887b-4639-9489-78f748336674" width="100%" alt="Front left suspension corner, wheel removed">
</td>
<td width="46%" valign="top">
<strong>Double A-Arms on All Four Corners</strong><br><br>
Each wheel moves on its own upper and lower arm, with an oil-filled shock passing through the upper arm. The arms are thick printed plates instead of thin legs, which spreads the landing loads.<br><br>
All four shocks are the same, <strong>120 mm</strong> eye to eye. The rear uses a stiffer spring because its shocks mount closer to the chassis.<br><br>
The front wheels steer <strong>22°</strong> each way through a sliding rack, driven by a servo in the nose.
</td>
</tr>
</table>

### Drivetrain

<p align="center">
<img src="https://github.com/user-attachments/assets/ca6f6647-a5c5-435a-afe6-7b9ae94ab94f" width="49%" alt="Complete 4WD drivetrain">
<img src="https://github.com/user-attachments/assets/78ef997a-8f28-4058-b99a-07a9166ef0dc" width="46.5%" alt="Gearbox gears">
</p>

One motor drives both axles through a center gearbox, two telescoping driveshafts, and a differential at each end.

| Stage | Teeth | Ratio |
|---|---|---|
| Motor pinion → first gear | 14 → 60 | 4.29:1 |
| Second pinion → output gear | 30 → 50 | 1.67:1 |
| Ring and pinion, in each diff | 13 → 37 | 2.85:1 |
| **Overall** | | **20.3:1** |

A small servo slides a clutch collar on the output shaft to connect or release the front axle. **4WD** is for rocks and snow, and **RWD** is for sliding around.

---

## Electronics

<table>
<tr>
<td width="50%" valign="top">
<img src="https://github.com/user-attachments/assets/eea5c5f0-c699-48aa-a859-8fb9f08c8772" width="100%" alt="Electronics layout inside the cage">
</td>
<td width="50%" valign="top">
<strong>Layout</strong><br><br>
<strong>Orange:</strong> saddle pack battery, one half on each side of the motor to keep the weight centered<br><br>
<strong>Silver:</strong> brushless motor<br><br>
<strong>Dark blue:</strong> speed controller, behind the cab<br><br>
<strong>Light blue:</strong> 4WD shift servo<br><br>
<strong>Purple:</strong> steering servo, in the nose
</td>
</tr>
</table>

- **CH1:** steering servo
- **CH2:** speed controller
- **CH3:** 4WD / RWD shift servo
- A separate **6 V** regulator powers the receiver and both servos, so a stalled steering servo can't reset the radio
- The receiver sits in a sealed box to keep out melted snow

---

## Print Settings (ABS)

There are **34** printed designs and **56** printed pieces, using about **2.6 kg** of ABS before supports.

| Parts | Walls | Infill |
|---|---|---|
| Suspension arms, uprights, steering rack arm | 8 | 100% |
| Cage sections | 8 | 60% |
| Gearbox front, diff lids, latch knob | 8 | 100% |
| Wheels, belly skid, gearbox cradle | 6 | 60% |
| Gearbox cover, clutch cap | 5 | 60% |
| Canopy | 5 | 40% |
| Battery and electronics trays | 4 | 40% |

- Use an **enclosed printer** with little or no part fan, so the layers bond and large parts don't warp
- Ventilate the room, since ABS gives off fumes
- Print **one front lower arm first** and try to break it by hand before printing the rest

---

## Bill of Materials

| Part | Qty | Approx. price |
|---|---|---|
| 3650 brushless motor, 4300 kV, with 60 A waterproof speed controller | 1 set | $38 |
| 2S 5700 mAh saddle pack LiPo (Gens Ace) | 1 | $45 |
| Low-profile waterproof steering servo, 20 kg·cm or more | 1 | $35 |
| RadioMaster ER4 receiver | 1 | $15 |
| MG90S shift servo | 1 | $3 |
| Pro-Line Badlands 3.8 in tires | 2 pairs | $70 |
| Traxxas 6788 differential, 13/37 | 2 | $70 |
| Hot Racing 120 mm oil shocks | 2 pairs | $58 |
| Hot Racing 17 mm wheel hubs | 1 set | $28 |
| Traxxas 14-tooth steel pinion | 1 | $8 |
| **Subtotal** | | **~$370** |

Still to be priced:

1) Steel gears: 30, 50, and 60 teeth, 0.8 module
2) CV half-shafts (4) and center driveshafts (2)
3) Machined parts: aluminum diff cases and pinion holders, hardened steel output shaft and clutch parts
4) Shock springs, bearings, ball studs, rod ends, and steel rod
5) M3 screws and brass heat-set inserts
6) 6 V regulator, LiPo charger, and ABS filament

The radio is a RadioMaster Boxer, which I already own.

---

## Notes on Assembly

- Buy and **measure the diffs, half-shafts, shocks, and steering servo first**. The printed parts around them depend on their real sizes.
- Melt in the brass inserts while the parts are still separate.
- Drill the hinge holes to **4.1 mm** so the arms swing freely.
- Pull the red wire out of the speed controller plug, since the 6 V regulator powers the receiver.
- Set the failsafe to zero throttle and test it with the wheels off the ground.
- Dry the car and oil the bearings after every snow run.

---

## Project Status

**Designed and tested in simulation. Nothing has been printed or built yet.**

Done:

- [x] Full 354-part CAD assembly with suspension, 4WD drivetrain, and electronics
- [x] All printed parts switched to ABS
- [x] New canopy with hidden hinge sleeves and a quarter-turn rear latch
- [x] Suspension tuned to land a 4 ft drop without bottoming out (simulated)
- [x] Cage, suspension, and wheels strength tested in simulation
- [x] Gearbox and diff cases strengthened to survive a jammed wheel (simulated)
- [x] CAD files uploaded as STEP

Next:

- [ ] Test print one front lower arm and try to break it
- [ ] Buy and measure the diffs, half-shafts, shocks, and steering servo
- [ ] Get quotes for the machined aluminum and steel parts
- [ ] Print the rest of the parts
- [ ] Build it and drive it

---

## Author's Note
This project was created to build a fun automotive toy for me to play in the snow. I decided to use the first snow as a time constraint for this build. This car is for pure enjoyment and to test my design capabilities and optimization capabilities within CAD. I designed and tested each part of this car, even creating an online simulation to map out the vehicle motion. I am really excited to build this out and play in the vast terrain around me. I hope to use cheap over the counter mechanical parts and I hope to SLS print the frame on a Formlabs printer. The uploaded design and CAD files are for a split up version of the car, so it can be manufactured on more common printers. This car is going to be fast and fun. I hope you enjoy.
