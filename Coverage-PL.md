# [PL] SunGo Test Coverage Viewer – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel pokrycia testami oparty na `go test -coverprofile`, z podświetleniem na żywo w edytorze oraz podsumowaniem per plik.  
Dostęp przez wpis **🧪 Test Coverage** w panelu SunGo Tools.

<img width="1357" height="709" alt="Zrzut ekranu 2026-08-10 141550" src="https://github.com/user-attachments/assets/0c7a1662-afae-4d09-bf22-63bbae84a377" />

---

## 📋 Krok 1 – Napisz (albo wygeneruj) testy

Pokrycie liczone jest na podstawie Twoich istniejących plików `_test.go`. Minimalny test wygląda tak:

```go
package main

import "testing"

func TestCreateStars(t *testing.T) {
    stars := createStars()
    if len(stars) == 0 {
        t.Fatal("expected at least one star")
    }
}
```

Nie masz jeszcze żadnych testów? Otwórz plik źródłowy, który chcesz pokryć, i kliknij **"📝 Generate Example Tests"** w panelu — SunGo wybierze kilka funkcji z tego pliku i dopisze gotowe do uzupełnienia szkielety (ze znacznikami `TODO`) do pliku `<nazwa_pliku>_test.go` — test dla `drawFigures.go` trafia do `drawFigures_test.go` itd., zgodnie z konwencją samego Go.

> 💡 Szybki sposób na podniesienie procentu pokrycia: sprawdź snippet "Edge cases (raise coverage)" w Snippet Managerze — testowanie wejść nil / pustych / ścieżki błędu zwykle pokrywa gałęzie, które pomijają zwykłe testy "happy path".

---

## ▶️ Krok 2 – Uruchom pokrycie

Kliknij **"▶ Run Coverage"** w panelu. SunGo uruchamia w tle `go test -coverprofile` i pokazuje wynik po zakończeniu.

> ⚠️ Jeśli `go.mod` Twojego projektu leży w podfolderze (np. `src/`), a nie w korzeniu workspace, SunGo wykrywa to automatycznie — nic nie trzeba konfigurować.

---

## 🔬 Krok 3 – Odczytywanie wyników

### Całkowite pokrycie

Pojedynczy procent na górze: łączna liczba pokrytych instrukcji z całkowitej liczby instrukcji w projekcie. Kolorowane — zielony (≥80%), żółty (50–79%), czerwony (<50%) — żeby ocenić stan projektu jednym rzutem oka.

### Tabela per plik

Każdy plik z własnym procentem pokrycia, posortowane od najgorszych, żeby pliki wymagające najwięcej uwagi zawsze były na górze. Kliknięcie wiersza przenosi bezpośrednio do tego pliku.

### Podświetlenie w edytorze

Kiedy dane o pokryciu są załadowane, każdy otwarty edytor pokazujący plik z raportu dostaje podświetlone linie:

| Kolor | Znaczenie |
|-------|-----------|
| 🟢 Zielony | Linia została wykonana przez co najmniej jeden test |
| 🔴 Czerwony | Linia nigdy nie została wykonana |

Włącz/wyłącz to checkboxem **"Highlight in editor"** w nagłówku panelu — przydatne, gdy podświetlenie przeszkadza podczas aktywnej edycji.

---

## ⚠️ Częste problemy

**Pokrycie pokazuje 0% dla wszystkiego** – Niemal zawsze oznacza, że w projekcie nie ma jeszcze żadnych plików `_test.go`. `go test -coverprofile` mimo to kończy się sukcesem (kompiluje i zgłasza "no test files"), po prostu nie ma nic do zmierzenia. Użyj "📝 Generate Example Tests", żeby zacząć.

**"Coverage profile was generated but is empty"** – Ta sama przyczyna co wyżej, tylko inaczej sformułowana: pakiety skompilowały się poprawnie, ale żaden nie zawiera testów.

**Niektóre funkcje nigdy nie stają się zielone mimo przechodzących testów** – Pokrycie śledzi *wykonane linie*, nie *poprawność zachowania*. Test, który woła funkcję, ale nigdy nie wywołuje jej gałęzi błędu, zostawi tę gałąź czerwoną — to oczekiwane i dobra wskazówka, gdzie dodać kolejny przypadek testowy.

**Plik w tabeli nie jest tym, którego się spodziewałem** – SunGo dopasowuje wewnętrzne ścieżki modułów Go z powrotem do plików na dysku przez przeszukanie drzewa projektu; w rzadkich przypadkach z identycznymi nazwami plików w różnych pakietach może trafić na złe dopasowanie. Kliknij, żeby potwierdzić, i daj nam znać jeśli na to trafisz.

---