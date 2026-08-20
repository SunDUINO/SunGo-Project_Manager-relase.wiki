# [PL] SunGo Fuzz Testing – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel dla natywnego fuzzera Go (`go test -fuzz`): wybierz funkcję fuzz, ustaw czas trwania i dostań jeden, ograniczony czasowo przebieg — żadnych procesów w tle, żadnej automatyki działającej po zamknięciu panelu.  
Dostęp przez wpis **🐛 Fuzz Testing** w panelu SunGo Tools.

---

## 📋 Krok 1 – Napisz (albo wygeneruj) test fuzz

Test fuzz wygląda tak — korpus danych startowych (`f.Add(...)`) plus funkcja wołana wielokrotnie z generowanymi wejściami:

```go
package main

import "testing"

func FuzzParseCommand(f *testing.F) {
    f.Add("move 5 10")
    f.Add("")

    f.Fuzz(func(t *testing.T, input string) {
        _, err := ParseCommand(input)
        if err != nil {
            return // błąd to w porządku, oczekiwany wynik dla złego wejścia
        }
        // TODO: sprawdź asercją to, co zawsze powinno być prawdą dla poprawnie sparsowanego wejścia
    })
}
```

Nie masz jeszcze żadnego? Otwórz plik źródłowy, który chcesz fuzzować, i kliknij **"📝 Generate Example Fuzz Test"** — SunGo wybiera funkcję z tego pliku i dopisuje szkielet do `<nazwa_pliku>_test.go`, ta sama konwencja co wygenerowane testy w Coverage Viewer.

> ⚠️ Wygenerowany szkielet nie może znać rzeczywistych typów parametrów Twojej funkcji (to wymagałoby pełnej analizy typów, nie tylko skanu nazw), więc zostawia wartość seed i listę parametrów oznaczone `TODO` — uzupełnij je zgodnie z funkcją, którą testujesz, zanim uruchomisz.

---

## ▶️ Krok 2 – Wybierz funkcję i uruchom

Panel wylistowuje każdą znalezioną w projekcie funkcję `FuzzXxx`. Wybierz jedną, ustaw czas trwania w sekundach (domyślnie 30, ograniczone od 5 do 600), i kliknij **"▶ Run"**.

> 💡 To celowo ręczna, jednorazowa akcja — nic nie działa dalej po upłynięciu czasu albo zamknięciu panelu. Jeśli chcesz dłuższą, bezobsługową sesję fuzzingu, uruchom `go test -fuzz` bezpośrednio z terminala — to właściwe narzędzie do tego zadania.

---

## 🔬 Krok 3 – Odczytywanie wyniku

**Nie znaleziono awarii** — dostajesz liczbę wykonań i wykonania/sek, więc wiesz, że fuzzer faktycznie wykonał sensowną pracę w danym czasie, a nie po prostu "nic się nie stało".

**Znaleziono awarię** — dostajesz trzy rzeczy:
| Co | Dlaczego to ważne |
|----|---------------------|
| **Ścieżka do awaryjnego wejścia** | Kliknięcie otwiera dokładny plik zapisany przez Go — trwałą, minimalną reprodukcję awarii |
| **Komenda do ponownego uruchomienia** | Gotowa do skopiowania `go test -run=...` celująca tylko w ten jeden przypadek, do szybkiej iteracji w terminalu |
| **Szczegół błędu** | Wiadomość asercji albo panika wyciągnięta z outputu testu |

> 💡 Plik z awaryjnym wejściem leży w `testdata/fuzz/FuzzXxx/` i jest prawdziwym plikiem zarządzanym przez sam Go — automatycznie staje się częścią korpusu testowego. Scommitowanie go do kontroli wersji oznacza, że dokładnie ten przypadek jest sprawdzany przy każdym kolejnym `go test`, nawet bez fuzzingu.

---

## ⚠️ Częste problemy

**"No fuzz functions found"** – Napisz jedną ręcznie albo użyj "Generate Example Fuzz Test", żeby zacząć.

**Przebieg "kończy się sukcesem", a spodziewałem się znalezienia buga** – Fuzzing jest probabilistyczny; krótki czas trwania mógł po prostu nie zbadać przestrzeni wejść, która wywołuje Twój bug. Spróbuj dłuższego czasu, albo dodaj bardziej celowaną wartość seed przez `f.Add(...)`, bliższą temu, co Twoim zdaniem to psuje.

**Go compiler not found in PATH** – Ten sam wymóg co reszta narzędzi Go w SunGo: `go` musi być dostępne z PATH terminala. Zrestartuj VS Code po instalacji/aktualizacji Go.

**Przebieg wygląda jakby zawiesił się pod koniec** – Go potrzebuje chwili po upłynięciu `fuzztime`, żeby czysto się zamknąć i zapisać wyniki; timeout panelu uwzględnia to automatycznie, więc daj mu dokończyć zamiast zakładać, że coś utknęło.

---
