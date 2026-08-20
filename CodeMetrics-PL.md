# [PL] SunGo Code Metrics – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel metryk kodu, który skanuje pliki `.go` Twojego projektu i oznacza funkcje oraz pliki, które robią się trudne w utrzymaniu — bez zewnętrznego lintera, wszystko działa lokalnie.  
Dostęp przez wpis **📊 Code Metrics** w panelu SunGo Tools.

<img width="1280" height="830" alt="Zrzut ekranu 2026-07-26 193010" src="https://github.com/user-attachments/assets/ec0f0504-2236-492c-a091-22ee5146abc7" />

---

## 📋 Co jest mierzone

Dla każdej funkcji: liczba linii kodu, liczba parametrów, głębokość zagnieżdżenia oraz czy ma komentarz godoc (sprawdzane tylko dla eksportowanych — zaczynających się wielką literą — funkcji, bo nieeksportowane go nie potrzebują). Dla każdego pliku: łączna liczba linii i liczba funkcji.

---

## ⚠️ Sugestie refaktoryzacji

Każda funkcja lub plik przekraczający próg dostaje sugestię, kolorowaną wg wagi:

| Ikona | Waga | Znaczenie |
|-------|------|-----------|
| 🔴 | Error | Znacznie powyżej limitu — warto potraktować priorytetowo |
| 🟡 | Warning | Powyżej limitu |
| 🔵 | Info | Brak godoc na eksportowanej funkcji |

Kliknięcie sugestii przenosi bezpośrednio do tej linii w edytorze. Kiedy funkcja jest oznaczona za długość, SunGo sugeruje też inne większe funkcje w tym samym pliku, które mogłyby być warte wydzielenia.

### Dostosowanie progów

Domyślne limity (50 linii na funkcję, 300 na plik, 5 parametrów, głębokość zagnieżdżenia 3) można dostroić w ustawieniach VS Code:

```json
"sungo.metrics.maxFuncLines": 50,
"sungo.metrics.maxFileLines": 300,
"sungo.metrics.maxParams": 5,
"sungo.metrics.maxNesting": 3
```

---

## 🔬 Odczytywanie tabel

**Functions** — każda funkcja w projekcie, posortowana od największych, z wizualnym paskiem LOC obok liczby parametrów, głębokości zagnieżdżenia i statusu godoc. **Files** — ta sama idea na poziomie pliku. Kliknięcie wiersza przenosi do tego kodu.

---

## ⚠️ Częste problemy

**"No functions found in src/"** – SunGo skanuje workspace w poszukiwaniu plików `.go`, pomijając `vendor/`, `bin/`, `.git/` i pliki testowe (`_test.go`). Jeśli Twoje źródła leżą w nietypowym miejscu, mogą nie zostać wykryte.

**Funkcja, o której wiem że jest długa, nie jest oznaczona** – Sprawdź ustawienia progów powyżej; jeśli podniosłeś `maxFuncLines`, krótsze "długie" funkcje przestaną wywoływać sugestię.

**Sugestia godoc pojawia się dla funkcji, której nie zamierzam eksportować** – Go traktuje każdą nazwę funkcji zaczynającą się wielką literą jako eksportowaną/publiczną, niezależnie od intencji. Jeśli ma zostać wewnętrzna, zmień nazwę na małą literę; w przeciwnym razie dodaj komentarz godoc.

---