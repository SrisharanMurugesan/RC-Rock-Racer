# RC-Rock-Racer
<p align="center">
<img src="https://github.com/user-attachments/assets/0ec64ed1-b7d0-4c7d-8542-13c6daf19a10" width="80%" alt="A - Full CAD assembly view">
</p>

<!-- Add more renders here in the same 2-up layout as the Steam Engine / CNC repos -->
<p align="center">
<img src="[TODO: side view render URL]" width="45%" alt="B - Side view">
<img src="[TODO: front/underside render URL]" width="45%" alt="C - Front view">
</p>

## Description

A fully engineered **RC rock racer** built around a tubular space-frame chassis with a full roll cage. This project includes complete CAD files for the chassis, suspension, axles, and wheels of a functional off-road RC vehicle designed to crawl and race over rocky terrain. The chassis carries mounts for the motor, electronics, and battery inside the cage, while the solid front and rear axles are located by a link suspension for maximum articulation. All parts are modeled with appropriate tolerances so that once printed, lightly sanded, and cleaned, the vehicle assembles with minimal adjustment.

---

## Mechanical Overview

### Chassis & Roll Cage

<table>
<tr>
<td width="50%" valign="top">
<strong>Tube-Frame Space Chassis</strong><br><br>
The chassis is a triangulated tube-frame structure, inspired by full-scale rock bouncers and ultra4 racers. Triangulation runs through the cage and lower frame rails so that loads from landings and rollovers are spread through the whole structure instead of a single member.<br><br>
The center of the chassis houses the drivetrain and electronics, keeping mass low and between the axles for a stable center of gravity.<br><br>
<strong>[TODO: chassis length / wheelbase / scale (e.g. 1/10)]</strong>
</td>
<td width="50%" valign="top">
<img src="[TODO: chassis-only render URL]" width="450" alt="Chassis and Roll Cage">
</td>
</tr>
</table>

### Suspension & Axles

<table>
<tr>
<td width="50%" valign="top">
<img src="[TODO: suspension render URL]" width="85%" alt="Suspension and Axles">
</td>
<td width="50%" valign="top">
<strong>Solid Axle Link Suspension</strong>
<br><br>
Both the front and rear use solid axles located by suspension links that run back to the frame. This setup allows each axle to articulate independently, keeping all four tires in contact with the ground over uneven rock.
<br><br>
<strong>[TODO: link setup (3-link / 4-link), shock type and travel]</strong>
</td>
</tr>
</table>

### Wheels & Tires

- Large-diameter tires with aggressive paddle-style lugs for grip on rock and loose terrain
- Beadlock-style wheels
- **[TODO: tire diameter, wheel hex size, printed in TPU?]**

---

## Tolerances & Fits (A1 specific)

- Use **+0.15 mm** clearance for high-accuracy parts or slow-speed prints
- Use **+0.20–0.25 mm** clearance for suspension pivots, link ends, and pins
- Screw/glue joints are reliable at **+0.15 mm**
- Bearing seats in the axles and hubs: **[TODO]**
- Avoid going above +0.30 mm unless intentionally creating loose pivots

If your printer overshoots or undershoots hole sizes, adjust tolerances by **±0.05 mm**.

---

## Recommended Materials

- **PETG:** Chassis and cage, flexible and impact-resistant for rollovers
- **PLA+:** Mounts and brackets that need high dimensional accuracy
- **Nylon:** Gears and high-wear drivetrain parts
- **TPU:** Tires
- **Metal rods:** Recommended for suspension links and pivot pins

Electronics:

- **[TODO: motor (brushed / brushless, size and kV)]**
- **[TODO: ESC]**
- **[TODO: steering servo]**
- **[TODO: receiver / transmitter]**
- **[TODO: battery (e.g. 2S/3S LiPo)]**

---

## Bambu Lab A1 Recommended Settings

| Setting | Recommended Value |
|---|---|
| Layer Height | 0.16–0.20 mm |
| Nozzle Diameter | 0.4 mm |
| Wall Loops | 4–6 walls |
| Top/Bottom Layers | 6–8 |
| Infill Density | 30–40% (chassis), 60–80% (axles, hubs, link mounts) |
| Infill Pattern | Gyroid |
| Print Speed | A1 Standard preset |
| Supports | Build plate only where needed |
| Brim | 5–8 mm on long, thin cage members |

Chassis tubes should be oriented so that impact loads act across the layer lines instead of pulling directly between layers.

---

## Bill of Materials

1) M3 Bolts
2) **[TODO: bearings (size and quantity)]**
3) **[TODO: shocks]**
4) **[TODO: metal rods for links]**
5) **[TODO: electronics listed above]**

---

## Notes on Assembly

- Lightly sand all pivot points and link ends.
- Dry-fit the axles and suspension links before tightening any fasteners and check that each axle articulates freely.
- Install electronics in the chassis before fitting the upper roll cage.
- A small amount of grease on the drivetrain gears will reduce friction and wear.

---

## Author's Note

**[TODO: Your story — why you built it, what you learned, which CAD software you used, and how it drives. Your other repos end with "I hope you enjoy!"]**
