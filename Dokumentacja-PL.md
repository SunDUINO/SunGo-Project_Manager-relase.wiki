# [PL] SunGo Binary Analyzer – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany analizator rozmiaru binarki, który pokazuje podział na symbole i śledzi rozmiar w czasie.  
Dostęp przez wpis **📊 Binary Analyzer** w panelu SunGo Tools.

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

# [PL] SunGo Build Diff & Timeline – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel porównywania buildów: za każdym razem, gdy budujesz projekt, zapisywana jest migawka Twojej binarki, dzięki czemu możesz porównać dowolne dwa buildy obok siebie i zobaczyć dokładnie, co się zmieniło.  
Dostęp przez wpis **📊 Build Diff** w panelu SunGo Tools.

---

## 📋 Krok 1 – Zbuduj projekt kilka razy

Każdy build uruchomiony przez SunGo jest przechwytywany jako migawka (rozmiar oraz podział na symbole) i dodawany do trwałej historii — nic nie trzeba konfigurować, po prostu narasta w miarę pracy.

> 💡 Porównanie staje się użyteczne dopiero przy co najmniej dwóch migawkach. Zbuduj raz, wprowadź jakieś zmiany, zbuduj ponownie, a potem otwórz panel.

---

## 🔬 Krok 2 – Porównaj dwa buildy

Wybierz dwie dowolne wcześniejsze migawki i porównaj je. Zobaczysz:

| Sygnał | Znaczenie |
|--------|-----------|
| ▲ grew | Ta część binarki urosła między dwoma buildami |
| ▼ shrunk | Ta część zmalała |
| + added | Obecne tylko w nowszym buildzie |
| – removed | Obecne tylko w starszym buildzie, zniknęło w nowszym |

To najszybszy sposób, żeby odpowiedzieć na pytanie "dlaczego moja binarka nagle urosła?" po dodaniu zależności albo refaktoryzacji — zamiast zgadywać, widzisz dokładnie które symbole się zmieniły.

---

## 🕐 Historia (Timeline)

Bieżąca historia każdej migawki builda — rozmiar i czas — dzięki czemu widać trend (stopniowy wzrost, nagły skok) jeszcze przed konkretnym porównaniem dwóch buildów.

---

## ⚠️ Częste problemy

**Tylko jeden wpis w historii** – Potrzebujesz co najmniej dwóch buildów, żeby porównanie miało z czym porównywać. Buduj dalej w miarę pracy.

**Zależność pokazuje się jako "added", której nie dodałem świadomie** – Zależności tranzytywne też się liczą — mała, bezpośrednia zależność może po cichu ciągnąć za sobą dużo większą. Sprawdź `go mod graph` albo narzędzie Dependency Graph, żeby zobaczyć pełny łańcuch.

**Historia rośnie duża przy długim życiu projektu** – Migawki są automatycznie limitowane, żeby plik historii nie rósł bez ograniczeń; starsze wpisy są usuwane w miarę dodawania nowych.

---

# [PL] SunGo Code Review – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel analizy statycznej, który uruchamia `go vet`, `staticcheck` i `golangci-lint` na Twoim projekcie i pokazuje połączone wyniki w jednym miejscu.  
Dostęp przez wpis **🔍 Code Review** w panelu SunGo Tools.

---

## 📋 Krok 1 – Zainstaluj narzędzia analizy (opcjonalne, ale zalecane)

`go vet` jest częścią samego Go, więc zawsze działa. `staticcheck` i `golangci-lint` to osobne narzędzia, których SunGo może użyć, jeśli są zainstalowane:

```bash
go install honnef.co/go/tools/cmd/staticcheck@latest
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
```

SunGo wykrywa, które narzędzia są dostępne w Twoim PATH i oferuje tylko te, które faktycznie może uruchomić — nie musisz mieć wszystkich trzech, ale im więcej masz, tym dokładniejszy przegląd.

---

## ▶️ Krok 2 – Wybierz narzędzia i uruchom

Wybierz, które z dostępnych narzędzi chcesz uruchomić w tym przebiegu, a następnie rozpocznij analizę. SunGo pokazuje na żywo output każdego narzędzia w miarę uruchamiania, więc widzisz postęp zamiast czekać na jeden połączony wynik na końcu.

---

## 🔬 Krok 3 – Odczytywanie wyników

Wyniki są grupowane po narzędziu i pliku, każdy z linią, której dotyczy problem, i własnym komunikatem narzędzia — kliknięcie przenosi bezpośrednio do oznaczonego kodu.

> 💡 `go vet` wychwytuje realne błędy poprawności (podejrzane formaty `Printf`, nieosiągalny kod, przypadkowe kopiowanie struktur). `staticcheck` i `golangci-lint` dodają do tego sprawdzenia stylu, wydajności i dobrych praktyk — traktuj wyniki vet jako priorytetowe.

---

## ⚠️ Częste problemy

**Narzędzie brakuje na liście** – Nie jest zainstalowane albo nie jest w PATH. Zainstaluj komendami powyżej i zrestartuj VS Code, żeby rozszerzenie zobaczyło zaktualizowany PATH.

**"staticcheck"/"golangci-lint" zachowuje się inaczej niż oczekiwano** – Oba respektują własne pliki konfiguracyjne (`staticcheck.conf`, `.golangci.yml`), jeśli są obecne w korzeniu projektu — sprawdź tam najpierw, jeśli jakaś reguła, której się spodziewałeś, nie zadziałała (albo odwrotnie).

**Przegląd trwa długo na dużym projekcie** – Zwłaszcza `golangci-lint` może być wolny przy pierwszym uruchomieniu, gdy buduje swój cache analizy; kolejne uruchomienia są zwykle dużo szybsze.

