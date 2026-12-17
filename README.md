# Autonomous delivery quadcopter

The aircraft is designed to navigate a corridor, identify a delivery site by QR code and lower a payload while hovering. A downward-facing camera also supports aerial observation.

[Design report](docs/Full-Design-Report.pdf) · [Engineering drawings](#engineering-drawings) · [Wiring diagram](images/diagrams/wiring.png) · [Bill of materials](docs/12-Bill-of-Materials.pdf) · [Code](Code/README.md) · [CAD](CAD/README.md)

![Quadcopter with the payload held between the landing skids](images/diagrams/payload-assembly.png)

## Design specifications

| Parameter | Reported design |
| --- | --- |
| Takeoff mass | 2.0 kg |
| Propulsion | Four DJI 2212 920 KV motors, 10 × 4.5 in propellers and 30 A ESCs |
| Battery | 4S, 14.8 V, 4,500 mAh |
| Estimated endurance | 7.5 minutes at 35.94 A, calculated from nominal capacity |
| Flight controller | Holybro Pixhawk 6C with M9N GPS |
| Companion computer | Raspberry Pi 5 with 8 GB RAM and SSD HAT |
| Sensing | Arducam depth camera, two VL53L1X distance sensors and Camera Module 3 Wide |

The [mass table and thrust calculation](docs/03-Weight-Thrust-and-Power.pdf) use different payloads (100 g and 10 g). The battery table lists lithium-ion chemistry while the bill of materials specifies LiPo. Confirm both details before using these estimates for a build.

## Control and delivery

1. **Identify the destination.** The Raspberry Pi reads the [mission QR code](images/diagrams/qr-detection.png) and stores the target identifier.
2. **Navigate the corridor.** The Pi processes depth data to find open space and sends corrections to the Pixhawk over MAVLink. The [navigation diagram](images/diagrams/navigation.png) shows how the sensor inputs connect to motor control.
3. **Check the delivery zone.** The camera detects [restricted red areas](images/diagrams/restricted-zones.png). The system [compares delivery codes](images/diagrams/target-verification.png) with the stored identifier.
4. **Lower the payload.** Once the aircraft stabilizes, servos retract the landing gear. A pulley lowers the load and a servo opens the hook. The [mission plan](images/diagrams/mission-map.png) shows the course.

The [component images](images/components/) and [circuit diagram](docs/11-Circuit-Diagram.pdf) document the hardware. The [Code](Code/README.md) and [CAD](CAD/README.md) folders are reserved for future source files.

## Engineering drawings

Select a view to inspect its dimensions at full resolution.

| Front | Rear |
| :---: | :---: |
| [![Front elevation](images/engineering-drawings/front-view.png)](images/engineering-drawings/front-view.png) | [![Rear elevation](images/engineering-drawings/rear-view.png)](images/engineering-drawings/rear-view.png) |
| **Side** | **Top** |
| [![Side elevation](images/engineering-drawings/side-view.png)](images/engineering-drawings/side-view.png) | [![Plan view](images/engineering-drawings/top-view.png)](images/engineering-drawings/top-view.png) |

[Center of gravity](images/diagrams/center-of-gravity.png) · [Payload release sequence](images/diagrams/payload-release.png)

## Propeller pressure distribution

![ANSYS Fluent pressure contour on a two-blade propeller, with pressure in pascals](images/ansys/propeller-pressure-contour.png)

The ANSYS plot shows pressure across the blade surfaces. The scale runs from approximately −17.22 kPa to +9.19 kPa. The report provides the contour without the solver settings or an integrated thrust result.

## Report sections

Page numbers refer to the original 39-page report. Where two sections share a page, each PDF shows the relevant part.

| No. | Section | Original pages |
| --- | --- | --- |
| 01 | [Project Overview](docs/01-Project-Overview.pdf) | Technical summary |
| 02 | [Conceptual Design](docs/02-Conceptual-Design.pdf) | 9 |
| 03 | [Weight, Thrust and Power](docs/03-Weight-Thrust-and-Power.pdf) | 10–13 |
| 04 | [Propulsion and Materials](docs/04-Propulsion-and-Materials.pdf) | 13–16 |
| 05 | [Electronics and Avionics](docs/05-Electronics-and-Avionics.pdf) | 16–25 |
| 06 | [Stability Analysis](docs/06-Stability-Analysis.pdf) | 25 |
| 07 | [CFD Analysis](docs/07-CFD-Analysis.pdf) | 26 |
| 08 | [Payload Mechanism](docs/08-Payload-Mechanism.pdf) | 27 |
| 09 | [Autonomous Navigation](docs/09-Autonomous-Navigation.pdf) | 28–35 |
| 10 | [Engineering Drawings](docs/10-Engineering-Drawings.pdf) | 36 |
| 11 | [Circuit Diagram](docs/11-Circuit-Diagram.pdf) | 37 |
| 12 | [Bill of Materials](docs/12-Bill-of-Materials.pdf) | 38 |
| 13 | [References](docs/13-References.pdf) | 39 |

The repository edition replaces the introductory abstract with a technical overview and omits the cover, signed compliance form and blank pages. The technical sections retain the original report figures and calculations.
