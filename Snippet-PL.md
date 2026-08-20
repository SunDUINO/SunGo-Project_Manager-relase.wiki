# [PL] SunGo Snippet Manager – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowaną bibliotekę gotowych snippetów kodu Go, uporządkowaną w kategorie, oraz możliwość zapisywania własnych.  
Dostęp przez wpis **✂️ Snippet Manager** w panelu SunGo Tools.

<img width="1289" height="519" alt="Zrzut ekranu 2026-07-26 193211" src="https://github.com/user-attachments/assets/8b3151bd-2b9e-4bf7-bba7-10c28d4d004a" />

---

## 🔍 Szukanie snippetu

Wpisz w pole wyszukiwania, żeby filtrować po tytule, opisie lub tagu we wszystkich kategoriach naraz. Kliknij kartę snippetu, żeby ją rozwinąć i zobaczyć pełny kod przed podjęciem decyzji o użyciu.

---

## 🖱️ Użycie snippetu

Każdy rozwinięty snippet daje dwie opcje:

| Przycisk | Co robi |
|----------|---------|
| **Insert** | Wkleja snippet bezpośrednio w pozycji kursora w aktywnym edytorze |
| **Copy** | Kopiuje kod do schowka, do wklejenia gdziekolwiek chcesz |

---

## ➕ Dodawanie własnych snippetów

Kliknij **"+ Add Snippet"**, żeby otworzyć edytor: podaj tytuł, krótki opis, kilka tagów oddzielonych przecinkami (używanych do wyszukiwania) oraz sam kod. Twoje snippety pojawiają się obok wbudowanych i można je usunąć w dowolnym momencie — wbudowanych snippetów nie da się usunąć, tylko własne, niestandardowe.

---

## ⚠️ Częste problemy

**Nie mogę znaleźć snippetu, który na pewno tam jest** – Spróbuj krótszej lub bardziej ogólnej frazy; wyszukiwanie dopasowuje tytuł, opis i tagi, ale nie samą treść kodu.

**Wstawiony snippet ma złe wcięcie** – Snippet jest wstawiany dokładnie tak jak jest, w pozycji kursora; jeśli kursor był już wcięty, kolejne linie mogą mieć podwójne wcięcie — szybkie "Format Document" (`Shift+Alt+F`) zwykle to porządkuje.

**Mój własny snippet zniknął** – Własne snippety są zapisywane per instalacja, nie per projekt. Jeśli zmieniłeś profil VS Code albo przeinstalowałeś rozszerzenie, własne snippety z innego profilu nie przeniosą się automatycznie.