---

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

# [PL] SunGo – Przewodnik Cross-Compilation z CGO

SunGo obsługuje cross-compilation przez ustawienia `sungo.build.targetOS` i `sungo.build.targetArch`.  
Dla projektów w czystym Go (bez CGO) działa od razu po zmianie ustawienia. Dla projektów z bibliotekami CGO (Raylib, Fyne, Qt, SDL2…) wymagany jest cross-compiler toolchain.

> ⚠️ **Uwaga:** SunGo automatycznie wykrywa użycie CGO i blokuje cross-compilation z informacyjnym komunikatem gdy toolchain nie jest dostępny.

---

## 🟦 Czyste Go (bez CGO)

Biblioteki takie jak **Ebiten**, `net/http`, `encoding/json` i biblioteka standardowa Go **nie wymagają** CGO.  
Cross-compilation działa po zmianie ustawienia – bez żadnych dodatkowych narzędzi.

| Docelowy system | Działa od razu |
|-----------------|---------------|
| Windows         | ✅ |
| Linux           | ✅ |
| macOS           | ✅ |

---

## 🟧 Biblioteki CGO

| Biblioteka | Wymaga CGO |
|------------|-----------|
| Raylib (`gen2brain/raylib-go`) | ✅ |
| Fyne (`fyne.io/fyne`) | ✅ |
| Qt (`therecipe/qt`) | ✅ |
| SDL2 (`go-sdl2`) | ✅ |
| OpenGL / GLFW (`go-gl`) | ✅ |
| SQLite (`mattn/go-sqlite3`) | ✅ |
| GTK3 (`gotk3`) | ✅ |
| Ebiten (`hajimehoshi/ebiten`) | ❌ czyste Go |

---

## 🐧 Linux → 🪟 Windows

Zainstaluj cross-compiler MinGW-w64:

```bash
# Ubuntu / Debian
sudo apt install mingw-w64

# Arch Linux
sudo pacman -S mingw-w64-gcc

# Fedora
sudo dnf install mingw64-gcc
```

Ustawienia w SunGo:
```
sungo.build.targetOS   = windows
sungo.build.targetArch = amd64
```

Ręczne wywołanie:
```bash
CC=x86_64-w64-mingw32-gcc CGO_ENABLED=1 GOOS=windows GOARCH=amd64 \
  go build -o bin/cross/MyApp_windows_amd64.exe ./src/main.go
```

---

## 🐧 Linux → 🍎 macOS

Cross-compilation na macOS z CGO wymaga **osxcross** i **macOS SDK**.  
Użycie SDK jest prawnie ograniczone – może być stosowane wyłącznie na sprzęcie Apple.

### Kroki (zaawansowane):

1. Pobierz macOS SDK (z maszyny macOS lub Xcode):
```bash
# Na maszynie macOS:
xcodebuild -showsdks
# Skopiuj /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk
```

2. Zbuduj osxcross:
```bash
git clone https://github.com/tpoechtrager/osxcross
cd osxcross
# Umieść MacOSX.sdk.tar.xz w tarballs/
./build.sh
```

3. Kompiluj:
```bash
PATH="$PATH:/path/to/osxcross/target/bin" \
CC=o64-clang CGO_ENABLED=1 GOOS=darwin GOARCH=amd64 \
  go build -o bin/cross/MyApp_darwin_amd64 ./src/main.go
```

> ⚠️ Konfiguracja jest skomplikowana. Dla celów macOS zalecane jest budowanie natywnie na maszynie macOS.

---

## 🪟 Windows → 🐧 Linux

**Opcja A – WSL2 (zalecane):**

1. Zainstaluj WSL2 z Ubuntu:
```powershell
wsl --install
```

2. Wewnątrz WSL2:
```bash
sudo apt install gcc
```

3. Kompiluj wewnątrz WSL2:
```bash
CGO_ENABLED=1 GOOS=linux GOARCH=amd64 \
  go build -o bin/cross/MyApp_linux_amd64 ./src/main.go
```

**Opcja B – Linux sysroot (zaawansowane):**  
Wymaga konfiguracji Linux sysroot i cross GCC – niezalecane dla większości użytkowników.

---

## 🪟 Windows → 🍎 macOS

Cross-compilation na macOS z Windows z CGO **nie jest wspierana** bez:
- macOS SDK (prawnie ograniczone do sprzętu Apple)
- osxcross zbudowanego na hoście Linux/macOS

> ✅ **Zalecane:** Użyj maszyny macOS lub runnera CI z macOS (GitHub Actions `macos-latest`) do natywnego budowania binarek macOS.

---

## 🍎 macOS → 🪟 Windows

Zainstaluj MinGW przez Homebrew:

```bash
brew install mingw-w64
```

Kompiluj:
```bash
CC=x86_64-w64-mingw32-gcc CGO_ENABLED=1 GOOS=windows GOARCH=amd64 \
  go build -o bin/cross/MyApp_windows_amd64.exe ./src/main.go
```

---

## 🍎 macOS → 🐧 Linux

Wymaga Linux cross-compilera. Zainstaluj przez Homebrew:

```bash
brew install FiloSottile/musl-cross/musl-cross
```

Kompiluj:
```bash
CC=x86_64-linux-musl-gcc CGO_ENABLED=1 GOOS=linux GOARCH=amd64 \
  go build -o bin/cross/MyApp_linux_amd64 ./src/main.go
```

---

## 💡 GitHub Actions – zalecane dla binarek macOS

Jeśli potrzebujesz binarek macOS bez Maca, użyj GitHub Actions:

```yaml
jobs:
  build-macos:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - run: go build -o bin/MyApp_darwin_amd64 ./src/main.go
```

