## 🎛 SunGO PAD – Visual Status Feedback

<p align="center">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/0facbd3/efd9d1f/a959bed88632c98c1ec184462e2b05a6.jpg" width="240" alt="Idle State">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/419a0c0/78fd922/4264b947ca652cadcdb72a558fb1f0d4.jpg" width="240" alt="RUN State - Green">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/d43865b/3a57d46/e45fbf12ef4d64c0e2d30cfce2db251b.jpg" width="240" alt="Error State - Red">
</p>

Fizyczny **SunGO PAD** zapewnia natychmiastowy feedback wizualny w czasie rzeczywistym poprzez HID RAW. Kolory klawiszy odzwierciedlają aktualny stan procesu (RUN, BUILD, LINTER, ERROR) bez konieczności patrzenia w terminal.

- ⚪ **Idle** – system gotowy do pracy
- 🟢 **Green** – RUN / Build zakończony sukcesem
- 🔴 **Red** – błąd lintera lub kompilacji

### 🔀 Przełączanie systemu (Windows / Linux)
Naciśnij jednocześnie **klawisze 1+7+9** (VS Code + Build + Test) aby przełączyć PAD między trybem Windows a Linux:

| Kombinacja | Efekt | Sygnalizacja |
|---|---|---|
| 1+7+9 | Przełącz na Linux | 🔴 3 czerwone mignięcia |
| 1+7+9 ponownie | Przełącz na Windows | 🔵 3 niebieskie mignięcia |

> Wybrany tryb jest zapisywany trwale w pamięci flash PAD-a i pozostaje po odłączeniu zasilania. Domyślny tryb to Windows.

> **Ważne:** Wtyczka SunGo działa w pełni autonomicznie. Posiadanie fizycznego PAD-a nie jest wymagane, ale znacząco podnosi komfort pracy poprzez fizyczne przyciski sterujące i sygnalizację LED.

### 🔧 Firmware & Build
Szczegółowe instrukcje flashowania oraz informacje o budowie SunGO PAD znajdują się na oficjalnym forum:  
🔗 [https://forum.lothar-team.pl/viewtopic.php?t=1092](https://forum.lothar-team.pl/viewtopic.php?t=1092)

---

## 🐧 Linux – Konfiguracja SunGO PAD (reguły udev)

Na Linuxie dostęp do urządzeń HID RAW wymaga jednorazowej konfiguracji uprawnień. Bez niej pad zostanie wykryty, ale LEDy i komendy nie będą działać.

**1. Otwórz terminal (`Ctrl+Alt+T`) i utwórz plik reguł:**
```bash
sudo nano /etc/udev/rules.d/99-sungo-pad.rules
```

**2. Wpisz następującą linię:**
```
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4050", MODE="0666"
```

**3. Zapisz (`Ctrl+O`, `Enter`) i wyjdź (`Ctrl+X`)**

**4. Przeładuj reguły i podłącz pad ponownie:**
```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

> ✅ To jednorazowa konfiguracja. Reguła pozostaje aktywna po restarcie systemu.  
> 💡 Po zapisaniu reguł odłącz i podłącz pad ponownie.  
> 🔁 Pamiętaj nacisnąć **1+7+9** na padzie aby przełączyć w tryb Linux (🔴 3 czerwone mignięcia = tryb Linux aktywny).

