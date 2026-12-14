# HACK FLY 32 (3 inch fpv drone using esp32 s3 yay!)

A compact 3-inch 3D printed FPV drone designed for efficiency, stability, and extended flight time. This project features a custom-built flight controller, ExpressLRS (ELRS) communication, and GPS support, all running on Betaflight firmware.

![License](https://img.shields.io/badge/license-OHL_v2-red.svg)
![Betaflight](https://img.shields.io/badge/Betaflight-Compatable-green)
![pcb](https://img.shields.io/badge/FC-v1.1-blue)
![Size](https://img.shields.io/badge/3inch-2~3S-cyan)



⚠️ Disclaimer
The use and operation of this drone may require licenses in certain countries. This project is experimental and provided without any guarantee of safety or reliability and it's under the [CERN Open Hardware Licence version 2-Strongly reciprocal ](/license), and the firmware ESP-FLY is under the MIT license.

USE AT YOUR OWN RISK. idk lol 



# Specifications


Frame Size: 3-inch.

Motors: 1104 – 4300KV- (remix uses IFlight XING2 1404 4600KV!)

Propeller: Gemfan 3018 bi-blade(possible tri blade!).

Battery Support: 3S ONLY if running XING2 at 4600KV!! LiPo.

Suggested Batt: (900-1500)mah 3s lipo.

Flight Controller: Custom-designed FC. (Read more below!)

Firmware: Betaflight(not native running via ESP-FC)!

RC Protocol: ExpressLRS (ELRS)

Navigation: GPS supported.

GPS compatibility: Any 15*15mm gps (HGLRS M100 Mini suggested)

Use Case: Long-range FPV, but mostly FPV 4k cinematic action and camera.




# Why Hack Fly????

A custom hardware build including a PCB that gives you your own way to add spice to it!
Also compatible with BetaFlight (you can achieve very agile and stable flight characteristics). Supports all types of Radio RX protocols: PPM, SBUS, IBUS, and CRSF Receivers.
If you combine it with a high-performance 18650 Li-ion battery (like Molicel PB28A,Eve 30pl,Ampace jp30 or Sony vt6), you can get over 10 minutes of flight time!

Who doesn't want their drone to be repairable? The 3D-printed frame gives you that flexibility.
Break the frame in a crash? Just print another. Cost? Less than $1 even if you use PETG-CF.



# Documentation
In this repository, you can find 3D printable STL files, Garber and all the other
files to build your own flight controller and Drone frame. 
For flashing the latest Betaflight to the Flight controller visit rtlopez/esp-fc repo- 
**https://github.com/rtlopez/esp-fc**.


# Quick Start

## Requirements

## Hardware:
CHECK THE BOM???
> [!IMPORTANT]
> **If you also want build your own 4in1 esc**, Visit this repo- **https://github.com/minhazislamnafi/Nano-2-3s-AM32-ESC**.
* Gemfan 3018 bi-blade × 2 pair (https://s.click.aliexpress.com/e/_c34qvZlJ)
* Hglrc m100 mini GPS (https://s.click.aliexpress.com/e/_c4F9Fw8h)
* HGLRC Zeus Nano VTX 350mW (https://s.click.aliexpress.com/e/_c3wNfnSD)
* 2.54mm Round Hole Needle Female & Male Pin Header (https://s.click.aliexpress.com/e/_c327hfoV)
* For VRX buy any good 5.8ghz analog goggles (ranging from 70-300$) or Checkout Artlink digital system

**Components:**

LOOK AT THE BOM???

## For detailed parts list and prices follow [BOM](docs/Bill%20of%20material/BOM.md) ##


## PCB

Use JLCPCB if you're in ASIA or PCBWAY if you're in America idk lol?? So, find what manufacturer is better for you. 
If you just want to get to the point and order it the controller PCB then use this [**GERBER file**](/Flight%20Controller/PCB/Gerber_HACK_FLY_PCB_V1.2_2026-04-11.zip). Download it and place the order!!!
Or if you just want to build your own PCB, then follow this [**Schematic**](/
<img width="1756" height="806" alt="fc 2 bg2" src="https://github.com/user-attachments/assets/cd0f46fc-6132-4cc7-8963-48be5573cfbb" />




## CAD Render

<img width="1714" height="1288" alt="1000042196-Photoroom" src="https://github.com/user-attachments/assets/9dcc5148-e2e2-4c12-8ab7-5aa16fd57add" />

## Full Onshape CAD [link](https://cad.onshape.com/documents/5a29fdbb8309506ccd916330/w/d550e17b8735e477bf2d245b/e/ccdf3ef357b62652c287078d?renderMode=0&uiState=6b205de8c025c3e7ad9f01e1)/[Full assembly](https://cad.onshape.com/documents/5a29fdbb8309506ccd916330/w/d550e17b8735e477bf2d245b/e/ccdf3ef357b62652c287078d?renderMode=0&uiState=6b205de8c025c3e7ad9f01e1)

To print all the parts for the HACK FLY frame, please **USE**

**PETG or ABS** - [Top plate](/Drone%20Frame/Top%20Plate/Top%20plate.stl), [Bottom plate](/Drone%20Frame/Bottom%20plate).(**better to use PETG-CF**)

**TPU** - [Camera mount](/Drone%20Frame/Camera%20Mount/Camera%20mount%20right.stl), [GPS mount](/Drone%20Frame/GPS%20mount/GPS%20mount.stl), [VTXantena mount](/Drone%20Frame/Vtx%20antena%20mount/Antenna%20mount.stl).YAYA!



## IRL

<img width="1701" height="1252" alt="1000051388-Photoroom" src="https://github.com/user-attachments/assets/be098dd2-32f8-47a0-a8e6-6cb3d9618ddf" />


## Wiring Diagram ##
<img width="6000" height="3000" alt="wiring_diagram" src="https://github.com/user-attachments/assets/1a20d737-c2cb-4b73-bb8b-8799eba2aa69" />


## AFTER EVERYTHING IS DONE SOURCING, FOLLOW THESE STEPS ##

**1. Spend some money $$ to buy the parts mentioned in [BOM](docs/Bill%20of%20material/BOM.md).**

**2. Order the Flight controller PCB using this [GERBER file](/Flight%20Controller/PCB/Gerber_HACK_FLY_PCB_V1.2_2026-04-11.zip).**

**3. Solder the SMD components of the PCB by hand ;) Or just order the PCBs with SMT services.**

**4. Using the wiring diagram, solder the ESCs and battery connector to the PCB.**

**5. crucial step: assemble everything. ( I will add every assembly step, once I have built IRL:)**