---

# [PL] SunGo Dependencies – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel zależności, który wylistuje każdy moduł, od którego zależy Twój projekt — bezpośrednio i pośrednio — pobrany wprost z systemu modułów Go.  
Dostęp przez wpis **📦 Dependencies** w panelu SunGo Tools.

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

# [PL] SunGo Graf Zależności – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany, interaktywny graf zależności oparty na `go mod graph` i `go list -json`, pokazujący zewnętrzne zależności modułów oraz wewnętrzną strukturę pakietów obok siebie.  
Dostęp przez wpis **🕸️ Dependency Graph** w panelu SunGo Tools.

<img width="898" height="698" alt="Zrzut ekranu 2026-08-10 141759" src="https://github.com/user-attachments/assets/9dc72d73-286a-42f2-a53d-cda72101fc41" />

---

## 📋 Co widzisz na ekranie

Panel otwiera dwa grafy obok siebie — bez żadnej konfiguracji, oba ładują się automatycznie.

### 🌐 Zależności zewnętrzne (lewa strona)

Zbudowany z `go mod graph`. Główny moduł Twojego projektu startuje na **złoto**, jego bezpośrednie zależności na **zielono**, a wszystko głębiej na **szaro**. Żeby wstępny widok pozostał czytelny, pokazywane są tylko pierwsze dwa poziomy — reszta grafu istnieje w pamięci i odsłania się w miarę eksploracji.

### 📦 Pakiety wewnętrzne (prawa strona)

Zbudowany z `go list -json ./...`, pokazujący jak **Twoje własne** pakiety importują się nawzajem (zależności zewnętrzne są odfiltrowane — ten graf dotyczy tylko Twojego kodu).

> 💡 Jeśli cały projekt to jeden płaski pakiet (wszystkie pliki `.go` w jednym folderze, bez podpakietów — częste w mniejszych narzędziach i grach), graf na poziomie pakietów pokazałby tylko jeden samotny węzeł. SunGo wykrywa to automatycznie i przełącza się zamiast tego na **widok na poziomie plików**, pokazując które z Twoich plików `.go` odwołują się do funkcji/typów zadeklarowanych w innym pliku tego samego pakietu. Tekst podpowiedzi nad grafem mówi, w którym trybie jesteś.

---

## 🖱️ Obsługa grafów

| Akcja | Graf zewnętrzny | Graf wewnętrzny |
|-------|-------------------|-------------------|
| Kliknięcie węzła | Rozwija jego własne zależności | Odsłania folder w Eksploratorze (albo otwiera plik, w trybie plikowym) |
| Podwójne kliknięcie węzła | Otwiera pakiet na pkg.go.dev | — |
| Przeciągnięcie węzła | Przesuwa go (symulacja fizyki trwa dalej wokół niego) | Tak samo |
| Kółko myszy | Zoom in / out | Tak samo |
| Klik + przeciągnięcie tła | Przesuwanie grafu | Tak samo |

Przycisk **"↻ Refresh"** po każdej stronie ponownie uruchamia bazową komendę `go` — przydatne po dodaniu nowej zależności lub pakietu.

---

## 🔬 Odczytywanie widoku plikowego (wewnętrzny)

Kiedy SunGo przełącza się na pokazywanie plików zamiast pakietów, połączenia wykrywane są lekką heurystyką: dla każdej funkcji, typu, zmiennej lub stałej zadeklarowanej top-level w pliku A, SunGo sprawdza, czy tekst źródłowy pliku B wspomina tę nazwę. Jeśli tak — rysowana jest strzałka od B do A.

> ⚠️ To heurystyka tekstowa, nie pełna analiza na poziomie kompilatora — może czasem pokazać fałszywe połączenie (np. nazwa pojawiająca się też w komentarzu) albo pominąć jakieś ukryte za nietypowym formatowaniem. Traktuj to jako pomocną mapę kodu, a nie gwarantowanie dokładny graf wywołań.

---

## ⚠️ Częste problemy

**"No go.mod found"** – SunGo szuka `go.mod` w korzeniu workspace, a potem w podfolderze `src/`. Jeśli Twój moduł leży zupełnie gdzie indziej, graf nie może zostać zbudowany.

**Graf zewnętrzny wygląda pusto lub jest bardzo mały** – Twój projekt może faktycznie mieć niewiele lub żadnych zależności zewnętrznych (czysty projekt na standardowej bibliotece). To nie błąd — sprawdź zamiast tego panel wewnętrzny.

**Kliknięcie węzła zewnętrznego nic nie robi** – Jeśli pakiet nie ma już żadnych własnych zależności (jest "liściem" w grafie), nie ma czego rozwijać — to oczekiwane, nie błąd.

**Graf wewnętrzny nieoczekiwanie pokazuje widok plikowy** – Dzieje się to automatycznie, gdy `go list` zgłasza dokładnie jeden pakiet dla całego projektu. Jeśli spodziewałeś się widoku wielopakietowego, sprawdź czy Twoje podfoldery faktycznie mają własne deklaracje `package` (folder bez odrębnej nazwy `package` nie liczy się dla Go jako osobny pakiet).

---

# [PL] SunGo Documentation Generator – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany generator dokumentacji, który buduje `README.md` (oraz opcjonalnie osobne pliki `ARCHITECTURE`, `API` i `CONTRIBUTING`) bezpośrednio z rzeczywistej struktury projektu — `go list -json`, `go.mod` oraz ustawień Header Generatora. W pełni lokalnie, bez AI, bez zewnętrznych usług.  
Dostęp przez wpis **📄 Doc Generator** w panelu SunGo Tools.

---

## 📋 Krok 1 – Pozwól SunGo zeskanować projekt

