# [PL] SunGo Benchmark Runner – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany moduł do uruchamiania benchmarków oparty na `go test -bench`, z trwałą historią przebiegów, porównaniem przebiegów oraz wykresem trendu wydajności.  
Dostęp przez wpis **⚡ Benchmarks** w panelu SunGo Tools.

<img width="783" height="1041" alt="Zrzut ekranu 2026-08-10 141642" src="https://github.com/user-attachments/assets/20bb3ea7-5c91-4121-9f46-3c318dd6d9a1" />

---

## 📋 Krok 1 – Napisz (albo wygeneruj) benchmarki

Benchmarki żyją w pliku `_test.go`, tak jak zwykłe testy. Minimalny benchmark wygląda tak:

```go
package main

import "testing"

func BenchmarkCreateStars(b *testing.B) {
    for i := 0; i < b.N; i++ {
        createStars()
    }
}
```

Nie masz jeszcze żadnych benchmarków? Otwórz plik źródłowy, który chcesz zbenchmarkować, i kliknij **"📝 Generate Example Benchmarks"** w panelu — SunGo wybierze kilka funkcji z tego pliku i dopisze gotowe do uzupełnienia szkielety (ze znacznikami `TODO`) do pliku `bench_test.go` — zawsze trafiasz do tego samego, przewidywalnego pliku, niezależnie który plik źródłowy miałeś otwarty.

> 💡 Jeśli chcesz wykluczyć przygotowanie danych z pomiaru (budowanie danych testowych, otwieranie plików itd.), wywołaj `b.ResetTimer()` zaraz po zakończeniu przygotowania — pełny przykład znajdziesz w snippecie "Sub-benchmarks" w Snippet Managerze.

---

## ▶️ Krok 2 – Uruchom benchmarki

Kliknij **"▶ Run Benchmarks"** w panelu. SunGo uruchamia w tle `go test -bench=. -benchmem -run=^$ ./...` i pokazuje wynik po zakończeniu.

> ⚠️ Benchmarki mogą trwać dłuższą chwilę, zwłaszcza przy dużej liczbie iteracji lub dużych zbiorach danych. Przycisk pozostaje zablokowany podczas trwania przebiegu — poczekaj na wynik przed uruchomieniem kolejnego.

Każdy udany przebieg jest automatycznie zapisywany do trwałego pliku historii (`.vscode/.sungo_benchmarks.json`) — nic nie trzeba konfigurować, historia po prostu narasta w czasie (limit 50 ostatnich przebiegów).

---

## 🔬 Krok 3 – Odczytywanie wyników

### Porównaj przebiegi

Wybierz dwa dowolne wcześniejsze przebiegi z list **Run A** / **Run B** i kliknij **Compare**. Tabela porównania pokazuje, dla każdego benchmarku obecnego w którymkolwiek z przebiegów:

| Symbol | Znaczenie |
|--------|-----------|
| ▼ (zielony) | Szybciej w Run B — dobrze |
| ▲ (czerwony) | Wolniej w Run B — warto sprawdzić |
| + new | Benchmark istnieje tylko w Run B |
| – removed | Benchmark istniał w Run A, ale nie w Run B |

### Trend

Wybierz konkretny benchmark z listy, żeby zobaczyć jego `ns/op` na wykresie dla całej historii — przydatne do wychwycenia powolnej regresji wydajności, która narastała przez kilka commitów, a nie tylko ostatniego.

### Historia przebiegów

Prosta tabela wszystkich wcześniejszych przebiegów: czas, liczba zawartych benchmarków oraz średni `ns/op` ze wszystkich — szybki sposób, żeby ocenić, czy przebieg wygląda nietypowo wolno, zanim zagłębisz się w porównanie.

---

## ⚠️ Częste problemy

**"No benchmarks found"** – Twój projekt nie ma funkcji pasujących do `func BenchmarkXxx(b *testing.B)`. Napisz jedną ręcznie albo użyj "📝 Generate Example Benchmarks".

**"Go compiler not found in PATH"** – Ten sam wymóg co reszta narzędzi Go w SunGo: `go` musi być dostępne z PATH terminala. Zrestartuj VS Code po instalacji/aktualizacji Go.

**Nazwy benchmarków kolidują między plikami** – Nazwy benchmarków w Go muszą być unikalne w obrębie pakietu. Jeśli "Generate Example Benchmarks" zgłasza funkcję jako już pokrytą, ale nie widzisz jej w `bench_test.go`, sprawdź czy inny plik `_test.go` w tym samym pakiecie już jej nie definiuje.

**Benchmark, który wcześniej działał, teraz przekracza limit czasu** – Bardzo kosztowne benchmarki (albo z przypadkową nieskończoną pętlą) mogą przekroczyć limit czasu uruchamiania. Zmniejsz obciążenie benchmarku albo sprawdź funkcję pod kątem błędu logicznego.

---