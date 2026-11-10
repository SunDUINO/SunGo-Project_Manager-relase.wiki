# [BUILD] SunGo MacroPAD v2 — 

<img width="928" height="534" alt="MacroPADv2" src="https://github.com/user-attachments/assets/2fec5078-b2ae-4ce5-bd3b-23c87a2f9e98" />


How to build your own 3x3 + 3 pad with RGB, dual encoders, and a 240x240 LCD. This is an evolution of the previous v1 version.

Below is a complete description for anyone wishing to build their own unit. The firmware is stable (7.x) and fully integrates with the dedicated **VSCode** extension, so you can confidently start your project.

---

## 🛒 Shopping List

* **Switches:** 12x mechanical switches (e.g., Cherry MX Blue or any popular clone).
* **Backlighting:** 12x **WS2812B** addressable LEDs (individual LEDs from a strip can be used).
* **Encoders:** 2x standard rotary encoders (panel-mounted).
* **Display:** 1.54" TFT 240x240 SPI with ST7789 controller.
* **Microcontroller:** **RP2040** board with at least 2 MB flash (recommended: Pimoroni PGA2040, Waveshare RP2040 Zero, or compatible).
* **Wiring:** Thin wires; optionally, a piece of Ethernet cable (works great as stiff wire for matrix connections).
* **Case:** 3D printed. The design features a modified model from version 1. Required files can be found on GitHub: https://github.com/SunDUINO/SunGo-Project_Manager-relase/tree/main/hardware/SunGO_PAD_v2/3D

---

## Pimoroni PGA2040

<img width="674" height="664" alt="i-pimoroni-pga2040-8mb-zgodny-z-raspberry-pi-pico" src="https://github.com/user-attachments/assets/bd0e7812-0487-43de-95e1-b3b2495c350a" />

### Pinout:

<img width="764" height="496" alt="pga2040_1024x1024" src="https://github.com/user-attachments/assets/42eca50e-2e6d-4408-af02-bb190fc5321f" />

---

## USB-C Socket

<img width="437" height="245" alt="2rbsA" src="https://github.com/user-attachments/assets/65e7cd1b-3dba-467c-b122-c32c0802ff01" />

*Useful for Pimoroni PGA boards.*

## 🔧 Switch Connection

Switches operate in a **3x3 matrix** (plus expansion) in **Direct** mode with a common ground (GND).

### Layout Schema:

| | | | | | |
| :---: | :---: | :---: |:---: |:---: |:---: |
| SW1 | SW2 | SW3 | SW10 | SW11 | SW12 |
| SW4 | SW5 | SW6 |      |      | ENC0 |
| SW7 | SW8 | SW9 |      |      | ENC1 |

### GPIO Pin Mapping:

| Switch | GPIO Pin | Switch | GPIO Pin | Switch | GPIO Pin |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SW1** | GPIO2 | **SW2** | GPIO3 | **SW3** | GPIO4 |
| **SW4** | GPIO7 | **SW5** | GPIO6 | **SW6** | GPIO5 |
| **SW7** | GPIO8 | **SW8** | GPIO9 | **SW9** | GPIO10|
| **SW10**| GPIO11| **SW11**| GPIO12| **SW12**| GPIO13|

### Encoder Buttons:

| Switch | GPIO Pin |
| :--- | :--- |
| **ENC0** | GPIO14 |
| **ENC1** | GPIO15 |

### Encoders:

| Encoder | Pin | GPIO Pin |
| :--- | :--- | :--- |
| **ENC0** | A | GPIO22 |
|          | B | GPIO24 |
| **ENC1** | A | GPIO23 |
|          | B | GPIO25 |

---

## 🌈 Connecting WS2812B LEDs (RGB)

LEDs are connected in series using a **"snake"** pattern. The signal zig-zags under the switches, simplifying wire routing and optimizing the signal path.

### LED Connection Diagram:

```text
LED0 (SW1) ──► LED1 (SW2) ──► LED2 (SW3)    | ──►LED9 (SW10) ──► LED10 (SW11) ──► LED11 (SW12)
                                  │          |
LED5 (SW4) ◄── LED4 (SW5) ◄── LED3 (SW6)    |
  │                                          |
LED6 (SW7) ──► LED7 (SW8) ──► LED8 (SW9) ──►|
```