Panel skanuje automatycznie zaraz po otwarciu — nazwa modułu, wersja Go, każdy pakiet z własnym komentarzem godoc oraz (jeśli włączone) wyrenderowane drzewo katalogów. Kliknij **"Rescan"** w dowolnym momencie po edycji kodu, żeby odświeżyć te dane przed generowaniem.

---

## ⚙️ Krok 2 – Wybierz język i zawartość

Wybierz **polski**, **angielski**, albo wygeneruj oba naraz. Następnie wybierz:

**Osobne pliki** (każdy staje się własnym dokumentem zamiast sekcji wewnątrz README):
- `ARCHITECTURE.<LANG>.md`
- `API.<LANG>.md`
- `CONTRIBUTING.<LANG>.md`

**Opcje zawartości:**
- Odznaki (wersja Go, licencja)
- Wymagania systemowe
- Instrukcje budowania i uruchamiania
- Drzewo katalogów
- Tabela pakietów

> 💡 Nazwa projektu i krótki opis domyślnie pochodzą z nazwy projektu i komentarza godoc na poziomie modułu — edytuj je bezpośrednio w panelu przed generowaniem, jeśli chcesz czegoś innego.

---

## ▶️ Krok 3 – Wygeneruj

Kliknij generuj. SunGo zapisuje pliki bezpośrednio w projekcie (README.md w korzeniu, opcjonalne osobne pliki do folderu `Docs/`) i pokazuje, które pliki zostały utworzone.

---

## ⚠️ Częste problemy

**Tabela pakietów jest pusta** – Upewnij się, że projekt faktycznie ma `go.mod` i się kompiluje; lista pakietów pochodzi z `go list -json`, który potrzebuje działającego modułu, żeby się uruchomić.

**Wygenerowany README nadpisuje mój istniejący** – Przejrzyj wynik przed commitem, jeśli masz już ręcznie napisany `README.md` z treścią, którą chcesz zachować; generator zastępuje plik zamiast go scalać.

**Drzewo katalogów wygląda na zaśmiecone** – Drzewo renderuje całą strukturę projektu; jeśli zawiera foldery, które wolałbyś wykluczyć (artefakty budowania, kod z vendor), zazwyczaj i tak nie powinny trafiać do repo — rozważ dodanie ich do `.gitignore`.

**Treść Architecture/API ląduje w README zamiast w osobnym pliku** – Tak się dzieje, gdy odpowiedni checkbox "osobny plik" nie jest zaznaczony — treść i tak jest dołączana, tylko wewnątrz README zamiast w osobnym pliku.

---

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

# [PL] SunGo Project from GitHub Template – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany generator projektów: wybierz kuratorowany szablon (albo wskaż dowolne własne repozytorium Git) i dostań świeży, gotowy do kodowania projekt SunGo — z przemianowanym modułem, przemapowanymi importami, bez pozostałości historii Git.  
Dostęp przez wpis **📦 Project from GitHub Template** w panelu SunGo Tools.

---

## 📋 Krok 1 – Wybierz źródło

