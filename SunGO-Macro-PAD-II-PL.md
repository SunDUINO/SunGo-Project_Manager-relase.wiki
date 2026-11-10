# [BUILD] SunGo MacroPAD v2 — 

<img width="928" height="534" alt="MacroPADv2" src="https://github.com/user-attachments/assets/d22b5b02-9926-4e64-af18-3bfcb76d4149" />


Jak zbudować własny pad 3x3 + 3 z RGB 
dwoma encoderami i LCD 240x240 , jest to rozwiniecie poprzedniej wersji v1. 

Poniżej znajduje się kompletny opis dla osób chcących zbudować własny egzemplarz MacroPADa. Firmware jest w wersji stabilnej (7.x) i w pełni współpracuje z dedykowaną wtyczką do **VSCode**, więc możecie śmiało przystępować do prac.

---

## 🛒 Lista zakupów

* **Switche:** 12x switch mechaniczny (np. Cherry MX Blue lub dowolny popularny klon).
* **Podświetlenie:** 12x dioda adresowalna **WS2812B** (można wykorzystać pociętą taśmę LED).
* **Encodery:**  2x Encoder dowolny przykręcany do obudowy.
* **Wyświetlacz:**  1,54" TFT 240x240 SPI z kontrolerem ST7789
* **Mikrokontroler:** Płytka z układem **RP2040** i co najmniej 2 MB flash (rekomendowane: Pimoroni PGA2040, Waveshare RP2040 Zero lub inne zgodne).
* **Okablowanie:** Cienkie przewody, opcjonalnie kawałek skrętki komputerowej (świetnie nadaje się jako sztywny drut do łączenia matrycy).
* **Obudowa:** Wydruk 3D. W projekcie wykorzystano zmodyfikowany model, używany w wersji 1.  Potrzebne pliki dostępne na Githubie https://github.com/SunDUINO/SunGo-Project_Manager-relase/tree/main/hardware/SunGO_PAD_v2/3D

---
## Pimoroni PGA2040

<img width="674" height="664" alt="i-pimoroni-pga2040-8mb-zgodny-z-raspberry-pi-pico" src="https://github.com/user-attachments/assets/bd0e7812-0487-43de-95e1-b3b2495c350a" />

### Pinout:

<img width="764" height="496" alt="pga2040_1024x1024" src="https://github.com/user-attachments/assets/42eca50e-2e6d-4408-af02-bb190fc5321f" />

--- 

## Gniazdo USB C 

<img width="437" height="245" alt="2rbsA" src="https://github.com/user-attachments/assets/65e7cd1b-3dba-467c-b122-c32c0802ff01" />
przydatne dla płytek pimoroni pga.

## 🔧 Podłączenie przełączników

Przełączniki pracują w układzie **matrycy 3x3** w trybie **Direct** ze wspólną masą (GND).

### Schemat rozmieszczenia:
| | | | | | |
| :---: | :---: | :---: |:---: |:---: |:---: |
| SW1 | SW2 | SW3 | SW10 | SW11 | SW12 |
| SW4 | SW5 | SW6 |      |      | ENC0 |
| SW7 | SW8 | SW9 |      |      | ENC1 |

### Mapowanie pinów GPIO:
| Przełącznik | Pin GPIO | Przełącznik | Pin GPIO | Przełącznik | Pin GPIO |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SW1** | GPIO2 | **SW2** | GPIO3 | **SW3** | GPIO4 |
| **SW4** | GPIO7 | **SW5** | GPIO6 | **SW6** | GPIO5 |
| **SW7** | GPIO8 | **SW8** | GPIO9 | **SW9** | GPIO10|
| **SW10**| GPIO11| **SW11**| GPIO12| **SW12**| GPIO13|

## Przyciski Encoderów:
| Przełącznik | Pin GPIO |
| :--- | :--- |
| **ENC0** | GPIO14 |
| **ENC1** | GPIO15 |

## Enkodery:
| Enkoder | Pin | Pin GPIO |
| :--- | :--- | :--- |
| **ENC0** | A | GPIO22 |
|          | B | GPIO24 |
| **ENC1** | A | GPIO23 |
|          | B | GPIO25 |
---

## 🌈 Podłączenie diod WS2812B (RGB)

Diody połączone są szeregowo w układzie typu **"snake" (wąż)**. Oznacza to, że sygnał biegnie zygzakiem pod przełącznikami, co ułatwia prowadzenie przewodów i optymalizuje ścieżkę sygnałową.

### Schemat połączenia diod:
```text
LED0 (SW1) ──► LED1 (SW2) ──► LED2 (SW3)    | ──►LED9 (SW10) ──► LED10 (SW11) ──► LED11 (SW12)
                                 │          |
LED5 (SW4) ◄── LED4 (SW5) ◄── LED3 (SW6)    |
  │                                         |
LED6 (SW7) ──► LED7 (SW8) ──► LED8 (SW9) ──►|  
```

### Pin danych (DIN): Podłączony do GPIO16.
### Zasilanie: Diody można zasilić napięciem 3.3V lub 5V.

