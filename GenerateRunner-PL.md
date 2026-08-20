# [PL] SunGo Go Generate Runner – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany runner `go generate`: skanuje projekt w poszukiwaniu dyrektyw `//go:generate`, pozwala uruchamiać je pojedynczo albo wszystkie naraz, i pokazuje output na żywo.  
Dostęp przez wpis **⚡ Go Generate** w panelu SunGo Tools.

<img width="1286" height="309" alt="Zrzut ekranu 2026-07-26 193146" src="https://github.com/user-attachments/assets/f107f073-d32c-46af-af80-44974b5463a7" />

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