**Kuratorowane szablony** — SunGo pobiera aktualną listę z repozytorium [`SunDUINO/sungo-templates`](https://github.com/SunDUINO/sungo-templates) i pokazuje każdy jako kartę z nazwą, opisem i tagami. Wybierz jeden i jesteś gotowy.

**Własne repozytorium** — Masz własny projekt, którego używasz jako punkt startowy? Wklej dowolny URL Git w pole niestandardowe. Działa tak samo jak kuratorowany szablon — to samo przemianowanie, to samo czyszczenie.

---

## ✏️ Krok 2 – Nazwij projekt

Wpisz nazwę projektu — tylko litery, cyfry, myślniki i podkreślenia. To staje się zarówno nazwą folderu, jak i nazwą nowego modułu w `go.mod`.

> ⚠️ Jeśli folder o tej nazwie już istnieje w korzeniu workspace, SunGo go nie nadpisze — wybierz inną nazwę.

---

## ▶️ Krok 3 – Utwórz

SunGo klonuje płytko (shallow) repozytorium źródłowe do folderu tymczasowego (szybko, bez ciągnięcia pełnej historii), a następnie:

1. Kopiuje pliki szablonu do właściwej struktury projektu SunGo.
2. Przemianowuje każdy placeholder `${projectName}` i przemapowuje ścieżki importów Go z oryginalnej nazwy modułu szablonu na Twoją — łącznie z poprawnym dopasowaniem ścieżek niezależnie od tego, czy szablon używał podfolderu `src/`, czy płaskiego układu.
3. Uruchamia `go mod init` (albo od razu zapisuje świeży `go.mod`), żeby moduł nowego projektu od razu pasował do jego nazwy.
4. Zapisuje działający `launch.json`, żeby móc od razu zacząć debugować.
5. Usuwa tymczasowy klon i otwiera nowy projekt.

Log na dole panelu pokazuje każdy krok na żywo, więc widzisz dokładnie co się stało, jeśli coś potem nie wygląda dobrze.

---

## ⚠️ Częste problemy

**"A project with this name already exists"** – Wybierz inną nazwę projektu, albo usuń/przemianuj istniejący folder najpierw, jeśli powstał przez pomyłkę.

**"Template directory not found in repository"** – Oczekiwany podfolder kuratorowanego szablonu nie został znaleziony w repozytorium źródłowym — zwykle oznacza to, że repozytorium szablonów samo zmieniło strukturę; spróbuj odświeżyć listę szablonów.

**Importy nadal odwołują się do oryginalnego modułu szablonu po utworzeniu** – Może się zdarzyć przy nietypowych wzorcach importów, których automatyczne przemapowanie nie rozpoznaje (np. aliasy importów albo niestandardowe układy folderów). W takim przypadku podmień starą nazwę modułu ręcznie przez znajdź-i-zamień.

**Niestandardowy URL nie działa, choć ten sam URL klonuje się poprawnie z terminala** – Upewnij się, że URL to zwykły adres `https://` do klonowania (nie SSH, chyba że masz systemowo skonfigurowane dane logowania SSH Git) i że repozytorium jest publiczne, albo że Twój systemowy Git jest już uwierzytelniony do dostępu prywatnego.

---

# [PL] SunGo Go Doc Viewer – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowaną przeglądarkę dokumentacji opartą na `go doc`, z wyszukiwarką, historią nawigacji i automatycznym wykrywaniem importów z aktywnego pliku — nie trzeba opuszczać VS Code, żeby sprawdzić bibliotekę standardową albo zależność zewnętrzną.  
Dostęp przez wpis **📖 Go Doc Viewer** w panelu SunGo Tools.

---

## 📋 Importy z aktualnego pliku

Zaraz po otwarciu panelu (albo przełączeniu na inny plik `.go` gdy jest otwarty), SunGo wylistuje każdy pakiet importowany przez Twój aktywny plik — kliknij dowolny z nich, żeby od razu dostać jego dokumentację, bez wpisywania niczego.

---

## 🔍 Wyszukiwanie dowolnego pakietu

Wpisz ścieżkę pakietu w pole wyszukiwania — cokolwiek z biblioteki standardowej (`fmt`, `net/http`) po pełną ścieżkę modułu dla zależności zewnętrznej — i naciśnij **Enter** albo kliknij **"🔍 Doc"**.

> 💡 Żeby szukać *wewnątrz* już otwartej strony dokumentacji konkretnej funkcji lub symbolu, kliknij **"🔎 Find"** (albo `Ctrl+F` z fokusem na panelu) zamiast ponownie uruchamiać pełne wyszukiwanie.

---

## 🖱️ Nawigacja

Użyj przycisków **wstecz / dalej**, żeby poruszać się po historii wyszukiwań, tak jak w przeglądarce — przydatne, kiedy przeszedłeś przez łańcuch powiązanych typów i chcesz się cofnąć.

Każdy wpis dokumentacji daje też:

| Akcja | Co robi |
|-------|---------|
| **🌐 Open in Browser** | Otwiera ten sam pakiet na pkg.go.dev w przeglądarce systemowej |
| **📋 Copy** | Kopiuje nazwę symbolu do schowka |

---

## ⚠️ Częste problemy

**"Package not found"** – Pakiet musi być rozwiązywalny przez `go doc` w kontekście modułu Twojego projektu — literówka w ścieżce albo zależność, której faktycznie nie ma w `go.mod`, obie dadzą ten sam efekt.

**Lista importów jest pusta** – Upewnij się, że aktywną zakładką edytora jest plik `.go`; lista importów jest powiązana z tym, który plik Go ma aktualnie fokus.

**Dokumentacja wygląda na nieaktualną w porównaniu do pkg.go.dev** – `go doc` czyta z dokładnej wersji pakietu aktualnie rozwiązanej w `go.mod`/`go.sum`, która może być starsza niż najnowsze wydanie pokazane na pkg.go.dev. Użyj "Open in Browser", żeby zobaczyć najnowszą opublikowaną dokumentację.

---

# [PL] SunGo Go Generate Runner – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany runner `go generate`: skanuje projekt w poszukiwaniu dyrektyw `//go:generate`, pozwala uruchamiać je pojedynczo albo wszystkie naraz, i pokazuje output na żywo.  
Dostęp przez wpis **⚡ Go Generate** w panelu SunGo Tools.

---

## 📋 Krok 1 – Dodaj dyrektywy generate do kodu

Dyrektywy `//go:generate` żyją jako komentarze bezpośrednio nad kodem, którego dotyczą — nic specyficznego dla SunGo, to standardowe narzędzie Go:

```go
//go:generate stringer -type=Weekday
type Weekday int
```

Nie masz jeszcze żadnych? SunGo po prostu nic nie znajdzie do wylistowania — to narzędzie odkrywa istniejące dyrektywy, nie tworzy ich za Ciebie.

---

## 🔬 Krok 2 – Przejrzyj co SunGo znalazło

Otwarcie panelu automatycznie skanuje workspace i wylistowuje każdą znalezioną dyrektywę wraz z plikiem i linią, w której się znajduje. Kliknij dowolny wpis, żeby przejść bezpośrednio do tej linii w edytorze.

---

## ▶️ Krok 3 – Uruchom

Uruchom pojedynczą dyrektywę własnym przyciskiem, albo kliknij **"Run All"**, żeby wykonać po kolei wszystkie dyrektywy znalezione w projekcie. Output pokazuje się w panelu na żywo w trakcie działania każdej komendy, więc widzisz błąd w momencie jego wystąpienia, zamiast czekać na koniec wszystkiego.

Użyj **"Scan"**, żeby ponownie odkryć dyrektywy po dodaniu lub edycji którejś, i **"Clear Output"**, żeby wyczyścić log między uruchomieniami.

---

## ⚠️ Częste problemy

**"command not found" przy uruchamianiu dyrektywy** – Narzędzie użyte w dyrektywie (np. `stringer`, `mockgen`) musi być zainstalowane i w PATH osobno — `go generate` nie instaluje narzędzi za Ciebie. Uruchom `go install <narzędzie>@latest` dla tego, co woła dyrektywa.

**Dyrektywa nie pojawia się na liście** – Sprawdź dokładną składnię: musi to być `//go:generate` bez spacji między `//` a `go:generate`, i musi to być samodzielna linia komentarza (nie część większego bloku komentarza).

**"Run All" zatrzymuje się w połowie** – Jeśli jedna dyrektywa zawiedzie, sprawdź jej output w panelu zanim założysz, że kolejne się nie uruchomiły — w zależności od rodzaju błędu, niektóre konfiguracje przechodzą do następnej dyrektywy, a inne mogą nie kontynuować.

---

# [PL] SunGo Header Generator – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany generator nagłówków plików: wybierz styl, uzupełnij dane autora raz, a potem wstawiaj spójny nagłówek komentarza do dowolnego pliku `.go` — z podglądem na żywo w trakcie pisania.  
Dostęp przez wpis **✏️ Header Generator** w panelu SunGo Tools.

---

## 🎨 Krok 1 – Wybierz styl

Dostępnych jest sześć wbudowanych stylów, od ozdobnego nagłówka w ramce po pojedynczą linię komentarza:

| Styl | Wygląd |
|------|--------|
| **Fancy** | Pełna ramka z podwójną linią, najbardziej ozdobny |
| **Box** | Ramka z pojedynczą linią |
| **Block** | Zwykły blok `/* ... */`, bez ramki |
| **Line** | Zwykłe linie komentarza `//`, bez ramki |
| **Minimal** | Jedna linia: projekt, plik, autor, data |
| **Custom** | Twój własny szablon — patrz niżej |
| **None** | Pomiń nagłówek całkowicie |

Podgląd na dole panelu aktualizuje się na żywo przy zmianie stylu albo edycji danych.

---

## ✏️ Własne szablony

Wybierz **Custom**, żeby napisać własny, jednoliniowy format za pomocą tokenów — kliknij dowolny token pod polem tekstowym, żeby wstawić go w pozycji kursora:

```
{project} {file} {author} {team} {website} {forum} {github} {version} {license} {date} {year}
```

Na przykład: `// {project} v{version} — {author} — {date}`

---

## 👤 Krok 2 – Uzupełnij dane (raz)

Autor, zespół, strona, forum i licencja są zapisywane w ustawieniach VS Code, więc musisz je wpisać tylko raz — każdy kolejny nagłówek automatycznie ich używa.

> 💡 **GitHub** i **Wersja** są wypełniane automatycznie, gdy to możliwe: GitHub z nazwy modułu w `go.mod`, Wersja przez przeszukanie `src/main.go` pod kątem przypisania zmiennej `version`/`ver`. Nie musisz wpisywać ich ręcznie, jeśli są już w Twoim kodzie.

Zaznacz **"Auto-insert header on new .go file"**, żeby SunGo automatycznie dodawał nagłówek za każdym razem, gdy tworzysz nowy plik Go, bez otwierania tego panelu za każdym razem.

---

## ⬆️ Krok 3 – Wstaw

Kiedy styl i podgląd wyglądają dobrze, kliknij **"⬆ Insert into file"**, żeby dodać nagłówek na górę aktualnie otwartego pliku. Kliknij najpierw **"💾 Save Settings"**, jeśli zmieniłeś jakieś dane autora, które chcesz zachować na przyszłość.

---

## ⚠️ Częste problemy

**Wersja nie jest wykrywana automatycznie** – SunGo szuka wzorca typu `version := "1.0.0"` albo `ver = "1.0.0"` konkretnie w `src/main.go`. Jeśli struktura Twojego projektu albo nazewnictwo zmiennych jest inne, po prostu wpisz wersję ręcznie — nie zostanie nadpisana.

**Nagłówek wstawia się dwa razy** – Jeśli masz włączone "Auto-insert on new file" *i* ręcznie klikniesz "Insert" na świeżo utworzonym pliku, dostaniesz dwa nagłówki. Wyłącz auto-insert, jeśli wolisz robić to ręcznie, albo po prostu usuń duplikat.

**Tokeny w niestandardowym szablonie nie są podmieniane** – Tokeny są wrażliwe na wielkość liter i muszą pasować dokładnie, łącznie z klamrami — `{Author}` nie zadziała, tylko `{author}`. Klikaj przyciski tokenów zamiast wpisywać je ręcznie, żeby uniknąć literówek.

---

# [PL] SunGo Code Metrics – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel metryk kodu, który skanuje pliki `.go` Twojego projektu i oznacza funkcje oraz pliki, które robią się trudne w utrzymaniu — bez zewnętrznego lintera, wszystko działa lokalnie.  
Dostęp przez wpis **📊 Code Metrics** w panelu SunGo Tools.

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

# [PL] SunGo Project Notes – Instrukcja instalacji i użytkowania

SunGo zawiera plik notatek per projekt — zwykły notatnik Markdown, który leży obok Twojego kodu, na rzeczy, o których nie chcesz zapomnieć, ale też nie chcesz nimi zaśmiecać właściwych plików źródłowych.  
Dostęp przez wpis **📝 Project Notes** w panelu SunGo Tools.

---

## 📋 Czym to jest

Za pierwszym otwarciem Project Notes dla danego projektu, SunGo tworzy `.vscode/<nazwa-projektu>_notes.md` z prostym szablonem startowym i otwiera go jako zwykłą zakładkę edytora Markdown — piszesz w nim dokładnie tak jak w każdym innym pliku Markdown.

Za każdym kolejnym otwarciem Project Notes (z panelu Tools albo z klawisza MacroPAD, jeśli go przypisałeś), SunGo przywraca fokus na ten sam plik zamiast otwierać nową zakładkę — nawet jeśli jest aktualnie w tle albo w innej grupie edytorów.

> 💡 Ponieważ to prawdziwy plik na dysku, działa ze wszystkim, czego oczekujesz od pliku Markdown: zwykłe skróty formatowania, podgląd Markdown i kontrola wersji, jeśli zdecydujesz się go śledzić.

---

## 🖱️ Typowe zastosowania

- Bieżąca lista TODO na obecną sesję pracy
- Szybkie przypomnienia o specyfice projektu ("pamiętaj: ścieżka configu inna na Windows")
- Notatki robocze podczas debugowania, zanim będą warte prawdziwego komentarza albo issue

---

## ⚠️ Częste problemy

**Nie chcę tego pliku w kontroli wersji** – Dodaj `.vscode/<nazwa-projektu>_notes.md` (albo wildcard typu `.vscode/*_notes.md`) do `.gitignore`. Jeśli plik był już wcześniej scommitowany zanim dodałeś regułę, musisz go też raz wypisać ze śledzenia: `git rm --cached .vscode/<nazwa-projektu>_notes.md`.

**Notatki zniknęły po zmianie nazwy folderu projektu** – Nazwa pliku pochodzi z nazwy folderu projektu w momencie utworzenia pliku notatek. Zmiana nazwy folderu później nie przenosi ani nie zmienia nazwy pliku notatek — dalej leży w `.vscode/` pod starą nazwą.

**Kliknięcie Project Notes otwiera drugą kopię zamiast wrócić do istniejącej** – To był znany problem we wcześniejszych wersjach, od tamtej pory naprawiony; upewnij się, że masz najnowszą wersję rozszerzenia.

---

# [PL] SunGo Profiler – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel profilowania oparty na `go tool pprof`.  
Dostęp przez ikonę `$(pulse)` przy aktywnym projekcie w drzewie projektów.

---

## 📋 Krok 1 – Instrumentacja kodu

Dodaj kod profilowania do `main.go`. Snippety możesz skopiować bezpośrednio z panelu SunGo Profiler.

### Profil CPU
```go
import (
    "os"
    "runtime/pprof"
)

func main() {
    // Profilowanie CPU – umieść na samym początku main()
    f, _ := os.Create("cpu.prof")
    pprof.StartCPUProfile(f)
    defer pprof.StopCPUProfile()

    // ... reszta kodu
}
```

### Profil pamięci (Memory)
```go
import (
    "os"
    "runtime/pprof"
)

func main() {
    // Profilowanie pamięci – defer wykonuje się na końcu main()
    fm, _ := os.Create("mem.prof")
    defer fm.Close()
    defer pprof.WriteHeapProfile(fm)

    // ... reszta kodu
}
```

> 💡 Możesz używać obu profili jednocześnie – dodaj oba bloki do `main()`.


```go
import (
    "os"
    "runtime/pprof"
)

func main() {

    // Profilowanie CPU – umieść na samym początku main()
    f, _ := os.Create("cpu.prof")
    pprof.StartCPUProfile(f)
    defer pprof.StopCPUProfile()

    // Profilowanie pamięci – defer wykonuje się na końcu main()
    fm, _ := os.Create("mem.prof")
    defer fm.Close()
    defer pprof.WriteHeapProfile(fm)

    // ... reszta kodu
}
```

---

## ▶️ Krok 2 – Uruchom program

Zbuduj i uruchom projekt normalnie. Pliki `.prof` powstają w **katalogu głównym projektu** podczas działania programu.

```bash
go run ./src/main.go
# lub
./bin/MyApp.exe
```

> ⚠️ Dla profilowania CPU program musi działać wystarczająco długo (co najmniej kilka sekund). Dla gry – zagraj chwilę, potem zamknij.

---

## 🔬 Krok 3 – Otwórz panel Profilera

1. Kliknij ikonę **`$(pulse)`** przy aktywnym projekcie w drzewie SunGo
2. SunGo automatycznie wykrywa `cpu.prof` / `mem.prof` w katalogu projektu
3. Panel pokazuje:
   - Tabelę **Top 20 funkcji** z wizualnymi paskami procentowymi
   - **Flame Graph** SVG (wymaga Graphviz – patrz poniżej)

Możesz też wczytać dowolny plik `.prof` ręcznie przez przycisk **📂 Load**.

---

## 🔥 Flame Graph – Instalacja Graphviz

Flame Graph wymaga **Graphviz** (komenda `dot`). Bez niego dostępna jest tylko tabela Top 20.

### 🪟 Windows

**Opcja A – winget (zalecane):**
```powershell
winget install graphviz
```

**Opcja B – Chocolatey:**
```powershell
choco install graphviz
```

Po instalacji **dodaj Graphviz do PATH** jeśli nie zostało zrobione automatycznie:

1. Otwórz **Właściwości systemu** → **Zaawansowane** → **Zmienne środowiskowe**
2. W sekcji **Zmienne systemowe** znajdź `Path` → kliknij **Edytuj**
3. Dodaj: `C:\Program Files\Graphviz\bin`
4. Kliknij OK i **zrestartuj VS Code całkowicie**

Jeśli Graphviz jest zainstalowany ale `dot` nadal nie jest widoczny, dodaj PATH trwale przez PowerShell **(uruchom jako Administrator)**:

```powershell
[System.Environment]::SetEnvironmentVariable(
    "PATH",
    [System.Environment]::GetEnvironmentVariable("PATH", "Machine") + ";C:\Program Files\Graphviz\bin",
    "Machine"
)
```

Weryfikacja w PowerShell:
```powershell
dot -V
# dot - graphviz version X.X.X
```

> ⚠️ Zawsze restartuj VS Code po instalacji Graphviz – rozszerzenie odczytuje PATH przy starcie.

---

### 🐧 Linux

```bash
# Ubuntu / Debian
sudo apt install graphviz

# Arch Linux
sudo pacman -S graphviz

# Fedora
sudo dnf install graphviz
```

Weryfikacja:
```bash
dot -V
```

Na Linuxie nie trzeba ręcznie dodawać do PATH – menedżer pakietów instaluje `dot` w `/usr/bin` automatycznie.

---

### 🍎 macOS

```bash
brew install graphviz
```

Weryfikacja:
```bash
dot -V
```

---

## 🖱️ Obsługa Flame Graph

| Akcja | Efekt |
|-------|-------|
| Kółko myszy | Zoom in / out |
| Klik + przeciągnij | Przesuwanie grafu |
| 🌐 Otwórz w przeglądarce | Pełna rozdzielczość w przeglądarce systemowej |

> 💡 Graf ograniczony jest do węzłów odpowiadających za >1% czasu/pamięci (`-nodefraction=0.01`). Dzięki temu pomijane są drobne funkcje pomocnicze i graf pozostaje czytelny.

---

## 📊 Odczytywanie tabeli Top 20

| Kolumna | Opis |
|---------|------|
| **Function** | Skrócona nazwa funkcji (najedź aby zobaczyć pełną ścieżkę) |
| **Flat** | Czas/pamięć spędzone bezpośrednio w tej funkcji |
| **Flat %** | Procent sumy – podstawa paska wizualnego |
| **Cum** | Czas/pamięć łącznie z wywoływanymi funkcjami |
| **Cum %** | Procent kumulatywny |

> 💡 **Flat** mówi gdzie faktycznie spędzany jest czas. **Cum** mówi które łańcuchy wywołań są najkosztowniejsze.

---

## ⚠️ Częste problemy

**"unrecognized profile format"** – Profil pamięci wymaga skompilowanej binarki. SunGo automatycznie szuka najnowszej binarki w `bin/`. Upewnij się że projekt był zbudowany co najmniej raz przed profilowaniem pamięci.

**"Profile may be empty"** – Binarka skompilowana z `-s -w` (optymalizacja usuwa symbole). Wyłącz optymalizację w ustawieniach SunGo (`sungo.build.optimizeBinary = false`) i zbuduj ponownie przed profilowaniem.

**Flame Graph się nie pojawia** – Graphviz nie zainstalowany lub nie w PATH. Sprawdź kroki instalacji powyżej. Zawsze restartuj VS Code po instalacji.

**Bardzo krótkie programy** – Profilowanie CPU potrzebuje co najmniej 1–2 sekund wykonania aby zebrać próbki. Hello World nie da użytecznych danych.

---

# [PL] SunGo Publish Any File to Any Repo – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowane narzędzie do publikowania dowolnego pliku (lub zestawu plików) z Twojego projektu bezpośrednio do repozytorium Git — bez opuszczania VS Code i bez terminala.  
Dostęp przez wpis **🚀 Publish Any File to Any Repo** w panelu SunGo Tools.

---

## 📋 Krok 1 – Ustaw repozytorium docelowe

Wpisz adres URL repozytorium i branch, albo wybierz z **Saved Repositories**, jeśli już tam kiedyś publikowałeś — SunGo automatycznie pamięta ostatnie 10 adresów docelowych. Wpisanie innego adresu też zawsze działa; nie musi być na zapisanej liście.

> 💡 Użyj **"💾 Save to list"**, żeby dodać obecnie wpisany adres bez publikowania jeszcze, i **"🗑 Remove from list"**, żeby posprzątać wpis, którego już nie potrzebujesz.

---

## 📂 Krok 2 – Wybierz pliki i napisz commit message

Wybierz, które pliki z projektu opublikować, i napisz wiadomość commita opisującą zmianę. Wysyłane są tylko wybrane pliki — nic więcej z Twojego projektu nie jest ruszane ani udostępniane.

---

## ▶️ Krok 3 – Opublikuj

Kliknij przycisk publikacji. SunGo klonuje (albo synchronizuje, jeśli już tam wcześniej publikowałeś) repozytorium docelowe do odizolowanego, tymczasowego folderu roboczego — całkowicie osobnego od historii Git Twojego własnego projektu — kopiuje tam wybrane pliki, commituje i pushuje.

> 💡 Każde repozytorium docelowe ma wewnętrznie własny, odizolowany folder roboczy, który jest automatycznie czyszczony po każdej publikacji — przełączanie się między różnymi adresami docelowymi nigdy nie powoduje konfliktu.

---

## ⚠️ Częste problemy

**"Repository URL is required" / "No files selected"** – Zarówno adres docelowy, jak i co najmniej jeden plik są wymagane przed publikacją; uzupełnij brakujące pole i spróbuj ponownie.

**Push kończy się błędem uwierzytelniania** – To narzędzie używa Twoich własnych, systemowych danych uwierzytelniających Git (tych samych, których użyłby `git push` w terminalu). Upewnij się, że jesteś uwierzytelniony dla repozytorium docelowego — klucz SSH, zapisane dane logowania albo credential helper skonfigurowany dla HTTPS.

**"Nothing new to commit"** – Wybrane pliki są już identyczne z tym, co jest w repozytorium docelowym; nic nie zostało opublikowane, bo nie było czego zmieniać.

**Chcę przestać śledzić zapisane repozytorium, żeby nie pokazywało wrażliwej historii** – Usunięcie go z zapisanej listy dotyczy tylko pamięci SunGo o tym adresie — nie rusza samego repozytorium docelowego ani żadnych commitów już tam wypchniętych.

---

# [PL] SunGo Snippet Manager – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowaną bibliotekę gotowych snippetów kodu Go, uporządkowaną w kategorie, oraz możliwość zapisywania własnych.  
Dostęp przez wpis **✂️ Snippet Manager** w panelu SunGo Tools.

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

