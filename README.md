# RC-Rock-Racer
<p align="center">
<img src="https://github.com/user-attachments/assets/5070f898-a7bb-444a-bd4b-ece69cf4d658" width="80%" alt="A - v26 full CAD assembly view">
</p>

<p align="center">
<img src="[TODO: v21 hero render]" width="45%" alt="B - Hero view">
<img src="[TODO: v21 x-ray render]" width="45%" alt="C - X-ray view">
</p>

## Description

A fully engineered **4WD RC rock racer** built around a triangulated tube-frame chassis designed to look like a welded rock bouncer cage. The truck is designed to be fast, handle snow and rough terrain, and climb rocks. This project includes the CAD model of the chassis, suspension, drivetrain, and electronics layout, along with a collision-check script that verifies every part clears at rest, with the suspension compressed, and drooped. The frame is designed to be SLS printed in nylon, while the parts that take the highest loads (gears, axles, shocks) are off-the-shelf metal parts so they can be replaced cheaply when they wear out.

---

## Mechanical Overview

### Tube-Frame Chassis

<table>
<tr>
<td width="50%" valign="top">
<strong>Full Triangulated Tube Frame</strong><br><br>
The chassis has no flat plate rails; the whole frame is triangulated tube. It has level front rails, a raked windshield, a fastback roof sloping to the rear, a large X-brace on each side of the cab, a V-shaped belly, and zig-zag trusses at the front and rear. From above, it is narrow at the front, widest at the cab, and tapers toward the rear.<br><br>
<strong>Length:</strong> ~439 mm (17 in)<br>
<strong>Width at cab:</strong> ~167 mm<br>
<strong>Total weight:</strong> ~2.3 kg (frame ~370 g)<br>
<strong>Weight balance:</strong> 52% front / 48% rear
</td>
<td width="50%" valign="top">
<img src="[TODO: frame-only render]" width="450" alt="Tube Frame Chassis">
</td>
</tr>
</table>

### Suspension & Steering

<table>
<tr>
<td width="50%" valign="top">
<img src="[TODO: suspension render]" width="85%" alt="Suspension and Steering">
</td>
<td width="50%" valign="top">
<strong>Solid Axle 4-Link Suspension</strong>
<br><br>
Both axles are solid and held by 4 links each (8 total). The front frame mounts were moved back so all links are about the same length (<strong>102–111 mm</strong>), letting the front and rear behave the same. All four shocks are the same length and mount at the same height, so only one shock size is needed. Each shock mount is triangulated back into the frame to resist torque twist.
<br><br>
Front droop is limited to <strong>20 mm</strong> with limit straps to protect the front driveshaft. Steering runs through steering arms, a tie rod, and a drag link routed in front of the axle, with the servo mounted flat on the front axle. Steering stops are set at about <strong>35°</strong>, and the tires clear the frame up to 40°.
</td>
</tr>
</table>

### 4WD Drivetrain

<table>
<tr>
<td width="50%" valign="top">
<strong>Power Path: Motor to Wheels</strong><br><br>
<strong>1) Spur:</strong> 13T pinion drives a 57T spur gear (<strong>4.38:1</strong>)<br>
<strong>2) Transfer:</strong> two 40T gears bring power down to the output shaft (1:1)<br>
<strong>3) Driveshafts:</strong> one output shaft drives the front and rear driveshafts full time; each driveshaft telescopes with a U-joint at both ends<br>
<strong>4) Ring & pinion:</strong> 8T pinion turns a 37T ring gear 90° (<strong>4.63:1</strong>), with the pinion 12 mm above axle center for gentle driveshaft angles<br>
<strong>5) Open diff → axle shafts → 12 mm hex hubs</strong>, with CV joints at the front knuckles so the wheels can steer while driven<br><br>
<strong>Overall ratio:</strong> 4.38 × 1 × 4.63 = <strong>20.3:1</strong>
</td>
<td width="50%" valign="top">
<img src="[TODO: drivetrain render]" width="450" alt="4WD Drivetrain">
</td>
</tr>
</table>

The transmission sits on a reinforced **4 mm** cradle bolted across the belly, with side gussets, since every bit of motor torque passes through it. The gearbox sits at the rear of the motor so the front driveshaft stays long and shallow.

| Driveshaft | Compressed | At rest | Drooped |
|---|---|---|---|
| Front | 11° | 13° | 27° (24.6° with droop limit) |
| Rear | 8° | 9° | 20° |

### Performance (estimated)

| Check | Result |
|---|---|
| Top speed | ~35 km/h (22 mph) at 20:1 |
| Side tip-over angle | ~54° |
| Climb angle before flipping backward | ~56° |
| Breakover angle | ~52° |
| Ground clearance | 71 mm at skid plate, 46 mm at diffs |
| Center of gravity height | ~101 mm |
| Collisions | Zero at rest, compressed 30 mm, and drooped 20 mm |

---

## Electronics

