# [PL] SunGo Dependencies – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel zależności, który wylistuje każdy moduł, od którego zależy Twój projekt — bezpośrednio i pośrednio — pobrany wprost z systemu modułów Go.  
Dostęp przez wpis **📦 Dependencies** w panelu SunGo Tools.

<img width="1285" height="862" alt="Zrzut ekranu 2026-07-26 192835" src="https://github.com/user-attachments/assets/02aa3c7f-d4e3-4616-a6ad-d2e6d106c27b" />

---

## 📋 Co widzisz na ekranie

Panel odczytuje pełną listę modułów projektu (`go list -m -json all`) i pokazuje każdą zależność z wersją, podzieloną na:

| Typ | Znaczenie |
|-----|-----------|
| **Direct** | Wypisane wprost w bloku `require` Twojego `go.mod` — importujesz je sam |
| **Indirect** | Wciągnięte przez jedną z Twoich bezpośrednich zależności, nie odwołujesz się do nich bezpośrednio |

> 💡 Po wizualny, połączony widok tego *jak* te zależności się ze sobą łączą (kto od kogo wymaga), a nie płaską listę, zobacz narzędzie **Dependency Graph** — te dwa się uzupełniają.

---

## 🖱️ Obsługa panelu

Kliknij dowolną zależność, żeby otworzyć jej stronę dokumentacji na pkg.go.dev — najszybszy sposób sprawdzenia API pakietu, historii zmian czy licencji bez opuszczania VS Code.

---

## ⚠️ Częste problemy

**Zależność, którą usunąłem, dalej się pokazuje** – Uruchom `go mod tidy` w terminalu, żeby posprzątać `go.mod`/`go.sum`, a potem odśwież panel.

**Wersja wygląda nieoczekiwanie (starsza niż to, co podałem)** – System modułów Go wybiera *minimalną* wersję spełniającą wymagania wszystkich zależności — sprawdź `go mod graph` albo narzędzie Dependency Graph, żeby zobaczyć który inny moduł przypina ją niżej niż się spodziewałeś.

**Lista jest bardzo długa** – Normalne dla projektów z kilkoma większymi zależnościami, bo zależności pośrednie szybko się rozrastają. Użyj tego do okazjonalnego audytu zależności, niekoniecznie codziennie.

---
