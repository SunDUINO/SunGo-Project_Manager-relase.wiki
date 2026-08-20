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

