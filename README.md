# OpenPVS14

Open-source DIY PVS-14 compatible housing. 

[Parts list](#pcb-components) · [Assembly guide](#assembly-guide) · [Wiring diagram](#wiring-diagram) · [Printables](https://www.printables.com/model/1706684-openpvs14) 

![OpenPVS14 housing](IMG/1.jpeg)
| ![2](IMG/2.jpeg) | ![3](IMG/3.jpeg) | ![4](IMG/4.jpeg) |
   |:---:|:---:|:---:|

## Features

- **Lightweight housing.** Weighs 70 g (without the AA battery).
- **Manual gain support.** Supports manual gain control via pigtail or 3-pin connectors.
- **Regulated power.** Provides a stable, regulated 2.5 V output from a single AA battery.
- **Overvoltage protection.** Protects the image intensifier tube from overvoltage.
- **Reverse polarity protection.** Mechanically prevents reverse battery contact.
- **Low-battery warning.** Provides a visual warning when the battery voltage drops below 1.1 V.

## PCB Components

| ![5](IMG/5.jpeg) | ![6](IMG/6.jpeg) |
|:---:|:---:|

| Reference | Qty | Component | Value | MPN | Source |
|---|---:|---|---|---|---|
| C1, C2, C3 | 3 | Capacitor | 10 µF | — | — |
| C4 | 1 | Capacitor | 1 µF | — | — |
| C5, C6 | 2 | Capacitor | 100 nF | — | — |
| D1 | 1 | LED | Orange | — | — |
| L1 | 1 | Inductor | 1 µH | CIGT201610EH1R0MNE | — |
| R1 | 1 | Resistor | 10 kΩ | — | — |
| R2 | 1 | Resistor | 1 MΩ | — | — |
| R3 | 1 | Resistor | 270 Ω | — | — |
| R4 | 1 | Resistor | 649 kΩ | — | — |
| U1 | 1 | Boost converter | TPS610992YFFR | TPS610992YFFR | — |
| U2 | 1 | Voltage supervisor | TPS3899DL28DSER | TPS3899DL28DSER | — |
| U3 | 1 | Load switch | R5527K001C-TR | R5527K001C-TR | — |
| U4 | 1 | Voltage supervisor | TPS3899DL11DSER | TPS3899DL11DSER | — |
| J5, J7 | 2 | Pogo pin | 4.5 mm, DIP or SMD | — | [AliExpress](https://ko.aliexpress.com/item/1005011879786467.html) |
| J6 | 1 | Pogo pin or leaf spring contact | 1.225 mm | — | — |

> **Notes**
> - All resistors and capacitors without a specified MPN use the **0603 (1608 metric)** package.
> - Both the main PCB and battery cap PCB are **0.8 mm** thick.

## Mechanical Components

| Part | Qty | Option | Source |
|---|---:|---|---|
| Upper housing | 1 | See [Upper housing suffix](#upper-housing-suffix) | — |
| Battery pack | 1 | — | — |
| Battery cap | 1 | — | — |
| Manual gain knob | 1 | — | — |
| Power switch knob | 1 | — | — |
| Main PCB | 1 | Thickness: 0.8 mm | — |
| Battery cap PCB | 1 | Thickness: 0.8 mm | — |
| M2 SHCS | 4 | 3.5 < L < 7 | — |
| M3 SHCS | 2 | 8 mm | — |
| M2 heat-set insert | 4 | OD: 3.2, L < 4 | — |
| 1/4″ UNC heat-set insert | 1 | 8 mm OD, 5 mm long | [AliExpress](https://ko.aliexpress.com/item/1005008462611857.html) |
| Brass tube | 1 | OD: 16, ID: 15, L: 25mm | [AliExpress](https://ko.aliexpress.com/item/1005009825808018.html) |
| AA battery spring | 1 | — | [AliExpress](https://ko.aliexpress.com/item/1005006355529978.html) |
| Microswitch socket | 4 | Hat style | [AliExpress](https://ko.aliexpress.com/item/1005009260905480.html) |
| RK097N potentiometer | 1 | 250 kΩ | [AliExpress](https://ko.aliexpress.com/item/1005002989081819.html) |
| RS1010 rotary switch | 1 | 2P3T | [AliExpress](https://ko.aliexpress.com/item/1005011611096511.html) |
| Steel wire | 1 | 0.38 mm | [AliExpress](https://ko.aliexpress.com/item/1005007809371381.html) |
| Wire sleeve | 1 | M1 (C) | [AliExpress](https://ko.aliexpress.com/item/1005013000448621.html) |
> **Notes**
> - All 3D-printed parts use MJF PA12S and can be ordered from JLC3DP.
### Upper housing suffix
| Suffix | Description |
|---|---|
| `ST` | Standard housing designed for use with a separate eyepiece lock ring. |
| `RING` | Features an integrated eyepiece lock ring, suitable for builds without a separate lock ring or where collimation adjustment is unnecessary. |
| `RIBBON` | Includes a dedicated slot for securing the automatic shutoff ribbon cable. The automatic shutoff function is not supported. |
| `RING & RIBBON` | Combines the integrated eyepiece lock ring and the ribbon cable slot in a single housing. |
|| ![ribbon](IMG/ribbon.jpeg) |

## Assembly Guide

1. Apply a generous layer of solder to the outer contact pad to prevent the edge of the brass tube from scraping the PCB when tightening the cap.
2. Cut the brass tube to 25 mm. Since the battery cap PCB protrudes slightly, a flush fit will work, but leaving the tube slightly protruding is recommended for more reliable contact.
   | ![guide1](IMG/guide1.jpeg) | ![guide2](IMG/guide2.jpeg) |
   |:---:|:---:|
3. Position the wire in the marked area and slide the brass tube into place. Direct soldering is possible but difficult due to heat dissipation.
   | ![guide3](IMG/guide3.jpeg) | ![guide4](IMG/guide4.jpeg) |
   |:---:|:---:|
4. Align the potentiometer and rotary switch with the slots in the housing, then install the printed knobs (snug fit).
5. Solder the wire to the spring, then install it in the battery compartment.
6. Connect the wires according to the [wiring diagram](#wiring-diagram).
7. Install the M2 (×4) and 1/4″ UNC (×1) heat-set inserts in the upper housing, then attach the battery pack.
8. Tether the cap to the battery pack using steel wire and sleeve.   

## Wiring Diagram

![wiring diagram](IMG/wiring.jpeg)

## Notes

* Works well with MJF printing, optimized for PA12S. I'm not sure PA12 also work.  
* Compatible only with Chinese PVS-14s (EON/Norinco). US originals (Carson, ITT, etc) are incompatible due to slight differences in interface dimensions.  
* Although the circuit includes overvoltage protection, its response delay may allow brief voltage spikes to reach and potentially damage the image intensifier tube.

## ⚠️Disclaimer

OpenPVS14 is intended for civilian activities such as hunting, stargazing, and wildlife observation. Military use is discouraged.

As this is a DIY project, builders are responsible for verifying proper assembly and electrical operation before connecting an image intensifier tube. Any resulting damage to the tube or other components is the builder’s responsibility.