- Data Pin (DIN): Connected to GPIO16.
- Power: LEDs can be powered with 3.3V.

Power Management: Firmware limits brightness to 40%. This ensures great visibility while keeping current draw safe for USB 2.0 standards and newer.

NOTE: During assembly, pay close attention to LED orientation. The arrows on WS2812B housings indicate the direction of data flow (Data Out).

### 📺 Connecting LCD SPI:

We use SPI0 on the RP2040:
```
GPIO18 -- CLK
GPIO19 -- TX (MOSI)
GPIO17 -- CS
GPIO20 -- DC
GPIO21 -- RST
```
## ✅ Extension & firmware (status: November 2026)

The firmware is stable and works with the **SunGo Project Manager** extension (current firmware **7.0.2**, extension **2.27.0** or newer recommended).

What the pad does with firmware 7.x:

* **Status colors** – keys light up green / yellow / red with the state of Build, Run, Test and the linters.
* **Tool icons** – the LCD shows the icon of the tool started from the pad or from the VS Code status bar.
* **Result hologram** (firmware 7.0.0+) – after Go Build, Go Fmt, Import All, Test, go vet, Code Review, Sign and Remote Build the LCD shows the result for 5 seconds: 🟢 success, 🟡 remarks, 🔴 error, with up to three lines (e.g. binary size, `14/14 passed`, `main.go:42`). Keys and encoders keep working meanwhile (firmware 7.0.2).
* **Gophersun** – an animated Gopher on the idle screen.
* **A/B/C key sets** (extension 2.27.2) – up to 8 sets of commands, colors and names for keys A, B and C, switched from the **ABC** item on the status bar.
* **Encoders** – ENC0 works as a mouse wheel or as an assignable encoder, ENC1 and both push buttons are assignable in the pad settings.

> 💾 **Flash size:** since firmware 7.0.1 one `.uf2` file works on boards with **2 MB** and **8 MB** flash (e.g. Waveshare RP2040 Zero and Pimoroni PGA2040).

## 🐧 Linux Setup
Linux requires adding udev rules for the new device. Update your rules file if you had PAD v1 or create a new one at /etc/udev/rules.d/99-sungo.rules, adding the following:

```
# Rule for SunGo MacroPAD I
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4050", MODE="0666"

# Rule for SunGo MacroPAD II
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="5050", MODE="0666"
```

After saving the file, reload the rules with:

```
sudo udevadm control --reload-rules && sudo udevadm trigger
```
## Step by step:

https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README.md#-linux-setup--sungo-pad-udev-rules

---
## 💾 Software and Configuration

### Firmware update from the extension (recommended)

Open the pad settings in VS Code and use **Firmware Update**. The extension checks the latest version, downloads the `.uf2`, switches the pad into bootloader mode (the LCD shows **FW UPDATE**), copies the file and the pad restarts by itself. It works on Windows and Linux.

> ⚠️ After updating to firmware **7.0.1 or newer** the system mode goes back to Windows once. On Linux press **1+7+9** once after the update (🔴 3 red flashes = Linux).

### Manual installation

Get the `.uf2` file from GitHub (link below).

Enter bootloader mode in one of two ways:
* hold **BOOTSEL** on the RP2040 board while connecting USB, or
* on a working pad press **9 + A + C** together (keys 9, 10 and 12) – the emergency bootloader combo.

The pad appears as a removable drive **RPI-RP2**. Drag and drop the `.uf2` file onto it. After flashing, the MacroPAD restarts and is ready to use. The same way you can go back to an older firmware.

Firmware changelog: https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/hardware/SunGO_PAD_v2/changelog.md

Keycaps
If you are using a Bambu Lab printer with an AMS system (e.g., A1 model), you will find dedicated multi-color keycap projects in the attachments for a professional finish.

### Firmware and STL to 3D print File for SunGo MacroPAD v2 Project — 2026:

https://github.com/SunDUINO/SunGo-Project_Manager-relase/tree/main/hardware/SunGO_PAD_v2


