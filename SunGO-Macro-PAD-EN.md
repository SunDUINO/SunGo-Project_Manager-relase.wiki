## 🎛 SunGO PAD – Visual Status Feedback Optional Hardware 

<p align="center">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/0facbd3/efd9d1f/a959bed88632c98c1ec184462e2b05a6.jpg" width="240" alt="Idle State">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/419a0c0/78fd922/4264b947ca652cadcdb72a558fb1f0d4.jpg" width="240" alt="RUN State - Green">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/d43865b/3a57d46/e45fbf12ef4d64c0e2d30cfce2db251b.jpg" width="240" alt="Error State - Red">
</p>

The physical **SunGO PAD** provides real-time visual feedback via native HID RAW communication. Key backlight colors dynamically reflect the current state of your build pipeline — without ever needing to glance at the terminal.

- ⚪ **Idle** – system ready, waiting for action
- 🟢 **Green** – RUN / Build completed successfully
- 🔴 **Red** – linter or compilation error detected

### 🔀 OS Toggle (Windows / Linux)
Press **keys 1+7+9 simultaneously** (VS Code + Build + Test) to switch the PAD between Windows and Linux mode:

| Combination | Result | Indicator |
|---|---|---|
| 1+7+9 | Switch to Linux | 🔴 3 red flashes |
| 1+7+9 again | Switch to Windows | 🔵 3 blue flashes |

> The selected mode is saved permanently in the PAD flash memory and survives power cycles. Default mode is Windows.

> **Note:** The SunGo extension is fully functional **without** the physical hardware. The PAD is an optional companion device that replaces status bar controls with tactile buttons and vivid LED feedback for a more immersive development experience.

### 🔧 Firmware & Build
Detailed firmware releases, flashing instructions, and build information for the SunGO PAD are documented on the official forum:  
🔗 [SunGO PAD – Official Thread](https://forum.lothar-team.pl/viewtopic.php?t=1092)

---

## 🐧 Linux Setup – SunGO PAD (udev rules)

On Linux, access to HID RAW devices requires a one-time permission configuration. Without it the PAD will be detected but LEDs and commands won't work.

**1. Open a terminal (`Ctrl+Alt+T`) and create the rules file:**
```bash
sudo nano /etc/udev/rules.d/99-sungo-pad.rules
```

**2. Paste the following line:**
```
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4050", MODE="0666"
```

**3. Save (`Ctrl+O`, `Enter`) and exit (`Ctrl+X`)**

**4. Reload rules and reconnect the PAD:**
```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

> ✅ This is a one-time setup. The rule persists after system reboots.  
> 💡 After saving the rules, disconnect and reconnect the PAD.  
> 🔁 Remember to press **1+7+9** on the PAD to switch to Linux mode (🔴 3 red flashes = Linux active).

---