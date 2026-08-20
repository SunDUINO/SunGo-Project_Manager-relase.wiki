# [PL] SunGo Dependency Graph – Instrukcja instalacji i użytkowania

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