### Zarządzanie energią: W firmware jasność została ograniczona do 40%. Dzięki temu diody zachowują świetną widoczność, a pobór prądu jest bezpieczny dla standardów USB 2.0 i nowszych.

## UWAGA: Przy montażu zwróć szczególną uwagę na orientację diod. Strzałki na obudowach WS2812B wskazują kierunek przepływu danych (Data Out).
---
## 🌈 Podłączenie LCD SPI?:

- uzywamy SPIO w RP2040

- GPIO18 -- CLK, 
- GPIO19 -- TX,
- GPIO17 -- CS, 
- GPIO20 -- DC, 
- GPIO21 -- RST

---

## ✅ Wtyczka i firmware (stan: listopad 2026)

Firmware jest stabilny i współpracuje z wtyczką **SunGo Project Manager** (aktualny firmware **7.0.2**, zalecana wtyczka **2.27.0** lub nowsza).

Co potrafi pad z firmware 7.x:

* **Kolory stanu** – klawisze świecą na zielono / żółto / czerwono zależnie od stanu Build, Run, Test i linterów.
* **Ikony narzędzi** – LCD pokazuje ikonę narzędzia uruchomionego z pada albo z belki statusu VS Code.
* **Hologram z wynikiem** (firmware 7.0.0+) – po Go Build, Go Fmt, Import All, Test, go vet, Code Review, Sign i Remote Build LCD pokazuje wynik przez 5 sekund: 🟢 sukces, 🟡 uwagi, 🔴 błąd, do trzech wierszy (np. rozmiar binarki, `14/14 passed`, `main.go:42`). Klawisze i enkodery w tym czasie działają normalnie (firmware 7.0.2).
* **Gophersun** – animowany Gopher na ekranie spoczynku.
* **Sety klawiszy A/B/C** (wtyczka 2.27.2) – do 8 zestawów komend, kolorów i nazw dla klawiszy A, B i C, przełączanych pozycją **ABC** na belce statusu.
* **Enkodery** – ENC0 działa jako rolka myszy albo enkoder do przypisania, ENC1 i oba przyciski enkoderów przypisujesz w ustawieniach pada.

> 💾 **Pamięć flash:** od firmware 7.0.1 ten sam plik `.uf2` działa na płytkach z **2 MB** i **8 MB** flash (np. Waveshare RP2040 Zero i Pimoroni PGA2040).

---
## UWAGA !!

- Linux wymaga dodania regół udev dla nowego urządzenia:
- Zaktualizuj plik reguł jesli miałeś PAD v1  lub utwórz (/etc/udev/rules.d/99-sungo.rules), dodając nowe ID:
  
```
# Reguła dla SunGo MacroPAD I
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4050", MODE="0666"
# Reguła dla SunGo MacroPAD II  - DODAJ TO: 
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="5050", MODE="0666"
```
Po zapisaniu pliku przeładuj reguły komendą:

```
sudo udevadm control --reload-rules && sudo udevadm trigger
```
## Krok po kroku:

https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README.md#-linux--konfiguracja-sungo-pad-regu%C5%82y-udev

---
   
## 💾 Oprogramowanie i konfiguracja

### Aktualizacja firmware z wtyczki (zalecane)

Otwórz ustawienia pada w VS Code i użyj **Firmware Update**. Wtyczka sprawdza najnowszą wersję, pobiera plik `.uf2`, przełącza pad w tryb bootloadera (LCD pokazuje **FW UPDATE**), kopiuje plik, a pad sam się restartuje. Działa na Windows i Linuksie.

> ⚠️ Po aktualizacji do firmware **7.0.1 lub nowszego** tryb systemu jednorazowo wraca do Windows. Na Linuksie po aktualizacji naciśnij raz **1+7+9** (🔴 3 czerwone mignięcia = Linux).

### Instalacja ręczna

Pobierz plik `.uf2` z GitHuba (link niżej).

Tryb bootloadera włączysz na dwa sposoby:
* przytrzymaj **BOOTSEL** na płytce RP2040 i podłącz USB, albo
* na działającym padzie naciśnij jednocześnie **9 + A + C** (klawisze 9, 10 i 12) – awaryjne wejście do bootloadera.

Pad pojawi się jako dysk wymienny **RPI-RP2**. Przeciągnij na niego plik `.uf2`. Po wgraniu MacroPAD zrestartuje się i będzie gotowy do pracy. Tak samo wrócisz do starszego firmware.

Changelog firmware: https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/hardware/SunGO_PAD_v2/changelog.md

Keycapy
Jeśli korzystasz z drukarki Bambu Lab z systemem AMS (np. model A1), w załączniku znajdziesz dedykowane projekty keycapów, które pozwolą Ci na estetyczne wykończenie projektu.

### Pliki firmware i STL do druku 3D projektu SunGo MacroPAD v2  — 2026:

https://github.com/SunDUINO/SunGo-Project_Manager-relase/tree/main/hardware/SunGO_PAD_v2




