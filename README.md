# Closed-Loop Hobby Servo Upgrade (DS3225)

![DS3225 servo converted to closed-loop control with the custom board](images/cover.jpg)

Turn a standard DS3225 metal-gear hobby servo into a precise closed-loop actuator. A small replacement board with a SAMD21 microcontroller reads the motor angle through two optical sensors and a printed encoder disc, and a model-based controller gives smooth, accurate and repeatable motion. You command the servo over a serial bus; several converted servos can share one bus, which suits robot arms and other multi-joint builds.

Remix of [ServoProject](https://github.com/adamb314/ServoProject) by Adam Bäckström, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

All upstream paths named below are inside `source/upstream/`.

### What you are building

You keep the motor, gearbox, case and output potentiometer of a standard-size DS3225 metal-gear servo and replace its control board with a small custom board built around a SAMD21 microcontroller. Two reflective optical sensors read a printed white disc on the motor shaft, so the board knows the motor angle with high resolution. A model-based controller then gives smooth, precise and repeatable motion. You command the servo over a serial bus, and several converted servos can share one bus.

This guide covers the DS3225 conversion only. Plan an evening for the mechanical work; the guided calibration runs in section 7 take a few minutes each.

Safety and limits:

- **Only connect the servo signal lines to 3.3 V logic.** A 5 V microcontroller or a 5 V USB-serial adapter on the bus lines can damage the board.
- Power the servo from 5 V. The board's 3.3 V regulator (AP2112K) is rated for at most 6 V input, so do not run the converted servo from a 6 to 8.4 V servo battery.
- The motor spins at full speed while you file the encoder disc. Keep fingers, hair and loose cable away and wear eye protection.

### 1. Parts and tools

The Bill of Material PDF lists the shop parts: the DS3225 servo, two ITR8307 sensors, flat ribbon cable, a pin header, black and white PLA, needle files, gel super glue, a 5 V 3 A adapter with a DC jack-to-screw-terminal adapter, a micro USB data cable, an ST-Link V2 programmer and female-female jumper wires.

Buy these elsewhere (they are not shop rows):

- **The custom board ("combined" PCB).** Order it assembled from a PCB service that takes Gerber, BOM and placement files. The project files are in the repository under `PcbDesignes/combined/manufacture/`: `gerber.zip`, `jlcpcbPcbaBOM.csv` and `jlcpcbPcbaCPL.csv` (prepared for JLCPCB assembly). Before you order, check resistor R6 in the BOM: it is labelled 2.2k but carries the same LCSC part number (C25924) as the 8.2k resistors R3 and R5. Make sure the part you are quoted for R6 is the value you want.
- **Optional bus controller.** For fast multi-servo control, use an Adafruit ItsyBitsy M0 Express (or a similar ARM Arduino board running at 3.3 V) as the USB-to-serial bridge instead of an ordinary USB-serial adapter; standard adapters buffer data for about 10 ms and slow the bus down. Program it with the `usbToSerial.h` configuration from the repository.

Tools: soldering iron with a fine tip and solder, flush cutters, small screwdrivers, a bench supply or a 3 to 5 V source for the filing step, and a computer with Python 3.

### 2. Prepare the board: bootloader first

A new board has no bootloader. Burn it once per board before you build anything, because it is easier to reach the programming pads while the board is loose.

The programming pads are marked Prog1: pin 1 RESET, pin 2 GND, pin 3 SWDIO (D), pin 4 SWCLK (C), pin 5 3V3. The bootloader is the Adafruit uf2-samdx1 build for the ItsyBitsy M0: download `bootloader-itsybitsy_m0-v3.13.0.bin` from https://github.com/adafruit/uf2-samdx1/releases (a newer release also works). The OpenOCD script is `PcbDesignes/burnBootloaderWithOpenOCD.txt` in the repository; copy it next to the .bin file and rename it `openocd.cfg`.

### Option A: ST-Link V2 programmer

1. Install OpenOCD (on Windows the xPack build: https://xpack.github.io/dev-tools/openocd/).
2. In `openocd.cfg`, replace the first two lines with `source [find interface/stlink.cfg]` and `transport select hla_swd`.
3. ST-Link clones often report a different core ID. If OpenOCD stops with an ID mismatch, edit the OpenOCD file `scripts/target/at91samdXX.cfg` and change `set _CPUTAPID 0x4ba00477` to `set _CPUTAPID 0x0bc11477`.
4. On Windows, if the programmer is not found, use Zadig to switch the ST-Link driver to libusb-win32. Windows sometimes reinstalls the old driver; repeat this step if the programmer disappears again.
5. Power the board from USB. Use jumper wires from the ST-Link to Prog1: SWDIO to pad D, SWCLK to pad C, GND to GND.
6. Run `openocd` in the folder with `openocd.cfg` and the .bin file. It programs the bootloader, verifies it and resets the board.

### Option B: Raspberry Pi GPIO

The upstream script is written for a Raspberry Pi 3 B (`interface/raspberrypi2-native.cfg`). Install OpenOCD (`sudo apt-get install openocd`), power the board from the Pi over USB and wire Prog1 pad D (SWDIO) to GPIO 25, pad C (SWCLK) to GPIO 11 and Reset to 3.3 V. Then run `sudo openocd` in the folder with the script and the .bin file. Other Pi models need a different OpenOCD interface file.

After either option the board shows up over USB as a UF2/Arduino device.

### 3. Install the software

1. Clone or download this repository and open a terminal in its `source/upstream/` folder; run the commands below from there.
2. Run `python3 ./ArduinoSketch/configurationWizard.py` from `source/upstream/`. On the first run it offers to install the missing dependencies, including arduino-cli and the Arduino libraries the sketch needs (Adafruit DotStar and Eigen).
3. Windows: the wizard needs PyGObject, which works through MSYS2. Install MSYS2, then run `C:\msys64\mingw64\bin\python.exe ArduinoSketch\configurationWizard.py`.

You use the wizard again in section 7 to configure, flash and calibrate the finished servo.

### 4. Print the parts

All parts are in the PrusaSlicer project `prusaSlicer.3mf`; the same parts are included as STL files.

- Black PLA: `gearLidBottom.stl`, `gearLidTop.stl`, `optSensorHolder.stl`, `pcbMount.stl`.
- White PLA: `encDisc.stl` (the encoder disc) and `encDiscTruningMount.stl` (a temporary hub for filing the disc).

Keep to these colours: the optical sensors read the white disc, and the other parts are printed black.

### 5. Modify the servo

1. **Take the servo apart.** Open the case and take out the gearbox lid, gears and control board. Keep the motor, gears, output shaft, potentiometer, aluminium heat sink and screws. The original control board is not used.
2. **Make the encoder disc smooth.** An FDM print is not smooth enough for the sensors, so you turn the disc on the motor and file it:
   1. Pull the pinion gear off the motor shaft and press `encDiscTruningMount` onto the shaft. Mount `encDisc` on it.
   2. Run the motor from 3 to 5 V and file the spinning disc with the needle files until all seams and layer lines are gone and the surface is completely smooth.
3. **Fit the disc and the sensor holder.** Move the smoothed `encDisc` and the pinion gear onto the motor shaft. Glue `optSensorHolder` to the motor with gel super glue.
4. **Wire the sensors.** Solder a 3-lead strip of flat cable to each ITR8307. Mirror the two sensors: the leads must come out on opposite sides so the parts are each other's mirror image.
5. **Seat the sensors.** Push both sensors into `optSensorHolder` with the LED side (pin 1) of each sensor facing the other sensor.
6. **Connect to the board.** Solder the two sensor cables and the potentiometer (with the third 3-lead strip) to the board. Solder the 4-lead strip to the 4-pin bus/power pads (COM1) and the 1 x 4 pin header to the free end of that strip, so the header sits outside the case on a short lead. Prepare the 2-lead strip for the motor (step 10).
7. **Fit `gearLidTop`** to the gearbox.
8. **Stack the bottom.** Fit `gearLidBottom`, `optSensorHolder` and the potentiometer together with the aluminium heat sink.
9. **Close the servo.** Fit `pcbMount` and screw everything together with the original screws.
10. **Mount the board.** Glue the board to `pcbMount` and solder the motor leads.

The upstream build video shows each step: https://youtu.be/Ctb4s6fqnqo?t=21

### 6. Wiring

The 4-pin header (COM1) is both the power input and the serial bus:

| Pin | Signal | Note |
|---|---|---|
| 1 | GND | supply and bus ground |
| 2 | TX | servo transmit, through a diode so several servos can share the line |
| 3 | RX | servo receive |
| 4 | +5 V | motor and board supply |

For the bench setup, connect the 5 V 3 A adapter through the DC jack screw-terminal adapter to pins 4 (+) and 1 (GND), and connect the board's micro USB port to your computer. For a bus of several servos, connect GND, TX and RX of every servo in parallel to a 3.3 V bus controller (section 1) and give the servos a 5 V supply sized for all motors.

The firmware talks at 115200 baud and the default configuration answers as node 1; give each servo on a shared bus its own node number in section 7.

### 7. Configure, flash and calibrate

1. Power the servo with 5 V through the header and connect the micro USB port to the computer.
2. Run `python3 ./ArduinoSketch/configurationWizard.py`.
3. Click **Create new**, choose `defaultDS3225.h` as the template and pick the node number.
4. Click **Transfer to target**. The wizard compiles the firmware with your configuration (board type Adafruit ItsyBitsy M0, which matches the bootloader) and uploads it over USB.
5. **Optical Encoder** calibration: move the servo to 110 degrees and click **Lock**. Set Motor pwm value 610 and Start motor pwm value 650, choose the resolution Fine (about 4 minutes) or Ultra (about 8 minutes) and click **Start calibration**.
6. **Pwm and system identification**: move to 110 degrees and **Lock**. Set Motor settle time 0.1 s, Min motor pwm value 590, Max motor pwm value 1023 and System model cycle time 0.6 ms, then **Start calibration**.
7. **Motor cogging torque**: click **Set advanced parameters**, set Control speed 32 and Inertia margin 2.0, click **OK**, choose Standard (about 3 minutes), move to 110 degrees and **Start calibration**.
8. Optional, **Output encoder calibration** (corrects non-linearity in the potentiometer): advanced parameters Control speed 28 and Inertia margin 1.8, resolution Fine (about 4 minutes), move to 110 degrees, **Start calibration**.
9. Check the result with **Test control loop**.

The values above are the upstream examples for the DS3225 and are a good starting point. Your servo may need slightly different PWM values.

### 8. Using the servo

- Arduino: the `ServoProjectController` library in `ArduinoLibrary/` and its `ArduinoDemo` example drive the servos from a 3.3 V Arduino.
- PC: the Python modules in `Python/ServoProjectModules` and `Python/demo.py`, or the C++ library in `C++/Library`.
- A PWM input mode exists but has lower resolution and more noise; the repository README shows the configuration change. The PWM pin is 3.3 V logic only as well.

### 9. Troubleshooting

| Symptom | Check |
|---|---|
| OpenOCD cannot find the target | SWDIO and SWCLK swapped; GND missing; board not powered over USB; with an ST-Link clone, the CPUTAPID change in section 2. |
| OpenOCD cannot open the ST-Link on Windows | Driver: switch it to libusb-win32 with Zadig again. |
| Board does not appear over USB after the bootloader | Charge-only cable; try another micro USB data cable and port. |
| Encoder calibration fails or the motion is rough | Disc not smooth enough (file it again); sensors not mirrored or not facing each other; disc printed in white and holder/lids in black as listed in section 4. |
| Servo oscillates or buzzes | Repeat the system identification and cogging calibration; lower the control speed in the advanced parameters. |
| Several servos are slow to answer | Use a low-latency bus controller (ItsyBitsy M0 Express with `usbToSerial.h`), not a buffered USB-serial adapter; check that every servo has its own node number. |
| Board resets when the motor starts | Supply too weak or long thin leads; use the 5 V 3 A adapter and short wires. |

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-servoproject-closed-loop-hobby-servo/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=servoproject-closed-loop-hobby-servo)
- [Bill of Material (PDF)](docs/Closed-Loop%20Hobby%20Servo%20Upgrade%20%28DS3225%29%20-%20remix%20of%20ServoProject%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Closed-Loop%20Hobby%20Servo%20Upgrade%20%28DS3225%29%20-%20remix%20of%20ServoProject%20-%20Build%20Guide.pdf)

## Repository contents

- `source/upstream/` - the original ServoProject repository at commit `7a80c914`: print files for the DS3225 and MG90S conversions, the bootloader programmer and the robot arm (`CadFiles/`), the firmware and configuration wizard (`ArduinoSketch/`), the Arduino, Python and C++ libraries, the KiCad board with Gerber/BOM/CPL files (`PcbDesignes/`), the original documentation and photos (`Doc/`), README and the CC BY 3.0 US `LICENSE.txt`. Paths in the guide (for example `PcbDesignes/combined/manufacture/`) are inside this folder.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, and the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, firmware, board and documentation: Adam Bäckström, ServoProject - https://github.com/adamb314/ServoProject (commit `7a80c914`).

Licensed under the [Creative Commons Attribution 3.0 United States (CC BY 3.0 US)](https://creativecommons.org/licenses/by/3.0/us/) - see `LICENSE.txt` (the upstream licence text, also kept at `source/upstream/LICENSE.txt`). The rewritten build guide and the Bill of Material are adaptations of the original and are shared under the same CC BY 3.0 US licence.

Changes in this repository: a rewritten build guide for the DS3225 conversion, a current Bill of Material and this repository layout. The print files, firmware and board files are unchanged.
