# [PL] SunGo Go Doc Viewer – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowaną przeglądarkę dokumentacji opartą na `go doc`, z wyszukiwarką, historią nawigacji i automatycznym wykrywaniem importów z aktywnego pliku — nie trzeba opuszczać VS Code, żeby sprawdzić bibliotekę standardową albo zależność zewnętrzną.  
Dostęp przez wpis **📖 Go Doc Viewer** w panelu SunGo Tools.

<img width="648" height="817" alt="Zrzut ekranu 2026-07-26 193347" src="https://github.com/user-attachments/assets/28291fa1-54f5-4772-ae99-771e58f666b0" />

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