| Component | Part | Price |
|---|---|---|
| Transmitter | RadioMaster Boxer (ExpressLRS) | Owned |
| Receiver | RadioMaster ER4 ELRS PWM receiver | $14.99 |
| Motor + ESC | 3650 4300 kV sensorless brushless + 60 A waterproof ESC | $37.48 |
| Steering Servo | DS3225, 25 kg·cm, metal gear, waterproof | ~$26 |
| UBEC | 8 A, set to **6 V** | ~$14 |
| Battery | 2S LiPo, ~3200 mAh, shorty, XT60 | ~$25–35 |
| Small parts | XT60 plugs, servo extension, heat shrink | ~$15 |
| **Total** | (without charger) | **~$135** |

**Wiring:**

- **CH1:** steering servo
- **CH2:** ESC throttle (red pin pulled so the ESC's BEC doesn't fight the UBEC)
- **Spare port:** UBEC 6 V output, powering the receiver and servo
- ER4 voltage wire to the battery leads for live pack voltage on the Boxer

**ESC settings:** drag brake **50%+** so the truck holds on slopes, low-voltage cutoff at **3.4 V/cell (6.8 V)** so the UBEC never runs short.

**Placement:** the ESC sits on the right transmission cradle bracket, the UBEC on the left, and the receiver in a sealed box behind the motor to keep out snow.

| Check | Need | Have | Result |
|---|---|---|---|
| ESC current (20:1) | 46 A worst case | 60 A | Pass |
| Battery current | 46 A | 160 A | Pass |
| UBEC current | ~3 A | 8 A | Pass |
| Receiver voltage | 4.5–8.4 V | 6 V | Pass |
| Servo torque | ~2 kg·cm | ~23 kg·cm | Pass |
| Motor fit | 36 × 58 mm space | 36 × 50 mm | Pass |

---

## Printed vs. Bought

| Part | Printed or Bought | Why |
|---|---|---|
| Frame, cradle, mounts, brackets, skid plate, battery tray, receiver box, servo mount, snow panels | Printed (SLS nylon) | Structural shapes where custom design pays off; nylon flexes and absorbs hits |
| Transmission gears, ring and pinion, differential gears | Bought, metal | Gear teeth take huge concentrated loads and would strip in nylon |
| Driveshafts, CV joints, axle shafts | Bought, metal | Carry full motor torque |
| Axle housings | Bought (v1) | Must hold gears in precise alignment |
| Shocks, rod ends, bearings, screws | Bought | Need precision and sealing |

---

## Manufacturing (SLS)

The frame is designed for a **Formlabs Fuse 1+** SLS printer. SLS needs no support material and prints nearly equal strength in every direction, so the full 3D tube frame can be printed as designed.

- **Material:** Nylon 11 or Nylon 12 Tough (tougher in crashes and cold than standard Nylon 12)
- **Split:** the frame is split at the dash bar into two pieces that fit the **165 × 165 × 300 mm** build volume, joined with sleeve joints
- **Tubes:** hollow **10 mm** tubes with powder escape holes, lighter and stiffer for their weight
- **Shock brackets:** separate bolt-on parts, so a broken bracket is a cheap reprint
- **Threads:** metal threaded inserts at all bolt points

| Material | Elongation at Break | Impact Strength (notched Izod) |
|---|---|---|
| Nylon 12 | 11% | 32 J/m |
| Nylon 12 Tough | 25% | 60 J/m |
| Nylon 11 | 40% | 71 J/m |

---

## Bill of Materials

1) Electronics listed above
2) **[TODO: front and rear axles with diffs]**
3) **[TODO: center transmission]**
4) **[TODO: telescoping driveshafts (2)]**
5) **[TODO: shocks (4), ~90 mm]**
6) **[TODO: links (8) with rod ends]**
7) Wheels and tires: ~145 mm (5.7 in) deep-lug tires on beadlock wheels **[TODO: exact part]**
8) M3 screws, nylon-insert locknuts, threaded inserts, bearings
9) 2S LiPo balance charger and fireproof charging bag

---

## Notes on Assembly

- Remove the red wire from the ESC's receiver plug before connecting the UBEC.
- Set and test the failsafe with the wheels off the ground: switch off the Boxer while applying throttle; the wheels must stop.
- Set the steering endpoints on the Boxer so the servo stops just before the 35° steering stops.
- Seal the receiver box and put dielectric grease on connectors for snow.
- Unplug the battery after every run; the UBEC drains it even with the truck off.
- After snow runs, dry the truck and oil the bearings to prevent rust.

---

## Project Status

- [x] Tube-frame chassis design and collision check
- [x] 4WD drivetrain layout (v20) and detailed drivetrain/electronics model (v21)
- [x] Electronics selected and verified
- [ ] SLS changes (two-piece split, narrower cab, bolt-on shock brackets, hollow tubes)
- [ ] Snow side panels
- [ ] Final parts list for axles, shocks, and tires
- [ ] Final CAD and print files
- [ ] Build and test

---

## Author's Note

**[TODO: Your story — why you built it, what you learned, and how it drives. Your other repos end with "I hope you enjoy!"]**
