# [PL] SunGo Binary Analyzer – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany analizator rozmiaru binarki, który pokazuje podział na symbole i śledzi rozmiar w czasie.  
Dostęp przez wpis **📊 Binary Analyzer** w panelu SunGo Tools.

<img width="1275" height="984" alt="Zrzut ekranu 2026-07-26 192628" src="https://github.com/user-attachments/assets/c88d9007-4895-4eee-b1b9-2e1df058ac3e" />

---

## 📋 Krok 1 – Zbuduj projekt

Analizator potrzebuje skompilowanej binarki do zbadania. Zbuduj projekt normalnie (komendą budowania SunGo albo `go build`) przed otwarciem panelu — SunGo automatycznie szuka najnowszej zbudowanej binarki w `bin/`.

---

## 🔬 Krok 2 – Odczytywanie wyników

### Tabela największych symboli

Podział największych "konsumentów" rozmiaru binarki — które pakiety i funkcje zajmują najwięcej miejsca, posortowane od największych, z wizualnym paskiem procentowym. Przydatne do wychwycenia nieoczekiwanie dużej zależności, zanim stanie się nawykiem.

### Trend historii rozmiaru

Za każdym razem, gdy uruchamiasz analizator, całkowity rozmiar binarki jest zapisywany. Po kilku buildach zamienia się to w wykres pokazujący, czy binarka rośnie, maleje, czy pozostaje stabilna — przydatne do wychwycenia zależności, która po cichu rozdęła build.

---

## ⚠️ Częste problemy

**"No binary found"** – Zbuduj projekt co najmniej raz najpierw; analizator bada istniejącą binarkę, sam jej nie kompiluje.

**Rozmiar binarki wydaje się nieoczekiwanie duży** – Sprawdź czy zawiera symbole debugowania. Build z `-s -w` (usuwanie symboli) daje zauważalnie mniejszą binarkę — patrz ustawienie `sungo.build.optimizeBinary` wspomniane w instrukcji Profilera.

**Wykres historii jest pusty albo ma tylko jeden punkt** – Trend potrzebuje kilku buildów w czasie, żeby był użyteczny. Buduj dalej i uruchamiaj analizator ponownie w miarę rozwoju projektu.

---