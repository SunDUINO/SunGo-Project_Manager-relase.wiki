# [PL] SunGo Optymalizator Wyrównania Pól Struktur – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany analizator układu pamięci structów, który znajduje zmarnowany padding wynikający z kolejności pól i potrafi przestawić pola jednym kliknięciem.  
Dostęp przez wpis **📦 Struct Field Alignment** w panelu SunGo Tools.

Nie wymaga żadnych zewnętrznych narzędzi — to samodzielny analizator, ta sama filozofia co Code Metrics.

---

## 📋 Krok 1 – Otwórz panel

W przeciwieństwie do Binary Analyzer, to narzędzie nie potrzebuje skompilowanej binarki — działa bezpośrednio na kodzie źródłowym. Wystarczy kliknąć **Struct Field Alignment** w SunGo Tools; skanuje każdy plik `.go` w projekcie (pomijając `vendor/` i pliki `_test.go`) i wypisuje każdy znaleziony struct.

---

## 🔬 Krok 2 – Odczytywanie wyników

### Przegląd

Cztery szybkie liczniki: łączna liczba znalezionych structów, ile z nich można zoptymalizować, łączna liczba zmarnowanych bajtów w całym projekcie oraz ile zostało pominiętych (patrz niżej).

### Structy do optymalizacji

Każdy wpis pokazuje obecny rozmiar structa vs. rozmiar optymalny (np. "24 → 16 bajtów"), plakietkę z dokładną liczbą zaoszczędzonych bajtów oraz dwa rzędy "chipów" pól — kolejność **Current** i **Optimal** — dzięki czemu widać dokładnie, które pola się przesuną. Kliknięcie nazwy structa przenosi do jego deklaracji; kliknięcie **🔧 Fix** automatycznie przestawia pola i formatuje plik.

### Już optymalne / Pominięte

Structy z zerowym marnotrawstwem bajtów są wypisane osobno dla informacji. Structy są pomijane (i wykluczone z liczenia zmarnowanych bajtów), gdy:
- używają parametrów generycznych (`type Stack[T any] struct {`) — rozmiar zależy od instancjacji, nie da się go policzyć statycznie;
- zawierają ręczne pole paddingowe o nazwie `_` — zwykle celowe (np. dla layoutów cgo/sprzętowych), więc SunGo ich nie rusza;
- zawierają zagnieżdżony typ rozbity na kilka linii — nie da się tego bezpiecznie przepisać;
- w ogóle nie mają pól.

### Docelowa architektura

Liczba bajtów zależy od rozmiaru wskaźnika/int, który różni się w zależności od architektury. SunGo automatycznie odczytuje ustawienie `sungo.build.targetArch` (4-bajtowe słowo na `arm`, 8-bajtowe na `amd64`/`arm64`). Przycisk **Target: 64-bit / 32-bit** w nagłówku panelu pozwala podejrzeć drugą architekturę bez zmiany faktycznego ustawienia builda.

---

## ⚠️ Częste problemy

**Plakietka "≈ estimated" przy strukcie** – Struct zawiera pole, którego typ pochodzi z innego pakietu (nie zdefiniowanego w Twoim projekcie) albo nie dało się go precyzyjnie rozwiązać. SunGo szacuje go jako jedno słowo maszynowe zamiast zgadywać konkretny rozmiar — liczby bajtów dla tego structa mogą być lekko nieprecyzyjne.

**Struct w ogóle nie pojawia się na liście** – Sprawdź, czy linia `type Name struct {` jest zapisana w jednej linii (standardowy styl `gofmt`). Sygnatury rozbite na kilka linii nie są skanowane w tej wersji.

**Brak przycisku "Fix"** – Przycisk Fix pojawia się tylko przy strukturach z realnie zmarnowanymi bajtami (waste > 0); już optymalne structy go nie potrzebują.

**Samodzielne komentarze między polami zniknęły po Fix** – Znane ograniczenie: linie komentarzy nieprzypisane do konkretnego pola (stojące samotnie między dwoma polami) nie są zachowywane przy automatycznym przestawianiu. Komentarze w *tej samej linii* co pole są zachowywane poprawnie.